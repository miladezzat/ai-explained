---
title: "Curriculum learning: does easy first really help?"
slug: curriculum-learning
description: What curriculum learning is, what the 2009 paper that named it found, and what 25,000 later training runs say about when ordering data from easy to hard actually helps.
date: 2026-12-21
series: ai-explained
youtube: M4rYuNrBeo4
facebook: https://facebook.com/reel/1162443263258717
instagram: https://www.instagram.com/p/DhNC99wAP0P/
tags: training, data, curriculum learning, deep learning
---
Teachers don't start with calculus. **So why do we train models that way?**

## Easy first, then harder

Normally, training data is shuffled, so a model sees easy and hard examples in random order. **Curriculum learning** changes that: train on easy examples first, then gradually move to harder ones.

The idea got its name in [Curriculum Learning](https://mlanthology.org/icml/2009/bengio2009icml-curriculum) by Yoshua Bengio, Jérôme Louradour, Ronan Collobert and Jason Weston at ICML 2009. Their starting point: "Humans and animals learn much better when the examples are not randomly presented but organized in a meaningful order."

## The original experiments

- **Shapes.** A network first trained on a set of basic shapes, then switched to a harder set of geometric shapes.
- **Words.** A language model's first pass over Wikipedia used only "the 5,000 most frequent words." The vocabulary was "increased by 5,000 words at each subsequent pass," up to 20,000 words. The curriculum model ended with a better score (log-rank 2.78) than the same model trained without one (2.83).

The paper reported an effect on "the speed of convergence" and said "significant improvements in generalization can be achieved." The authors also framed a curriculum as "a particular form of continuation method": optimize a smoother version of the problem first, then move toward the real one.

## The two pieces

The survey [Curriculum Learning: A Survey](https://arxiv.org/abs/2101.10382) by Soviany, Ionescu, Rota and Sebe describes the common structure: a difficulty criterion that ranks examples from easy to hard, and a curriculum scheduler that decides when harder data comes in. In a variant called self-paced learning, the ranking takes into account "the learning progress of the model."

## Does it always help?

Not really. In [When Do Curricula Work?](https://arxiv.org/abs/2012.03107) (ICLR 2021), Xiaoxia Wu, Ethan Dyer and Behnam Neyshabur trained "over 25,000 models over four datasets, CIFAR10/100, FOOD101, and FOOD101N." Their findings:

1. On standard benchmarks, "curricula have only marginal benefits," and "randomly ordered samples perform as well or better."
2. Curricula did help "with limited training time budget or in existence of noisy data."
3. Even without a curriculum, "samples are learned in a highly consistent order": an implicit curriculum that training finds on its own.

Related: [learning rate warmup](https://ai.miladezzat.com/lr-warmup/), another way to make the start of training gentler, and [grokking](https://ai.miladezzat.com/grokking/), where generalization shows up long after the model fits its training data.

## Tip

General practice: reach for a curriculum when compute is tight or labels are messy, and always run the same setup with plain shuffling as a baseline. If the shuffled run matches it, the extra machinery isn't paying for itself.

> Order matters, sometimes.

## Sources

- [Bengio, Louradour, Collobert and Weston, "Curriculum Learning" (ICML 2009)](https://mlanthology.org/icml/2009/bengio2009icml-curriculum)
- [Wu, Dyer and Neyshabur, "When Do Curricula Work?" (arXiv 2012.03107)](https://arxiv.org/abs/2012.03107)
- [Soviany, Ionescu, Rota and Sebe, "Curriculum Learning: A Survey" (arXiv 2101.10382)](https://arxiv.org/abs/2101.10382)
