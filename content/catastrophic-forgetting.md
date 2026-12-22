---
title: "Catastrophic forgetting: why new skills erase old ones"
slug: catastrophic-forgetting
description: Why neural networks forget old tasks when they learn new ones, how elastic weight consolidation and rehearsal protect old knowledge, and what LoRA means for forgetting in LLM fine-tuning.
date: 2026-12-22
series: ai-explained
youtube: zht3euP008g
facebook: https://facebook.com/reel/1707010711020297
instagram: https://www.instagram.com/p/DhQDyluD3cT/
tags: deep learning, continual learning, fine-tuning, training
---
Teach a network a new task, **and it can wipe out the old one.**

## What it is

[Catastrophic interference](https://en.wikipedia.org/wiki/Catastrophic_interference), also called catastrophic forgetting, is "the tendency of an artificial neural network to abruptly and drastically forget previously learned information upon learning new information." The term was coined by McCloskey and Cohen in 1989, and Ratcliff's 1990 research brought it wider attention.

Why it happens, in short: the same weights serve every task. When you train on task B, the gradients only care about task B, so they freely change weights that task A depended on.

## Was it inevitable?

Kirkpatrick and colleagues at DeepMind open [Overcoming catastrophic forgetting in neural networks](https://pmc.ncbi.nlm.nih.gov/articles/PMC5380101) (PNAS 2017) with the stakes: "The ability to learn tasks in a sequential fashion is crucial to the development of artificial intelligence." And: "it has been widely thought that catastrophic forgetting is an inevitable feature of connectionist models."

## Elastic weight consolidation

Their method, **elastic weight consolidation (EWC)**, "remembers old tasks by selectively slowing down learning on the weights important for those tasks." Two pieces make it work:

1. **Importance.** Each weight's importance to the old task comes from "the diagonal of the Fisher information matrix."
2. **A spring.** The constraint is "implemented as a quadratic penalty and can therefore be imagined as a spring anchoring the parameters" to their old values, stiffer for more important weights.

The approach was "inspired by synaptic consolidation in neuroscience." They tested it on sequences of permuted MNIST tasks and on "learning several Atari 2600 games sequentially."

## Rehearsal

The older, simpler fix is to keep showing the old task. According to the same Wikipedia article, "catastrophic forgetting can be prevented by rehearsal mechanisms": mix old examples, or generated stand-ins, into training on the new task.

## Back again in LLM fine-tuning

Fine-tuning a large language model on a new domain is the same problem at scale. In [LoRA Learns Less and Forgets Less](https://arxiv.org/abs/2405.09673) (TMLR 2024), Biderman and colleagues compared LoRA with full fine-tuning on programming and mathematics. "In the standard low-rank settings, LoRA substantially underperforms full finetuning," but "LoRA better maintains the base model's performance on tasks outside the target domain." It also "mitigates forgetting more than common regularization techniques such as weight decay and dropout."

Related: [LLM unlearning](https://ai.miladezzat.com/llm-unlearning/), which tries to cause forgetting on purpose, and [knowledge editing](https://ai.miladezzat.com/knowledge-editing/), which changes one fact without disturbing the rest.

## Tip

General practice: after any fine-tune, rerun the benchmarks for what the base model already did well, not just the new task. If old skills drop, try mixing a slice of general data back in, a smaller learning rate, or a parameter-efficient method like LoRA.

> Learn new, keep old.

## Sources

- [Kirkpatrick et al., "Overcoming catastrophic forgetting in neural networks" (PNAS 2017)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5380101)
- [Kirkpatrick et al. (arXiv 1612.00796)](https://arxiv.org/abs/1612.00796)
- [Wikipedia: Catastrophic interference](https://en.wikipedia.org/wiki/Catastrophic_interference)
- [Biderman et al., "LoRA Learns Less and Forgets Less" (arXiv 2405.09673)](https://arxiv.org/abs/2405.09673)
