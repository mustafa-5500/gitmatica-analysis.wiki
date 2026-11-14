# MixinServuxLitematicaHandler — Software Detailed Design

> **API Documentation:** [MixinServuxLitematicaHandler.md](./MixinServuxLitematicaHandler.md)  
> **Source File:** [MixinServuxLitematicaHandler.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/network/MixinServuxLitematicaHandler.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$captureBulkReply()`](#4-gitmaticacapturebulkreply)


## Usage

`MixinServuxLitematicaHandler` is applied when Litematica's `ServuxLitematicaHandler` class is loaded, which happens when the client initializes Litematica's entity-data syncing. Its handler runs on the client thread that decodes the Servux payload and only reads the payload and forwards a copy; all correlation state lives in [`LvcServuxBulkEntityCache`](../../capture/LvcServuxBulkEntityCache.md), which the hook calls once per incoming reply.

---

## 1. Overview

Servux is the server-side companion protocol Litematica uses to request entity and block-entity data from a server. `ServuxLitematicaHandler` receives those replies, decodes them, and feeds Litematica's own `EntityDataManager` cache, but it exposes neither the raw NBT nor a completion callback. Gitmatica's capture path needs the reply payload itself to store block-entity and entity records — `LvcServuxWorldReader` prefers these fresh replies when `requireFreshBulkReply` is set and falls back to Litematica's cache otherwise — so this mixin intercepts the handler at `HEAD` and copies the payload into `LvcServuxBulkEntityCache`.

Injecting at `HEAD` rather than `RETURN` means the copy happens before Litematica validates, routes, or discards the payload, so a reply that Gitmatica requested is captured even if Litematica's own handler rejects it. The cache then applies its own filter and matches the payload against a request opened by `LvcServuxBulkRequestPlanner`; replies for columns with no pending request are dropped, which keeps unsolicited server traffic out of the capture. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinServuxLitematicaHandler.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/network/MixinServuxLitematicaHandler.java
skinparam packageStyle rectangle

rectangle "MixinServuxLitematicaHandler.java" <<FileLevel>> as file_MixinServuxLitematicaHandler {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinServuxLitematicaHandler {
    component "MixinServuxLitematicaHandler.java::<b>captureBulkReply()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "recordBulkReply()" as ext_1

m_1 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinServuxLitematicaHandler_decomposition_light.puml) · [dark theme](MixinServuxLitematicaHandler_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.network;
```

```java
import javax.annotation.Nullable;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

import net.minecraft.nbt.CompoundTag;

import fi.dy.masa.litematica.network.ServuxLitematicaHandler;
import me.arnavpmr.lvc.capture.LvcServuxBulkEntityCache;
```

- `javax.annotation.Nullable` — documents that the reply payload may be absent.
- Mixin runtime (`Mixin`, `At`, `Inject`, `CallbackInfo`) — declares the target and the head hook.
- `CompoundTag` — the payload type the handler forwards.
- Litematica (`ServuxLitematicaHandler`) — the Servux client handler being intercepted.
- Gitmatica ([`LvcServuxBulkEntityCache`](../../capture/LvcServuxBulkEntityCache.md)) — the capture cache that owns reply correlation.

---

## 3. Class Declaration

```java
@Mixin(ServuxLitematicaHandler.class)
abstract class MixinServuxLitematicaHandler
{
```

The target is Litematica's generic `ServuxLitematicaHandler<T extends CustomPacketPayload>`, referenced by its raw class literal. The mixin uses Mixin's default priority (1000) and is `abstract`/package-private, so no Gitmatica code can instantiate or call it.

---

## 4. `gitmatica$captureBulkReply()`

```java
@Inject(method = "handleBulkData", at = @At("HEAD"))
private void gitmatica$captureBulkReply(
        int transactionId,
        @Nullable CompoundTag data,
        CallbackInfo callbackInfo)
```

At `HEAD` of `handleBulkData` the payload has not yet been decoded into Litematica's cache. The handler checks `data != null && !data.isEmpty()` and forwards the tag to `LvcServuxBulkEntityCache.recordBulkReply`, a `synchronized` method that requires `Task == "BulkEntityReply"` plus integer `chunkX`/`chunkZ`, removes the pending request for that column (so each `beginRequest` accepts exactly one reply), copies the `TileEntities` list into a `BlockPos`-keyed map, copies `Entities` into immutable entries, and logs a debug line. `transactionId` is unused because replies are keyed by chunk coordinates.

Compatibility constraint: `@Inject` requires the handler's parameter list to match the target method's exactly, and this callback declares `(int transactionId, @Nullable CompoundTag data)`. The Litematica 0.28.8 artifact pinned by `gradle.properties` declares `private void handleBulkData(fi.dy.masa.malilib.util.data.tag.CompoundData, int)` — descriptor `(Lfi/dy/masa/malilib/util/data/tag/CompoundData;I)V` — which does not match this callback; since `gitmatica.mixins.json` uses `"required": true` with `injectors.defaultRequire` 1, such a mismatch is a load-time apply failure rather than a silently skipped hook. The callback signature is therefore the first thing to verify when Servux captures come back empty.
