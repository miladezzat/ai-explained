---
title: Multi-token prediction: teaching LLMs to look ahead
slug: multi-token-prediction
description: Multi-token prediction trains an LLM to predict several future tokens at once. It improved code results in Meta's study and speeds up inference through self-speculative decoding.
date: 2026-12-03
series: ai-explained
youtube: 2GHvWgIIz4c
facebook: https://facebook.com/reel/2792727484475296
instagram: https://www.instagram.com/p/DgfwSy-jqS4/
tags: llm, training, inference, speculative decoding, machine learning
---
Language models write one token at a time. **What if they learned to look a few tokens ahead?** That is the idea behind multi-token prediction (MTP).

## From one token to several

"Large language models such as GPT and Llama are trained with a next-token prediction loss." At every position, the model has one job: guess the next token.

Multi-token prediction asks for more. At each position, the model predicts the next few tokens at once. In the 2024 paper *Better & Faster Large Language Models via Multi-token Prediction*, researchers at Meta used n "independent output heads, operating on top of a shared model trunk." The trunk builds one representation, and head 1 predicts the next token, head 2 the token after, and so on.

## Training cost

The extra heads do not slow training down: the paper reports "no overhead in training time for both code and natural language models." To keep memory low, "we sequentially compute the forward and backward pass of each independent output head", so the large output layers never all sit in memory at once.

## Better results, at scale

The authors found "The method is increasingly useful for larger model sizes." At 13B parameters the difference on coding benchmarks was large: "Our 13B parameter models solves 12 % more problems on HumanEval and 17 % more on MBPP than comparable next-token models." It also helps byte-level models, where it "unlocks efficient byte level training."

## A free speedup at inference

You don't have to throw the extra heads away after training. "Multi-token prediction enables self-speculative decoding": the extra heads draft the next few tokens, and the model checks them in one pass, keeping the ones that match what it would have written anyway. There is no separate draft model to train or serve. With 4-token prediction, this made models "up to 3 times faster at inference time across a wide range of batch-sizes."

## DeepSeek-V3

DeepSeek-V3 brought the idea into a production model. "DeepSeek-V3 introduces a Multi-Token Prediction (MTP) framework", and "each MTP module uses a single layer." In practice, "an MTP module achieves an acceptance rate of 80% to 90% for predicting the second subsequent token", "which increases the generation TPS by 1.8x compared to the scenario without the MTP module."

## Why it matters

Multi-token prediction changes only the training objective, not how the model is used. In Meta's results, large models got better at code, and they came with built-in draft heads for faster decoding. The trade-off (general observation, not from these papers) is that the benefit depends on scale and on the task, so it is worth measuring on your own workload.

> Look ahead. Write faster.

## Sources

- [Gloeckle et al. (Meta): Better & Faster Large Language Models via Multi-token Prediction (arXiv 2404.19737)](https://arxiv.org/abs/2404.19737)
- [Insights into DeepSeek-V3: Scaling Challenges and Reflections on Hardware for AI Architectures (arXiv 2505.09343)](https://arxiv.org/abs/2505.09343)
