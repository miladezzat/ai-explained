---
title: "Glitch tokens: why SolidGoldMagikarp broke GPT-3"
slug: glitch-tokens
description: How strange tokens like SolidGoldMagikarp made GPT-3 dodge, invent and insult, why under-trained tokens happen, and how to find them in any model's tokenizer.
date: 2026-12-14
series: ai-explained
youtube: Q1vgJ1pChfs
facebook: https://facebook.com/reel/1016478831023399
instagram: https://www.instagram.com/p/Dg7cM7Fjt1l/
tags: tokenizers, glitch tokens, llm, ai safety, gpt
---
Ask an old GPT model to repeat " SolidGoldMagikarp", **and it says "distribute".** That is a glitch token: a vocabulary entry that makes a model behave strangely. (For how a tokenizer builds its vocabulary, see the [BPE tokenizers explainer](https://ai.miladezzat.com/bpe-tokenizers/).)

## How they were found

In [SolidGoldMagikarp (plus, prompt generation)](https://www.lesswrong.com/posts/aPeJE8bSo6rAFoLqg/solidgoldmagikarp-plus-prompt-generation), posted 5 February 2023, Jessica Rumbelow and Matthew Watkins describe "carrying out k-means clustering over the embedding space of the GPT token set," the 50,257 tokens used by GPT-2 and GPT-3. When they "looked for the nearest legal token embedding to the centroid of each cluster," many of the closest tokens were not normal words but odd strings: " SolidGoldMagikarp", "StreamerBot", " TheNitromeFan", " davidjl", "?????-?????-".

## What went wrong

Using GPT-3 `davinci-instruct-beta` at temperature 0, they asked the model to repeat each string. It often couldn't. The failures included evasion, hallucination and even insults:

- " SolidGoldMagikarp" came back as "distribute".
- " TheNitromeFan" came back as "182".
- "StreamerBot" got "You're a jerk."

## Why it happens

The authors' hypothesis: "The anomalous tokens may be those which had very little involvement in training, so that the model 'doesn't know what to do'." The tokenizer saw these strings often enough to give them their own token, but the model barely saw them during training. They suggest some strings "may have been scraped from backends of e-commerce sites, Reddit threads" and similar sources.

On 14 February 2023 they added: "ChatGPT appears to have been patched!", while noting that "very strange behaviour can still be elicited in the OpenAI playground."

## Fishing for Magikarp

In 2024, Sander Land and Max Bartolo at Cohere turned this into a systematic method in [Fishing for Magikarp](https://arxiv.org/abs/2405.05417) (published at [EMNLP 2024](https://aclanthology.org/2024.emnlp-main.649)). They call these under-trained tokens: "tokens present in the tokenizer vocabulary but that are nearly or entirely absent during model training."

Their approach has two steps:

1. **Find suspects** from the model's own weights. For models with tied embeddings they use a cosine-distance indicator on the output matrix; for models without, the norm of the input embeddings.
2. **Verify** with "specific repetitive prompts" that should make a normal token very likely, and see which tokens the model can't produce.

They "detect the presence of such tokens across all tested models, with typically around 0.1–1% of the vocabulary." These tokens can "induce unwanted model behaviour," and the authors point to "inefficient inference and the potential to bypass guardrails."

They also describe unreachable tokens, which "are never produced as a result of tokenizing text," and partial UTF-8 byte tokens that can't be turned into characters.

## How to avoid them

The paper's recommendations include making tokenizer training data "representative of model training data", keeping pre-processing identical between the two, and "checking for unreachable tokens by encoding and decoding the vocabulary."

## Tip

General practice: if you train or fine-tune with a custom tokenizer, round-trip every token through encode and decode, and spot-check rare tokens by asking the model to repeat them before you ship.

> If a model never saw a token, it cannot know it.

## Sources

- [Rumbelow and Watkins, "SolidGoldMagikarp (plus, prompt generation)" (LessWrong, 2023)](https://www.lesswrong.com/posts/aPeJE8bSo6rAFoLqg/solidgoldmagikarp-plus-prompt-generation)
- [Land and Bartolo, "Fishing for Magikarp: Automatically Detecting Under-trained Tokens in Large Language Models" (arXiv 2405.05417)](https://arxiv.org/abs/2405.05417)
- [ACL Anthology: EMNLP 2024 main, paper 649](https://aclanthology.org/2024.emnlp-main.649)
