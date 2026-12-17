---
title: "MCP handles: keeping state in a stateless protocol"
slug: mcp-44-handles
description: How an MCP server keeps state across tool calls with no sessions, using explicit handles passed as tool arguments, and the spec's rules for authorization, opacity, lifetime and expiry.
date: 2026-12-17
series: mcp-a-to-z
episode: 44
youtube: cSdv9ehy5OE
facebook: https://facebook.com/reel/1694606252160957
instagram: https://www.instagram.com/p/DhDgDG5lIM5/
tags: mcp, model context protocol, ai agents, tools, stateless
---
Your MCP server opened a shopping cart. Which cart is the next call about? **There is no session to tell you.** [Last episode](https://ai.miladezzat.com/mcp-43-logging/) covered logging and what to use now; today is about state.

## No sessions

MCP is a [stateless protocol](https://ai.miladezzat.com/mcp-12-stateless-mcp/): "all the information needed to process a request is contained in the request itself." The 2026-07-28 spec removed protocol-level sessions and the `Mcp-Session-Id` header from the Streamable HTTP transport.

The rules are strict. Servers **must not** rely on prior requests over the same connection to establish context. Even an open stdio process "is not a conversation or session: clients may interleave unrelated requests on the same transport." And state that spans requests **must** be referenced by an explicit identifier the client passes on each request.

## Handles

For tools, that identifier is a **handle**. A creation tool returns it, and later calls take it as an argument. The spec's example:

```jsonc
// → tools/call
{ "name": "create_basket", "arguments": {} }
// ← result
{ "structuredContent": { "basket_id": "bsk_a1b2c3" } }
// → tools/call
{ "name": "add_item", "arguments": { "basket_id": "bsk_a1b2c3", "sku": "..." } }
```

"The model is responsible for carrying `basket_id` forward; the server stores the cart contents under that key."

On the wire a handle is nothing special: "The protocol has no concept of a state handle; from the wire's perspective a handle is an ordinary string in a tool result and an ordinary argument to subsequent tool calls." The same pattern fits an open browser context or a database transaction.

## Designing handles

The spec's [Stateful Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) section (non-normative guidance) lists four things to consider:

- **Authorization.** On an authenticated server, "a handle is a name, not a capability." Validate the caller's authorization against the handle on every call. On an unauthenticated server the handle is a bearer token, so generate it with enough entropy (for example a UUIDv4) and give it a bounded lifetime.
- **Opacity.** "Handles that encode internal structure invite parsing or guessing; opaque identifiers do not."
- **Lifetime.** Handles outlive any single connection, so state the retention policy in the creation tool's description, for example "baskets expire after 24 hours of inactivity", so the model sees it before creating state.
- **Expiry errors.** A call with an expired or unknown handle should return a tool execution error that says so, "so the model can recover by creating a new one."

## Tip

General practice: store handle state somewhere every server instance can reach (a database or cache), not in process memory. With no sessions, the next call may land on a different instance behind your load balancer.

**Next episode:** Your first server in TypeScript.

> No session, just a handle you pass back.

## Sources

- [MCP specification 2026-07-28: Overview and statelessness](https://modelcontextprotocol.io/specification/2026-07-28/basic)
- [MCP specification 2026-07-28: Tools (Stateful Tools)](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [MCP specification 2026-07-28: Changelog (SEP-2567)](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [SEP-2567 pull request](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2567)
