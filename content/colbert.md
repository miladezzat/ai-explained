---
title: ColBERT late interaction retrieval: one vector per token
slug: colbert
description: ColBERT encodes queries and documents separately, keeps one embedding per token, and scores them with a cheap MaxSim step, getting close to cross-encoder quality at retrieval speed.
date: 2026-12-04
series: ai-explained
youtube: -JI0RCT6PWM
facebook: https://facebook.com/reel/2198658650732923
instagram: https://www.instagram.com/p/DgiU9aamAe-/
tags: rag, retrieval, colbert, vector search, embeddings
---
Squeezing a whole document into one vector loses detail. **ColBERT keeps a vector for every token.** It comes from the SIGIR 2020 paper *ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT* by Omar Khattab and Matei Zaharia at Stanford.

## The trade-off it targets

Before ColBERT, neural retrieval forced a choice between accuracy and speed.

- A **cross encoder** feeds the query and a document into BERT together. It sees every word of both, so it is accurate, but it has to run once per document, which is far too slow for a whole collection.
- A **single-vector model** encodes the query and each document separately into one vector each. That is fast, since documents can be indexed ahead of time, but one vector has to hold everything a passage says.

## Late interaction

ColBERT "introduces a late interaction architecture that independently encodes the query and the document using BERT and then employs a cheap yet powerful interaction step." Encoding stays separate, like a single-vector model, but nothing is squeezed: each token keeps its own contextualized embedding, so query and document become "bags" of vectors.

The interaction step is MaxSim. For each query token, ColBERT finds "the maximum cosine similarity" with any document token, then adds those maxima up. The sum is the relevance score. A query word that matches one specific phrase deep in a passage still counts fully, instead of being averaged away.

## Making it efficient

- Because documents are encoded on their own, ColBERT can "pre-compute document representations offline." At query time only the query runs through BERT.
- Queries are padded with BERT's `[mask]` tokens to a fixed 32 positions, which the paper calls "query augmentation."
- A linear layer projects each embedding down to 128 dimensions, keeping storage and comparisons cheap.

Against BERT-based rankers, ColBERT ran "two orders-of-magnitude faster" while "requiring four orders-of-magnitude fewer FLOPs per query." It can also retrieve end to end from a large collection, using a vector-similarity index (the paper used faiss) to find candidates before scoring them with MaxSim.

## The cost, and ColBERTv2

Storing a vector per token makes the index much larger than one vector per passage. The ColBERTv2 paper says late interaction "inflates the space footprint of these models by an order of magnitude." ColBERTv2 answers with "an aggressive residual compression mechanism with a denoised supervision strategy," "reducing the space footprint of late interaction models by 6--10×."

If single-vector retrieval in your RAG system misses passages that clearly contain the answer, a late interaction retriever or reranker is worth testing on your own queries (general practice, not from the papers).

> Keep every token. Match them late.

## Sources

- [Khattab and Zaharia: ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT (arXiv 2004.12832)](https://arxiv.org/abs/2004.12832)
- [Santhanam et al.: ColBERTv2: Effective and Efficient Retrieval via Lightweight Late Interaction (arXiv 2112.01488)](https://arxiv.org/abs/2112.01488)
