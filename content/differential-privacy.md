---
title: Differential privacy for LLM training: DP-SGD and VaultGemma
slug: differential-privacy
description: What differential privacy guarantees, how DP-SGD clips and noises gradients, and what Google's VaultGemma shows about training a private language model from scratch.
date: 2026-12-07
series: ai-explained
youtube: theiu7sGQOw
facebook: https://facebook.com/reel/2902614933455054
instagram: https://www.instagram.com/p/DgqD8ccjyLb/
tags: llm, privacy, security, training, ai engineering
---
Could a model leak your training data back word for word? **Differential privacy puts a math limit on that.** The promise: adding or removing one record barely changes what training produces, so the model can't depend much on any single person's data.

## The definition

In *Deep Learning with Differential Privacy* (Abadi et al., CCS 2016), a randomized mechanism M satisfies (ε, δ)-differential privacy "if for any two adjacent inputs d, d′ ... and for any subset of outputs S ... it holds that Pr[M(d)∈S] ≤ e^ε Pr[M(d′)∈S] + δ," where two datasets are adjacent "if they differ in a single entry."

Smaller ε means the two output distributions must be closer, so privacy is stronger. δ is a small slack term on top.

## DP-SGD

The same paper showed how to train deep networks under this guarantee. At each step, "we compute the gradient ... for a random subset of examples, clip the ℓ2 norm of each gradient, compute the average, add noise in order to protect privacy, and take a step." Clipping to a bound C caps how much any one example can move the model; Gaussian noise then hides whether that example was there at all. That recipe is DP-SGD.

Each step spends a little privacy, so you need to add it up. The paper's **moments accountant** tracks "detailed information (higher moments) of the privacy loss" to get "much tighter estimates on the overall privacy loss."

## VaultGemma: a private LLM from scratch

In September 2025, Google Research introduced [VaultGemma](https://research.google/blog/vaultgemma-the-worlds-most-capable-differentially-private-llm/), "the largest (1B-parameters), open model trained from scratch with differential privacy."

Its guarantee is **sequence-level**: "(ε ≤ 2.0, δ ≤ 1.1e-10), where a sequence consists of 1024 consecutive tokens." In practice, if information about a fact appears in only one sequence, "VaultGemma essentially does not know that fact: the response to any query will be statistically similar to the result from a model that never trained on the sequence in question." Facts repeated across many sequences can still be learned.

The team tested memorization directly: they "prompted the model with a 50-token prefix from a training document to see if it would generate the corresponding 50-token suffix," and "VaultGemma 1B shows no detectable memorization of its training data."

## The trade-off

Privacy has a price. Google says "modern DP training yields utility comparable to non-private models from roughly five years ago," comparing against GPT-2 1.5B. DP also changes how you train: the team's scaling work found that "one should train a much smaller model with a much larger batch size than would be used without DP," because the noise has to be averaged away.

The weights are released "on Hugging Face and Kaggle," so you can measure that trade-off on your own tasks. If your training data includes personal or customer records, DP is one of the few protections that comes with a proof, not just a policy (general practice, not from the sources).

Limit what one record can teach. Then add noise.

## Sources

- Abadi et al., [Deep Learning with Differential Privacy](https://arxiv.org/abs/1607.00133) (CCS 2016)
- Google Research, [VaultGemma: The world's most capable differentially private LLM](https://research.google/blog/vaultgemma-the-worlds-most-capable-differentially-private-llm/) (September 12, 2025)
- [VaultGemma: A Differentially Private Gemma Model](https://arxiv.org/abs/2510.15001) (arXiv 2510.15001)
