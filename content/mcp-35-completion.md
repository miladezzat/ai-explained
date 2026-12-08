---
title: MCP prompt arguments and autocomplete
slug: mcp-35-completion
description: How MCP prompt arguments work, and how completion/complete lets a server suggest valid values as the user types, with context, limits, the Python SDK handler and security rules.
date: 2026-12-08
series: mcp-a-to-z
episode: 35
youtube: W0P9dVSaRX8
facebook: https://facebook.com/reel/2366988327396257
instagram: https://www.instagram.com/p/DgsTw-km53Q/
tags: mcp, model context protocol, ai agents, prompts, developer experience
---
Start typing a prompt argument, **and the server suggests the rest.** Last episode covered prompts. This one is about the arguments that customize them, and the MCP completion API that autocompletes them.

## Prompt arguments

A prompt can declare `arguments`, each with a `name`, a `description` and a `required` flag. The client fills them in and sends them with `prompts/get`. The prompts page of the spec points straight at the next step: "Arguments may be auto-completed through the completion API."

That matters because a free-text box makes users guess which values the server accepts.

## Completion, like an IDE

The spec describes completion as "a standardized way for servers to offer autocompletion suggestions for the arguments of prompts and resource templates," designed for experiences "similar to IDE code completion." Clients are free to show it however they like, such as a dropdown as the user types.

Servers that support it **MUST** declare the `completions` capability:

```json
{ "capabilities": { "completions": {} } }
```

## The request

As the user types, the client sends `completion/complete` with a reference and the argument so far. There are two reference types: `ref/prompt`, which names a prompt, and `ref/resource`, which points at a URI or URI template.

In the spec's example, the `code_review` prompt has a `language` argument. The user has typed `py`, and the server returns `python`, `pytorch` and `pyside`, with `total: 10` and `hasMore: true`.

Results are capped at a maximum of 100 values per response, "ranked by relevance," with an optional `total` and an optional `hasMore` flag.

## Context for multiple arguments

When a prompt has several arguments, "clients should include previous completions in the `context.arguments` object." In the spec's second example, `language: python` is already set, so completing `framework` from `fla` returns just `flask`.

## In the Python SDK

The MCP Python SDK uses one handler per server, decorated with `@mcp.completion()`. It receives the `ref`, the `argument` and the `context`, and returns a `Completion(values=[...])` or `None`. Two details from its docs are worth knowing:

- "The SDK does **not** filter for you." Matching the typed prefix, for example with `startswith`, is your job.
- Returning `None` gives the client an empty list: "`None` means *no suggestions*, never an error. A UI falls back to a plain text box."

You also don't list the capability by hand: "Registering the handler is the declaration."

## Clients and security

Clients **SHOULD** debounce rapid completion requests and cache results where appropriate. Servers **SHOULD** rank by relevance and rate limit, and for security, implementations **MUST** validate all completion inputs, implement rate limiting, control access to sensitive suggestions, and prevent completion-based information disclosure. If a suggestion list would reveal data the user cannot otherwise see, filter it by the user's permissions first (general practice).

**Next episode:** resource or tool? How to choose.

> Suggest values. Do not make users guess.

## Sources

- [MCP specification 2026-07-28: Server, Utilities, Completion](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/completion)
- [MCP specification 2026-07-28: Server, Prompts](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts)
- [MCP Python SDK: Completions](https://py.sdk.modelcontextprotocol.io/servers/completions/)
