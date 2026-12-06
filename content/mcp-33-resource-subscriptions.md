---
title: Resource subscriptions in MCP: update notifications
slug: mcp-33-resource-subscriptions
description: How MCP clients watch specific resources with subscriptions/listen, what the server sends when one changes, and how acknowledgment, subscription IDs, caching and cancellation fit together.
date: 2026-12-06
series: mcp-a-to-z
episode: 33
youtube: n0wNRcdNCvY
facebook: https://facebook.com/reel/1695173551959189
instagram: https://www.instagram.com/p/DgnKU68Dqhr/
tags: mcp, model context protocol, ai agents, resources, notifications
---
Your config file just changed. **How does the client know to read it again?** Last episode covered resource templates. This one is about resource subscriptions: how a client asks to hear about changes to specific resources.

## Opting in

A server advertises support in its `resources` capability. The `subscribe` flag says "whether the server supports resource-specific update notifications for resources requested through `subscriptions/listen` using the `resourceSubscriptions` filter." There is a second flag, `listChanged`, for changes to the list itself, and "servers may advertise either feature independently, together or neither."

## Opening the stream

To watch resources, the client sends a `subscriptions/listen` request and lists the URIs it cares about under `notifications.resourceSubscriptions`, for example `file:///project/config.json`. The same request can also ask for list-changed events.

The server "**MUST** send `notifications/subscriptions/acknowledged` as the first message" on that subscription. The acknowledgment "reflects the subset the server agreed to honor," so the client "**SHOULD** check the acknowledged filter against what it requested and handle any unsupported types gracefully."

## When a resource changes

The server sends `notifications/resources/updated` with the URI that changed. The schema notes that this URI "might be a sub-resource of the one that the client actually subscribed to." The notification only says the resource "has changed and may need to be read again," so the client follows up with `resources/read` to get the new version.

Every message on the stream carries `io.modelcontextprotocol/subscriptionId` in `_meta`, and its value "is the JSON-RPC ID of the `subscriptions/listen` request." That matters most on stdio: "where all messages share a single channel, clients **MUST** use this field to correlate notifications with their originating subscription." A client can run several subscriptions at once and tell them apart by this ID.

Notifications also work with caching. If the client cached a `resources/read` result, a `notifications/resources/updated` for that resource "invalidates the cached response and it should be considered immediately stale." The TTL saves refetches between changes, and the notification ends the wait early.

## Stopping and reconnecting

The client cancels a subscription by closing the SSE stream on HTTP, or by sending `notifications/cancelled` for the `subscriptions/listen` request on stdio. If a stdio connection drops and comes back, "the client **MUST** re-send `subscriptions/listen` to re-establish its subscriptions — the server holds no subscription state across reconnections."

## What it replaced

Earlier spec versions had dedicated `resources/subscribe` and `resources/unsubscribe` requests. The 2026-07-28 changelog replaced them, along with the HTTP GET endpoint, with `subscriptions/listen`: "a single long-lived POST-response stream for opted-in server-to-client change notifications."

In practice, subscribe only to the resources the model is actually using, and re-read on each update rather than polling on a timer (general practice, not a spec rule).

**Next episode:** prompts, reusable templates and slash commands.

> Watch what matters. Read it when it changes.

## Sources

- [MCP specification 2026-07-28: Server, Resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)
- [MCP specification 2026-07-28: Subscriptions](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/subscriptions)
- [MCP specification 2026-07-28: Caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching)
- [MCP specification 2026-07-28: Changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [MCP schema 2026-07-28 (schema.ts)](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/schema/2026-07-28/schema.ts)
