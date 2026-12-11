---
title: Contrastive decoding: a small model makes a big one better
slug: contrastive-decoding
description: How contrastive decoding picks each token by subtracting a small amateur model's log probability from a large expert's, with a plausibility constraint, and what it does for text quality and reasoning.
date: 2026-12-11
series: ai-explained
youtube: wbbl8ABS1DM
facebook: https://facebook.com/reel/1186053740444974
instagram: https://www.instagram.com/p/Dgzty5TFKCt/
tags: llm, decoding, inference, text generation, reasoning
---
What if a small model could make a big model write better? **That is contrastive decoding.**

## The idea

The 2022 paper [Contrastive Decoding: Open-ended Text Generation as Optimization](https://arxiv.org/abs/2210.15097), by Xiang Lisa Li, Ari Holtzman, Daniel Fried, Percy Liang, Jason Eisner, Tatsunori Hashimoto, Luke Zettlemoyer and Mike Lewis (Stanford, University of Washington, CMU, Johns Hopkins and FAIR), starts from an observation: "the failures of larger LMs (e.g., repetition, incoherence) are even more prevalent in smaller LMs."

So run two models side by side, a large **expert** and a small **amateur**. "The contrastive objective returns the difference between the likelihood under a large LM" and the small one. For each candidate token, the score is the expert's log probability minus the amateur's.

Our way to picture it: tokens both models like are easy, generic guesses. Tokens only the expert likes carry what the bigger model actually learned.

## Staying plausible

Raw differences on their own can reward odd tokens, for example ones the amateur happens to dislike. So the paper adds a plausibility constraint, which "ensures that the outputs are plausible." A token is only allowed if the expert gives it at least α times the expert's top probability, and "we set α=0.1 throughout the paper." In other words, only tokens with at least 10% of the best token's probability are in the running.

The model pairs were "GPT2-XL v.s. GPT2-small, OPT-13B v.s. OPT-125M," and "CD requires zero additional training": you only need the second, smaller model at inference time.

## Better open-ended text

Across "wikipedia, news and story domains," the paper reports that CD "significantly outperforms four strong decoding algorithms" in automatic and human evaluations. The four are nucleus sampling, top-k, typical decoding and SimCTG (we covered the first two in an [earlier explainer](https://ai.miladezzat.com/top-p-top-k-sampling/)).

## It helps reasoning too

In 2023, Sean O'Brien (UC San Diego and Meta AI) and Mike Lewis (Meta AI) tested it on reasoning in [Contrastive Decoding Improves Reasoning in Large Language Models](https://arxiv.org/abs/2309.09117). They describe it as "a simple, computationally light, and training-free text generation method." Their results:

- It led LLaMA-65B "to outperform LLaMA 2, GPT-3.5 and PaLM 2-L on the HellaSwag commonsense reasoning benchmark."
- On GSM8K math word problems, it led LLaMA-65B "to outperform LLaMA 2, GPT-3.5 and PaLM-540B." That best result, 57.7, used one particular setting of the contrast strength.
- The extra cost was a 3.25% FLOP increase.

## The catch

The same paper says the method "yields mixed results for commonsense reasoning tasks and slightly degrades factual retrieval." It has a section titled "CD can harm factual recall." The study was also "limited mainly to the LLaMA family of models."

## When to use it

General practice: try contrastive decoding for long-form writing and step-by-step reasoning, where repetition and generic text hurt. Test it carefully before using it for fact lookups, and pick an amateur from the same model family as your expert, as both papers do.

## Takeaway

> Let the amateur show you what to avoid.

## Sources

- Li et al., [Contrastive Decoding: Open-ended Text Generation as Optimization](https://arxiv.org/abs/2210.15097) (2022), [code](https://github.com/XiangLi1999/ContrastiveDecoding)
- O'Brien and Lewis, [Contrastive Decoding Improves Reasoning in Large Language Models](https://arxiv.org/abs/2309.09117) (2023)
