---
title: "Self-RAG: retrieve only when needed, then check the answer"
slug: self-rag
description: How Self-RAG trains a model to decide when to retrieve and to critique its own output with reflection tokens, from the 2023 paper by UW, AI2 and IBM.
date: 2026-12-12
series: ai-explained
youtube: J6ud_BPTDKU
facebook: https://facebook.com/reel/1405472442660317
instagram: https://www.instagram.com/p/Dg13DKgjLuO/
tags: rag, retrieval, llm, self-reflection, fact-checking
---
Most retrieval-augmented generation (RAG) systems retrieve on every query, even when they should not. **Self-RAG lets the model decide.**

## The problem with fixed retrieval

A standard RAG pipeline grabs a fixed number of passages and pastes them into the prompt. The [Self-RAG paper](https://arxiv.org/abs/2310.11511) by Akari Asai, Zeqiu Wu, Yizhong Wang, Avirup Sil and Hannaneh Hajishirzi (University of Washington, Allen Institute for AI and IBM Research AI) puts the problem this way: "indiscriminately retrieving and incorporating a fixed number of retrieved passages, regardless of whether retrieval is necessary, or passages are relevant, diminishes LM versatility or can lead to unhelpful response generation." The paper was posted in October 2023, and the [official repository](https://github.com/AkariAsai/self-rag) lists it as an ICLR 2024 oral.

## Reflection tokens

Self-RAG trains one model to retrieve, generate and critique by writing special **reflection tokens** as part of its output. The paper defines four types:

- **Retrieve**: should I fetch passages now? `yes`, `no` or `continue`.
- **IsRel**: is a retrieved passage `relevant` or `irrelevant` to the question?
- **IsSup**: is the generated text `fully supported`, `partially supported` or has `no support` from the passage?
- **IsUse**: how useful is the whole response, on a scale from 5 down to 1?

Because these are ordinary tokens in the vocabulary, the model's output carries its own self-assessment. The repository's examples show outputs like `[Relevant]…[Fully supported][Utility:5]`.

## How it is trained

Hand-labelling every training example with reflection tokens would be expensive. Instead, the authors created supervised data "by prompting GPT-4 to generate reflection tokens", then distilled that knowledge into an in-house critic model. The critic "achieves a higher than 90% agreement with GPT-4-based predictions on most reflection token categories."

That critic then inserted reflection tokens into the training corpus offline. The repository's training data has 150K instances. On that data they trained Self-RAG generators based on Llama 2, released as 7B and 13B models.

## Inference you can tune

At inference, Self-RAG uses "segment-level beam search using the weighted linear sum of the reflection token probabilities as segment score." The repository exposes those weights as settings: `w_rel` for relevance, `w_sup` for support and `w_use` for usefulness, plus a `threshold` (default 0.2) that "controls the frequency of adaptive retrieval." You can also run it in `always_retrieve` or `no_retrieval` mode. So you can lean toward well-supported answers, or toward fewer lookups, without changing the model.

## Results

According to the abstract, "Self-Rag outperforms ChatGPT and retrieval-augmented Llama2-chat on Open-domain QA, reasoning and fact verification tasks," and "it shows significant gains in improving factuality and citation accuracy for long-form generations."

## When to reach for it

General practice, not from the paper: the idea is most useful when many of your queries don't need retrieval at all, or when you need answers checked against sources. Even if you don't fine-tune a Self-RAG model, the same pattern (decide whether to retrieve, grade passages, check support) can be built as separate steps in a pipeline, similar to the [agentic RAG](https://ai.miladezzat.com/agentic-rag/) patterns covered earlier.

## Takeaway

> Retrieve when needed, and check your own work.

## Sources

- Asai, Wu, Wang, Sil, Hajishirzi, [Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://arxiv.org/abs/2310.11511) (arXiv 2310.11511)
- [AkariAsai/self-rag](https://github.com/AkariAsai/self-rag), official code, models and training data
