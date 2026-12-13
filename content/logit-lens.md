---
title: "Logit lens: reading what a language model predicts in its middle layers"
slug: logit-lens
description: How the logit lens decodes a transformer's middle layers into token guesses, where it breaks, and how the tuned lens fixes it with small learned translators.
date: 2026-12-13
series: ai-explained
youtube: 95nDP1XrvIQ
facebook: https://facebook.com/reel/1174037125014937
instagram: https://www.instagram.com/p/Dg5gTsZGFgu/
tags: interpretability, logit lens, tuned lens, transformers, llm
---
What is a language model thinking halfway through? **The logit lens lets you peek.**

## Where it came from

In August 2020, a blogger called nostalgebraist published ["interpreting GPT: the logit lens"](https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens) on LessWrong, mostly studying GPT-2 1558M, a model with 48 layers.

## The trick

A transformer passes a hidden state through its layers, and normally only the last layer's output is turned into a prediction: it goes through a final layer norm and the unembedding matrix, which gives a score for every token in the vocabulary.

The logit lens applies that same final step to a middle layer, as if the remaining layers were skipped. In the post's words, "If one applies the same function to the activations of *intermediate* GPT layers, the resulting distributions make intuitive sense." The [Tuned Lens paper](https://arxiv.org/abs/2303.08112) writes it as `LogitLens(h_l) = LayerNorm[h_l] W_U`. It adds no new parameters, so there is nothing to train.

## What it showed in GPT-2

- The middle layers "almost never look like the input." The inputs are "*immediately* converted to a very different representation, which is smoothly refined into the final prediction."
- The distributions "gradually converge to the final distribution over the layers of the network."
- "At some point in the middle, GPT will have formed a 'pretty good guess'", and later layers seem to refine those guesses.

## Where it breaks

The Tuned Lens paper (Belrose, Ostrovsky, McKinney et al., 2023) found the logit lens brittle. It fails "to elicit plausible predictions for models like BLOOM ... and GPT Neo." For BLOOM and OPT 125M, "the top 1 prediction of the logit lens is often the *input* token" in more than half the layers. It is also biased away from the final output.

The [tuned-lens README](https://github.com/AlignmentResearch/tuned-lens) gives the reason: the representations "may be rotated, shifted, or stretched from layer to layer," so the last layer's decoder doesn't fit them directly.

## The tuned lens

The fix is to learn a small translator for each layer. The authors "train L affine transformations, one for each layer of the network," so that each hidden state, once unembedded, matches the final layer's output as closely as possible. The README says each translator "is trained to minimize the KL divergence between its prediction and the final output distribution of the original model."

Tested on "autoregressive language models with up to 20B parameters," the paper reports the tuned lens is "more predictive, reliable and unbiased than the logit lens." It also finds that the trajectory of latent predictions "can be used to detect malicious inputs with high accuracy," including prompt injection attacks, and that examples which take many training steps to learn tend to be classified in later layers.

## Try it

The authors released their code; `pip install tuned-lens` installs the package. General practice: the logit lens itself is a few lines in most frameworks. Take a hidden state from any layer, apply the model's final norm and output head, and look at the top tokens. Compare a few layers side by side to watch the answer form. We also covered another way to look inside models in the [sparse autoencoders explainer](https://ai.miladezzat.com/sparse-autoencoders/).

> Decode the middle layers to watch a guess form.

## Sources

- [nostalgebraist, "interpreting GPT: the logit lens" (LessWrong, 2020)](https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens)
- [Belrose et al., "Eliciting Latent Predictions from Transformers with the Tuned Lens" (arXiv 2303.08112)](https://arxiv.org/abs/2303.08112)
- [AlignmentResearch/tuned-lens on GitHub](https://github.com/AlignmentResearch/tuned-lens)
