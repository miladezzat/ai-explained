---
title: "Learning rate warmup: why training starts slow"
slug: lr-warmup
description: Why neural networks, especially transformers trained with Adam, start with a tiny learning rate and ramp it up, from the Transformer's 4,000 warmup steps to RAdam and Pre-LN.
date: 2026-12-19
series: ai-explained
youtube: QWaaFhkORYo
facebook: https://facebook.com/reel/1664168067934919
instagram: https://www.instagram.com/p/DhH4xG6IXzt/
tags: training, learning rate, optimization, adam, transformers, deep learning
---
Why do big models start training with a tiny learning rate? **Because full speed on step one can blow up.** Learning rate warmup starts the rate near zero and ramps it up over the first steps of training, then hands over to the normal schedule.

## Where it came from

The 2017 Transformer paper, [Attention Is All You Need](https://arxiv.org/abs/1706.03762), made warmup famous. It trained with Adam (β1 = 0.9, β2 = 0.98) and a schedule that meant "increasing the learning rate linearly for the first warmup_steps training steps, and decreasing it thereafter proportionally to the inverse square root of the step number." They "used warmup_steps = 4000."

The same year, Facebook researchers trained ResNet-50 on ImageNet in an hour in [Accurate, Large Minibatch SGD](https://arxiv.org/abs/1706.02677) (Goyal et al.), with "a minibatch size of 8192 on 256 GPUs." Their **linear scaling rule**: "When the minibatch size is multiplied by k, multiply the learning rate by k." That large rate breaks the first steps, so they used a gradual warmup that "ramps up the learning rate from a small to a large value" over five epochs. A constant low warmup did not work as well: "a transition out of the low learning rate warmup phase can cause the training error to spike."

## Why the start is fragile

Three explanations from the research:

1. **The network changes fast.** Goyal et al. note the linear scaling rule "breaks down when the network is changing rapidly," which is exactly what happens early in training.
2. **Adam's estimates are noisy.** [On the Variance of the Adaptive Learning Rate and Beyond](https://arxiv.org/abs/1908.03265) (Liu et al.) argues that "the adaptive learning rate has undesirably large variance in the early stage of model training, due to the limited amount of training samples being used." Adam has seen only a few gradients, so its per-parameter step sizes are unreliable. On a German to English translation task, "removing the warmup stage increases the training loss from 3 to around 10." Their fix, **Rectified Adam (RAdam)**, adds "a term to rectify the variance of the adaptive learning rate."
3. **Layer norm placement.** [On Layer Normalization in the Transformer Architecture](https://arxiv.org/abs/2002.04745) (Xiong et al.) shows that in the original Post-LN transformer, "the expected gradients of the parameters near the output layer are large" at initialization, so a large learning rate is unstable and "the warm-up stage is practically helpful for avoiding this problem." Putting layer norm inside each residual block (Pre-LN) changes that: "Pre-LN Transformers without the warm-up stage can reach comparable results with baselines."

## What it looks like

A typical schedule has two phases:

- **Warmup:** the learning rate rises from about zero to its peak, usually linearly, over a fixed number of steps.
- **Decay:** after the peak, the rate falls, for example with the inverse square root of the step number as in the original Transformer.

Related ideas on this site: [RMSNorm](https://ai.miladezzat.com/rmsnorm/), a lighter normalization layer, and the [Muon optimizer](https://ai.miladezzat.com/muon-optimizer/), another take on how to size each update.

## Tip

General practice: if training diverges or the loss spikes in the first few hundred steps, try a longer warmup or a lower peak learning rate before changing anything else. When you scale up the batch size and the learning rate with it, scale the warmup too.

> Start slow, then speed up.

## Sources

- [Vaswani et al., "Attention Is All You Need" (arXiv 1706.03762)](https://arxiv.org/abs/1706.03762)
- [Goyal et al., "Accurate, Large Minibatch SGD: Training ImageNet in 1 Hour" (arXiv 1706.02677)](https://arxiv.org/abs/1706.02677)
- [Liu et al., "On the Variance of the Adaptive Learning Rate and Beyond" (arXiv 1908.03265)](https://arxiv.org/abs/1908.03265)
- [Xiong et al., "On Layer Normalization in the Transformer Architecture" (arXiv 2002.04745)](https://arxiv.org/abs/2002.04745)
