---
title: "RAFT: retrieval-augmented fine-tuning explained"
slug: raft
description: How RAFT fine-tunes a model for RAG in one domain by training on golden and distractor documents with cited, chain-of-thought answers, and what the Berkeley paper found.
date: 2026-12-20
series: ai-explained
youtube: nfZeo6VZhVc
facebook: https://facebook.com/reel/1878811873155578
instagram: https://www.instagram.com/p/DhKeMHSDxDP/
tags: rag, fine-tuning, llm, retrieval, domain adaptation
---
Your retriever returns five documents. **Four are noise. Can your model tell?** RAFT, retrieval-augmented fine-tuning, trains a model for exactly that situation.

## Studying for an open-book exam

The 2024 UC Berkeley paper [RAFT: Adapting Language Model to Domain Specific RAG](https://arxiv.org/abs/2403.10131) (Zhang, Patil, Jain, Shen, Zaharia, Stoica and Gonzalez) frames it as an exam. Plain RAG is "equivalent to taking an open-book exam without studying." RAFT is "analogous to studying for an open-book exam by recognizing relevant, and irrelevant retrieved documents."

The target setting is narrow on purpose: adapt a model to **one domain** where it will always answer with retrieved documents in its context.

## The training data

Each training example has a question, a set of documents and a chain-of-thought answer. The documents come in two kinds:

- **Golden** documents, "the documents from which the answer to the question can be deduced";
- **Distractor** documents, which "do not contain answer-relevant information."

In their experiments they "consistently employ a training setup consisting of one golden document alongside four distractor documents." For a fraction of the questions, they go further: "we include no golden document and only include distractor documents." That pushes the model to learn the domain itself instead of always reading the answer from the context.

How big should that fraction be? Keeping the golden document in 80 percent of examples "appears to enhance the model's performance on RAG tasks," but the best mix varied by dataset, "with P% ranging from 40%, 60%, and 100%."

## Answers that cite their source

The answers are chain-of-thought reasoning that quotes the exact lines used, "inside ##begin_quote## and ##end_quote##," before giving the final answer. Training the model to point at its evidence is part of what teaches it which document to trust.

## Results

They fine-tuned Llama 2 7B and tested on PubMed QA, HotpotQA and API documentation from the Gorilla APIBench (HuggingFace, Torch Hub, TensorFlow Hub). From Table 1:

| | HotpotQA | HuggingFace |
|---|---|---|
| Llama 2 7B + RAG | 0.03 | 26.43 |
| Domain fine-tuning + RAG | 4.41 | 42.59 |
| GPT-3.5 + RAG | 41.5 | 29.08 |
| **RAFT (Llama 2 7B)** | **35.28** | **74.00** |

RAFT beat GPT-3.5 with RAG on four of the five datasets; HotpotQA was the exception.

Two ablations stand out:

1. **Chain of thought matters.** Without it, HotpotQA fell from 35.28 to 25.62 and HuggingFace from 74.00 to 59.07.
2. **Distractors buy robustness.** Training with them "makes the model more resilient to fluctuations in the number of documents encountered during testing."

For related approaches, see [Self-RAG](https://ai.miladezzat.com/self-rag/), which teaches a model when to retrieve, and [agentic RAG](https://ai.miladezzat.com/agentic-rag/).

## Tip

General practice: build your distractors from what your real retriever returns for each question, not from random documents. Hard, plausible distractors are what the model actually meets in production.

> Study the docs, then take the test.

## Sources

- [Zhang et al., "RAFT: Adapting Language Model to Domain Specific RAG" (arXiv 2403.10131)](https://arxiv.org/abs/2403.10131)
- [UC Berkeley Sky Computing Lab: RAFT project page](https://sky.cs.berkeley.edu/project/raft/)
