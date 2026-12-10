---
title: MCP resource links: returning links from tools
slug: mcp-37-resource-links
description: How an MCP tool returns a resource_link instead of pasting content into its result, which fields it carries, when to link or embed, and how to do it in the Python SDK.
date: 2026-12-10
series: mcp-a-to-z
episode: 37
youtube: Syu0DA6sLOw
facebook: https://facebook.com/reel/1480481977630488
instagram: https://www.instagram.com/p/DgxeAwejzeY/
tags: mcp, model context protocol, ai agents, tools, resources
---
Your tool found a huge file. Should it paste the whole thing into its result? **Return a resource link instead.** Last episode asked whether data should be a resource or a tool. This one covers the bridge between them: a tool that hands back a pointer to a resource.

## What a resource link is

A tool result carries a `content` array, and a resource link is one kind of content block, with `"type": "resource_link"`. The [Tools page of the spec](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) says: "A tool **MAY** return links to Resources, to provide additional context or data. In this case, the tool will return a URI that can be subscribed to or fetched by the client."

The spec's example:

```json
{
  "type": "resource_link",
  "uri": "file:///project/src/main.rs",
  "name": "main.rs",
  "description": "Primary application entry point",
  "mimeType": "text/x-rust"
}
```

## The fields

In the [schema](https://modelcontextprotocol.io/specification/2026-07-28/schema), only `name` and `uri` are required. `title`, `description`, `mimeType`, `size`, `icons` and `annotations` are optional. `size` is worth filling in: it is "the size of the raw resource content, in bytes," and the spec says hosts can use it "to display file sizes and estimate context window usage."

## Link or embed?

There are two ways to return a document from a tool. The [Python SDK docs](https://py.sdk.modelcontextprotocol.io/servers/media/) describe both. An `EmbeddedResource` puts "some text or bytes together with the URI it lives at and a MIME type" right in the result. A `ResourceLink` sends "only a pointer the client can `resources/read` later."

A rule of thumb (general practice, not from the spec): if the content is small and the model needs it right now, embed it. If it is big, or only maybe needed, link it and let the client decide whether to read it.

## Details that trip people up

- **Not always listed.** "Resource links returned by tools are not guaranteed to appear in the results of a `resources/list` request." A link can point at something the server never advertises.
- **Annotations.** Links "support the same Resource annotations as regular resources": `audience`, `priority` and `lastModified`. In the [Resources page](https://modelcontextprotocol.io/specification/2026-07-28/server/resources), priority runs from 0 to 1, where 1 means "effectively required" and 0 means "entirely optional."
- **Prompts too.** The [Prompts page](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts) lets prompt messages "include links to Resources ... without embedding the resource contents directly."
- **Security.** "Servers **MUST** validate all resource URIs" and "**MUST** sanitize file paths to prevent directory traversal attacks" when serving `file://` resources. A link you return is a URI the client may come back and read.

## In the Python SDK

Return `ResourceLink(name=..., uri=...)` from a tool, alongside or instead of text. On the [client side](https://py.sdk.modelcontextprotocol.io/client/), a content block is a union of "`TextContent`, `ImageContent`, `AudioContent`, `ResourceLink`, or `EmbeddedResource`," so client code checks the block type before using it.

**Next episode:** elicitation, asking the user with a form.

> Send the pointer, not the payload.

## Sources

- [MCP specification 2026-07-28: Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [MCP specification 2026-07-28: Schema](https://modelcontextprotocol.io/specification/2026-07-28/schema)
- [MCP specification 2026-07-28: Resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)
- [MCP specification 2026-07-28: Prompts](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts)
- [MCP Python SDK: Media](https://py.sdk.modelcontextprotocol.io/servers/media/) and [Client](https://py.sdk.modelcontextprotocol.io/client/)
