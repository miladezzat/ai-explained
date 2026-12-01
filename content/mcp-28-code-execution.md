---
title: Too many MCP tools? Context bloat and code execution
slug: mcp-28-code-execution
description: Why MCP tool definitions and tool results bloat an agent's context, and how presenting MCP servers as code APIs cut one example from 150,000 tokens to 2,000.
date: 2026-12-01
series: mcp-a-to-z
episode: 28
youtube: 2VZ5UfHRjYo
facebook: https://facebook.com/reel/1820935332512042
instagram: https://www.instagram.com/p/DgaSe8NpRMS/
tags: mcp, model context protocol, ai agents, context window, code execution
---
Connect five MCP servers, and your agent pays tokens before your question. **Then every tool result passes through it too.** Last episode was about a few big tools or many small ones. This one is about what happens when you simply have too many.

## Two problems

Anthropic's engineering post on code execution with MCP names two problems as MCP use grows:

1. "Tool definitions overload the context window"
2. "Intermediate tool results consume additional tokens"

The first one has a known fix: tool search, which we covered in an earlier reel. The agent loads only the tool definitions a task needs.

## The sneaky one: results flow through twice

The second problem is easy to miss. Say the agent copies a meeting transcript from Google Drive into Salesforce. With normal tool calls, the transcript comes back from the Drive tool into the model's context, and then the model writes it out again as the input to the Salesforce tool. The whole document flows through the model twice. Anthropic's estimate: "For a 2-hour sales meeting, that could mean processing an additional 50,000 tokens."

## The fix: MCP servers as code APIs

The idea is to "present MCP servers as code APIs rather than direct tool calls." Each tool becomes a small file in a tree, like `servers/google-drive/getDocument.ts`. "The agent discovers tools by exploring the filesystem," reading only the definitions it needs, then writes code that calls them.

In Anthropic's example, "This reduces the token usage from 150,000 tokens to 2,000 tokens—a time and cost saving of 98.7%."

## What code buys you

- **Filtering.** Code can process data before the model sees it. Fetch a 10,000-row sheet, keep what matters: "The agent sees five rows instead of 10,000."
- **Control flow.** "Loops, conditionals, and error handling can be done with familiar code patterns," instead of a long chain of tool calls.
- **Privacy.** "intermediate results stay in the execution environment by default," and "The MCP client intercepts the data and tokenizes PII before it reaches the model."

## Cloudflare's Code Mode

Cloudflare reached a similar conclusion with Code Mode: "Convert the MCP tools into a TypeScript API, and then ask an LLM to write code that calls that API." In a later post, they applied it to their own platform: "The Cloudflare API has over 2,500 endpoints," and "we collapsed all of it into two tools and roughly 1,000 tokens of context."

## The catch

Code execution isn't free. "Running agent-generated code requires a secure execution environment with appropriate sandboxing, resource limits, and monitoring." That's real infrastructure to build and operate, so it pays off most when an agent uses many tools or moves large amounts of data between them.

**Next episode:** cacheable lists, with `ttlMs`, `cacheScope` and stable ordering.

> Load less. Let code do the work.

## Sources

- [Anthropic engineering: Code execution with MCP: Building more efficient agents](https://www.anthropic.com/engineering/code-execution-with-mcp)
- [Cloudflare: Code Mode: the better way to use MCP](https://blog.cloudflare.com/code-mode/)
- [Cloudflare: Code Mode: give agents an entire API in 1,000 tokens](https://blog.cloudflare.com/code-mode-mcp/)
