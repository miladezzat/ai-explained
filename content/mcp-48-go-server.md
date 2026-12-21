---
title: "Building an MCP server in Go with the official SDK"
slug: mcp-48-go-server
description: How to build a typed MCP server with the official Model Context Protocol Go SDK, from NewServer and AddTool to stdio and Streamable HTTP.
date: 2026-12-21
series: mcp-a-to-z
episode: 48
youtube: 3zhK1C9Pxbc
facebook: https://facebook.com/reel/1705000178017143
instagram: https://www.instagram.com/p/DhNy25VCd6m/
tags: mcp, model context protocol, go, golang, ai agents, tutorial
---
One generic function, and your Go struct becomes an MCP tool. **This is the official Go SDK.** [Last episode](https://ai.miladezzat.com/mcp-47-fastmcp/) used FastMCP for Python; this one builds the same kind of server in Go with [modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk), "the official Go software development kit (SDK) for the Model Context Protocol." At the time of writing its latest release is v1.9.1.

## Install and create a server

```
go get github.com/modelcontextprotocol/go-sdk/mcp
```

Then import the `mcp` package and create a server with a name and a version:

```go
server := mcp.NewServer(&mcp.Implementation{Name: "greeter", Version: "v1.0.0"}, nil)
```

## A typed tool

Define the input and output as plain Go structs. Optional `jsonschema` struct tags add the descriptions:

```go
type Input struct {
	Name string `json:"name" jsonschema:"the name of the person to greet"`
}
type Output struct {
	Greeting string `json:"greeting" jsonschema:"the greeting to tell to the user"`
}
```

The handler takes a context, the request and your typed input, and returns a result, your typed output and an error:

```go
func SayHi(ctx context.Context, req *mcp.CallToolRequest, input Input) (*mcp.CallToolResult, Output, error) {
	return nil, Output{Greeting: "Hi " + input.Name}, nil
}
```

Bind it with the generic `mcp.AddTool(server, &mcp.Tool{Name: "greet", Description: "say hi"}, SayHi)`. According to the [server docs](https://github.com/modelcontextprotocol/go-sdk/blob/main/docs/server.md), AddTool then:

1. Infers the input schema from your input type and the output schema from your output type.
2. Validates tool arguments against the input schema, and your output against the output schema.
3. Puts the output in the result's `StructuredContent`, "as well as the unstructured `Content`."
4. Turns an ordinary returned error into a tool error: "IsError is set to true."

Capabilities are inferred as well: "The server will have the tools capability if any tool is added before the server is connected to a client."

## Run it: stdio or Streamable HTTP

For a local client, run over standard input and output:

```go
server.Run(context.Background(), &mcp.StdioTransport{})
```

For remote clients, the [protocol docs](https://github.com/modelcontextprotocol/go-sdk/blob/main/docs/protocol.md) describe `StreamableHTTPHandler` as "an `http.Handler` that serves streamable MCP sessions." Create it with `mcp.NewStreamableHTTPHandler(getServer, opts)` and mount it like any other handler.

## Clients and spec support

The same package builds clients: `mcp.CommandTransport` runs your server binary and talks to it over stdio. The README's compatibility table says versions 1.7.0 and later support the 2026-07-28 spec and every earlier version back to 2024-11-05.

## Tip

General practice: keep your tool input structs small and give every field a `jsonschema` description. The model only sees the inferred schema, so those tags are your tool's documentation.

**Next episode:** Building a server in C# and .NET.

> Same protocol, Go types.

## Sources

- [MCP Go SDK repository (README)](https://github.com/modelcontextprotocol/go-sdk)
- [MCP Go SDK docs: server features](https://github.com/modelcontextprotocol/go-sdk/blob/main/docs/server.md)
- [MCP Go SDK docs: protocol and transports](https://github.com/modelcontextprotocol/go-sdk/blob/main/docs/protocol.md)
- [MCP Go SDK docs: quick start](https://github.com/modelcontextprotocol/go-sdk/blob/main/docs/quick_start.md)
