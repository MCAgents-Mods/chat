---
name: Repository Conventions
description: Standing rules for any change in chat, covering the default branch, the version carrier, the license, evidence-only documentation, and keeping docs in step with code.
tags:
  - agents/domain
  - area/conventions
related:
  - "[[git-workflow]]"
  - "[Maintain Agent Docs](../skills/maintain-agent-docs/SKILL.md)"
source-paths:
  - gradle.properties
  - LICENSE
  - wiki/
updated: 2026-12-03
---

# Repository Conventions

These rules apply to every task in chat.

## Rules and Invariants

- The default branch is `master`. Branch from it; never commit to it directly.
- `project-version` in `gradle.properties` is the version carrier. Never change it without the owner's explicit approval. A new `wiki/logs/{Major}/{Minor}/{Patch}/` directory is a version claim and needs the same approval. ^version-rule
- The license is MIT, `Copyright (c) 2026 MCAgents` (`LICENSE`). Never change the license, holder or year without the owner's instruction.
- Never fabricate architecture, commands or checks. Write a command only after seeing it work in this repository.
- A change carries its documentation with it: code or structure changes update the `wiki/` pages and `.agents/` files they make inaccurate, in the same commit.
- Write all code, comments, identifiers, commit messages, documentation and player-facing strings in English.
- Keep `README.md` and `AGENTS.md` short overviews. Human detail goes in `wiki/`; agent detail goes in `.agents/`.
- Never write a link or identifier that points at an assistant or tool session into a file, commit, branch, tag, pull request or comment. Strip any that tooling appends. ^no-session-links

## Related

- [[git-workflow|Git Workflow]]: branches, commits and pull requests.
- [[local-data|Local Player Data]]: where chat writes on a player's disk.
