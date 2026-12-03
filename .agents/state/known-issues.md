---
name: Known Issues
description: Known bugs, limitations, and technical debt currently present in chat.
tags:
  - agents/state
updated: 2026-12-03
---

# Known Issues

## No Pull Request Checks ^no-pr-ci

- **Where:** `.github/workflows/`
- **Symptom:** Publish and Release run only on `master`. A pull request is never built or tested.
- **Workaround:** Run `./gradlew :chat-common:test` before opening a pull request.
- **Evidence:** `.github/workflows/publish.yml`, `.github/workflows/release.yml`

## Loader Modules Have No Tests ^no-loader-tests

- **Where:** `platforms/fabric/`, `platforms/neoforge/`, `platforms/forge/`
- **Symptom:** Join-event detection and loader wiring cannot be proven by the suite; only a client run checks them.
- **Workaround:** Keep logic in `common/`, where it is tested.
- **Evidence:** no `src/test` in the loader modules

## Knowledge Library Has No Source ^no-pack-source

- **Where:** `common/src/main/java/io/github/mcagentsmods/chat/common/agent/KnowledgeRetriever.java`
- **Symptom:** Retrieval works, but nothing puts a Knowledge Pack in the library, and no page lists, shows or deletes stored packs.
- **Workaround:** None.
- **Evidence:** `.agents/memory/tasks/central-service-removal.md`

## Answers Arrive Whole ^no-streaming

- **Where:** `common/src/main/java/io/github/mcagentsmods/chat/common/agent/OpenRouterAgent.java`
- **Symptom:** No streaming. A question needing several tool rounds looks to the player like one long wait.
- **Workaround:** None.
- **Evidence:** [[project-status]]
