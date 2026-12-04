---
title: PagedAttention and vLLM: paging for the KV cache
slug: paged-attention
description: PagedAttention stores an LLM's KV cache in fixed-size blocks, like pages in virtual memory. It cut KV cache waste to near zero and gave vLLM 2 to 4x the throughput.
date: 2026-12-04
series: ai-explained
youtube: RYN-VnweS58
facebook: https://facebook.com/reel/1732884978223977
instagram: https://www.instagram.com/p/DghQBbyj37y/
tags: llm serving, vllm, kv cache, inference, gpu memory
---
In older LLM servers, most KV cache memory held nothing useful. **vLLM fixed that with an idea from operating systems.** That idea is PagedAttention, from the 2023 paper *Efficient Memory Management for Large Language Model Serving with PagedAttention*.

## The KV cache problem

Every request keeps a KV cache: the keys and values for every token it has seen, so the model doesn't recompute them for each new token. It is large. For OPT-13B, "the KV cache of a single token demands 800 KB of space", and "the memory required to store the KV cache of one request can be as much as 1.6 GB." It also "grows and shrinks dynamically" as the model writes, so its final size isn't known up front.

Older serving systems handled this by reserving one contiguous chunk of memory per request, sized for the maximum length. That leads to "internal and external memory fragmentation": space reserved for tokens that never come, and gaps between chunks that are too small to use. The paper measured that "only 20.4% - 38.2% of the KV cache memory is used to store the actual token states in the existing systems."

## Paging for attention

PagedAttention is "inspired by the classic idea of paging in operating systems." It splits the KV cache into fixed-size blocks, and "Each block contains the key and value vectors for a fixed number of tokens." The blocks don't need to sit next to each other in GPU memory.

To keep track, vLLM "maintains block tables—the mapping between logical and physical KV blocks of each request", the same job a page table does for virtual memory. New blocks are handed out as a sequence grows, so "vLLM limits all the memory wastes for a request within one block." The authors call it "near-zero waste in KV cache memory."

## Sharing blocks

Paging also makes sharing easy. In parallel sampling or beam search, several sequences start from the same prompt, so they can point at the same physical blocks. vLLM keeps "a reference count for each physical block" and uses "a copy-on-write mechanism at the block granularity": a shared block is copied only when one sequence needs to change it. The paper reports "up to 55% memory saving" from this.

## The result

With less memory wasted, more requests fit in a batch. vLLM "improves the throughput of popular LLMs by 2-4× with the same level of latency" compared with FasterTransformer and Orca. vLLM came from UC Berkeley, and its source code is public at github.com/vllm-project/vllm.

If you serve open models yourself, this is why KV cache memory is the number to watch (general advice, not from the paper): batch size, and so throughput, depends on how much of it you can actually use.

> Stop reserving. Start paging.

## Sources

- [Kwon et al.: Efficient Memory Management for Large Language Model Serving with PagedAttention (arXiv 2309.06180)](https://arxiv.org/abs/2309.06180)
- [vLLM project page, UC Berkeley Sky Computing Lab](https://sky.cs.berkeley.edu/project/vllm/)
- [vLLM on GitHub](https://github.com/vllm-project/vllm)
