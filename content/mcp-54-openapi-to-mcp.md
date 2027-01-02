---
title: "Turn an existing REST/OpenAPI API into an MCP server"
slug: mcp-54-openapi-to-mcp
description: How FastMCP's from_openapi turns an OpenAPI spec into MCP tools, why you shouldn't mirror every endpoint, and how to exclude routes, rename tools and handle auth.
date: 2027-01-02
series: mcp-a-to-z
episode: 54
youtube: yMZPt-Qrg1A
facebook: https://facebook.com/reel/2739225069865313
instagram: https://www.instagram.com/p/DhsvxGQD8ZZ/
tags: mcp, model context protocol, openapi, rest api, fastmcp, mcp server, tutorial
---
Got a REST API with an OpenAPI spec? **It can become an MCP server today.** [Last episode](https://ai.miladezzat.com/mcp-53-routing-headers/) covered the headers that let gateways route MCP calls; this one is about reusing the API you already have.

## The spec already has most of it

An OpenAPI spec lists every endpoint, its parameters and its request and response schemas. That is almost everything an MCP tool definition needs: a name, a description and an input schema. [FastMCP](https://gofastmcp.com/integrations/openapi) reads the spec and calls your API through an HTTP client you pass in:

```python
import httpx2
from fastmcp import FastMCP

client = httpx2.AsyncClient(base_url="https://api.example.com")
spec = httpx2.get("https://api.example.com/openapi.json").json()

mcp = FastMCP.from_openapi(openapi_spec=spec, client=client, name="My API Server")
```

"By default, FastMCP converts every endpoint in your OpenAPI specification into an MCP Tool," named from its `operationId`.

## Don't mirror the whole API

FastMCP's own docs put a warning right at the top: "Don't mirror a whole API. LLMs do much better with a few tools designed around tasks than with one tool per endpoint." Every tool definition takes up context, and every endpoint call costs the model a step.

The [REST API tutorial](https://gofastmcp.com/tutorials/rest-api) shows why. "What does Bret still have to do?" takes two requests: find the user ID from the username, then list that user's open to-dos. One hand-written `list_open_todos(username)` tool does both, so the model makes one call instead of chaining two. Generated tools are a fast way to explore an API; hand-written tools are what you ship for the common tasks.

## Trim and rename what you generate

- **Exclude routes** with route maps that match methods, path patterns or tags. Your maps run before the defaults, and the first match wins:

```python
from fastmcp.server.providers.openapi import RouteMap, MCPType

mcp = FastMCP.from_openapi(openapi_spec=spec, client=client, route_maps=[
    RouteMap(pattern=r"^/admin/.*", mcp_type=MCPType.EXCLUDE),
    RouteMap(tags={"internal"}, mcp_type=MCPType.EXCLUDE),
])
```

- **Rename tools** with `mcp_names`, a dictionary from each `operationId` to a name a model understands.

## Auth, headers, errors and timeouts

- **Authentication** goes on the HTTP client, for example a bearer token in its headers. Careful: "Everyone who can call the MCP server uses the API with this token's permissions." That's fine for a server you run for yourself; if other people connect, authenticate them and limit the token to what all of them may do.
- **Header forwarding:** over HTTP, FastMCP forwards the incoming request's other headers to the API, except `Authorization`, `Cookie`, connection headers and MCP transport headers. `forward_client_headers` narrows or turns this off.
- **Errors:** when the API returns an error, the caller sees the status and reason. Set `mask_error_details=True` to hide upstream details.
- **Timeouts** come from the client you pass in; if you don't pass one, FastMCP builds its own with a 30-second timeout.

**Next episode:** a database MCP server that can't wreck your data.

> Generate to start, curate to ship.

## Sources

- [FastMCP docs: OpenAPI integration](https://gofastmcp.com/integrations/openapi)
- [FastMCP docs: How to Connect an LLM to a REST API](https://gofastmcp.com/tutorials/rest-api)
- [Stop Converting Your REST APIs to MCP](https://www.jlowin.dev/blog/stop-converting-rest-apis-to-mcp)
- [PrefectHQ/fastmcp on GitHub](https://github.com/PrefectHQ/fastmcp)
