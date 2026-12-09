---
title: MCP resource or tool? How to choose
slug: mcp-36-resource-or-tool
description: How to decide whether an MCP server should expose data as a resource or a tool, using the spec's control model, safety rules and the Python SDK.
date: 2026-12-09
series: mcp-a-to-z
episode: 36
youtube: g8dgfPr8vDA
facebook: https://facebook.com/reel/1476381311285768
instagram: https://www.instagram.com/p/Dgu4o0Zjq-M/
tags: mcp, model context protocol, ai agents, tools, architecture
---
You want your MCP server to share some data. **Should it be a resource or a tool?** Last episode covered prompt arguments and autocomplete. This one is about the most common design question in MCP.

## It comes down to control

The MCP specification sorts its three server primitives by who is in control:

| Primitive | Control | Examples |
|---|---|---|
| Prompts | User-controlled | Slash commands, menu options |
| Resources | Application-controlled | File contents, git history |
| Tools | Model-controlled | API POST requests, file writing |

**Tools** are "functions exposed to the LLM to take actions." They are "designed to be **model-controlled**, meaning that the language model can discover and invoke tools automatically based on its contextual understanding and the user's prompts."

**Resources** are "contextual data attached and managed by the client." They are "designed to be **application-driven**, with host applications determining how to incorporate context based on their needs." An app could show them in a picker, let the user search and filter them, or "implement automatic context inclusion, based on heuristics or the AI model's selection."

## The rule of thumb

Ask one question: who should decide when this is used?

- If the **model** should decide, mid-task, make it a tool.
- If the **app or the user** picks it as context, make it a resource.

Anything that changes state belongs in a tool. The spec says that "there **SHOULD** always be a human in the loop with the ability to deny tool invocations," and that applications should "provide UI that makes clear which tools are being exposed to the AI model" and "insert clear visual indicators when tools are invoked."

Resources, in the Python SDK's words, are "read-only data the *application* chooses to read." Reading one should not change anything (general practice).

Tools are not only for writes, though. The spec describes them as functions that let models "perform actions or retrieve information," so a search the model runs when it needs to is a natural tool.

## In the Python SDK

The code looks almost the same. The SDK docs put it simply: a resource is "the same shape as a tool, plus one thing: the **URI**. Resources are addressed, not named. A client asks for `config://app`, never for `get_config`."

```python
@mcp.tool()
def search_docs(query: str) -> str: ...

@mcp.resource("config://app")
def get_config() -> str: ...
```

The SDK's recap sums up the split: "Tools are for the model to act. Resources are for the application to read."

## You can do both

You don't always have to choose. A tool can return a `resource_link` content item that points at a resource, so the model can act and the app can still fetch and show the underlying data.

**Next episode:** returning resource links from tools.

> Model decides: tool. App decides: resource.

## Sources

- [MCP specification 2026-07-28: Server overview](https://modelcontextprotocol.io/specification/2026-07-28/server)
- [MCP specification 2026-07-28: Resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)
- [MCP specification 2026-07-28: Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [MCP Python SDK: Servers](https://py.sdk.modelcontextprotocol.io/servers/) and [Resources](https://py.sdk.modelcontextprotocol.io/servers/resources/)
