---
name: 2026-12-03 Repository Baseline
description: Baseline of chat's history up to 0.15.1, taken from the commit log and release commits, written when the history folder was created.
tags:
  - agents/history
  - area/repository
date: 2026-12-03
related:
  - "[[release-logs]]"
  - "[[tasks-overview]]"
---

# 2026-12-03 Repository Baseline

## Summary

Chat's history before `.agents/history/` existed, summarized from `git log` on `master`. Per-version detail is in [[release-logs]]; per-task detail is in the task records listed in [[tasks-overview]].

## Changes

- 2026-08-13: initial commit. Everything up to the first numbered release is recorded as 0.0.0: storage, the agent and retrieval, the web console, wallets, and the MCP client.
- 2026-10-13: 0.2.0 NeoForge jar and self-publishing releases; 0.3.0 on the MCAgents agents mod; 0.4.0 in game only, with the chat hologram.
- 2026-10-14 to 2026-10-17: 0.4.1 Release workflow; 0.5.0 Minecraft 26.3 beside 26.2; 0.6.0 Forge jar; 0.7.0 Minecraft 26.3 only; 0.8.0 shorter artifact ids; 0.9.0 on core alone.
- 2026-10-17: 0.10.0 Chat Sessions list and several chat holograms; 0.10.1 build scopes; 0.11.0 every G menu page a hologram; 0.12.0 chosen and custom providers.
- 2026-10-18: 0.13.0 per-chat models; 0.13.1 and 0.13.2 build-only changes; 0.14.0 no bundled sqlite-jdbc.
- 2026-10-22: 0.15.0 every file in `MCAgents/chat/`.
- 2026-10-31: 0.15.1 clean-up with no player-visible change.

## Verification

- `git log --format='%cs %s' | grep 'chore(release)'` on `master`.

## Agent Docs Updated

- None. This entry records history only.
