---
title: "The lottery ticket hypothesis: the small network hiding inside"
slug: lottery-ticket
description: What the lottery ticket hypothesis says, how winning tickets are found by pruning and resetting weights, and why large networks need rewinding instead.
date: 2026-12-21
series: ai-explained
youtube: e5cHF3vtQTU
facebook: https://facebook.com/reel/2724779534637792
instagram: https://www.instagram.com/p/DhOHz7qn6XU/
tags: deep learning, pruning, sparsity, training
---
Most of a trained network can be deleted. **What remains could have been trained on its own.**

## The pruning puzzle

Pruning removes weights from a network after training. According to Frankle and Carbin's [The Lottery Ticket Hypothesis](https://arxiv.org/abs/1803.03635) (ICLR 2019), pruning "can reduce the parameter counts of trained networks by over 90%, decreasing storage requirements, and improving computational performance of inference without compromising accuracy."

So why not train the small network directly? Because "the sparse architectures produced by pruning are difficult to train from the start."

## The hypothesis

Frankle and Carbin's answer: "dense, randomly-initialized, feed-forward networks contain subnetworks (winning tickets) that - when trained in isolation - reach test accuracy comparable to the original network in a similar number of iterations." In their words, these subnetworks "have won the initialization lottery."

## Finding a winning ticket

The method is iterative magnitude pruning:

1. Randomly initialize the network and remember those starting values.
2. Train it.
3. Prune the smallest-magnitude weights.
4. Reset the surviving weights to their original starting values, and repeat over several rounds, pruning a little more each time.

Step 4 is the important one. On MNIST and CIFAR10, the winning tickets were "less than 10-20% of the size" of the original fully-connected and convolutional networks. "Above this size, the winning tickets that we find learn faster than the original network and reach higher test accuracy."

Give the same sparse structure fresh random weights instead, and the tickets "perform far worse" and "learn progressively slower." The starting values matter, not just which connections survive.

## What changes at scale

On larger problems, resetting to the very first step stops working. In [Stabilizing the Lottery Ticket Hypothesis](https://arxiv.org/abs/1903.01611), Frankle et al. report that on ResNet-50 for ImageNet, "When resetting weights to initialization, IMP subnetworks perform no better than random subnetworks." The fix is **rewinding**: reset the surviving weights to their values from "early in training (0.1% to 7% through)" instead of step zero.

The follow-up paper [Linear Mode Connectivity and the Lottery Ticket Hypothesis](https://arxiv.org/abs/1912.05671) explains when this works: the subnetworks "only reach full accuracy when they are stable to SGD noise, which either occurs at initialization for small-scale settings (MNIST) or early in training for large-scale settings."

Related: [dropout](https://ai.miladezzat.com/dropout/), which trains random subnetworks on purpose, and [grokking](https://ai.miladezzat.com/grokking/), another surprise about what happens inside training.

## Tip

General practice: finding a winning ticket this way means training the network several times, once per pruning round. It is a tool for understanding why big networks train well, not a cheap way to skip training. For a smaller model in production, start with ordinary pruning or quantization after training.

> Small network, lucky start.

## Sources

- [Frankle and Carbin, "The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks" (arXiv 1803.03635, ICLR 2019)](https://arxiv.org/abs/1803.03635)
- [Frankle et al., "Stabilizing the Lottery Ticket Hypothesis" (arXiv 1903.01611)](https://arxiv.org/abs/1903.01611)
- [Frankle et al., "Linear Mode Connectivity and the Lottery Ticket Hypothesis" (arXiv 1912.05671)](https://arxiv.org/abs/1912.05671)
