---
title: "MCP URL-mode elicitation: secrets and third-party sign-in done safely"
slug: mcp-39-url-elicitation
description: How an MCP server sends the user to a trusted web page for API keys, payments and third-party OAuth, and the URL, consent and phishing rules that keep it safe.
date: 2026-12-12
series: mcp-a-to-z
episode: 39
youtube: p-lWrm53w6w
facebook: https://facebook.com/reel/1157102807238066
instagram: https://www.instagram.com/p/Dg2thdvn7_D/
tags: mcp, model context protocol, ai agents, elicitation, security
---
Never ask for an API key in a chat form. **MCP sends the user to a web page instead.** Last episode covered form mode elicitation. This one covers the other mode: URL mode.

## What URL mode is

In URL mode, "Servers can direct users to external URLs for sensitive interactions that must _not_ pass through the MCP client." The [specification](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation) calls it "essential for auth flows, payment processing, and other sensitive or secure operations." It was introduced in the `2025-11-25` version, and the spec notes its design may still change.

The request is an `elicitation/create` with `mode: "url"`, a `message`, and the `url` the user should open:

```json
{ "mode": "url", "url": "https://mcp.example.com/ui/set_api_key",
  "message": "Please provide your API key to continue." }
```

## Accept is not done

When the user agrees, the client answers `action: "accept"`. That "indicates that the user has consented to the interaction. It does not mean that the interaction is complete." The real work happens out of band. When the client retries the original request, the server checks whether that step has finished, and either returns the result or asks again.

## Secrets and third-party sign-in

For an API key, the server points the user to an HTTPS page on a trusted domain, the user types the key there, and the server stores it bound to that user's identity. That way "sensitive credentials never pass through the LLM context, MCP client or any intermediate MCP servers."

For third-party sign-in, "MCP servers act as OAuth clients to third-party resource servers." Three rules keep the boundaries clear:

- URL mode is not MCP authorization: "MCP servers **MUST NOT** rely on URL mode elicitation to authorize users for themselves."
- The server must not reuse the client's token for the third party. That would be token passthrough, which is forbidden.
- "The MCP server **MUST NOT** transmit credentials obtained through URL mode elicitation to the MCP client."

## Rules for clients

Clients must not prefetch the URL, must not open it without explicit consent, and must show the full URL first. They must open it in a way the client and the model cannot inspect. On iOS, the spec says SFSafariViewController is good and WKWebView is not.

## Rules for servers

Servers must not put credentials or personal data in the URL, and must not send a pre-authenticated URL, "as the URL could be used to impersonate the user by a malicious client."

## The phishing risk

An attacker can start an elicitation, then trick a victim into opening the link. If the server doesn't check, the victim's third-party tokens end up bound to the attacker's account. So the server "MUST ensure that the user who started the elicitation request ... is the same user who completes the authorization flow." The spec's example sends users to the server's own connect page first, which checks their session (for example by comparing the `sub` claim) before redirecting to the third-party sign-in.

## In the Python SDK

The [Python SDK](https://py.sdk.modelcontextprotocol.io/handlers/elicitation/) has `ctx.elicit_url()`, which "takes the message, the **URL** to visit, and an `elicitation_id` you choose."

## Tip

General practice: treat every elicitation URL like a login link. Keep it short-lived, tie it to one user, and make the page say clearly which service is asking and why.

**Next episode:** Multi round-trip requests, `input_required` and `inputResponses`.

> Secrets belong on a trusted page, not in the chat.

## Sources

- [MCP specification 2026-07-28: Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
- [MCP Python SDK: Elicitation](https://py.sdk.modelcontextprotocol.io/handlers/elicitation/)
