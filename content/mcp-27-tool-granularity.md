---
title: MCP tool design: a few big tools or many small ones?
slug: mcp-27-tool-granularity
description: Why wrapping every API endpoint as an MCP tool backfires, and how to design fewer, task-shaped tools with clear purposes, namespaces and concise responses.
date: 2026-11-30
series: mcp-a-to-z
episode: 27
youtube: -UTDFZVu-ts
facebook: https://facebook.com/reel/1143328951614710
instagram: https://www.instagram.com/p/DgXtX41muXH/
tags: mcp, model context protocol, tools, ai agents, tool design
---
Your API has forty endpoints. **Should your MCP server have forty tools?** Last episode covered icons and display metadata. Today: how big each tool should be.

## More tools, worse agents

Anthropic's engineering guide on writing tools for agents is direct: "More tools don't always lead to better outcomes." It names a common pattern: "A common error we've observed is tools that merely wrap existing software functionality or API endpoints—whether or not the tools are appropriate for agents." And it warns that "Too many tools or overlapping tools can also distract agents from pursuing efficient strategies."

## Why: context is scarce

The reason is context. "LLM agents have limited "context"... whereas computer memory is cheap and abundant." A program can list every contact and loop over them; an agent pays for every row in its context window. So the guide suggests "a `search_contacts` or `message_contact` tool instead of a `list_contacts` tool."

## Build tools around tasks

The guide's examples all replace several endpoint-shaped tools with one task-shaped tool:

- Instead of `list_users`, `list_events` and `create_event`, "consider implementing a `schedule_event` tool which finds availability and schedules an event."
- Instead of `read_logs`, a `search_logs` tool "which only returns relevant log lines and some surrounding context."
- Instead of `get_customer_by_id`, `list_transactions` and `list_notes`, a `get_customer_context` tool that compiles a customer's recent and relevant information at once.

In short, tools can "handle frequently chained, multi-step tasks in a single tool call," which also means fewer tool definitions loaded into the agent's context.

## Clear purpose, clear names

"Make sure each tool you build has a clear, distinct purpose." When tools overlap or are vague, "agents can get confused about which ones to use."

Names help too. Namespacing by service, such as `asana_search` and `jira_search`, "can help agents select the right tools at the right time." Even prefix versus suffix naming had "non-trivial effects on our tool-use evaluations," so the guide recommends choosing "according to your own evaluations."

## Control response size

A simple `response_format` parameter lets the agent ask for "concise" or "detailed" output. In the guide's example, the concise version used about a third of the tokens.

## Measure, then refine

Build a prototype, then run evaluations. The guide's signals: "Lots of redundant tool calls might suggest some rightsizing of pagination or token limit parameters is warranted; lots of tool errors for invalid parameters might suggest tools could use clearer descriptions."

**Next episode:** too many tools, context bloat, and tool search.

> Fewer tools. Smarter tools.

## Sources

- [Anthropic engineering: Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
