---
title: Trajectory evals for agents: grade the path
slug: trajectory-evals
description: Trajectory evals check the steps and tool calls an AI agent took, not just its final answer. The main match metrics, precision and recall, and when to use an LLM judge instead.
date: 2026-11-30
series: ai-explained
youtube: qengwjG9UYI
facebook: https://facebook.com/reel/1708614670840569
instagram: https://www.instagram.com/p/DgW9aXFHPP-/
tags: ai agents, evals, llm, tool use, testing
---
Your agent gave the right answer. **But did it get there the right way?** An agent can reach a correct answer by luck, with wasted steps, or after calling a tool it should never have touched. Trajectory evals catch that.

## Why the final answer isn't enough

Google's announcement of agent evaluation in Vertex AI puts it simply: "It's not enough to simply check the outputs; we need to understand the "why" behind an agent's actions." It splits agent metrics into two groups: "final response and trajectory evaluation." Trajectory evaluation, it says, is "crucial for understanding your agent's reasoning, identifying potential errors or inefficiencies."

## What a trajectory is

LangSmith's docs define it as "the exact sequence of messages, including tool calls." A trajectory eval compares that path with a reference trajectory: the steps you expect for a given task.

## Match metrics

The Google post describes several ways to score the comparison:

- **Exact match:** the trajectory "perfectly mirrors the ideal solution."
- **In-order match:** it "needs to include all the necessary actions in the correct order, but it might also include extra, unnecessary steps."
- **Any-order match:** it "includes all the necessary actions, regardless of their order."
- **Precision:** "the proportion of actions in the predicted trajectory that are also present in the reference trajectory."
- **Recall:** "the proportion of actions in the reference trajectory that are also present in the predicted trajectory."
- **Single-tool use:** "checks for the presence of a specific action."

LangChain's open-source `agentevals` package offers a similar set of match modes:

- `strict`: "Exact match of messages and tool calls in the same order"
- `unordered`: "Same tool calls allowed in any order"
- `subset`: "Agent calls only tools from reference (no extras)"
- `superset`: "Agent calls at least the reference tools (extras allowed)"

Arguments count too: "By default, only tool calls with the same arguments to the same tool are considered equal," with options to loosen that per tool.

## LLM-as-judge for trajectories

Some tasks have many valid paths. There, an LLM judge "reviews the agent's decisions against a prompt rubric (which can include a reference trajectory)" and "can assess nuanced aspects like efficiency and appropriateness."

## Match or judge?

LangSmith's docs lay out the trade-off. Matching is "deterministic, fast, and cost-effective since it doesn't require additional LLM calls," and "Ideal for testing well-defined workflows where you know the expected behavior." A judge handles cases "without strict tool call or ordering requirements," but "requires an LLM call and is less deterministic."

## Getting started

General practice: write a handful of golden trajectories for your most important tasks, such as "look up the order, then issue the refund, then close the ticket." Run them on every prompt, model or tool change, use strict or in-order matching where the path matters, and add a judge where it doesn't.

> Grade the path, not just the answer.

## Sources

- [Google Cloud blog: Introducing agent evaluation in Vertex AI Gen AI evaluation service](https://cloud.google.com/blog/products/ai-machine-learning/introducing-agent-evaluation-in-vertex-ai-gen-ai-evaluation-service)
- [LangSmith docs: Trajectory evaluations](https://docs.langchain.com/langsmith/trajectory-evals)
