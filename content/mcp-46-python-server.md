---
title: "Your first MCP server in Python (SDK v2)"
slug: mcp-46-python-server
description: Build a working MCP server with the Python SDK v2, from install to a tool call in the MCP Inspector and an in-memory test, following the SDK's own docs.
date: 2026-12-19
series: mcp-a-to-z
episode: 46
youtube: PO1oVSBGOsg
facebook: https://facebook.com/reel/1088211347632421
instagram: https://www.instagram.com/p/DhIpDOjpFFF/
tags: mcp, model context protocol, python, ai agents, tutorial
---
Let's build an MCP server in Python. **No schema, no JSON, just functions.** [Last episode](https://ai.miladezzat.com/mcp-45-typescript-server/) built the same kind of server in TypeScript; this one uses the [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) v2.

## Install

You need Python 3.11 or later. Then:

```sh
uv add "mcp[cli]"      # or: pip install "mcp[cli]"
```

The `cli` extra adds the `mcp` command (`mcp dev`, `mcp run`, `mcp install`). The SDK's [installation page](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/get-started/installation.md) says its docs "describe v2, the current stable release line," and [What's new in v2](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/whats-new.md) says it "speaks the 2026-07-28 revision of MCP."

## One rename to know

If you've seen older tutorials: **`FastMCP` is now `MCPServer`.** The old `mcp.server.fastmcp` import path "is gone rather than deprecated," so v1 code fails on its first import.

## The server

```python
from mcp.server import MCPServer

mcp = MCPServer("Demo")


@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b


if __name__ == "__main__":
    mcp.run()
```

The decorator "is the entire registration." The SDK reads everything else from the function ([Tools](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/servers/tools.md)):

- the **name** of the tool is the function name, `add`;
- the **description** the model sees is the docstring;
- the **input schema** comes from the type hints: `a: int, b: int` *is* the schema.

Type hints are the contract: "If a client sends `"limit": "ten"`, the SDK rejects it before your function ever runs." Call `add` with 1 and 2 and you get 3 back twice: as `content`, "the text the model reads," and as `structured_content`, "typed data for the client application."

## Running it

[Running your server](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/run/index.md) explains the two details in the last lines:

1. `mcp.run()` sits under `if __name__ == "__main__":` because `mcp dev`, `mcp run`, `mcp install` and your tests all **import** the file. The guard stops an import from starting a server.
2. "With no argument, the transport is stdio," and "stdout is the wire." Log with the `logging` module, not `print()`.

## Testing it

Open it in the MCP Inspector:

```sh
uv run mcp dev server.py
```

For unit tests, hand the server object to `Client`. It connects in memory: "No subprocess. No port." ([Testing](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/get-started/testing.md))

```python
async with Client(mcp) as client:
    result = await client.call_tool("add", {"a": 1, "b": 2})
    assert result.structured_content == {"result": 3}
```

## Tip

General practice: write the in-memory test as soon as you add a tool. It runs in milliseconds, and it catches a changed signature or a broken return type before any host does.

**Next episode:** FastMCP, the fastest way to a Python server.

> Type hints in, a server out.

## Sources

- [MCP Python SDK repository (README, main branch)](https://github.com/modelcontextprotocol/python-sdk)
- [Python SDK docs: What's new in v2](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/whats-new.md)
- [Python SDK docs: Tools](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/servers/tools.md)
- [Python SDK docs: Running your server](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/run/index.md)
- [Python SDK docs: Testing](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/get-started/testing.md)
- [MCP specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
