# MixinMultiPlayerGameModeInventory — Software Detailed Design

> **API Documentation:** [MixinMultiPlayerGameModeInventory.md](./MixinMultiPlayerGameModeInventory.md)  
> **Source File:** [MixinMultiPlayerGameModeInventory.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinMultiPlayerGameModeInventory.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$rememberOpenedContainer()`](#4-gitmaticarememberopenedcontainer)


## Usage

`MixinMultiPlayerGameModeInventory` is applied to `MultiPlayerGameMode` at class load, typically when the client connects. `useItemOn` runs on the client thread as part of `Minecraft`'s right-click handling, and the position it records is consumed by the `Gui.setScreen` hook later in the same click when a menu opens. The class holds no state of its own: the remembered position lives in the static fields of [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md).

---

## 1. Overview

Gitmatica's Change Viewer can compare the container a player opens with the container inventory the schematic expects. Two facts are needed at different moments: whether the right-click was consumed, which only `useItemOn`'s return value reveals, and which screen subsequently opened, which only `Gui.setScreen` reveals. This mixin captures the first half — it records the clicked block position only when the interaction succeeded, so a failed click cannot later be mistaken for a container opening — and `MixinMinecraftGui` captures the second, consuming and clearing the position.

The injection is at `RETURN`, so the `InteractionResult` is already computed and is only read, never replaced. `priority = 970` sits below Mixin's default 1000 and fixes this handler's order relative to other mods' handlers on the same method. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinMultiPlayerGameModeInventory.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/inventory/MixinMultiPlayerGameModeInventory.java
skinparam packageStyle rectangle

rectangle "MixinMultiPlayerGameModeInventory.java" <<FileLevel>> as file_MixinMultiPlayerGameModeInventory {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinMultiPlayerGameModeInventory {
    component "MixinMultiPlayerGameModeInventory.java::<b>rememberOpenedContainer()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "onContainerClick()" as ext_1

m_1 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinMultiPlayerGameModeInventory_decomposition_light.puml) · [dark theme](MixinMultiPlayerGameModeInventory_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.inventory;
```

```java
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfoReturnable;

import net.minecraft.client.multiplayer.MultiPlayerGameMode;
import net.minecraft.client.player.LocalPlayer;
import net.minecraft.world.InteractionHand;
import net.minecraft.world.InteractionResult;
import net.minecraft.world.phys.BlockHitResult;

import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryOverlay;
```

- Mixin runtime (`Mixin`, `At`, `Inject`, `CallbackInfoReturnable`) — declares the target and the value-returning hook.
- Minecraft interaction types (`MultiPlayerGameMode`, `LocalPlayer`, `InteractionHand`, `InteractionResult`, `BlockHitResult`) — the target class, the `useItemOn` parameter list, and the `InteractionResult` whose `consumesAction()` gates the hook.
- Gitmatica ([`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md)) — receives the clicked position through `onContainerClick`.

---

## 3. Class Declaration

```java
@Mixin(value = MultiPlayerGameMode.class, priority = 970)
abstract class MixinMultiPlayerGameModeInventory
{
```

`value` names the vanilla interaction controller; the explicit `priority = 970` is below Mixin's default 1000, which fixes this handler's position in the injection chain for `useItemOn`. The class is `abstract` and package-private because Mixin only needs a transformation stub and no Java code instantiates it.

---

## 4. `gitmatica$rememberOpenedContainer()`

```java
@Inject(method = "useItemOn", at = @At("RETURN"))
private void gitmatica$rememberOpenedContainer(
        LocalPlayer player,
        InteractionHand hand,
        BlockHitResult hitResult,
        CallbackInfoReturnable<InteractionResult> callbackInfo)
```

Injects at the return of `MultiPlayerGameMode.useItemOn(LocalPlayer, InteractionHand, BlockHitResult)`, whose return type is `InteractionResult`. The handler evaluates `callbackInfo.getReturnValue().consumesAction()`; a consuming result means the click did something in the world — typically opening a container block — and triggers `VerifierInventoryOverlay.onContainerClick(hitResult)`, which saves `hitResult.getBlockPos().immutable()` as the pending click position for the next screen change.

The player and hand parameters exist only because the callback must mirror the target's parameter list; they are not read. The return value is read but never overwritten, so the interaction result observed by `Minecraft` is unchanged. The dereference is unguarded: an injector that set the return value to `null` at a later point in the chain would make this handler throw a `NullPointerException`.
