---
title: "Mixup augmentation: training on blends of examples"
slug: mixup
description: How mixup trains neural networks on blended pairs of examples and labels, how to pick alpha, what it improved, how CutMix differs, and how to use both in torchvision.
date: 2026-12-25
series: ai-explained
youtube: k8lmX8jx-CU
facebook: https://facebook.com/reel/1924477878550616
instagram: https://www.instagram.com/p/DhXyPYnDaEP/
tags: mixup, cutmix, data augmentation, regularization, pytorch, ai explained
---
What if you trained on images that don't exist? Part cat, part dog. **That is mixup.**

## Blend two examples

[mixup: Beyond Empirical Risk Minimization](https://arxiv.org/abs/1710.09412) (Hongyi Zhang, Moustapha Cisse, Yann Dauphin and David Lopez-Paz, ICLR 2018) "trains a neural network on convex combinations of pairs of examples and their labels":

```
λ ~ Beta(α, α)
x = λ·x_i + (1 − λ)·x_j
y = λ·y_i + (1 − λ)·y_j
```

So a 70/30 blend of a cat photo and a dog photo gets the label "0.7 cat, 0.3 dog". The goal, in the paper's words, is to favor "simple linear behavior in-between training examples" instead of sharp jumps between them.

## One knob: alpha

α shapes the Beta distribution that λ comes from. On ImageNet, the authors found that "α ∈ [0.1, 0.4] leads to improved performance" over normal training, while "for large α, mixup leads to underfitting".

It's also cheap. Their implementation "uses a single data loader to obtain one minibatch, and then mixup is applied to the same minibatch after random shuffling":

```python
lam = np.random.beta(alpha, alpha)
perm = torch.randperm(x.size(0))
x = lam * x + (1 - lam) * x[perm]
y = lam * y + (1 - lam) * y[perm]   # one-hot or soft labels
```

## What it bought

The paper reports better generalization on ImageNet-2012, CIFAR-10, CIFAR-100, Google speech commands and UCI datasets. A ResNet-50 trained for 200 epochs went from 23.6% to 22.1% top-1 error. Mixup also "reduces the memorization of corrupt labels", "increases the robustness to adversarial examples" and "stabilizes the training of generative adversarial networks". Because the targets are soft, it pairs naturally with [cross-entropy](https://ai.miladezzat.com/cross-entropy/) on probabilities and sits in the same family as [label smoothing](https://ai.miladezzat.com/label-smoothing/).

## CutMix: cut and paste instead

[CutMix](https://arxiv.org/abs/1905.04899) (Yun et al., ICCV 2019) argued that mixup's blended images "are locally ambiguous and unnatural". Instead, "patches are cut and pasted among training images where the ground truth labels are also mixed proportionally to the area of the patches". On ImageNet it "improved the classification accuracy by +2.28%" for ResNet-50.

## In torchvision

Both ship as batch transforms: [v2.MixUp](https://docs.pytorch.org/vision/main/generated/torchvision.transforms.v2.MixUp.html) and [v2.CutMix](https://docs.pytorch.org/vision/main/generated/torchvision.transforms.v2.CutMix.html), with `alpha=1.0` by default and `num_classes` for one-hot encoding. They are "meant to be used on batches of samples, not individual images", so apply them to each batch from the DataLoader.

## Tip

General practice: give mixup time. In the paper's own table, the gain at 90 epochs was 0.2 points of top-1 error, and at 200 epochs it was 1.5 points. A regularizer that makes training harder often needs a longer schedule to pay off.

> Blend the data, smooth the decisions.

## Sources

- [Zhang et al.: mixup: Beyond Empirical Risk Minimization (arXiv 1710.09412)](https://arxiv.org/abs/1710.09412)
- [Yun et al.: CutMix (arXiv 1905.04899)](https://arxiv.org/abs/1905.04899)
- [torchvision docs: transforms.v2.MixUp](https://docs.pytorch.org/vision/main/generated/torchvision.transforms.v2.MixUp.html)
- [torchvision docs: transforms.v2.CutMix](https://docs.pytorch.org/vision/main/generated/torchvision.transforms.v2.CutMix.html)
