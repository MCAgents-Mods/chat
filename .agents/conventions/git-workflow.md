---
name: Git Workflow
description: Branch naming, commit message format, and pull request shape used in chat, as they apply to this repository.
tags:
  - agents/domain
  - area/conventions
related:
  - "[Run a Task Chain](../skills/run-a-task-chain/SKILL.md)"
  - "[[repository-conventions]]"
updated: 2026-12-03
---

# Git Workflow

Chat follows the owner's shared git conventions. The full text is served by the `lxagents-agents-base` MCP server (see [Connect the Shared Instruction Server](../skills/connect-shared-instructions/SKILL.md)); this file states how they apply here.

## Branches

- Name branches `{type}/{primary-noun}`, lowercase kebab-case. Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`, `plan`.
- The first task of every chain is on `plan/{slug}`. The last is on `release/{version}`, the full `Major.Minor.Patch` with no `v` (for example `release/0.15.2`). ^branch-chain
- Never use a tool prefix (`claude/`, `codex/`, `cursor/`), a generated suffix, or a session identifier.
- Stack branches: task 1 branches from `master`, task `k` from task `k-1`.

## Commits

- Format: `type(optional scope): description`, imperative, no trailing period, no links. A release commit is `chore(release): {version}`.
- Optional body: short bullets on what and why.
- No session trailer or session link. A `Co-Authored-By:` line naming a tool is allowed.
- Commits are signed. Never disable signing.
- Ship index, record and state updates in the same commit as the change they describe.

## Pull Requests

- One pull request per branch. Pull request 1 targets `master`; pull request `k` targets branch `k-1`.
- Title: plain, human-readable, never a commit prefix.
- Body sections, in order: `# Overview`, `# Added`, `# Modified`, `# Deleted`, `# Summary`. Drop an empty section. Add `Merge order: k of n — merges after #N`.
- After every pull request is open, edit pull request 1's body to list the whole chain.
- Merge in order `1…n`, rebasing each branch onto `master` first, then verify `git merge-base --is-ancestor <final-branch> origin/master`.

## Related

- [Run a Task Chain](../skills/run-a-task-chain/SKILL.md): the full procedure.
