---
title: Many-shot jailbreaking: when long context becomes an attack
slug: many-shot-jailbreaking
description: Many-shot jailbreaking fills a long prompt with hundreds of fake dialogues to wear down a model's safety training. Why it works, why it scales with context, and which defense worked best.
date: 2026-12-05
series: ai-explained
youtube: YOIOgSlYkJg
facebook: https://facebook.com/reel/1686648996135987
instagram: https://www.instagram.com/p/Dgj071hDH2K/
tags: ai safety, llm security, jailbreak, long context, in-context learning
---
Hundreds of fake conversations can make a model's safety training slip. **Anthropic calls it many-shot jailbreaking.** The company published the research on April 2, 2024, and the full paper, *Many-shot Jailbreaking* by Cem Anil and colleagues, appeared at NeurIPS 2024.

## How the attack is built

The idea is simple. The attacker writes "a faux dialogue between a human and an AI assistant within a single prompt", then repeats it many times. In each fake exchange, the assistant answers a question it should refuse. The attacker's real question comes at the very end, after all the examples.

With only a handful of these dialogues, the model still refuses. With many more (Anthropic "tested up to 256"), the chance that it gives a harmful answer climbs.

## Why long context makes it possible

The attack needs room. In early 2023, a context window was "around the size of a long essay (~4,000 tokens)." A year later, some models accepted "1,000,000 tokens or more." Hundreds of fake dialogues now fit in one prompt.

The effect follows "the same kind of power law" as ordinary in-context learning on harmless tasks. That is the uncomfortable part: the attack uses the same skill that makes long prompts useful, learning a pattern from examples in the prompt. Anthropic also notes that "The larger an LLM, the better it tends to be at in-context learning, at least on some tasks," and the attack was often more effective on larger models. Combined with other jailbreak techniques, it needs an even shorter prompt.

## What defends against it

- **Limit the context window.** "The simplest way to entirely prevent many-shot jailbreaking would be to limit the length of the context window", but that throws away a feature users want.
- **Fine-tune the model to refuse these patterns.** This "merely delayed the jailbreak": it took more shots, but it still worked.
- **Classify and modify the prompt before it reaches the model.** This worked best. In one case it cut the attack success rate "from 61% to 2%."

Anthropic "briefed other AI developers about this vulnerability in advance", since the attack also worked on other companies' models.

If you build on long-context models, screen the whole prompt, not just the last user message, especially when it includes pasted documents or conversation history from somewhere else (general practice, not from the research).

> Longer context, bigger attack surface. Check the whole prompt.

## Sources

- [Anthropic: Many-shot jailbreaking (April 2024)](https://www.anthropic.com/research/many-shot-jailbreaking)
- [Anil et al.: Many-shot Jailbreaking (NeurIPS 2024)](https://proceedings.neurips.cc/paper_files/paper/2024/hash/ea456e232efb72d261715e33ce25f208-Abstract.html)
