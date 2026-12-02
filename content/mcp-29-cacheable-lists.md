---
title: Cacheable lists in MCP: ttlMs, cacheScope and stable order
slug: mcp-29-cacheable-lists
description: How the 2026-07-28 MCP spec lets clients cache tool, prompt and resource lists with ttlMs and cacheScope, and why tools/list should keep a stable order.
date: 2026-12-02
series: mcp-a-to-z
episode: 29
youtube: caU01jiB7XI
facebook: https://facebook.com/reel/1173869245041260
instagram: https://www.instagram.com/p/Dgc3YgvDxU6/
tags: mcp, model context protocol, caching, ai agents, prompt caching
---
Your client fetches the same tool list on every connection. **The new MCP spec lets it cache that list.** Last episode was about too many tools and code execution. This one is about not asking for the same list over and over.

## Two hints on every list

The 2026-07-28 spec adds two fields to results: `ttlMs` and `cacheScope`. Servers must include them on complete results of `tools/list`, `prompts/list`, `resources/list`, `resources/templates/list`, `resources/read` and `server/discover`. The spec's goal is to "reduce unnecessary re-fetching". It also fits the stateless direction of this release: without sessions, list endpoints no longer vary per connection.

## ttlMs: how long it stays fresh

`ttlMs` is a freshness time in milliseconds, analogous to HTTP `Cache-Control: max-age`. A value of 300000 means the client can reuse the result for five minutes after receiving it.

- `0` means the response should be considered stale right away.
- If the field is missing, clients should assume `0`. That should only happen with older servers.
- It is "a freshness hint, not a guarantee". The server may change the data before the time runs out.
- Clients should not treat the TTL as a polling interval, and anything that does poll must add jitter and backoff.

## cacheScope: who may share it

`cacheScope` has two values:

- `"public"`: "The response does not contain user-specific data." Any client, shared gateway or caching proxy may store it and serve it to any user.
- `"private"`: cached responses may be reused only "for the same authorization context", and caches must not be shared across authorization contexts.

A tool list that is the same for everyone can be public. A `resources/read` result for one user, or a list filtered by permissions, should be private. And a cache hint is not a security boundary: servers still apply access control to each request and "MUST NOT rely on `cacheScope` alone".

## Pages and notifications

With pagination, each page carries its own `ttlMs`, but every page of one list must use the same `cacheScope`. Cache keys include the method and the parameters that affect the result, such as the `cursor`.

Caching works alongside the older notifications rather than replacing them. If a server sends `notifications/tools/list_changed`, that "invalidates the cached response and it should be considered immediately stale."

## Stable ordering

The same release adds a small rule with a big effect: "Servers **SHOULD** return tools from `tools/list` in a deterministic order to enable client-side caching and improve LLM prompt cache hit rates." In most agent setups (general practice, not from the spec), tool definitions sit near the start of the model's prompt. If the order shuffles between connections, the prompt prefix changes and the model provider's prompt cache misses, even though nothing really changed.

## In the Python SDK

In the MCP Python SDK, a server sets hints with `CacheHint`, for example `CacheHint(ttl_ms=60_000, scope="public")` for `tools/list`. On the client side, the response cache is on by default, and list changes evict cached entries.

**Next episode:** long-running work with the Tasks extension.

> Cache the list. Keep the order.

## Sources

- [MCP specification 2026-07-28: Caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching)
- [MCP specification 2026-07-28: Changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [MCP Python SDK: Client caching](https://py.sdk.modelcontextprotocol.io/client/caching/)
