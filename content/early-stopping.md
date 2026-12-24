---
title: "Early stopping: when to quit training before your model gets worse"
slug: early-stopping
description: How early stopping works, Prechelt's stopping criteria and their trade-off, and the patience, restore_best_weights and checkpoint settings that decide which model you actually keep.
date: 2026-12-24
series: ai-explained
youtube: i-vuVTtNAPM
facebook: https://facebook.com/reel/1693283295620021
instagram: https://www.instagram.com/p/DhV1Vi5j4ms/
tags: early stopping, overfitting, validation, keras, deep learning, ai explained
---
Train longer, and your model can get worse. **Early stopping knows when to quit.**

## Two curves

As training goes on, training loss usually keeps falling. Validation error falls too, at first, but eventually it starts to rise: the model is fitting quirks of the training set instead of patterns that generalize (general intuition). Early stopping watches the validation curve and stops near its low point. It sits in the same toolbox as [dropout](https://ai.miladezzat.com/dropout/) and [weight decay](https://ai.miladezzat.com/adamw/).

## The classic recipe

Lutz Prechelt's chapter [Early Stopping, But When?](https://publikationen.bibliothek.kit.edu/7498/1832) in *Neural Networks: Tricks of the Trade* ([Springer](https://link.springer.com/chapter/10.1007/978-3-642-35289-8_5), 1998) spells out the basic method:

1. Split off a validation set and train only on the rest.
2. Check the validation error periodically.
3. "Stop training as soon as the error on the validation set is higher than it was the last time it was checked."
4. "Use the weights the network had in that previous step as the result of the training run."

## Reality is bumpy

The catch: "Real validation error curves almost always have more than one local minimum." Stop at the first rise and you may quit too early. Prechelt compared three classes of criteria:

- **GL:** stop as soon as the generalization loss exceeds a threshold.
- **PQ:** use the quotient of generalization loss and training progress.
- **UP:** stop when the error has increased in several successive strips of epochs.

His result is a clean trade-off: "slower stopping criteria allow for small improvements in generalization (here: about 4% on average), but cost much more training time (here: about factor 4 longer on average)."

## Patience in practice

Today the knob is usually called patience: how many checks without improvement you wait. In [Keras EarlyStopping](https://keras.io/api/callbacks/early_stopping):

```python
keras.callbacks.EarlyStopping(
    monitor="val_loss",         # default
    patience=0, min_delta=0,    # defaults
    restore_best_weights=False, # default: keeps the LAST weights
    start_from_epoch=0,         # warm-up epochs before checking
)
```

The surprise is `restore_best_weights`: "If False, the model weights obtained at the last step of training are used", which are the weights from `patience` epochs past the best one. Set it to `True` if you want the best.

The [Hugging Face EarlyStoppingCallback](https://github.com/huggingface/transformers/blob/main/src/transformers/trainer_callback.py) counts evaluation calls, not epochs, and "depends on TrainingArguments argument load_best_model_at_end".

In a custom loop (general practice), save a checkpoint whenever validation improves and reload the best one when you stop.

## Tip

General practice: never pick the stopping point with the test set. Early stopping uses validation data to make a decision, so the test set has to stay untouched for your final, honest score. And watch for curves that dip again later, as in [double descent](https://ai.miladezzat.com/double-descent/).

> Stop at the best point, not the last one.

## Sources

- [Prechelt: Early Stopping - But When? (KIT copy)](https://publikationen.bibliothek.kit.edu/7498/1832)
- [Prechelt: Early Stopping - But When? (Springer, Neural Networks: Tricks of the Trade)](https://link.springer.com/chapter/10.1007/978-3-642-35289-8_5)
- [Keras docs: EarlyStopping](https://keras.io/api/callbacks/early_stopping)
- [Hugging Face transformers: trainer_callback.py](https://github.com/huggingface/transformers/blob/main/src/transformers/trainer_callback.py)
