---
title: "单节点 3×16G 跑 35B MoE：架构与容量账本"
date: 2026-11-30T08:30:00+08:00
draft: false
categories: ["推理平台", "云原生"]
tags: ["vllm", "k8s", "gpu", "kv-cache", "llm-serving"]
description: "把 35B 级 MoE 模型和一条完整的 RAG 检索管线塞进单节点 3 张 16G 卡：容量怎么算、显存红线在哪、哪些坑是静默失效的。"
---

## 背景

要在一台**无外网**的机器上跑一套产品选型知识库问答：文档进库，问一句话，模型基于规格书回答。

约束很硬：单节点、无外网、卡就三张 16G。所有组件必须能在离线环境里装、能开机自启、挂了能自己回来。

最后落地的结构是：vLLM 跑 35B 模型占两张卡，检索管线（PDF 解析 + 向量化 + 重排）占第三张，中间用 Kubernetes 编排、systemd 兜底生命周期。

## 硬件与约束

| 项 | 值 |
|---|---|
| GPU | 3× RTX 4080 16G |
| 链路 | 两张 x16，一张 x4 |
| 模型 | Qwen3.6-35B-A3B-AWQ（MoE，256 专家 / 8 激活） |
| 量化 | AWQ-Int4 权重，FP8 KV |
| 推理引擎 | vLLM 0.31.0 |
| 编排 | 单节点 Kubernetes（containerd） |

两个约束决定了后面所有取舍：

1. **三张卡不等于能用 TP3**。模型的 `num_key_value_heads = 2`，TP 必须能整除 KV head 数，`2 ÷ 3` 不是整数，TP3 直接起不来。能整除的只有 TP2 和 TP4。
2. **16G 单卡很紧**。35B 的 Int4 权重摊到两张卡是 11.3GB/卡，剩下不到 4GB 要装激活、CUDA Graph、通信缓冲和 KV 池。KV 池就是能同时服务多少上下文的全部家当。

所以「三张卡怎么吃满」这个问题，一开始就只有一个错误答案（PP3，后面单独一篇写它怎么死的）和一个正确答案（等第四张卡上 TP4）。生产环境最后定版是 **TP2 + 第三张卡专职跑检索**。

## 整体结构

```text
                  ┌─────────────────────────────────────────┐
   PDF ──────────►│ MinerU 4.0.6        解析 PDF → Markdown  │  GPU1 (x4)
                  │   ↓ 分片                                 │
                  │ infinity (bge-m3)   嵌入 → 向量           │
                  │ infinity (reranker) 重排                 │
                  └─────────────────────────────────────────┘
                                    │ top-k
                                    ▼
   提问 ──────────────────► vLLM 35B (:30800)  ◄── GPU0 + GPU2 (x16)
                                    │
                                    ▼
                                 回答
```

三段分工不重叠，这点很重要：

| 组件 | 职责 | 一句话 |
|---|---|---|
| MinerU | 解析（PDF → 文字） | 管「读得懂」，表格不再被拍平 |
| 知识库插件 | 分片 + 编排 | 管「怎么切、怎么调」 |
| infinity | 嵌入 + 重排 | 管「找得到」 |

以前的瓶颈在第一段：用 `pdftotext` 解析，规格表被拍平成缩进文本，后面分片再细、嵌入模型再好也救不回来。**解析这一段做扎实，整条链才有意义**——这句话是这套系统里最贵的一条经验。

## 容量核算：先算账，再调参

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

关视觉的收益远超直觉：权重只降了 0.46GB/卡，池子却涨了近六成——因为多模态 profiling 时的图像 token 激活峰值也被一并去掉了，而那个峰值一直在偷偷吃掉显存预算。

> 关键认知：**「模型能加载」和「模型能干活」是两件事**。加载完还剩多少 KV 池，才决定它能服务多长的上下文、几路并发。

## 为什么是 0.93，不是 0.95

`--gpu-memory-utilization 0.95` 看起来只多要 2%，实际是把预算吃到一点余量都不剩：权重、profiling 激活、CUDA Graph、KV 池全部顶格分配，CUDA Graph 捕获完空闲可能只剩几十 MB。

然后长 prefill 一来，GDN / linear-attention kernel 的**工作区**申请的显存不在 profiling 覆盖的形状内，直接 CUDA OOM，引擎进程死亡。

参考环境的安全线是 **0.93**，余量约 300MB。

> 调参纪律：**不要用短请求验证显存安全线**。0.95 在短问答上一切正常，只在长 prefill 时爆。至少跑一次 20K 以上的长请求再判断。

## CUDA OOM 与 cgroup OOM 要分开看

启用进程内 CPU offload 后有一类经典误诊：

- offload 池分配在 vLLM 进程内
- 权重 checkpoint 加载也在同一进程
- 容器 `limits.memory` 如果只按「权重 + 一点余量」设置，启动阶段就被 cgroup 杀掉

现象是 Pod 反复重启、日志停在加载阶段，很容易被当成显存问题去调 GPU 参数，越调越远。

参考配置的账要这么算：

```text
limits.memory = 32GiB offload 池
              + 23.7GiB checkpoint
              + 运行时开销
              ≈ 72GiB
```

**只改 offload 参数、不同步容器配额，启动期必然撞墙。**

## KV 缓存方案：四条路，只有一条能用

单机上想给 KV 做分层，试过四条路线：

| 路线 | 结果 | 结论 |
|---|---|---|
| LMCache MP（Operator + Engine CR + DaemonSet） | 功能打通，但 server 的 GPU staging 随使用增长到约 2.7GiB/卡 | 与 16GB 卡结构性冲突，拆除 |
| LMCache 进程内连接器 | 混合 GDN 架构不兼容 | 放弃 |
| vLLM 原生进程内 offload | 零外部组件、零 GPU 占用，与前缀缓存协同 | **采用** |
| `--swap-space` | V1 已移除该参数 | 不可用 |

结论：多副本/跨实例场景才值得引入共享 KV 层；单机双 16G 优先用原生 offload。引入任何第三方缓存组件之前，**先把整卡显存账重算一遍**——「功能打通」和「能和 vLLM 共存」是两个完全不同的验收标准。

另外记住进程内 offload 的边界：它随引擎重启清零，不解决跨重启持久化。

## 前缀缓存：block size 不是你以为的 16

混合架构模型的 unified block size 是由架构推导出来的，参考实现是 **2096 tokens**，不是常见的 16/32。

前缀缓存以整块为粒度，于是有个反直觉的结论：

- 不足一个 block 的前缀**不可缓存**
- 测试样本必须大于 2 个 block
- 中文 token 数不能按字符数估，以 `usage.prompt_tokens` 实测为准

所以当监控显示「缓存命中 0%」时，**先检查测试样本够不够大**，再怀疑功能坏了。合规的验证方法：

1. 构造共享前缀 > 2 个 block 的请求
2. 连续发两次
3. 看 `usage.prompt_tokens_details.cached_tokens`
4. 同时对比延迟变化

参考结果：7141 token 前缀，第二次命中 6288 token（88%），延迟 1.7s → 0.3s。

## 上下文压缩的静默失效

长上下文场景要确认压缩逻辑**真的触发了**，有一个不报错的失效条件：

```text
context_window − max_output − headroom < 0
```

如果 headroom 默认值大于窗口余量，压缩永远不会触发，服务也不报错，只是在超长会话里慢慢变慢直到超时。

参考配置：`contextWindow = 131072`、`thresholdRatio = 0.75`、`headroomTokens = 8192`，触发点约 98,304 tokens。

> 不要只看配置文件写了什么，要在日志/指标里确认压缩事件真的发生。

## 失败模式清单

这张表是这套系统里最省时间的资产：

| 现象 | 常见根因 | 优先检查 |
|---|---|---|
| 启动期 Pod 被杀 | cgroup 限额 < offload + checkpoint | `kubectl describe pod`、OOMKilled |
| 长 prefill 引擎死亡 | 显存预算太满、kernel 工作区无余量 | 降 util、跑长请求 |
| 缓存命中 0% | 样本不足一个 block、指标口径不对 | block size、`cached_tokens` |
| 重排超时降级 | CPU 核数不足、NUMA 错位、候选太多 | taskset、CPU limit、候选数 |
| 重启后大量僵尸 Pod | device plugin 未就绪但 allocatable 已报 | 金丝雀准入、startup 顺序 |
| 集群内域名不解析 | hostNetwork 未配 dnsPolicy | `ClusterFirstWithHostNet` |

最后一行在 hostNetwork 场景特别常见：vLLM 直接用宿主机端口，但 Pod 的 DNS 策略默认变成 `Default`，集群内 Service 名就解析不了。

## 小结

1. **先算账，再调参**：显存、内存、KV、并发一起算，别单看一项。
2. **区分 CUDA OOM 与 cgroup OOM**：一个看 GPU，一个看容器配额。
3. **不要用短请求验证长上下文**：问题只在长 prefill 出现。
4. **缓存测试样本要大于 block**：否则「0% 命中」是正确行为。
5. **第三方缓存先看显存账**：功能打通不等于能共存。
6. **单节点也要有准入检查**：GPU 可分配 ≠ GPU 健康。

配套的部署 YAML、systemd 生命周期脚本和完整排障记录在仓库里：

[github.com/wamudus/airgap-llm-serving-stack](https://github.com/wamudus/airgap-llm-serving-stack)

下一篇写三张卡带来的那个大坑：[PP3 的五种死法](/posts/vllm-pp3-failure-log/)。
