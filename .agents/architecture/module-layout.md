---
name: Module Layout
description: Chat's six Gradle modules, what each holds, the one-way dependency chain, and how MCAgents core is compiled against but never bundled.
tags:
  - agents/domain
  - area/architecture
related:
  - "[[offline-first]]"
  - "[[client-thread]]"
  - "[[gradle-build]]"
source-paths:
  - api/
  - common/
  - platforms/
  - settings.gradle
updated: 2026-12-03
---

# Module Layout

Chat (MCAgentsClient) is a client-only mod in six Gradle modules under base package `io.github.mcagentsmods.chat`. `settings.gradle` maps the Gradle names to directories, and the two deliberately differ. The design is explained for humans in `wiki/information/architecture.md`.

## Structure

| Path | Gradle module | Holds | May depend on |
|------|---------------|-------|---------------|
| `api/` | `chat-api` | Contracts only: `MCAgents` (identity, disk layout), `api.model`, `api.agent`, `api.wallet`, `api.storage`, `api.mcp`. | The JDK and core's API. |
| `common/` | `chat-common` | Implementations: `ClientPaths`, `common.storage.sqlite`, `common.security` (`TokenCipher`), `common.agent` (`ChatModelClients`, `CachingModelClient`, `PromptAssembler`, `KnowledgeRetriever`, `FilePersonaStore`, `OpenRouterAgent`), `common.wallet`, `common.ui` (`ChatSessions`, `ChatConversation`), `common.mcp`, `common.cache`. No Minecraft on the classpath. | `api/`, core, plain JVM libraries. |
| `platforms/shared/` | `chat-shared` | Everything Minecraft-specific every loader shares: `ChatRuntime`, `client.ChatButtons`, the chat and page holograms, `client.GameEnvironment`, `client.AgentFactory`. No loader type. | All of the above and vanilla Minecraft. |
| `platforms/fabric/` | `chat-fabric` | `MCAgentsClientMod` and `fabric.mod.json`. | All of the above, Fabric. |
| `platforms/neoforge/` | `chat-neoforge` | `MCAgentsNeoForgeClient` and `META-INF/neoforge.mods.toml`. | All of the above, NeoForge. |
| `platforms/forge/` | `chat-forge` | `MCAgentsForgeMod`, `MCAgentsForgeClient`, `META-INF/mods.toml` and `pack.mcmeta`. | All of the above, Forge. |

The chain is one-way: `api/` ← `common/` ← `platforms/shared/` ← the three loader modules.

## Rules and Invariants

- `api/` holds contracts only: interfaces, records, enums, sealed types, abstract classes. No logic, no I/O, no third-party dependency. Core's types are not third-party.
- A contract stays in `api/` even when only one module implements it.
- `common/` compiles and tests without Minecraft. If a class there needs a Minecraft type, pass the value in through an `api/` contract instead. ^no-minecraft-in-common
- Nothing in `api/` or `common/` imports `net.minecraft.*` or a loader package. Nothing in `platforms/` re-implements logic that belongs below it.
- A loader module holds only its entry point, button registration, tick and connection events, and the game directory it hands to `ChatRuntime.start`.
- A test double used by two modules lives in `common/src/testFixtures/`.

## MCAgents Core

- Core is compiled against, never bundled: `core-api` and `core-common` are `compileOnlyApi` in `api/` and `common/`; `core-client` is `compileOnly` in `platforms/shared/`. The `mcagents_core` mod provides them in game, and the loader manifests depend on it. ^core-not-bundled
- What core does is not written again here. The model client, transport, request types, model naming, the tool registry, the agent and the G menu are core's; change them in core.
- Chat registers its tools in core's tool registry and answers through core's agent.
- Core's test fixtures are requested by capability `io.github.mcagentsmods:common-test-fixtures`, not with `testFixtures(libs.core.common)`.

## Related

- [[gradle-build|Gradle Build]]: how core is resolved and how the jar is assembled.
- [[offline-first|Offline-First Mandate]]: the rule that outranks every other.
