---
title: State space models (Mamba): linear-time sequence modeling
slug: mamba
description: Mamba makes a state space model selective, so each token decides what the hidden state keeps or forgets. The result runs in linear time and competes with Transformers.
date: 2026-12-05
series: ai-explained
youtube: MYvJ1hLCxGs
facebook: https://facebook.com/reel/4532697646978934
instagram: https://www.instagram.com/p/Dgk8B05Gjbj/
tags: deep learning, llm, mamba, state space models, architecture
---
Transformers get slower as the text gets longer. **Mamba reads a sequence in linear time.** It comes from *Mamba: Linear-Time Sequence Modeling with Selective State Spaces*, published in December 2023 by Albert Gu (Carnegie Mellon) and Tri Dao (Princeton).

## The problem with attention

Attention compares every token with every other token, so its cost grows quadratically as the sequence gets longer. The paper starts from "Transformers' computational inefficiency on long sequences." Faster designs already existed, including linear attention and structured state space models (SSMs), but they "have not performed as well as attention on important modalities such as language."

## What a state space model does

A state space model reads a sequence the way a recurrent network does. It keeps a hidden state and updates it once per token: roughly, new state = Ā × old state + B̄ × input, and the output is read from the state. The state has a fixed size, so it doesn't grow with the context.

The paper names the catch: "a key weakness of such models is their inability to perform content-based reasoning." The same update is applied to every token, whether it matters or not.

## Making it selective

Mamba's fix is "letting the SSM parameters be functions of the input." The model can then "selectively propagate or forget information along the sequence length dimension depending on the current token." An important token can be written firmly into the state; filler can be let go.

That change has a cost: it "prevents the use of efficient convolutions," the trick earlier SSMs used for fast training. So the authors "design a hardware-aware parallel algorithm in recurrent mode", a parallel scan written with GPU memory in mind. The full architecture is simple, built "without attention or even MLP blocks."

## What it buys

- **Fast generation.** Each step takes "constant time per step since it does not require a cache of previous elements." There is no KV cache that grows with the conversation.
- **Throughput.** The paper reports "5× higher throughput than Transformers and linear scaling in sequence length."
- **Long context.** "Its performance improves on real data up to million-length sequences."
- **Quality.** "Mamba-3B model outperforms Transformers of the same size and matches Transformers twice its size," with state-of-the-art results on audio and genomics as well as language.

Since then, several model families have mixed Mamba-style layers with a few attention layers, rather than dropping attention entirely (general practice, not from the paper).

> Keep a state. Choose what to remember.

## Sources

- [Gu and Dao: Mamba: Linear-Time Sequence Modeling with Selective State Spaces (arXiv 2312.00752)](https://arxiv.org/abs/2312.00752)
- [state-spaces/mamba on GitHub](https://github.com/state-spaces/mamba)
