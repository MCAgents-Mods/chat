---
name: Task Records Overview
description: Lists every task record in chat's .agents/memory/tasks/, so an agent can find the record that matches a request and continue it instead of restarting.
tags:
  - agents/overview
  - area/tasks
updated: 2026-12-03
---

# Task Records Overview

Each task chain has one record, `.agents/memory/tasks/{slug}.md`, created by task 1 on `plan/{slug}` and appended to by every later task in the same commit as its work. Records are history: never rewrite one except to fix a fact or a broken link. Read the records that match a request before planning it.

## Records

- [[agent-docs|Agent Docs Restructure]]: Task record for rebuilding AGENTS.md and .agents/ in chat to the owner's agent-docs layout (domain docs, skills, state, history, decisions), released as 0.15.2.
- [[agents-activation-sync|Agent Activation Sync]]: Applying the shared set's outstanding consumer actions — why branching-strategy never fired, what AGENTS.md was missing, and what the audit found.
- [[agents-adoption|Agents Adoption]]: Moving chat's tool calling onto the agents mod — MCP servers as agents tool categories, the answer through ToolAgent, the Chat button on the agents screen in place of chat's G key, and the 0.3.0 release.
- [[agents-setup|Agent Instruction Setup]]: Record of the agent instruction system setup for MCAgentsClient — mode, decisions, branch, and what was proposed but not created.
- [[artifact-ids|Shorter Artifact Ids, Library Modules Only]]: Dropping the repeated mcagents- from every published artifact id, publishing only api, common and shared and never the loader jars, on core 0.9.0 and agents 0.5.0, and releasing 0.8.0 with it.
- [[central-service-removal|Removing the Central Service Client]]: Removing the mod's client for the central service at mcagents.mcrealms.space after its repository was deleted — what goes, what stays, and the plan.
- [[central-service|Reaching the Central Service]]: Record of the central-service work — the cold-start design, the model default change, the base knowledge pack, and what the live service actually answered.
- [[chat-hologram|Chat Hologram]]: Removing chat's website and web console button, moving the chat screen onto core's hologram as three panels (Sessions, Conversation, User Prompt), chat's buttons on the agents menu, and the 0.4.0 release.
- [[claude-md-import|The CLAUDE.md Import]]: Making Claude Code read this repository's AGENTS.md through an import rather than a copy — the plan, and why the file is one line of content.
- [[code-cleanup|Code Cleanup and Command Permissions]]: Splitting chat's two largest mixed-purpose classes — the wallet bridge's HTTP plumbing and the MCP host's watch loop — with no behaviour change, and releasing 0.15.1.
- [[compile-only|CompileOnly Instead of Implementation]]: Replacing every implementation dependency with compileOnly (plus a dev-client runtimeOnly line in the unpublished loader modules), so published chat-common no longer asks for sqlite-jdbc, released as a patch.
- [[config-paths|Chat's Files in MCAgents/chat/]]: Moving every file chat keeps on disk into MCAgents/chat/ — the database, AGENTS.md and the MCP folder — moving a player's old files there on first start, on core 0.14.0, released as 0.15.0.
- [[console-dialogs|Dialogs, and What a Button is Allowed to Cost]]: Why the console draws its own dialogs, what each sync button is now allowed to do, and the self-inflicted deletion that a browser caught.
- [[core-adoption|Adopting Core]]: Chat adopting MCAgents-Mods/core — calling core's model client instead of its own, registering its pages into core's web console, the security review, and the 0.1.0 release.
- [[core-agents|Chat on Core Alone]]: Moving chat onto core alone once the agents mod became part of MCAgents core — tools, the agent and the menu buttons from core's packages, the agents dependency and manifest entries dropped — and releasing it as a minor.
- [[embedding-switch|Retrieval and the Embedding Switch]]: Knowledge retrieval and the embedding on/off switch — what was missing, the decisions not to relitigate, and what is proven versus only compiled.
- [[flat-platforms|One Build.gradle Per Platform Module]]: Folding each platform module's 26.3 subproject and its {module}.gradle into one platforms/{module}/build.gradle, with no version folder left, released as a patch.
- [[forge-platform|Forge Platform]]: Adding a Forge platform to chat — a Forge jar for Minecraft 26.2 and 26.3 that nests SQLite as Jar-in-Jar — and the release that ships it.
- [[game-provider-selector|Provider Selection in the Game GUI]]: Bringing provider selection into the game GUI — the key screen's platform dropdown, the model screen's provider row, and why the offered list moved into api/.
- [[gui-play-testing|GUI Defects Found by Play-testing]]: What running the mod in a real client found that the test suite structurally could not, and the one mistake made twice.
- [[hologram-pages|Chat Pages as Holograms]]: Every agents menu page chat adds (Keys, Models, Persona, Wallets) and every dialog they or the chat hologram open, rebuilt as holograms from core 0.12.0's form panel; the flat screens deleted; released as a minor.
- [[knowledge-downloads|Downloads, and Embedding on the Client]]: Per-pack download, where each update check happens, and why embedding is the client's job — decisions not to relitigate, and what is proven versus only compiled.
- [[knowledge-lifecycle|The Life of a Pack on One Machine]]: A pack's life on one machine — arriving, being embedded, going stale, and being removed — and why the catalog panel never hides.
- [[latest-minecraft|Only the Latest Minecraft Version]]: Dropping Minecraft 26.2 so chat supports only the latest release (26.3), removing the Minecraft suffix from project and artifact ids, on core 0.8.0 and agents 0.4.0, and releasing 0.7.0.
- [[loader-platforms|Loader Platforms]]: Renaming chat's jars to MCAgentsChat{Module} and its artifact ids to mcagents-chat-{module}, and splitting the mod into platforms/{shared, fabric, neoforge} so it ships a NeoForge jar.
- [[mcp-connector-bootstrap|MCP Connector Bootstrap]]: Making the shared-instruction connector survive a session — the committed registration, the ignored checkout, and why the server id is not the repository name.
- [[mcp-host|MCP Host]]: The mod as an MCP client — the mcps layout, why discovery is split from connection, the qualified-name cap, and what is proven versus only compiled.
- [[mcp-routing|MCP Routing and Execution]]: Routing a model's tool call to the server that owns it — the three names that must agree, why a tool failure is never a failed question, and what is proven.
- [[minecraft-26-3|Minecraft 26.3, Keeping 26.2]]: Building chat's Fabric and NeoForge jars for both Minecraft 26.2 and 26.3, one Gradle subproject per Minecraft version, on core 0.7.0 and agents 0.3.0, and releasing 0.5.0 with it.
- [[model-providers|Model Providers and the Global Model]]: The Models page calls the provider the player picks at that provider's own address, takes several custom providers, and edits core 0.13.0's global model that every task falls back to; released as 0.12.0.
- [[no-bundled-sqlite|No Bundled Sqlite-jdbc]]: Taking sqlite-jdbc out of the Fabric, NeoForge and Forge mod jars, declaring it compileOnly and dev-client runtimeOnly only, released as a minor version.
- [[openrouter-integration|OpenRouter, Caching, and Model Selection]]: Record of building the OpenRouter client, prompt caching, model selection, and the cache layer — decisions, and what remains unverified.
- [[own-modules|Loader Modules Implement Their Own Submodules]]: Making each loader module declare chat's own submodules with implementation, keeping the loader, Fabric API and core compileOnly, without changing a jar, released as a patch.
- [[per-chat-models|Per-chat Models]]: Each conversation sets its own chat model and embedding model, each with its provider, falling back to core 0.13.0's global model when unset; released as 0.13.0.
- [[provider-selectors|Provider Selectors]]: Two provider selectors in the console — one choosing the platform a pasted key opens, one choosing the platform that answers a question — the plan, the decisions, and what is proven.
- [[publish-workflow|Publish Workflow]]: Adding the GitHub Actions publish workflow to chat — resolving published core from GitHub Packages, publishing all six modules with a v{version} tag, and the 0.2.0 release.
- [[release-workflow|Release Workflow]]: Adding the Release workflow, which attaches chat's Fabric and NeoForge mod jars to the GitHub release of each v{version} tag, and the 0.4.1 release.
- [[repository-move|The Repository Move]]: Moving the repository to MCAgents-Mods/chat — the new namespace, the MIT license, what was deliberately left alone, and the plan.
- [[screen-layout|Screen Layout, and Testing It Without Minecraft]]: The console screen's colliding text, why constants caused it, and the rule that a screen's arithmetic belongs somewhere a test can reach.
- [[server-context-and-persona|Server Context and the Persona File]]: Telling the agent where the player is, and making AGENTS.md a file the mod writes and the player edits from either interface — the decisions, and what a browser proved that the Java suite could not.
- [[service-leftovers|Service Leftovers]]: Removing the code the central service client left behind, ignoring the plans folder, and moving the release branch back to the tip of the stack.
- [[session-picker|Chat Session Picker]]: A Chat Sessions hologram that lists every conversation with NEW CHAT on its nav bar, one chat hologram per conversation with several open at once and the open ones faded in the list, on core 0.11.0, released as a minor.
- [[token-env-rename|Renaming the Token Encryption Variable]]: Renaming the token encryption environment variable from MCAGENTS_CLIENTFABRIC_TOKEN_ENCRYPT_KEY to MCAGENTS_CHAT_TOKEN_ENCRYPT_KEY after the repository move.
- [[token-platforms-and-encryption|Tokens, Platforms, and Direct Routes]]: Platform-aware, encrypted token storage and direct platform routing — the plan, the rule that was set aside, the decisions not to relitigate, and what is proven.
- [[wallet-accounts|Every Wallet, in the Right Account]]: Proving every address in one trip, the account boundary and where it is enforced, the wallets page and screen, and the row-height guess a browser caught.
- [[wallet-binding|MetaMask Wallet Binding]]: Record of the MetaMask wallet binding work — the shape chosen, the decisions not to relitigate, what is proven and what is not.
- [[web-console|The Local Web Console]]: Record of the local web console — the shape chosen, the decisions not to relitigate, the bugs a browser found that tests could not, and what is still unproven.
- [[website-module|The `website/` Module]]: Why the web console became its own Gradle module, where the boundary is, what stayed behind in api/ and common/, and how the move was proven not to have broken the pages.
