---
title: "Weight decay and AdamW: why one letter matters"
slug: adamw
description: Why L2 regularization and weight decay stop being the same thing under Adam, how AdamW decouples them, and what PyTorch's Adam and AdamW actually do.
date: 2026-12-20
series: ai-explained
youtube: eLpYJm0iOaw
facebook: https://facebook.com/reel/1529402082402455
instagram: https://www.instagram.com/p/DhK5IueFEqz/
tags: training, optimization, regularization, adam, deep learning
---
Adam and AdamW differ by one letter. **That letter changes how well your model generalizes.**

## Two ways to keep weights small

**Weight decay** shrinks every weight a little on each step. In its original form (Hanson and Pratt, 1988), each weight is multiplied by (1 − λ) and then the gradient step runs: θ ← (1 − λ)θ − α∇loss.

**L2 regularization** instead adds the squared weights to the loss. Their gradient, λθ, then joins the normal update.

For plain SGD these are the same thing. Loshchilov and Hutter's paper [Decoupled Weight Decay Regularization](https://arxiv.org/abs/1711.05101) puts it exactly: they "are equivalent for standard stochastic gradient descent (when rescaled by the learning rate)." But "this is not the case for adaptive gradient algorithms, such as Adam."

## Why Adam breaks the equivalence

Adam divides each gradient by a running estimate of its size. With L2, the decay term λθ is part of that gradient, so it gets divided too. The result, in the paper's words: "L2 regularization leads to weights with large historic parameter and/or gradient amplitudes being regularized less" than they would be with true weight decay. The weights that move the most are the ones that get decayed the least.

## The fix: decouple it

The paper's answer is "decoupling the weight decay from the optimization steps taken w.r.t. the loss function." Shrink the weights directly, outside Adam's scaling. That is **AdamW**.

The authors reported two benefits:

1. It "decouples the optimal choice of weight decay factor from the setting of the learning rate," so you can tune the two more independently.
2. It "substantially improves Adam's generalization performance, allowing it to compete with SGD with momentum on image classification datasets," where Adam had usually lost.

The paper first appeared in November 2017 and was published at ICLR 2019. By then, "the community has implemented it in TensorFlow and PyTorch."

## What PyTorch does

In PyTorch the difference is easy to miss:

| | `weight_decay` default | What it does |
|---|---|---|
| [`torch.optim.Adam`](https://docs.pytorch.org/docs/stable/generated/torch.optim.Adam.html) | 0 | adds λθ to the gradient (L2 style) |
| [`torch.optim.AdamW`](https://docs.pytorch.org/docs/stable/generated/torch.optim.AdamW.html) | 0.01 | shrinks θ directly |

AdamW's algorithm first applies θ ← θ − lr·λ·θ, then takes the normal Adam step, so, as the docs put it, "weight decay does not accumulate in the momentum nor variance."

Related: the [Muon optimizer](https://ai.miladezzat.com/muon-optimizer/), a newer optimizer for hidden-layer weights, and [learning rate warmup](https://ai.miladezzat.com/lr-warmup/), the other half of most AdamW training recipes.

## Tip

General practice: if you set `weight_decay` on `torch.optim.Adam`, you are getting L2 regularization, not decoupled weight decay. Switch to `AdamW` when you want true weight decay, and because the decay is multiplied by the learning rate, re-check the value when you change the learning rate schedule.

> Decay the weights, not the gradients.

## Sources

- [Loshchilov and Hutter, "Decoupled Weight Decay Regularization" (arXiv 1711.05101, ICLR 2019)](https://arxiv.org/abs/1711.05101)
- [PyTorch torch.optim.AdamW documentation](https://docs.pytorch.org/docs/stable/generated/torch.optim.AdamW.html)
- [PyTorch torch.optim.Adam documentation](https://docs.pytorch.org/docs/stable/generated/torch.optim.Adam.html)
