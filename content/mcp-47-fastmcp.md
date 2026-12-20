---
title: "FastMCP: the fastest way to a Python MCP server"
slug: mcp-47-fastmcp
description: What the standalone FastMCP framework is, how it relates to the official MCP Python SDK, and how to build, run, test, compose and scale a server with FastMCP 4.
date: 2026-12-20
series: mcp-a-to-z
episode: 47
youtube: KfP22d1rYgA
facebook: https://facebook.com/reel/1745152300282039
instagram: https://www.instagram.com/p/DhLNwjRjRw3/
tags: mcp, model context protocol, python, fastmcp, ai agents, tutorial
---
Change one import, and you get a whole framework. **This is FastMCP.** [Last episode](https://ai.miladezzat.com/mcp-46-python-server/) built a server with the official MCP Python SDK v2; this one uses the standalone [FastMCP](https://github.com/PrefectHQ/fastmcp) project.

## Two things called FastMCP

The name has a history. "FastMCP 1.0 was incorporated into the official MCP Python SDK in 2024." In SDK v2 that built-in class was [renamed `MCPServer`](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/whats-new.md). The standalone project kept going, built by Prefect, and is now on **version 4**. Its README claims that "some version of FastMCP powers 70% of MCP servers across all languages." That is the project's own figure.

## A server

```sh
uv add fastmcp
```

FastMCP 4.2 needs Python 3.11 or newer.

```python
from fastmcp import FastMCP

mcp = FastMCP("Demo")

@mcp.tool
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

if __name__ == "__main__":
    mcp.run()
```

Note `@mcp.tool` with no parentheses. As with the SDK, "the schema, validation, and documentation are generated automatically" from the type hints and docstring.

## Running it

From the [quickstart](https://gofastmcp.com/getting-started/quickstart):

- `mcp.run()` serves **stdio**, for local clients.
- `mcp.run(transport="http", port=8000)` serves it remotely over HTTP.
- `fastmcp run my_server.py:mcp` runs it from the CLI. The CLI "does not execute the `__main__` block": it imports your server object and runs it with whatever transport you pass.

## A client too

FastMCP includes a client:

```python
async with Client("http://localhost:8000/mcp") as client:
    result = await client.call_tool("add", {"a": 1, "b": 2})
```

Pass it the server object instead of a URL and it "connects the two with an in-memory transport," which is how you [test](https://gofastmcp.com/servers/testing) a server without a subprocess or a port.

## Beyond one file

- **Composition.** Split a big server into focused ones and combine them with `main.mount(weather)`. All the child's tools, resources and prompts appear through the parent ([Composition](https://gofastmcp.com/servers/composition)).
- **Apps.** `@mcp.tool(app=True)` lets a tool return an interactive UI component instead of text.
- **Both protocol eras.** [FastMCP 4](https://gofastmcp.com/getting-started/whats-new) "serves both eras from one deployment": handshake-era clients and the new sessionless protocol. Because modern requests are stateless, "any replica behind an ordinary load balancer can serve any request."

## Tip

General practice: pin an exact version in production (the docs show `fastmcp==4.0.5` as the pattern) and read the upgrade guide before moving across a minor release, since FastMCP says breaking changes can land in minor versions to keep up with the protocol.

**Next episode:** Building a server in Go.

> Same protocol, more framework.

## Sources

- [FastMCP repository (README, main branch)](https://github.com/PrefectHQ/fastmcp)
- [FastMCP docs: Quickstart](https://gofastmcp.com/getting-started/quickstart)
- [FastMCP docs: What's New in FastMCP 4](https://gofastmcp.com/getting-started/whats-new)
- [FastMCP docs: Testing](https://gofastmcp.com/servers/testing)
- [FastMCP docs: Composition](https://gofastmcp.com/servers/composition)
- [MCP Python SDK: What's new in v2](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/whats-new.md)
