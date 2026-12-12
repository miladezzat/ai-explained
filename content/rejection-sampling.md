---
title: "Rejection sampling fine-tuning: sample many, keep the best"
slug: rejection-sampling
description: How rejection sampling fine-tuning works, from Alibaba DAMO Academy's RFT math results to Meta's use of it for Llama 2-Chat.
date: 2026-12-12
series: ai-explained
youtube: fVEDD3i1nZc
facebook: https://facebook.com/reel/4588693844609435
instagram: https://www.instagram.com/p/Dg2SUM1icuh/
tags: fine-tuning, rlhf, llm, reasoning, training
---
Sample many answers, keep the best, and train on them. **That is rejection sampling fine-tuning.**

## The idea

You generate several outputs for each prompt, throw away the bad ones, and fine-tune the model on what is left. The filter can be a check that the final answer is correct, or the top score from a reward model. Everything after the filter is ordinary supervised fine-tuning.

## RFT for math

In 2023, a team at Alibaba DAMO Academy named it RFT in [Scaling Relationship on Learning Mathematical Reasoning with Large Language Models](https://arxiv.org/abs/2308.01825) and tested it on GSM8K math word problems. Their definition: "RFT uses supervised models to generate and collect correct reasoning paths as augmented fine-tuning datasets."

The recipe:

- For each training question, they sampled k = 100 candidate reasoning paths "with a temperature of 0.7."
- They filtered out "reasoning paths with wrong answers ... or wrong calculations based on Python evaluation."
- They removed "other reasoning paths with the same list of equations to deduplicate similar reasoning paths," so only distinct solutions were kept.

## What they found

- Diversity matters: "with augmented samples containing more distinct reasoning paths, RFT improves mathematical reasoning performance more."
- Combining rejection samples from several models pushed "LLaMA-7B to an accuracy of 49.3% on GSM8K which outperforms the supervised fine-tuning (SFT) accuracy of 35.9%."
- Weaker models gain most: "RFT brings more improvement for less performant LLMs." At the top end, "For 33B models, RFT does not improve performance compared to SFT."

## Llama 2-Chat

Meta used the same idea in the RLHF stage of [Llama 2](https://arxiv.org/abs/2307.09288). In rejection sampling fine-tuning, "We sample K outputs from the model and select the best candidate with our reward." Two details stand out:

- "We perform rejection sampling only with our largest 70B Llama 2-Chat." Then "All smaller models are fine-tuned on rejection sampled data from the larger model, thus distilling the large-model capabilities into the smaller ones."
- They trained successive versions, RLHF-V1 to V5. "Until RLHF (V4), we used only Rejection Sampling fine-tuning, and after that, we combined the two sequentially, applying PPO on top of the resulted Rejection Sampling checkpoint before sampling again."

The paper contrasts the two methods by breadth and depth. Breadth: "in Rejection Sampling, the model explores K samples for a given prompt, while only one generation is done for PPO." Depth: in PPO, each sample comes from the policy updated by the previous gradient step.

## Why people like it

Our summary, not a claim from either paper: the appeal is simplicity. You only need sampling, a filter and the supervised fine-tuning code you already have, with no reinforcement learning loop to keep stable. That links it to ideas covered earlier, like [self-consistency sampling](https://ai.miladezzat.com/self-consistency/) and [process reward models](https://ai.miladezzat.com/process-reward-models/), which also generate many candidates and pick among them.

## Tips

General practice: use a filter you can trust, such as unit tests, exact answers or a well-checked reward model, because the model will learn whatever passes. And keep the kept samples varied, which matches the RFT finding that distinct paths help most.

## Takeaway

> Sample wide, keep the best, train on it.

## Sources

- Yuan et al. (Alibaba DAMO Academy), [Scaling Relationship on Learning Mathematical Reasoning with Large Language Models](https://arxiv.org/abs/2308.01825) (arXiv 2308.01825)
- Touvron et al. (Meta), [Llama 2: Open Foundation and Fine-Tuned Chat Models](https://arxiv.org/abs/2307.09288) (arXiv 2307.09288), section 3.2.3
