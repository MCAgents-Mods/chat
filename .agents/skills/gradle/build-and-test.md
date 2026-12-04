---
name: Build and Test
description: Build chat and run its test suite. Use before every pull request, since nothing runs tests on a pull request.
tags:
  - agents/skill
  - area/build
related:
  - "[[gradle-build]]"
  - "[[github-workflows]]"
updated: 2026-12-03
---

# Build and Test

Produces the mod jars and a passing test run. Tests live in `common/`, where the logic is and Minecraft is not on the classpath.

## When to Use

- Before opening any pull request (see [[github-workflows#^no-pr-checks]]).
- After changing code, a build file or the version catalog.

## Prerequisites

- JDK 25 for Gradle itself.
- Core: a checkout at `../core`, or `GITHUB_ACTOR` and `GITHUB_TOKEN` with `read:packages`. See [[gradle-build#How Core Is Resolved]].

## Steps

1. Build everything:
   ```bash
   ./gradlew build
   ```
2. Or run only the tests (seconds, no Minecraft needed), or compile one module:
   ```bash
   ./gradlew :chat-common:test
   ./gradlew :chat-common:build
   ```
3. Produce the mod jars `MCAgentsChat{Fabric,Neoforge,Forge}-{version}+{minecraft}.jar` in `platforms/{fabric,neoforge,forge}/build/libs/`:
   ```bash
   ./gradlew assemble
   ```

## Verification

- `BUILD SUCCESSFUL`.

## Troubleshooting

> [!failure] Core cannot be resolved
> No `../core` checkout and no GitHub Packages token. Check out core beside chat or set `GITHUB_ACTOR` and `GITHUB_TOKEN`.

> [!failure] Maven Central answers 429
> Retry the same command later; Gradle caches every artifact that already resolved.

## Related

- [[run-dev-client|Run a Dev Client]]
