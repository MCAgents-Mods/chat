---
name: Offline-First Mandate
description: The rule that outranks every other in chat, namely that the mod is client-only, needs no server cooperation, and stays fully usable with no network.
tags:
  - agents/domain
  - area/architecture
related:
  - "[[host]]"
  - "[[local-data]]"
updated: 2026-12-03
---

# Offline-First Mandate

Any change that makes the mod unusable without the network is a defect, whatever else it improves.

## Rules and Invariants

- The mod is client-side only. It never requires a server plugin, a server-side companion mod, or server cooperation. ^client-only
- The mod starts, loads and operates with no network. Stored conversations, Knowledge Packs, API keys and the whole GUI stay usable. ^works-offline
- The mod has no server of its own. Its only network calls go to a model provider the player configured and to a git host when asked to clone an MCP server.
- No code path blocks on either call at start-up or fails a local operation because one is unreachable.
- A failed network call is shown in the UI as a non-fatal message. It never throws out of a local operation and never leaves the database partly written.
- A missing API key disables answering, never the mod.

## Related

- [[host|MCP Host Rules]]: the mandate applied to MCP servers.
