---
title: "Stochastic depth: training deep networks by skipping random layers"
slug: stochastic-depth
description: How stochastic depth drops random residual blocks during training, the linear survival rule, test-time scaling, the paper's results, and torchvision's StochasticDepth.
date: 2026-12-25
series: ai-explained
youtube: ADv4qpouVJE
facebook: https://facebook.com/reel/1080254507807449
instagram: https://www.instagram.com/p/DhYaPAEj-LD/
tags: stochastic depth, drop path, resnet, regularization, pytorch, ai explained
---
Train a deep network, but skip random layers at every step. **That is stochastic depth.**

## The problem with very deep networks

Huang, Sun, Liu, Sedra and Weinberger opened [Deep Networks with Stochastic Depth](https://arxiv.org/abs/1603.09382) (2016) with three problems of very deep networks: "The gradients can vanish, the forward flow often diminishes, and the training time can be painfully slow." Their idea works on top of [residual connections](https://ai.miladezzat.com/residual-connections/), where every block computes `x + f(x)`.

## Drop blocks, keep the skip

The method: "for each mini-batch, randomly drop a subset of layers and bypass them with the identity function." When a residual block is dropped, its branch `f(x)` is skipped and the input flows straight through the skip connection. So every training step works with a shorter network, while the full depth is still there at test time. It is a cousin of [dropout](https://ai.miladezzat.com/dropout/), but it drops whole blocks instead of single units.

## Which blocks survive

Each block has a survival probability. The paper uses a linear decay rule:

`p_l = 1 − (l / L) · (1 − p_L)`

with `p_L = 0.5` "throughout", so the first block almost always survives and the last one survives half the time. The reason: "the earlier layers extract low-level features that will be used by later layers," so they should be kept more often.

## Test time

At test time, "We keep all functions f_l active throughout testing." Each block's output is re-calibrated by its survival probability, so the full network sees, on average, what it saw during training.

## Results

- **Speed:** on CIFAR-10 with augmentation, the 110-layer ResNet trained in 15 h 7 min instead of 20 h 42 min. The paper: "Stochastic depth consistently gives a 25% speedup."
- **Error:** test error fell from 6.41% (constant depth) to 5.25% (stochastic depth).
- **Depth:** it could "increase the depth of residual networks even beyond 1200 layers and still yield meaningful improvements in test error (4.91% on CIFAR-10)."

## In torchvision

[torchvision.ops.StochasticDepth](https://docs.pytorch.org/vision/stable/generated/torchvision.ops.stochastic_depth.html) takes `p`, the "probability of the input to be zeroed", and a `mode`:

- `"row"` zeroes the branch for randomly selected samples in the batch.
- `"batch"` zeroes it for the whole batch.

Two details from the [source](https://github.com/pytorch/vision/blob/main/torchvision/ops/stochastic_depth.py): instead of scaling at test time, it divides the kept outputs by the survival rate during training, and when the module is not training it returns the input unchanged. So `model.eval()` matters, or your inference keeps skipping blocks at random.

```python
from torchvision.ops import StochasticDepth

sd = StochasticDepth(p=0.2, mode="row")
out = x + sd(block(x))
```

## Tip

General practice: in vision transformers and modern ConvNets the same idea is usually called drop path, and the drop rate typically grows with depth, as in the paper's linear rule. It pairs well with other regularizers such as [mixup](https://ai.miladezzat.com/mixup/).

> Skip layers in training, keep them all at test.

## Sources

- [Huang et al.: Deep Networks with Stochastic Depth (arXiv 1603.09382)](https://arxiv.org/abs/1603.09382)
- [torchvision docs: stochastic_depth](https://docs.pytorch.org/vision/stable/generated/torchvision.ops.stochastic_depth.html)
- [torchvision source: stochastic_depth.py](https://github.com/pytorch/vision/blob/main/torchvision/ops/stochastic_depth.py)
