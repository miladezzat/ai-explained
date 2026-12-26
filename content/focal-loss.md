---
title: "Focal loss: how to stop easy examples from drowning out hard ones"
slug: focal-loss
description: Why class imbalance hurts dense detectors, how focal loss reshapes cross entropy with gamma and alpha, RetinaNet's results, and torchvision's sigmoid_focal_loss.
date: 2026-12-26
series: ai-explained
youtube: BFm59KLfTDo
facebook: https://facebook.com/reel/2398551110911964
instagram: https://www.instagram.com/p/DhZ6jBOIBja/
tags: focal loss, class imbalance, retinanet, object detection, pytorch, ai explained
---
Most training examples are easy, and they drown out the hard ones. **Focal loss fixes that.**

## The imbalance problem

A one-stage object detector scores a dense grid of candidate boxes. [Focal Loss for Dense Object Detection](https://arxiv.org/abs/1708.02002) (Lin, Goyal, Girshick, He and Dollár, [ICCV 2017](https://openaccess.thecvf.com/content_iccv_2017/html/Lin_Focal_Loss_for_ICCV_2017_paper.html)) describes "enumerating ∼100k locations" per image, and almost all of them are background. Each easy negative adds only a small loss, but together they swamp the few real objects. The paper names "the extreme foreground-background class imbalance encountered during training of dense detectors" as "the central cause" of one-stage detectors trailing two-stage ones.

## Reshaping cross entropy

Start from [cross-entropy loss](https://ai.miladezzat.com/cross-entropy/), written with `p_t`, the probability the model gives the correct class: `CE = −log(p_t)`. Focal loss adds a modulating factor:

`FL(p_t) = −(1 − p_t)^γ · log(p_t)`

- "When γ=0, FL is equivalent to CE."
- As γ grows, examples the model already gets right fade out.
- With γ = 2, "an example classified with p_t=0.9 would have 100× lower loss compared with CE and with p_t≈0.968 it would have 1000× lower loss."

The result "focuses training on a sparse set of hard examples and prevents the vast number of easy negatives from overwhelming the detector."

## Alpha and the prior

The version used in experiments adds a class weight: `FL = −α_t (1 − p_t)^γ log(p_t)`. The paper reports that "for γ=2, α=0.25 works best". It also changes the initialization so the model starts with a low probability, "e.g. 0.01", for the rare class: "We found this to improve training stability."

## RetinaNet's results

The authors built RetinaNet to test the loss. It could "match the speed of previous one-stage detectors while surpassing the accuracy of all existing state-of-the-art two-stage detectors," with "a COCO test-dev AP of 39.1 while running at 5 fps."

## In torchvision

```python
from torchvision.ops import sigmoid_focal_loss

loss = sigmoid_focal_loss(logits, targets, alpha=0.25, gamma=2, reduction="mean")
```

Two gotchas from the [source](https://github.com/pytorch/vision/blob/main/torchvision/ops/focal_loss.py): it takes raw logits (it calls `binary_cross_entropy_with_logits` inside), and `reduction` defaults to `"none"`, so you get one loss per element unless you ask for `"mean"` or `"sum"`.

## Tip

General practice: try focal loss when one class dominates, such as rare-event classification or segmentation with a mostly empty background, and tune γ before reaching for resampling. It changes the loss, not the data, much like [label smoothing](https://ai.miladezzat.com/label-smoothing/) is a change to the training targets rather than the dataset.

> Let the easy examples go, and learn from the hard ones.

## Sources

- [Lin et al.: Focal Loss for Dense Object Detection (arXiv 1708.02002)](https://arxiv.org/abs/1708.02002)
- [Lin et al.: Focal Loss for Dense Object Detection (ICCV 2017, CVF open access)](https://openaccess.thecvf.com/content_iccv_2017/html/Lin_Focal_Loss_for_ICCV_2017_paper.html)
- [torchvision source: focal_loss.py](https://github.com/pytorch/vision/blob/main/torchvision/ops/focal_loss.py)
