---
title: Resources in MCP: URIs, MIME types and resources/read
slug: mcp-31-resources
description: How MCP resources let a server share files, schemas and other context by URI, and how clients find them with resources/list and fetch them with resources/read.
date: 2026-12-04
series: mcp-a-to-z
episode: 31
youtube: Az3oWOj5KAg
facebook: https://facebook.com/reel/1718737623172742
instagram: https://www.instagram.com/p/DgiAdqOmtcm/
tags: mcp, model context protocol, ai agents, resources, context
---
Not everything an agent needs is a tool call. **Sometimes it just needs to read something.** Last episode covered long-running work with Tasks. This one is about resources, the part of MCP built for reading.

## What a resource is

In the 2026-07-28 spec, "Resources allow servers to share data that provides context to language models, such as files, database schemas, or application-specific information." "Each resource is uniquely identified by a URI": `file:///project/src/main.rs`, a `git://` address, an `https://` link, or a scheme of your own, as long as "Custom URI schemes MUST be in accordance with RFC3986."

Resources are "application-driven, with host applications determining how to incorporate context based on their needs." The app might show a picker, let the user attach a file, or include resources automatically. A server that offers them "MUST declare the resources capability", and its `subscribe` and `listChanged` options are optional.

## Listing resources

Clients discover resources with `resources/list`, which "supports pagination": pass a `cursor`, get back a `nextCursor` until the list ends. Each entry has a `uri` and a `name`, and may add a `title`, `description`, `icons`, `mimeType` and `size` in bytes. The list may differ by authorization, but not from one connection to the next.

## Reading one

To get the data, the client sends `resources/read` with the URI and gets back a `contents` array. Each item carries its `uri` and `mimeType`, plus either `text` or a `blob` of binary data. "Servers MAY return multiple resource contents in response to a single resources/read request", for example "the contents of several files when a directory resource is read."

Scheme matters here. For `https://`, "Servers SHOULD use this scheme only when the client is able to fetch and load the resource directly from the web on its own." For `file://`, "the resources do not need to map to an actual physical filesystem": it is a naming scheme, not a promise of a disk.

## Annotations

Resources can carry hints for the client:

- `audience`: `"user"`, `"assistant"`, or both.
- `priority`: "A number from 0.0 to 1.0 indicating the importance of this resource."
- `lastModified`: an ISO 8601 timestamp.

A client can use these to decide what goes into the model's context first (general practice, not a spec rule).

## Errors and security

If a resource doesn't exist, "servers MUST return a JSON-RPC error with code -32602 (Invalid Params)", and must not return an empty `contents` array instead. Clients should also accept the older `-32002` code for backwards compatibility.

On security, "Servers MUST validate all resource URIs", and for files, "Servers MUST sanitize file paths to prevent directory traversal attacks." Access controls for sensitive resources are a SHOULD. In practice, treat every URI a client sends you as untrusted input (general practice).

**Next episode:** resource templates, where one URI template describes a whole family of resources.

> Give it a URI. Let the app read it.

## Sources

- [MCP specification 2026-07-28: Server, Resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)
