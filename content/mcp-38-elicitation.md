---
title: MCP elicitation: asking the user with a form
slug: mcp-38-elicitation
description: How an MCP server asks the user for missing input with elicitation form mode, what the schema can hold, the accept, decline and cancel answers, and why secrets stay out of forms.
date: 2026-12-11
series: mcp-a-to-z
episode: 38
youtube: RbxkyjLKMVs
facebook: https://facebook.com/reel/3586923641487605
instagram: https://www.instagram.com/p/Dg0CPNsDyk6/
tags: mcp, model context protocol, ai agents, elicitation, tools
---
Your tool is halfway done and needs one answer from the user. **MCP lets it ask with a form.** Last episode covered returning resource links from tools. This one is about elicitation.

## What elicitation is

The [Elicitation page of the spec](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation) describes it as "a standardized way for servers to request additional information from users through the client." There are two modes:

- **Form mode:** "Servers can request structured data from users with JSON schemas to validate responses."
- **URL mode:** "Servers can direct users to external URLs for sensitive interactions that must not pass through the MCP client." That one gets its own episode next.

## The request

The server sends an `elicitation/create` request with a `message`, "a human-readable message explaining why the interaction is needed." In the 2026-07-28 spec it arrives inside an `InputRequiredResult`, and the client returns the answer "inside `inputResponses` on the retried request." (Multi round-trip requests get their own episode later in the series.)

Form mode adds a `requestedSchema`, "a JSON Schema defining the structure of the expected response." To keep forms simple, schemas "are limited to flat objects whose properties are strings, numbers, booleans, or enums," and "the only array properties allowed are multi-select enums." Strings can use the formats `email`, `uri`, `date` and `date-time`, and fields can carry default values that clients "SHOULD pre-populate."

The spec's own example asks: "Please provide your GitHub username." The client answers with `"action": "accept"` and `"name": "octocat"`.

## Three possible answers

Every response carries one of three actions:

- **accept:** the user submitted, and `content` holds the data.
- **decline:** "User explicitly declined the request."
- **cancel:** "User dismissed without making an explicit choice," for example by closing the dialog.

"Servers SHOULD NOT assume that elicitation requests will always succeed, and MUST handle cases where the user declines or cancels." The spec suggests offering alternatives on decline and asking again later on cancel.

## No secrets in forms

This is the rule to remember: "Servers MUST NOT use form mode elicitation to request sensitive information such as passwords, API keys, access tokens, or payment credentials." Those go through URL mode. A name or email address isn't banned outright, but the user can always review and decline.

Clients have duties too. They MUST make it clear which server is asking, "provide clear decline and cancel options," and for form mode "allow users to review and modify their responses before sending."

Clients that support it declare the `elicitation` capability with `form`, `url` or both, and "Servers MUST NOT send elicitation requests with modes that are not supported by the client."

## In the Python SDK

The [Python SDK docs](https://py.sdk.modelcontextprotocol.io/handlers/elicitation/) describe the answer you want as a Pydantic model, which becomes the JSON Schema the client sees. The recommended way to ask is a **resolver**: a parameter annotated `Annotated[T, Resolve(fn)]` that asks only when it must, and works on every connection. The direct `ctx.elicit()` call only works for clients on legacy connections.

**Next episode:** URL mode elicitation, secrets and third-party sign-in done safely.

> Missing an answer? Ask the user.

## Sources

- [MCP specification 2026-07-28: Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
- [MCP Python SDK: Elicitation](https://py.sdk.modelcontextprotocol.io/handlers/elicitation/)
