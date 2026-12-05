---
title: Scaling laws (Chinchilla): why bigger models need more data
slug: chinchilla-scaling-laws
description: DeepMind's Chinchilla paper found that for a fixed compute budget, model size and training data should grow together, and that many large language models of the time were undertrained.
date: 2026-12-05
series: ai-explained
youtube: aac5dToLqbI
facebook: https://facebook.com/reel/29445223085110238
instagram: https://www.instagram.com/p/DgkRcMqD8Ly/
tags: llm, scaling laws, training, deep learning, chinchilla
---
Bigger isn't always better for a language model. **Chinchilla showed many big models were undertrained.** The result comes from *Training Compute-Optimal Large Language Models*, published by Jordan Hoffmann and colleagues at DeepMind in March 2022.

## The question

Training compute is a budget. You can spend it on a bigger model (more parameters) or on more training data (more tokens). The paper set out to find "the optimal model size and number of tokens for training a transformer language model under a given compute budget."

Earlier scaling laws (Kaplan et al., 2020) leaned toward size. For ten times the compute, they suggested "the size of the model should increase 5.5× while the number of training tokens should only increase 1.8×." Labs followed that path, building ever larger models while the amount of training data stayed about the same.

## The experiment

DeepMind trained "over 400 language models ranging from 70 million to over 16 billion parameters on 5 to 500 billion tokens," then estimated the best split between size and data with "three different approaches": fixing model sizes and varying the data, comparing models at equal compute (IsoFLOP profiles), and fitting a formula for the loss. The three pointed the same way.

The answer: "the model size and the number of training tokens should be scaled equally: for every doubling of model size the number of training tokens should also be doubled." By that measure, the large models of the day were "significantly undertrained, a consequence of the recent focus on scaling language models whilst keeping the amount of training data constant."

## Chinchilla vs Gopher

To test the prediction, DeepMind trained Chinchilla with "the same compute budget as Gopher but with 70B parameters and 4× more" data:

| Model | Parameters | Training tokens |
|---|---|---|
| Gopher | 280 billion | 300 billion |
| Chinchilla | 70 billion | 1.4 trillion |

Chinchilla "outperforms Gopher (280B), GPT-3 (175B), Jurassic-1 (178B), and Megatron-Turing NLG (530B) on a large range of downstream evaluation tasks." On MMLU it reached "67.5%" average accuracy, "greater than a 7% improvement over Gopher." And because it is four times smaller than Gopher, it "uses substantially less compute for fine-tuning and inference."

## What changed after

Chinchilla's rule is about the cheapest way to reach a given loss during training. Many newer models deliberately train on far more tokens than that rule suggests, because a smaller model that has seen more data is cheaper to serve for its whole life (general practice, not from the paper). Either way, the lesson stuck: data is half of the scaling story.

> Don't just grow the model. Feed it more data.

## Sources

- [Hoffmann et al.: Training Compute-Optimal Large Language Models (arXiv 2203.15556)](https://arxiv.org/abs/2203.15556)
