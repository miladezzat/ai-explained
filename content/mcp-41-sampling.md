---
title: "MCP sampling: letting a server borrow the client's model"
slug: mcp-41-sampling
description: How MCP sampling lets a server ask the client's LLM for a completion, the human-in-the-loop and model-preference rules, tool loops, and why it is now deprecated.
date: 2026-12-14
series: mcp-a-to-z
episode: 41
youtube: 1JApK3VlnVQ
facebook: https://facebook.com/reel/1195156232875397
instagram: https://www.instagram.com/p/Dg7wTcRmt9J/
tags: mcp, model context protocol, ai agents, sampling, llm
---
Your MCP server needs an LLM, but has no API key. **Sampling lets it borrow the client's model.** Last episode covered multi round-trip requests; sampling is one of the requests they carry.

## First, it's deprecated

The [specification](https://modelcontextprotocol.io/specification/2026-07-28/client/sampling) opens with a warning: "The Sampling feature is deprecated as of protocol version `2026-07-28`" (SEP-2577). It "remains in the specification for at least twelve months" before it can be removed, so you'll still meet it in existing servers. But "New implementations **SHOULD NOT** adopt it; existing implementations **SHOULD** migrate to integrating directly with LLM provider APIs."

## What sampling does

Sampling is "a standardized way for servers to request LLM sampling ('completions' or 'generations') from language models via clients." The client keeps "control over model access, selection, and permissions," and the server needs "no server API keys."

## The request and the reply

The server sends a `sampling/createMessage` request inside an `InputRequiredResult`, using the [round-trip pattern](https://ai.miladezzat.com/mcp-40-round-trips/) from last episode. It carries `messages`, a required `maxTokens`, and optionally a `systemPrompt`, `temperature`, `stopSequences` and `modelPreferences`.

The client answers, in `inputResponses` on the retry, with the model's message: `role`, `content`, the `model` that produced it, and a `stopReason` such as `"endTurn"`, `"maxTokens"` or `"toolUse"`.

## A human in the loop

"For trust & safety and security, there **SHOULD** always be a human in the loop with the ability to deny sampling requests." Applications should let users "view and edit prompts before sending" and "present generated responses for review before delivery."

## Choosing a model

A server can't demand an exact model, because the client may use a different provider. Instead it sets three "normalized priority values (0-1)": `costPriority`, `speedPriority` and `intelligencePriority`. It can add `hints` like `{ "name": "claude" }`. "Hints are treated as substrings that can match model names flexibly," and "clients make final model selection."

The client "**MUST** respect the `maxTokens` parameter," but may modify or ignore the system prompt, temperature, stop sequences and metadata.

## Sampling with tools

A server can include `tools` and an optional `toolChoice`, but only if the client declares the `sampling.tools` capability. When the model replies with `stopReason: "toolUse"`, the server runs the tools and sends a new request with the tool results, and the loop continues until the model finishes. Every tool use must be answered by a matching tool result.

## Safety

The spec's security list includes: clients "**SHOULD** implement rate limiting," and "Both parties **SHOULD** implement iteration limits for tool loops."

## Tip

General practice: if you're writing a new server that needs a model, give it its own provider credentials with a clear budget, and keep user-facing approval in your own UI.

**Next episode:** Roots, telling servers which folders they may use.

> Borrow the model, but keep a human in the loop.

## Sources

- [MCP specification 2026-07-28: Sampling](https://modelcontextprotocol.io/specification/2026-07-28/client/sampling)
- [MCP specification 2026-07-28: Deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated)
