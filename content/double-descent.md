---
title: "Double descent: when bigger models get better again"
slug: double-descent
description: Why test error can rise and then fall again as models grow, what the interpolation threshold is, and when more data can briefly hurt.
date: 2026-12-22
series: ai-explained
youtube: uwLURyumU7U
facebook: https://facebook.com/reel/1399469038810063
instagram: https://www.instagram.com/p/DhPoEh2jhnh/
tags: deep learning, generalization, overfitting, training
---
Textbooks say a bigger model eventually overfits. **Make it bigger still, and it gets better again.**

## The classic U

The bias-variance trade-off, as Belkin, Hsu, Ma and Mandal summarize it, "implies that a model should balance under-fitting and over-fitting." Too small, and the model misses the pattern. Too big, and it memorizes noise. Plot test error against model size and you get a U.

Modern practice breaks that picture. Very large networks "are trained to exactly fit (i.e., interpolate) the data," and they still "often obtain high accuracy on test data."

## Double descent

In [Reconciling modern machine-learning practice and the classical bias–variance trade-off](https://arxiv.org/abs/1812.11118) (PNAS 2019), the four authors propose a **double descent** curve that "subsumes the classical U-shaped risk curve." The U ends at the **interpolation threshold**, where the model can just fit the training data. Past it, "increasing model capacity beyond the point of interpolation results in improved performance."

They showed the pattern in random Fourier features, fully connected two-layer networks, and boosted decision trees and random forests, so it is not only a deep learning quirk.

## Deep double descent

Later in 2019, Preetum Nakkiran and colleagues, including Ilya Sutskever, published [Deep Double Descent: Where Bigger Models and More Data Hurt](https://arxiv.org/abs/1912.02292). OpenAI's [summary](https://openai.com/index/deep-double-descent) says the effect "occurs in CNNs, ResNets, and transformers." The findings:

1. **Model-wise:** "as we increase model size, performance first gets worse and then gets better." The peak sits at a "critical regime, where the models are barely able to fit the training set."
2. **Epoch-wise:** double descent also appears "as a function of the number of training epochs."
3. **Sample-wise:** in some regimes, "increasing (even quadrupling) the number of train samples actually hurts test performance."

To tie these together, the authors define "effective model complexity" and "conjecture a generalized double descent" with respect to it.

## When you see it, and when you don't

The effect is "most prominent in settings with added label noise," and it is "often avoided through careful regularization." Belkin's paper also notes that early stopping "has a strong regularizing effect," which can make the peak hard to see.

Related: [grokking](https://ai.miladezzat.com/grokking/), where generalization arrives long after a model fits its training data, and the [lottery ticket hypothesis](https://ai.miladezzat.com/lottery-ticket/), another look at why large networks train well.

## Tip

General practice: if a slightly bigger model or a slightly longer run looks worse, don't stop the sweep there. Check the next size up, or the longer run, and compare against a regularized baseline before deciding the bigger model doesn't help.

> Worse, then better.

## Sources

- [Belkin, Hsu, Ma and Mandal, "Reconciling modern machine-learning practice and the classical bias–variance trade-off" (PNAS 2019, arXiv 1812.11118)](https://arxiv.org/abs/1812.11118)
- [Nakkiran et al., "Deep Double Descent: Where Bigger Models and More Data Hurt" (arXiv 1912.02292)](https://arxiv.org/abs/1912.02292)
- [OpenAI, "Deep double descent" (2019)](https://openai.com/index/deep-double-descent)
