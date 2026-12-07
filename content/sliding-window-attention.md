---
title: Sliding window attention: attend to neighbors, scale linearly
slug: sliding-window-attention
description: How sliding window attention cuts the quadratic cost of attention, from Longformer to Mistral 7B and Gemma 2, and why stacked layers still let information travel far.
date: 2026-12-07
series: ai-explained
youtube: ShSQYZJmNyM
facebook: https://facebook.com/reel/1913485513165292
instagram: https://www.instagram.com/p/Dgo_H2mDzOv/
tags: llm, transformers, attention, long context, inference
---
Full attention compares every token with every other token. **Sliding window attention only looks at its neighbors.** That one change turns the cost of attention from quadratic to linear in sequence length, and it shows up in several well-known models.

## The problem with full attention

The Mistral 7B paper puts it simply: "the number of operations in vanilla attention is quadratic in the sequence length, and the memory increases linearly with the number of tokens." Double the context and the attention work roughly quadruples.

## Longformer: a fixed window, plus a few global tokens

*Longformer: The Long-Document Transformer* (Beltagy, Peters and Cohan, Allen Institute for AI, 2020) introduced "an attention mechanism that scales linearly with sequence length." With a sliding window, "each token attends to ½w tokens on each side," and "the computation complexity of this pattern is O(n×w)": n times the window size, not n squared.

A window alone can miss the big picture, so Longformer "combines a local windowed attention with a task motivated global attention." A handful of chosen tokens attend everywhere: "for classification, global attention is used for the [CLS] token while in QA global attention is provided on all question tokens." The paper also describes a **dilated** sliding window that skips positions, so a window of the same size reaches further.

## Mistral 7B: windows that stack

*Mistral 7B* (Jiang et al., 2023) pairs grouped-query attention with sliding window attention, using a window of W = 4096 tokens. In a decoder, a token at position i "attends to all hidden states from the previous layer with positions between i−W and i."

The key insight is that layers stack. Because each layer reads the previous layer's outputs, "after k attention layers, information can move forward by up to k×W tokens." With 32 layers, "at the last layer, using a window size of W=4096, we have a theoretical attention span of approximately 131K tokens."

A fixed window also simplifies the KV cache. Mistral uses a **rolling buffer**: "the keys and values for the timestep i are stored in position i mod W of the cache," so the cache never grows past W entries. "On a sequence length of 32k tokens, this reduces the cache memory usage by 8x, without impacting the model quality." On speed, "for a sequence length of 16K and W=4096, changes made to FlashAttention and xFormers yield a 2x speed improvement over a vanilla attention baseline."

## Gemma 2: mix local and global

You don't have to choose one or the other. The *Gemma 2* report says: "We alternate between a local sliding window attention ... and global attention ... in every other layer," with a 4096-token local window and a global span of 8192 tokens.

## The trade-off

A theoretical attention span is not the same as perfect recall of a detail from 100,000 tokens ago: information has to be carried forward layer by layer. If your product depends on long documents, test the model on long-context tasks like yours before you trust it (general practice, not from the papers).

Look nearby. Let the layers carry it further.

## Sources

- Beltagy, Peters and Cohan, [Longformer: The Long-Document Transformer](https://arxiv.org/abs/2004.05150) (arXiv 2004.05150)
- Jiang et al., [Mistral 7B](https://arxiv.org/abs/2310.06825) (arXiv 2310.06825)
- Gemma Team, Google DeepMind, [Gemma 2: Improving Open Language Models at a Practical Size](https://arxiv.org/abs/2408.00118) (arXiv 2408.00118)
