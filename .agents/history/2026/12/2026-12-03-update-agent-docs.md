---
name: 2026-12-03 Update Agent Docs
description: Rebuilt AGENTS.md and .agents/ to the owner's agent-docs layout, replacing the index tree with domain docs, skills, state, history and decisions.
tags:
  - agents/history
  - area/agent-docs
date: 2026-12-03
related:
  - "[[agent-docs]]"
  - "[Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md)"
---

# 2026-12-03 Update Agent Docs

## Summary

The owner asked for every repository's agent docs to follow one layout: `AGENTS.md` as a short index, and `.agents/` split into domain folders, `skills/`, `state/`, `history/` and `decisions/`, with required frontmatter and wikilinks by file name. Chat's index tree, rules, agent wiki and memory state were folded into that layout, and its existing domain files kept their paths. Part of a coordinated change with `core` and `template`.

## Changes

- `AGENTS.md`: rewritten as the entry index.
- `.agents/index/`, `.agents/rules/`, `.agents/wiki/`, `.agents/memory/state/`, `.agents/memory/decisions/`: removed; their content moved into the files below.
- `.agents/api/openrouter.md`, `.agents/database/schema.md`, `.agents/mcp/host.md`, `.agents/security/api-keys.md`: frontmatter and links brought to the new rules; stale references to the agents mod replaced by core; watcher, process I/O and test notes moved into `host.md`.
- `.agents/memory/tasks/*.md`: frontmatter and title brought to the new rules; links into removed files repointed.
- `README.md`, `wiki/information/overview.md`, and doc comments in `api/`, `common/` and `platforms/` that named removed `.agents/` files: repointed.

## Verification

- Duplicate-name, frontmatter and wikilink checks from [Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md#verification): clean.

## Agent Docs Updated

- Created: [[module-layout]], [[offline-first]], [[client-thread]], [[local-data]], [[sqlite-storage]], [[content-cache]], [[minecraft-client-api]], [[in-game-entry]], [[wallet-handshake]], [[gradle-build]], [[github-workflows]], [[repository-conventions]], [[git-workflow]], [[human-docs-map]], [[release-logs]].
- Updated: [[openrouter]], [[schema]], [[host]], [[api-keys]].
- Created skills: [Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md), [Connect the Shared Instruction Server](../../../skills/connect-shared-instructions/SKILL.md), [Build and Test](../../../skills/build-and-test/SKILL.md), [Run a Dev Client](../../../skills/run-dev-client/SKILL.md), [Run a Task Chain](../../../skills/run-a-task-chain/SKILL.md), [Release a Version](../../../skills/release-a-version/SKILL.md).
- Created state: [[project-status]], [[open-work]], [[known-issues]].
- Created decisions: [[0001-minecraft-latest-only]], [[0002-token-encryption-at-rest]], [[0003-mod-files-under-mcagents-dir]], [[0004-sqlite-not-bundled]], [[0005-built-on-core-alone]], [[decisions-index]].
- Created: [[history-index]], [[2026-12-03-repository-baseline]], [[tasks-overview]].

## Follow-ups

- [x] Release as 0.15.2: [[2026-12-04-release-0-15-2]].
