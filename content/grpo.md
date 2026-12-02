---
title: GRPO: how DeepSeek-R1 learned to reason without a critic
slug: grpo
description: GRPO (Group Relative Policy Optimization) replaces PPO's critic with group scores. How it works, why it's cheaper, and how DeepSeek-R1 used it.
date: 2026-12-02
series: ai-explained
youtube: HSMgXLpStrc
facebook: https://facebook.com/reel/1144289565047828
instagram: https://www.instagram.com/p/DgcGvljjMd5/
tags: reinforcement learning, llm training, deepseek, reasoning models
---
DeepSeek-R1's reasoning was trained with a trick called GRPO. **It drops a whole model from classic RL training.** Here's how Group Relative Policy Optimization works, and why it caught on.

## The problem with PPO's critic

Classic reinforcement learning for language models often uses PPO (Proximal Policy Optimization). PPO trains a critic, or value model, next to the policy model, to estimate how good each answer is expected to be. The DeepSeek-R1 paper notes this is a "critic model that is typically the same size as the policy model." That's a second big model to hold in memory and train.

## What GRPO changes

GRPO was introduced in the DeepSeekMath paper as "a variant of Proximal Policy Optimization (PPO)." The key change: "GRPO foregoes the critic model, instead estimating the baseline from group scores, significantly reducing training resources."

It works in three steps, as the Hugging Face LLM course lays out:

1. **Group sampling.** For each question, "GRPO samples a group of outputs" from the current model.
2. **Advantage calculation.** Score each answer with a reward, then grade on a curve: each answer's advantage is its reward minus the group's average, divided by the group's standard deviation.
3. **Policy update.** Answers above the group average become more likely; answers below it become less likely.

A KL penalty against a reference model is added directly to the training objective, which keeps the model from drifting too far from where it started.

Because the group itself is the baseline, there's no critic to train. That saves a lot of memory and compute.

## The results

In DeepSeekMath, GRPO took a 7B instruction-tuned model further: "GSM8K: 82.9% → 88.2%, MATH: 46.8% → 51.7%."

Then came DeepSeek-R1. Its first version, DeepSeek-R1-Zero, was "trained via large-scale reinforcement learning (RL) without supervised fine-tuning (SFT)," using GRPO. The rewards were rule-based: an accuracy reward for correct answers, and a format reward for putting its reasoning inside think tags. The team skipped a neural reward model because it "may suffer from reward hacking in the large-scale reinforcement learning process."

The payoff: "the pass@1 score on AIME 2024 increases from 15.6% to 71.0%."

## The aha moment

During training, R1-Zero learned to stop and reevaluate its own approach mid-answer, spending more thinking time on harder problems. The paper calls this an "aha moment": behavior nobody programmed in, which emerged from the reward alone.

## Trying it

The Hugging Face course notes that "GRPO is also implemented by the excellent TRL team," so you can experiment with it in the TRL library. General practice: GRPO works best when the reward is something you can check in code, like a math answer, a passing unit test, or a valid output format. Start small, and watch for the model gaming whatever you reward.

> Sample a group. Reward the best.

## Sources

- [Shao et al., DeepSeekMath (arXiv 2402.03300)](https://arxiv.org/abs/2402.03300)
- [DeepSeek-AI, DeepSeek-R1 (arXiv 2501.12948)](https://arxiv.org/abs/2501.12948)
- [Hugging Face LLM course: GRPO](https://huggingface.co/docs/course/chapter12/3b)
