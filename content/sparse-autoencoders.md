---
title: Sparse autoencoders: finding readable features inside an LLM
slug: sparse-autoencoders
description: Sparse autoencoders turn an LLM's polysemantic neurons into millions of readable features, from DNA to the Golden Gate Bridge, and let researchers steer the model.
date: 2026-12-02
series: ai-explained
youtube: hUek6rEQNHw
facebook: https://facebook.com/reel/1889731759108331
instagram: https://www.instagram.com/p/DgdL9F-jymx/
tags: interpretability, sparse autoencoders, ai safety, llm, anthropic
---
Ask what one neuron in a language model does, **and the answer is often: lots of unrelated things.** Sparse autoencoders are one of the main tools interpretability researchers use to get a cleaner answer.

## The problem: polysemantic neurons

In Anthropic's 2023 paper *Towards Monosemanticity*, the authors write that "many neurons are polysemantic: they respond to mixtures of seemingly unrelated inputs." In a small model they studied, "a single neuron responds to a mixture of academic citations, English dialogue, HTTP requests, and Korean text."

The leading explanation is **superposition**: a model that "represents more independent features of the data than it has neurons." There are more ideas to track than neurons to hold them, so the model packs several ideas into the same neurons.

## The tool: a sparse autoencoder

A sparse autoencoder (SAE) is a small network trained on the model's internal activations. It learns a much larger dictionary of features, and rewrites each activation as a mix of a few of them. Training has two goals at once:

- **Rebuild the activations.** The SAE is trained "to reconstruct the MLP activations" of the model.
- **Stay sparse.** "An L1 penalty to encourage sparsity" pushes most features to zero, so only a few are on for any one input.

The bet is that a sparse feature is easier to name than a neuron.

## 2023: a one-layer model

The first paper used "a one-layer transformer with a 512-neuron MLP layer," and learned dictionaries "from 1× (512 features) to 256× (131,072 features)." Many features came out clean: Arabic script, DNA sequences, base64 strings, Hebrew script.

## 2024: Claude 3 Sonnet

*Scaling Monosemanticity* applied the same idea to a production model, Claude 3 Sonnet, on "residual stream activations halfway through the model." The dictionaries had about 1, 4 and 34 million features, and "the average number of features active ... on a given token was fewer than 300."

Some features were concrete, like one for the Golden Gate Bridge. It is multilingual, and "multimodal (responding to the same concept in both text and images)." Others were abstract: security vulnerabilities in code, deception, sycophancy.

## Steering

Features are not only labels. When the researchers clamped the Golden Gate Bridge feature "to 10× its maximum activation value," the model's behavior changed, and "the model starts to self-identify as the Golden Gate Bridge!" A feature you can find, you can also turn up or down. That is why this work matters for safety research: features tied to deception or unsafe code are things you might want to detect or dampen.

## The catch

SAEs are not a full explanation of a model yet:

- **Dead features.** Some features never fire: "roughly 2% for the 1M SAE, 35% for the 4M SAE, and 65% for the 34M SAE."
- **Unexplained variance.** "The SAE reconstruction explained at least 65% of the variance," so part of what the model does is still missing.
- **Cost.** "Training SAEs on larger models is computationally intensive," and the paper calls scaling feature exploration an open problem.

> Find the features. Then steer them.

## Sources

- [Anthropic: Towards Monosemanticity: Decomposing Language Models With Dictionary Learning (2023)](https://transformer-circuits.pub/2023/monosemantic-features/)
- [Anthropic: Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet (2024)](https://transformer-circuits.pub/2024/scaling-monosemanticity/)
