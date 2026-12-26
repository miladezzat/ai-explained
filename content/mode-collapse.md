---
title: "Mode collapse in GANs: when the generator makes the same thing over and over"
slug: mode-collapse
description: What mode collapse is, why GAN training falls into it, and the classic fixes: minibatch discrimination, feature matching and unrolled GANs.
date: 2026-12-26
series: ai-explained
youtube: rM_YrUeevts
facebook: https://facebook.com/reel/1737286754415044
instagram: https://www.instagram.com/p/DhaWphiG8yR/
tags: mode collapse, gan, generative models, deep learning, ai explained
---
Your GAN makes perfect faces, but they are all the same face. **That is mode collapse.**

## GANs in one paragraph

A generative adversarial network trains two networks against each other: a generator that turns random inputs into samples, and a discriminator that tries to tell real data from fakes. Real data has many modes, such as different digits, faces or styles, and a good generator should cover all of them.

## What collapse looks like

In mode collapse, the generator maps many different random inputs to the same output, or to just a few. Ian Goodfellow's [NIPS 2016 GAN tutorial](https://arxiv.org/abs/1701.00160) notes it is "also known as the Helvetica scenario", and that "complete mode collapse is rare, but partial mode collapse is common." [Salimans et al.](https://arxiv.org/abs/1606.03498) describe the extreme case: "the generator to collapse to a parameter setting where it always emits the same point."

## Why it happens

The GAN objective is a min-max game: the generator minimizes what the discriminator maximizes. Goodfellow's explanation is that "the maximin solution to the GAN game is different from the minimax solution," and that training both networks with simultaneous gradient descent can behave like the max-min version. In a toy problem with a 2D mixture of eight Gaussians in a circle, the generator "only ever produces a single mode at a time, cycling between different modes" (a figure from Metz et al.).

## Fix 1: look at the whole batch

Salimans and colleagues proposed minibatch discrimination: "any discriminator model that looks at multiple examples in combination, rather than in isolation." The intuition (general explanation): if every sample in a batch looks the same, the discriminator can notice it, so the generator is pushed to vary its outputs. The same paper also introduced feature matching, historical averaging and one-sided label smoothing, a cousin of [label smoothing](https://ai.miladezzat.com/label-smoothing/) in classifiers.

## Fix 2: unrolled GANs

[Metz, Poole, Pfau and Sohl-Dickstein](https://arxiv.org/abs/1611.02163) changed the generator's goal: "defining the generator objective with respect to an unrolled optimization of the discriminator." The generator plans against how the discriminator will respond over the next updates, instead of only its current state. The authors report that "this technique solves the common problem of mode collapse" and "increases diversity and coverage of the data distribution by the generator," and on the eight Gaussians the generator spreads across the modes instead of hopping between them.

## Tip

General practice: to spot collapse, look at many samples side by side rather than trusting the loss curve. When it keeps coming back, Wasserstein-style losses or switching to [diffusion models](https://ai.miladezzat.com/diffusion-models/) are common ways around it.

> One face is not a dataset. Cover every mode.

## Sources

- [Goodfellow: NIPS 2016 Tutorial: Generative Adversarial Networks (arXiv 1701.00160)](https://arxiv.org/abs/1701.00160)
- [Salimans et al.: Improved Techniques for Training GANs (arXiv 1606.03498)](https://arxiv.org/abs/1606.03498)
- [Metz et al.: Unrolled Generative Adversarial Networks (arXiv 1611.02163)](https://arxiv.org/abs/1611.02163)
