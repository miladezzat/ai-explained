---
title: Linear attention: transformers as RNNs
slug: linear-attention
description: How linear attention replaces softmax with a kernel feature map to cut attention cost from quadratic to linear, why it turns a transformer into an RNN, and why models now mix it with softmax.
date: 2026-12-09
series: ai-explained
youtube: jmvwPHhd8zM
facebook: https://facebook.com/reel/1176293581545662
instagram: https://www.instagram.com/p/DgvP7wwFFWx/
tags: llm, transformers, architecture, long context, inference
---
Double the text, and standard attention does four times the work. **Linear attention tries to fix that.**

## Why attention is quadratic

Softmax attention compares every token with every other token, so its cost grows with the square of the sequence length. As the 2020 paper [Transformers are RNNs](https://arxiv.org/abs/2006.16236) (Katharopoulos, Vyas, Pappas and Fleuret, ICML 2020) puts it, "due to their quadratic complexity, with respect to the input's length, they are prohibitively slow for very long sequences."

## Swap softmax for a kernel

The paper's idea is to "express the self-attention as a linear dot-product of kernel feature maps." Softmax attention scores a query and a key with the exponential of their dot product. Linear attention instead applies a feature map φ to queries and keys and uses φ(q)·φ(k). The only requirement is that the similarity "be non-negative," so the authors' library uses a simple map by default: `elu(x) + 1`.

## The matrix trick

Once the scores are a plain dot product, you can reorder the math. Instead of computing (QKᵀ)V, which builds an N×N table, you compute Q(KᵀV), which never does. The paper uses "the associativity property of matrix products to reduce the complexity from" O(N²) to O(N). Twice the text means about twice the work.

## It is an RNN

For generation, the same trick works step by step. The model keeps a running state (a sum of φ(k)vᵀ) and updates it one token at a time, "similar to a recurrent neural network." The authors describe "causal masking with linear complexity and constant memory," so there is no growing KV cache.

The paper reports that linear transformers "achieve similar performance to vanilla transformers and they are up to 4000x faster" on autoregressive prediction of very long sequences. Even the small example in their [fast-transformers library](https://github.com/idiap/fast-transformers) shows the gap: 144 ms with softmax versus 68 ms with linear attention on a GTX 1080 Ti.

## The catch

A fixed-size state has to compress everything the model has seen, so exact recall over long text, such as copying a specific detail from far back, is harder than with full softmax attention (general practice).

## Hybrids

That is why newer models mix both kinds of attention. [MiniMax-Text-01](https://github.com/MiniMax-AI/MiniMax-01) uses a hybrid where "a softmax attention is positioned after every 7 lightning attention" layers. Its paper describes lightning attention as "an I/O-aware implementation of a linear attention." The model's training context "extends to 1 million tokens, and it can handle up to 4 million tokens during inference."

## When to use it

Reach for linear or hybrid attention when contexts are very long, and test recall-heavy tasks before you switch (general practice).

Linear cost, fixed memory. Mind the recall.

## Sources

- Katharopoulos et al., [Transformers are RNNs: Fast Autoregressive Transformers with Linear Attention](https://arxiv.org/abs/2006.16236) (ICML 2020, [PMLR](https://proceedings.mlr.press/v119/katharopoulos20a.html))
- [fast-transformers](https://github.com/idiap/fast-transformers) (Idiap, the authors' library)
- MiniMax, [MiniMax-01: Scaling Foundation Models with Lightning Attention](https://arxiv.org/abs/2501.08313v1) ([GitHub](https://github.com/MiniMax-AI/MiniMax-01))
