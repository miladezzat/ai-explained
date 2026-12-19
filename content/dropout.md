---
title: "Dropout: switching neurons off to stop overfitting"
slug: dropout
description: How dropout randomly switches off units during training to stop co-adaptation, why it acts like a huge ensemble, and the PyTorch details that trip people up.
date: 2026-12-19
series: ai-explained
youtube: S_BdBLi7Nk8
facebook: https://facebook.com/reel/1307377768261143
instagram: https://www.instagram.com/p/DhI9yG6GIxJ/
tags: training, regularization, overfitting, neural networks, deep learning
---
What if you switched off half your network while training? **It would get better.** That is dropout: "randomly drop units (along with their connections) from the neural network during training."

## Where it came from

Geoffrey Hinton's group introduced the idea in a 2012 report, [Improving neural networks by preventing co-adaptation of feature detectors](https://arxiv.org/abs/1207.0580), and published the full paper, [Dropout: A Simple Way to Prevent Neural Networks from Overfitting](https://jmlr.org/papers/v15/srivastava14a.html) (Srivastava, Hinton, Krizhevsky, Sutskever and Salakhutdinov), in 2014.

The problem it fixes is **co-adaptation**: units learn to rely on particular other units, which fits the training data well and generalizes badly. The 2012 report's fix was blunt: "randomly omitting half of the feature detectors on each training case."

The inspiration came from biology. In sexual reproduction, a gene has to work with whatever random set of other genes it lands with: "The ability of a set of genes to be able to work well with another random set of genes makes them more robust." Dropout puts each unit in the same position. It has to be useful on its own, not just with one fixed set of partners.

## A huge ensemble in one network

Every training step drops a different random set of units, so it trains a different **thinned** network. "A neural net with n units, can be seen as a collection of 2^n possible thinned neural networks", and they all share one set of weights. Dropout is, in effect, training an enormous ensemble at the cost of one model.

At test time nothing is dropped. Instead, "if a unit is retained with probability p during training, the outgoing weights of that unit are multiplied by p at test time." That single full network approximates averaging the predictions of all the thinned ones.

Typical settings from the paper: keep probability **0.5 for hidden units** and **0.8 for input units**.

## Results

The 2012 report said dropout "sets new records for speech and object recognition." The 2014 paper reported state-of-the-art results across "vision, speech recognition, document classification and computational biology." On MNIST, a dropout net with two layers of 8,192 units got "down to 0.95% error."

## Dropout in PyTorch

Two details matter in [`nn.Dropout`](https://docs.pytorch.org/docs/stable/generated/torch.nn.Dropout.html):

1. **p means drop, not keep.** PyTorch's `p` is the probability of zeroing an element (default 0.5), the opposite of the paper's p.
2. **Scaling happens during training.** Kept values are "scaled by a factor of 1/(1-p) during training," so at evaluation the module "simply computes an identity function." That is why you call `model.eval()` before testing: otherwise dropout keeps switching units off at inference.

Related: [label smoothing](https://ai.miladezzat.com/label-smoothing/), another simple regularizer that changes the targets instead of the network.

## Tip

General practice: if your validation accuracy jumps around between runs on the same input, check that the model is in eval mode. And when a model underfits rather than overfits, lower the dropout rate before adding capacity.

> Switch some off, learn more.

## Sources

- [Srivastava et al., "Dropout: A Simple Way to Prevent Neural Networks from Overfitting" (JMLR 2014)](https://jmlr.org/papers/v15/srivastava14a.html)
- [Hinton et al., "Improving neural networks by preventing co-adaptation of feature detectors" (arXiv 1207.0580)](https://arxiv.org/abs/1207.0580)
- [PyTorch nn.Dropout documentation](https://docs.pytorch.org/docs/stable/generated/torch.nn.Dropout.html)
