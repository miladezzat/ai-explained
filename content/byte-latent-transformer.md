---
title: Byte Latent Transformer: an LLM without a tokenizer
slug: byte-latent-transformer
description: How Meta's Byte Latent Transformer replaces the tokenizer with entropy-based byte patches, matches Llama 3 at 8B scale, and opens a new way to scale models.
date: 2026-12-07
series: ai-explained
youtube: OE97Z2BEcaw
facebook: https://facebook.com/reel/40697074056574990
instagram: https://www.instagram.com/p/Dgpa-IgjzXu/
tags: llm, tokenization, transformers, research, efficiency
---
What if a language model had no tokenizer at all? **The Byte Latent Transformer reads raw bytes.** BLT comes from *Byte Latent Transformer: Patches Scale Better Than Tokens* by Artidoro Pagnoni and colleagues at FAIR at Meta, the University of Washington and the University of Chicago, posted in December 2024 and presented at ACL 2025.

## The problem with tokens

Almost every LLM starts with tokenization, which the paper describes as "a heuristic pre-processing step that groups bytes into a static set of tokens." The vocabulary is fixed before training, whether a stretch of text is easy or hard to predict.

## Patches instead of tokens

"Unlike tokenization, BLT has no fixed vocabulary for patches." Instead, it groups bytes into dynamically sized patches, and the boundaries come from the data itself: "BLT segments data based on the entropy of the next-byte prediction." A small byte-level language model predicts each next byte, and where that prediction is uncertain (the entropy crosses a threshold), a new patch begins.

That puts the compute where it is needed. As the paper notes, "the first bytes in words are typically most difficult to predict." In its own example, the name "George R.R. Martin" splits so that "G" is a single-byte patch while the rest of the name is one larger patch, because once the model sees "G" in context, the rest is easy. The [project README](https://github.com/facebookresearch/blt) sums it up as "allocating more compute and model capacity where there is more data complexity."

## Three parts

BLT has "a lightweight Local Encoder that encodes input bytes into patch representations, a computationally expensive Latent Transformer over patch representations, and a lightweight Local Decoder." The encoder also uses hashed byte n-gram embeddings so each patch carries information about the byte sequences inside it. The big model only steps once per patch, not once per byte.

## Results

The authors ran a scaling study of byte-level models "up to 8B parameters and 4T training bytes." BLT "matches training flop-controlled performance of Llama 3 while using up to 50% fewer flops at inference," and the paper is clear that the biggest savings "trade minor losses in evaluation metrics for flop efficiency gains of up to 50%."

Part of the gain is patch length. "Llama 3 increases the average token size from 3.7 to 4.4 bytes," while the BLT models in the paper use average patch sizes of 6 or 8 bytes, so the large latent model runs fewer steps for the same text. That opens a new scaling axis: "simultaneously growing both patch and model size" for the same training and inference budget.

BLT models are also "more robust than tokenizer-based models to noisy inputs and display enhanced character level understanding abilities," shown on orthographic knowledge, phonology and low-resource translation tasks, the kind of spelling problems tokenized models often stumble on.

## Where it stands

The code is public on GitHub, and the authors say they are "actively updating the blt code to make it easier to reproduce our results." For now, BLT is a research architecture to watch rather than a drop-in replacement for the tokenizer in production models (general observation, not from the paper).

Skip the tokenizer. Spend compute where the bytes are hard.

## Sources

- Pagnoni et al., [Byte Latent Transformer: Patches Scale Better Than Tokens](https://arxiv.org/abs/2412.09871) (arXiv 2412.09871; [ACL 2025](https://aclanthology.org/2025.acl-long.453))
- [facebookresearch/blt on GitHub](https://github.com/facebookresearch/blt)
