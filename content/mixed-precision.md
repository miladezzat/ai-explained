---
title: "Mixed precision training: half the bits, same accuracy"
slug: mixed-precision
description: How mixed precision training stores weights, activations and gradients in FP16, and the three tricks (FP32 master weights, loss scaling, FP32 accumulation) that keep accuracy intact.
date: 2026-12-17
series: ai-explained
youtube: N0d2uKKRui0
facebook: https://facebook.com/reel/1188928990316194
instagram: https://www.instagram.com/p/DhD1lfxCRDN/
tags: deep learning, training, mixed precision, fp16, gpu, pytorch
---
Train in half precision and memory nearly halves. **But tiny gradients can vanish to zero.** Mixed precision training is the set of tricks that gets you the first without the second.

## Single vs half precision

Neural networks usually train in 32-bit floating point (FP32, single precision). Half precision (FP16) uses 16 bits: less memory, and much faster math. According to the paper below, half-precision math throughput on recent GPUs is "2× to 8× higher than for single-precision."

## The paper

In 2017, researchers at NVIDIA and Baidu Research published [Mixed Precision Training](https://arxiv.org/abs/1710.03740) (Micikevicius et al.). In their method, "weights, activations, and gradients are stored in IEEE half-precision format," which "nearly halves memory requirements," and they report training "without losing model accuracy or having to modify hyper-parameters."

The catch is FP16's narrow range: its largest value is 65,504, and "any value whose magnitude is smaller than 2^-24 becomes zero in FP16." Three techniques handle this.

### 1. An FP32 master copy of the weights

The optimizer keeps "a single-precision copy of weights that accumulates the gradients after each optimizer step," and that copy "is rounded to half-precision for the forward- and back-propagation."

Why? Weight updates (gradients multiplied by the learning rate) can "become too small to be represented in FP16." And when "the ratio of the weight value to the weight update is very large," adding the small update to the large weight in FP16 can lose it entirely.

### 2. Loss scaling

Small gradient values can fall below FP16's range during backprop. The fix is "loss-scaling to preserve gradient values with small magnitudes": multiply the loss by a factor before backpropagation, so every gradient is scaled up by the chain rule, then unscale the weight gradients before the update. The paper used "scaling factors ranging from 8 to 32K" depending on the model.

### 3. FP32 accumulation

For large sums, such as dot products in matrix multiplies, the hardware multiplies in FP16 but "accumulates the partial products into an FP32 value, which is converted to FP16 before writing to memory."

### Speed

For networks limited by memory or arithmetic bandwidth, the authors expected "2-6x speedups compared to FP32 implementations"; latency-limited workloads gain less.

## Mixed precision in PyTorch

Today frameworks automate it. In [PyTorch's torch.amp](https://docs.pytorch.org/docs/stable/amp.html), `torch.autocast` runs "some operations" in `torch.float32` and others in a lower precision type such as `float16` or `bfloat16`. For float16, "gradient scaling multiplies the network's loss(es) by a scale factor" to prevent underflow, using `GradScaler`.

## Tip

General practice: on GPUs that support it, bfloat16 is often used instead of FP16 because it keeps FP32's exponent range, so loss scaling is usually unnecessary. It has fewer mantissa bits, so precision per value is lower; check your training curves when you switch. Related reading: [FlashAttention](https://ai.miladezzat.com/flash-attention/).

> Compute in half, keep the master in full.

## Sources

- [Micikevicius et al., "Mixed Precision Training" (arXiv 1710.03740)](https://arxiv.org/abs/1710.03740)
- [PyTorch documentation: Automatic Mixed Precision package, torch.amp](https://docs.pytorch.org/docs/stable/amp.html)
