---
name: Agent Entry File
description: Entry point for AI agents working in MCAgents-Mods/chat (MCAgentsClient). Summarizes the repository and links to detailed docs, skills, current state, and history.
tags:
  - agents/entry
updated: 2026-12-03
---

# Agent Entry File

> [!info] Audience
> This file and everything under `.agents/` are written for AI agents working in this repository. Human-facing documentation lives in `README.md` and `wiki/`. `.claude/CLAUDE.md` imports this file.

`MCAgents-Mods/chat` holds MCAgentsClient, a client-side-only Minecraft mod for Fabric, NeoForge and Forge that puts an LLM chat agent in the game. It runs on MCAgents core (mod id `mcagents_core`), whose model client, tool registry, agent and G menu it uses. It talks to OpenRouter or a platform's own API with keys the player supplies, keeps conversations, keys and Knowledge Packs in a local SQLite database, and can host MCP servers it is asked to clone. It must stay fully usable with no network.

## Tech Stack

- Java 25, Gradle 9.7.1 via the committed wrapper.
- Minecraft 26.3 only, on Fabric, NeoForge and Forge; MCAgents core 0.14.0 (`gradle/libs.versions.toml`).
- SQLite through `sqlite-jdbc`, provided by the game, not bundled.
- JUnit tests in `common/`; GitHub Actions for publishing.

## Repository Map

| Path | Purpose |
|------|---------|
| `api/` | `chat-api`: contracts only. |
| `common/` | `chat-common`: storage, security, agent, retrieval, wallet, UI state, MCP host. No Minecraft. |
| `platforms/shared/` | `chat-shared`: start-up, holograms, buttons, against vanilla Minecraft. |
| `platforms/{fabric,neoforge,forge}/` | One mod jar per loader. |
| `gradle/libs.versions.toml` | Every dependency coordinate. |
| `.github/workflows/` | Publish and Release workflows. |
| `wiki/` | Human documentation and `wiki/logs/`. |
| `.agents/` | Agent docs, skills, state, history, decisions, task records. |

## Key Boundaries

- The mod works with no network and needs no server cooperation: [Offline-First Mandate](.agents/architecture/offline-first.md).
- `api/` is contracts only, `common/` never sees Minecraft, and core is compiled against but never bundled: [Module Layout](.agents/architecture/module-layout.md).
- Never block the client thread; every I/O contract returns a `CompletableFuture`: [Client Thread Rules](.agents/architecture/client-thread.md).
- Every file on disk lives in `MCAgents/chat/` and the player's files are never overwritten: [Local Player Data](.agents/architecture/local-data.md).
- Never fix a schema problem by deleting the database: [Local Database Schema](.agents/database/schema.md).
- Never log, display or send an API key anywhere but its platform: [API Key Handling](.agents/security/api-keys.md).

## External Integrations

- MCAgents core: `core-api` and `core-common` (`compileOnlyApi`) and `core-client` (`compileOnly`), from a `../core` checkout or GitHub Packages; the `mcagents_core` mod at runtime: [Gradle Build](.agents/gradle/gradle-build.md).
- Model providers (OpenRouter and platform APIs) through core's client: [Model Provider Integration](.agents/api/openrouter.md).
- External MCP servers cloned by git and run over stdio or HTTP: [MCP Host Rules](.agents/mcp/host.md).
- MetaMask through a one-shot loopback bridge: [Wallet Handshake](.agents/wallet/wallet-handshake.md).
- The owner's shared git and workflow conventions, served by the `lxagents-agents-base` MCP server: [Git Workflow](.agents/conventions/git-workflow.md).

## Documentation

### Architecture

- [Module Layout](.agents/architecture/module-layout.md): six modules, dependency chain, core.
- [Offline-First Mandate](.agents/architecture/offline-first.md): the rule that outranks every other.
- [Client Thread Rules](.agents/architecture/client-thread.md): futures and the client thread.
- [Local Player Data](.agents/architecture/local-data.md): `MCAgents/chat/` and its files.

### Features

- [Model Provider Integration](.agents/api/openrouter.md): routes, request shape, models, retries.
- [Local Database Schema](.agents/database/schema.md): tables and invariants.
- [SQLite Storage](.agents/database/sqlite-storage.md): the storage implementation.
- [Content Cache](.agents/cache/content-cache.md): what is cached in memory.
- [MCP Host Rules](.agents/mcp/host.md): the MCP client.
- [API Key Handling](.agents/security/api-keys.md): storing, encrypting and sending keys.
- [Wallet Handshake](.agents/wallet/wallet-handshake.md): addresses, bridge, cryptography.

### Platforms, Build and Conventions

- [Minecraft 26.x Client API](.agents/platforms/minecraft-client-api.md): renamed client APIs, mappings.
- [In-Game Entry Points](.agents/platforms/in-game-entry.md): chat's buttons on core's menu.
- [Gradle Build](.agents/gradle/gradle-build.md): toolchain, core resolution, jar assembly.
- [GitHub Workflows](.agents/ci/github-workflows.md): Publish and Release.
- [Repository Conventions](.agents/conventions/repository-conventions.md): standing rules.
- [Git Workflow](.agents/conventions/git-workflow.md): branches, commits, pull requests.
- [Human Documentation Map](.agents/documentation/human-docs-map.md): every `wiki/` page.
- [Release Logs](.agents/documentation/release-logs.md): every released version.

## Skills

- [Maintain Agent Docs](.agents/skills/agent-docs/maintain-agent-docs.md): at the start and end of every task.
- [Connect the Shared Instruction Server](.agents/skills/agent-docs/connect-shared-instructions.md): when `lxagents-agents-base` is not listed.
- [Run a Task Chain](.agents/skills/workflow/run-a-task-chain.md): for every multi-step request.
- [Build and Test](.agents/skills/gradle/build-and-test.md): before every pull request.
- [Run a Dev Client](.agents/skills/gradle/run-dev-client.md): to check holograms and pages by hand.
- [Release a Version](.agents/skills/release/release-a-version.md): the last task of a chain.

## State and History

- [Project Status](.agents/state/project-status.md): current state of the repository
- [Open Work](.agents/state/open-work.md): in-progress and planned work
- [Known Issues](.agents/state/known-issues.md): known bugs and limitations
- [History Index](.agents/history/history-index.md): chronological record of changes
- [Decisions Index](.agents/decisions/decisions-index.md): significant technical decisions
- [Task Records Overview](.agents/memory/tasks/tasks-overview.md): one record per task chain

## Working Rules

- Before starting a task, read Project Status, Open Work and Known Issues, and the task records that match the request.
- Run every multi-step request as a task chain: record on `plan/{slug}` first, release on `release/{version}` last.
- After changing the repository, update the affected `.agents/` files and add a history entry, as described in [Maintain Agent Docs](.agents/skills/agent-docs/maintain-agent-docs.md).
- Never write a session link or session identifier into anything committed or posted.
