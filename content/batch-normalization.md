---
title: "Batch normalization: why normalizing each mini-batch speeds up training"
slug: batch-normalization
description: How batch normalization works, from mini-batch statistics and learned scale and shift to running stats at inference, and what really explains why it helps.
date: 2026-12-23
series: ai-explained
youtube: l980HAET-4Q
facebook: https://facebook.com/reel/1684145943457657
instagram: https://www.instagram.com/p/DhTRKvHmLZz/
tags: batch normalization, deep learning, training, pytorch, neural networks, ai explained
---
One layer type cut training steps 14 times on ImageNet. **That is batch normalization**, introduced by Sergey Ioffe and Christian Szegedy at Google in [Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift](https://arxiv.org/abs/1502.03167) (2015).

## The problem it set out to fix

As the earlier layers of a network learn, the inputs to the later layers keep shifting. The paper puts it this way: "the distribution of each layer's inputs changes during training, as the parameters of the previous layers change." The authors called this internal covariate shift.

## How it works

Batch norm normalizes each feature with the statistics of the current mini-batch:

```
x̂ = (x − μ_B) / √(σ²_B + ε)
y = γ · x̂ + β
```

Subtract the mini-batch mean, divide by the square root of the variance plus a small epsilon, then let two learned parameters, γ and β, "scale and shift the normalized value." Because γ and β can undo the normalization, the layer "can represent the identity transform," so normalizing never limits what the network can learn.

## What it bought

On a state-of-the-art ImageNet classifier, batch norm reached the same accuracy "with 14 times fewer training steps," and an ensemble reached 4.9% top-5 validation error (4.8% test), "exceeding the accuracy of human raters." The paper also says it "allows us to use much higher learning rates and be less careful about initialization," and that it "acts as a regularizer, in some cases eliminating the need for Dropout."

## Training mode vs evaluation mode

At inference you may not have a batch at all, so the paper normalizes with population statistics rather than mini-batch statistics. In PyTorch, [BatchNorm2d](https://docs.pytorch.org/docs/main/generated/torch.nn.BatchNorm2d.html) "keeps running estimates of its computed mean and variance, which are then used for normalization during evaluation," updated with a default momentum of 0.1 (and eps defaults to 1e-5).

General practice: call `model.eval()` before inference. In training mode the layer still normalizes with the current batch, so one prediction would depend on whatever else is in the batch.

## Why it really works

The covariate shift story was later tested. In [How Does Batch Normalization Help Optimization?](https://arxiv.org/abs/1805.11604), Santurkar, Tsipras, Ilyas and Madry found that "such distributional stability of layer inputs has little to do with the success of BatchNorm." Instead, "it makes the optimization landscape significantly smoother," which gives more predictive and stable gradients and faster training.

## Tip

General practice: batch norm's statistics get noisy with tiny batches, and [gradient accumulation](https://ai.miladezzat.com/gradient-accumulation/) does not help because each micro-batch is normalized on its own. With very small batches, layer norm or group norm may fit better; Transformers use layer-style norms such as [RMSNorm](https://ai.miladezzat.com/rmsnorm/).

> Normalize the batch, learn the scale.

## Sources

- [Ioffe & Szegedy: Batch Normalization (arXiv 1502.03167)](https://arxiv.org/abs/1502.03167)
- [Santurkar et al.: How Does Batch Normalization Help Optimization? (arXiv 1805.11604)](https://arxiv.org/abs/1805.11604)
- [PyTorch docs: torch.nn.BatchNorm2d](https://docs.pytorch.org/docs/main/generated/torch.nn.BatchNorm2d.html)
