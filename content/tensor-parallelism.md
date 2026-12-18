---
title: "Tensor parallelism: splitting one layer across GPUs"
slug: tensor-parallelism
description: How tensor parallelism splits the matrix multiplies inside each transformer layer across GPUs, the column and row split from Megatron-LM, and why it stays inside one server.
date: 2026-12-18
series: ai-explained
youtube: rWVk3krT3fE
facebook: https://facebook.com/reel/1924381721883286
instagram: https://www.instagram.com/p/DhGZSMfnsrO/
tags: distributed training, tensor parallelism, megatron-lm, gpu, transformers, deep learning
---
What if a single layer is too big for one GPU? **Split the layer itself.** [Pipeline parallelism](https://ai.miladezzat.com/pipeline-parallelism/) splits a model by layers; tensor parallelism splits the math inside each layer.

## Megatron-LM

In 2019, NVIDIA researchers published [Megatron-LM](https://arxiv.org/abs/1909.08053) (Shoeybi et al.), "a simple, efficient intra-layer model parallel approach" for transformers. It "does not require a new compiler or library changes" and "can be fully implemented with the insertion of a few communication operations in native PyTorch."

## Splitting the MLP block

A transformer's MLP block is two matrix multiplies with a GeLU in between: Y = GeLU(XA), then Z = YB.

1. **Split A by columns.** Each GPU multiplies the input by its own block of columns and gets its own slice of the hidden layer. Because GeLU works element by element, "this partitioning allows the GeLU nonlinearity to be independently applied to the output of each partitioned GEMM." The paper notes this "removes a synchronization point."
2. **Split B by rows.** Each GPU multiplies its slice of Y by its block of rows, producing a partial sum of the full output.
3. **All-reduce.** "The output of the second GEMM is then reduced across the GPUs before passing the output to the dropout layer."

## Splitting attention

Self-attention splits the same way. The paper partitions "the GEMMs associated with key (K), query (Q), and value (V) in a column parallel fashion such that the matrix multiply corresponding to each attention head is done locally on one GPU." The output projection "is parallelized along its rows and takes the output of the parallel attention layer directly, without requiring communication between the GPUs," followed by one all-reduce.

The result: "all GEMMs in a simple transformer layer using only two all-reduces in the forward path and two in the backward path."

## Results

The authors trained "transformer based models up to 8.3 billion parameters using 512 GPUs" with 8-way model parallelism, and sustained "15.1 PetaFLOPs across the entire application with 76% scaling efficiency" against a single-GPU baseline. The 8.3B GPT-2-style model reached a WikiText103 perplexity of 10.8 (previous state of the art 15.8) and 66.5% accuracy on LAMBADA (previous 63.2%).

They also trained "a 3.9 billion parameter model similar to BERT," and showed that "careful attention to the placement of layer normalization in BERT-like models is critical to achieving increased performance as the model size grows."

## The catch: communication

Those all-reduces happen in every layer, forward and backward, so tensor parallelism needs very fast links between GPUs. The 2021 follow-up [Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM](https://arxiv.org/abs/2104.04473) warns that across "slower inter-node links" the overhead "can be impractical," and concludes that "tensor model parallelism should generally be used up to degree g when using g-GPU servers."

## Tip

General practice: large training runs combine all three axes. Tensor parallelism inside a server, pipeline parallelism across servers, and data parallelism or [FSDP](https://ai.miladezzat.com/fsdp/) on top to scale out.

> Split the matrices, sum the parts.

## Sources

- [Shoeybi et al., "Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism" (arXiv 1909.08053)](https://arxiv.org/abs/1909.08053)
- [Narayanan et al., "Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM" (arXiv 2104.04473)](https://arxiv.org/abs/2104.04473)
