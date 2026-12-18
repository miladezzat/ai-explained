---
title: "FSDP: training models too big for one GPU"
slug: fsdp
description: How Fully Sharded Data Parallel splits parameters, gradients and optimizer states across GPUs, the ZeRO stages it builds on, and what it costs in communication.
date: 2026-12-18
series: ai-explained
youtube: aIOhECf0tmI
facebook: https://facebook.com/reel/1508725533922883
instagram: https://www.instagram.com/p/DhFUL86D3he/
tags: distributed training, fsdp, zero, pytorch, gpu, deep learning
---
A 1.5 billion parameter model needs at least 24 GB of GPU memory just for its training states, **before counting activations.** Fully Sharded Data Parallel (FSDP) is how PyTorch trains models that don't fit that way.

## The problem with plain data parallel

In classic data parallel training, every GPU holds a full copy of the model, its gradients and its optimizer states, and processes a different slice of the batch. The [ZeRO paper](https://arxiv.org/abs/1910.02054) puts it bluntly: data parallelism "replicates the entire model states across all data parallel process resulting in redundant memory consumption."

How much memory? With [mixed precision](https://ai.miladezzat.com/mixed-precision/) and the Adam optimizer, ZeRO counts 16 bytes per parameter: 2 for FP16 weights, 2 for FP16 gradients, and 12 for the optimizer (an FP32 copy of the weights, momentum and variance). For GPT-2 with 1.5 billion parameters, that is "a memory requirement of at least 24GB."

## ZeRO: stop storing everything everywhere

In 2019, Samyam Rajbhandari and colleagues at Microsoft proposed ZeRO (Zero Redundancy Optimizer), which partitions these states across the data parallel GPUs in three stages:

1. **Optimizer states** sharded: "4x memory reduction, same communication volume as DP."
2. **Plus gradients**: "8x memory reduction, same communication volume as DP."
3. **Plus parameters**: "Memory reduction is linear with DP degree." For example, "splitting across 64 GPUs (N_d = 64) will yield a 64x memory reduction" of model states.

Stage 3 has a price: "a modest 50% increase in communication volume."

## FSDP in PyTorch

PyTorch's version is described in [PyTorch FSDP: Experiences on Scaling Fully Sharded Data Parallel](https://arxiv.org/abs/2304.11277) (Zhao et al., PVLDB 2023). The authors write that it "is motivated by the ZeroRedundancyOptimizer technique from DeepSpeed but with a revised design and implementation."

How it works:

- **Units.** "FSDP decomposes the model instance into smaller units and handles each unit independently." Each GPU keeps only its shard of each unit's parameters, gradients and optimizer states.
- **All-gather.** Before a unit computes, FSDP gathers the unsharded parameters from its peers, then frees the peer shards afterwards. Only one unit is materialized at a time.
- **Reduce-scatter.** In the backward pass, FSDP "launches ReduceScatter to reduce and shard gradients," so each GPU ends up with only the gradient shard it owns.
- **Overlap.** To hide the extra traffic, FSDP overlaps "communication with computation through operation reordering and parameter prefetching."

The paper reports "comparable performance to Distributed Data Parallel while providing support for significantly larger models with near-linear scalability in terms of TFLOPS," in experiments with up to 512 A100 GPUs.

## Tip

General practice: sharding helps model states, not activations. If memory is still tight after FSDP, combine it with [gradient checkpointing](https://ai.miladezzat.com/gradient-checkpointing/) and mixed precision before reaching for more GPUs.

> Every GPU holds a slice, and gathers the rest on demand.

## Sources

- [Rajbhandari, Rasley, Ruwase, He, "ZeRO: Memory Optimizations Toward Training Trillion Parameter Models" (arXiv 1910.02054)](https://arxiv.org/abs/1910.02054)
- [Zhao et al., "PyTorch FSDP: Experiences on Scaling Fully Sharded Data Parallel" (PVLDB 16(12), 2023, arXiv 2304.11277)](https://arxiv.org/abs/2304.11277)
