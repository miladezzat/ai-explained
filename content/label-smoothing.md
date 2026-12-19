---
title: "Label smoothing: why models shouldn't be 100% sure"
slug: label-smoothing
description: How label smoothing replaces hard one-hot targets with softened ones, why it improves accuracy and calibration, and why a smoothed teacher is bad for knowledge distillation.
date: 2026-12-19
series: ai-explained
youtube: jQmLbZpJGn8
facebook: https://facebook.com/reel/1140870055422729
instagram: https://www.instagram.com/p/DhIVOOSDD98/
tags: training, regularization, classification, calibration, transformers, deep learning
---
Is a model trained to be 100 percent sure a problem? **Label smoothing softens the answer key.** Instead of telling a classifier that the right answer has probability 1, you tell it something like 0.9 and share the rest across every class.

## The problem with one-hot labels

Normal training uses one-hot labels: the right class gets 1, every other class gets 0. The 2015 Inception v3 paper, [Rethinking the Inception Architecture for Computer Vision](https://arxiv.org/abs/1512.00567) (Szegedy et al., Google), pointed out two problems with chasing that perfect 1. First, "it may result in over-fitting." Second, it "encourages the differences between the largest logit and all others to become large." Their answer was "a mechanism for encouraging the model to be less confident," which they called **label-smoothing regularization (LSR)**.

## How it works

Mix the one-hot label with a uniform distribution over all K classes:

- keep **1 − ε** on the one-hot target,
- add **ε / K** to every class.

"In our ImageNet experiments with K=1000 classes, we used u(k)=1/1000 and ϵ=0.1." So the right class gets about 0.9 and the remaining 0.1 is shared by all 1,000 classes. The gain was small but consistent: "about 0.2% absolute both for top-1 error and the top-5 error."

The 2017 Transformer paper, [Attention Is All You Need](https://arxiv.org/abs/1706.03762), used "label smoothing of value ϵls = 0.1" and reported the trade-off plainly: "This hurts perplexity, as the model learns to be more unsure, but improves accuracy and BLEU score."

## Why it helps, and when it doesn't

In 2019, Müller, Kornblith and Hinton at Google asked [When Does Label Smoothing Help?](https://arxiv.org/abs/1906.02629) They found three things:

1. **Tighter clusters.** "Label smoothing encourages the representations of training examples from the same class to group in tight clusters" in the second-to-last layer.
2. **Better calibration.** A calibrated model's confidence matches how often it is right. On ImageNet, expected calibration error fell from 0.071 with hard targets to 0.035 with label smoothing, "without the need for temperature scaling." They note this "can significantly improve beam-search."
3. **A worse teacher.** "If a teacher network is trained with label smoothing, knowledge distillation into a student network is much less effective." Smoothing flattens the wrong-class logits, so the teacher loses information about which classes resemble each other, exactly the signal a student learns from.

## Using it

In PyTorch, it's one argument: `nn.CrossEntropyLoss(label_smoothing=0.1)`. The [docs](https://docs.pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html) describe it as a float in [0.0, 1.0], default 0.0, where "the targets become a mixture of the original ground truth and a uniform distribution."

It pairs naturally with other training-stability tricks like [learning rate warmup](https://ai.miladezzat.com/lr-warmup/).

## Tip

General practice: 0.1 is a common starting value. Turn it off for a model you plan to use as a distillation teacher, and watch accuracy or task metrics rather than perplexity or loss, since smoothing raises the loss floor by design.

> Leave a little doubt.

## Sources

- [Szegedy et al., "Rethinking the Inception Architecture for Computer Vision" (arXiv 1512.00567)](https://arxiv.org/abs/1512.00567)
- [Vaswani et al., "Attention Is All You Need" (arXiv 1706.03762)](https://arxiv.org/abs/1706.03762)
- [Müller, Kornblith and Hinton, "When Does Label Smoothing Help?" (arXiv 1906.02629)](https://arxiv.org/abs/1906.02629)
- [PyTorch CrossEntropyLoss documentation](https://docs.pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html)
