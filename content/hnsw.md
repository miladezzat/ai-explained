---
title: HNSW vector indexes: how vector search skips the scan
slug: hnsw
description: HNSW stacks graphs of vectors in layers, sparse at the top and dense at the bottom, so a query finds its near neighbors in a few greedy hops instead of a full scan.
date: 2026-12-04
series: ai-explained
youtube: 9bnxKvqFgHI
facebook: https://facebook.com/reel/1700282504843936
instagram: https://www.instagram.com/p/DghsfTKDo_3/
tags: vector search, hnsw, rag, vector database, embeddings
---
Comparing a query to every stored vector does not scale. **HNSW is a graph that lets you skip most of that work.** It is the index behind many vector databases, and it comes from the 2016 paper *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs* by Yury Malkov and Dmitry Yashunin.

## Approximate on purpose

Exact nearest neighbor search means checking every vector. HNSW does approximate nearest neighbor (ANN) search instead: it may miss a true neighbor now and then, and in return it is far faster. For retrieval in a RAG system, that trade is usually worth it (general practice, not from the paper).

## A stack of graphs

Each vector is a node, linked to vectors near it. Following links from any node moves you closer to a query. HNSW "incrementally builds a multi-layer structure consisting from hierarchical set of proximity graphs (layers) for nested subsets of the stored elements": every layer holds a subset of the layer below, and the bottom layer holds everything.

Which layers a vector joins is random. "The maximum layer in which an element is present is selected randomly with an exponentially decaying probability distribution", so most vectors live only at the bottom and very few reach the top. The authors note this is "very similar to a well-known 1D probabilistic skip list structure": the upper layers work like express lanes.

## How a search runs

Search is "an iterative greedy search starting from the top layer and finishing at the zero layer." On each layer it hops to whichever neighbor is closer to the query, and when no neighbor is closer it drops down a layer and continues from there. Long jumps happen at the top, fine steps at the bottom. Under the paper's ideal assumptions, this "allows a logarithmic complexity scaling."

## The settings that matter

- **M** is the number of links per node. "A reasonable range of M is from 5 to 48." Higher M helps recall on high-dimensional data but costs memory.
- The bottom layer gets more links: "2·M is a good choice for M_max0."
- **efConstruction** sets how many candidates the build considers when picking neighbors, and **ef** does the same for each query. Raising ef trades speed for recall at query time.

When choosing neighbors, HNSW prefers ones that point in different directions rather than the very closest few, making "connections in diverse directions." The paper finds this helps most on clustered and low-dimensional data.

## What it costs

HNSW supports "truly incremental indexing": you can add vectors one at a time without rebuilding. The price is memory. Link storage grows with M, at "about 60-450 bytes per object" for the index on top of the vectors themselves. In the paper's tests, HNSW was shown to "strongly outperform previous opensource state-of-the-art vector-only approaches."

If your vector search is slow or misses obvious matches, tuning ef at query time is usually the first knob to try, before rebuilding with a different M (general practice, not from the paper).

> Climb down the layers. Find the neighbors.

## Sources

- [Malkov and Yashunin: Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs (arXiv 1603.09320)](https://arxiv.org/abs/1603.09320)
