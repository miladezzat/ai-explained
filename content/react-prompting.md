---
title: ReAct prompting: reason, act, observe
slug: react-prompting
description: ReAct prompts a language model to interleave reasoning with actions such as search, so it can ground its thinking in real observations. What the original paper showed, and what the loop costs.
date: 2026-11-29
series: ai-explained
youtube: ya14YTHewFw
facebook: https://facebook.com/reel/4663844960567380
instagram: https://www.instagram.com/p/DgVc3oCDnKQ/
tags: llm, prompt engineering, ai agents, react, tool use
---
Chain-of-thought can reason, but it can't look anything up. **What if the model could think and act?** That is the idea behind ReAct, short for reasoning and acting.

## What ReAct is

The ReAct paper has language models "generate both reasoning traces and task-specific actions in an interleaved manner." The Google Research blog describes the result as "multiple reasoning-action-observation steps." In practice, prompts usually label these steps thought, action and observation, and the loop repeats until the model gives a final answer.

## Why both halves matter

The paper explains the split:

- **Reasoning:** "reasoning traces help the model induce, track, and update action plans as well as handle exceptions."
- **Acting:** "actions allow it to interface with external sources, such as knowledge bases or environments."

In the question-answering experiments, the actions came from "a simple Wikipedia API," such as a search. Because each thought can be checked against a real observation, the paper reports that "ReAct overcomes issues of hallucination and error propagation prevalent in chain-of-thought reasoning."

## What the paper showed

The experiments used a frozen PaLM-540B model prompted with a few examples. On two interactive decision-making benchmarks, ALFWorld and WebShop, ReAct beat imitation and reinforcement learning methods "by an absolute success rate of 34% and 10% respectively," "while being prompted with only one or two in-context examples."

The Google blog adds that "The approach with the best results is a combination of ReAct and CoT," mixing the model's internal knowledge with retrieved facts.

## Readable, and editable

Because the reasoning is written out, people can inspect it. The blog describes "allowing a human inspector to edit ReAct's reasoning traces," for example "by simply replacing a hallucinating sentence with inspector hints." It can still fail: one example trajectory "fails due to a hallucinating reasoning trace."

## From paper to agents

ReAct became the template for tool-using agents. LangChain's 2023 plan-and-execute post notes that until then "all agents in LangChain followed the framework pioneered by the ReAct paper."

## The trade-off

General practice: the ReAct loop calls the model at every step, which is flexible but can be slow and expensive on long tasks. That is why plan-then-execute designs write the whole plan first. ReAct fits best when the next step depends on what the last action returned.

## Trying it

Give the model a short list of tools, one or two worked examples of the thought, action and observation format, and a clear stop condition. Log every thought: when a run goes wrong, the trace shows where.

> Think. Act. Observe.

## Sources

- [arXiv: ReAct, Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [Google Research blog: ReAct, Synergizing Reasoning and Acting in Language Models](https://research.google/blog/react-synergizing-reasoning-and-acting-in-language-models/)
- [LangChain blog: Plan-and-Execute Agents](https://blog.langchain.com/plan-and-execute-agents)
