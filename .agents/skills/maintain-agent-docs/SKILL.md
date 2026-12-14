---
name: maintain-agent-docs
description: How chat's AGENTS.md and .agents/ are organized and the steps that keep them current. Use at the start and end of every task that changes the repository. Use it only when AGENTS.md or the owner names it.
metadata:
  tags: agents/skill area/agent-docs
  updated: "2026-12-14"
  related:
    - "[Run a Task Chain](../run-a-task-chain/SKILL.md)"
    - "[[history-index]]"
    - "[[decisions-index]]"
---

# Maintain Agent Docs

Keeps `AGENTS.md` and `.agents/**` accurate, so the next agent can start from them.

## Audience and Scope

- `AGENTS.md` and everything under `.agents/` are written for AI agents. Human documentation lives in `README.md` and `wiki/` and is referenced by path, never copied.
- These files describe chat only. Another repository (MCAgents `core`) is named in plain text at the contract level, with no link into it.

## Folder Map

| Folder | Holds |
|--------|-------|
| `.agents/architecture/` | Module layout, the offline-first mandate, client thread rules, local player data. |
| `.agents/api/` | Model provider integration. |
| `.agents/database/` | The schema and the SQLite storage layer. |
| `.agents/cache/` | The in-memory content cache. |
| `.agents/mcp/` | The MCP host. |
| `.agents/security/` | API key handling. |
| `.agents/wallet/` | The wallet handshake. |
| `.agents/platforms/` | The Minecraft 26.x client API and the in-game entry points. |
| `.agents/gradle/` | The Gradle build. |
| `.agents/ci/` | The GitHub workflows. |
| `.agents/conventions/` | Repository rules and the git workflow. |
| `.agents/documentation/` | Maps of `wiki/` and the release logs. |
| `.agents/skills/` | One folder per procedure, `{skill-name}/SKILL.md`, with no group folders. |
| `.agents/state/` | `project-status.md`, `open-work.md`, `known-issues.md`: the present only. |
| `.agents/history/` | `history-index.md` and `{YYYY}/{MM}/{YYYY-MM-DD}-{slug}.md`: append-only. |
| `.agents/decisions/` | `decisions-index.md` and `{NNNN}-{slug}.md`. |
| `.agents/memory/tasks/` | One task record per task chain, listed in `tasks-overview.md`. |
| `.agents/plans/` | The untracked working plan. Ignored by git; never committed. |

## Naming and Links

- File names are lowercase kebab-case `.md` and unique across `.agents/`, except `SKILL.md`, which every skill folder carries. History: `{YYYY-MM-DD}-{slug}.md`. Decisions: `{NNNN}-{slug}.md`, never reusing a number.
- Inside `.agents/`, link with wikilinks by file name: `[[file-name]]`, `[[file-name#Heading]]`, `[[file-name#^block-id]]`. Escape the pipe inside tables: `[[file-name\|Text]]`.
- `AGENTS.md` and every link to a skill use relative Markdown links only: a wikilink by file name cannot name a `SKILL.md`.
- Refer to source files by repository path in inline code, never by wikilink.

## Frontmatter

Every file starts on line 1 with YAML. A skill's `SKILL.md` carries `name` (equal to its folder name), `description` and `metadata` (`tags`, `related`, `updated`) as the repository-skills skill sets out. Any other file: `name` (Title Case title) then `description` (one or two sentences). Optional keys: `tags`, `aliases`, `related` (quoted wikilinks), `updated`, `date`, `status`, `source-paths`. Exactly one type tag: `agents/entry`, `agents/overview`, `agents/domain`, `agents/skill`, `agents/state`, `agents/history` or `agents/decision`. Dates come from `date +%F`.

## Steps

1. At the start of a task, read `AGENTS.md`, [[project-status]], [[open-work]] and [[known-issues]], and the docs whose `source-paths` cover what you will touch.
2. While working, update the owning file as soon as a change makes it inaccurate: a moved module updates [[module-layout]] and the map in `AGENTS.md`; a new command updates its skill; a dependency change updates [[project-status]]; an unfinished item goes to [[open-work]]; a new bug goes to [[known-issues]]; a significant choice gets a decision record and a row in [[decisions-index]].
3. When a file is created, renamed or removed, update `AGENTS.md` and every wikilink to it.
4. At the end of the task, write `.agents/history/{YYYY}/{MM}/{YYYY-MM-DD}-{slug}.md` and add it to the top of [[history-index]].
5. Update [[project-status]]: snapshot, health, and the Last Change link.
6. Set `updated` on every file you changed or re-verified.
7. Run the checks below and fix every failure.

## Verification

```bash
# Duplicate file names (must print nothing)
find .agents -name '*.md' -not -path '.agents/plans/*' -not -name SKILL.md -exec basename {} \; | sort | uniq -d
# Files without frontmatter on line 1 (must print nothing)
for f in AGENTS.md $(find .agents -name '*.md' -not -path '.agents/plans/*'); do head -n1 "$f" | grep -qx -- '---' || echo "$f"; done
# Wikilink targets, to compare with file names
grep -rhoE '\[\[[^]|#\\]+' .agents | sed 's/\[\[//' | sort -u
```

## Related

- [Run a Task Chain](../run-a-task-chain/SKILL.md)
