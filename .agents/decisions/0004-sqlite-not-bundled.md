---
name: 0004 SQLite Is Not Bundled
description: The mod jars no longer carry sqlite-jdbc; the game must provide it, and without it chat runs and says it cannot save anything.
tags:
  - agents/decision
date: 2026-10-18
status: accepted
related:
  - "[[gradle-build]]"
  - "[[sqlite-storage]]"
---

# 0004 SQLite Is Not Bundled

## Context

Up to 0.13.2 every loader jar nested `sqlite-jdbc`, about 12 MB of native libraries, making each jar over 12 MB.

## Decision

On 2026-10-18 the owner asked for `sqlite-jdbc` to be taken out of the jars and declared only `compileOnly`, plus `runtimeOnly` for the dev client. Released in 0.14.0.

## Consequences

- No chat jar carries a third-party library.
- Without SQLite, `ChatRuntime` enters `StorageState.NO_SQLITE` and the holograms say "SQLite is not installed, so chat cannot save anything." The game does not crash.
- A plain sqlite-jdbc jar in `mods/` does not count: Fabric and NeoForge skip it as not a mod.

## Evidence

- `platforms/shared/src/main/java/io/github/mcagentsmods/chat/shared/ChatRuntime.java`
- `wiki/logs/0/14/0/CHANGELOG.md`
- `.agents/memory/tasks/no-bundled-sqlite.md`
