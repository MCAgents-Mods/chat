---
name: run-dev-client
description: Start a Minecraft development client with chat and core loaded for Fabric, NeoForge or Forge. Use to check holograms, pages or a full exchange by hand. Use it only when AGENTS.md or the owner names it.
metadata:
  tags: agents/skill area/build
  updated: "2026-12-14"
  related:
    - "[[in-game-entry]]"
    - "[[minecraft-client-api]]"
---

# Run a Dev Client

Starts Minecraft with chat loaded, for checks no test can make.

## When to Use

- Checking the chat hologram or the KEYS, MODEL, PERSONA and WALLETS pages.
- Checking a loader starts after a build or version change.

## Prerequisites

- A display. A 26.3 client needs an sRGB surface; a virtual display (Xvfb) offers one only through a Vulkan driver such as Mesa's lavapipe.
- Core's jar for the same loader in the run's `run/mods/`.

## Steps

1. Run the client for one loader:
   ```bash
   ./gradlew :chat-fabric:runClient
   ./gradlew :chat-neoforge:runClient
   ./gradlew :chat-forge:runClient
   ```
2. For NeoForge on a virtual display, set `earlyWindowControl = false` in the run's `config/fml.toml`.
3. In a world, press G, then CHAT.

## Verification

- The Chat Sessions hologram opens. Storage state shows in the Conversation panel.

## Related

- [Build and Test](../build-and-test/SKILL.md)
