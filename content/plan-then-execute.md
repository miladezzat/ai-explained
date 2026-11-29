---
title: Plan-then-execute agents: plan first, then act
slug: plan-then-execute
description: Plan-then-execute agents split the work between a planner that writes the whole plan and an executor that runs it. Why that can be faster, cheaper and safer, plus ReWOO and LLMCompiler.
date: 2026-11-29
series: ai-explained
youtube: cd6bodqUjXU
facebook: https://facebook.com/reel/1071608269238639
instagram: https://www.instagram.com/p/DgU0JMOjd37/
tags: ai agents, llm, langchain, agent design, prompt injection
---
Your agent decides every step on the fly. **What if it wrote the whole plan first?** That is the plan-then-execute pattern, which LangChain calls plan-and-execute.

## The ReAct baseline

A ReAct-style agent works in a loop: think, act with a tool, observe the result, and repeat. In general terms, that means the big model is called at every single step, and the agent only ever looks one step ahead. LangChain's 2023 post notes that "all agents in LangChain followed the framework pioneered by the ReAct paper" until plan-and-execute arrived.

## Planner and executor

Plan-and-execute "relies on two things: a planner and an executor." LangChain's 2024 post describes them:

- **Planner:** "prompts an LLM to generate a multi-step plan to complete a large task."
- **Executor(s):** "accept the user query and a step in the plan and invoke 1 or more tools to complete that task."

When execution finishes, "the agent is called again with a re-planning prompt, letting it decide whether to finish with a response or whether to generate a follow-up plan." The design was "heavily inspired by BabyAGI and the recent Plan-and-Solve paper."

## Why bother

LangChain lists three advantages over ReAct:

1. **Speed.** "Each sub-task can be performed without an additional LLM call (or with a call to a lighter-weight LLM)."
2. **Cost.** "If LLM calls are used for sub-tasks, they typically can be made to smaller, domain-specific models."
3. **Quality.** They "can perform better overall (in terms of task completions rate and quality) by forcing the planner to explicitly "think through" all the steps required."

## ReWOO and LLMCompiler

Two refinements push the idea further. In **ReWOO**, the plan supports variable assignment, so a later step can reference an earlier result such as `#E2`. It "still relies on sequential task execution, however."

**LLMCompiler** is "designed to further increase the speed of task execution." Its planner "streams a DAG of tasks. Each task contains a tool, arguments, and list of dependencies," and a task fetching unit "schedules tasks once their dependencies are met." Independent tasks can therefore run in parallel; LangChain notes that "the paper claims 3.6x" speedup.

## A security bonus

Planning first also helps against prompt injection. The paper *Design Patterns for Securing LLM Agents against Prompt Injections* proposes "principled design patterns for building AI agents with provable resistance to prompt injection," and plan-then-execute is one of them. As Simon Willison summarizes it, "The idea here is to plan the tool calls in advance before any chance of exposure to untrusted content."

His example: "send today's schedule to my boss John Doe" becomes a `calendar.read()` call followed by an `email.write(...)`. A poisoned calendar entry "might be able to corrupt the body of the email that is sent, but it won't be able to change the recipient of that email." The plan limits which actions happen; it does not make tool output trustworthy.

## Trying it

General practice: plan-then-execute fits tasks whose steps you can mostly know up front, such as research, reports or multi-tool workflows. Keep a replan step for surprises, use smaller models for simple steps, and log the plan so you can see where a run went wrong.

> Plan first. Then execute.

## Sources

- [LangChain blog: Plan-and-Execute Agents (2024)](https://blog.langchain.com/planning-agents)
- [LangChain blog: Plan-and-Execute Agents (2023)](https://blog.langchain.com/plan-and-execute-agents)
- [arXiv: Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837)
- [Simon Willison: Design Patterns for Securing LLM Agents against Prompt Injections](https://simonwillison.net/2025/Jun/13/prompt-injection-design-patterns/)
