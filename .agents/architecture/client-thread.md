---
name: Client Thread Rules
description: How chat keeps I/O off Minecraft's client thread, with every I/O contract returning a CompletableFuture and results handed back before touching game state.
tags:
  - agents/domain
  - area/architecture
related:
  - "[[module-layout]]"
  - "[[sqlite-storage]]"
updated: 2026-12-03
---

# Client Thread Rules

Minecraft's client thread renders the game. Blocking it freezes the game.

## Rules and Invariants

- Every `api/` method that performs I/O returns `CompletableFuture<T>`: database reads and writes, model calls, embedding calls. ^io-returns-future
- `common/` runs that work on its own executor, never on the caller's thread.
- GUI code consumes a future with a callback that hands the result back to the client thread before touching Minecraft state.
- Never call `CompletableFuture#join`, `#get` or `#getNow` on the client thread.

## Related

- [[sqlite-storage|SQLite Storage]]: the database's own worker thread.
