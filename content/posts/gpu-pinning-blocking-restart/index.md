---
title: "GPU 钉卡与阻塞式重启：单节点集群的生命周期管理"
date: 2026-11-30T09:20:00+08:00
draft: false
categories: ["云原生", "推理平台"]
tags: ["k8s", "gpu", "systemd", "nvidia", "lifecycle"]
series: ["单节点离线推理平台"]
description: "单节点 k8s 上的 GPU 服务要能在断电后自己正确回来。拆开是两个需求：卡不能漂、启动顺序不能错。这一篇记录这两个需求各自的解法，以及它们在一次 restart 里如何配合。"
---

> 系列「单节点离线推理平台」之四。上一篇：[检索管线 GPU 化](/posts/mineru-infinity-rag-gpu/)。

## 目标：断电之后没人守着，服务要自己正确回来

前三篇解决了「跑什么、怎么跑」，这一篇解决「没人守着的时候怎么办」。单节点 Kubernetes 上跑 GPU 推理，除了「能跑起来」，还有两个不写进文档但实际会出问题的需求：

1. **卡不能漂**。今天 vLLM 在 GPU0/GPU1，重启后跑到 GPU1/GPU2，钉卡就白钉了，显存账全部作废。
2. **顺序不能错**。kubelet 没就绪就调度、device plugin 没注册就分配、关机时残留资源被反复拉起——顺序错了，服务要么起不来，要么带病起来。

这两个需求对应两套机制：钉卡解决第一个，systemd 生命周期编排解决第二个。最后用一个 restart 的完整时序把两者合起来看。

## 需求一：卡不漂 → 钉卡

### 设备插件为什么不行

`nvidia.com/gpu` 这种资源申请是**随机分配**的：你只说「要 2 张卡」，插件给你哪两张它自己决定。于是：

- 重启后分配结果可能变
- 换插槽后 PCI 顺序变，分配跟着变
- 多个 GPU 负载之间存在分配竞态

想用 pod 的环境变量指定具体卡？做不到。插件先决定给你哪张，容器内才有机会重命名它——顺序反了。

### 解法：toolkit 注入，完全不走插件

`NVIDIA_VISIBLE_DEVICES` 是 **nvidia container toolkit** 认的环境变量。它由 runtime 在创建容器时读取，直接决定注入哪些设备节点，**整个链路不经过 device plugin**。于是得到两个关键性质：

- **插件的随机分配插不上手**（它根本没参与）
- **UUID 跟物理卡走**，重启、换槽、换 PCI 顺序都不变

```yaml
env:
- name: NVIDIA_VISIBLE_DEVICES
  value: "GPU-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"   # 逗号分隔可多张
```

查 UUID：

```bash
nvidia-smi --query-gpu=index,uuid,pci.bus_id --format=csv
```

### 纪律：不要和 `nvidia.com/gpu` 混用

这是最容易犯的错：钉了 UUID，`resources` 里还留着 `nvidia.com/gpu: 2`。后果是**双重分配**：插件以为这两张卡被占用了，又去分配别的卡；或者插件给你 2 张、toolkit 又按 UUID 注入另外的，容器里看到的卡和显存账全乱。

**规矩：用 `NVIDIA_VISIBLE_DEVICES` 的负载，YAML 里就不声明 `nvidia.com/gpu`。** 二者只能选一个。

### 模板化

钉卡意味着 YAML 里要写真实 UUID，但 UUID 不该进仓库。做法是占位符 + `envsubst`：

```yaml
env:
- name: NVIDIA_VISIBLE_DEVICES
  value: "${LLM_GPU_UUIDS}"
```

```bash
envsubst '${LLM_GPU_UUIDS} ${EMBED_GPU_UUID}' < template.yaml | kubectl apply -f -
```

变量从 systemd 单元里注入，仓库里永远只有占位符。

## 需求二：顺序对 → systemd 编排

### 为什么不能只靠 k8s

单节点上 GPU Deployment 的开机顺序会出这些事：

- kubelet / containerd 还没就绪，Pod 已经被调度
- device plugin 还没注册 GPU，Pod 卡在 `UnexpectedAdmissionError`
- GPU 刚重启完处于 unhealthy，但 `allocatable` 仍报告有卡，调度器照放
- 关机时 Deployment 还在 etcd 里，kubelet 拆解过程中反复拉起僵尸 Pod

这些都是「顺序」问题，而 k8s 本身不提供跨组件的启动顺序保证。

### 用 oneshot 把启动做成一次性编排

```ini
[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/opt/.../platfrom-manage.sh restart
ExecStop=/opt/.../platfrom-manage.sh stop
ExecStopPost=/opt/.../platfrom-manage.sh verify-stopped
TimeoutStartSec=900
TimeoutStopSec=300
```

`Type=oneshot + RemainAfterExit=yes` 的语义正好：脚本跑完退出，但 systemd 认为服务「在运行」，后续 `stop` 才有意义。

启动顺序：

```text
等 apiserver → 幂等清理 → 等 device plugin → 金丝雀准入
  → apply vLLM（先）→ apply 检索管线（后）
```

三个设计决定各有原因：

- **stop 要删除资源**：如果关机时只 `systemctl stop kubelet`，Deployment 仍在 etcd 里，kubelet 退出过程中可能又把 Pod 拉起来，留下僵尸资源。先把 Deployment/Service 从 etcd 摘除，下次开机才是干净的。`ExecStopPost=verify-stopped` 做最后确认，有残留就报错，而不是静默带病开机。
- **start 开头要做幂等清理**：断电、强制重启、上一次 stop 失败都不会走正常关闭流程，开机第一件事就是清残留，否则「上次没关干净」会变成「这次起不来」。
- **不给 kubelet 加反向依赖**：`After=kubelet.service` 是单向依赖，反过来加会形成循环依赖，systemd 关机拆解时可能乱序。apiserver 的可达性由脚本运行时轮询等待，不放进 systemd 依赖图。

## 两个不可信的信号

顺序问题里最难办的是「看起来就绪、实际没有」。有两个信号不能信。

**信号一：`allocatable`。** `nvidia.com/gpu: 2` 只说明 device plugin 上报了这个数字，不代表 GPU 真的健康。参考环境遇到的情况：GPU 重启后约有 **5 分钟 unhealthy 期**，这段时间 `allocatable` 仍然是满的。调度器认为可分配，放行 Pod，kubelet 拒绝分配，短时间内刷出大量重试 Pod。所以「等 allocatable 等于某个值」这种判断是不可靠的——它只反映上报行为，不反映可用性，而且这个数字本身也可能变。

**信号二：真正的金丝雀。** 解法是起一个**只要 1 张 GPU** 的小 Pod，等它真正 `Running`：

```text
gpu-canary   Pending → ContainerCreating → Running(1/1) → Terminating → Completed
```

它一次性验证了四件事：调度器认为资源可分配、device plugin 正常注册、NVIDIA runtime 注入正常、GPU 本身没有处于不可用状态。

**关键细节：金丝雀要完全删除、确认卡已释放之后，才放行真正的负载。** 否则金丝雀自己还占着卡，真正的 Pod 就会因为抢卡而 Pending——或者更糟，钉卡配置在竞态下错位。

## 合起来看：一次 restart 的完整时序

钉卡和生命周期不是两件事，在一次 restart 里它们必须配合。`systemctl restart` 对普通服务是「停了再起」，但对这种一次性编排单元，必须做成**阻塞式**的：`kubectl delete --wait` 之后还要轮询确认旧 Pod 真的没了。

三阶段实录：

```text
阶段 1  旧实例终止（delete --wait 阻塞生效）
        qwen3-35b-…-p4mfv   Running → Terminating → Completed (0/1)
        mineru-…-n874m      Running → Terminating → Completed (0/2)

阶段 2  金丝雀验证 GPU 真可分配
        gpu-canary          Pending → ContainerCreating → Running(1/1)
                            → Terminating → Completed

阶段 3  新实例按序拉起
        qwen3-35b-…-g85md   Pending → ContainerCreating → Running
        mineru-…-sdcpl      Pending → ContainerCreating → Running(1/2 → 2/2)
```

关键在顺序：**旧 Pod 全部 `Completed`（GPU 真释放）之后金丝雀才起，金丝雀 `Completed` 之后新 Pod 才创建。** 两重确认保证了「新旧实例永不并存」，钉卡也就不会因为新旧抢卡而错位。代价是重启慢（要等两个 300s 超时窗口），但这个等待比「重启后卡错位、显存账全错」便宜得多。

### `Restart=always` 的陷阱

顺带说一个容易踩的坑：**systemd 的 `Restart=always` 不会先走 `ExecStop`**。进程退出后直接重新执行 `ExecStart`，`ExecStop` 被跳过。对于「stop 需要清理外部资源」的服务，这等于重启时完全不做清理——旧资源还在，新实例又起来，直接冲突。

所以这类编排单元要用 `Type=oneshot`，把「重启」定义成 `ExecStart` 里显式执行的 `restart` 子命令（delete → 等释放 → 金丝雀 → apply），而不是依赖 systemd 的自动重拉。

## 常用命令

```bash
sudo systemctl start platfrom      # 开机/手动拉起（等价 restart，幂等）
sudo systemctl stop platfrom       # 停止并从 etcd 摘除
sudo systemctl restart platfrom    # 阻塞式重启
sudo systemctl status platfrom
journalctl -u platfrom -b

# 或直接用脚本
/opt/airgap-llm-serving-stack/systemd/platfrom-manage.sh start|stop|restart|verify-stopped
```

脚本本身全部参数化（`KUBECONFIG`、`NAMESPACE`、`GPU_NODE_NAME`、`EXPECTED_GPUS`、`LLM_GPU_UUIDS`、`EMBED_GPU_UUID` 等），换环境只改变量。

## 小结

1. **钉卡走 toolkit，不走插件**：`NVIDIA_VISIBLE_DEVICES` 是唯一能钉到物理卡的方式。
2. **不要和 `nvidia.com/gpu` 混用**：会双重分配，症状极其难查。
3. **`allocatable` 不可信**：它反映上报，不反映健康，GPU 有几分钟的假阳性窗口。
4. **金丝雀是准入，不是健康检查**：它要真的占一张卡、真的跑起来，才算通过。
5. **restart 要阻塞**：确认旧实例释放完毕再拉新的，宁可慢也不要错位。
6. **不要依赖 systemd 的自动重拉**：`Restart=always` 跳过 `ExecStop`，需要清理的服务用 `oneshot` 自己编排。

完整脚本和单元文件在仓库：[github.com/wamudus/airgap-llm-serving-stack](https://github.com/wamudus/airgap-llm-serving-stack)

下一篇：[把权重卸载到 CPU 值不值——四个档位的实测](/posts/weight-offload-on-16g/)。
