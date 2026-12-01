---
title: Chain-of-verification: make the model check itself
slug: chain-of-verification
description: Chain-of-verification cuts LLM hallucinations by drafting an answer, asking verification questions, answering them independently, and revising. How it works and what it costs.
date: 2026-12-01
series: ai-explained
youtube: KobxEgLr7oY
facebook: https://facebook.com/reel/1725977475618410
instagram: https://www.instagram.com/p/DgZiR8jDLz6/
tags: llm, hallucinations, prompt engineering, fact checking
---
Ask a model for politicians born in New York City, and it might list Hillary Clinton. **She was born in Chicago.** Chain-of-verification (CoVe) is a prompting method designed to catch exactly this kind of confident mistake.

## The method

CoVe comes from a 2023 paper by researchers at Meta AI and ETH Zurich, "Chain-of-Verification Reduces Hallucination in Large Language Models." The model checks its own draft before it answers, in four steps:

1. **Generate Baseline Response.** Draft an answer the usual way.
2. **Plan Verifications.** Write questions that would fact-check the draft, like "Where was Hillary Clinton born?"
3. **Execute Verifications.** Answer each question.
4. **Generate Final Verified Response.** Compare the answers with the draft and write a corrected answer.

The paper's own example asks to "Name some politicians who were born in NY, New York." The verification step answers that "Hillary Clinton was born in Chicago, Illinois," so she is dropped from the final list.

## Why the checks must be independent

The key detail is in step 3. CoVe "answers those questions independently so the answers are not biased by other responses." The authors explain why: "models that attend to existing hallucinations in the context from their own generations tend to repeat the hallucinations."

That is why the variants matter:

- **Joint**: plan and answer the questions in one prompt, so the draft can leak into the answers.
- **Factored**: "answer all questions independently as separate prompts," without the original draft in context.
- **Factor + revise**: adds an explicit cross-check step before the final answer.

## The results

The paper used Llama 65B. On a Wikidata list task, CoVe "more than doubles the precision" over the few-shot baseline, "from 0.17 to 0.36." On longform biographies, "FACTSCORE increases 28% (55.9 → 71.4)," which "lifts its performance above both ChatGPT and PerplexityAI" on that benchmark.

The style of question matters too: "Open verification questions outperform yes/no-based questions." With yes/no questions, "the model tends to agree with facts in a yes/no question format whether they are right or wrong."

## The catch

CoVe reduces hallucinations, but "it does not remove them completely." It also comes with "increased computational expense due to generating more tokens," and the factored version needs many more prompts.

## Using it in your app

General practice: use CoVe for fact-heavy answers where a wrong detail is costly, such as lists, biographies, or summaries of records. Run the verification questions in fresh prompts that don't include the draft, use open questions instead of yes/no, and measure the extra latency and tokens against the accuracy you gain.

> Ask the questions. Check before you answer.

## Sources

- [Dhuliawala et al., Chain-of-Verification Reduces Hallucination in Large Language Models (arXiv 2309.11495)](https://arxiv.org/abs/2309.11495)
