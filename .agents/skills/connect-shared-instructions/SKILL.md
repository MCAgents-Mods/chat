---
name: connect-shared-instructions
description: Clone, install and register the lxagents-agents-base MCP server that serves the owner's shared git and workflow conventions. Use when a session does not list that server. Use it only when AGENTS.md or the owner names it.
metadata:
  tags: agents/skill area/agent-docs
  updated: "2026-12-14"
  related:
    - "[[git-workflow]]"
---

# Connect the Shared Instruction Server

Registers the `lxagents-agents-base` MCP server for this working copy. Neither the checkout nor the registration is committed.

## When to Use

- The session's MCP servers do not include `lxagents-agents-base`.

## Prerequisites

- Node.js 20 or newer, `git`, and the `claude` CLI.
- `.gitignore` ignores `.mcp.json` (local configuration that can carry credentials) and `mcps/` (server checkouts).

## Steps

1. Check what is missing, from the repository root:
   ```bash
   test -d ./mcps/LXAgents-MCP/shared-instruction || echo "run step 2"
   test -f .mcp.json || echo "run step 3"
   ```
2. Clone and install the server:
   ```bash
   mkdir -p ./mcps/LXAgents-MCP
   git clone https://github.com/LXAgents-MCP/shared-instruction.git ./mcps/LXAgents-MCP/shared-instruction
   npm --prefix ./mcps/LXAgents-MCP/shared-instruction install
   ```
3. Register it under the id `lxagents-agents-base`, with a relative path:
   ```bash
   claude mcp add lxagents-agents-base --scope project -- node ./mcps/LXAgents-MCP/shared-instruction/src/index.js
   ```
4. Restart the session so the client loads `.mcp.json`.

## Verification

- The session lists the server's tools. Read `agents://manifest.json` once, then `agents://index/root-index.md`.

## Troubleshooting

> [!failure] Server registered but its tools are absent
> The client has not reloaded `.mcp.json`. Restart the session. If the server still cannot be reached, say so and work from `.agents/` alone; never copy the shared rules into this repository.

## Two MCP Trees

Two MCP trees exist in this project and never mix. The path shape is the same on purpose.

| Tree | Cloned by | Serves | Lives |
|------|-----------|--------|-------|
| `./mcps/{org-or-user}/{repo}/` | A person or an agent, by hand | The agent working on this repository | In the working copy, ignored by git |
| `{minecraft_dir}/MCAgents/chat/mcps/{org-or-user}/{repo}/` | The mod, at runtime | The in-game agent on a player's machine | In the game directory, never in this repository |

A change to one is not a change to the other. The runtime tree is governed by [[host]].
