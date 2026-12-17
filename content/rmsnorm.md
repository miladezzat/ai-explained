---
title: "RMSNorm: the normalization inside modern LLMs"
slug: rmsnorm
description: What RMSNorm is, how it simplifies LayerNorm by dropping the mean, why it is faster, and how LLaMA uses it for pre-normalization.
date: 2026-12-17
series: ai-explained
youtube: mRj_qU272iU
facebook: https://facebook.com/reel/1867702667873516
instagram: https://www.instagram.com/p/DhDLGaej2Lz/
tags: transformers, normalization, rmsnorm, layernorm, llm architecture, deep learning
---
LLaMA normalizes every layer with one step left out. **That step-saving layer is called RMSNorm.**

## Why normalize at all

Deep networks train more stably when the values flowing between layers stay in a predictable range. Transformers handle this with a normalization layer, and the classic choice is LayerNorm.

LayerNorm does two things to a layer's inputs: it subtracts their mean (re-centering), then divides by their standard deviation (re-scaling), and finally applies a learned gain and shift.

## The cost

Computing those statistics is not free. In [Root Mean Square Layer Normalization](https://arxiv.org/abs/1910.07467) (NeurIPS 2019), Biao Zhang and Rico Sennrich note that "the computational overhead introduced by LayerNorm makes these improvements expensive and significantly slows the underlying network, e.g. RNN in particular."

The paper says LayerNorm's success was attributed to two properties: re-centering and re-scaling invariance. The authors asked whether both are needed: "we hypothesize that re-centering invariance in LayerNorm is dispensable."

## How RMSNorm works

RMSNorm "simplifies LayerNorm by totally removing the mean statistic." It divides each input by the root mean square of the layer's inputs, then multiplies by a learned gain:

```
RMS(a) = sqrt( (1/n) · Σ a_i² )
ā_i    = a_i / RMS(a) · g_i
```

Root mean square means: square every value, average them, take the square root. There is no mean subtraction and no second statistic.

According to the paper, this still gives the model "re-scaling invariance property and implicit learning rate adaptation ability." Re-scaling invariance means that if you scale all the inputs up or down by the same positive factor, the output stays the same, because the RMS scales by exactly that factor too.

### Results

The authors report that RMSNorm "reduces the running time by 7%∼64% on different models," and that "RMSNorm achieves comparable performance against LayerNorm."

They also tried partial RMSNorm (pRMSNorm), which estimates the RMS from only part of the inputs, as little as 6.25% of them.

## RMSNorm in LLaMA

Meta's [LLaMA](https://arxiv.org/abs/2302.13971) paper (2023) lists it under pre-normalization: "To improve the training stability, we normalize the input of each transformer sub-layer, instead of normalizing the output. We use the RMSNorm normalizing function, introduced by Zhang and Sennrich (2019)." The same paper's other architecture changes include [SwiGLU](https://ai.miladezzat.com/swiglu/) and [RoPE](https://ai.miladezzat.com/rope-positional-encoding/).

## Tip

General practice: RMSNorm is usually a drop-in swap for LayerNorm in a transformer block, but it changes what the layer can represent (no learned shift and no re-centering). Compare training curves before and after, rather than assuming the results carry over unchanged.

> Skip the mean, keep the scale.

## Sources

- [Zhang and Sennrich, "Root Mean Square Layer Normalization" (NeurIPS 2019, arXiv 1910.07467)](https://arxiv.org/abs/1910.07467)
- [Touvron et al., "LLaMA: Open and Efficient Foundation Language Models" (arXiv 2302.13971, 2023)](https://arxiv.org/abs/2302.13971)
