---
title: "把检索管线从 CPU 挪到 GPU：44.6 秒到 0.12 秒"
date: 2026-11-30T09:05:00+08:00
draft: false
categories: ["推理平台", "RAG"]
tags: ["mineru", "infinity", "rag", "embedding", "gpu", "k8s"]
description: "PDF 解析 + 嵌入 + 重排全链路 GPU 化的过程：MinerU 为什么必须钉 4.0.6、sidecar 共享一张卡踩了什么坑、以及解析质量对检索的决定性影响。"
---

## 先看结果

| 指标 | CPU 时代 | GPU 化后 |
|---|---|---|
| 知识库检索（嵌入 + 重排） | **44.6 s** | **0.12 s** |
| 规格书解析（7 页 PDF） | — | 15.9 s |
| 表格检索质量 | 表格被拍平，检索不到 | 规格表成头号命中（score 0.93~0.99） |

比速度更重要的是最后一行。**表格能不能被正确解析，决定这套 RAG 有没有意义。**

## 全链路

```text
PDF 上传
  ↓ ① MinerU 4.0.6        解析：PDF → 结构化 Markdown（表格/公式/版面保真）
  ↓ ② 知识库插件            分片：切成 chunk
  ↓ ③ infinity bge-m3     嵌入：chunk → 向量
  ↓ 向量库
检索 → ④ infinity reranker  重排：bge-reranker-v2-m3
  ↓ ⑤ vLLM 35B              回答
```

分工不重叠：MinerU 管「读得懂」，插件管「怎么切」，infinity 管「找得到」。

以前用 `pdftotext`，规格表被拍平成一段缩进的文字，型号和参数错行，chunk 切出来全是垃圾——后面所有环节再贵也白搭。**这是整条链里性价比最高的一次替换。**

## 为什么必须是 MinerU 4.0.6，不是 4.2.3

代码里写得很清楚，版本一升级就 404：

| 接口 | 4.0.6 | 4.2.3 |
|---|---|---|
| 解析任务 | `/v1/parse/jobs` ✅ | 改成 `/v1/tasks` ❌ |
| 上传 | `/v1/uploads` ✅ | 改成 `/v1/tasks/{id}/uploads/{fid}` ❌ |
| 文件 / 分级 / 健康检查 | `/v1/files`、`/v1/tiers`、`/v1/health` ✅ | 不匹配 ❌ |

知识库插件的 mineru-local 适配器（包括最新 beta）**只认 V1 那一套路径**。所以结论很硬：**插件不升级 API 前，MinerU 只能钉 4.0.6。**

这是一个典型的「两端各自都对，组合起来不可用」——上游升级了 API 版本，下游适配器没跟上，中间没有任何地方会提醒你，只在运行时报 404。

### 部署要点

镜像不用自己构建，直接复用 vLLM 的镜像（自带 Python 3.12 + torch + CUDA）：

```bash
# 显卡驱动和 CUDA 都在镜像里了，只差 Python 依赖
uv venv /data/mineru406-venv
uv pip install torch "mineru==4.0.6"

# 模型持久化到宿主机，别放容器里
mineru-models-download --tier standard --source modelscope

# 启动
mineru-api --host 0.0.0.0 --port 8000 --tier standard
```

用 NodePort 暴露出去给知识库插件调用。`--tier standard` 是模型档位（MinerU2.5-Pro 1.2B GGUF），解析质量够用且显存友好。

## infinity：塞进 MinerU 的 Pod 当 sidecar

两个服务都只要几 GB 显存，16G 的卡分开用太浪费，所以做成 sidecar 共享同一张卡（合计约 7GB）：

```yaml
- name: infinity
  image: michaelf34/infinity:latest
  command: ["infinity_emb"]
  args: ["v2", "--device", "cuda",
         "--model-id", "BAAI/bge-m3",
         "--model-id", "BAAI/bge-reranker-v2-m3",
         "--port", "7997"]
  env:
  - name: NVIDIA_VISIBLE_DEVICES
    value: "GPU-<检索卡 UUID>"        # ← 坑 2 的解法
  - name: CUDA_VISIBLE_DEVICES
    value: "0"
  ports:
  - { containerPort: 7997, hostPort: 7997 }
```

`hostPort` 让调用方直接走 `127.0.0.1:7997`，不用经 Service，省一跳也省掉 DNS 配置的麻烦。

旧的 CPU 版 embedding Deployment 在切换完成后删除。

## 六个坑，按踩的顺序

### 坑 1：MinerU API 版本错配

先装了 4.2.3，插件报 404。日志里只有路径不存在，不会告诉你「插件用的是旧 API」。**解法：降级到 4.0.6。**

教训：这种两端版本耦合的问题，先看**插件源码里拼的 URL 长什么样**，比看文档快十倍。

### 坑 2：共享 GPU 时第二个容器 OOM（最坑）

`nvidia.com/gpu: 1` 只写在 mineru 容器的 `resources` 里。后果是：

- 设备插件**只往 mineru 容器注入 GPU**
- infinity 容器没有任何 GPU 分配
- nvidia runtime 的默认行为是让没有分配限制的容器**看到所有 GPU**
- torch 默认 `cuda:0` = GPU0 = 被 vLLM 占满的那张
- → `CUDA out of memory`

这个坑的迷惑性在于：你以为「Pod 申请了 GPU，两个容器都能用」，实际是**按容器算的**。

**解法：给 infinity 容器显式 `NVIDIA_VISIBLE_DEVICES=<检索卡 UUID>`**，把可见范围钉到那张空闲卡。

### 坑 3：HF 缓存路径挂错，每次重启重下几个 GB

infinity 镜像里 `HF_HOME=/app/.cache/huggingface`，不是常见的 `/root/.cache/huggingface`。挂错路径的后果是每次重启都重新下载模型，下载期间探针超时杀进程，看起来像「服务起不来」。

**解法：缓存卷挂到 `/app/.cache/huggingface`。**

定位方法：`kubectl exec` 进去 `env | grep HF`，别猜。

### 坑 4：设备插件根本无法指定物理卡

想用 pod 的环境变量钉住具体哪张卡，试过用 UUID 填 `CUDA_VISIBLE_DEVICES`——**不行**。因为设备插件分配时只给你 1 张（它随机挑），`CUDA_VISIBLE_DEVICES` 里的 UUID 对不上就直接起不来。

这是「声明式钉卡」和「插件分配」的根本冲突：插件先决定给你哪张，你才有机会在容器内重命名它。

**最终解法：全部改用 `NVIDIA_VISIBLE_DEVICES=<UUID>`，走 nvidia container toolkit 注入，绕过设备插件。** 详见[另一篇](/posts/gpu-pinning-blocking-restart/)。

### 坑 5：单容器双进程方案不可持续

为了绕开「共享 GPU 怎么钉卡」，试过把 mineru + infinity 塞进一个容器，用 `start.sh` 起两个进程。结果是依赖一层层缺：先缺 `requests`，补上；再缺 `typer`；再缺 `sentence-transformers`……

这类方案的问题不在能不能跑通，而在**无法批量复制**：每换一个服务就得重编一次镜像、再摸一遍依赖地狱。

**教训：sidecar + 钉卡才是可维护形态，别走单容器 hack。**

### 坑 6：k8s 卷名不能含点

想手工挂 `libcuda.so.1` 进去，卷名被 API server 直接拒：

```text
must not contain dots
```

得 sanitize 成 `libcuda-so-1` 这种形式。后来发现手工挂 libcuda 反而和 toolkit 建的符号链接冲突（`device or resource busy`），最终不挂，靠 toolkit 解决。

**这个坑的通用教训：nvidia container toolkit 已经在做的事，不要自己再做一遍。**

## 检索质量：怎么确认它真的有用

光看延迟快没用，得看命中质量。用三个规格类问题验证：

| 问题 | 头号命中 |
|---|---|
| 工作温度范围 | MinerU 解析出的规格表 |
| 16GB 版本价格 | MinerU 解析出的规格表 |
| MTBF | MinerU 解析出的规格表 |

三个问题的头号命中**都是表格**（score 0.93~0.99），这正是 `pdftotext` 时代完全检索不到的内容。

配套的端到端验证：4 个规格问题全部答对（0°C~70°C、价格、93 800 小时、芯片型号），整条 RAG 链路 **0.89~1.18s**。

## 小结

1. **解析质量是 RAG 的天花板**。前面拍平了，后面再贵也救不回。
2. **两端版本耦合要读源码定契约**，光看文档会浪费一天。
3. **k8s 的 GPU 资源是容器级的**，不是 Pod 级的——共享 GPU 必须逐容器声明可见性。
4. **镜像里的默认路径不要猜**，`exec` 进去看环境变量。
5. **能用 sidecar 就不要单容器双进程**，可维护性比省那点显存值钱。

仓库里有一份更详细的排错记录和可复用的 YAML：

[github.com/wamudus/airgap-llm-serving-stack](https://github.com/wamudus/airgap-llm-serving-stack)

下一篇：[GPU 钉卡与阻塞式重启——让单节点集群开机就能自己站起来](/posts/gpu-pinning-blocking-restart/)。
