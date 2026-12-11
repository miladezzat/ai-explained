---
title: Ring attention: million-token context across GPUs
slug: ring-attention
description: How Ring Attention splits one long sequence across many devices, passes key-value blocks around a ring while computing, and keeps attention exact with context that grows with device count.
date: 2026-12-11
series: ai-explained
youtube: 6rtKrJDYfjc
facebook: https://facebook.com/reel/1526772566036247
instagram: https://www.instagram.com/p/DgzSn8sDTOA/
tags: llm, transformers, attention, long context, distributed training
---
One GPU can't hold attention for a million tokens. **So pass the keys around a ring.**

## The memory wall

As general practice, the usual ways of spreading a model over many GPUs split the weights or the batch. They don't help when a single sequence is too long for one device's memory. Ring Attention splits the sequence itself.

## The paper

In 2023, Hao Liu, Matei Zaharia and Pieter Abbeel at UC Berkeley published [Ring Attention with Blockwise Transformers for Near-Infinite Context](https://arxiv.org/abs/2310.01889). It "leverages blockwise computation of self-attention and feedforward to distribute long sequences across multiple devices while fully overlapping the communication of key-value blocks with the computation of blockwise attention."

## How the ring works

1. **Split.** The sequence is cut into blocks, and "each host holds one query block."
2. **Pass.** The hosts form a ring: "each host sends key-value blocks to the next host while receives key-value blocks from the preceding host."
3. **Compute while waiting.** While a key-value block is in transit, each host computes attention between its own queries and the keys and values it currently holds.
4. **One lap.** After the blocks have gone all the way around, every query block has seen every key.

To combine the partial results correctly, the [reference JAX code](https://github.com/haoliuhl/ringattention) carries a running `max_score`, `numerator` and `denominator` through each step, then returns `numerator / denominator`. That keeps the softmax exact rather than approximated. The rotation itself is a `lax.ppermute` to the next device inside a `lax.scan` over the ring.

## The catch: hide the transfer

The trick only works if communication can hide behind computation. In the paper's words: "As long as block computations take longer than block transfers, overlapping these processes results in no added overhead." Formally, the block size must be at least the device's FLOPS divided by the bandwidth between hosts. Blocks that are too small leave devices waiting on the network.

## What it buys

- Sequences "up to device count times longer than those achievable by prior memory-efficient Transformers, without resorting to approximations or incurring additional communication and computation overheads."
- The paper says it "enables the training of sequences that exceed 100 million in length," and puts that at "more than 500 times longer sequence than prior memory efficient state-of-the-arts."
- The repo notes that Ring Attention "is utilized in Large World Model (LWM) for million-length vision-language training."

## When to use it

General practice: reach for ring-style sequence parallelism when one training or inference sequence won't fit on one device. For ordinary prompt lengths, single-device attention with a fused kernel like [FlashAttention](https://ai.miladezzat.com/flash-attention/) is simpler and has no network to wait on.

## Takeaway

> Split the sequence, pass the keys.

## Sources

- Liu, Zaharia, Abbeel, [Ring Attention with Blockwise Transformers for Near-Infinite Context](https://arxiv.org/abs/2310.01889) (2023)
- [haoliuhl/ringattention](https://github.com/haoliuhl/ringattention) (README and `ringattention_jax.py`)
- [Large World Model](https://largeworldmodel.github.io/)
