# MixinEntityDataManager — Software Detailed Design

> **API Documentation:** [MixinEntityDataManager.md](./MixinEntityDataManager.md)  
> **Source File:** [MixinEntityDataManager.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/lifecycle/MixinEntityDataManager.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$clearBulkCaptureCache()`](#4-gitmaticaclearbulkcapturecache)


## Usage

`MixinEntityDataManager` is applied to Litematica's `EntityDataManager` at class load and runs on the client thread during Litematica's reset. The handler performs one `synchronized` clear of [`LvcServuxBulkEntityCache`](../../capture/LvcServuxBulkEntityCache.md) and nothing else, so it has no lifecycle or ordering requirements beyond running after the target's own cleanup.

---

## 1. Overview

Litematica's `EntityDataManager` owns per-connection entity data and is reset when the client leaves a world or its data sync is torn down. Gitmatica keeps a parallel cache of raw Servux replies in `LvcServuxBulkEntityCache` — pending requests keyed by `ChunkPos`, recorded replies, and a block-entity map — because Litematica exposes neither the raw payloads nor a completion callback. Those entries are only meaningful for the connection that produced them: if they survived a world change, a later session could read block-entity NBT from the previous server, and `hasReply` would report a column as answered so `LvcServuxWorldReader` would prefer stale data over the live world.

Hooking the same reset keeps the two caches' lifetimes aligned. `TAIL` is used rather than `HEAD` so Litematica has finished its own cleanup before Gitmatica drops its parallel state; the clear itself is idempotent and safe to run twice. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinEntityDataManager.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/lifecycle/MixinEntityDataManager.java
skinparam packageStyle rectangle

rectangle "MixinEntityDataManager.java" <<FileLevel>> as file_MixinEntityDataManager {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinEntityDataManager {
    component "MixinEntityDataManager.java::<b>clearBulkCaptureCache()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "clear()" as ext_1

m_1 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinEntityDataManager_decomposition_light.puml) · [dark theme](MixinEntityDataManager_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.lifecycle;
```

```java
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

import fi.dy.masa.litematica.data.EntityDataManager;
import me.arnavpmr.lvc.capture.LvcServuxBulkEntityCache;
```

- Mixin runtime (`Mixin`, `At`, `Inject`, `CallbackInfo`) — declares the target and the tail hook.
- Litematica (`EntityDataManager`) — the per-connection entity-data manager whose `reset` marks teardown.
- Gitmatica ([`LvcServuxBulkEntityCache`](../../capture/LvcServuxBulkEntityCache.md)) — the parallel capture cache being cleared.

---

## 3. Class Declaration

```java
@Mixin(EntityDataManager.class)
abstract class MixinEntityDataManager
{
```

`@Mixin` names Litematica's `EntityDataManager` with Mixin's default priority. The class is `abstract` and package-private: it exists only as a transformation stub, and the private handler is never invoked from Gitmatica code.

---

## 4. `gitmatica$clearBulkCaptureCache()`

```java
@Inject(method = "reset", at = @At("TAIL"))
private void gitmatica$clearBulkCaptureCache(boolean logout, CallbackInfo callbackInfo)
```

At `TAIL` of `EntityDataManager.reset(boolean)`, Litematica's own maps have already been cleared, so the hook only has to dispose of Gitmatica's mirror. It calls `LvcServuxBulkEntityCache.clear()`, a `synchronized` method that empties the `REQUESTS`, `REPLIES`, and `BLOCK_ENTITY_REPLIES` maps; a later `recordBulkReply` therefore finds no pending request and drops the payload, and `hasReply` returns `false` until the next `beginRequest`.

The `logout` parameter exists only to mirror the target's parameter list and is ignored: a logout and any other reset path invalidate the cache equally, so no branch is needed. The handler does not touch the callback and cannot change the reset's outcome.
