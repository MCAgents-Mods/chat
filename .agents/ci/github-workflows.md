---
name: GitHub Workflows
description: What chat's two GitHub Actions workflows (Publish and Release) do, when they run, and what that means for merging.
tags:
  - agents/domain
  - area/ci
related:
  - "[Release a Version](../skills/release-a-version/SKILL.md)"
source-paths:
  - .github/workflows/
updated: 2026-12-03
---

# GitHub Workflows

Two workflows run on `master`. Nothing runs on a pull request.

## Structure

| File | Trigger | What it does |
|------|---------|--------------|
| `.github/workflows/publish.yml` | Push to `master`, or by hand | Reads `project-version`. Stops if tag `v{version}` exists. Otherwise runs `./gradlew build`, then `./gradlew publish` (library modules `api`, `common`, `shared` as `io.github.mcagentsmods:chat-{module}` to GitHub Packages), then pushes the tag. |
| `.github/workflows/release.yml` | After each Publish run on `master`, or by hand | If `v{version}` has no GitHub release, builds the tagged commit with `./gradlew assemble`, attaches `platforms/{fabric,neoforge,forge}/build/libs/*-{version}+{minecraft}.jar` to a new release whose notes are that version's changelog, and deletes the run's `mod-jars` artifact. |

## Rules and Invariants

- Run the tests before opening a pull request. No check runs on it. ^no-pr-checks
- Merging a new `project-version` to `master` publishes it, and the build reads core from GitHub Packages, so the core version in the catalog must already be published.
- A failed Publish run leaves no tag; running the workflow again retries the release.

## Related

- [Release a Version](../skills/release-a-version/SKILL.md)
