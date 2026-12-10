---
title: Attention sinks: why LLMs hoard attention on the first tokens
slug: attention-sinks
description: Why language models dump attention on their first tokens, how StreamingLLM keeps four sink tokens plus a rolling window to stream millions of tokens, and how gpt-oss builds learned sinks in.
date: 2026-12-10
series: ai-explained
youtube: QmvzR1l1qu8
facebook: https://facebook.com/reel/2375995119831333
instagram: https://www.instagram.com/p/Dgxx4fAJca_/
tags: llm, transformers, attention, inference, long context
---
Chat with a sliding-window model long enough and it falls apart. **The fix turns out to be four tokens at the start.**

## The streaming problem

The 2023 paper [Efficient Streaming Language Models with Attention Sinks](https://arxiv.org/abs/2309.17453), by Guangxuan Xiao, Yuandong Tian, Beidi Chen, Song Han and Mike Lewis (MIT, Meta AI, Carnegie Mellon and NVIDIA), starts from two problems with long conversations. Caching every past token's keys and values "consumes extensive memory," and "popular LLMs cannot generalize to longer texts than the training sequence length."

Window attention, which caches only the most recent tokens, looks like the obvious fix. But the authors show "it fails when the text length surpasses the cache size." (We covered sliding windows in an [earlier explainer](https://ai.miladezzat.com/sliding-window-attention/).)

## The discovery: attention sinks

The surprise: "keeping the KV of initial tokens will largely recover the performance of window attention."

Why? The paper points at softmax, "which requires attention scores to sum up to one for all contextual tokens." When a head has nothing useful to attend to, that attention still has to go somewhere. And "initial tokens are visible to almost all subsequent tokens," so they become the dumping ground: attention sinks.

It isn't about what those tokens say. On Llama-2-13B, keeping 4 initial tokens plus 1,020 recent ones gave a perplexity of 5.40. Replacing those 4 tokens with newline characters gave 5.60, which the authors call comparable. Their conclusion: "the absolute position of the starting tokens, rather than their semantic value, holds greater significance." And "four initial tokens, as attention sinks, suffices to restore the LLM's performance."

## StreamingLLM

Their framework, StreamingLLM, keeps a small set of sink tokens plus a rolling window of recent tokens, and evicts everything in between. The example script in the [streaming-llm repo](https://github.com/mit-han-lab/streaming-llm) defaults to 4 start tokens. One detail matters: StreamingLLM "focuses on positions within the cache rather than those in the original text," so positions stay inside the range the model was trained on.

The results:

- Llama-2, MPT, Falcon and Pythia ran "stable and efficient language modeling with up to 4 million tokens and more."
- In streaming settings it beat the sliding-window-with-recomputation baseline "by up to 22.2x speedup."
- Hugging Face Transformers and NVIDIA TensorRT-LLM both integrated it, according to the repo's news section.

## What it is not

The repo's FAQ is direct: "The context window remains unchanged." Middle tokens are discarded, so a model fed a whole book "might only summarize the concluding paragraphs." It is for endless, fluent generation, not long-term memory. The FAQ names multi-round dialogue, like a daily assistant, as the ideal use case.

## Building sinks in

If models need a sink anyway, why not give them one on purpose? The paper pre-trains small models with a dedicated sink token and finds "adding this single sink token preserves the model's performance in streaming cases."

OpenAI's [gpt-oss](https://github.com/openai/gpt-oss) reference code goes further. Each attention block has a learned `sinks` parameter with one value per head. In `sdpa`, that value is appended to the attention scores as an extra logit before softmax, and its column is dropped afterwards, so it soaks up attention without pointing at any real token.

## When to use it

General practice: reach for sink-plus-window caching when you need endless chats or long-running assistants on a fixed memory budget. If the task needs recall from anywhere in a long document, you still need a model with a real long context, or retrieval.

## Takeaway

> Keep the sinks, slide the rest.

## Sources

- Xiao, Tian, Chen, Han, Lewis, [Efficient Streaming Language Models with Attention Sinks](https://arxiv.org/abs/2309.17453) (2023)
- [mit-han-lab/streaming-llm](https://github.com/mit-han-lab/streaming-llm) (README, FAQ and examples)
- [openai/gpt-oss](https://github.com/openai/gpt-oss) (`gpt_oss/torch/model.py`)
