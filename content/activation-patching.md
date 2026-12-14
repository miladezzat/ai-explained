---
title: "Activation patching: finding which parts of a model cause its answer"
slug: activation-patching
description: How activation patching swaps one internal activation between a clean and a corrupted prompt to find what causes a model's answer, plus the pitfalls and a faster estimate.
date: 2026-12-14
series: ai-explained
youtube: O6GvmnKpX_I
facebook: https://facebook.com/reel/1705841491218823
instagram: https://www.instagram.com/p/Dg7CLnBIOHP/
tags: interpretability, activation patching, mechanistic interpretability, transformers, llm
---
Which part of a model actually caused its answer? **Activation patching lets you test it.**

## The idea

Activation patching means you "overwrite some activations during a model run with cached activations from a previous run (on a different input)," as Heimersheim and Nanda put it in [How to use and interpret activation patching](https://arxiv.org/abs/2404.15255). The same technique also goes by "Interchange Intervention, Causal Tracing, Resample Ablation, or Causal Mediation Analysis." (We met causal tracing in the [knowledge editing explainer](https://ai.miladezzat.com/knowledge-editing/).)

The recipe:

1. Pick two prompts. A clean one, and a corrupted one that changes one detail. In [Zhang and Nanda's paper](https://arxiv.org/abs/2309.16042), "The clean prompt can be 'The Eiffel Tower is in' and the corrupted one with the subject replaced by 'The Colosseum'."
2. Run both and cache every internal activation.
3. Rerun one prompt, but overwrite a single activation (a layer's output, an attention head, a position) with its value from the other run.
4. Measure how far the answer moves. If it moves back, that activation carries the information.

## Measuring the effect

The usual score is logit difference: the logit of the correct answer minus the logit of the wrong one. Zhang and Nanda "recommend logit difference," noting that "probability can overlook negative model components that hurt performance." Heimersheim and Nanda say they "personally trust logit difference ... the most."

## Two directions

- **Denoising**: patch clean activations into the corrupted run. This finds what is *sufficient* to restore the behavior.
- **Noising**: patch corrupted activations into the clean run. This finds what is *necessary* to keep it.

The two "can be very different, and are not just symmetric mirrors of each other."

## Corrupt carefully

Causal tracing originally added Gaussian noise to the input. Zhang and Nanda found Gaussian noise "breaks model's internal mechanisms by putting it off distribution," and that the two methods "can lead to inconsistent localization and circuit discovery outcomes." They advocate symmetric token replacement (STR): swap in a similar token, like another name or landmark, so the corrupted prompt stays in distribution.

## A real circuit

In 2022, [Wang et al.](https://arxiv.org/abs/2211.00593) used patching (including a variant they call path patching) to explain how GPT-2 small completes sentences like "When Mary and John went to the store, John gave a drink to" with " Mary". Their explanation "encompasses 26 attention heads grouped into 7 main classes," including duplicate token heads, S-inhibition heads and name mover heads.

They also found backup heads. If you knock out the main heads, others step in, so "due to backup heads compensating, the name movers look less important."

## Faster: attribution patching

Patching every activation one at a time means one forward pass per patch. [Attribution patching](https://www.neelnanda.io/attribution-patching) "uses gradients to take a linear approximation to activation patching," so every patch can be estimated "in two forward and one backward pass." The catch: it is "bad when patching in 'big' activations like a residual stream," because a linear approximation works best for small changes.

## Know the scope

Patching "does not make statements for model behaviour outside these specific distributions," and results are "sensitive to what precisely are the changes between the corrupt and clean prompt." General practice: test several prompt pairs before trusting a result.

> Swap one activation, and watch the answer move.

## Sources

- [Heimersheim and Nanda, "How to use and interpret activation patching" (arXiv 2404.15255, 2024)](https://arxiv.org/abs/2404.15255)
- [Zhang and Nanda, "Towards Best Practices of Activation Patching in Language Models: Metrics and Methods" (ICLR 2024)](https://arxiv.org/abs/2309.16042)
- [Wang et al., "Interpretability in the Wild: a Circuit for Indirect Object Identification in GPT-2 small" (2022)](https://arxiv.org/abs/2211.00593)
- [Neel Nanda, "Attribution Patching: Activation Patching At Industrial Scale"](https://www.neelnanda.io/attribution-patching)
