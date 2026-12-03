---
name: Local Player Data
description: Every file chat keeps on a player's disk under MCAgents/chat/, which of them are sensitive, and how they are created, moved and never overwritten.
tags:
  - agents/domain
  - area/architecture
related:
  - "[[schema]]"
  - "[[host]]"
  - "[[0003-mod-files-under-mcagents-dir]]"
source-paths:
  - common/src/main/java/io/github/mcagentsmods/chat/common/ClientPaths.java
  - common/src/main/java/io/github/mcagentsmods/chat/common/agent/
updated: 2026-12-03
---

# Local Player Data

Every file chat keeps lives in `{minecraft_dir}/MCAgents/chat/`. `ClientPaths` is the one place that resolves these paths.

## Structure

| Path | Holds |
|------|-------|
| `MCAgents/chat/data.db` | SQLite: conversations, API keys, Knowledge Packs, settings, wallets. See [[schema]]. |
| `MCAgents/chat/AGENTS.md` | The player's persona and instructions, read at runtime. |
| `MCAgents/chat/mcps/{owner}/{repository}/` | Cloned MCP servers, with optional `mcp_servers.json`. See [[host]]. |

## Rules and Invariants

- Nothing goes loose at the root of `MCAgents/` or in the game directory. See [[0003-mod-files-under-mcagents-dir]].
- When a file moves, move it from the old place on start with core's `ModFiles.moveIfAbsent`, as `ClientPaths.moveLegacyFiles()` does for what chat kept in `MCAgents/` before 0.15.0.
- The game directory is resolved by the loader module and handed to `platforms/shared/`; `common/` receives a path.
- The runtime `AGENTS.md` is written by `FilePersonaStore` when missing and never rewritten afterwards, not even by an update. There is one `FilePersonaStore` per game session, held by `AgentFactory` and handed to every page. ^persona-file
- The schema is created idempotently at start-up, and a schema change ships as a migration, never as "delete the database".
- `data.db` and `mcp_servers.json` are as sensitive as each other: never log them, attach them to an issue, or commit a copy. Everything under `MCAgents/` is player data.

> [!warning] Two files named AGENTS.md
> The repository root `AGENTS.md` is this agent entry file. `{minecraft_dir}/MCAgents/chat/AGENTS.md` is the player's persona file. They are unrelated.
