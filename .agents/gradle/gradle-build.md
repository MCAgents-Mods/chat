---
name: Gradle Build
description: How chat's Gradle build is configured (toolchain, version catalog, how core is resolved, how the mod jar is assembled, dependency scopes) and the build pitfalls specific to this repository.
tags:
  - agents/domain
  - area/build
related:
  - "[Build and Test](../skills/build-and-test/SKILL.md)"
  - "[[module-layout]]"
  - "[[0004-sqlite-not-bundled]]"
source-paths:
  - build.gradle
  - settings.gradle
  - gradle.properties
  - gradle/
  - api/build.gradle
  - common/build.gradle
  - platforms/shared/build.gradle
  - platforms/fabric/build.gradle
  - platforms/neoforge/build.gradle
  - platforms/forge/build.gradle
updated: 2026-12-03
---

# Gradle Build

The build runs on Gradle 9.7.1 through the committed wrapper and compiles for Java 25. Always use `./gradlew`; a Gradle 8 launcher cannot evaluate `settings.gradle`.

## Structure

| Path | Role |
|------|------|
| `settings.gradle` | Module map, plugin repositories, `foojay-resolver-convention` (downloads the Java 25 toolchain), and the composite build of core. |
| `build.gradle` | Group and version for every module, and core's GitHub Packages repository for the `io.github.mcagentsmods` group only. |
| `gradle.properties` | Project identity only: `git-org`, `git-repo`, `project-version`. |
| `gradle/libs.versions.toml` | Every dependency coordinate, including `mcagents-core`. |

## How Core Is Resolved

- When a checkout of `MCAgents-Mods/core` sits at `../core` (or wherever `-Pcore-build=…` points), `settings.gradle` builds it together with chat.
- Otherwise the published artifacts come from `https://maven.pkg.github.com/MCAgents-Mods/core`, which needs `GITHUB_ACTOR` and `GITHUB_TOKEN` even for a public package: the workflow token on a runner, a personal access token with `read:packages` on a machine.
- The core version named in `gradle/libs.versions.toml` must be published before a chat release is.

## How the Jar Is Assembled

- `api/` and `common/` are `java-library` modules; `platforms/shared/` is built with Loom against vanilla Minecraft. Their classes are merged into each loader's mod jar by the `jar` task, not nested as Jar-in-Jar.
- Only the loader modules declare `implementation`, and only for chat's own modules. Everything provided by someone else is `compileOnly`: core, Fabric Loader, Fabric API, Forge, Gson and `sqlite-jdbc`. The dev client gets them through `runtimeOnly`. ^scopes
- No jar carries a third-party library. See [[0004-sqlite-not-bundled]].
- Build scripts read the version with `providers.gradleProperty('project-version')`; hyphenated names cannot be read as `project.gitOrg`.

## Generated Paths

`build/`, `.gradle/`, `run/`, `platforms/*/build/` and `platforms/*/run/` are generated; never commit or edit them. `gradle/wrapper/gradle-wrapper.jar` is the one committed binary.

> [!warning] Gradle needs Java 25
> Fabric Loom 1.18, the first for 26.3, refuses an older JVM.

> [!tip] First build
> The first build downloads and processes Minecraft: minutes and a few gigabytes. On an out-of-memory error, set `org.gradle.jvmargs=-Xmx2G` in the user `~/.gradle/gradle.properties`, never in the committed `gradle.properties`.

## Related

- [Build and Test](../skills/build-and-test/SKILL.md)
- [[minecraft-client-api|Minecraft 26.x Client API]]: mappings and `remapJar`.
