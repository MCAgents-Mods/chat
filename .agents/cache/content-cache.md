---
name: Content Cache
description: What chat caches in memory (Knowledge Packs by id and the category list), how writes invalidate it, and what must never be cached.
tags:
  - agents/domain
  - area/cache
related:
  - "[[sqlite-storage]]"
source-paths:
  - common/src/main/java/io/github/mcagentsmods/chat/common/cache/
  - common/src/main/java/io/github/mcagentsmods/chat/common/storage/CachingContentRepository.java
updated: 2026-12-03
---

# Content Cache

`TtlCache` is a bounded LRU with a per-entry lifetime. `CachingContentRepository` decorates the SQLite content repository with it, and `SqliteDatabase` exposes the caching one as `contents()`.

## Rules and Invariants

- The database is the record. Anything cached can be dropped at any moment without changing what the mod knows.
- Writes invalidate in the same call. Expiry is a backstop for changes made outside this instance.
- Only two things are cached: a pack by id, and the category list. Searches are not cached, because a search key changes on nearly every keystroke and would evict pack bodies.
- Absence is never cached; a missing pack may be downloaded a moment later.
- The size bound stays. Memory taken here is memory Minecraft does not have.
- Nothing cached is written to disk.
- `CachingModelClient` caches embeddings and deliberately not completions.
