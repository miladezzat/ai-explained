---
title: Vision-language-action models: when an LLM drives a robot
slug: vla-models
description: Vision-language-action models like RT-2, OpenVLA and pi zero turn a camera image and an instruction into robot actions. How they work, what they can do, and their limits.
date: 2026-12-03
series: ai-explained
youtube: V_h05_LulRE
facebook: https://facebook.com/reel/1398197698872237
instagram: https://www.instagram.com/p/DgesjVWn2ky/
tags: robotics, vla, llm, machine learning, ai
---
Ask a chatbot to grab a rock, and it writes a paragraph. **A VLA model moves the robot arm.** VLA stands for vision, language, action: the model sees a camera image, reads an instruction, and outputs robot actions.

## RT-2: actions as tokens

Google DeepMind introduced the term in 2023 with RT-2: "We refer to such category of models as vision-language-action models (VLA)." RT-2 started from vision-language models already trained on web data, and taught them to act.

The trick is simple: "we express the actions as text tokens." Each continuous motion value is "discretized into 256 bins uniformly", so a motion becomes something like a word from a small vocabulary. A whole action is "8 integer numbers": how the arm's end effector moves and rotates, how open the gripper is, and a command to stop.

RT-2 was co-fine-tuned on robot data and web vision-language data together, so it keeps what it learned about the world. The biggest version was "built from 5B and 55B PaLI-X" models.

## What it could do

On new objects, backgrounds and environments, the paper reports a "∼2x improvement over the next two baselines, RT-1 and MOO." It also showed skills it never saw in robot data. Asked for something to use "as an improvised hammer", it picked up a rock.

The catch was speed. The 55B model "can run at a frequency of 1-3 Hz", and it ran from "a multi-TPU cloud service" queried over the network.

## OpenVLA: open source

In 2024, OpenVLA brought the idea to open source: "a 7B-parameter open-source VLA", "trained on 970k robot episodes from the Open X-Embodiment dataset." It builds on Llama 2 with DINOv2 and SigLIP vision features.

The results were strong for its size: it outperformed "RT-2-X (55B) by 16.5% in absolute task success rate across 29 tasks", "with 7x fewer parameters." It "can be fine-tuned on consumer GPUs via modern low-rank adaptation methods" like LoRA, and runs at "approximately 6Hz on one NVIDIA RTX 4090 GPU."

## Beyond tokens

Not every VLA writes actions as tokens. According to Wikipedia, Physical Intelligence's π0 "introduced flow-matching model to generate high-frequency continuous actions, up to 50 Hz." Robots like Figure's Helix and NVIDIA's GR00T N1 use a dual-system design: a slower model handles the image and the instruction, and a faster one turns that into motion.

## The limits

VLAs borrow knowledge from the web, but not new physical skills. The RT-2 authors note that "the robot does not acquire any ability to perform new motions": it learns new ways to use the motions in its robot data, not new movements. Speed and reliability are still open problems (general observation, not a quote from these sources), which is why newer designs split fast control from slow reasoning.

> See it. Read it. Do it.

## Sources

- [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control (arXiv 2307.15818)](https://arxiv.org/abs/2307.15818)
- [OpenVLA: An Open-Source Vision-Language-Action Model (arXiv 2406.09246)](https://arxiv.org/abs/2406.09246)
- [Wikipedia: Vision-language-action model](https://en.wikipedia.org/wiki/Vision-language-action_model)
