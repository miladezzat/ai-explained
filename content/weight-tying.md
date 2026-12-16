---
title: "Weight tying: one matrix for a model's input and output words"
slug: weight-tying
description: How weight tying shares one matrix between a language model's input embedding and output layer, why it works, and how many parameters it saves.
date: 2026-12-16
series: ai-explained
youtube: Xss54wSsd6I
facebook: https://facebook.com/reel/2254417588823854
instagram: https://www.instagram.com/p/DhAmFxpgKnb/
tags: language models, weight tying, embeddings, transformers, efficiency
---
A language model learns two huge word tables. **Weight tying makes them one.**

## Two tables with the same shape

A language model has an **input embedding** that turns each token into a vector, and an **output layer** that turns the final vector back into a score for every token in the vocabulary. Both are matrices with one row per token and one column per unit of model width. The vocabulary itself comes from a tokenizer such as [byte-pair encoding](https://ai.miladezzat.com/bpe-tokenizers/).

Weight tying uses a single shared matrix for both jobs.

## Why it works

In 2016, Ofir Press and Lior Wolf looked closely at the output layer in [Using the Output Embedding to Improve Language Models](https://arxiv.org/abs/1608.05859) (EACL 2017). They showed "that this matrix constitutes a valid word embedding," and recommended "tying the input embedding and this output embedding."

One reason the output side learns well is how often it is trained. "The output embedding updates every row at each timestep," while the input embedding only updates the row for the current input word. In their recurrent language models, "the output embedding outperforms the input embedding."

Their results:

- **Perplexity:** on Penn Treebank, tying lowered test perplexity for their large model from 78.4 to 74.3.
- **Translation:** tying three matrices can "reduce the size of neural translation models to less than half of their original size" without harming performance.
- **Projection regularization:** "When not using dropout, we propose adding an additional projection P before V," with a penalty on that projection.

Around the same time, Inan, Khosravi and Socher reached the same idea from theory in [Tying Word Vectors and Word Classifiers](https://arxiv.org/abs/1611.01462). Their loss framework "leads to tying together the input embedding and the output projection matrices, greatly reducing the number of trainable variables."

## In the Transformer and GPT-2

The original [Transformer paper](https://arxiv.org/abs/1706.03762) adopted it, citing Press and Wolf: "we share the same weight matrix between the two embedding layers and the pre-softmax linear transformation." It also notes: "In the embedding layers, we multiply those weights by √dmodel."

In Andrej Karpathy's [nanoGPT](https://github.com/karpathy/nanoGPT), which reproduces GPT-2, tying is one line in `model.py`:

```python
self.transformer.wte.weight = self.lm_head.weight
```

## How much it saves

GPT-2's vocabulary has 50,257 tokens and the smallest model is 768 wide, so one table holds 50,257 × 768 ≈ 38.6 million weights. That is nearly a third of the 124 million parameter model. As general arithmetic, tying saves the most in small models, where the vocabulary table is a big share of all the weights; in very large models it is a smaller fraction.

## Tip

General practice: when you load or fine-tune a model, check whether its embeddings are tied before you resize the vocabulary or edit the output layer, since changing one side also changes the other.

> One table for words in and words out.

## Sources

- [Press and Wolf, "Using the Output Embedding to Improve Language Models" (EACL 2017, arXiv 1608.05859)](https://arxiv.org/abs/1608.05859)
- [Inan, Khosravi and Socher, "Tying Word Vectors and Word Classifiers: A Loss Framework for Language Modeling" (arXiv 1611.01462)](https://arxiv.org/abs/1611.01462)
- [Vaswani et al., "Attention Is All You Need" (arXiv 1706.03762)](https://arxiv.org/abs/1706.03762)
- [nanoGPT (karpathy/nanoGPT), model.py](https://github.com/karpathy/nanoGPT)
