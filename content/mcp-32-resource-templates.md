---
title: Resource templates in MCP: URI templates
slug: mcp-32-resource-templates
description: How MCP resource templates use RFC 6570 URI templates to expose whole families of resources, how clients list and fill them, and how to keep template parameters safe.
date: 2026-12-05
series: mcp-a-to-z
episode: 32
youtube: nhl5rEKqXsY
facebook: https://facebook.com/reel/1039806489155020
instagram: https://www.instagram.com/p/Dgklzecl56h/
tags: mcp, model context protocol, ai agents, resources, security
---
Some servers have millions of possible resources. **You can't list them all, so MCP uses templates.** Last episode covered resources and `resources/read`. This one is about resource templates.

## One pattern, many resources

In the 2026-07-28 spec, "Resource templates allow servers to expose parameterized resources using URI templates." The syntax is the standard one from RFC 6570: placeholders in curly braces. The spec's example is `file:///{path}`, named "Project Files": a single template that covers every file in the project, instead of one list entry per file.

## Listing templates

Clients discover templates with `resources/templates/list`. Like `resources/list`, it "supports pagination and caching": pass a `cursor`, get back a `nextCursor`. Each template has a `uriTemplate` and a `name`, plus optional `title`, `description`, `mimeType`, `icons` and `annotations`.

The spec's example response also carries `"ttlMs": 300000` and `"cacheScope": "public"`, so a client can reuse the list for five minutes (see episode 29 on cacheable lists).

## Using a template

A client fills in the placeholders to get a concrete URI, say `file:///src/main.rs`, and reads it with `resources/read` like any other resource. To help users pick values, "Arguments may be auto-completed through the completion API", which gets its own episode later in this module.

On the server side, the Python SDK makes this short:

```python
@mcp.resource("books://{isbn}")
def get_book(isbn: str): ...
```

"The placeholder maps to the `isbn` parameter, so a client reading `books://978-0441172719` calls `get_book("978-0441172719")`." Declare a more specific type, such as `int`, and the SDK converts it for you.

## Parameters are untrusted input

The Python SDK docs put it plainly: "Template parameters come from the client." A template like `file:///{path}` is an open invitation to try `../../etc/passwd`.

- By default, the Python SDK rejects parameters that would escape their starting directory with `..` components, absolute paths, and null bytes.
- For filesystem access it recommends `safe_join`, which "remains the containment boundary."
- The spec itself says "Servers MUST validate all resource URIs" and "MUST sanitize file paths to prevent directory traversal attacks."

Whatever SDK you use, resolve the final path and check that it is still inside the directory you meant to expose before you read it (general practice, not a spec rule).

**Next episode:** resource subscriptions, and how clients hear that a resource changed.

> Write the pattern once. Fill in the blanks.

## Sources

- [MCP specification 2026-07-28: Server, Resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)
- [MCP Python SDK: URI templates and path safety](https://py.sdk.modelcontextprotocol.io/servers/uri-templates/)
- [RFC 6570: URI Template](https://datatracker.ietf.org/doc/html/rfc6570)
