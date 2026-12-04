# 0.15.2

Released: 2026-12-04

Documentation only. The agent documentation in `AGENTS.md` and `.agents/` follows a new
layout; nothing a player can see changes. Still on core 0.14.0.

## Upgrading

- **Players: nothing to do.** The `v0.15.2` release carries
  `MCAgentsChatFabric-0.15.2+26.3.jar`, `MCAgentsChatNeoforge-0.15.2+26.3.jar` and
  `MCAgentsChatForge-0.15.2+26.3.jar`, which behave exactly like 0.15.1. Core 0.14.0 or newer
  is still all chat needs, and no file, setting or database changes.
- **Nothing to change in a build that depends on chat.** No public type moved or changed.

## Changed

- **Agent documentation.** `AGENTS.md` is a short index for AI agents. `.agents/` holds
  domain docs (`architecture/`, `api/`, `database/`, `cache/`, `mcp/`, `security/`, `wallet/`,
  `platforms/`, `gradle/`, `ci/`, `conventions/`, `documentation/`), procedures in `skills/`,
  the current state in `state/`, an append-only change record in `history/`, and decision
  records in `decisions/`. The old index tree, rules, agent wiki and memory state are gone;
  task records stay in `.agents/memory/tasks/`.
- Comments in the build scripts and three Java doc comments name the new agent files.
