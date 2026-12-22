---
title: "Contrastive learning: how CLIP matches images and text"
slug: clip
description: How CLIP uses contrastive learning on 400 million image-text pairs to build a shared embedding space, and how that gives zero-shot image classification.
date: 2026-12-22
series: ai-explained
youtube: xj4QqTWr6uU
facebook: https://facebook.com/reel/1176253951933944
instagram: https://www.instagram.com/p/DhQrUFnIPm3/
tags: clip, contrastive learning, computer vision, multimodal, deep learning, ai explained
---
Zero ImageNet labels, yet it matched a ResNet-50 trained on 1.28 million of them. **That is CLIP**, OpenAI's Contrastive Language-Image Pre-Training, described by Radford et al. in [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020) (2021).

## The idea: pull and push

Contrastive learning trains a model by comparison: matching pairs are pulled together in embedding space, and mismatched pairs are pushed apart. CLIP applies it to images and their captions, using "a dataset of 400 million (image, text) pairs collected from the internet."

There are two encoders. The image encoder is a ResNet or a Vision Transformer, and the text encoder is a Transformer. Both map into one shared embedding space, so an image and the text that describes it should land close together.

## The N × N batch

Take a batch of N image-caption pairs and score every image against every caption. That gives N × N pairings, and only N of them, the diagonal, are real. The paper says CLIP is trained "to maximize the cosine similarity of the image and text embeddings of the N real pairs in the batch while minimizing the cosine similarity of the embeddings of the N² − N incorrect pairings."

The loss is a symmetric cross entropy: each image has to pick its caption, and each caption has to pick its image. A learned temperature scales the similarity scores; it was initialized to the equivalent of 0.07. In the [openai/CLIP code](https://github.com/openai/CLIP) this is `logit_scale`, and the logits are simply `logit_scale * image_features @ text_features.t()` on normalized features.

Every other pair in the batch is a negative, so bigger batches give more negatives. CLIP used a minibatch of 32,768.

## Why contrastive and not captioning

The authors first tried predicting caption text. A Transformer predicting the exact words learned three times slower than a baseline predicting a bag-of-words encoding, and switching to the contrastive objective gave "a further 4x efficiency improvement in the rate of zero-shot transfer to ImageNet." Matching is an easier job than writing the caption word for word.

## Zero-shot classification

To classify without training, turn each class name into text, such as "A photo of a dog.", embed the image and all the label texts, and pick the most similar one. The prompt matters: that template alone improved ImageNet accuracy by 1.3 points, and ensembling 80 prompts added another 3.5. The best CLIP model reached 76.2% zero-shot accuracy on ImageNet, matching the original ResNet-50 "despite using none of the 1.28 million crowd-labeled training examples."

## Tip

General practice: when you use CLIP-style models for zero-shot labels, phrase the labels the way real captions read, and compare a few prompt templates on a small sample of your own data before trusting the scores.

> Match the pairs, push the rest apart.

## Sources

- [Radford et al., Learning Transferable Visual Models From Natural Language Supervision (arXiv 2103.00020)](https://arxiv.org/abs/2103.00020)
- [openai/CLIP repository (README and clip/model.py)](https://github.com/openai/CLIP)
