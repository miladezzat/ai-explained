---
title: "MCP multi round-trip requests: input_required and inputResponses"
slug: mcp-40-round-trips
description: How an MCP server asks for more input mid-call without keeping state, using input_required results, inputResponses and a signed requestState.
date: 2026-12-13
series: mcp-a-to-z
episode: 40
youtube: xd55UQL9dB4
facebook: https://facebook.com/reel/2174640060088158
instagram: https://www.instagram.com/p/Dg5MVURgDvV/
tags: mcp, model context protocol, ai agents, mrtr, security
---
Your server needs an answer mid-call, but keeps no state. **MCP solves it with multi round-trip requests.** Last episode covered URL-mode elicitation. This one covers the pattern that now carries every question a server asks the client: elicitation, sampling and roots.

## A breaking change

The [specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr) says Multi Round-Trip Requests (MRTR) "was introduced in this version" and "replaces the previous approach of sending server-initiated requests." Servers must send `roots/list`, `sampling/createMessage` and `elicitation/create` this way. "The previous pattern of server-initiated requests is no longer supported. This is a breaking change."

The goal is to ask for more input "without requiring a shared storage layer across server instances or requiring stateful load balancing."

## The flow

1. The client calls a tool, for example `tools/call` with id 1.
2. The server answers with an `InputRequiredResult`: `resultType: "input_required"`. That ends the first request. The spec's diagram labels it "Initial Request Terminated."
3. The client gathers the answers and retries the original call, with a new JSON-RPC id.
4. The server finishes and returns the normal result.

## inputRequests and inputResponses

`inputRequests` is a map. Keys are server-assigned identifiers, unique within the request. Values must be an `ElicitRequest`, a `CreateMessageRequest` or a `ListRootsRequest`. The spec's example asks for a GitHub username under the key `github_login`.

On the retry, the client sends `inputResponses`, a map that uses the same keys:

```json
{ "github_login": { "action": "accept", "content": { "name": "octocat" } } }
```

## requestState

The server may also return `requestState`, "an opaque string meaningful only to the server." The client "**MUST** echo back the exact value" on the retry and "**MUST NOT** inspect, parse, modify, or make any assumptions" about it. Because the state travels with the request, any server instance can handle the retry, with no session memory.

Only three requests support MRTR: `tools/call`, `prompts/get` and `resources/read`.

## Treat requestState as hostile

It passes through the client, so servers "**MUST** treat `requestState` as an attacker-controlled input." If it affects authorization, resource access or business logic, servers must protect its integrity, "e.g. HMAC or AEAD", and must reject state that fails verification.

To limit replay, servers should put three things inside the protected state and check them: the authenticated principal, a short expiry (TTL), and an identifier for the original request, such as the method name and a digest of its key parameters. The spec warns this does not by itself make the state single-use; one-time actions must be enforced on the server.

## More server rules

- Don't put requests in `inputRequests` for capabilities the client hasn't declared, such as `elicitation`.
- Don't assume the client will answer or retry.
- If the retry is missing information the server needs, the server should send a new `InputRequiredResult` asking again, "rather than returning an error."

## Tip

General practice: keep `requestState` small. Store a short signed reference to your own data rather than a whole conversation, so retries stay fast and easy to verify.

**Next episode:** Sampling, letting a server borrow the client's model.

> Ask, return, then retry with the answers.

## Sources

- [MCP specification 2026-07-28: Multi Round-Trip Requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr)
