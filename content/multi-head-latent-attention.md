---
title: Multi-head latent attention: DeepSeek's KV cache trick
slug: multi-head-latent-attention
description: How multi-head latent attention (MLA) compresses keys and values into one small latent vector per token, why it needs decoupled RoPE, and how much KV cache it saves in DeepSeek-V2 and V3.
date: 2026-12-10
series: ai-explained
youtube: nvu6T_R4w_g
facebook: https://facebook.com/reel/1822638885524740
instagram: https://www.instagram.com/p/DgxJctiiUL2/
tags: llm, transformers, architecture, inference, kv cache
---
Long chats fill GPU memory with cached keys and values. **Multi-head latent attention (MLA) shrinks that cache.**

## The KV cache problem

During generation, every attention layer stores the keys and values of every past token so they don't have to be recomputed. That KV cache grows with every token you add, and for long contexts it often becomes the main memory cost of serving a model (general practice).

Grouped-query attention (GQA) and multi-query attention (MQA) shrink it by sharing keys and values across heads. The [DeepSeek-V2 paper](https://arxiv.org/abs/2405.04434) puts the trade-off plainly: "They require a smaller magnitude of KV cache, but their performance does not match MHA."

## The idea: cache a latent, not the heads

DeepSeek-V2 introduced MLA in 2024. In the paper's words, "MLA guarantees efficient inference through significantly compressing the Key-Value (KV) cache into a latent vector."

- **Compress.** "The core of MLA is the low-rank joint compression for keys and values to reduce KV cache." Each token's hidden state is projected down into one small vector that stands for both its keys and its values.
- **Cache only that.** "During inference, MLA only needs to cache" this compressed vector, not separate keys and values for every head.
- **Absorb the up-projection.** The matrix that would expand the latent back into keys can be folded into the query projection. The paper notes that "W^UK can be absorbed into W^Q," so "we even do not need to compute keys and values out for attention."

## The RoPE snag

Rotary position embeddings get in the way: the paper says "RoPE is incompatible with low-rank KV compression." DeepSeek's fix is a "decoupled RoPE strategy that uses additional multi-head queries and a shared key" to carry position information. That small shared RoPE key is cached next to the latent.

## How small is the cache?

The [DeepSeek-V3 inference code](https://github.com/deepseek-ai/DeepSeek-V3) makes this concrete. Its 671B config sets `n_heads` to 128, `kv_lora_rank` (the latent size) to 512 and `qk_rope_head_dim` to 64. In its default "absorb" mode, `model.py` keeps only two buffers per layer: `kv_cache` with 512 numbers per token and `pe_cache` with 64.

Our own arithmetic from that config: caching full keys (128 heads × 192 dims) and values (128 heads × 128 dims) would take 40,960 numbers per token per layer. MLA stores 576, about 70 times fewer.

The paper's own comparison: its KV cache "is equal to GQA with only 2.25 groups, but its performance is stronger than MHA." It reports that "MLA achieves better performance than MHA, but requires a significantly smaller amount of KV cache."

## What it bought DeepSeek

The [DeepSeek-V2 README](https://github.com/deepseek-ai/DeepSeek-V2) says the model "comprises 236B total parameters, of which 21B are activated for each token." Compared with DeepSeek 67B, it "saves 42.5% of training costs, reduces the KV cache by 93.3%, and boosts the maximum generation throughput to 5.76 times." Those numbers cover the whole V2 design, which also uses a mixture-of-experts feed-forward layer, not MLA alone.

DeepSeek-V3 kept the design: it "adopts Multi-head Latent Attention (MLA) and DeepSeekMoE architectures, which were thoroughly validated in DeepSeek-V2." Its README also notes that SGLang "supports MLA optimizations."

## When it matters

General practice: when you serve long contexts, KV cache size limits how many requests fit in a batch. Before you size hardware, check whether your model uses MLA, grouped-query attention or full multi-head attention, because the cache per token can differ by an order of magnitude.

## Takeaway

> Cache the latent, not every head.

## Sources

- DeepSeek-AI, [DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model](https://arxiv.org/abs/2405.04434) (2024)
- [DeepSeek-V2 on GitHub](https://github.com/deepseek-ai/DeepSeek-V2)
- [DeepSeek-V3 on GitHub](https://github.com/deepseek-ai/DeepSeek-V3) (README, `inference/configs/config_671B.json`, `inference/model.py`)
