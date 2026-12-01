---
title: Reflexion agents: how AI agents learn from failure
slug: reflexion-agents
description: Reflexion lets language agents improve between attempts by writing reflections into memory instead of updating weights. How the loop works, the results, and the limits.
date: 2026-12-01
series: ai-explained
youtube: Fi3j2JV9b0E
facebook: https://facebook.com/reel/1699472495067253
instagram: https://www.instagram.com/p/DgZ9gxjGIKt/
tags: ai agents, llm, agentic ai, memory
---
Your agent fails a task, retries, and makes the same mistake again. **What if it wrote itself a note first?** That is the idea behind Reflexion, a 2023 method presented at NeurIPS.

## Words instead of weights

The paper's goal is to "reinforce language agents not by updating weights, but instead through linguistic feedback." After each attempt, the agent reflects on what happened and keeps "their own reflective text in an episodic memory buffer to induce better decision-making in subsequent trials."

## Three parts

Reflexion splits the work across three models:

- **Actor**: does the task, such as writing code or acting in an environment.
- **Evaluator**: scores the attempt, for example pass or fail.
- **Self-Reflection model**: turns that result into a written lesson about what went wrong and what to do next.

## The loop

The actor tries the task, and the evaluator scores it. The self-reflection model writes a short note, which goes into memory. On the next trial, the actor reads its past notes before acting.

Memory is deliberately small. The authors "bound mem by a maximum number of stored experiences (usually set to 1-3) to adhere to max context LLM limitations."

The feedback itself is flexible: it can be of "various types (scalar values or free-form language) and sources (external or internally simulated)." For programming, the agent uses "self-written unit tests" to evaluate its own code and reflect on the failures.

## The results

The headline number: "Reflexion achieves a 91% pass@1 accuracy on the HumanEval coding benchmark, surpassing the previous state-of-the-art GPT-4 that achieves 80%."

It also improved decision-making on AlfWorld "by an absolute 22% in 12 iterative learning steps," and improved performance "on reasoning questions in HotPotQA by 20%."

## Why not just fine-tune?

General practice: fine-tuning needs a training run, data, and a new model version. Reflexion needs none of that. The same model just makes more calls: one to act, one to evaluate, one to reflect. That makes it easy to try, but every extra trial costs tokens and time.

## The limits

The authors are clear that the approach depends on "relying on the power of the LLM's self-evaluation capabilities (or heuristics)" and on "not having a formal guarantee for success." If the model can't tell why it failed, its notes won't help, and a wrong lesson can steer the next attempt the wrong way.

## Using it in your agent

General practice: when a run fails, ask the model for a short lesson about what went wrong and what to do differently. Store a few of the most recent lessons, add them to the next attempt's prompt, and cap the number of retries. Good evaluators, like real tests or validators, make the reflections much more useful.

> Fail. Reflect. Try again.

## Sources

- [Shinn et al., Reflexion: Language Agents with Verbal Reinforcement Learning (arXiv 2303.11366)](https://arxiv.org/abs/2303.11366)
- [NeurIPS 2023 poster page: Reflexion](https://neurips.cc/virtual/2023/poster/70114)
