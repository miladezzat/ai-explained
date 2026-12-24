---
title: "Teacher forcing: how sequence models learn from the right answers"
slug: teacher-forcing
description: What teacher forcing is, why decoders and Transformers train on shifted targets, the gap it leaves at inference, and how scheduled sampling and Professor Forcing try to close it.
date: 2026-12-24
series: ai-explained
youtube: faYWg_Jiwzg
facebook: https://facebook.com/reel/1152011284544952
instagram: https://www.instagram.com/p/DhVMLQ4JFAF/
tags: teacher forcing, sequence models, scheduled sampling, transformers, deep learning, ai explained
---
In training, a sequence model never sees its own mistakes. **That is teacher forcing.**

## What it is

A sequence model predicts one token at a time, and each prediction becomes the input for the next step. Teacher forcing breaks that loop during training: it feeds the real target as each next input, instead of the model's own guess. The [PyTorch translation tutorial](https://docs.pytorch.org/tutorials/intermediate/seq2seq_translation_tutorial.html) puts it as "using the real target outputs as each next input, instead of using the decoder's guess as the next input."

The name goes back to Ronald Williams and David Zipser in 1989, who wrote in [their analysis of real-time recurrent learning](https://www.gwern.net/doc/ai/nn/rnn/1989-williams.pdf): "We call this technique forcing the network with the teacher signal, or teacher-forcing for short."

A simple example (general illustration): learning "the cat sat", if the model guesses "dog" at step two, step three still gets "cat" as input, so one early mistake doesn't spoil the rest of the sequence.

## Why everyone uses it

The same tutorial notes that "using teacher forcing causes it to converge faster", with a warning: "when the trained network is exploited, it may exhibit instability."

Transformer decoders are trained this way too. In [Attention Is All You Need](https://arxiv.org/abs/1706.03762), "the output embeddings are offset by one position", and a mask ensures "the predictions for position i can depend only on the known outputs at positions less than i." Because every input is already known, all positions of a sequence can be trained in one pass.

## The gap at inference

At inference there is no teacher. The model has to feed back its own tokens, including its mistakes. In [Scheduled Sampling](https://arxiv.org/abs/1506.03099) (2015), Samy Bengio, Oriol Vinyals, Navdeep Jaitly and Noam Shazeer at Google warned that "this discrepancy between training and inference can yield errors that can accumulate quickly along the generated sequence."

## Fix 1: scheduled sampling

Their answer is "a curriculum learning strategy to gently change the training process from a fully guided scheme" toward one that mostly uses the model's own tokens. The probability of feeding the true token decays over training, with linear, exponential or inverse sigmoid schedules. It was "used successfully in our winning entry to the MSCOCO image captioning challenge, 2015."

## Fix 2: Professor Forcing

[Professor Forcing](https://arxiv.org/abs/1610.09038) (2016) "uses adversarial domain adaptation to encourage the dynamics of the recurrent network to be the same when training the network and when sampling." A second model, the discriminator, is trained alongside it, and the network learns to make the two modes hard to tell apart.

## Tip

General practice: judge a sequence model by free-running generation, not only by its teacher-forced loss, because the loss never shows what happens when the model feeds itself. Decoding choices like [beam search](https://ai.miladezzat.com/beam-search/) also matter at that stage.

> Train with the answers, then test without them.

## Sources

- [Williams & Zipser: Experimental Analysis of the Real-time Recurrent Learning Algorithm (1989)](https://www.gwern.net/doc/ai/nn/rnn/1989-williams.pdf)
- [Bengio et al.: Scheduled Sampling for Sequence Prediction with Recurrent Neural Networks (arXiv 1506.03099)](https://arxiv.org/abs/1506.03099)
- [Lamb et al.: Professor Forcing (arXiv 1610.09038)](https://arxiv.org/abs/1610.09038)
- [Vaswani et al.: Attention Is All You Need (arXiv 1706.03762)](https://arxiv.org/abs/1706.03762)
- [PyTorch tutorial: Translation with a Sequence to Sequence Network](https://docs.pytorch.org/tutorials/intermediate/seq2seq_translation_tutorial.html)
