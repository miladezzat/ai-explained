---
title: Knowledge editing in LLMs: change one fact, no retraining
slug: knowledge-editing
description: How causal tracing located where GPT models store facts, and how ROME and MEMIT rewrite specific facts by changing a few weights instead of retraining.
date: 2026-12-06
series: ai-explained
youtube: 7RvqHLqCbfc
facebook: https://facebook.com/reel/1554286863190531
instagram: https://www.instagram.com/p/DgmalCxkT-S/
tags: llm, interpretability, model editing, rome, memit
---
What if a model learned a fact wrong? **Knowledge editing changes one fact without retraining.** Retraining a large model to fix a single fact is slow and expensive, so researchers asked a more basic question first: where do facts live inside the model?

## Finding the fact

In *Locating and Editing Factual Associations in GPT* (Meng, Bau, Andonian and Belinkov, NeurIPS 2022), the authors developed "a causal intervention for identifying neuron activations that are decisive in a model's factual predictions," known as causal tracing. The idea: corrupt the subject in the prompt so the model gets the answer wrong, then restore the model's hidden states one at a time and see which ones bring the right answer back.

A typical prompt: "The Space Needle is located in the city of", with the answer "Seattle." The decisive steps turned out to be a "distinct set of steps in middle-layer feed-forward modules", active while the model was reading the subject's tokens. In other words, factual associations "correspond to localized, directly-editable computations."

A follow-up paper puts the intuition plainly: "transformer MLP layers serve as key-value memories." The subject works like a key, and the fact it retrieves works like a value.

## ROME: rewrite one association

If a fact is stored in one layer's weights, you can change it there. ROME, **Rank-One Model Editing**, does exactly that: "we modify feed-forward weights to update specific factual associations." The change is a single rank-one update to one layer. Point the Space Needle at a different city, and the model answers with the new one.

The authors tested ROME on the zsRE benchmark and on "a new dataset of difficult counterfactual assertions," and found it "simultaneously maintains both specificity and generalization": the new fact carries over to rephrased prompts, and unrelated facts stay put.

## MEMIT: thousands of edits

ROME edits one fact at a time. Applied over and over, it "performs well up to n=10 but degrades starting at n=32" edits, according to the follow-up *Mass-Editing Memory in a Transformer*. That paper's method, MEMIT, spreads the update across several layers and "can scale up to thousands of associations for GPT-J (6B) and GPT-NeoX (20B), exceeding prior work by orders of magnitude."

It has limits too: MEMIT is "limited in scope to working with directional (s,r,o) relations", simple subject, relation, object facts, not every kind of knowledge.

## A double-edged tool

The same technique that fixes a wrong fact could plant a false one, so a model whose weights were edited needs the same evaluation as any other model before you trust it (general practice, not from the papers). For facts that change often, retrieval is usually the simpler fix.

> Find where the fact lives. Change only that.

## Sources

- [Meng et al.: Locating and Editing Factual Associations in GPT (arXiv 2202.05262)](https://arxiv.org/abs/2202.05262)
- [Meng et al.: Mass-Editing Memory in a Transformer (arXiv 2210.07229)](https://arxiv.org/abs/2210.07229)
