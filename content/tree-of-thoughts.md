---
title: Tree of thoughts: how LLMs search instead of guessing
slug: tree-of-thoughts
description: Tree of thoughts turns LLM reasoning into a search: branch into candidate steps, judge each state, and backtrack. How it works, the Game of 24 results, and the cost.
date: 2026-12-01
series: ai-explained
youtube: qeLJ4P0RrTg
facebook: https://facebook.com/reel/1662829205635256
instagram: https://www.instagram.com/p/Dgamk5Hmm7E/
tags: llm, reasoning, prompt engineering, chain of thought
---
Use 4, 9, 10 and 13 to make 24. **GPT-4 with chain of thought solved just 4% of these puzzles.** Tree of thoughts got that to 74%, by letting the model search instead of guess.

## The problem with left to right

A language model normally writes its answer one token at a time. The Tree of Thoughts paper describes models as "still confined to token-level, left-to-right decision-making processes during inference." If an early step is wrong, there's no going back.

## The idea

Tree of thoughts (ToT) comes from a 2023 paper by researchers at Princeton University and Google DeepMind, presented as an oral at NeurIPS 2023. It "generalizes over the popular “Chain of Thought” approach" and "enables exploration over coherent units of text (thoughts)." The model ends up "considering multiple different reasoning paths and self-evaluating choices," and "looking ahead or backtracking when necessary."

A thought is a coherent chunk of text that moves the problem forward, like one equation step in a math puzzle or a plan for a piece of writing.

## The four parts

The paper breaks the method into four questions:

1. **Thought decomposition**: how big is one step?
2. **Thought generator**: propose several candidate thoughts from the current state. That's the branching.
3. **State evaluator**: have the model judge each state. In the Game of 24, it rates each one "sure/maybe/impossible" to reach 24. Another option is to "Vote across states."
4. **Search algorithm**: walk the tree with "breadth-first search (BFS) or depth-first search (DFS)," dropping dead ends and backtracking.

## The results

The headline: "while GPT-4 with chain-of-thought prompting only solved 4% of tasks, our method achieved a success rate of 74%." More sampling alone didn't close the gap. In the paper's table, 100 chain-of-thought samples with majority voting reached 9%.

On mini crosswords, ToT reached "a word-level success rate of 60%," compared with 15.6% for chain of thought. For creative writing, GPT-4 and human judges both rated ToT passages as more coherent.

## System 1 and System 2

The paper borrows from dual-process theory: "a fast, automatic, unconscious mode (“System 1”) and a slow, deliberate, conscious mode (“System 2”)." It also draws on the problem-solving research of "Newell, Shaw, and Simon starting in the 1950s," which treated problem solving as search through a tree.

## The catch

General practice: every branch and every evaluation is another model call, so a tree search costs far more tokens and time than a single answer. It's worth it when the problem rewards exploration, and wasteful when one pass is already good enough.

## When to use it

Use tree-style search for puzzles, planning and search problems, where a wrong early step ruins everything that follows. Start with a small branching factor, add a cheap evaluator, and measure accuracy against cost before rolling it out.

> Branch. Judge. Backtrack.

## Sources

- [Yao et al., Tree of Thoughts: Deliberate Problem Solving with Large Language Models (arXiv 2305.10601)](https://arxiv.org/abs/2305.10601)
- [NeurIPS 2023 oral page: Tree of Thoughts](https://neurips.cc/virtual/2023/oral/73874)
