---
title: "Grokking: when a neural network suddenly understands"
slug: grokking
description: Why a small transformer can memorize its training data, sit at chance on new data for ages, then suddenly generalize, and what interpretability found inside.
date: 2026-12-12
series: ai-explained
youtube: nr4WYiFVSvM
facebook: https://facebook.com/reel/2303246366916659
instagram: https://www.instagram.com/p/Dg28PmOIAsW/
tags: deep learning, generalization, interpretability, training, transformers
---
A network can memorize for ages, then suddenly understand. **That is grokking.**

## The experiment

In [Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets](https://arxiv.org/abs/2201.02177), Alethea Power, Yuri Burda, Harri Edwards, Igor Babuschkin and Vedant Misra at OpenAI trained a small transformer on "binary operation tables" of the form a ∘ b = c. Each training example is one cell of the table.

In their headline example, the operation is division modulo 97, "with 50% of the data in the training set." The other half is held out for validation.

## Memorize first, understand later

The training curve looks like plain overfitting at first. "Training accuracy becomes close to perfect at <10^3 optimization steps," while there is "very little evidence of any generalization until 10^5 steps." Then, keeping going, "it takes close to 10^6 steps for validation accuracy to reach that level."

So the network goes from "random chance level to perfect generalization," and that improvement "can happen well past the point of overfitting." The authors called it grokking.

## What changes how long it takes

- **Data size:** "smaller datasets require increasing amounts of optimization for generalization."
- **Regularization:** "weight decay is particularly effective at improving generalization on the tasks we study."

When they plotted the learned representations, they found "clear reflections of the structure of the underlying mathematical objects," including "the circular topology of modular addition."

## Opening the box

In 2023, Neel Nanda, Lawrence Chan, Tom Lieberum, Jess Smith and Jacob Steinhardt fully reverse engineered a network that grokked modular addition, in [Progress measures for grokking via mechanistic interpretability](https://arxiv.org/abs/2301.05217). Their main setup used addition modulo 113, trained on "30% of the entire set of possible inputs."

The learned algorithm "uses discrete Fourier transforms and trigonometric identities to convert addition to rotation about a circle." Instead of a lookup table, the network represents numbers as angles and adds by rotating.

Crucially, grokking, "rather than being a sudden shift, arises from the gradual amplification of structured mechanisms encoded in the weights, followed by the later removal of memorizing components." They split training into three phases: "memorization, circuit formation, and cleanup," where in cleanup "weight decay removes the memorization components." The sudden jump in test accuracy is the visible end of a slow process that was happening all along.

## What to take from it

General practice, not a claim from either paper: grokking was shown on small algorithmic tasks, so don't assume every model will suddenly generalize if you train longer. But it is a good reminder that training accuracy alone can hide what a model is learning. Track validation, log more than one metric, and don't stop a run just because training loss has flattened. Interpretability tools like [sparse autoencoders](https://ai.miladezzat.com/sparse-autoencoders/) aim to make that hidden progress visible in larger models.

## Takeaway

> Memorize first, understand later.

## Sources

- Power, Burda, Edwards, Babuschkin, Misra (OpenAI), [Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets](https://arxiv.org/abs/2201.02177) (arXiv 2201.02177)
- Nanda, Chan, Lieberum, Smith, Steinhardt, [Progress measures for grokking via mechanistic interpretability](https://arxiv.org/abs/2301.05217) (arXiv 2301.05217)
