---
title: "Building an MCP server in C# and .NET with the official SDK"
slug: mcp-49-csharp-server
description: How to build an MCP server with the official Model Context Protocol C# SDK, from NuGet packages and tool attributes to stdio and ASP.NET Core.
date: 2026-12-22
series: mcp-a-to-z
episode: 49
youtube: JKUQqwHb84E
facebook: https://facebook.com/reel/1191614490184177
instagram: https://www.instagram.com/p/DhQYl7hDUki/
tags: mcp, model context protocol, csharp, dotnet, ai agents, tutorial
---
Two attributes, and a C# method becomes an MCP tool. **This is the official C# SDK.** [Last episode](https://ai.miladezzat.com/mcp-48-go-server/) built a server in Go; this one does it in .NET with [modelcontextprotocol/csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk), "the official C# SDK for the Model Context Protocol, enabling .NET applications, services, and libraries to implement and interact with MCP clients and servers."

## Pick a package

The [getting started guide](https://github.com/modelcontextprotocol/csharp-sdk/blob/main/docs/concepts/getting-started.md) says the SDK ships as three NuGet packages:

- **ModelContextProtocol.Core**: client or low-level server APIs with the minimum set of dependencies.
- **ModelContextProtocol**: hosting, dependency injection and attribute-based discovery for clients and stdio servers. "This is the right starting point for most projects."
- **ModelContextProtocol.AspNetCore**: HTTP-based servers hosted in ASP.NET Core.

## A stdio server

```
dotnet new console
dotnet add package ModelContextProtocol
dotnet add package Microsoft.Extensions.Hosting
```

```csharp
var builder = Host.CreateApplicationBuilder(args);
builder.Logging.AddConsole(o => o.LogToStandardErrorThreshold = LogLevel.Trace);
builder.Services
    .AddMcpServer()
    .WithStdioServerTransport()
    .WithToolsFromAssembly();
await builder.Build().RunAsync();

[McpServerToolType]
public static class EchoTool
{
    [McpServerTool, Description("Echoes the message back to the client.")]
    public static string Echo(string message) => $"hello {message}";
}
```

The logging line sends all logs to stderr, so stdout carries only protocol messages. `WithToolsFromAssembly` finds every `[McpServerToolType]` class and registers each `[McpServerTool]` method. Prompts and resources follow the same pattern with their own type and method attributes.

## What a tool method can take

Per the [tools docs](https://github.com/modelcontextprotocol/csharp-sdk/blob/main/docs/concepts/tools/tools.md), parameters "are automatically deserialized from JSON and documented using `[Description]` attributes." A method can also ask for the `McpServer`, an `IProgress<ProgressNotificationValue>`, a `ClaimsPrincipal`, or any service registered through dependency injection. Returning a `string` gives a text content block; image and audio blocks are available for richer results.

## Over HTTP with ASP.NET Core

Add `ModelContextProtocol.AspNetCore`, call `.WithHttpTransport()` instead of the stdio transport, then `app.MapMcp()`. Stateless mode is now the default, and the [stateless docs](https://github.com/modelcontextprotocol/csharp-sdk/tree/main/docs/concepts/stateless) recommend that most servers keep sessions off. For a local HTTP server, the guide says to keep accepted host names limited to loopback values, which helps protect against DNS rebinding.

## Clients and spec support

The same SDK builds clients, and `McpClientTool` inherits from `AIFunction`, so listed tools plug straight into any `IChatClient`. According to [docs/versioning.md](https://github.com/modelcontextprotocol/csharp-sdk/blob/main/docs/versioning.md), the 2.0.0 SDK implements the 2026-07-28 spec while staying compatible with peers that negotiate 2025-11-25 and earlier.

## Tip

General practice: give every tool and every parameter a `[Description]`. The model only sees the generated schema, so those strings are your tool's documentation.

**Next episode:** The SDK map: Tier 1 vs other SDKs.

> Same protocol, .NET attributes.

## Sources

- [MCP C# SDK repository (README)](https://github.com/modelcontextprotocol/csharp-sdk)
- [MCP C# SDK docs: getting started](https://github.com/modelcontextprotocol/csharp-sdk/blob/main/docs/concepts/getting-started.md)
- [MCP C# SDK docs: tools](https://github.com/modelcontextprotocol/csharp-sdk/blob/main/docs/concepts/tools/tools.md)
- [MCP C# SDK docs: versioning](https://github.com/modelcontextprotocol/csharp-sdk/blob/main/docs/versioning.md)
