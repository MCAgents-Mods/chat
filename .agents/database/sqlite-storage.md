---
name: SQLite Storage
description: How chat's SQLite storage layer is implemented (one connection on one worker thread, the data source, foreign keys, search escaping, ordering) and the pitfalls before changing it.
tags:
  - agents/domain
  - area/database
related:
  - "[[schema]]"
  - "[[content-cache]]"
  - "[[client-thread]]"
source-paths:
  - common/src/main/java/io/github/mcagentsmods/chat/common/storage/
updated: 2026-12-03
---

# SQLite Storage

`SqliteDatabase.open(Path)` returns a `CompletableFuture<LocalDatabase>` and is the only entry point to the store. Table-level rules live in [[schema]]; this file covers the implementation.

## Rules and Invariants

- **One connection, one thread.** `SqlWorker` runs every call on one daemon thread named `MCAgents-database`. That makes SQLite access correct without a pool or a lock, and it is never the client thread.
- **A `DataSource`, not `DriverManager`.** JDBC's `ServiceLoader` lookup is unreliable under a mod loader's classloader; `SQLiteDataSource` does not depend on it.
- **Foreign keys are enabled explicitly.** SQLite defaults them off, and `chat_messages`'s `ON DELETE CASCADE` does nothing without them.
- **The schema is applied on every start**, every statement `IF NOT EXISTS`. New tables are appended to `SqliteSchema`, never inserted, because that list's order is the migration history. A column added to an existing table goes in the second list, guarded by a read of `pragma_table_info(?)`.
- **API keys are encrypted in the column, not in the interface.** No key is ever looked up in SQL; the repository scans and decrypts. See [[api-keys]].
- **Search text is escaped** before it reaches a `LIKE` clause.
- **`CURRENT_TIMESTAMP` resolves to the second.** Anything sorted by it needs `rowid` as a final tie-break.
- **Any ordering a page is taken from is total.** `LIMIT`/`OFFSET` over an ambiguous sort shows some rows twice and others never. Long lists come back through `Page` and `PageRequest`, with the total counted.
- Reads of packs go through `CachingContentRepository`. See [[content-cache]].

## Related

- [[schema|Local Database Schema]]
