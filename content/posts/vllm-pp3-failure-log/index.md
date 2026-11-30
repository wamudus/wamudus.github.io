---
title: "PP3 的五种死法：三张 16G 卡想把 35B 吃满的全过程"
date: 2026-11-30T08:50:00+08:00
draft: false
categories: ["推理平台", "实验记录"]
tags: ["vllm", "pipeline-parallel", "gpu", "moe", "troubleshooting"]
series: ["单节点离线推理平台"]
description: "为了用上第三张卡上 PP3，换了五种 mamba 缓存与 CUDA Graph 组合，全部以引擎崩溃收场。记录每一次的边界和死法，以及为什么 TP+PP 也是死路。"
---

> 系列「单节点离线推理平台」之二。上一篇：[架构与容量核算](/posts/llm-serving-stack-capacity/)。

## 结论先行

1. **TP3 在结构上不可能**：模型 `num_key_value_heads = 2`，TP 必须整除 KV head 数，2÷3 不成立。
2. **PP3 在 vLLM 0.31.0 上系统性损坏**：五种 mamba 缓存 / CUDA Graph 组合全部以引擎崩溃收场，是引擎 bug，不是配置问题。
3. **生产答案是 TP2**，第三张卡跑检索管线。第四张卡到位后上 TP4，不要 TP+PP。

下面是把这三条结论试出来的完整过程。

## 起因：第三张卡的用途

三张 16G 卡，模型 35B。直觉上「三张一起上」应该比「两张」强，至少 KV 池能大 50%。

但 TP3 这条路从一开始就被模型结构堵死了：

```text
Qwen3.6-35B-A3B 的 num_key_value_heads = 2
vLLM 要求 tensor parallel size 必须整除 KV head 数
2 ÷ 3 不是整数 → TP3 直接报错，起不来
```

能整除的只有 **TP2**（2÷2）和 **TP4**（等第四张卡）。三张卡想吃满，只剩 **PP3（pipeline parallel）** 一条路——PP 切的是层，不切 KV head。PP 绕开了 KV head 数量的限制，但引入了另一类问题，后面会看到。

## 阶段一：PP3 能跑，而且容量翻倍

先把账算清楚。同一模型、同一量化、同一批 prompt 的实测：

| 指标 | TP2（2 卡） | PP3 全图 | PP3 + piecewise | PP3 + eager |
|---|---|---|---|---|
| 单流 decode | **159 tok/s** | 94 tok/s | **70 tok/s** | 15 tok/s |
| 并发 2 聚合 | ~160 tok/s | 161 tok/s | **107 tok/s** | 27.7 tok/s |
| 并发 3 聚合 | 199~292 tok/s | 148 tok/s | 102.5 tok/s | 23.9 tok/s |
| 4k prefill | ~8k tok/s | — | **9.3k tok/s** | — |
| 首 token（TTFT） | 0.13~0.2s | 0.14s | **1.0s** | ~1s |
| 短问答延迟 | 0.15~0.24s | 0.31s | **0.31~0.40s** | 17s+ |
| KV 池 | 299,876 token | 876k | **724,867 token** | 875,799 token |
| 256K 会话并发 | 1.14 路 | 3.34 路 | **2.77 路** | 3.34 路 |
| 稳定性 | ✅ | ❌ Xid 31 | ✅ 20/20 | ✅ |

一句话总结：**PP3 用 56% 的 decode 速度，换 2.4 倍的 KV 容量和 2.4 倍的并发会话数。**

对一个「长文档 RAG + 少量并发」的场景，这个交换有吸引力，所以第一阶段我们真的打算上 PP3。

### 全图捕获会触发 Xid 31

默认（全图 capture）配置下，一次病态输入直接把引擎打死：

- **触发输入**：约 4000 token 的**随机 UUID 文本**（token 分布极不自然）+ `max_tokens=8`
- **现象**：HTTP 500 → GPU 上下文污染 → 服务进程退出 → k8s 自动重建 Pod
- **Xid 31 含义**：GPU 内存页错误，通常是内核越界访问（应用侧 bug），不是硬件故障

改成 `{"cudagraph_mode": "piecewise"}` 后不再复现，20 次 4k 自然中文 prompt 全过。当时我们以为问题解决了。

**这是第一个误判**：piecewise 只是把触发条件推远了，不是修好了。

## 阶段二：长 prompt 一来，五种配置全崩

真正的分界线出现在长 prompt 上。先是这个报错，引擎在 worker 里抛出形状不匹配后直接退出：

```text
RuntimeError: Worker failed with error 'The size of tensor a (10480) must match
the size of tensor b (795) at non-singleton dimension 0'
```

调用栈指向 `core.py → run_busy_loop → step_with_batch_queue → multiproc_executor → Worker_PP0`。

注意这**不是** GPU 越界，是纯软件层的张量形状不一致。之前观察到的 Xid 31 只是崩溃之后的连带现象——引擎死了，清理阶段才报 GPU 错误。

### 复现边界

| prompt | 结果 |
|---|---|
| 3,896 token 自然中文 | ✅ 20/20 通过 |
| 5,276 token | ✅ 7,858 tok/s |
| 9,896 token | ✅ 11,783 tok/s |
| ~19k token 自然中文 | ❌ 崩 |
| ~28k token | ❌ 崩（此时引擎已死，属连带） |
| 10,480 token **随机 UUID 文本** | ❌ 崩（没到 16,384 的批次上限也崩） |

两类触发条件，同一个错误面：

1. **prompt 超过 `--max-num-batched-tokens`（当时 16384）** → 被切成多块 → PP 各级 mrope 位置数组长度对不上
2. **token 分布异常（大量 byte-fallback）** → 即使没超预算，mrope 构造出的位置数组与 token 数也不一致

共同点是：**PP 跨级传递时，token 序列长度与位置编码长度不一致。**

### 五种配置，五种死法

既然怀疑是 mamba 缓存与 CUDA Graph 的组合问题，那就把组合穷举一遍：

| 配置 | 边界 | 死法 |
|---|---|---|
| align + piecewise | ~10K | 块边界 tensor 错位（`10480 vs 795`） |
| none + piecewise | 一问就崩 | 矛盾配置（none 与前缀缓存语义冲突） |
| all + 32K 步长 | ~12K | GDN 内核工作区 OOM（需 198MB，仅剩 161MB） |
| **align + eager** | **~23K（最好成绩）** | 第 11 个块边界 illegal memory access |
| none + eager | ~12K+ | 28K prompt 空转 10 分钟后崩 |

补充几个排除项，避免后来的人重复试：

- **摘除 KV offloading connector 不改变结果**（不是 offload 的锅）
- **0.88 / 0.93 显存利用率只改变 OOM 阈值，不改变死法**（不是显存不够）
- 崩溃全部是「单个请求杀掉整个引擎」级别，没有一次是软降级

eager 是唯一能撑到 23K 的配置，代价是 decode 从 159 掉到 15 tok/s，约为 TP2 的十分之一。

## 根因：为什么偏偏是这个模型

同样的 PP 配置，换成密集模型或者纯 attention 模型大概率没事。踩坑的是这个模型的三个新特性，而它们各自都需要 PP 做额外的跨级簿记：

| 模型特性 | PP 下的额外簿记 |
|---|---|
| mrope（三向位置编码） | 位置数组需按块重建并带偏移，最易错位 |
| 混合线性注意力（30/40 层） | mamba state 需跨级演进，块边界必须精确对齐 |
| MoE（256 专家 / 8 激活） | 专家路由的 batch 维度需跨级一致 |

vLLM 0.31 对 `qwen3_5_moe` 的 PP 路径，大概率只覆盖了「单块 prefill」这一条分支，**分块分支根本没被测过**。

这也解释了为什么各种 mamba 缓存模式（align/none/all）都救不了：错不在缓存策略，在于「一次 prefill 被切成几块」这件事本身，在 PP 下没有被正确处理。

## 排除的岔路

**TP+PP 混合不要试。** 很自然会想到「2 张卡 TP + 1 张卡 PP」。不行，原因同上：只要有 PP 维度，mamba 跨级 bug 就原样复现，换多少张卡、怎么切都绕不过去。

**PP + MTP 投机解码不要开。** MTP 要求草稿 token 与主模型 token 严格对齐，与上面出问题的簿记逻辑同源，极可能撞同一类错误。等不切 token 序列的 TP4 再评估。

**换个小模型也不是解。** 试过一个 30B dense 候选：

| 维度 | 结果 |
|---|---|
| 质量（22 题盲评） | 20/22 = 90.9%（35B 为 95.5%） |
| 速度 | decode 53 tok/s、prefill ~1000 tok/s，分别约为 35B 的 1/3、1/10 |
| PP3 稳定性 | **同样内核崩溃**（`triton_red_fused` illegal access） |

dense 模型没有 MoE 的稀疏红利，速度、容量、质量三输，PP3 下同样崩。出局。

## 最终判决：回归 TP2

三种 PP 图配置、五种缓存组合、两个模型，全部失败。结论不是「再调调参数」，而是：**vLLM 0.31.0 对这套混合架构的 PP 路径是系统性损坏的，等上游修。**

定版参数：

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

两处和 PP3 时期不同、也最容易抄错的：

1. **没有 `--compilation-config`，回到默认全图捕获**。Xid 31 是 PP3 全图才有的问题，TP2 不存在；回归 TP2 后这个妥协一并撤销，不要再把 piecewise 当成「生产必备」。
2. **`--max-num-seqs 2`、`--max-num-batched-tokens 8192`**，不是 PP3 时代那套 3/16384——显存预算变了，批次和并发要跟着重算。

实测：**decode 133~159 tok/s、60K prompt 稳定通过、22 题盲评 95.5%、前缀缓存完整。**

## 第三张卡的正确用法

被 PP3 折腾掉的时间，最后换来一个结论：**第三张卡不该给 LLM，该给检索管线。**

| 用途 | 结果 |
|---|---|
| PP3 给 LLM | decode −56%，换来一个会崩的引擎 |
| 第三张卡给 MinerU + infinity | 检索从 44.6s → 0.12s，且与 LLM 完全隔离不抢显存 |

后者是数量级的改善，前者是数量级的退步。检索管线的部署见[第三篇](/posts/mineru-infinity-rag-gpu/)。

## 留给上游的材料

如果要提 issue，核心复现条件已经很清楚了：

> `--pipeline-parallel-size 3` + qwen3_5 混合架构（GDN 线性注意力 + mrope）+ chunked prefill，任何 mamba-cache-mode 下，prompt 超过约 10K token 必崩。

附五种配置的完整 traceback 和复现步骤。

## 教训

1. **先确认「结构上可行」再调参数**。TP3 起不来是 `num_key_value_heads=2` 决定的，不是配置问题，早半小时看模型 config 就能省下后面两天。
2. **「20/20 通过」不等于稳定**。piecewise 撑过 20 次 4k，我们以为赢了；真正的边界在 10K。测试样本的分布比次数重要。
3. **崩溃后的现象会骗人**。Xid 31 看着像硬件，实际是引擎死了之后的连带；根因是张量形状，诊断要顺着第一个报错走。
4. **同一个 bug 的排除项要记录**。摘 offload 不变、调 util 不变——这两条省掉了后面无数轮无效尝试。
5. **换模型不一定是解**。如果引擎的某条路径是坏的，换模型可能只是换一种崩法。

仓库：[github.com/wamudus/airgap-llm-serving-stack](https://github.com/wamudus/airgap-llm-serving-stack)

下一篇：[把检索管线从 CPU 挪到 GPU，44.6s → 0.12s](/posts/mineru-infinity-rag-gpu/)。
