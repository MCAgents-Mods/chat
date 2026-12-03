---
name: In-Game Entry Points
description: How a player reaches chat in game, through chat's buttons on core's agents menu, and what each button requires before it opens.
tags:
  - agents/domain
  - area/platforms
related:
  - "[[module-layout]]"
source-paths:
  - platforms/shared/src/main/java/io/github/mcagentsmods/chat/shared/client/
updated: 2026-12-03
---

# In-Game Entry Points

G is core's key. It shows core's agents menu, where chat adds five buttons: CHAT, KEYS, MODEL, PERSONA and WALLETS (`client.ChatButtons`). Chat has no key, command or browser page of its own.

## Rules and Invariants

- Each loader adds chat's buttons first thing in its client start-up, before anything that can fail.
- CHAT opens the Chat Sessions hologram unconditionally, even when storage is not ready. Storage state is reported in the Conversation panel, and NEW reopens a database that failed to open. Never make CHAT silently do nothing.
- KEYS, MODEL and WALLETS need the database and say on the action bar why they did not open. PERSONA needs only the persona file.
- MODEL under a conversation opens `ChatModelHologram`, that conversation's own chat and embedding models.
- Everything a player configures is in game. Do not add a command or a browser page.
