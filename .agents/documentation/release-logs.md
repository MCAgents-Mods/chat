---
name: Release Logs
description: The layout of chat's versioned change logs under wiki/logs/ and the list of every released version, newest first.
tags:
  - agents/domain
  - area/documentation
related:
  - "[Release a Version](../skills/release-a-version/SKILL.md)"
  - "[[human-docs-map]]"
source-paths:
  - wiki/logs/
updated: 2026-12-04
---

# Release Logs

Every released version has a directory `wiki/logs/{Major}/{Minor}/{Patch}/` (numeric segments only, no `v`, no padding) holding `CHANGELOG.md`. The Release workflow uses that file as the GitHub release notes.

## Rules and Invariants

- Creating a version directory is a version claim and needs the owner's approval. See [[repository-conventions#^version-rule]].
- Add a row to the table below in the same commit that adds a version directory.
- A version directory may also hold `MIGRATION.md`, `BREAKING.md`, `UPGRADE.md` or `NOTES.md`.

## Versions

| Version | Directory | Summary |
|---------|-----------|---------|
| 0.15.2 | `wiki/logs/0/15/2/` | Documentation only: the agent docs in `AGENTS.md` and `.agents/` follow the new layout; nothing a player sees changes; still on core 0.14.0. |
| 0.15.1 | `wiki/logs/0/15/1/` | A clean-up with no player-visible change: the wallet bridge's HTTP plumbing (`LoopbackHttp`) and the MCP host's watch loop (`McpConfigWatcher`) are classes of their own; still on core 0.14.0. |
| 0.15.0 | `wiki/logs/0/15/0/` | Every file chat keeps (`data.db`, `AGENTS.md`, `mcps/`) is in `MCAgents/chat/`, moved there from `MCAgents/` on first start; on core 0.14.0, whose files moved to `MCAgents/core/`. |
| 0.14.0 | `wiki/logs/0/14/0/` | The mod jars no longer carry `sqlite-jdbc` (about 12.3 MB to about 360 KB); a game without SQLite says chat cannot save anything; Forge's Jar-in-Jar plugin is gone; core stays 0.13.0. |
| 0.13.2 | `wiki/logs/0/13/2/` | Build only: one `build.gradle` per platform module with no `26.3/` subproject, the catalog naming the Minecraft version once; the jars are unchanged; core stays 0.13.0. |
| 0.13.1 | `wiki/logs/0/13/1/` | Build only: the loader modules `implementation` chat's own modules while the loader, Fabric API and core stay `compileOnly`; the jars are unchanged; core stays 0.13.0. |
| 0.13.0 | `wiki/logs/0/13/0/` | MODEL under each conversation opens a Chat Model page: its own chat and embedding model, or the global ones; packs are re-embedded in a conversation's own embedding model; core stays 0.13.0. |
| 0.12.0 | `wiki/logs/0/12/0/` | The picked provider is called at its own address; a chat and an embedding provider, any number of custom providers on the Models page; the models move into core 0.13.0's global model. |
| 0.11.0 | `wiki/logs/0/11/0/` | Every G menu page is a hologram: Keys, Models, Persona and Wallets, and their questions as dialog holograms; the flat screens are gone; core 0.12.0. |
| 0.10.1 | `wiki/logs/0/10/1/` | Build only: nothing is `implementation` any more; sqlite-jdbc is `compileOnly` in `common/`, so published `chat-common` no longer asks for it; the jars are unchanged. |
| 0.10.0 | `wiki/logs/0/10/0/` | CHAT opens a Chat Sessions list with NEW CHAT on its title bar; each conversation gets its own chat hologram, several at once, and the open ones are faded in the list; core 0.11.0. |
| 0.9.0 | `wiki/logs/0/9/0/` | Chat on core alone: tools, the agent and menu buttons from core 0.10.0, which took in the agents mod; `mcagents_agents` no longer required. |
| 0.8.0 | `wiki/logs/0/8/0/` | Artifact ids without the repeated `mcagents-`, as in `chat-common`; only the library modules published; core 0.9.0 and agents 0.5.0. |
| 0.7.0 | `wiki/logs/0/7/0/` | Minecraft 26.3 only; ids without the Minecraft version; core 0.8.0 and agents 0.4.0; releases carry three jars. |
| 0.6.0 | `wiki/logs/0/6/0/` | A Forge jar for Minecraft 26.2 and 26.3, with SQLite nested as Jar-in-Jar; releases carry six jars. |
| 0.5.0 | `wiki/logs/0/5/0/` | Minecraft 26.3 beside 26.2: one jar per loader and Minecraft version, artifact ids suffixed with the version; core 0.7.0 and agents 0.3.0 required. |
| 0.4.1 | `wiki/logs/0/4/1/` | The Release workflow attaches the Fabric and NeoForge jars to each version's GitHub release; no code changes. |
| 0.4.0 | `wiki/logs/0/4/0/` | In game only: the website and the chat screen go, CHAT opens a three-panel chat hologram, and keys, models, the persona and wallets get their own buttons on the MCAgents menu. |
| 0.3.0 | `wiki/logs/0/3/0/` | Runs on MCAgents agents: MCP servers as tool categories, answers through the agents mod's agent, and a Chat button on the agents screen in place of chat's G key. |
| 0.2.0 | `wiki/logs/0/2/0/` | A NeoForge jar, every module published as `mcagents-chat-{module}`, and releases that publish themselves to GitHub Packages. |
| 0.1.0 | `wiki/logs/0/1/0/` | Runs on MCAgents core: core's model client and shared web console, and MCP servers that wait for the player's approval. |
| 0.0.0 | `wiki/logs/0/0/0/` | Everything built so far — the instruction system and build, storage, the agent and retrieval, the web console and its provider selectors, wallets, and the MCP client and its tool routing. |
