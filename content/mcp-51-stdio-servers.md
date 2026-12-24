---
title: "stdio MCP servers: the \"never print to stdout\" rule and other traps"
slug: mcp-51-stdio-servers
description: How the MCP stdio transport works, why print() and console.log break a local server, and the working-directory, environment, shutdown and restart traps to avoid.
date: 2026-12-24
series: mcp-a-to-z
episode: 51
youtube: kgxEHEXMj0w
facebook: https://facebook.com/reel/1184254124506286
instagram: https://www.instagram.com/p/DhVgx__DMXJ/
tags: mcp, model context protocol, stdio, mcp server, debugging, tutorial
---
One stray print statement can break an MCP server. **Here are the stdio traps.** [Last episode](https://ai.miladezzat.com/mcp-50-sdk-tiers/) mapped the official SDKs and their tiers; this one is about the transport most local servers use.

## How stdio works

In the [stdio transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio), "the client launches the MCP server as a subprocess" and the two talk over its standard streams:

- The server reads JSON-RPC messages from `stdin` and writes JSON-RPC messages to `stdout`.
- Each message is one line: "Messages are delimited by newlines, and MUST NOT contain embedded newlines."

## The rule: stdout is for the protocol

"The server MUST NOT write anything to its stdout that is not a valid MCP message." Any other output lands in the middle of the message stream and the client can't parse it. The [Build an MCP server guide](https://modelcontextprotocol.io/docs/develop/build-server) spells out what that means per language:

```python
print("Processing request")        # ❌ stdout, breaks the server
logger.info("Processing request")  # ✅ the logging module writes to stderr
```

```ts
console.log("hi");   // ❌ stdout
console.error("hi"); // ✅ stderr
```

In Python, "the print() function writes to stdout by default, so keep it out of a STDIO server entirely." In TypeScript, never use `console.log()`. The same goes for `System.out.println()` in Java.

## stderr is for logs

"The server MAY write UTF-8 strings to stderr for any logging purposes." The client may capture, forward or ignore it, and it "SHOULD NOT assume stderr output indicates error conditions", so info and debug lines are fine there. (Logging over the protocol with `notifications/message`, from [episode 43](https://ai.miladezzat.com/mcp-43-logging/), is deprecated as of 2026-07-28.)

## Trap two: the working directory

The [debugging guide](https://modelcontextprotocol.io/docs/tools/debugging) warns that "the working directory for servers launched via the client's config may be undefined (like / on macOS)". Use absolute paths in your config and `.env` files, not `./data`.

## Trap three: environment variables

"MCP servers launched over stdio inherit only a limited subset of environment variables automatically." If your server needs an API key or a custom `PATH`, pass it in the `env` key of the client config.

## Shutdown, cancel and restart

- **Shutdown:** the client closes the server's stdin and waits. Servers "SHOULD exit promptly when their standard input is closed or reads return end-of-file." If it hangs, the client forces it: "on POSIX systems, forced termination typically escalates from SIGTERM to SIGKILL."
- **Cancel:** there is no per-request stream to close, so the client sends a `notifications/cancelled` notification.
- **Crash:** "If the server process exits unexpectedly, the client SHOULD restart it", and in-flight requests can be retried against the fresh process.

## Tip

General practice: test a stdio server by piping a JSON-RPC line into it from a terminal and checking that every line it prints on stdout parses as JSON. Anything that doesn't is a bug waiting to break a client.

**Next episode:** Streamable HTTP servers: one endpoint, POST and streaming.

> Keep stdout for the protocol.

## Sources

- [MCP specification 2026-07-28: stdio transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)
- [MCP docs: Build an MCP server](https://modelcontextprotocol.io/docs/develop/build-server)
- [MCP docs: Debugging](https://modelcontextprotocol.io/docs/tools/debugging)
