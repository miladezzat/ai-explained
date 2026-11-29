---
title: MCP tool icons and display metadata, explained
slug: mcp-26-icons-display-metadata
description: How MCP tools, servers, prompts and resources carry icons, what the src, mimeType, sizes and theme fields mean, and the security rules clients follow when they load icons.
date: 2026-11-29
series: mcp-a-to-z
episode: 26
youtube: DSYVar_5z_0
facebook: https://facebook.com/reel/1164656046530806
instagram: https://www.instagram.com/p/DgVI0U0DnOd/
tags: mcp, model context protocol, tools, icons, security
---
Your client lists fifty tools from ten servers. **How do you tell them apart at a glance?** Last episode covered tool annotations. Today: icons and display metadata, the fields that help a client show tools to people.

## Why icons

SEP-973, the proposal that added them, put the problem plainly: "Current implementations only expose namespaced metadata, forcing clients to display generic labels with no visual cues." It proposed "two optional fields—`icons` and `websiteUrl`." Both are optional, so "clients that ignore them will fall back to existing behavior."

## Where icons go

In the spec, "Icons are represented as an array of `Icon` objects," and they can be attached to an Implementation (the server itself), a Tool, a Prompt or a Resource.

## The Icon object

- **src** (required): "A URI pointing to the icon resource." It is either "An HTTP/HTTPS URL pointing to an image file" or "A data URI with base64-encoded image data."
- **mimeType**: "Optional MIME type if the server's type is missing or generic."
- **sizes**: "Optional array of size specifications," such as `["48x48"]`, or `["any"]` for a scalable SVG.
- **theme**: "Optional theme preference (`light` or `dark`) for the icon background."

```json
"icons": [
  { "src": "https://example.com/weather.png", "mimeType": "image/png", "sizes": ["48x48"] }
]
```

Clients that render icons "MUST support at least" `image/png` and `image/jpeg`, and "SHOULD also support" `image/svg+xml` and `image/webp`.

## Icons are untrusted input

An icon is a URL from a server, so the spec is strict: "Treat icon metadata and icon bytes as untrusted inputs and defend against network, privacy, and parsing risks." The rules:

- **Safe schemes only.** "Ensure that the icon URI is either a HTTPS or `data:` URI." Clients "MUST reject icon URIs that use unsafe schemes and redirects, such as `javascript:`, `file:`, `ftp:`, `ws:`."
- **Same origin.** "Verify that icon URIs are from the same origin as the server," and disallow redirects to other origins.
- **No credentials.** "Fetch icons without credentials. Do not send cookies, `Authorization` headers, or client credentials."
- **Careful with SVG.** The payload "MAY contain executable content," so clients may sanitize or block some file types.
- **Check the bytes.** "Treat the MIME type information as advisory. Detect content type via magic bytes; reject on mismatch or unknown types."

## Title and name

Icons pair with the tool's display text. The tools page defines `name` as the "Unique identifier for the tool" and `title` as an "Optional human-readable name of the tool for display purposes." Show the title and the icon to people; keep the name for the model and the protocol.

**Next episode:** tool design, a few big tools or many small ones?

> Show the icon. Check the source.

## Sources

- [MCP specification 2025-11-25: Overview (icons)](https://modelcontextprotocol.io/specification/2025-11-25/basic)
- [MCP SEP-973: Expose additional metadata for Implementations, Resources, Tools and Prompts](https://modelcontextprotocol.io/seps/973-expose-additional-metadata-for-implementations-res)
- [MCP specification 2026-07-28: Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
