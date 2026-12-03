---
name: Human Documentation Map
description: Where chat's human-facing documentation lives under wiki/ and what each page covers, so an agent can open the one page it needs instead of copying it.
tags:
  - agents/domain
  - area/documentation
related:
  - "[[release-logs]]"
source-paths:
  - wiki/
updated: 2026-12-03
---

# Human Documentation Map

`wiki/` holds documentation written for people: plain Markdown, no frontmatter. Agent files reference these pages by path and never copy them.

## Rules and Invariants

- A change to a public type, module, command or workflow updates its `wiki/` page in the same commit.
- A page added to or removed from `wiki/` is added to or removed from this map in the same commit.
- Release notes under `wiki/logs/` are listed in [[release-logs]], not here.

## Pages

### Information

| Path | Purpose |
|------|---------|
| `wiki/information/overview.md` | What MCAgentsClient is, who it is for, and how its pieces fit together. |
| `wiki/information/architecture.md` | The module split, the offline-first boundary, and the async rule for anything touching I/O. |
| `wiki/information/wallet-binding.md` | How wallets are held and how an EVM address is proved through MetaMask over a loopback bridge that stops itself. |
| `wiki/information/knowledge-retrieval.md` | How a question reaches the right Knowledge Packs, the limits on what is attached, and the Embedding switch that turns the whole path off. |
| `wiki/information/mcp-servers.md` | External MCP servers: where they are cloned, how they are discovered and run without a restart, and what happens when one fails. |

### Environments

| Path | Purpose |
|------|---------|
| `wiki/environments/setup.md` | Toolchain requirements and the commands to build and run the mod locally. |

