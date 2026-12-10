---
title: Federated learning for LLMs: train without moving the data
slug: federated-learning
description: How federated learning trains a shared model on private data that stays on devices, how FedAvg works, how LLMs are fine-tuned this way with LoRA, and why production adds differential privacy.
date: 2026-12-10
series: ai-explained
youtube: RaxIQdZmCk8
facebook: https://facebook.com/reel/2075700339611704
instagram: https://www.instagram.com/p/DgwuUS-ADXY/
tags: llm, privacy, training, fine-tuning, federated learning
---
Your typing data is private. Can a model still learn from it? **Federated learning says yes.**

## The problem: data you can't pool

In 2016, H. Brendan McMahan and colleagues at Google wrote [Communication-Efficient Learning of Deep Networks from Decentralized Data](https://arxiv.org/abs/1602.05629). They point out that the data on phones is useful for training, but "this rich data is often privacy sensitive, large in quantity, or both, which may preclude logging to the data center."

Their answer "leaves the training data distributed on the mobile devices, and learns a shared model by aggregating locally-computed updates." In their words: "We term this decentralized approach Federated Learning."

## How FedAvg works

The paper's algorithm, FederatedAveraging (FedAvg), runs in rounds:

1. **Pick clients.** "At the beginning of each round, a random fraction C of clients is selected," and the server sends them the current model.
2. **Train locally.** Each client makes E training passes over its own data, with a local minibatch size B.
3. **Average.** "The server then takes a weighted average of the resulting models." Each client's weight is its share of the total examples, so clients with more data count more.

Only model updates travel. The raw data stays where it was.

## Why it was a big deal

In federated settings, the paper says, "communication costs are the principal constraint," not compute. Doing more local work per round pays off: the authors report "a reduction in required communication rounds by 10–100× as compared to synchronized stochastic gradient descent." They also show the approach "is robust to the unbalanced and non-IID data distributions" you get from real users, where every device holds a different, uneven slice of data.

## Federated learning for LLMs

The same loop works for language models, but sending a full LLM to every client and back is heavy. The open-source [Flower](https://github.com/adap/flower/tree/main/examples/flowertune-llm) framework's FlowerTune example shows a lighter recipe. Its README says it performs "federated instruction tuning with pretrained OpenLLaMA models on Alpaca-GPT4 dataset," and it frames the goal this way: federated LLM training "could unlock access to an endless pool of distributed private data."

In that example:

- Each client fine-tunes with LoRA through the 🤗PEFT library (rank 32, alpha 64 in the default config).
- The base model is a 4-bit OpenLLaMA 3B v2.
- The default run uses 2 clients per round for 100 rounds, and the example "allows users to perform the training on a single GPU."

Because only the small LoRA adapter is trained, a round only has to exchange the adapter, not the whole model. (That is a property of LoRA itself, not a number from the example.)

## Updates can still leak

Keeping data on the device is not the same as guaranteeing privacy. As general practice, model updates can still carry details about the data they were trained on, so production systems combine federated learning with **differential privacy**. We covered how DP training works in an [earlier explainer](https://ai.miladezzat.com/differential-privacy/).

Google's Gboard keyboard is the best-known case. The paper [Federated Learning of Gboard Language Models with Differential Privacy](https://arxiv.org/abs/2305.18465) says the team trained and deployed "more than twenty Gboard LMs" and applied "the DP-Follow-the-Regularized-Leader (DP-FTRL)" algorithm. A 2024 [Google Research post](https://research.google/blog/advances-in-private-training-for-production-on-device-language-models/) adds that "these 30+ Gboard on-device LMs are launched in 7+ languages and 15+ countries," and that "all NWP neural network LMs in Gboard are trained with FL with formal DP guarantees."

## When to reach for it

This part is general practice, not from the sources above. Federated learning fits when raw data cannot be pooled: phones, hospitals, or separate companies that each hold part of the data. Plan for slower training, since every round waits on clients, and for uneven clients with very different amounts and kinds of data.

## Takeaway

> Move the model, not the data. Add privacy on top.

## Sources

- McMahan et al. (Google), [Communication-Efficient Learning of Deep Networks from Decentralized Data](https://arxiv.org/abs/1602.05629) (2016)
- Flower, [FlowerTune LLM example](https://github.com/adap/flower/tree/main/examples/flowertune-llm)
- Google, [Federated Learning of Gboard Language Models with Differential Privacy](https://arxiv.org/abs/2305.18465)
- Google Research, [Advances in private training for production on-device language models](https://research.google/blog/advances-in-private-training-for-production-on-device-language-models/) (2024)
