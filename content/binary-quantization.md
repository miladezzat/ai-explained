---
title: Binary embedding quantization: 32x smaller vectors
slug: binary-quantization
description: Binary quantization stores one bit per embedding dimension, cutting vector memory 32x. How it works, what it costs in accuracy, and how rescoring and int8 win most of it back.
date: 2026-11-30
series: ai-explained
youtube: u9nsQZlL9Ho
facebook: https://facebook.com/reel/1897003778302055
instagram: https://www.instagram.com/p/DgXYid6nGAP/
tags: embeddings, vector search, rag, quantization, retrieval
---
250 million embeddings can need a terabyte of memory. **What if each number became one bit?** That is binary embedding quantization, and it is one of the cheapest ways to shrink a vector index.

## The memory problem

Hugging Face's guide does the math: "To perform retrieval over 250 million vectors, you would therefore need around 1TB of memory!" Its cost table puts 250 million 1024-dimensional float32 embeddings at 953.67 GB, about $3,623 a month on the cloud memory it priced.

## How binary quantization works

The idea is simple: "we simply threshold normalized embeddings at 0." In the Sentence Transformers docs' words, "if the value is larger than 0, we make it 1, otherwise we convert it to 0." Each 32-bit float becomes a single bit, "resulting in a 32x reduction in memory and storage usage." The same 250 million vectors drop to 29.80 GB.

## Hamming distance

Binary vectors are compared with Hamming distance, "the number of positions at which the bits of two binary embeddings differ." It "can be easily calculated with 2 CPU cycles," and in Hugging Face's benchmark binary retrieval averaged a "24.76x speedup."

## The catch, and rescoring

Throwing away that much precision costs accuracy. Binary alone let the authors "preserve roughly ~92.5% of the total retrieval performance."

The fix is rescoring. You "retrieve rescore_multiplier * top_k results with the binary query embedding and the binary document embeddings," then rescore that shortlist with the float32 query embedding. In their test, that "pushes the performance to 96.45%," while the index itself stays binary.

## int8: the middle ground

Scalar quantization maps each float32 value to int8, which "can represent 256 distinct levels." It needs a calibration set to find "the min and max of each embedding dimension," and the guide warns that the calibration dataset "greatly influences performance." The result is 4x smaller, and "A rescore multiplier of 4-5 already leads to a remarkable performance retention of 99% using int8."

## Combining them

The two work well together: search a binary index in memory, then rescore the candidates with int8 vectors loaded from disk. Hugging Face's 41 million text demo used "5.2GB of memory and 52GB of disk space" instead of "200GB of memory and 200GB of disk space" for normal retrieval.

Binary quantization is supported in Faiss, USearch, Vespa, Milvus, Qdrant and Weaviate, according to the guide.

## Trying it

General practice: quantize a copy of your index, run your own queries, and measure recall before and after, with and without rescoring. The right trade-off depends on your embedding model and data.

> Store bits. Rescore the top.

## Sources

- [Hugging Face blog: Binary and Scalar Embedding Quantization for Significantly Faster & Cheaper Retrieval](https://huggingface.co/blog/embedding-quantization)
- [Sentence Transformers docs: Embedding Quantization](https://sbert.net/examples/applications/embedding-quantization)
