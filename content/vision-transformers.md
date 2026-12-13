---
title: "Vision transformers: an image is worth 16x16 words"
slug: vision-transformers
description: How the Vision Transformer cuts an image into patches, treats them like word tokens, and why it needed huge pretraining datasets to beat CNNs.
date: 2026-12-13
series: ai-explained
youtube: Smz0KW_k0zI
facebook: https://facebook.com/reel/1824064408899768
instagram: https://www.instagram.com/p/Dg4b-46lFdy/
tags: computer vision, transformers, deep learning, vit, image recognition
---
Treat an image like a sentence, and a plain transformer can see. **That is the vision transformer (ViT).**

## No CNN needed

For years, image recognition meant convolutional neural networks (CNNs). In 2020, a Google Research, Brain Team paper, [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale](https://arxiv.org/abs/2010.11929) by Alexey Dosovitskiy and colleagues, showed "this reliance on CNNs is not necessary," and that "a pure transformer applied directly to sequences of image patches can perform very well on image classification tasks."

## How ViT reads an image

1. **Patches.** The image is reshaped into "a sequence of flattened 2D patches," a grid of small squares, each flattened into a list of numbers.
2. **Patch embeddings.** "A trainable linear projection" turns each patch into a vector, the same way a word becomes a token embedding in a language model.
3. **Class token.** A learnable embedding is prepended to the sequence, and its final output "serves as the image representation." It works like BERT's `[class]` token.
4. **Position embeddings.** These tell the model where each patch came from. The authors used "standard learnable 1D position embeddings," because they did not see "significant performance gains from using more advanced 2D-aware position embeddings."
5. **Transformer encoder.** From there, a standard transformer encoder processes the sequence, and self-attention lets every patch look at every other patch.

## Less built-in knowledge

CNNs bake assumptions into every layer: "locality, two-dimensional neighborhood structure, and translation equivariance." The paper notes that "Vision Transformer has much less image-specific inductive bias than CNNs." That is a double-edged sword: ViT has to learn those patterns from data.

It shows. "When trained on mid-sized datasets such as ImageNet without strong regularization," ViT models "yield modest accuracies of a few percentage points below ResNets of comparable size."

## Scale changes the picture

Pretrained on much larger datasets, "14M-300M images" (ImageNet-21k and JFT-300M), the results flipped. The paper's summary: "large scale training trumps inductive bias."

Their best model, ViT-H/14 (the Huge model with 14×14 patches), reached "88.55% on ImageNet," "94.55% on CIFAR-100," and "77.63% on the VTAB suite of 19 tasks." It also needed about 2.5k TPUv3-core-days to pretrain, less than the CNN baselines in the same table (9.9k for BiT-L and 12.3k for Noisy Student).

## Reading the names

"ViT-L/16 means the "Large" variant with 16×16 input patch size." Smaller patches mean more of them: "the Transformer's sequence length is inversely proportional to the square of the patch size," so compute grows fast as patches shrink.

## Global from the start

Attention isn't limited to nearby pixels. The authors found that "some heads attend to most of the image already in the lowest layers," while a CNN only widens its view layer by layer.

## Takeaway

> An image really is worth 16 by 16 words.

## Sources

- Dosovitskiy et al. (Google Research, Brain Team), [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale](https://arxiv.org/abs/2010.11929) (arXiv 2010.11929)
