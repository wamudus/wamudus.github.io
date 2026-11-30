---
title: "把检索管线从 CPU 挪到 GPU：44.6 秒到 0.12 秒"
date: 2026-11-30T09:05:00+08:00
draft: false
categories: ["推理平台", "RAG"]
tags: ["mineru", "infinity", "rag", "embedding", "gpu", "k8s"]
series: ["单节点离线推理平台"]
description: "检索管线要解决的其实是两个问题：先是规格表检索不到，再是检索一次要 44.6 秒。这一篇按部署顺序记录三步替换，以及每一步踩到的坑。"
---

> 系列「单节点离线推理平台」之三。上一篇：[PP3 的五种死法](/posts/vllm-pp3-failure-log/)。

## 目标：先解决「检索不到」，再解决「太慢」

这套 RAG 最初的状态是两个问题叠在一起：

1. **检索不到**：用 `pdftotext` 解析 PDF，规格表被拍平成一段缩进文字，型号和参数错行，chunk 切出来全是垃圾——后面分片再细、嵌入模型再好也救不回来。
2. **太慢**：嵌入和重排跑在 CPU 上，检索一次 **44.6 秒**。

所以管线要换的不止一个组件，而是按链路逐段替换。这一篇按实际部署顺序记录：先换解析器，再把嵌入/重排挪上 GPU，最后把两个服务钉在同一张卡上。每一步的坑就记在那一步里。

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

分工不重叠：MinerU 管「读得懂」，插件管「怎么切」，infinity 管「找得到」。①③④ 都在一张 x4 的卡上（GPU0+GPU2 被 vLLM 占着，见[第一篇](/posts/llm-serving-stack-capacity/)）。

## 第一步：换解析器（MinerU）

MinerU 把 PDF 解析成结构化 Markdown，表格、公式、版面都保留，这正是 `pdftotext` 做不到的事——**解析质量是 RAG 的天花板，前面拍平了，后面再贵也救不回。**

### 这一步的坑：版本必须钉 4.0.6

知识库插件的 mineru-local 适配器（包括最新 beta）只认 MinerU 4.0.6 的 V1 API，4.2.3 改了路径，一升级就 404：

| 接口 | 4.0.6 | 4.2.3 |
|---|---|---|
| 解析任务 | `/v1/parse/jobs` ✅ | 改成 `/v1/tasks` ❌ |
| 上传 | `/v1/uploads` ✅ | 改成 `/v1/tasks/{id}/uploads/{fid}` ❌ |
| 文件 / 分级 / 健康检查 | `/v1/files`、`/v1/tiers`、`/v1/health` ✅ | 不匹配 ❌ |

先装了 4.2.3，插件报 404，日志里只有路径不存在，不会告诉你「插件用的是旧 API」。**解法：降级到 4.0.6，在插件升级 API 之前钉死这个版本。**

教训：这种两端版本耦合的问题，先看**插件源码里拼的 URL 长什么样**，比看文档快十倍。

### 部署要点

镜像不用自己构建，直接复用 vLLM 的镜像（自带 Python 3.12 + torch + CUDA）：

```bash
uv venv /data/mineru406-venv
uv pip install torch "mineru==4.0.6"

# 模型持久化到宿主机，别放容器里
mineru-models-download --tier standard --source modelscope

mineru-api --host 0.0.0.0 --port 8000 --tier standard
```

用 NodePort 暴露给知识库插件调用。`--tier standard` 是模型档位（MinerU2.5-Pro 1.2B GGUF），解析质量够用且显存友好。

## 第二步：嵌入/重排 GPU 化（infinity sidecar）

嵌入（bge-m3）和重排（bge-reranker-v2-m3）从 CPU 挪到 GPU，这是 44.6s → 0.12s 的来源。两个服务都只要几 GB 显存，所以做成 MinerU Pod 的 sidecar，**共享同一张 x4 卡**（合计约 7GB < 16GB）：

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
    value: "GPU-<检索卡 UUID>"        # ← 下面第三个坑的解法
  - name: CUDA_VISIBLE_DEVICES
    value: "0"
  ports:
  - { containerPort: 7997, hostPort: 7997 }
```

`hostPort` 让调用方直接走 `127.0.0.1:7997`，不用经 Service，省一跳也省掉 DNS 配置的麻烦。旧的 CPU 版 embedding Deployment 在切换完成后删除。

### 这一步的坑一：共享 GPU 时第二个容器 OOM

`nvidia.com/gpu: 1` 只写在 mineru 容器的 `resources` 里。后果是：

- 设备插件**只往 mineru 容器注入 GPU**
- infinity 容器没有任何 GPU 分配
- nvidia runtime 的默认行为是让没有分配限制的容器**看到所有 GPU**
- torch 默认 `cuda:0` = GPU0 = 被 vLLM 占满的那张
- → `CUDA out of memory`

这个坑的迷惑性在于：你以为「Pod 申请了 GPU，两个容器都能用」，实际是**按容器算的**。解法就是上面 YAML 里的 `NVIDIA_VISIBLE_DEVICES=<检索卡 UUID>`，把 infinity 的可见范围钉到那张空闲卡。

### 这一步的坑二：HF 缓存路径挂错

infinity 镜像里 `HF_HOME=/app/.cache/huggingface`，不是常见的 `/root/.cache/huggingface`。挂错路径的后果是每次重启都重新下载几个 GB 的模型，下载期间探针超时杀进程，看起来像「服务起不来」。定位方法：`kubectl exec` 进去 `env | grep HF`，别猜。缓存卷挂到 `/app/.cache/huggingface` 即可。

### 这一步走过的弯路：单容器双进程

为了绕开「共享 GPU 怎么钉卡」，试过把 mineru + infinity 塞进一个容器，用 `start.sh` 起两个进程。结果是依赖一层层缺：先缺 `requests`，补上；再缺 `typer`；再缺 `sentence-transformers`……

这类方案的问题不在能不能跑通，而在**无法批量复制**：每换一个服务就得重编一次镜像、再摸一遍依赖。sidecar + 钉卡才是可维护形态，别走单容器 hack。

## 第三步：把两个服务钉在同一张卡上

第二步的 OOM 已经说明了为什么需要钉卡，这里把原因说完整：设备插件的 `nvidia.com/gpu` 申请是**随机分配**的，没法指定具体哪张卡；想用 pod 环境变量填 UUID 也不行——插件先决定给你哪张，容器内才有机会重命名它，顺序反了。

最终方案是所有 GPU 负载统一用 `NVIDIA_VISIBLE_DEVICES=<UUID>`，走 nvidia container toolkit 注入，**完全不经过设备插件**，UUID 跟物理卡走，重启、换槽都不漂移。原理、纪律（不要和 `nvidia.com/gpu` 混用）和模板化都在[第四篇](/posts/gpu-pinning-blocking-restart/)，这里不重复。

### 这一步的坑：k8s 卷名不能含点

排查过程中想手工挂 `libcuda.so.1` 进去，卷名被 API server 直接拒（`must not contain dots`），得 sanitize 成 `libcuda-so-1`。后来发现手工挂 libcuda 反而和 toolkit 建的符号链接冲突（`device or resource busy`），最终不挂，靠 toolkit 解决。

通用教训：**nvidia container toolkit 已经在做的事，不要自己再做一遍。**

## 验证

两个问题分别验证。

**速度**：

| 指标 | CPU 时代 | GPU 化后 |
|---|---|---|
| 知识库检索（嵌入 + 重排） | **44.6 s** | **0.12 s** |
| 规格书解析（7 页 PDF） | — | 15.9 s |

**质量**：用三个规格类问题验证命中，「工作温度范围」「16GB 版本价格」「MTBF」的头号命中**都是 MinerU 解析出的 Markdown 规格表**（score 0.93~0.99）——这正是 `pdftotext` 时代完全检索不到的内容。

端到端：4 个规格问题全部答对（温度范围、价格、MTBF、芯片型号），整条 RAG 链路 0.89~1.18s。

## 小结

1. **解析质量是 RAG 的天花板**，先换解析器，再谈嵌入和重排。
2. **两端版本耦合要读源码定契约**，光看文档会浪费一天。
3. **k8s 的 GPU 资源是容器级的**，共享 GPU 必须逐容器声明可见性。
4. **镜像里的默认路径不要猜**，`exec` 进去看环境变量。
5. **能用 sidecar 就不要单容器双进程**，可维护性比省那点显存值钱。

仓库里有可复用的 YAML 和更详细的排错记录：[github.com/wamudus/airgap-llm-serving-stack](https://github.com/wamudus/airgap-llm-serving-stack)

下一篇：[GPU 钉卡与阻塞式重启：单节点集群的生命周期管理](/posts/gpu-pinning-blocking-restart/)。
