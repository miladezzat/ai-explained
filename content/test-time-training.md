---
title: "Test-time training: a model that keeps learning on the test input"
slug: test-time-training
description: How test-time training updates a model on each test input before it answers, from rotation prediction in 2020 to LoRA adapters on ARC and TTT layers for long context.
date: 2026-12-15
series: ai-explained
youtube: o6YoNDrYkfM
facebook: https://facebook.com/reel/3114620348880289
instagram: https://www.instagram.com/p/Dg-rMjcDYaj/
tags: test-time training, distribution shift, self-supervised learning, reasoning, llm
---
Most models stop learning the moment training ends. **Test-time training keeps learning on the test input itself.**

## The idea

A normal model is trained, frozen, and then used. Test-time training (TTT) adds a step at inference: before answering, the model takes a few training steps on the very input it was given, then makes its prediction with the updated weights.

## Where it started

In 2020, Yu Sun and colleagues introduced [Test-Time Training with Self-Supervision for Generalization under Distribution Shifts](https://arxiv.org/abs/1909.13231) at [ICML 2020](https://proceedings.mlr.press/v119/sun20b.html). The target was **distribution shift**: test data that looks different from the training data, like photos with noise, blur or fog.

The problem is that a test input has no label. So the authors "turn a single unlabeled test sample into a self-supervised learning problem, on which we update the model parameters before making a prediction."

1. **The self-supervised task:** rotate the image by 0, 90, 180 or 270 degrees and predict the angle, a four-way classification the model can check without any label.
2. **The architecture:** a shared feature extractor with two heads, one for the main task and one for rotation.
3. **At test time:** the model "fine-tunes the shared feature extractor by minimizing the auxiliary task loss" on that one image, then the main head makes the prediction.

The method "extends naturally to data in an online stream," keeping the updates across a sequence of test samples. It improved robustness on the corrupted image benchmarks CIFAR-10-C and ImageNet-C.

## Test-time training for language models

In 2024, MIT researchers (Akyürek et al.) applied the idea to language models in [The Surprising Effectiveness of Test-Time Training for Few-Shot Learning](https://arxiv.org/abs/2411.07279) (the first version was titled "...for Abstract Reasoning"). They tested it on the Abstraction and Reasoning Corpus (ARC), a set of grid puzzles that each come with only a few examples.

- **Test-time data:** "The Leave-One-Out strategy removes one example at a time to form in-context learning tasks, while augmentations further expand the dataset," using transformations such as flips, rotations and color permutations.
- **Per-task adapters:** they train a separate small LoRA adapter for each task at test time.
- **Augmented inference:** predictions are made on transformed versions of the puzzle and combined by voting.

The result: "up to 6× higher accuracy compared to fine-tuned baselines," reaching "53.0% on the public validation set with an 8B-parameter LM," and "61.9% when ensembled with program-synthesis methods, matching average human performance."

## TTT layers

The same year, Sun et al. took the idea inside the architecture in [Learning to (Learn at Test Time): RNNs with Expressive Hidden States](https://arxiv.org/abs/2407.04620). Recurrent layers have linear cost but a limited hidden state. TTT layers "make the hidden state a machine learning model itself, and the update rule a step of self-supervised learning," so the layer trains a tiny model on every token. Its two versions, TTT-Linear and TTT-MLP, "can keep reducing perplexity by conditioning on more tokens, while [Mamba](https://ai.miladezzat.com/mamba/) cannot after 16k context."

## Tip

General practice: test-time training trades compute for accuracy on each input, so use it where inputs differ from your training data or each task is hard and few-shot. Reset or isolate the updated weights per task unless you deliberately want online adaptation.

> Don't just train, then freeze. Keep learning on the problem in front of you.

## Sources

- [Sun et al., "Test-Time Training with Self-Supervision for Generalization under Distribution Shifts" (ICML 2020, arXiv 1909.13231)](https://arxiv.org/abs/1909.13231)
- [Akyürek et al., "The Surprising Effectiveness of Test-Time Training for Few-Shot Learning" (arXiv 2411.07279)](https://arxiv.org/abs/2411.07279)
- [Sun et al., "Learning to (Learn at Test Time): RNNs with Expressive Hidden States" (arXiv 2407.04620)](https://arxiv.org/abs/2407.04620)
