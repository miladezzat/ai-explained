---
title: Product quantization for vector search
slug: product-quantization
description: How product quantization squeezes billions of embedding vectors into memory by splitting them into pieces, storing each piece as a one-byte index, and searching with lookup tables.
date: 2026-12-08
series: ai-explained
youtube: ye7z7xfcj6A
facebook: https://facebook.com/reel/3009292226104148
instagram: https://www.instagram.com/p/Dgr_3CxF9iE/
tags: vector search, embeddings, rag, retrieval, ai engineering
---
How do you keep a billion vectors in memory? **Product quantization (PQ) compresses them.** It is the idea behind many large vector indexes, and it trades a little accuracy for a huge cut in memory.

## Raw vectors are heavy

A 768-dimension embedding stored as 32-bit floats takes 3,072 bytes. The Faiss wiki lists the cost of an exact flat index as `4*d` bytes per vector, so a billion such vectors need about three terabytes of RAM (simple arithmetic, used here as an illustration).

## Split, then quantize each piece

Product quantization comes from Hervé Jégou, Matthijs Douze and Cordelia Schmid's paper *Product quantization for nearest neighbor search* (IEEE TPAMI, 2011). The idea is to "decompose the space into a Cartesian product of low-dimensional subspaces and to quantize each subspace separately."

In practice, as the Faiss wiki puts it, "vectors are split into sub-vectors that are each quantized to a few bits (usually 8)." Each piece is replaced by the index of its nearest entry, so "a vector is represented by a short code composed of its subspace quantization indices."

The memory cost becomes `ceil(M * nbits / 8)` bytes per vector, where `M` is the number of pieces. With 64 pieces at 8 bits each, our 3,072-byte vector becomes a 64-byte code: 48 times smaller, and a billion vectors fit in about 64 gigabytes.

## The catch: it is lossy

PQ is "a lossy compression," and Faiss is clear about the consequence: "since the vectors are not stored exactly, the distances that are returned by the search method are also approximations."

## Asymmetric distance and lookup tables

The paper's trick is to keep the query exact and compare it against the codes. In the authors' words, "an asymmetric version increases precision, as it computes the approximate distance between a vector and a code."

This is also what makes PQ fast. For each query, the index builds a look-up table per sub-quantizer; with 8-bit codes, "8-bit PQ produces 256 LUT entries." The distance to any stored vector is then a sum of table entries, one per piece, instead of full floating-point vector math.

## Add an inverted file

Scanning every code is still a lot of work at billion scale. The paper uses PQ "in combination with an inverted file system": k-means splits the data into cells, a search probes only the nearest few cells (the `nprobe` setting in Faiss), and PQ encodes the residuals inside them. Faiss calls this `IndexIVFPQ`, or "IVFADC (coarse quantizer+PQ on residuals)," and describes it as "probably the most useful indexing structure for large-scale search." The paper's approach was "validated on a data set of two billion vectors."

## Tuning tips

- The dimension must divide evenly into the pieces: Faiss notes that "d should be a multiple of m."
- More bytes per code usually means better accuracy, at the cost of memory (general practice).
- If recall matters, re-rank the top candidates with the original vectors stored elsewhere (general practice).

Split, quantize, look it up.

## Sources

- Jégou, Douze and Schmid, [Product quantization for nearest neighbor search](https://hal-univ-rennes1.archives-ouvertes.fr/inria-00514462) (IEEE TPAMI 2011; [summary](https://bengravell.github.io/knowledge-base/papers/2011_jegou_product_quantization_for_nearest_neighbor/))
- Faiss wiki, [Faiss indexes](https://github.com/facebookresearch/faiss/wiki/Faiss-indexes)
- Faiss wiki, [Lower memory footprint](https://github.com/facebookresearch/faiss/wiki/Lower-memory-footprint)
- Faiss wiki, [Fast accumulation of PQ and AQ codes (FastScan)](https://github.com/facebookresearch/faiss/wiki/Fast-accumulation-of-PQ-and-AQ-codes-(FastScan))
