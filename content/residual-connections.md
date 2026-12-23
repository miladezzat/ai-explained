---
title: "Residual connections: how ResNet made deep networks trainable"
slug: residual-connections
description: Why deeper plain networks used to do worse, how the F(x) + x shortcut in ResNet fixed it, and where residual connections live in every Transformer.
date: 2026-12-23
series: ai-explained
youtube: O_QQ5v9jyOY
facebook: https://facebook.com/reel/1854049388968960
instagram: https://www.instagram.com/p/DhSLXFclJQe/
tags: residual connections, resnet, deep learning, neural networks, transformers, ai explained
---
A 56-layer network did worse than a 20-layer one, even in training. **Residual connections fixed that.** They come from [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385) by Kaiming He, Xiangyu Zhang, Shaoqing Ren and Jian Sun of Microsoft Research, posted in December 2015.

## The degradation problem

Before ResNet, stacking more layers stopped helping at some point. The paper puts it this way: "with the network depth increasing, accuracy gets saturated (which might be unsurprising) and then degrades rapidly." Its Figure 1 shows 20-layer and 56-layer plain networks on CIFAR-10: "The deeper network has higher training error, and thus test error."

That last part matters. Higher error on the training data means this is not overfitting, and the authors say so directly. In theory the extra layers could just copy their input and match the shallower network. In practice, a stack of nonlinear layers struggled to learn that copy.

## Learn the change, add the input back

The fix is to let the layers learn only a residual, F(x), and add the input back with a shortcut:

```python
def block(x):
    return layers(x) + x   # F(x) + x
```

The shortcut skips the block and joins it at the end. An identity shortcut adds "neither extra parameter nor computational complexity." And if copying the input really is the best thing a block can do, "it would be easier to push the residual to zero" than to learn an identity mapping from scratch.

There is also a simple gradient view (the general explanation, not a quote from the paper): the derivative of the `+ x` term is one, so gradients get a direct path back through every addition, and very deep stacks still train.

## How deep it went

On ImageNet the authors trained residual nets "with a depth of up to 152 layers—8× deeper than VGG nets but still having lower complexity." The deeper models use a bottleneck block whose "three layers are 1×1, 3×3, and 1×1 convolutions." An ensemble reached 3.57% top-5 error on the ImageNet test set and won first place in the ILSVRC 2015 classification competition. On CIFAR-10 they even trained a 1,202-layer network.

## Every Transformer uses it

The same idea sits inside every Transformer block. [Attention Is All You Need](https://arxiv.org/abs/1706.03762) says: "We employ a residual connection around each of the two sub-layers, followed by layer normalization. That is, the output of each sub-layer is LayerNorm(x + Sublayer(x))." Attention and the feed-forward network each add their result to the stream they received, rather than replacing it. Later models moved the normalization around (see [RMSNorm](https://ai.miladezzat.com/rmsnorm/)), but the residual add stayed.

## Tip

General practice: if a deep model will not train, check that every block keeps a clean residual path, with nothing on the shortcut that could squash or block the signal.

> Learn the change, keep the input.

## Sources

- [He, Zhang, Ren, Sun: Deep Residual Learning for Image Recognition (arXiv 1512.03385)](https://arxiv.org/abs/1512.03385)
- [Vaswani et al.: Attention Is All You Need (arXiv 1706.03762)](https://arxiv.org/abs/1706.03762)
