---
title: "Xavier and He initialization: why the starting weights decide if a deep net trains"
slug: xavier-he-init
description: How Xavier (Glorot) and He (Kaiming) initialization scale random weights so signals and gradients survive deep networks, and how to use them in PyTorch.
date: 2026-12-24
series: ai-explained
youtube: kY6MWsq6tBk
facebook: https://facebook.com/reel/2350064765759889
instagram: https://www.instagram.com/p/DhUwX7kJA1V/
tags: weight initialization, xavier, he initialization, deep learning, pytorch, ai explained
---
Same 30-layer network, two starting points: one trains, one stalls. **The difference is weight initialization**, the scale of the random numbers a network starts from.

## Why the scale matters

Every layer multiplies its input by a weight matrix. If the random weights are a bit too big, signals grow at every layer; a bit too small, and they shrink toward zero (general intuition). Over dozens of layers, either way the network gets little useful signal to learn from.

## Xavier (Glorot) initialization

In [Understanding the difficulty of training deep feedforward neural networks](https://proceedings.mlr.press/v9/glorot10a.html) (AISTATS 2010), Xavier Glorot and Yoshua Bengio showed that with the standard initialization of the time, "the variance of the back-propagated gradients gets smaller as it is propagated downwards". They also found the logistic sigmoid "unsuited for deep networks with random initialization", because it "can drive especially the top hidden layer into saturation".

Their goal was "maintaining activation variances and back-propagated gradients variance as one moves up or down the network". Keeping the forward pass steady wants a variance of 1/fan_in, the backward pass wants 1/fan_out, so "as a compromise" they used:

```
Var[W] = 2 / (fan_in + fan_out)
uniform form: W ~ U(−a, a),  a = √(6 / (fan_in + fan_out))
```

## He (Kaiming) initialization

Xavier's derivation, as He and colleagues put it, "is based on the assumption that the activations are linear". ReLU is not: it zeroes every negative input, so roughly half the variance disappears at each layer. In [Delving Deep into Rectifiers](https://arxiv.org/abs/1502.01852) (2015), Kaiming He, Xiangyu Zhang, Shaoqing Ren and Jian Sun derived "a robust initialization method that particularly considers the rectifier nonlinearities": a zero-mean Gaussian whose standard deviation is √(2 / fan_in). The extra factor of 2 makes up for what ReLU cuts off.

The difference showed up in depth. Their initialization "allows for extremely deep models (e.g., 30 conv/fc layers) to converge, while the 'Xavier' method cannot"; in their plot, Xavier "completely stalls". The same paper's ensemble reached 4.94% top-5 test error on ImageNet, beating the reported human level of 5.1%.

## In PyTorch

Both live in [torch.nn.init](https://docs.pytorch.org/docs/main/nn.init.html):

```python
import torch.nn as nn
nn.init.xavier_uniform_(layer.weight, gain=nn.init.calculate_gain("tanh"))
nn.init.kaiming_normal_(layer.weight, mode="fan_in", nonlinearity="relu")
```

- `mode="fan_in"` "preserves the magnitude of the variance of the weights in the forward pass"; `fan_out` "preserves the magnitudes in the backwards pass".
- `calculate_gain` adapts the scale to the activation: √2 for ReLU, 5/3 for tanh.

Deep networks today also lean on [residual connections](https://ai.miladezzat.com/residual-connections/) and [batch normalization](https://ai.miladezzat.com/batch-normalization/), which make training less sensitive to the starting scale, but the initialization still sets where it begins.

## Tip

General practice: match the init to the activation. Use Xavier for tanh or sigmoid-like layers and He for ReLU and its relatives. If you write custom layers, check what your framework's default is rather than assuming.

> Start at the right size, and the signal survives.

## Sources

- [Glorot & Bengio: Understanding the difficulty of training deep feedforward neural networks (AISTATS 2010)](https://proceedings.mlr.press/v9/glorot10a.html)
- [He et al.: Delving Deep into Rectifiers (arXiv 1502.01852)](https://arxiv.org/abs/1502.01852)
- [PyTorch docs: torch.nn.init](https://docs.pytorch.org/docs/main/nn.init.html)
