---
name: Project Status
description: Current state of chat, including implemented capabilities, what is proven in a real client, build and test health, versions, and the last change.
tags:
  - agents/state
updated: 2026-12-03
---

# Project Status

> [!abstract] Snapshot
> Chat 0.15.1 is released from `master`, built on core 0.14.0 for Minecraft 26.3 on Fabric, NeoForge and Forge. The chat hologram, every G menu page, chosen and custom providers, and per-chat models have been used in dev clients; the MCP host, the wallet handshake with real MetaMask, and the join-event server context have never run in a real game. The agent docs were rebuilt to the current layout on 2026-12-03.

## Implemented Capabilities

- Chat hologram: Chat Sessions pick list and one two-panel hologram per conversation, several at once. Seen working in dev clients. See [[in-game-entry]].
- G menu pages as holograms (KEYS, MODEL, PERSONA, WALLETS) and dialog holograms. Seen in a Fabric 26.3 dev client; opened on NeoForge and Forge.
- A full exchange with OpenRouter using the player's key; replies stored and rendered. Seen working.
- Chosen providers and custom providers, kept in core's global model. Seen against a loopback stub; no real platform API has been called.
- Per-chat chat and embedding models. Seen against a loopback stub provider.
- Storage: SQLite at `MCAgents/chat/data.db`, one connection on one thread. Without SQLite the mod runs and says it cannot save. See [[sqlite-storage]] and [[0004-sqlite-not-bundled]].
- Encrypted token storage with `MCAGENTS_CHAT_TOKEN_ENCRYPT_KEY`. Proven on the database file; no real player's database migrated. See [[0002-token-encryption-at-rest]].
- Retrieval: `KnowledgeRetriever` ranks stored packs by cosine similarity; `EmbeddingBackfill` embeds packs with the player's model; the Embedding switch turns it off. Tested against recording clients only.
- Persona file and server context: `FilePersonaStore` and `GameEnvironment`. No join event has ever fired in a real game.
- MCP client: clone, discover, run over stdio or HTTP, register tools in core's tool registry, route calls. Tested with a real child process; never started in a game. See [[host]].
- Wallets: multi-address MetaMask handshake over a loopback bridge. Tested with `TestSigner`; no real MetaMask signature checked. See [[wallet-handshake]].
- Prompt caching breakpoints. Request JSON verified; no `cached_tokens` figure read back.

## Not Built

- Streaming answers.
- A per-tool consent prompt.
- Any source of Knowledge Packs, or a page listing stored packs.
- Session search.
- Anything telling a new player the key is G.

## Build and Test Health

| Check | Command | Last Result | Verified |
|-------|---------|-------------|----------|
| Tests (422 `@Test` methods in `common/`) | `./gradlew :chat-common:test` | not run yet in this task | 2026-12-03 |
| Publish workflow | `.github/workflows/publish.yml` on `master` | pass for `v0.15.1` | 2026-10-30 |

## Versions and Environment

- `project-version` 0.15.1 (`gradle.properties`).
- MCAgents core 0.14.0 (`mcagents-core` in `gradle/libs.versions.toml`).
- Minecraft 26.3, Fabric Loader 0.19.5, Fabric API 0.162.0+26.3, Fabric Loom 1.18.4, NeoForge 26.3.0.76, ModDevGradle 2.0.148, Forge 26.3-66.0.11, ForgeGradle 7.0.40 (`gradle/libs.versions.toml`).
- Java 25; Gradle 9.7.1 (`gradle/wrapper/gradle-wrapper.properties`).

## Last Change

- [[2026-12-03-update-agent-docs|2026-12-03 Update Agent Docs]]
