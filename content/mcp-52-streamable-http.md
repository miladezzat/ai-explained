---
title: "Streamable HTTP MCP servers: one endpoint, POST and streaming"
slug: mcp-52-streamable-http
description: How the MCP Streamable HTTP transport works in revision 2026-07-28, from one POST per message and JSON-or-SSE replies to cancellation, headers, security and what was removed.
date: 2026-12-25
series: mcp-a-to-z
episode: 52
youtube: AoB51m065us
facebook: https://facebook.com/reel/1443327130971447
instagram: https://www.instagram.com/p/DhYF7MUlBQo/
tags: mcp, model context protocol, streamable http, sse, mcp server, tutorial
---
One URL and one HTTP verb put your MCP server online. **That is Streamable HTTP.** [Last episode](https://ai.miladezzat.com/mcp-51-stdio-servers/) covered stdio, the transport for local subprocess servers; this one is the transport for remote ones.

## One endpoint, one POST per message

In the [Streamable HTTP transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http), "the server operates as an independent process that can handle multiple client connections." It "MUST provide a single HTTP endpoint path ... that supports POST", such as `https://example.com/mcp`.

- "Every JSON-RPC message sent from the client MUST be a new HTTP POST request to the MCP endpoint."
- The client's `Accept` header lists both `application/json` and `text/event-stream`.
- An accepted notification gets `202 Accepted` with no body.

## JSON or a stream: the server decides

For each request the server returns either a single JSON object or a Server-Sent Events stream scoped to that request, and "the client MUST support both". On a stream, the server may send notifications such as `notifications/progress` or `notifications/message` first; "the final JSON-RPC response SHOULD terminate the stream."

**Cancelling** is just as simple: "Closing the SSE response stream MUST be treated by the server as cancellation of that request." Compare stdio, where the client has to send `notifications/cancelled`.

## No server-sent requests

In revision 2026-07-28, "the server MUST NOT send independent JSON-RPC requests on this stream." Sampling, elicitation and roots ride inside results as input requests, using [multi round-trip requests](https://ai.miladezzat.com/mcp-40-round-trips/). Long-lived change notifications, like list changes and resource updates, come on the response stream of a `subscriptions/listen` request.

## Headers that matter

```http
POST /mcp HTTP/1.1
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: get_weather
```

- `MCP-Protocol-Version` is required on every POST and must match the version in the body's `_meta`, or the server rejects it with `400`.
- On SSE responses, servers should send `X-Accel-Buffering: no` so reverse proxies like nginx don't hold events in a buffer.
- `Mcp-Method` and `Mcp-Name` mirror the method and tool name so gateways can route without reading the body: that's the next episode.

## Security

Servers "MUST validate the Origin header on all incoming connections to prevent DNS rebinding attacks", answering `403` to a bad one. When running locally, they "SHOULD bind only to localhost (127.0.0.1)", and they should authenticate every connection.

## What 2026-07-28 removed

Earlier revisions (2025-03-26 to 2025-11-25) had sessions via `Mcp-Session-Id`, a standalone GET stream, server requests on streams and resumable streams via `Last-Event-ID`. All of that is gone: servers answer GET and DELETE with `405`, ignore session IDs, and "resumable SSE streams via Last-Event-ID are not supported." The old HTTP+SSE transport from 2024-11-05 is deprecated.

## Tip

General practice: because there are no protocol sessions, any server instance can answer any POST. Keep your server stateless per request and you can put it behind a plain load balancer.

**Next episode:** `Mcp-Method` and `Mcp-Name` headers: routing without reading the body.

> One endpoint, one POST per message.

## Sources

- [MCP specification 2026-07-28: Streamable HTTP transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- [MCP specification 2026-07-28: stdio transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)
