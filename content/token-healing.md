---
title: Token healing: fixing the prompt boundary problem
slug: token-healing
description: Why ending a prompt on a colon, space or bracket can quietly bias an LLM's next token, and how token healing backs up one token and constrains the first generated token to fix it.
date: 2026-12-11
series: ai-explained
youtube: xp_UIvj9NBM
facebook: https://facebook.com/reel/1170698975578725
instagram: https://www.instagram.com/p/Dg0XIYEDENE/
tags: llm, tokenization, prompting, inference, decoding
---
End a prompt on a colon, and a model can break a URL. **The fix is called token healing.**

## Tokens, not characters

Language models read tokens, not characters. As the [guidance](https://github.com/guidance-ai/guidance) team's notebook [Prompt Boundaries and Token Healing](https://github.com/guidance-ai/guidance/blob/main/notebooks/art_of_prompt_design/prompt_boundaries_and_token_healing.ipynb) explains, GPT-style tokenizers such as BPE "map all input bytes to token ids in an optimized/greedy manner," and the model in their example is "almost always preferring the longest possible token." (We covered BPE itself in an [earlier explainer](https://ai.miladezzat.com/bpe-tokenizers/).)

## The broken URL

Their example prompts a model with text that ends in `http:`. Instead of the obvious `//`, the model "creates an invalid URL string with a space in the middle."

The reason: in training text, `://` is one token. Your prompt hands the model `:` as a token on its own. And seeing a lone colon token tells the model something extra: whatever comes next was *not* compressed into a longer token with that colon, because the tokenizer would have used the longer token if it had been. In the notebook's words, "seeing a token means both seeing the embedding of that token and also that whatever comes next wasn't compressed by the greedy tokenizer."

## It is everywhere

- For the model in their example, "there are 34 different tokens starting with a colon," so ending a prompt with a colon makes all of them unlikely.
- Most tokenizers treat spaces, punctuation and quotes specially, "and thus ending a prompt with any of these can lead to wrong token boundaries."
- Ending a prompt with ` [` rules out 27 longer tokens, one of which adds a quote character, so the next string comes out unquoted.
- "About 70% of the 10k most common tokens for the StableLM model used above are prefixes of longer possible tokens."

## How token healing works

Token healing "automatically backs up the generation process by one token before the end of the prompt, then constrains the first token generated to have a prefix that matches the last token in the prompt." In the URL example, that means "removing the `:`, and forcing generation of the first token to have a `:` prefix." The model is free to pick `://` again, and the URL comes out right.

In guidance it is on by default for Transformers models, and the [token healing tutorial](https://guidance.readthedocs.io/en/stable/example_notebooks/tutorials/token_healing.html) says it is "supported only for the `guidance.models.LlamaCpp` and `guidance.models.Transformers` LLM backends," because it needs direct access to the model.

## What about training tricks?

Subword regularization randomly uses non-optimal tokenizations during training to make models more robust. The notebook's verdict: it helps, "but it does not remove the bias that the model has towards the standard optimized (near greedy) tokenization."

The other fix is to "end our prompts with tokens that cannot be extended into longer tokens (for example a role tag for chat-based models)," though the authors call that a severe limitation.

## Tips

General practice: in raw completion prompts, avoid trailing spaces, and be careful with prompts that stop mid-word, mid-URL or right after an opening bracket or quote. If your library offers token healing, turn it on for those cases.

## Takeaway

> Back up one token, and let the model heal it.

## Sources

- guidance, [Prompt Boundaries and Token Healing](https://github.com/guidance-ai/guidance/blob/main/notebooks/art_of_prompt_design/prompt_boundaries_and_token_healing.ipynb) (notebook in the [guidance repo](https://github.com/guidance-ai/guidance))
- guidance, [Token healing tutorial](https://guidance.readthedocs.io/en/stable/example_notebooks/tutorials/token_healing.html)
