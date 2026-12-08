---
title: "单节点 3×16G 跑 35B MoE：架构与容量核算"
date: 2026-11-30T08:30:00+08:00
draft: false
categories: ["推理平台", "云原生"]
tags: ["vllm", "k8s", "gpu", "kv-cache", "llm-serving"]
series: ["单节点离线推理平台"]
description: "目标是一台无外网机器上的选型问答。这一篇回答一个问题：3 张 16G 的卡，每个部分该怎么分，分完怎么验证没分错。"
---

> 系列「单节点离线推理平台」之一。其余四篇：[并行策略](/posts/vllm-pp3-failure-log/) · [检索管线](/posts/mineru-infinity-rag-gpu/) · [钉卡与生命周期](/posts/gpu-pinning-blocking-restart/) · [权重卸载实测](/posts/weight-offload-on-16g/)。

## 目标与约束

目标：在一台**无外网**的机器上跑一套产品选型知识库问答——文档进库，问一句话，模型基于规格书回答。

约束：

| 项 | 值 |
|---|---|
| GPU | 3× RTX 4080 16G |
| 链路 | 两张 x16，一张 x4 |
| 模型 | Qwen3.6-35B-A3B-AWQ（MoE，256 专家 / 8 激活） |
| 量化 | AWQ-Int4 权重，FP8 KV |
| 推理引擎 | vLLM 0.31.0 |
| 编排 | 单节点 Kubernetes（containerd） |

两个硬约束决定后面所有取舍：

1. **三张卡不等于能用 TP3**。模型的 `num_key_value_heads = 2`，TP 必须整除 KV head 数，`2 ÷ 3` 不是整数，TP3 起不来。能整除的只有 TP2 和 TP4。
2. **16G 单卡很紧**。35B 的 Int4 权重摊到两张卡是 11.3GB/卡，剩下不到 4GB 要装激活、CUDA Graph、通信缓冲和 KV 池。KV 池决定能同时服务多少上下文。

所以结构只有一种合理分法：**TP2 占两张 x16 跑模型，第三张卡跑检索管线**。三张卡全给模型只剩 PP3 一条路，那条路走不通——完整的失败记录在[第二篇](/posts/vllm-pp3-failure-log/)。

## 整体结构

```text
   PDF ──► MinerU 解析 ──► 分片 ──► infinity 嵌入/重排 ──► 向量库    GPU1 (x4)
                                                           │ top-k
   提问 ─────────────────► vLLM 35B (:30800) ◄────────────┘          GPU0+GPU2 (x16)
                                 │
                                 ▼
                               回答
```

三段分工不重叠：MinerU 管「读得懂」（表格不被拍平），知识库插件管「怎么切、怎么调」，infinity 管「找得到」。每段怎么部署、为什么这样分，见[第三篇](/posts/mineru-infinity-rag-gpu/)。

结构定了，剩下的问题只有一个：**这张卡上的每一 MB 花在哪。** 后面几节都是这笔账的明细。

## 容量核算：每一 MB 的归属

几乎所有「模型能加载但一跑就崩」的问题，根因都是没人算这笔账。

```text
可用 KV 显存 ≈ 单卡显存 × util
              − 权重/卡
              − 激活与 CUDA Graph
              − 框架/通信缓冲

KV tokens ≈ 可用 KV 显存 / 每 token KV 字节数
```

参考环境的数字：

- 权重约 **11.3 GB/卡**（TP2 分片后）
- FP8 KV 约 **10 KB/token**
- TP2 开视觉：KV 池 **275,441 token**
- TP2 关视觉（`--language-model-only`）：KV 池 **438,056 token**，涨 59%

关视觉的收益远超直觉：权重只降了 0.46GB/卡，池子却涨了近六成——因为多模态 profiling 时的图像 token 激活峰值也被一并去掉了，这部分峰值同样占用显存预算。

> 关键认知：**「模型能加载」和「模型能干活」是两件事**。加载完还剩多少 KV 池，才决定它能服务多长的上下文、几路并发。

## 红线一：util 为什么是 0.93

`--gpu-memory-utilization 0.95` 看起来只多要 2%，实际是把预算吃到一点余量都不剩：权重、profiling 激活、CUDA Graph、KV 池全部顶格，CUDA Graph 捕获完空闲可能只剩几十 MB。

然后长 prefill 一来，GDN / linear-attention kernel 的工作区申请显存不在 profiling 覆盖的形状内，直接 CUDA OOM，引擎进程死亡。

参考环境的安全线是 **0.93**，余量约 300MB。

> 调参纪律：**不要用短请求验证显存安全线**。0.95 在短问答上一切正常，只在长 prefill 时爆。至少跑一次 20K 以上的长请求再判断。

## 红线二：cgroup 限额和显存是两笔账

启用进程内 CPU offload 后有一类经典误诊：

- offload 池分配在 vLLM 进程内
- 权重 checkpoint 加载也在同一进程
- 容器 `limits.memory` 如果只按「权重 + 一点余量」设置，启动阶段就被 cgroup 杀掉

现象是 Pod 反复重启、日志停在加载阶段，很容易被当成显存问题去调 GPU 参数，越调越远。

参考配置的账：

```text
limits.memory = 32GiB offload 池
              + 23.7GiB checkpoint
              + 运行时开销
              ≈ 72GiB
```

**只改 offload 参数、不同步容器配额，启动期必然撞墙。** 区分方法：CUDA OOM 看 GPU，cgroup OOM 看容器配额（`kubectl describe pod` 找 OOMKilled）。

## 池子之外：KV 缓存的四条路线

显存里的池子就这么多，想再扩只能往卡外放。四条路线的实测：

| 路线 | 结果 | 结论 |
|---|---|---|
| LMCache MP（Operator + Engine CR + DaemonSet） | 功能打通，但 server 的 GPU staging 随使用增长到约 2.7GiB/卡 | 与 16GB 卡结构性冲突，拆除 |
| LMCache 进程内连接器 | 混合 GDN 架构不兼容 | 放弃 |
| vLLM 原生 `OffloadingConnector`（Tiering：CPU + 文件系统） | 零外部组件、零 GPU 占用，与前缀缓存协同；生产用 32GiB CPU + `/kv_l2` 二级 | **采用** |
| `--swap-space` | V1 已移除该参数 | 不可用 |

结论：多副本/跨实例场景才值得引入共享 KV 层；单机双 16G 优先用原生 offload。引入任何第三方缓存组件之前，**先把整卡显存账重算一遍**——「功能打通」和「能和 vLLM 共存」是两个不同的验收标准。

分层 offload 的边界：元数据随引擎重启清零，重启后要重新填充才有效；文件系统那一层是缓存，不是跨重启的持久化索引。

## 两个配套问题

账算完还有两件事，不直接占显存，但决定账算出来能不能用。

**前缀缓存的 block 不是 16。** 混合架构模型的 unified block size 由架构推导，参考实现是 **2096 tokens**。前缀缓存以整块为粒度：不足一块的前缀不可缓存，测试样本必须大于 2 个 block，中文 token 数不能按字符数估，以 `usage.prompt_tokens` 实测为准。所以当监控显示「缓存命中 0%」时，先检查样本够不够大，再怀疑功能坏了。合规的验证方法：构造共享前缀 > 2 个 block 的请求连发两次，看 `usage.prompt_tokens_details.cached_tokens`。参考结果：7141 token 前缀，第二次命中 6288（88%），延迟 1.7s → 0.3s。

**上下文压缩可能静默不触发。** 失效条件：

```text
context_window − max_output − headroom < 0
```

headroom 默认值大于窗口余量时，压缩永远不触发，服务不报错，只在超长会话里变慢直到超时。参考配置：`contextWindow = 131072`、`thresholdRatio = 0.75`、`headroomTokens = 8192`，触发点约 98,304 tokens。不要只看配置文件写了什么，要在日志/指标里确认压缩事件真的发生。

## 结果

定版配置：

```bash
vllm serve /models/Qwen3.6-35B-A3B-AWQ \
  --tensor-parallel-size 2 \
  --served-model-name qwen-35b-agent \
  --max-model-len 196608 \
  --max-num-seqs 2 \
  --max-num-batched-tokens 8192 \
  --enable-chunked-prefill \
  --enable-prefix-caching \
  --mamba-cache-mode align \
  --kv-cache-dtype fp8 \
  --kv-transfer-config '{"kv_connector":"OffloadingConnector","kv_role":"kv_both","kv_connector_extra_config":{"spec_name":"TieringOffloadingSpec","cpu_bytes_to_use":34359738368,"blocks_per_chunk":1,"eviction_policy":"lru","secondary_tiers":[{"type":"fs","root_dir":"/kv_l2","n_read_threads":8,"n_write_threads":4}]}}' \
  --gpu-memory-utilization 0.93 \
  --language-model-only \
  --enable-prompt-tokens-details \
  --trust-remote-code \
  --enable-auto-tool-choice --tool-call-parser qwen3_coder \
  --reasoning-parser qwen3 \
  --port 8001
```

几个容易抄错的地方：

- **没有 `--compilation-config`**：TP2 用默认的全图捕获。PP3 时期为了躲 Xid 31 才降到 piecewise，那个妥协随 PP3 一起撤销了。
- **端口是 8001**，集群外经 NodePort **30800**；把 30800 当容器端口写会起不来。
- **`--mamba-cache-mode align`**：混合线性注意力模型的 mamba 状态要按块边界对齐。
- **`--kv-transfer-config`** 是三级 KV：GPU 池 → 32GiB 进程内 CPU → 文件系统 `/kv_l2`（LRU 淘汰）。二级不是「可选」，是开着的。
- **`--max-num-seqs 2` + `--max-num-batched-tokens 8192`**：和 TP2 的显存预算配套，PP3 时代那套 3/16384 的数字不能直接搬过来。

实测：decode 133~159 tok/s、60K prompt 稳定通过、22 题盲评 95.5%、前缀缓存完整命中。端到端 RAG 问答 0.89~1.18s。

## 附：失败模式速查

排障时按现象查这张表：

| 现象 | 常见根因 | 优先检查 |
|---|---|---|
| 启动期 Pod 被杀 | cgroup 限额 < offload + checkpoint | `kubectl describe pod`、OOMKilled |
| 长 prefill 引擎死亡 | 显存预算太满、kernel 工作区无余量 | 降 util、跑长请求 |
| 缓存命中 0% | 样本不足一个 block、指标口径不对 | block size、`cached_tokens` |
| 重排超时降级 | CPU 核数不足、NUMA 错位、候选太多 | taskset、CPU limit、候选数 |
| 重启后大量僵尸 Pod | device plugin 未就绪但 allocatable 已报 | 金丝雀准入、startup 顺序 |
| 集群内域名不解析 | hostNetwork 未配 dnsPolicy | `ClusterFirstWithHostNet` |

## 小结

1. **结构先于参数**：TP 能不能整除 KV head、每张卡剩多少显存，先算再调。
2. **「能加载」不等于「能干活」**：验收看加载后剩余的 KV 池。
3. **两条红线**：util 顶格会在长 prefill 爆；cgroup 限额要算上 offload 和 checkpoint。
4. **缓存问题先核对粒度和口径**（block size、`cached_tokens`），再怀疑功能坏了。

仓库：[github.com/wamudus/airgap-llm-serving-stack](https://github.com/wamudus/airgap-llm-serving-stack)

下一篇：[PP3 的五种死法——为什么三张卡不能都给模型](/posts/vllm-pp3-failure-log/)。
