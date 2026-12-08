---
title: "把权重卸载到 CPU 值不值：四个档位的实测"
date: 2026-12-08T16:30:00+08:00
draft: false
categories: ["推理平台", "云原生"]
tags: ["vllm", "gpu", "offload", "kv-cache", "performance"]
series: ["单节点离线推理平台"]
description: "16G 卡想把 35B 模型塞出更多 KV 池，只能靠把权重挪到 CPU。这篇把四个卸载档位、两种后端和 pin 内存的坑全部实测了一遍，结论是容量换速度是线性的，没有免费档。"
---

> 系列「单节点离线推理平台」之五。上一篇：[GPU 钉卡与阻塞式重启](/posts/gpu-pinning-blocking-restart/)。

## 问题：显存就 16GB，想多要 KV 池

前四篇把平台搭起来之后，剩下的矛盾很具体：单卡 16GB，权重（Int4）已经占掉 11.3GB，KV 池只剩几个 GB。想让模型能同时扛更多/更长的会话，唯一的路是把一部分权重挪到 CPU，腾出显存给 KV。

vLLM 提供这个能力，但"挪多少、怎么挪"直接决定性能掉多少。这篇把能试的配置都测了，给出一个能用来决策的结论。

## 四个档位的实测

同一模型、同一量化、同一批 prompt，只改 `--cpu-offload-gb`：

| 配置 | KV 池 | 解码（热态） | 8K prefill | 首 token | 3 并发聚合 |
|---|---|---|---|---|---|
| 全 GPU | 438K | **133–159 tok/s** | — | ~200 ms | 199–292 tok/s |
| 卸载 3 GB | 890K | **67.8 tok/s** | 539 ms | 155 ms | 75 tok/s |
| 卸载 6 GB | 1.48M | 41 tok/s | — | — | — |
| 卸载 12 GB | 1.94M | 31 tok/s | — | — | — |

两点值得注意：

1. **卸载量和速度是线性交换**：3 → 6 → 12 GB，解码从 67 掉到 41 再到 31。容量翻倍、速度腰斩，没有"免费换容量"的档位。
2. **3 GB 那一档性价比最高**：容量涨 2 倍，速度还有全 GPU 的 45%，并发聚合 75 tok/s 也不算难看。再往上就是纯粹的线性亏损。

## 必须指定卸载哪些参数

只写 `--cpu-offload-gb` 是"非选择性卸载"——vLLM 会按顺序整层搬，连 attention 和 norm 一起搬走，每一层 forward 都要过 PCIe。

用 `--cpu-offload-params experts` 只卸载 MoE 的路由专家，attention 留在显存，解码速度能差出一截。这个参数支持参数名片段匹配（比如 `experts`、`w2_weight`），比"按 GB 数切"精确得多。

## 第二种后端：prefetch，死路

vLLM 0.31 有 `--offload-backend prefetch`，思路是"按层分组 + 异步预取，用预取掩盖传输延迟"，听起来比 UVA 零拷贝更聪明。实测：

| 配置 | KV 池 | 解码 | 8K prefill | 3 并发聚合 |
|---|---|---|---|---|
| UVA（3 GB） | 890K | **67.8 tok/s** | 539 ms | 75 tok/s |
| prefetch | 605K | **5.3 tok/s** | 664 ms | 7.8 tok/s |

慢 **12 倍**，而且因为它只卸了 2 GB，KV 池反而更小（605K vs 890K）。原因是它每个 token 都要同步搬层，预取窗口盖不住开销。

结论：**这个模型上不要用 prefetch**。它能跑，但没有使用价值。

## 一个被误设的环境变量，吃掉 25% 性能

最贵的一个发现不是参数，是一个环境变量：

```text
VLLM_WEIGHT_OFFLOADING_DISABLE_PIN_MEMORY=1
```

它让卸载走 pageable（可分页）内存，官方动机是 GH200 这类统一内存架构上 pinned 会占显存。但它的副作用是改变 CPU→GPU 的整个传输路径——pageable 内存要先过 bounce buffer，读写都要绕一圈。

同一份配置，只改这一个变量：

| 指标 | pin=1 | pin=0 |
|---|---|---|
| 解码 | 54 tok/s | **67.8 tok/s** |
| 8K prefill | 2073 ms | **539 ms** |
| 3 并发聚合 | 47 tok/s | **75 tok/s** |

解码 +25%、prefill 快 3.8 倍、并发 +58%。

更隐蔽的是，它还会让 prefetch 后端直接崩在 CUDA graph 捕获阶段：

```text
RuntimeError: Cannot copy between CPU and CUDA tensors during CUDA graph capture
unless the CPU tensor is pinned.
```

只看报错会以为是"prefetch 与 CUDA graph 不兼容"，实际上是被内存属性卡住。所以排查卸载性能，第一步应该确认 `should_pin_memory()` 返回 True，而不是先怀疑后端。

## 测量方法上的两个坑

**冷启动第一轮不可信。** 同一配置第一次跑是 57 tok/s、prefill 2073 ms，第二轮就变成 67.8 tok/s、539 ms。页表和缓存的预热影响很大，至少跑两轮取第二轮。

**工具型 agent 的上下文远超直觉。** 顺带量了一下带几十个工具、长历史的会话：单请求 prompt 中位数 **27 万 token**、P90 48 万、最大 73 万。这类负载 16GB 单机再怎么卸载也接不了——它天然属于大窗口的云端模型。

## 什么时候该卸载，什么时候该加卡

先算一个乘积：`会话数 × 单会话长度`。

如果这个乘积小于全 GPU 的 KV 池，卸载毫无意义。参考环境 438K 池能装 7 路 60K 会话，而卸载到 3 GB 只换来 1 倍容量，代价是每路慢一倍。

只有当真实并发确实超过池子，或者需要单会话 192K 以上的长上下文时，卸载才有意义。更彻底的办法是加卡（TP4），而不是在 16 GB 卡上做线性交换。

## 小结

1. **卸载是线性交换**：容量翻倍，速度腰斩，没有免费档。
2. **只卸该卸的**：`--cpu-offload-params` 指定参数名，别让 vLLM 整层搬。
3. **prefetch 后端在这个模型上是死路**：慢 12 倍，容量还更小。
4. **别关 pinned**：`VLLM_WEIGHT_OFFLOADING_DISABLE_PIN_MEMORY=1` 会吃掉四分之一性能，还会制造假的"不兼容"报错。
5. **先算 `并发 × 长度` 再决定**：容量过剩时，卸载只是在花钱买延迟。

数据来自同一台机器的连续实测，配置与命令都在[仓库](https://github.com/wamudus/airgap-llm-serving-stack)里。
