---
title: Mixture of agents: many LLMs, one better answer
slug: mixture-of-agents
description: How Mixture-of-Agents layers several LLMs as proposers and aggregators, why it beat GPT-4o on AlpacaEval 2.0 with open models, and what it costs in latency.
date: 2026-12-06
series: ai-explained
youtube: IKInRWejXpY
facebook: https://facebook.com/reel/28294310230245546
instagram: https://www.instagram.com/p/DgnezknnPSD/
tags: llm, agents, ensembles, evaluation, ai engineering
---
What if several models answered, and one combined the best parts? **That is mixture of agents.** The idea comes from *Mixture-of-Agents Enhances Large Language Model Capabilities* by Junlin Wang, Jue Wang, Ben Athiwaratkun, Ce Zhang and James Zou (2024, later an ICLR 2025 poster).

## Collaborativeness

The paper starts from an observation it calls the collaborativeness of LLMs: "an LLM tends to generate better responses when presented with outputs from other models, even if these other models are less capable by itself." In other words, reading other answers first helps a model write a better one, even when those answers are weaker than what it would produce alone.

## Proposers, aggregators and layers

Mixture-of-Agents (MoA) turns that into an architecture with two roles:

- **Proposers** "excel at generating useful reference responses for use by other models."
- **Aggregators** are "proficient in synthesizing responses from other models into a single, high-quality output."

The models are arranged in layers, and "each agent takes all the outputs from agents in the previous layer as auxiliary information in generating its response." The [reference code](https://github.com/togethercomputer/MoA) gives the aggregator a system prompt that asks it to "critically evaluate the information provided in these responses, recognizing that some of it may be biased or incorrect."

The main setup used 3 MoA layers with six open-source proposers (Qwen1.5-110B-Chat, Qwen1.5-72B-Chat, WizardLM-8x22B, LLaMA-3-70B-Instruct, Mixtral-8x22B and dbrx-instruct), and Qwen1.5-110B-Chat as the aggregator in the last layer.

## Results

On AlpacaEval 2.0, MoA scored 65.1% using only open-source models, ahead of GPT-4 Omni at 57.5%. With GPT-4o as the aggregator it reached 65.7%. MoA-Lite, a cheaper 2-layer version, scored 59.3%, which the authors describe as "more cost-effective than GPT-4o while achieving a 1.8% improvement in quality." The paper also evaluates on MT-Bench and FLASK.

Two findings matter if you build one:

- **Roles are not interchangeable.** "WizardLM demonstrated excellent performance as an proposer model but struggled to maintain its effectiveness in aggregating responses from other models," while GPT-4o, Qwen1.5 and LLaMA-3 did well in both roles.
- **Diversity helps.** With six proposers, different models scored 61.3% against 56.7% for six samples from the same model: "using multiple different LLMs consistently yielded better results."

## How it relates to mixture of experts

The name is deliberate. MoA "extends the MoE concept to the model level," but it "operates entirely through the prompt interface rather than requiring modifications to internal activations or weights," and it "does not require any fine-tuning."

## The trade-off

The paper is clear about the main limitation: "the model cannot decide the first token until the last MoA layer is reached," which "potentially results in a high Time to First Token (TTFT)." Every extra layer also means more model calls, so measure cost and latency on your own traffic before you ship it (general practice, not from the paper).

Ask many models. Let one synthesize.

## Sources

- Wang, Wang, Athiwaratkun, Zhang and Zou, [Mixture-of-Agents Enhances Large Language Model Capabilities](https://arxiv.org/abs/2406.04692) (arXiv 2406.04692; [ICLR 2025 poster](https://iclr.cc/virtual/2025/poster/28787))
- [togethercomputer/MoA on GitHub](https://github.com/togethercomputer/MoA)
