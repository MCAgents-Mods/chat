---
name: 0001 Only the Latest Minecraft Release
description: Chat supports exactly one Minecraft version, the latest release, with the game version kept in jar names but not in artifact ids.
tags:
  - agents/decision
date: 2026-10-16
status: accepted
related:
  - "[[minecraft-client-api]]"
---

# 0001 Only the Latest Minecraft Release

## Context

From 0.5.0 chat built every loader jar for Minecraft 26.2 and 26.3, doubling every build, release and dev-client check for players who can update the game.

## Decision

The owner decided, as permanent, on 2026-10-16: chat and every MCAgents mod support exactly one Minecraft version, the latest release (26.3 today). No older version is kept, restored or added beside it.

- Jar names keep the game version as a suffix: `MCAgentsChatFabric-{version}+26.3.jar`.
- Gradle project names and artifact ids do not carry it.
- The catalog names the version once, in one block (`minecraft`, `fabric-api`, `neoforge`, `forge`). Since 0.13.2 each Minecraft-facing module is one folder with one `build.gradle`.

## Consequences

- Moving to a new release replaces that block and Forge's pack format in one change, and bumps the minor version.
- The Minecraft version must match core's; a mod built for another Minecraft than core's cannot load beside it.

## Evidence

- `gradle/libs.versions.toml`
- `wiki/logs/0/7/0/CHANGELOG.md`
- `.agents/memory/tasks/latest-minecraft.md`
