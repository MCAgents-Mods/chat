---
name: Minecraft 26.x Client API
description: Facts about the Minecraft 26.x client API and toolchain that differ from older versions and from common knowledge, for code in chat's platform modules.
tags:
  - agents/domain
  - area/platforms
related:
  - "[[gradle-build]]"
  - "[[0001-minecraft-latest-only]]"
source-paths:
  - platforms/
updated: 2026-12-03
---

# Minecraft 26.x Client API

Chat targets Minecraft 26.3 only. Every item below fails as "cannot find symbol" against older knowledge. Check a class with `javap` before assuming a signature; the decompiled jar is under `~/.gradle/caches/fabric-loom/minecraftMaven/net/minecraft/minecraft-merged-deobf/26.3/`.

## Key Concepts

| What you would reach for | What 26.3 has |
|--------------------------|---------------|
| `GuiGraphics` | `net.minecraft.client.gui.GuiGraphicsExtractor` |
| `Screen#render(GuiGraphics, int, int, float)` | `Screen#extractRenderState(GuiGraphicsExtractor, int, int, float)`, widgets only; the background is a separate `extractBackground` call |
| `graphics.drawString(...)` | `graphics.text(font, …)`, `centeredText`, `textWithWordWrap` |
| `Minecraft#screen` | `Minecraft#gui.screen()`; `setScreen` is `setScreenAndShow` |
| `player.displayClientMessage(c, false)` | `player.sendSystemMessage(c)` |
| `keyPressed(int, int, int)` | `keyPressed(net.minecraft.client.input.KeyEvent)` |
| `mouseClicked(double, double, int)` | `mouseClicked(MouseButtonEvent, boolean)` |
| `ResourceLocation` | `net.minecraft.resources.Identifier` |
| `KeyBindingHelper` | `net.fabricmc.fabric.api.client.keymapping.v1.KeyMappingHelper`; `KeyMapping.Category` is a registered record |

## Rules and Invariants

- There are no Yarn mappings and no intermediary. Loom resolves Mojang's official mappings itself; never add a `mappings` line.
- Nothing is remapped, so there is no `remapJar`. The `jar` task produces the final artifact; never wire a task to `remapJar`.
- Fabric API and the loader are declared with plain `compileOnly` and `runtimeOnly`, not `modImplementation`.
