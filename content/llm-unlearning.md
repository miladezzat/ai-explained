---
title: LLM unlearning: making a model forget
slug: llm-unlearning
description: How researchers try to remove specific knowledge from trained LLMs, from Microsoft's Harry Potter experiment to the TOFU and WMDP benchmarks, and why forgetting is still approximate.
date: 2026-12-08
series: ai-explained
youtube: XwgbfhYAlGc
facebook: https://facebook.com/reel/4678267289081418
instagram: https://www.instagram.com/p/DgrkT4NFQ8P/
tags: llm, privacy, safety, training, ai engineering
---
Can you make a trained model forget something? **That is LLM unlearning.** Training data can include copyrighted text, personal data or toxic content, and once it is baked into the weights, "completely retraining the model" is, as one paper puts it, "both time-consuming and resource-intensive." Unlearning tries to remove just the unwanted knowledge.

## Forgetting Harry Potter

In *Who's Harry Potter? Approximate Unlearning in LLMs* (2023), Ronen Eldan and Mark Russinovich at Microsoft tried to make Llama 2 7B forget the Harry Potter books. Their method has three steps:

1. Train a **reinforced model** further on the target data "to identify the tokens that are most related to the unlearning target."
2. "Replace idiosyncratic expressions in the target data with generic counterparts." The paper calls the distinctive terms *anchor terms* and their replacements *generic translations*.
3. "Finetune the model on these alternative labels," so it learns to predict the generic continuation instead.

The result: "in about 1 GPU hour of finetuning, we effectively erase the model's ability to generate or recall Harry Potter-related content," while performance on common benchmarks "remains almost unaffected."

## How do you prove it forgot?

*TOFU: A Task of Fictitious Unlearning for LLMs* (Maini et al., 2024) built a controlled test. It contains "200 diverse synthetic author profiles, each consisting of 20 question-answer pairs." Because the authors are made up, a model can only know them from fine-tuning. You then unlearn "a subset of these profiles called the forget set" and compare the result to "the gold standard retain models that are never trained on the sensitive data."

The verdict was sobering: "none of the baselines we consider show effective unlearning," and the authors describe existing methods as "weak attempts at unlearning."

## Unlearning dangerous knowledge

*The WMDP Benchmark* (Li et al., ICML 2024) targets a different risk: misuse. It is "a dataset of 3,668 multiple-choice questions" that serve as a "proxy measurement of hazardous knowledge in biosecurity, cybersecurity, and chemical security."

The paper also proposes a method, RMU, which "perturbs model activations on hazardous data while preserving model activations on benign data." According to the authors, "RMU significantly reduces model performance on WMDP, while mostly retaining general capabilities on MMLU." Note the word *mostly*: forgetting one thing selectively still has a cost.

## What this means in practice

Unlearning is still approximate. A model that stops answering a question directly may still hold traces of the knowledge, so test for leftovers with rephrased and indirect prompts before you rely on it (general practice, not from the papers).

The simplest fix is design: when you can, keep sensitive or fast-changing data out of training entirely and serve it from a retrieval store, where deleting a record actually deletes it (general practice).

Forgetting is hard. Measure it.

## Sources

- Eldan and Russinovich, [Who's Harry Potter? Approximate Unlearning in LLMs](https://arxiv.org/abs/2310.02238) (arXiv 2310.02238)
- Maini et al., [TOFU: A Task of Fictitious Unlearning for LLMs](https://arxiv.org/abs/2401.06121) (arXiv 2401.06121)
- Li et al., [The WMDP Benchmark: Measuring and Reducing Malicious Use With Unlearning](https://arxiv.org/abs/2403.03218) ([ICML 2024](https://proceedings.mlr.press/v235/li24bc))
