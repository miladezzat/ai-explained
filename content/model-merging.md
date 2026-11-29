---
title: Model merging: combine models without retraining
slug: model-merging
description: Model merging combines two or more trained models into one, often without a GPU. How model soups, task arithmetic, TIES-Merging, SLERP and MergeKit work.
date: 2026-11-29
series: ai-explained
youtube: NzldXnhh0sc
facebook: https://facebook.com/reel/1681951893421387
instagram: https://www.instagram.com/p/DgUYlr1DrgM/
tags: llm, fine-tuning, model merging, open source, machine learning
---
You fine-tuned one model for code and one for chat. **What if you could combine them, without training?** That is the idea behind model merging. In the words of Maxime Labonne's Hugging Face guide, "Model merging is a technique that combines two or more LLMs into a single model."

## Why people merge

The same guide calls it "a relatively new and experimental method to create new models for cheap (no GPU required)," and shows mergekit splitting models into shards "that can be computed on a CPU with low RAM." NVIDIA's introduction adds two practical benefits: merging "reduces experimentation waste by repurposing 'failed experiments'" and offers a cheaper alternative to joint training.

## Model soups

The simplest merge is a model soup. NVIDIA describes it as "averaging the resultant model weights created by hyperparameter optimization experiments." The greedy variant adds models to the soup one at a time and, per NVIDIA, "ensures that the resulting Model Soup is at least as good as the best individual model."

## Task vectors and task arithmetic

A task vector captures what fine-tuning changed. NVIDIA: "Task Vectors can be simply obtained from customization weights by subtracting out the base model weights." Task arithmetic then combines several task vectors and adds the result back into the base model, so one model picks up several skills.

## The interference problem

Merging many models at once is where naive averaging breaks. The TIES-Merging paper (NeurIPS 2023) says existing methods "often ignore the interference between parameters of different models, resulting in large performance drops when merging multiple models." It names two causes: "(a) interference due to redundant parameter values and (b) disagreement on the sign of a given parameter's values across models."

## TIES-Merging

TIES stands for "TRIM, ELECT SIGN & MERGE." Its three steps:

1. **Trim:** "resetting parameters that only changed a small amount during fine-tuning."
2. **Elect sign:** "resolving sign conflicts."
3. **Merge:** "merging only the parameters that are in alignment with the final agreed-upon sign."

## Other methods

- **SLERP** (spherical linear interpolation) "is a method used to smoothly interpolate between two vectors," and it is "limited to combining only two models at a time."
- **DARE** uses "an approach similar to TIES," with some differences.
- **Passthrough**: "By concatenating layers from different LLMs, it can produce models with an exotic number of parameters."

## Results, and a caveat

Labonne writes that merging "produced many state-of-the-art models on the Open LLM Leaderboard." He also warns that leaderboard benchmarks are public, so merges built from other merges can inherit contamination, and he recommends "only using non-merge models to create your own merges" if you want honest scores.

## Tooling

MergeKit is "a comprehensive, open-source library designed to facilitate the application of model merging strategies," and its paper reports that "thousands of models have been merged by the open-source community."

## Trying it

General practice: merge fine-tunes that share the same base model and architecture, start with two models and a simple method, then test the merged model on your own evals rather than trusting a public leaderboard.

> Merge the weights. Skip the retraining.

## Sources

- [Hugging Face blog: Merge Large Language Models with mergekit](https://huggingface.co/blog/mlabonne/merge-models)
- [NVIDIA Technical Blog: An Introduction to Model Merging for LLMs](https://developer.nvidia.com/blog/an-introduction-to-model-merging-for-llms)
- [arXiv: TIES-Merging, Resolving Interference When Merging Models](https://arxiv.org/abs/2306.01708)
- [arXiv: Arcee's MergeKit, A Toolkit for Merging Large Language Models](https://arxiv.org/abs/2403.13257)
