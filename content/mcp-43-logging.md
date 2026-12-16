---
title: "MCP logging: how it worked, and what to use now"
slug: mcp-43-logging
description: How MCP's logging feature sends structured log messages from server to client, its per-request log levels and security rules, and why the 2026 spec deprecates it for stderr and OpenTelemetry.
date: 2026-12-16
series: mcp-a-to-z
episode: 43
youtube: pqqwzuiNOac
facebook: https://facebook.com/reel/1471961194520871
instagram: https://www.instagram.com/p/DhA7Dv-H11F/
tags: mcp, model context protocol, ai agents, logging, observability
---
Your MCP server hits an error. Where do you log it? **The answer changed in the 2026 spec.** [Last episode](https://ai.miladezzat.com/mcp-42-roots/) covered roots; logging is the third legacy feature in a row.

## First, it's deprecated

The [specification](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/logging) opens with a warning: "The Logging feature is deprecated as of protocol version `2026-07-28`" (SEP-2577). It "remains in the specification for at least twelve months" after this revision's release, so existing servers still send it. But "New implementations **SHOULD NOT** adopt it; existing implementations **SHOULD** migrate to logging to `stderr` for stdio transports, or to OpenTelemetry for structured observability."

## How MCP logging works

Logging gives "a standardized way for servers to send structured log messages to clients."

- **Capability.** "Servers that emit log message notifications **MUST** declare the `logging` capability."
- **Levels.** The protocol uses the syslog severities from RFC 5424: debug, info, notice, warning, error, critical, alert and emergency.
- **Opt in per request.** The client puts `io.modelcontextprotocol/logLevel` in a request's `_meta` (see [episode 13 on `_meta`](https://ai.miladezzat.com/mcp-13-meta/)). "The server **MUST NOT** emit `notifications/message` for a request that does not include this field."
- **The message.** Logs arrive as a `notifications/message` with a `level`, an optional `logger` name, and any JSON-serializable `data`.
- **Request scoped.** Messages go only "on the stream carrying the response to the request that set the log level," never on a `subscriptions/listen` stream.

Older revisions worked differently: clients sent a separate `logging/setLevel` request to configure the minimum log level. The 2026 schema notes that the `_meta` field "Replaces the former `logging/setLevel` RPC."

If the requested level isn't recognized, the server **SHOULD** reject the request with `-32602` (Invalid params).

## Security rules

"Log messages **MUST NOT** contain: Credentials or secrets, Personal identifying information, Internal system details that could aid attacks." Servers **SHOULD** rate limit log messages and use consistent logger names.

## What to use now

For a server on the [stdio transport](https://ai.miladezzat.com/mcp-07-transports/), the [stdio rules](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio) already cover it:

- "The server **MAY** write UTF-8 strings to `stderr` for any logging purposes including informational, debug, and error messages."
- "The server **MUST NOT** write anything to its `stdout` that is not a valid MCP message."
- The client "**MAY** capture, forward, or ignore the server's `stderr` output and **SHOULD NOT** assume `stderr` output indicates error conditions."

For structured observability across services, the [deprecated features registry](https://modelcontextprotocol.io/specification/2026-07-28/deprecated) points to [OpenTelemetry](https://opentelemetry.io/).

## Tip

General practice: the classic stdio bug is a stray `print` or `console.log` that writes to stdout and corrupts the JSON-RPC stream. Point your logger at stderr from the first line of your server.

**Next episode:** Keeping state in a stateless protocol.

> Logs go to standard error, traces go to OpenTelemetry.

## Sources

- [MCP specification 2026-07-28: Logging](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/logging)
- [MCP specification 2026-07-28: stdio transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)
- [MCP specification 2026-07-28: Deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated)
- [MCP specification 2025-11-25: Logging](https://modelcontextprotocol.io/specification/2025-11-25/server/utilities/logging)
