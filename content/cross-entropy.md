---
title: "Cross-entropy loss: why models are punished for confident mistakes"
slug: cross-entropy
description: What cross-entropy loss measures, why it punishes confident mistakes, the ln(C) sanity check, and the PyTorch CrossEntropyLoss details (logits, targets, weights, ignore_index) that trip people up.
date: 2026-12-25
series: ai-explained
youtube: k1YSLVuzI1k
facebook: https://facebook.com/reel/1207483571804538
instagram: https://www.instagram.com/p/DhXVUymHEy-/
tags: cross-entropy, loss functions, classification, pytorch, deep learning, ai explained
---
Most classifiers, and most language models, train on the same loss. **It is cross-entropy.**

## One question

Cross-entropy asks: what probability did the model give the right answer? The loss is minus the log of that probability:

```
loss = −log p(true class)
p = 0.99  →  loss ≈ 0.01
p = 0.01  →  loss ≈ 4.6
```

A confident right answer costs almost nothing. A confident wrong answer, with only 1% on the true class, costs about 4.6, and the cost keeps climbing as that probability heads toward zero. The idea comes from information theory: in [A Mathematical Theory of Communication](https://people.csail.mit.edu/dmoshkov/courses/codes/shannon1948.pdf) (1948), Claude Shannon wrote, "We shall call H = −Σ pᵢ log pᵢ the entropy of the set of probabilities."

## A free sanity check

A model that guesses evenly over C classes scores ln C. With 10 classes that's about 2.3. General practice: compare your first training loss to that number. If it is far higher, check your labels and your final layer before you tune anything else.

## In PyTorch

[nn.CrossEntropyLoss](https://docs.pytorch.org/docs/main/generated/torch.nn.CrossEntropyLoss.html) "computes the cross entropy loss between input logits and target":

```python
loss_fn = nn.CrossEntropyLoss(
    weight=None,           # per-class weights, for unbalanced data
    ignore_index=-100,     # default: these targets get no loss, no gradient
    label_smoothing=0.0,   # mix targets with a uniform distribution
)
loss = loss_fn(logits, target)   # raw logits, NOT softmax outputs
```

- **Logits, not probabilities.** The input is "the unnormalized logits for each class", and the loss "is equivalent to applying LogSoftmax on an input, followed by NLLLoss". Apply softmax yourself first and you are applying it twice.
- **Two kinds of targets.** Class indices, or class probabilities "for blended labels, label smoothing, etc."
- **Class weights** are "particularly useful when you have an unbalanced training set".
- **ignore_index** (default −100) marks targets that are ignored and "does not contribute to the input gradient", commonly used for padding.
- **label_smoothing** makes the targets "a mixture of the original ground truth and a uniform distribution", as in the Inception v3 paper. More in [label smoothing](https://ai.miladezzat.com/label-smoothing/).

## Why not squared error?

In [Cross-Entropy vs. Squared Error Training](https://papers.baulab.info/papers/also/Golik-2013.pdf) (2013), Pavel Golik, Patrick Doetsch and Hermann Ney found that "with randomly initialized weights, the squared error based ANN does not converge to a good local optimum", and that cross-entropy finds a better one.

The story isn't closed, though. [Hui and Belkin](https://iclr.cc/virtual/2021/poster/3379) (ICLR 2021) retrained standard architectures and found they "perform comparably or better when trained with the square loss", with square loss winning "the dominant majority of NLP and ASR experiments" while "cross-entropy appears to have a slight edge on computer vision tasks." Cross-entropy is still the default almost everywhere.

> Reward the right answer, punish confident mistakes.

## Sources

- [PyTorch docs: torch.nn.CrossEntropyLoss](https://docs.pytorch.org/docs/main/generated/torch.nn.CrossEntropyLoss.html)
- [Shannon: A Mathematical Theory of Communication (1948)](https://people.csail.mit.edu/dmoshkov/courses/codes/shannon1948.pdf)
- [Golik, Doetsch, Ney: Cross-Entropy vs. Squared Error Training (2013)](https://papers.baulab.info/papers/also/Golik-2013.pdf)
- [Hui & Belkin: Square Loss vs Cross-Entropy in Classification Tasks (ICLR 2021)](https://iclr.cc/virtual/2021/poster/3379)
