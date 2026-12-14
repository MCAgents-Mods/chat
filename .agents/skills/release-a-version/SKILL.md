---
name: release-a-version
description: Cut a chat release as the last task of a chain, bumping project-version, writing the changelog, and closing the task record. Use only after the owner approved the version. Use it only when AGENTS.md or the owner names it.
metadata:
  tags: agents/skill area/release
  updated: "2026-12-14"
  related:
    - "[[github-workflows]]"
    - "[[release-logs]]"
    - "[Run a Task Chain](../run-a-task-chain/SKILL.md)"
---

# Release a Version

Produces one `chore(release): {version}` commit on `release/{version}` that, once merged to `master`, the Publish and Release workflows ship.

## When to Use

- As the final task of every task chain ([[git-workflow#^branch-chain]]).

## Prerequisites

- The owner approved `{version}`. See [[repository-conventions#^version-rule]].
- Every earlier task of the chain is committed on its own stacked branch.
- The core version named by `mcagents-core` in `gradle/libs.versions.toml` is published.

## Steps

1. Branch from the previous task's branch:
   ```bash
   git checkout -b release/{version}
   ```
2. Set `project-version={version}` in `gradle.properties`.
3. Write `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md`: `# {version}`, `Released: {YYYY-MM-DD}`, a summary, `## Upgrading`, then the changed sections. Follow the latest existing changelog's shape.
4. Add the version's row to the top of [[release-logs]].
5. Update every place that states the current version: `wiki/environments/setup.md` and [[project-status]]. Name the core version the release is built on in the changelog.
6. Close the task record in `.agents/memory/tasks/{slug}.md`: fill the `PR` column, add the release task's entry, set the status to done.
7. Write the history entry and update the state files per [Maintain Agent Docs](../maintain-agent-docs/SKILL.md).
8. Commit:
   ```bash
   git commit -m "chore(release): {version}"
   ```

## Verification

- `grep project-version gradle.properties` prints the new version.
- After the merge, the Publish run on `master` succeeds and tag `v{version}` exists; the Release run attaches the Fabric, NeoForge and Forge jars.

## Related

- [[github-workflows|GitHub Workflows]]
