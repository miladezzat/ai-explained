---
title: "SwiGLU: the gated activation inside modern LLMs"
slug: swiglu
description: What SwiGLU is, how it gates the transformer feed-forward block, why it uses three matrices and a two-thirds hidden size, and how it ended up in LLaMA.
date: 2026-12-17
series: ai-explained
youtube: ptIWlgwns-w
facebook: https://facebook.com/reel/1866934331308124
instagram: https://www.instagram.com/p/DhCxE16JT8F/
tags: transformers, activation functions, swiglu, llm architecture, deep learning
---
Most modern LLMs share one small change in every layer. **It is called SwiGLU.**

## The feed-forward block

Each transformer layer has a feed-forward block (FFN): it expands each token's vector, applies an activation function, then projects it back down. The classic choice of activation is ReLU, max(0, x), which simply zeroes out negative values.

## Gated linear units

In 2016, Yann Dauphin, Angela Fan, Michael Auli and David Grangier introduced gated linear units (GLU) in [Language Modeling with Gated Convolutional Networks](https://arxiv.org/abs/1612.08083) (ICML 2017). A GLU takes two linear projections of the same input and multiplies them element by element, with one of them first passed through a sigmoid, so it acts as a gate. The authors argued that "our gated linear units reduce the vanishing gradient problem for deep architectures by providing a linear path for the gradients while retaining non-linear capabilities."

## GLU variants in the Transformer

In 2020, Noam Shazeer tested GLUs inside the Transformer FFN in [GLU Variants Improve Transformer](https://arxiv.org/abs/2002.05202). He swapped the sigmoid for other functions and named the results ReGLU (ReLU), GEGLU (GELU), SwiGLU (Swish) and Bilinear (no activation).

**Swish** is defined as Swish_β(x) = x·σ(βx). With β = 1 it is x times the sigmoid of x: a smooth curve that, unlike ReLU, lets small negative values through.

The SwiGLU feed-forward block is:

```
FFN_SwiGLU(x, W, V, W2) = (Swish_1(xW) ⊗ xV) W2
```

Swish of one projection gates a second projection, and a third matrix projects back. "All of these layers have three weight matrices, as opposed to two for the original FFN." To keep parameters and compute equal, Shazeer reduced the hidden size "by a factor of 2/3," from 3072 to 2048 units in his T5 setup.

### Results

On T5 pre-training, log-perplexity after 524,288 steps fell from 1.677 with ReLU to 1.636 with SwiGLU (GEGLU was close at 1.633). "The GEGLU and SwiGLU variants produce the best perplexities," and on fine-tuning tasks (GLUE, SuperGLUE, SQuAD), "while the results are noisy, the new GLU-variants perform best on most of the tasks."

Why does it work? The paper's famous last line: "We offer no explanation as to why these architectures seem to work; we attribute their success, as all else, to divine benevolence."

## SwiGLU in LLaMA

In 2023, Meta's [LLaMA](https://arxiv.org/abs/2302.13971) paper listed it among its architecture changes, crediting PaLM for the idea: "We replace the ReLU non-linearity by the SwiGLU activation function, introduced by Shazeer (2020) to improve the performance." It used the same two-thirds trick for the hidden size: "We use a dimension of 2/3 4d instead of 4d as in PaLM." Other choices in that list, like [RoPE](https://ai.miladezzat.com/rope-positional-encoding/), have their own explainers.

## Tip

General practice: if you swap ReLU or GELU for SwiGLU in your own model, remember the third matrix. Scale the hidden size by about two thirds, or your feed-forward block grows by half and you are no longer comparing like with like.

> A gate, a Swish, and one extra matrix.

## Sources

- [Shazeer, "GLU Variants Improve Transformer" (arXiv 2002.05202, 2020)](https://arxiv.org/abs/2002.05202)
- [Dauphin, Fan, Auli, Grangier, "Language Modeling with Gated Convolutional Networks" (ICML 2017, arXiv 1612.08083)](https://arxiv.org/abs/1612.08083)
- [Touvron et al., "LLaMA: Open and Efficient Foundation Language Models" (arXiv 2302.13971, 2023)](https://arxiv.org/abs/2302.13971)
