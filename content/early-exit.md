---
title: "Early exit inference: letting a model stop when it is sure"
slug: early-exit
description: How early exit lets a language model output a token from a middle layer when it is confident, from Google's CALM to Meta's LayerSkip.
date: 2026-12-15
series: ai-explained
youtube: TkSbawJMqV0
facebook: https://facebook.com/reel/1048550487558275
instagram: https://www.instagram.com/p/Dg-BaZlkSTP/
tags: inference, early exit, efficiency, speculative decoding, llm
---
Some words are easy to predict, and others are hard. **Early exit lets a model stop when it is sure.**

## The idea

A standard transformer runs every layer for every token it generates. Early exit adds a check partway through: if the model is already confident about the next token after some middle layer, it outputs that token and skips the remaining layers. Easy tokens get a short path, hard tokens still get the full depth. It is a close cousin of [mixture of depths](https://ai.miladezzat.com/mixture-of-depths/), which also spends compute unevenly, but there a token can skip a middle layer and still use the later ones.

## CALM: Confident Adaptive Language Modeling

In 2022, Google Research presented [Confident Adaptive Language Modeling](https://arxiv.org/abs/2207.07061) (CALM) at NeurIPS. As the [Google Research blog](https://www.research.google/blog/accelerating-text-generation-with-confident-adaptive-language-modeling-calm/) puts it, "some next word predictions are easier than others," so CALM "attempts to predict the next word earlier, after some intermediate layer."

After each layer, a confidence score decides whether to stop. CALM tested three:

1. **Softmax response:** "taking the maximum predicted probability" of the output distribution.
2. **State propagation:** "the cosine distance between the current hidden representation and the one from the previous layer." If the hidden state has stopped changing, more layers may not help.
3. **Early-exit classifier:** a small trained classifier that predicts whether exiting is safe.

### The missing states problem

Exiting early leaves a gap. Later tokens attend to the hidden states of earlier tokens in every layer, and a token that exited at layer 4 has no states for layers 5 and up. CALM handles this by attending "back to the hidden state of the last computed layer."

### Calibrated thresholds

A fixed confidence threshold gives no guarantee about quality. CALM calibrates its thresholds with a statistical procedure (Learn then Test) so the early-exit model stays consistent with the full model "to a tolerance ... in expectation with high probability."

### Results

On the encoder-decoder T5, across summarization (CNN/DM), translation (WMT) and question answering (SQuAD), the paper reports a "speedup of up to ×3." The blog adds that CALM can "maintain full model performance while using only a third or half of the layers on average."

## LayerSkip: training models to exit early

A model trained the usual way is bad at early exit. As Meta's [LayerSkip paper](https://arxiv.org/abs/2404.16710) (Elhoushi et al., ACL 2024) notes, the early layers "were not trained to unembed from earlier layers," so their guesses are poor. You can see this with the [logit lens](https://ai.miladezzat.com/logit-lens/): decoding middle layers of an ordinary model gives rough predictions.

LayerSkip changes training in two ways:

- **Layer dropout** with "low dropout rates for earlier layers and higher dropout rates for later layers," so the model learns not to depend on the last layers.
- **An early exit loss** "where all transformer layers share the same exit," meaning every layer learns to predict through the same LM head.

### Self-speculative decoding

Instead of trusting the early exit outright, LayerSkip uses it as a draft. It runs the first layers to draft several tokens, then runs the remaining layers to verify and correct them, the same check-and-accept idea as speculative decoding. Because draft and verification are one model, they share "compute and activations," including the KV cache, so no separate draft model is needed.

LayerSkip reports speedups "up to 2.16x on summarization for CNN/DM documents, 1.82x on coding, and 2.0x on TOPv2 semantic parsing."

## Tip

General practice: early exit pays off most when many tokens are easy (boilerplate, repeated structure, short answers). Measure output quality against the full model on your own prompts before lowering a confidence threshold, since the savings come from exactly the tokens where the model might be wrong.

> Stop early when you are sure, think longer when you are not.

## Sources

- [Schuster et al., "Confident Adaptive Language Modeling" (NeurIPS 2022, arXiv 2207.07061)](https://arxiv.org/abs/2207.07061)
- [Google Research blog, "Accelerating text generation with Confident Adaptive Language Modeling (CALM)" (Dec 2022)](https://www.research.google/blog/accelerating-text-generation-with-confident-adaptive-language-modeling-calm/)
- [Elhoushi et al., "LayerSkip: Enabling Early Exit Inference and Self-Speculative Decoding" (ACL 2024, arXiv 2404.16710)](https://arxiv.org/abs/2404.16710)
