---
name: 0002 Stored Tokens Are Encrypted
description: Stored API tokens are encrypted with AES-GCM under a key read from MCAGENTS_CHAT_TOKEN_ENCRYPT_KEY, and stored as entered when the variable is unset.
tags:
  - agents/decision
date: 2026-08-30
status: accepted
related:
  - "[[api-keys]]"
  - "[[schema]]"
---

# 0002 Stored Tokens Are Encrypted

## Context

The key-handling rule used to forbid encryption, because a key encrypted with a key shipped in the same jar is only harder to read, not protected. On 2026-08-30 the owner explicitly asked for stored tokens to be encrypted with a key from the environment, with the same value encrypting differently every time.

## Decision

`SqliteApiKeyRepository` writes an AES-GCM envelope under a fresh nonce when `MCAGENTS_CHAT_TOKEN_ENCRYPT_KEY` is set, and the key as entered when it is unset. The encryption key exists nowhere in the repository, the jar or `data.db`. The variable was first named `MCAGENTS_CLIENTFABRIC_TOKEN_ENCRYPT_KEY` and renamed before the mod was published.

## Consequences

- Protects a database file copied off the machine. Does not protect a machine an attacker already runs code on.
- No lookup by value in SQL: the repository scans and decrypts. A blind index or salted hash column is forbidden.
- An unset variable is a working mod, not an error.
- A wrong key hides rows and never deletes them; an unreadable row is skipped with a warning.
- Keys already in the clear are encrypted once at open.

## Evidence

- `common/src/main/java/io/github/mcagentsmods/chat/common/security/TokenCipher.java`
- `.agents/memory/tasks/token-platforms-and-encryption.md`, `.agents/memory/tasks/token-env-rename.md`
