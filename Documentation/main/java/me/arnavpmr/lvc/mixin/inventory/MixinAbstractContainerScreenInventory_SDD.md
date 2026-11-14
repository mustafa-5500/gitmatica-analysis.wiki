# MixinAbstractContainerScreenInventory — Software Detailed Design

> **API Documentation:** [MixinAbstractContainerScreenInventory.md](./MixinAbstractContainerScreenInventory.md)  
> **Source File:** [MixinAbstractContainerScreenInventory.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinAbstractContainerScreenInventory.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `gitmatica$drawInventoryDiffSlot()`](#6-gitmaticadrawinventorydiffslot)
- [7. `gitmatica$finishInventoryDiffSlot()`](#7-gitmaticafinishinventorydiffslot)
- [8. `gitmatica$exposeGhostItemToTooltipProviders()`](#8-gitmaticaexposeghostitemtotooltipproviders)
- [9. `gitmatica$restoreGhostTooltipSlot()`](#9-gitmaticarestoreghosttooltipslot)


## Usage

The mixin is applied to `net.minecraft.client.gui.screens.inventory.AbstractContainerScreen` at class load and is never instantiated by Gitmatica code. Every concrete container screen inherits it, so the hooks run on the client thread inside `extractSlot` and `extractTooltip`  -  once per visible slot per frame, and once per frame for the tooltip. The class holds no state; the only per-frame state is `VerifierInventoryOverlay.isRenderingTransparentItem`, which the overlay sets and `finalizeDrawStack()` clears, and the `@Share` local that carries the replaced stack from the `hasItem()` hook to the `getItem()` hook of the same `extractTooltip` invocation.

---

## 1. Overview

Gitmatica's verifier can say that a container in the world does not match the schematic's expected inventory. Showing that inside the real container screen requires drawing over slots and showing the expected item where the player has none, without mutating the server-backed container. Litematica/malilib's own overlay cannot be used inside a vanilla screen, so this mixin rewires the two places where the screen reads `Slot` state: the stack used for the item draw, and the `hasItem()`/`getItem()` pair used to build the tooltip.

Collaborators: [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md) (`drawScreenStack`, `finalizeDrawStack`, `setSlotToExpectedItem`, and its `isRenderingTransparentItem` flag), `GuiContext.fromGuiGraphics` for the malilib drawing bridge, and MixinExtras' `@ModifyExpressionValue`, `@Local`, and `@Share`/`LocalRef` sugar.

Invariants: the container is never left in a modified state  -  a temporarily written ghost stack is either not written at all (when `hasItem()` still reports empty) or restored after the tooltip's `getItem()` call; and the translucent-item flag is cleared after every slot.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinAbstractContainerScreenInventory.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

```plantuml
@startuml

'
' Light theme
'

'
' Colors
'
!$color_bg = "#FFFFFF"
!$color_fg = "#000000"
!$color_arrow = "#6b7280"

!$color_primary = "#333333"
!$color_sydd_bg = "#f0f7ff"
!$color_sydd_border = "#a9baccff"
!$color_sydd_main_border = "#2b6cb0"

!$color_srs_bg = "#fffbea"
!$color_srs_border = "#b7791f"

!$color_component_bg = "#e2e8f0"
!$color_component_border = "#4a5568"
!$color_external_component_bg = "#8eb2c0"
!$color_external_component_border = "#355360"

skinparam {
  BackgroundColor $color_bg

  DefaultFontName "Segoe UI"
  DefaultFontColor $color_fg

  ArrowColor $color_arrow
  ArrowFontSize 10
  ArrowFontStyle bold

  RectangleBackgroundColor $color_bg
  RectangleBorderColor $color_primary
  RectangleBorderThickness 2

  ComponentBackgroundColor $color_sydd_bg
  ComponentBorderColor $color_sydd_main_border
  ComponentBorderThickness 2

  ComponentStereotypeFontColor $color_fg
  Shadowing false
}

skinparam rectangle<<ZC>> {
  BackgroundColor $color_bg
  BorderColor $color_primary
  BorderThickness 2
}

skinparam rectangle<<SyDD>> {
  BackgroundColor $color_sydd_bg
  BorderColor $color_sydd_border
  BorderThickness 2
  BorderStyle dashed
}

skinparam rectangle<<SyDDMain>> {
  FontStyle plain
  BackgroundColor $color_sydd_bg
  BorderColor $color_sydd_main_border
  BorderThickness 2
  BorderStyle solid
}

skinparam rectangle<<SRS>> {
  BackgroundColor $color_srs_bg
  BorderColor $color_srs_border
  BorderThickness 2
  BorderStyle solid
}

skinparam rectangle<<SRSMain>> {
  FontStyle plain
  BackgroundColor $color_srs_bg
  BorderColor $color_srs_border
  BorderThickness 2
  BorderStyle solid
}

skinparam component<<External>> {
  BackgroundColor $color_external_component_bg
  BorderColor $color_external_component_border
  BorderThickness 2
  BorderStyle dashed
}


skinparam rectangle<<FileLevel>> {
  BackgroundColor #dbeafe
  BorderColor #2b6cb0
  BorderThickness 2
}
skinparam rectangle<<ClassLevel>> {
  BackgroundColor #eff6ff
  BorderColor #5b7fb6
  BorderThickness 1
}
skinparam component<<FunctionLevel>> {
  BackgroundColor #f8fbff
  BorderColor #6b8bbd
  BorderThickness 1
}

hide stereotype
left to right direction
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/inventory/MixinAbstractContainerScreenInventory.java
skinparam packageStyle rectangle

rectangle "MixinAbstractContainerScreenInventory.java" <<FileLevel>> as file_MixinAbstractContainerScreenInventory {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinAbstractContainerScreenInventory {
    component "MixinAbstractContainerScreenInventory.java::<b>MixinAbstractContainerScreenInventory()</b>" <<FunctionLevel>> as m_1
    component "MixinAbstractContainerScreenInventory.java::<b>finishInventoryDiffSlot()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "finalizeDrawStack()" as ext_1

m_2 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinAbstractContainerScreenInventory_decomposition_light.puml) · [dark theme](MixinAbstractContainerScreenInventory_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.inventory;
```

```java
import javax.annotation.Nullable;
import com.llamalad7.mixinextras.injector.ModifyExpressionValue;
import com.llamalad7.mixinextras.sugar.Local;
import com.llamalad7.mixinextras.sugar.Share;
import com.llamalad7.mixinextras.sugar.ref.LocalRef;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.Shadow;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

import net.minecraft.client.gui.GuiGraphicsExtractor;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.client.gui.screens.inventory.AbstractContainerScreen;
import net.minecraft.network.chat.Component;
import net.minecraft.world.inventory.Slot;
import net.minecraft.world.item.ItemStack;

import fi.dy.masa.malilib.render.GuiContext;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryOverlay;
```

- MixinExtras (`ModifyExpressionValue`, `Local`, `Share`, `LocalRef`)  -  rewrite the two expression values and pass the previous stack between hooks; `javax.annotation.Nullable` documents the shadowed slot.
- Mixin annotations (`Mixin`, `Shadow`, `At`, `Inject`, `CallbackInfo`)  -  the shadowed `hoveredSlot` and the two `@Inject` points.
- `net.minecraft.*`  -  the target screen and its superclass `Screen`, the extraction graphics type, `Component`, `Slot`, and `ItemStack`.
- `fi.dy.masa.malilib.render.GuiContext` and `VerifierInventoryOverlay`  -  the overlay API this mixin feeds.

---

## 3. Class Declaration

```java
@Mixin(AbstractContainerScreen.class)
abstract class MixinAbstractContainerScreenInventory extends Screen
{
```

`@Mixin` targets the vanilla abstract container screen. Extending `Screen` mirrors the target's own superclass so the class is a legal mixin and the superclass constructor can be called; `Component` is the `Screen` constructor argument. Both `@ModifyExpressionValue` hooks keep the target's control flow intact and only substitute values, which is why no `@Overwrite` is needed: the screen still decides layout, hover detection, and tooltip content.

---

## 4. Instance Fields

```java
@Shadow @Nullable protected Slot hoveredSlot;
```

| Field | Type | Description |
|-------|------|-------------|
| `hoveredSlot` | `Slot` | Shadow of the target's hovered slot; `null` when the cursor is over no slot. Read (never written) by the two `extractTooltip` hooks. |

---

## 5. Constructor

```java
protected MixinAbstractContainerScreenInventory(Component title)
```

Calls `super(title)` on `Screen`. Necessary only because the mixin extends `Screen`; mixin never runs it, and the target's constructor is untouched.

---

## 6. `gitmatica$drawInventoryDiffSlot()`

```java
@ModifyExpressionValue(
        method = "extractSlot",
        at = @At(
                value = "INVOKE",
                target = "Lnet/minecraft/world/inventory/Slot;getItem()Lnet/minecraft/world/item/ItemStack;",
                ordinal = 0))
private ItemStack gitmatica$drawInventoryDiffSlot(...)
```

Targets the first `Slot.getItem()` call of `extractSlot` (ordinal `0`), i.e. the stack vanilla is about to draw. It adapts the target's `GuiGraphicsExtractor` argument to a `GuiContext` with `GuiContext.fromGuiGraphics(graphics)` and delegates to `VerifierInventoryOverlay.drawScreenStack`, which refreshes the bound container preview if the inventory changed, returns the stack unchanged when no preview exists or the slot is unbound, and otherwise draws the diff tint and returns either the original stack or a copy of the expected stack for a `REMOVED` slot. In the latter case the overlay has set `isRenderingTransparentItem`, which the GuiGraphicsExtractor mixin turns into a 50% alpha draw.

---

## 7. `gitmatica$finishInventoryDiffSlot()`

```java
@Inject(method = "extractSlot", at = @At("RETURN"))
private void gitmatica$finishInventoryDiffSlot(CallbackInfo callbackInfo)
```

Injects at the normal return of `extractSlot` and calls `VerifierInventoryOverlay.finalizeDrawStack()`, which clears `isRenderingTransparentItem`. The flag is static and read by the extractor wraps for fills, blits, text, and item states, so clearing it per slot bounds its lifetime to one slot extraction instead of the whole frame.

---

## 8. `gitmatica$exposeGhostItemToTooltipProviders()`

```java
@ModifyExpressionValue(
        method = "extractTooltip",
        at = @At(
                value = "INVOKE",
                target = "Lnet/minecraft/world/inventory/Slot;hasItem()Z"))
private boolean gitmatica$exposeGhostItemToTooltipProviders(...)
```

Rewrites the `hasItem()` value that gates tooltip construction:

1. If `hoveredSlot` is `null`, return `hasStack` unchanged.
2. Capture `previous = hoveredSlot.getItem()`.
3. If `hasStack` is `false` and `VerifierInventoryOverlay.setSlotToExpectedItem(hoveredSlot)` returns `true` (bound slot with a `REMOVED` diff and a non-empty expected stack), re-read `hoveredSlot.hasItem()`.
4. If the slot now has an item, save `previous` into the `gitmatica$previousItem` share; otherwise put `previous` back immediately with `setByPlayer`, because the write did not take effect.
5. Return the (possibly updated) result.

The `@Share` name `"gitmatica$previousItem"` is the link to `gitmatica$restoreGhostTooltipSlot`, which runs later in the same invocation.

---

## 9. `gitmatica$restoreGhostTooltipSlot()`

```java
@Inject(
        method = "extractTooltip",
        at = @At(
                value = "INVOKE",
                target = "Lnet/minecraft/world/inventory/Slot;getItem()Lnet/minecraft/world/item/ItemStack;",
                shift = At.Shift.AFTER))
private void gitmatica$restoreGhostTooltipSlot(...)
```

Injects immediately after the tooltip's `getItem()` call, so the tooltip has already captured the ghost stack. It reads the `gitmatica$previousItem` share and, when it is non-null and `hoveredSlot` is still set, calls `hoveredSlot.setByPlayer(previous)`. A `null` share means no ghost was installed and the method does nothing, which also covers every frame where the hovered slot has a real item.
