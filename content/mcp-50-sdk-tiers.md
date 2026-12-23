---
title: "The MCP SDK map: Tier 1 vs the other SDKs"
slug: mcp-50-sdk-tiers
description: The ten official Model Context Protocol SDKs, which are Tier 1, Tier 2 and Tier 3, and what conformance, triage and release rules each tier promises.
date: 2026-12-23
series: mcp-a-to-z
episode: 50
youtube: 1dzxozVvato
facebook: https://facebook.com/reel/1849950823002296
instagram: https://www.instagram.com/p/DhS88rmmKNq/
tags: mcp, model context protocol, sdk, conformance, ai agents, tutorial
---
Ten official MCP SDKs, and seven of them are Tier 1. **Here is the map.** [Last episode](https://ai.miladezzat.com/mcp-49-csharp-server/) built a server in C#; this one steps back and asks which SDK you can count on.

## Three tiers

The [SDKs page](https://modelcontextprotocol.io/docs/sdk) says official SDKs "are classified into tiers based on feature completeness, protocol support, and maintenance commitment." The tiers were adopted by SEP-1730 and are defined on the [SDK Tiers page](https://modelcontextprotocol.io/community/sdk-tiers):

- **Tier 1, fully supported:** implements "every non-experimental feature, including optional capabilities such as sampling and elicitation." Today that is **TypeScript, Python, C#, Go, Rust, Ruby and Swift**.
- **Tier 2, commitment to full support:** actively maintained and working toward full specification support. Today that is **Java**.
- **Tier 3, experimental:** "experimental, partially implemented, or specialized." Today that is **PHP and Kotlin**.

## What each tier promises

| Requirement | Tier 1 | Tier 2 |
| --- | --- | --- |
| Conformance tests | 100% pass rate | 80% pass rate |
| New protocol features | Before the new spec release | Within 6 months |
| Issue triage | Within 2 business days | Within a month |
| Critical bug resolution | Within 7 days | Within two weeks |
| Stable release | Required, with clear versioning | At least one |

Conformance is measured with the official [conformance test suite](https://github.com/modelcontextprotocol/conformance), which each SDK runs against its default branch. A critical bug is a `P0`: a security vulnerability with a CVSS score of 7.0 or higher, or a core failure that prevents basic MCP operations such as connecting, exchanging messages, or using tools, resources and prompts.

## Moving between tiers

Tiers are not permanent. If conformance tests on an SDK's latest stable release fail continuously for 4 weeks, a Tier 1 SDK drops to Tier 2 when any test fails, and a Tier 2 SDK drops to Tier 3 when more than 20% fail. Moving up works the other way: maintainers self-assess, open an issue with evidence, pass the threshold on their latest stable release, and the SDK Working Group approves.

Two things are not part of the tiers. Experimental features and protocol extensions, such as Tasks and MCP Apps, "are not required for any tier." And SDKs adopt new spec revisions on their own schedules, so a Tier 1 SDK may still lag behind on the newest revision.

## Tip

General practice: for production servers, start with a Tier 1 SDK in your language, then check its docs for the spec revisions it supports before you rely on a new feature.

**Next episode:** stdio servers: the "never print to stdout" rule and other traps.

> Same protocol, pick your tier.

## Sources

- [MCP docs: SDKs](https://modelcontextprotocol.io/docs/sdk)
- [MCP docs: SDK Tiers](https://modelcontextprotocol.io/community/sdk-tiers)
- [SEP-1730: SDKs tiering system](https://modelcontextprotocol.io/seps/1730)
- [MCP conformance test suite](https://github.com/modelcontextprotocol/conformance)
