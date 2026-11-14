# MixinClientPacketListenerInventory — Software Detailed Design

> **API Documentation:** [MixinClientPacketListenerInventory.md](./MixinClientPacketListenerInventory.md)  
> **Source File:** [MixinClientPacketListenerInventory.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinClientPacketListenerInventory.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$markVerifierBlockEntityChanged()`](#4-gitmaticamarkverifierblockentitychanged)
- [5. `gitmatica$markOpenContainerSlotChanged()`](#5-gitmaticamarkopencontainerslotchanged)
- [6. `gitmatica$markOpenContainerContentChanged()`](#6-gitmaticamarkopencontainercontentchanged)


## Usage

`MixinClientPacketListenerInventory` is applied by Mixin when `ClientPacketListener` is loaded, before the client can receive play packets. All three handlers run on the client thread that processes the packet, after the vanilla handler has applied the update, and only mutate Litematica/verifier state — none of them cancels, throws, or blocks. The class is package-private and named only in `gitmatica.mixins.json`, so no Gitmatica code holds a reference to it.

---

## 1. Overview

Container contents and block-entity data reach the client as separate packets. Litematica's schematic verifier keeps per-position verification results, and Gitmatica's `VerifierInventoryOverlay` keeps a preview of the container it bound when a menu screen opened; without a notification both would keep using data that the server has already replaced. This mixin is the single place that translates the three relevant packet arrivals into invalidation calls: block-entity updates go to `SchematicVerifier.markVerifierBlockChanges`, and slot/content updates re-snapshot the bound container.

Every injection uses `at = @At("RETURN")`, so the vanilla update has already been applied to the client level or menu when the handler runs; a `HEAD` hook would have captured the pre-update state. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinClientPacketListenerInventory.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/inventory/MixinClientPacketListenerInventory.java
skinparam packageStyle rectangle

rectangle "MixinClientPacketListenerInventory.java" <<FileLevel>> as file_MixinClientPacketListenerInventory {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinClientPacketListenerInventory {
    component "MixinClientPacketListenerInventory.java::<b>markOpenContainerContentChanged()</b>" <<FunctionLevel>> as m_1
    component "MixinClientPacketListenerInventory.java::<b>markOpenContainerSlotChanged()</b>" <<FunctionLevel>> as m_2
    component "MixinClientPacketListenerInventory.java::<b>markVerifierBlockEntityChanged()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "markOpenContainerChanged()" as ext_1

m_1 --> ext_1
m_2 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinClientPacketListenerInventory_decomposition_light.puml) · [dark theme](MixinClientPacketListenerInventory_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.inventory;
```

```java
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

import net.minecraft.client.multiplayer.ClientPacketListener;
import net.minecraft.network.protocol.game.ClientboundBlockEntityDataPacket;
import net.minecraft.network.protocol.game.ClientboundContainerSetContentPacket;
import net.minecraft.network.protocol.game.ClientboundContainerSetSlotPacket;

import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryOverlay;
```

- Mixin runtime (`Mixin`, `At`, `Inject`, `CallbackInfo`) — declares the target and the three return hooks.
- Minecraft networking (`ClientPacketListener` and the three `Clientbound*Packet` payload types) — the mixin target and the packet each handler receives.
- Litematica (`SchematicVerifier`) — static verifier entry point called by the block-entity hook.
- Gitmatica ([`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md)) — overlay invalidation shared by the two container hooks.

---

## 3. Class Declaration

```java
@Mixin(ClientPacketListener.class)
abstract class MixinClientPacketListenerInventory
{
```

`@Mixin` names the vanilla target without a `priority`, so Mixin's default (1000) applies. The class is `abstract` and package-private because Mixin only needs a transformation stub: it is never instantiated and none of its private `gitmatica$` handlers are called from Java code.

---

## 4. `gitmatica$markVerifierBlockEntityChanged()`

```java
@Inject(method = "handleBlockEntityData", at = @At("RETURN"))
private void gitmatica$markVerifierBlockEntityChanged(
        ClientboundBlockEntityDataPacket packet,
        CallbackInfo callbackInfo)
```

Injects at the return of `ClientPacketListener.handleBlockEntityData(ClientboundBlockEntityDataPacket)`, i.e. after the vanilla handler has installed the block entity and applied the packet's NBT. The handler forwards `packet.getPos()` to `SchematicVerifier.markVerifierBlockChanges(BlockPos)`, the public static entry point Litematica exposes for reporting a changed block to its verifier. There is no branch, null check, or exception handling: `getPos()` is always present for this packet, and the callback is neither read nor cancelled.

---

## 5. `gitmatica$markOpenContainerSlotChanged()`

```java
@Inject(method = "handleContainerSetSlot", at = @At("RETURN"))
private void gitmatica$markOpenContainerSlotChanged(
        ClientboundContainerSetSlotPacket packet,
        CallbackInfo callbackInfo)
```

Injects at the return of `handleContainerSetSlot(ClientboundContainerSetSlotPacket)`, after the packet has updated one slot of the open menu's container. The handler calls `VerifierInventoryOverlay.markOpenContainerChanged()`, which rebuilds the bound container's preview and its inventory signature when a container is bound, and returns immediately when `boundContainer`/`boundPos` are null. Running at `RETURN` matters: the rebuilt preview and signature see the new slot contents, so the Change Viewer's inventory diff does not lag one update behind.

---

## 6. `gitmatica$markOpenContainerContentChanged()`

```java
@Inject(method = "handleContainerContent", at = @At("RETURN"))
private void gitmatica$markOpenContainerContentChanged(
        ClientboundContainerSetContentPacket packet,
        CallbackInfo callbackInfo)
```

Injects at the return of `handleContainerContent(ClientboundContainerSetContentPacket)`, the packet that replaces a container's complete contents and therefore arrives when a menu is first opened. The handler performs the same `VerifierInventoryOverlay.markOpenContainerChanged()` invalidation as the slot hook; it does not inspect the packet, because the overlay re-reads the bound container rather than trusting packet contents. Keeping both hooks on the same call means a single-slot update and a full refresh cannot diverge in how they invalidate the preview.
