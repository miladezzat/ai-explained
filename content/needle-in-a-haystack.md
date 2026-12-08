---
title: Needle in a haystack long-context tests
slug: needle-in-a-haystack
description: How the needle in a haystack test checks whether an LLM can find one fact in a long context, and why RULER found effective context is often shorter than claimed.
date: 2026-12-08
series: ai-explained
youtube: WvkQHi8ZizI
facebook: https://facebook.com/reel/1161130343510771
instagram: https://www.instagram.com/p/DgsoKZtCaMx/
tags: llm, evaluation, long context, benchmarks, ai engineering
---
Hide one sentence in a giant document. **Can the model find it?** Context windows now claim hundreds of thousands of tokens, but the real question is whether a model can use all of them. The needle in a haystack test was one of the first simple ways to check.

## The test

Greg Kamradt's [Needle In A Haystack](https://github.com/gkamradt/LLMTest_NeedleInAHaystack) project describes itself as a way to "pressure-test LLM long-context retrieval." The classic needle is a single sentence:

> The best thing to do in San Francisco is eat a sandwich and sit in Dolores Park on a sunny day.

The haystack is a set of Paul Graham essays, cut to whatever context length you want to test. The needle is inserted at some depth, and the model is asked: "What is the best thing to do in San Francisco?"

You vary two dials, the context length and how deep the needle sits, and run a sweep of "(context length × needle depth)" cells. Each cell is one test: ask the question and score the answer.

## The original runs

The original 2023 runs tested OpenAI's GPT-4-128K (run 11/8/2023) and Anthropic's Claude 2.1 (run 11/21/2023). The GPT-4 chart tested 15 document depths and 15 context lengths, from 1K up to 128K tokens. Its annotation reads: "GPT-4 retrieval accuracy started to degrade at large context lengths when the fact was placed between 10%-50% document depth."

## Harder needles

Newer versions of the tool add harder tasks. The multi-needle task hides several facts at once, such as three "secret ingredients needed to build the perfect pizza": figs, prosciutto and goat cheese. The UUID-chain task spreads a chain of links, `A → B → C → …`, through the context and asks for the value at the end. The question doesn't reveal the chain, so "the model has to discover the hops on its own."

## Finding is not understanding

A single needle is easy for modern models. NVIDIA's [RULER](https://github.com/NVIDIA/RULER) benchmark (2024) asks a sharper question in its title: *What's the Real Context Size of Your Long-Context Language Models?* It has 13 tasks in 4 categories: retrieval, multi-hop tracing, aggregation and question answering.

Its findings are blunt:

- "Despite achieving nearly perfect performance on the vanilla needle-in-a-haystack (NIAH) test, most models exhibit large degradation on tasks in RULER as sequence length increases."
- "Almost all models fall below the threshold before reaching the claimed context lengths."

In RULER's table, GPT-4-1106-preview claims 128K tokens, but its measured effective length is 64K.

## What to do with this

Treat needle scores as a smoke test, not proof that a model handles your long documents. Test at the context lengths you actually use, with tasks closer to your real workload, such as multi-step questions or summaries that need the whole document (general practice).

Finding a needle is not understanding the haystack.

## Sources

- Greg Kamradt, [Needle In A Haystack](https://github.com/gkamradt/LLMTest_NeedleInAHaystack) (GitHub; README, task code and original GPT-4 and Claude 2.1 results)
- NVIDIA, [RULER: What's the Real Context Size of Your Long-Context Language Models?](https://arxiv.org/abs/2404.06654) (arXiv 2404.06654; [code and results](https://github.com/NVIDIA/RULER))
