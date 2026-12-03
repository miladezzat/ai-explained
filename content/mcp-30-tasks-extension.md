---
title: Long-running work in MCP: the Tasks extension
slug: mcp-30-tasks-extension
description: How the MCP Tasks extension lets a server answer a slow tools/call with a task handle, and how clients poll, answer input requests and cancel with tasks/get, tasks/update and tasks/cancel.
date: 2026-12-03
series: mcp-a-to-z
episode: 30
youtube: AaUG8hcyvLo
facebook: https://facebook.com/reel/1378132040937137
instagram: https://www.instagram.com/p/DgfbcRaoNfZ/
tags: mcp, model context protocol, ai agents, async, tasks
---
Some tool calls take minutes, or even hours. **MCP Tasks let the server answer later.** Last episode was about cacheable lists. This one is about long-running work.

## From experimental core to extension

In the 2026-07-28 release, "Tasks move out of the experimental core and into the `io.modelcontextprotocol/tasks` extension, with a poll-based `tasks/get` and a new `tasks/update`." The extension "allows a server to respond to a `tools/call` request with an asynchronous *task handle* instead of a final result." The spec says tasks suit "expensive computations and batch processing requests", and they "map naturally onto external job APIs." For now, `tools/call` is the only method that can become a task.

## Who decides

The client declares the extension in the request's `_meta` client capabilities. After that, "The server is the sole decider; clients do not signal task preference on the request itself." And the rule runs one way: "A server **MUST NOT** return `CreateTaskResult` to a client that did not include the extension capability on its request."

## The task handle

When the server makes a task, the result has `resultType: "task"` and a handle with fields like `taskId`, `status`, `createdAt`, `ttlMs` and `pollIntervalMs`. A task is always in one of five statuses: `working`, `input_required`, `completed`, `failed` or `cancelled`. A tool call that returns `isError: true` still counts as `completed`. `failed` is for JSON-RPC errors.

## Three methods

"The extension introduces three methods: `tasks/get`, `tasks/update`, and `tasks/cancel`."

- **`tasks/get`** returns the task's current state. Clients should respect `pollIntervalMs`. When the task completes, the result comes back inline, so there is no separate method to fetch it.
- **`tasks/update`** answers input requests. If the server needs something, the status becomes `input_required` and `tasks/get` includes `inputRequests`, such as an `elicitation/create` request. The client replies with `inputResponses` under the same keys, and the task goes back to `working`.
- **`tasks/cancel`** asks the server to stop. "Cancellation is **cooperative**": the request signals intent, and the server decides whether and when to honor it.

Servers may also push status changes as `notifications/tasks` on a `subscriptions/listen` stream, but polling is the baseline.

## Lifetime and security

`ttlMs` is the time to live from creation: "The server may discard the task after the TTL elapses." Clients should persist task IDs so they can resume polling after a restart.

Because a task ID works like a key, the spec is strict:

- "Servers **MUST** generate them with sufficient entropy that a third party cannot enumerate or guess them."
- "Servers **MUST** perform authentication and authorization checks on each task-related request."
- There is no `tasks/list`, so "a server cannot inadvertently leak the existence of one caller's tasks to another."

**Next episode:** resources, with URIs, MIME types and `resources/read`.

> Start it now. Collect it later.

## Sources

- [MCP Tasks extension specification (2026-07-28)](https://tasks.extensions.modelcontextprotocol.io/specification/2026-07-28/tasks)
- [MCP blog: The 2026-07-28 Specification](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
