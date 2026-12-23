---
title: "Gradient accumulation: big-batch training on a small GPU"
slug: gradient-accumulation
description: How gradient accumulation trains with a large effective batch on limited GPU memory, how to write the loop, and the token-level loss trap fixed in 2024.
date: 2026-12-23
series: ai-explained
youtube: EHTBIZ6Q7sE
facebook: https://facebook.com/reel/1167678149593405
instagram: https://www.instagram.com/p/DhSm776jQ6C/
tags: gradient accumulation, pytorch, training, gpu memory, llm, ai explained
---
Your GPU fits 8 examples, but you want a batch of 32. **Gradient accumulation gets you there.** As the [Transformers docs](https://huggingface.co/docs/transformers/en/grad_accumulation) put it, "Large batches produce large activations that exhaust GPU memory." Accumulation trades that memory for a little patience.

## Micro-batches, one update

Split the batch into micro-batches and run them one after another. In PyTorch, each backward pass adds its gradients onto the ones already stored in `.grad`, and nothing changes the weights until you call the optimizer. So you only step after the last micro-batch:

"Gradients accumulate across *n* mini-batches before the optimizer updates the weights. For example, with a per-device batch size of 8 and 4 accumulation steps, the effective batch size is 32."

## The loop

The plain PyTorch version, from the [Accelerate guide](https://github.com/huggingface/accelerate/blob/main/docs/source/usage_guides/gradient_accumulation.md):

```python
for index, batch in enumerate(training_dataloader):
    loss = loss_function(model(inputs), targets)
    loss = loss / gradient_accumulation_steps
    loss.backward()
    if (index + 1) % gradient_accumulation_steps == 0:
        optimizer.step()
        scheduler.step()
        optimizer.zero_grad()
```

Dividing by the number of steps turns the summed gradients into an average, so the update matches one big batch. Count your training steps in optimizer updates, not micro-batches, and step the scheduler with the optimizer.

It saves memory, not time. The docs are clear: "Use gradient accumulation only when a larger batch doesn't fit in memory. It doesn't improve throughput over training with a true large batch."

## On many GPUs, and with Accelerate

With data parallel training, gradients only need to be synchronized when `optimizer.step()` runs, so the other micro-batches can skip the sync with PyTorch's `no_sync`. Hugging Face Accelerate handles that, the loss scaling and the step counting for you: pass `gradient_accumulation_steps` to `Accelerator` and wrap the training step in `with accelerator.accumulate(model):`.

## The token-level trap

In October 2024 Hugging Face published [Fixing Gradient Accumulation](https://huggingface.co/blog/gradient_accumulation) about an issue in the Transformers Trainer. For token-level losses like causal language modeling, "the correct loss should be computed by the total loss across all batches in a gradient accumulation step divided by the total number of all non padding tokens in those batches. This is not the same as the average of the per-batch loss values."

Averaging each micro-batch and then averaging again weights a short micro-batch the same as a long one. The fix is to sum the loss across the micro-batches and divide once by the total count of non-padding tokens.

## Tip

General practice: batch normalization still computes its statistics on each micro-batch, so they do not grow with accumulation. If your model uses batch norm, a small micro-batch can still hurt, even with a large effective batch.

Related: [mixed precision training](https://ai.miladezzat.com/mixed-precision/) and [gradient checkpointing](https://ai.miladezzat.com/gradient-checkpointing/) save memory in other ways.

> Small steps, one big update.

## Sources

- [Hugging Face Transformers docs: Gradient accumulation](https://huggingface.co/docs/transformers/en/grad_accumulation)
- [Hugging Face Accelerate docs: Performing gradient accumulation with Accelerate](https://github.com/huggingface/accelerate/blob/main/docs/source/usage_guides/gradient_accumulation.md)
- [Hugging Face Accelerate docs: Gradient synchronization](https://github.com/huggingface/accelerate/blob/main/docs/source/concept_guides/gradient_synchronization.md)
- [Hugging Face blog: Fixing Gradient Accumulation (October 16, 2024)](https://huggingface.co/blog/gradient_accumulation)
