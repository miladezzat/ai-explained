---
title: Prompts in MCP: reusable templates and slash commands
slug: mcp-34-prompts
description: How MCP prompts let servers offer reusable, user-picked prompt templates, how clients list and render them with prompts/list and prompts/get, and how to keep them safe.
date: 2026-12-07
series: mcp-a-to-z
episode: 34
youtube: lGAWJApjh5g
facebook: https://facebook.com/reel/1008126645215002
instagram: https://www.instagram.com/p/DgpvYcInYoG/
tags: mcp, model context protocol, ai agents, prompts, security
---
Type `/review` in your AI client, **and a server fills in a ready-made prompt.** Last episode covered resource subscriptions. This one is about the third server feature in MCP: prompts.

## What a prompt is

The spec describes prompts as "a standardized way for servers to expose prompt templates to clients." They "allow servers to provide structured messages and instructions for interacting with language models."

The key word is **user-controlled**. Prompts are exposed "with the intention of the user being able to explicitly select them for use," typically "through user-initiated commands in the user interface," for example as slash commands. The spec is careful about what that means: "This refers to who decides when the prompt is used, not who authors its content. Prompt content is defined by the server."

The [Python SDK docs](https://py.sdk.modelcontextprotocol.io/servers/prompts/) put the contrast with tools in one line: "Tools are for the model." A prompt is the opposite: the person picks it.

## Listing and getting prompts

A server that supports prompts "**MUST** declare the `prompts` capability," optionally with `listChanged` so clients can hear when the list changes. Clients discover prompts with `prompts/list`, which "supports pagination and caching." Each prompt has a `name`, plus an optional `title`, `description`, `icons` and `arguments`.

To use one, the client sends `prompts/get` with the prompt's name and its arguments, for example `code_review` with a `code` argument. The server returns a list of messages, ready to drop into the conversation.

## What's inside the messages

Each message has a `role`, either `user` or `assistant`, so a prompt can seed a whole conversation rather than a single question. The SDK docs point out that pre-filling an assistant turn "is how you steer the model's *next* reply." Content can be text, an image, audio, a resource link or an embedded resource, so a prompt can pull server-managed documentation or code straight into the chat.

## Writing one in Python

In the Python SDK, "you declare one by putting `@mcp.prompt()` on a function that returns the text." The function name becomes the prompt name, the docstring its description, and the parameters its arguments. "The `str` you return becomes **one user message**."

Prompt arguments are simpler than tool inputs: "There is no JSON Schema here. Prompt arguments are a flat list of **named string values**: a form a person fills in, not a payload a model constructs."

## Errors and safety

For an unknown prompt name or missing required arguments, servers **SHOULD** return the JSON-RPC error `-32602` (Invalid params), and `-32603` for internal errors. Servers **SHOULD** also validate prompt arguments before processing.

Prompts put server-written text directly into the conversation, so the spec's security rule matters: "Implementations **MUST** carefully validate all prompt inputs and outputs to prevent injection attacks or unauthorized access to resources." Only install servers whose prompts you would be happy to type yourself (general practice, not a spec rule).

**Next episode:** prompt arguments and autocomplete with `completion/complete`.

> Let the user pick. Let the server write it well.

## Sources

- [MCP specification 2026-07-28: Server, Prompts](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts)
- [MCP Python SDK: Prompts](https://py.sdk.modelcontextprotocol.io/servers/prompts/)
