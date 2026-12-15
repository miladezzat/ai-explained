---
title: "MCP roots: telling servers which folders they may use"
slug: mcp-42-roots
description: How MCP roots tell a server which directories and files matter, how roots/list works inside a multi round-trip request, the security rules, and why roots are now deprecated.
date: 2026-12-15
series: mcp-a-to-z
episode: 42
youtube: 7q4ISJlbM4k
facebook: https://facebook.com/reel/1931022634936538
instagram: https://www.instagram.com/p/Dg-V7AQjVGk/
tags: mcp, model context protocol, ai agents, roots, filesystem
---
Your MCP server works with files, but which folders? **Roots tell it where to focus.** [Last episode](https://ai.miladezzat.com/mcp-41-sampling/) covered sampling; roots are another legacy client feature.

## First, it's deprecated

The [specification](https://modelcontextprotocol.io/specification/2026-07-28/client/roots) opens with the same warning as sampling: "The Roots feature is deprecated as of protocol version `2026-07-28`" (SEP-2577). It "remains in the specification for at least twelve months" after this revision's release, so you'll still meet it in existing servers. But "New implementations **SHOULD NOT** adopt it; existing implementations **SHOULD** migrate to passing directories or files via tool parameters, resource URIs, or server configuration."

## What a root is

"Roots inform servers about the directories and files the client considers relevant, so that servers can focus their operations accordingly." The key word is *inform*: roots "are informational guidance rather than an access-control mechanism. The protocol does not enforce that servers stay within roots." If you need a hard boundary, the sandbox or operating system has to provide it.

The spec doesn't mandate a UI, but suggests "a workspace/project picker," which "can be combined with automatic workspace detection from version control systems or project files."

## How a server gets the roots

1. **Capability.** Clients that support roots "**MUST** declare the `roots` capability in `_meta.io.modelcontextprotocol/clientCapabilities` on each request."
2. **Request.** While handling a client request, the server returns an `InputRequiredResult` containing a `roots/list` request, the [multi round-trip pattern](https://ai.miladezzat.com/mcp-40-round-trips/) from episode 40.
3. **Reply.** The client retries the original call and returns the roots inside `inputResponses`.

Each root has a `uri`, which "**MUST** be a `file://` URI in the current specification," and an optional `name` for display. A client can share several, for example a frontend and a backend repository:

```json
[
  { "uri": "file:///home/user/repos/frontend", "name": "Frontend Repository" },
  { "uri": "file:///home/user/repos/backend", "name": "Backend Repository" }
]
```

Older revisions, such as [2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/client/roots), also had a `listChanged` capability and a `notifications/roots/list_changed` notification for when roots changed.

## Security rules

Clients **MUST**:

- "Only expose roots with appropriate permissions"
- "Validate all root URIs to prevent path traversal"

and **SHOULD** "Prompt users for consent before exposing roots to servers."

Servers **SHOULD** "Respect root boundaries during operations" and "Validate all paths against provided roots."

## Tip

General practice: when migrating, make the folder an explicit, required tool parameter, resolve it to an absolute path, and reject anything outside the directories your server was configured for. That gives you the boundary roots never enforced.

**Next episode:** Logging in MCP, and what to use now.

> Name the folder, then stay inside it.

## Sources

- [MCP specification 2026-07-28: Roots](https://modelcontextprotocol.io/specification/2026-07-28/client/roots)
- [MCP specification 2026-07-28: Deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated)
- [MCP specification 2025-11-25: Roots](https://modelcontextprotocol.io/specification/2025-11-25/client/roots)
