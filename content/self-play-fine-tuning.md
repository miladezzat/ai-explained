---
title: "Self-play fine-tuning (SPIN): a model that improves by beating its old self"
slug: self-play-fine-tuning
description: How SPIN turns supervised fine-tuning into a game between a model and its previous version, with no new human labels, and what it achieved on Zephyr-7B.
date: 2026-12-16
series: ai-explained
youtube: _exDixuuwQQ
facebook: https://facebook.com/reel/1180722477792092
instagram: https://www.instagram.com/p/DhBQLsrDvgg/
tags: fine-tuning, self-play, spin, llm training, preference optimization
---
What if a model could improve by playing against itself, with no new human data? **That is self-play fine-tuning.**

## The problem: SFT stalls

Supervised fine-tuning (SFT) trains a model on human-written answers. But once a model has learned that dataset, training longer on it stops helping. In the SPIN paper, "SFT on further epochs 2 and 3 fails to yield more than 1% improvement."

## SPIN

In 2024, UCLA researchers Zixiang Chen, Yihe Deng, Huizhuo Yuan, Kaixuan Ji and Quanquan Gu introduced [Self-Play Fine-Tuning Converts Weak Language Models to Strong Language Models](https://arxiv.org/abs/2401.01335) (ICML 2024). The goal is "growing a strong LLM out of a weak one without the need for acquiring additional human-annotated data."

Training becomes a game with two players, both copies of the same model:

1. **The opponent** is "the old LLM." It writes its own answers to the prompts in the fine-tuning set.
2. **The main player** is "the new LLM." It learns to tell those self-generated answers apart from the human answers.
3. For each prompt, the human answer is the one to prefer and the model's own answer is the one to push away.
4. The improved model becomes the next opponent, and the game repeats.

In the paper's words, "the LLM generates its own training data from its previous iterations, refining its policy by discerning these self-generated responses from those obtained from human-annotated data." No new labels are needed, only the original SFT data.

## Why it stops at the right place

The authors prove that "the global optimum to the training objective function of our method is achieved only when the LLM policy aligns with the target data distribution." Once the model's answers are indistinguishable from the human ones, there is nothing left to push away.

## Connections to DPO and GANs

The training loss "bears resemblance to direct preference optimization (DPO)." The difference is where the rejected answers come from: in DPO they come from a preference dataset, in SPIN they are the model's own earlier outputs. (For other ways a model learns from its own outputs, see the [rejection sampling fine-tuning](https://ai.miladezzat.com/rejection-sampling/) and [GRPO](https://ai.miladezzat.com/grpo/) explainers.) The authors also note that "the self-play mechanism in our method resembles the idea of generative adversarial networks (GAN)," with old and new copies of one model in the generator and discriminator roles.

## Results

The experiments start from `zephyr-7b-sft-full`, "a fine-tuned LLM based on Mistral-7B," and use 50k prompts sampled from the Ultrachat200k SFT dataset.

- On the Hugging Face Open LLM Leaderboard, SPIN "improves the base model's average score from 58.14 to 63.16" after four iterations (60.80, 62.12, 62.97, then 63.16).
- It can "even outperform models trained through direct preference optimization (DPO) supplemented with extra GPT-4 preference data."
- Gains shrink each round, about +2.66, +1.32, +0.85 and finally +0.19 points: "the degree of improvement gradually approaches zero."

## Tip

General practice: self-play can only pull a model toward its reference data, not past it, so the quality of your SFT dataset sets the ceiling. Track a held-out benchmark each round and stop when the gains flatten.

> Beat your old self, one round at a time.

## Sources

- [Chen, Deng, Yuan, Ji, Gu, "Self-Play Fine-Tuning Converts Weak Language Models to Strong Language Models" (arXiv 2401.01335, ICML 2024)](https://arxiv.org/abs/2401.01335)
