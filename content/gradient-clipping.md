---
title: "Gradient clipping: the seatbelt for training"
slug: gradient-clipping
description: What exploding gradients are, how gradient norm clipping caps the step while keeping its direction, and how PyTorch's clip_grad_norm_ works.
date: 2026-12-20
series: ai-explained
youtube: i-UGU9Aws6U
facebook: https://facebook.com/reel/30664504256483866
instagram: https://www.instagram.com/p/DhLij26jGga/
tags: training, optimization, gradients, pytorch, deep learning
---
One bad batch can wreck hours of training. **Gradient clipping is the seatbelt.**

## When a gradient explodes

A gradient tells each weight which way to move and, together with the learning rate, how far. Most of the time the steps are small. Sometimes a gradient suddenly becomes huge, and a single update throws the weights somewhere useless, often with the loss jumping or turning into NaN.

Razvan Pascanu, Tomas Mikolov and Yoshua Bengio studied this in [On the difficulty of training Recurrent Neural Networks](https://arxiv.org/abs/1211.5063). They describe "the vanishing and the exploding gradient problems." In a recurrent network the same weights are applied at every time step, so the gradient is multiplied again and again as it flows back through time. In the paper's geometric picture, the exploding direction leads to "a wall in the error surface."

## The rule

The paper proposes "a gradient norm clipping strategy to deal with exploding gradients and a soft constraint for the vanishing gradients problem." The clipping rule is short:

```
if ‖g‖ ≥ threshold:
    g ← (threshold / ‖g‖) · g
```

The gradient is rescaled, not cut per value. **The direction stays the same; only the length is capped.** Clipping only shrinks steps that are too big, which is why vanishing gradients needed a different fix.

## In PyTorch

The same idea ships as [`torch.nn.utils.clip_grad_norm_`](https://docs.pytorch.org/docs/main/generated/torch.nn.utils.clip_grad_norm_.html), with a `max_norm` you choose and `norm_type` defaulting to 2. Three details matter:

1. **One global norm.** The norm is computed "as if the norms of the individual gradients were concatenated into a single vector," so all parameters are scaled together.
2. **In place.** "Gradients are modified in-place."
3. **It returns the norm**: the "Total norm of the parameter gradients (viewed as a single vector)."

Because it edits the `.grad` tensors, it goes after `loss.backward()` and before `optimizer.step()`.

## Still used today

The trick outlived recurrent networks. The [Llama 2 paper](https://arxiv.org/abs/2307.09288) reports pretraining with AdamW (β1 = 0.9, β2 = 0.95), "a weight decay of 0.1 and gradient clipping of 1.0."

Related: [weight decay and AdamW](https://ai.miladezzat.com/adamw/), the optimizer in that recipe, and [learning rate warmup](https://ai.miladezzat.com/lr-warmup/), another guard against unstable early steps.

## Tip

General practice: log the value `clip_grad_norm_` returns every step. Spikes in the gradient norm often show up before the loss blows up, and if the norm sits above your threshold on almost every step, the threshold is probably too low and is slowing learning down.

> Cap the step, not the direction.

## Sources

- [Pascanu, Mikolov and Bengio, "On the difficulty of training Recurrent Neural Networks" (arXiv 1211.5063)](https://arxiv.org/abs/1211.5063)
- [PyTorch torch.nn.utils.clip_grad_norm_ documentation](https://docs.pytorch.org/docs/main/generated/torch.nn.utils.clip_grad_norm_.html)
- [Touvron et al., "Llama 2: Open Foundation and Fine-Tuned Chat Models" (arXiv 2307.09288)](https://arxiv.org/abs/2307.09288)
