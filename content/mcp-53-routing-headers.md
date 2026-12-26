---
title: "Mcp-Method and Mcp-Name headers: routing MCP without reading the body"
slug: mcp-53-routing-headers
description: The MCP request headers in revision 2026-07-28, from Mcp-Method and Mcp-Name to custom Mcp-Param headers, Base64 encoding and the HeaderMismatch error.
date: 2026-12-26
series: mcp-a-to-z
episode: 53
youtube: PnQGVY7sww8
facebook: https://facebook.com/reel/2273713186910552
instagram: https://www.instagram.com/p/Dhaqe0zjm2N/
tags: mcp, model context protocol, http headers, streamable http, mcp server, tutorial
---
How does a gateway route MCP calls without reading the body? **With two headers.** [Last episode](https://ai.miladezzat.com/mcp-52-streamable-http/) showed that Streamable HTTP sends every JSON-RPC message as its own POST; this one is about the headers on that POST.

## Why headers

A load balancer, API gateway or tracing proxy can read HTTP headers cheaply, but parsing every JSON-RPC body is slow and fragile. So the [Streamable HTTP transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) "mirrors selected JSON-RPC body fields into HTTP headers so that intermediaries (load balancers, gateways, observability tooling) can route and inspect requests without parsing the body." The [2026-07-28 changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog) lists this as SEP-2243.

## The two standard headers

| Header | Copied from | Required for |
| --- | --- | --- |
| `Mcp-Method` | `method` | All requests |
| `Mcp-Name` | `params.name` or `params.uri` | `tools/call`, `resources/read`, `prompts/get` |

"These headers are REQUIRED for compliance." A weather tool call looks like this:

```http
POST /mcp
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: get_weather
```

If a name can't be sent safely as plain ASCII, the client encodes it as Base64 inside a sentinel, `=?base64?...?=`, and the server decodes it before comparing.

## Custom headers from tool parameters

A server can ask for tool arguments to be mirrored too. In the tool's `inputSchema`, add `x-mcp-header` to a parameter:

```json
"region": { "type": "string", "x-mcp-header": "Region" }
```

A call with `region: "us-west1"` then carries `Mcp-Param-Region: us-west1`. The rules:

- Using `x-mcp-header` is optional for servers, but "clients MUST support this feature."
- Only `string`, `integer` and `boolean` parameters qualify; "Parameters with type number are not permitted."
- A tool with an invalid annotation is dropped: clients "MUST exclude the invalid tool from the result of tools/list."
- "Clients using other transports (e.g., stdio) MAY ignore x-mcp-header."

## Why servers must check

Two components reading two sources of truth is a security bug: think of "a load balancer routing on the header value while the MCP server executes based on the body value." So any server that processes the body must compare headers with it and reject a mismatch with `400 Bad Request` and JSON-RPC error `-32020` (`HeaderMismatch`). A missing required header fails the same way. A method the server doesn't implement gets `404 Not Found` with error `-32601`.

One more detail: header names are case-insensitive, but values, like method names, are case-sensitive.

**Next episode:** turn an existing REST/OpenAPI API into an MCP server.

> Headers for routing, body for truth.

## Sources

- [MCP specification 2026-07-28: Streamable HTTP transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- [MCP specification 2026-07-28: changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [modelcontextprotocol/modelcontextprotocol on GitHub](https://github.com/modelcontextprotocol/modelcontextprotocol)
