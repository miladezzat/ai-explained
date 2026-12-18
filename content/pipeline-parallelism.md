---
title: "Pipeline parallelism: GPUs as an assembly line"
slug: pipeline-parallelism
description: How pipeline parallelism splits a model's layers across GPUs, why micro-batches fix idle stages, what the pipeline bubble costs, and how GPipe and Megatron-LM schedule the work.
date: 2026-12-18
series: ai-explained
youtube: me5L0ioJh6w
facebook: https://facebook.com/reel/1638232174271037
instagram: https://www.instagram.com/p/DhFv07PoXY5/
tags: distributed training, pipeline parallelism, gpipe, megatron-lm, gpu, deep learning
---
Your model has more layers than one GPU can hold. **So give each GPU a few of them.** That is pipeline parallelism: the layers are split into consecutive stages, and each stage lives on its own accelerator.

## The idle-GPU problem

Push one big batch through such a model naively and only one GPU works at a time. The last stage waits for the one before it, which waits for the one before that, and the rest sit idle. You have more memory, but not more speed.

## GPipe: micro-batches

In 2018, Google researchers published [GPipe](https://arxiv.org/abs/1811.06965) (Huang et al.). The model is partitioned into cells, and "each cell is then placed on a separate accelerator." The key idea is to split each mini-batch into smaller **micro-batches** and stream them through the stages, so while stage two works on micro-batch one, stage one already starts on micro-batch two.

Training stays synchronous: "gradients are accumulated across all micro-batches in a mini-batch and applied at the end of a mini-batch." As a result, "gradient updates using GPipe are consistent regardless of the number of partitions."

### The bubble

Some idle time remains while the pipeline fills at the start and drains at the end. GPipe calls this the bubble, with overhead O((K−1)/(M+K−1)) for K stages and M micro-batches, and the authors "found the bubble overhead to be negligible when M≥4×K."

### Saving memory

GPipe also uses re-materialization: "each accelerator only stores output activations at the partition boundaries," and recomputes the rest during the backward pass. This is the same trade as [gradient checkpointing](https://ai.miladezzat.com/gradient-checkpointing/).

With this, GPipe trained "a single 128-layer 6-billion-parameter multilingual Transformer model on 103 languages," and a 557-million-parameter AmoebaNet that reached 84.4% top-1 accuracy on ImageNet.

## Megatron-LM: better schedules

The 2021 paper [Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM](https://arxiv.org/abs/2104.04473) (Narayanan et al.) writes the bubble as a simple fraction: (p − 1) / m, where p is the number of pipeline stages and m the number of micro-batches. More micro-batches, smaller bubble.

- **1F1B.** The one-forward-one-backward schedule "limits the number of in-flight microbatches ... to the depth of the pipeline," so each stage stashes activations for at most p micro-batches instead of all m as in GPipe.
- **Interleaving.** Each device computes "multiple subsets of layers (called a model chunk)." This "reduces the bubble time by v," the number of chunks, but "the amount of communication also increases by v."

Combined with tensor and data parallelism, the authors trained a model with 1 trillion parameters "at 502 petaFLOP/s on 3072 GPUs."

## Tip

General practice: pipeline parallelism is usually one axis among several. It pairs naturally with [FSDP](https://ai.miladezzat.com/fsdp/) or data parallelism across nodes, and with tensor parallelism inside a node, where GPUs share fast links.

> Split the layers, stream the micro-batches.

## Sources

- [Huang et al., "GPipe: Efficient Training of Giant Neural Networks using Pipeline Parallelism" (arXiv 1811.06965)](https://arxiv.org/abs/1811.06965)
- [Narayanan et al., "Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM" (arXiv 2104.04473)](https://arxiv.org/abs/2104.04473)
