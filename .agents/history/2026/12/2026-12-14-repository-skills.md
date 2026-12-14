---
name: 2026-12-14 Repository Skills
description: Converted every skill under .agents/skills/ to one folder per procedure with a SKILL.md, and repointed every link.
tags:
  - agents/history
  - area/agent-docs
date: 2026-12-14
related:
  - "[Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md)"
---

# 2026-12-14 Repository Skills

## Summary

The owner asked for the repository-skills layout in every repository. Each skill moved from `.agents/skills/{group}/{name}.md` to `.agents/skills/{name}/SKILL.md`, the group folders are gone, and the frontmatter now carries `name` (equal to the folder), `description` and `metadata`. Part of a coordinated change with the other two repositories; no version change.

## Changes

- `.agents/skills/`: one folder per skill; frontmatter rewritten; wikilinks to skills became relative Markdown links.
- `AGENTS.md` and `.agents/**`: every old skill path and wikilink repointed.
- [Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md): folder map, naming rule and duplicate-name check now exempt `SKILL.md`.

## Findings for the owner

- `maintain-agent-docs`, `connect-shared-instructions` and `run-a-task-chain` read as true in any repository, so they may belong in a shared skill plugin. They were kept here; nothing was deleted.

## Verification

- No file remains under `.agents/skills/` outside `{name}/SKILL.md`; no old path or skill wikilink remains; the duplicate-name check from Maintain Agent Docs prints nothing.
