---
title: "Mixture of depths: letting tokens skip transformer layers"
slug: mixture-of-depths
description: How Mixture-of-Depths routes only the top-k tokens through each block, keeps a static compute graph, and saves FLOPs without losing quality.
date: 2026-12-15
series: ai-explained
youtube: yrhjxeJCgyY
facebook: https://facebook.com/reel/2289209625277919
instagram: https://www.instagram.com/p/Dg9lrP-iayZ/
tags: transformers, mixture of depths, conditional computation, efficiency, llm
---
Why should every token get the same amount of compute? **Mixture of depths lets tokens skip layers.**

## The problem

In 2024, researchers at Google DeepMind (Raposo, Ritter, Richards et al.) published [Mixture-of-Depths: Dynamically allocating compute in transformer-based language models](https://arxiv.org/abs/2404.02258). Their starting point: "transformer models expend the same amount of compute per token in a forward pass," even though some tokens need far less work than others.

## How it works

Mixture of depths (MoD) adds a "per-block router to emit a scalar weight for each token." In each routed block:

1. The router scores every token.
2. Only the top-k tokens by score go through the block's self-attention and MLP.
3. The rest "pass it through a residual connection (remaining unchanged and saving compute)."

The router's score also multiplies the block's output. That "puts the router weights along the 'gradient path'," so the router learns which tokens to send through from the normal language modeling loss.

## Static shapes

Because k is chosen in advance, the method "uses a static computation graph with known tensor sizes, unlike other conditional computation techniques." That matters on GPUs and TPUs, which run best when shapes are predictable.

The authors "found that it is best to use 12.5% capacity blocks, every other block." In those blocks, 87.5% of tokens take the shortcut.

## Not early exit

MoD is different from early exit, where a token stops being processed after some layer. "In MoD, unlike in early-exit methods, a token can skip middle layers, then be updated via self-attention with tokens that that have gone through all the middle layers."

## Results

The paper reports that MoD "improves upon vanilla transformers by as much as 1.5% on the final log probability training objective for equivalent training FLOPs," while using "a fraction of the FLOPs (upwards of 50%) per forward pass." One MoD model was "upwards of 60% faster to step during training" than its isoFLOP-optimal baseline.

## The catch: sampling

Top-k routing looks at the whole sequence. A token's route "depends on the values of the routing weights for tokens that come after it, which we don't have access to when autoregressively sampling." The authors offer two fixes: an auxiliary loss, or "a small auxiliary MLP predictor (akin to a second router)" that learns to guess whether a token will be in the top-k. That predictor "quickly achieves 99% accuracy."

## Combining with mixture of experts

"The MoD technique can be naturally integrated with MoE models (together comprising MoDE models)." Where mixture of experts chooses *which* MLP a token uses, mixture of depths chooses *whether* a token uses a block at all.

## Tip

General practice: treat capacity like a dial. Lower capacity saves more compute but, as the paper notes, performance degrades past a point, so measure quality on your own tasks before pushing it down.

> Spend compute where it counts, and let tokens skip the rest.

## Sources

- [Raposo et al., "Mixture-of-Depths: Dynamically allocating compute in transformer-based language models" (arXiv 2404.02258, 2024)](https://arxiv.org/abs/2404.02258)
