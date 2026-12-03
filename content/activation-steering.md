---
title: Activation steering: change an LLM without retraining it
slug: activation-steering
description: Activation steering adds a vector to an LLM's internal activations to push a behavior up or down at inference time. How ActAdd and CAA work, and where steering fails.
date: 2026-12-03
series: ai-explained
youtube: foa3gSmLEgg
facebook: https://facebook.com/reel/1453268970224343
instagram: https://www.instagram.com/p/DgfHmlqjfb3/
tags: interpretability, llm, steering vectors, ai safety, machine learning
---
What if you could make a model kinder without retraining it? **Just add a vector to its activations.** That is activation steering: you nudge the model's internal state while it runs, and leave its weights alone.

## ActAdd: two prompts and a subtraction

The ActAdd paper, *Steering Language Models With Activation Engineering*, starts from a simple recipe. It "contrasts the intermediate activations on prompt pairs (such as “Love” versus “Hate”)." Subtract one set of activations from the other and you get a steering vector.

Then ActAdd "directly adds the steering vectors to the forward pass at inference time", in the residual stream. With a Love minus Hate vector, the model's text drifts toward love. The same trick works for topics: one vector built from a sentence about weddings made the model keep talking about weddings.

There is no training step: "we do not use gradient descent or other optimization methods." The authors report "inference-time control over high-level output properties" "while preserving performance on off-target tasks."

## CAA: average many pairs

*Steering Llama 2 via Contrastive Activation Addition* (CAA) makes the vector more reliable by "averaging the difference in residual stream activations between pairs of positive and negative examples." Each pair is a multiple-choice question with answer A or B: one answer shows the behavior, the other its opposite.

The vector is then "added at all token positions after the user’s prompt with either a positive or negative coefficient." A positive coefficient pushes the behavior up, a negative one pushes it down. On Llama 2 7B and 13B Chat, the authors steered seven behaviors, including sycophancy, hallucination, refusal and survival instinct.

CAA was "effective over and on top of traditional methods like finetuning and system prompt design", and "our intervention does not significantly affect MMLU performance." It is also cheap to build: it "requires only forward and no backward passes, reducing both the memory and time requirements" compared with fine-tuning.

## Where it breaks

- **Too strong.** "Steering with larger multipliers results in a degradation in the quality of the open-ended text."
- **Unreliable on some inputs.** A 2025 study by Braun et al. found that "for approximately one-third of all samples steering changes the logit-difference in the opposite direction."
- **Needs a clear direction.** The same study concludes that "vector steering is unreliable when the target behavior is not represented by a coherent direction."

So steering is a useful dial when a behavior really is one direction inside the model, and a poor one when it is not. In practice (general advice, not from these papers), test a steering vector on many inputs before trusting it.

> Find the direction. Turn the dial.

## Sources

- [Steering Language Models With Activation Engineering (arXiv 2308.10248)](https://arxiv.org/abs/2308.10248)
- [Steering Llama 2 via Contrastive Activation Addition (arXiv 2312.06681)](https://arxiv.org/abs/2312.06681)
- [Understanding (Un)Reliability of Steering Vectors in Language Models (arXiv 2505.22637)](https://arxiv.org/abs/2505.22637)
