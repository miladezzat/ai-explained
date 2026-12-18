---
title: "Your first MCP server in TypeScript (SDK v2)"
slug: mcp-45-typescript-server
description: Build a working MCP server with the TypeScript SDK v2, from npm init to a tool call in the MCP Inspector, following the SDK's own first-server tutorial.
date: 2026-12-18
series: mcp-a-to-z
episode: 45
youtube: woMffYlmQck
facebook: https://facebook.com/reel/914523031724683
instagram: https://www.instagram.com/p/DhGEgGEj6GY/
tags: mcp, model context protocol, typescript, ai agents, tutorial
---
Let's build a real MCP server in TypeScript. **One file, one tool, no build step.** [Last episode](https://ai.miladezzat.com/mcp-44-handles/) covered keeping state with handles; this one starts Module 6, building servers.

## SDK v2 in one paragraph

The [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)'s main branch is v2, "the stable release line, implementing the 2026-07-28 MCP spec." It ships split packages: `@modelcontextprotocol/server` to build servers and `@modelcontextprotocol/client` to build clients. v1 (`@modelcontextprotocol/sdk`) lives on the `v1.x` branch and gets bug fixes and security updates "for at least six months after the v2 release (2026-07-27)."

## Set up the project

Everything below follows the SDK's [Build your first server](https://github.com/modelcontextprotocol/typescript-sdk/blob/main/docs/get-started/first-server.md) tutorial. You need Node.js 20 or later:

```sh
mkdir weather && cd weather
npm init -y
npm pkg set type=module
npm install @modelcontextprotocol/server zod tsx
```

"`type=module` matters — the SDK ships ES modules only. `tsx` runs TypeScript directly, so there is no build step."

## Register a tool

In `src/index.ts`, write a `createServer` factory that builds an `McpServer` with a name and version, and registers one tool:

```ts
server.registerTool(
  'get-alerts',
  {
    description: 'Get the active weather alerts for a US state',
    inputSchema: z.object({
      state: z.string().length(2).describe('Two-letter US state code, e.g. CA')
    })
  },
  async ({ state }) => { /* fetch alerts from api.weather.gov */ }
);
```

`registerTool` takes a name, a config and an async handler. The input schema is the only schema you write: "From that one schema the SDK derives the JSON Schema the model sees, validates arguments before your handler runs, and infers the handler's argument types." Pass `{ "state": "California" }` and the SDK returns an input validation error before your code runs.

The handler returns **content**, a list of typed blocks; here, one text block with the alert headlines. If the weather API fails, return `isError: true`, which "marks a failed result the model can read and react to." (Tool results and errors were covered in [episode 21](https://ai.miladezzat.com/mcp-21-tool-anatomy/).)

## Serve it over stdio

At the end of the file:

```ts
void serveStdio(createServer);
console.error('weather MCP server running on stdio');
```

`serveStdio` "reads requests on stdin, writes responses to stdout, and calls `createServer` to build the instance that serves the connection." That is why the banner uses `console.error`: "stdout is the protocol channel. Log with `console.error` — one `console.log` corrupts the JSON-RPC stream."

## Run and test

`npx tsx src/index.ts` starts the server, which then waits quietly on stdin for a client. To call the tool without a host, launch it through the [MCP Inspector](https://ai.miladezzat.com/mcp-10-inspector/):

```sh
npx @modelcontextprotocol/inspector npx tsx src/index.ts
```

Click **Connect**, open **Tools**, pick `get-alerts`, enter `TX`, and run it.

## Tip

General practice: keep the `createServer` factory free of global state. The tutorial serves it over stdio, but the same factory can be served over HTTP later, where many clients connect to one process.

**Next episode:** Your first server in Python (SDK v2).

> One factory, one tool, served over stdio.

## Sources

- [MCP TypeScript SDK repository (README, main branch)](https://github.com/modelcontextprotocol/typescript-sdk)
- [TypeScript SDK docs: Build your first server](https://github.com/modelcontextprotocol/typescript-sdk/blob/main/docs/get-started/first-server.md)
- [MCP specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
