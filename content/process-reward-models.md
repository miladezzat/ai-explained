---
title: Process reward models: grading every step
slug: process-reward-models
description: How process reward models score each reasoning step instead of only the final answer, what OpenAI's PRM800K showed on MATH, and how Math-Shepherd labels steps automatically.
date: 2026-12-09
series: ai-explained
youtube: Kbpxt6ppH1k
facebook: https://facebook.com/reel/2269294460596653
instagram: https://www.instagram.com/p/DguIz7RIANi/
tags: llm, reasoning, training, evaluation, ai engineering
---
A model can reach the right answer with broken steps, or make one bad step that sinks the whole solution. **How do you catch that?** Process reward models grade the steps, not just the answer.

## Outcome vs process supervision

OpenAI's paper [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050) (Lightman et al., 2023) compares two ways to train a reward model:

- **Outcome supervision**, "which provides feedback for a final result." One score for the whole solution.
- **Process supervision**, "which provides feedback for each intermediate reasoning step." A process reward model (PRM) learns to judge every step.

## PRM800K

Humans rated each step of model-generated solutions to problems from the MATH dataset as positive, neutral or negative (+1, 0 or −1). The released dataset, [PRM800K](https://github.com/openai/prm800k), contains "800,000 step-level correctness labels."

The repository's sample shows why this helps. One solution factors 200,000 as 2⁹ · 5⁴, which is wrong (it is 2⁶ · 5⁵), so its final answer, 320,000, is wrong too; the true answer is 40,000. The PRM gave that solution a score of about 0.01.

## Scoring a solution

The paper defines "the PRM score for a solution to be the probability that every step is correct under the PRM," implemented as "the product of the correctness probabilities for each step." One weak step drags the whole score down.

To use it, you sample many solutions per problem and let the reward model pick the best one (best-of-N). With 1,860 samples per problem on a representative subset of the MATH test set:

| Method | % solved |
|---|---|
| Process reward model | 78.2 |
| Outcome reward model | 72.4 |
| Majority voting | 69.6 |

In the authors' words, "process supervision significantly outperforms outcome supervision." They also found that "active learning significantly improves the efficacy of process supervision": in later rounds, the best PRM so far picked which solutions labelers should score next.

The paper argues process supervision is "more likely to produce interpretable reasoning" and says it "in fact incurs a negative alignment tax." It also cautions: "It is unknown how broadly these results will generalize beyond the domain of math."

## Labels without humans

Human step labels are expensive (general practice). [Math-Shepherd](https://arxiv.org/abs/2312.08935) builds "automatically constructed process-wise supervision data." It defines "the quality of a reasoning step as its potential to deduce the correct answer": a completer finishes the solution several times from that step, and a step counts as good if it can still reach the correct answer.

Math-Shepherd is used both to rerank outputs and to train with "step-by-step Proximal Policy Optimization (PPO)." The authors report that this "significantly improves the accuracy of Mistral-7B (77.9%→84.1% on GSM8K and 28.6%→33.0% on MATH)."

## When to reach for a PRM

PRMs fit tasks where steps can be checked, like math and code. For open-ended tasks, step labels are harder to define, so start with outcome checks and add step checks where you can (general practice).

Check the steps, not just the answer.

## Sources

- Lightman et al., [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050) (OpenAI, arXiv 2305.20050; [ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/aca97732e30bcf1303bc22ac3924fd16-Abstract-Conference.html))
- OpenAI, [PRM800K dataset](https://github.com/openai/prm800k) (GitHub)
- [Math-Shepherd: Verify and Reinforce LLMs Step-by-step without Human Annotations](https://arxiv.org/abs/2312.08935) (arXiv 2312.08935)
