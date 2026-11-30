---
title: Constitutional AI: how a model learns from principles, not raters
slug: constitutional-ai
description: Constitutional AI trains a harmless assistant from written principles and AI feedback instead of human harm labels. How it works, what RLAIF is, and Claude's 2026 constitution.
date: 2026-11-30
series: ai-explained
youtube: lUonE4hIMe4
facebook: https://facebook.com/reel/1179468868375298
instagram: https://www.instagram.com/p/DgYCkLPD8Pi/
tags: ai safety, alignment, rlhf, llm training, claude
---
How do you make a model harmless without labeling every bad answer? **Give it a constitution.** That is the idea behind Constitutional AI, a method Anthropic published in December 2022.

## The idea

The paper trains an assistant "without any human labels identifying harmful outputs. The only human oversight is provided through a list of rules or principles." That list is the constitution.

Why bother? Classic RLHF relies on people comparing model answers. As general practice, that is slow and expensive to scale, and every new behavior means another round of labeling.

## Phase 1: critique and revise

The first phase is supervised learning. The researchers "sample from an initial model, then generate self-critiques and revisions, and then finetune the original model on revised responses."

In practice, the model answers a red team prompt, critiques its own answer against a principle, and rewrites it to fix the problems. The paper says "We have written a total of 16 different principles," and they "are randomly sampled at each revision step."

## Phase 2: RL from AI feedback

The second phase is reinforcement learning. The new model writes two answers to a prompt, and the researchers "use a model to evaluate which of the two samples is better, and then train a preference model from this dataset of AI preferences." That preference model becomes the reward signal.

This is why the method is called "RL from AI Feedback (RLAIF)". One detail is easy to miss: humans did not disappear. The paper says "we use human labels for helpfulness, but only AI labels for harmlessness."

## What it produced

The goal was "a harmless but non-evasive AI assistant that engages with harmful queries by explaining its objections to them." Instead of refusing with a canned line, the model explains why it won't help.

Both phases "can leverage chain-of-thought style reasoning to improve the human-judged performance and transparency of AI decision making."

## Where the principles come from

Anthropic's 2023 post on Claude's constitution said it "draws from a range of sources including the UN Declaration of Human Rights," and also included "values inspired by global platform guidelines, such as Apple's terms of service."

## The 2026 constitution

In January 2026, Anthropic published a new constitution for Claude. The post notes that "Our previous Constitution was composed of a list of standalone principles," and that to shape good judgment "we need to explain this to them rather than merely specify what we want them to do."

It lists four core properties: broadly safe, broadly ethical, compliant with Anthropic's guidelines, and genuinely helpful. When they conflict, Claude "should generally prioritize these properties in the order in which they're listed." The full text is released under a Creative Commons CC0 1.0 Deed.

## The lesson for your app

General practice: when you write a system prompt or a policy for your own model, write the rules down and give the reasons behind them. Reasons help a model handle the cases your rules didn't foresee.

> Write the principles. Let AI give the feedback.

## Sources

- [Bai et al., Constitutional AI: Harmlessness from AI Feedback (arXiv 2212.08073)](https://arxiv.org/abs/2212.08073)
- [Anthropic: Claude's Constitution (2023)](https://www.anthropic.com/news/claudes-constitution)
- [Anthropic: Claude's new constitution (2026)](https://www.anthropic.com/news/claude-new-constitution)
