---
name: 0005 Built on Core Alone
description: Chat builds on MCAgents core alone for the model client, tool calling, the agent and the G menu, compiled against and never bundled.
tags:
  - agents/decision
date: 2026-10-17
status: accepted
related:
  - "[[module-layout]]"
---

# 0005 Built on Core Alone

## Context

From 0.3.0 chat also depended on the separate MCAgents agents mod (`mcagents_agents`) for tool calling and the menu. Core 0.10.0 took that mod in.

## Decision

From chat 0.9.0, chat names core alone: tools, the agent and menu buttons come from core, and `mcagents_agents` is no longer required. Core is compiled against and provided in game by the `mcagents_core` mod.

## Consequences

- What core does is not written again in chat; changes to the model client, tool calling or the menu are made in core.
- A chat jar never carries a core class.

## Evidence

- `gradle/libs.versions.toml` (`mcagents-core`)
- `wiki/logs/0/9/0/CHANGELOG.md`
- `.agents/memory/tasks/core-agents.md`
