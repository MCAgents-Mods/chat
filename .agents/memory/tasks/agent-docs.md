---
name: Agent Docs Restructure Task Record
description: Task record for rebuilding AGENTS.md and .agents/ in chat to the owner's agent-docs layout (domain docs, skills, state, history, decisions), released as 0.15.2.
tags:
  - agents/history
  - area/agent-docs
date: 2026-12-03
---

# Agent Docs Restructure Task Record

**Status:** done (2026-12-04), released as 0.15.2

## The request

On 2026-12-03 the owner handed over two instruction files for every MCAgents repository: one
defining the agent-docs layout (`AGENTS.md` as a short index; `.agents/` split into domain
docs, `skills/`, `state/`, `history/`, `decisions/`; required frontmatter; wikilinks by file
name) and one defining the workflow (record first on `plan/{slug}`, release last on
`release/{version}`, stacked branches, one pull request each, merged in order with a rebase).
The owner asked for the work to proceed without questions, picking the recommended option.

## Decisions

- **The layout replaces the index tree.** `AGENTS.md` becomes the index. `.agents/index/`,
  `.agents/rules/`, `.agents/wiki/`, `.agents/memory/state/` and `.agents/memory/decisions/`
  are folded into domain docs, skills, `state/` and `decisions/` and then removed. The
  existing domain files in `.agents/api/`, `.agents/database/`, `.agents/mcp/` and
  `.agents/security/` stay at their paths, with their frontmatter and links brought to the
  new rules.
- **Task records stay in `.agents/memory/tasks/`**, because the workflow names that path; their
  frontmatter is brought to the new rules and they are listed in `tasks-overview.md`.
- **Human documentation stays in `wiki/`** and is referenced by path, never copied.
- **A patch release, 0.15.2**, because nothing in the jars changes.

## Tasks

| # | Title | Branch | Files / areas | PR |
|---|---|---|---|---|
| 1 | Task record | `plan/agent-docs` | `.agents/memory/tasks/agent-docs.md` | #94 |
| 2 | Rebuild the agent docs | `docs/agent-docs` | `AGENTS.md`, `.agents/**`, `README.md`, `wiki/`, doc comments that name removed `.agents/` files | #95 |
| 3 | Release | `release/0.15.2` | `gradle.properties`, `wiki/logs/0/15/2/`, `.agents/**` state and logs | #96 |

Part of a coordinated change with `core` (merged first) and `template` (merged after).

### Task 1 — plan/agent-docs

Created this record with the confirmed task list. Nothing else changed.


### Task 2 — docs/agent-docs

Rebuilt `AGENTS.md` as the entry index and wrote the new `.agents/` layout: `architecture/`,
`cache/`, `platforms/`, `wallet/`, `gradle/`, `ci/`, `conventions/`, `documentation/`,
`database/sqlite-storage.md`, six skills, `state/`, `history/` (a baseline entry and this
change) and five decision records. Kept `api/openrouter.md`, `database/schema.md`,
`mcp/host.md` and `security/api-keys.md` at their paths, with new frontmatter and wikilinks;
replaced their stale references to the agents mod with core. Removed `.agents/index/`,
`.agents/rules/`, `.agents/wiki/`, `.agents/memory/state/` and `.agents/memory/decisions/`.
Brought every task record's frontmatter and title to the new rules and listed them in
`tasks-overview.md`. Repointed the doc comments and build-script comments that named
`.agents/rules/repository.md`. The release task depends on [[release-logs]] and
[[project-status]] carrying the version.

A follow-up commit on the same branch moved `.agents/build/` and `.agents/skills/build/` to
`gradle/`, because the repository's `build/` ignore rule had kept their files out.

### Task 3 — release/0.15.2

`project-version` 0.15.2 in `gradle.properties` and `wiki/environments/setup.md`,
`wiki/logs/0/15/2/CHANGELOG.md` and its row in [[release-logs]], [[project-status]], the PR
column above, and the history entry [[2026-12-04-release-0-15-2]]. Nothing is left open.
