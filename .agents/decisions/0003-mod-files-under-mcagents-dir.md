---
name: 0003 Mod Files Under MCAgents Directory
description: Every file chat keeps on disk lives in MCAgents/chat/ under the game directory, and files from MCAgents/ are moved there on start.
tags:
  - agents/decision
date: 2026-10-22
status: accepted
related:
  - "[[local-data]]"
---

# 0003 Mod Files Under MCAgents Directory

## Context

Before 0.15.0 chat kept `data.db`, `AGENTS.md` and `mcps/` loose in `MCAgents/`.

## Decision

On 2026-10-22 the owner set a permanent rule for every MCAgents mod: mod `{mod}` keeps its files in `.minecraft/MCAgents/{mod}/`, named for its repository. Chat uses `MCAgents/chat/`.

## Consequences

- `ClientPaths` is the one place that resolves chat's paths.
- `ClientPaths.moveLegacyFiles()` moves the old files on start with core's `ModFiles.moveIfAbsent`.

## Evidence

- `common/src/main/java/io/github/mcagentsmods/chat/common/ClientPaths.java`
- `wiki/logs/0/15/0/CHANGELOG.md`
- `.agents/memory/tasks/config-paths.md`
