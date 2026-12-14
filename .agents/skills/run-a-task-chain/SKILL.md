---
name: run-a-task-chain
description: Turn any request of more than one step into a reviewed chain of stacked branches in chat, from the task record to the release, and merge it. Use for every multi-step request. Use it only when AGENTS.md or the owner names it.
metadata:
  tags: agents/skill area/workflow
  updated: "2026-12-14"
  related:
    - "[[git-workflow]]"
    - "[Release a Version](../release-a-version/SKILL.md)"
    - "[[tasks-overview]]"
---

# Run a Task Chain

Produces a task record, one branch and pull request per task, a release, and a verified `master`.

## When to Use

- Any request of more than one step. A single read, answer or typo fix needs no chain.

## Prerequisites

- `.agents/plans/` exists and is ignored: `git check-ignore -v .agents/plans/tasks.md` prints the rule.

## Steps

1. Read `AGENTS.md`, [[project-status]], [[open-work]] and [[known-issues]], then the task records in [[tasks-overview]] that match the request.
2. Write the untracked working plan in `.agents/plans/tasks.md`: one checkbox per task, naming its branch and files.
3. Present the task list (`#`, title, scope, repository, branch, files, PR) and get the owner's approval. Task 1 is the record on `plan/{slug}`; the last is the release on `release/{version}`.
4. Task 1: on `plan/{slug}` from `master`, create `.agents/memory/tasks/{slug}.md` with the request, decisions, task table and a `### Task 1 — plan/{slug}` entry. Add it to [[tasks-overview]]. Commit.
5. Each work task `k`: branch from task `k-1`, do the work, update the affected `.agents/` files, append `### Task k — {branch}` to the record, and commit it all together.
6. Final task: follow [Release a Version](../release-a-version/SKILL.md).
7. With the owner's permission, push every branch and open one pull request per branch per [[git-workflow#Pull Requests]]. Read each stored body back and remove any session link a tool appended.
8. With the owner's permission, merge in order. For each pull request: retarget it to `master`, rebase its branch onto `origin/master`, push with `--force-with-lease`, merge with a rebase.
9. Delete `.agents/plans/`.

## Verification

```bash
git fetch origin master
git merge-base --is-ancestor release/{version} origin/master && echo merged
```

- The Publish workflow on `master` succeeds.

## Related

- [Maintain Agent Docs](../maintain-agent-docs/SKILL.md): the doc updates each task carries.
