---
title: "Gradient checkpointing: trading compute for GPU memory"
slug: gradient-checkpointing
description: How gradient checkpointing drops stored activations and recomputes them in the backward pass, from sublinear memory in 2016 to selective recomputation for huge transformers.
date: 2026-12-16
series: ai-explained
youtube: 8eyXS667ymM
facebook: https://facebook.com/reel/2729556227457075
instagram: https://www.instagram.com/p/DhALNPEFP1M/
tags: training, gradient checkpointing, activation recomputation, gpu memory, transformers
---
Your model fits on the GPU, but training runs out of memory. **Gradient checkpointing trades compute for memory.**

## Why training needs so much memory

During the forward pass, training keeps the activations of every layer, because the backward pass needs them to compute gradients. As general practice, that memory grows with model depth, batch size and sequence length, and it is often what pushes a training run past the GPU's limit even when the weights fit.

## The idea

Gradient checkpointing (also called activation checkpointing or recomputation) keeps only some activations and recomputes the rest when the backward pass needs them.

In 2016, Tianqi Chen, Bing Xu, Chiyuan Zhang and Carlos Guestrin described the method in [Training Deep Nets with Sublinear Memory Cost](https://arxiv.org/abs/1604.06174). Their plan is to "drop some of the intermediate results, and recover them from an extra forward computation when needed":

1. "The neural network is divided into several segments."
2. "The algorithm only remembers the output of each segment."
3. During backpropagation, each segment's forward pass is run again to rebuild its activations.

With about √n segments for an n-layer network, the method "costs O(sqrt(n)) memory to train a n layer network, with only the computational cost of an extra forward pass per mini-batch." The paper's headline example: it can "reduce the memory cost of a 1,000-layer deep residual network from 48G to 7G with only 30 percent additional running time cost." Going further, "the memory consumption can be reduced to O(log n) with as little as O(n log n) extra cost for forward computation."

## In PyTorch

PyTorch ships this as [torch.utils.checkpoint](https://docs.pytorch.org/docs/2.1/checkpoint.html). The docs (version 2.1) describe it plainly: "Activation checkpointing is a technique that trades compute for memory." Inside a checkpointed block, the forward pass "omits saving tensors for backward and recomputes them during the backward pass."

Recomputing a block that uses randomness could give different results, so "by default, checkpointing includes logic to juggle the RNG state such that checkpointed passes making use of RNG (through dropout for example) have deterministic output." The same docs recommend `use_reentrant=False`.

## Selective recomputation at scale

Recomputing everything is not free. NVIDIA's [Reducing Activation Recomputation in Large Transformer Models](https://arxiv.org/abs/2205.05198) (Korthikanti et al., 2022) reports: "we observe 30-40% execution time overhead when full activation recomputation is used."

Their answer is **selective activation recomputation**: "checkpoint and recompute only parts of each transformer layer that take up a considerable amount of memory but are not computationally expensive to recompute." In attention, those are the QKᵀ product, the softmax, the softmax dropout and the attention over V. The big weight matrix multiplications keep their activations.

Combined with sequence parallelism, the paper says this "reduces activation memory by 5x, while reducing execution time overhead from activation recomputation by over 90%." Training a 530 billion parameter model on 2,240 GPUs, they reached "a Model Flops Utilization of 54.2%, which is 29% faster than the 42.1% we achieve using recomputation."

## Tip

General practice: reach for checkpointing when activations, not weights, are the memory problem, for example with long sequences. Checkpoint whole transformer blocks first, measure the slowdown, and use the freed memory for a bigger batch or longer context if that wins back the time.

> Save the memory, spend a little compute.

## Sources

- [Chen, Xu, Zhang, Guestrin, "Training Deep Nets with Sublinear Memory Cost" (arXiv 1604.06174, 2016)](https://arxiv.org/abs/1604.06174)
- [Korthikanti et al., "Reducing Activation Recomputation in Large Transformer Models" (arXiv 2205.05198, 2022)](https://arxiv.org/abs/2205.05198)
- [PyTorch 2.1 documentation: torch.utils.checkpoint](https://docs.pytorch.org/docs/2.1/checkpoint.html)
