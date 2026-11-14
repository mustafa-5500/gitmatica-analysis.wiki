# PlacementManagerDaemonAccess — Software Detailed Design

> **API Documentation:** [PlacementManagerDaemonAccess.md](./PlacementManagerDaemonAccess.md)  
> **Source File:** [PlacementManagerDaemonAccess.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/access/PlacementManagerDaemonAccess.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$removeRebuildTasksFor()`](#4-gitmaticaremoverebuildtasksfor)
- [5. `gitmatica$removeAllTasksFor()`](#5-gitmaticaremovealltasksfor)


## Usage

`PlacementManagerDaemonAccess` is applied to `PlacementManagerDaemonHandler` when Litematica's placement daemon class loads. It is the wiring, not the caller: `GitmaticaPlacementDaemon` is the interface Gitmatica code programs against, and the rebuild task casts `PlacementManagerDaemonHandler.INSTANCE` to it inside the runnable built by `MixinPlacementManagerTaskRebuild`. The interface has no state, and its invokers simply forward to the handler instance on the thread that runs that rebuild task.

---

## 1. Overview

Litematica queues chunk rebuild work in `PlacementManagerDaemonHandler`, whose only per-column removal entry points — `removeRebuildTasksFor(int, int)` and `removeAllTasksFor(int, int)` — are `protected`. A client mod cannot call them through the public type, and reflection would break on every Litematica rename. Gitmatica's rebuild path (`MixinPlacementManagerTaskRebuild`) needs them: after rebuilding a chunk it must drop the corresponding rebuild tasks, and when a chunk is unloaded it must drop all queued tasks for that column, otherwise the daemon keeps scheduling work for data that no longer exists.

The solution is an accessor mixin: `GitmaticaPlacementDaemon` (in `me.arnavpmr.lvc.integration.litematica.placement`) declares the two `gitmatica$`-prefixed methods as a normal interface, and this `@Mixin` interface adds that interface to the Litematica class with `@Invoker` accessors providing the bodies. Call sites stay typed against Gitmatica's own interface, and only this package knows how the calls reach Litematica. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `PlacementManagerDaemonAccess.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/access/PlacementManagerDaemonAccess.java
skinparam packageStyle rectangle

rectangle "PlacementManagerDaemonAccess.java" <<FileLevel>> as file_PlacementManagerDaemonAccess {
}

@enduml
```

PlantUML sources: [light theme](PlacementManagerDaemonAccess_decomposition_light.puml) · [dark theme](PlacementManagerDaemonAccess_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.access;
```

```java
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.gen.Invoker;

import fi.dy.masa.litematica.schematic.placement.PlacementManagerDaemonHandler;
import me.arnavpmr.lvc.integration.litematica.placement.GitmaticaPlacementDaemon;
```

- `Mixin` — declares `PlacementManagerDaemonHandler` as the target class.
- `Invoker` — generates the accessor bodies that call the two `protected` Litematica methods.
- `PlacementManagerDaemonHandler` — the Litematica daemon class the interface is applied to.
- [`GitmaticaPlacementDaemon`](../../integration/litematica/placement/GitmaticaPlacementDaemon.md) — the Gitmatica-side contract the accessor extends and implements.

---

## 3. Class Declaration

```java
@Mixin(PlacementManagerDaemonHandler.class)
public interface PlacementManagerDaemonAccess extends GitmaticaPlacementDaemon
{
```

Unlike Gitmatica's class mixins, this one is a `public` interface: Mixin adds it to `PlacementManagerDaemonHandler`, and the added superinterface `GitmaticaPlacementDaemon` is the public contract that other packages cast the handler to. Both declared methods are implicitly public and both override the inherited declarations, so the `@Invoker` bodies are what make the cast call sites work at runtime.

---

## 4. `gitmatica$removeRebuildTasksFor()`

```java
@Invoker("removeRebuildTasksFor")
void gitmatica$removeRebuildTasksFor(int chunkX, int chunkZ);
```

`@Invoker("removeRebuildTasksFor")` generates a body that invokes `PlacementManagerDaemonHandler.removeRebuildTasksFor(int, int)` on the handler instance; the Litematica method is `protected`, so this accessor is the supported way to reach it. `@Override` ties the accessor to `GitmaticaPlacementDaemon`, which is how `MixinPlacementManagerTaskRebuild` and any future caller reach it. Gitmatica calls it after the rebuilt chunk has been written to the schematic world and before that chunk's renders are scheduled, so the daemon does not rebuild a column that was just finished.

---

## 5. `gitmatica$removeAllTasksFor()`

```java
@Invoker("removeAllTasksFor")
void gitmatica$removeAllTasksFor(int chunkX, int chunkZ);
```

`@Invoker("removeAllTasksFor")` maps to Litematica's protected `removeAllTasksFor(int, int)`, the broad per-column removal used when a column is dropped entirely. `MixinPlacementManagerTaskRebuild` calls it from `gitmatica$unloadStaleChunk` before unloading the chunk from the schematic world, so the daemon holds no queued work for a column that no longer exists. Like the rebuild variant, the accessor is the `@Override` implementation of the `GitmaticaPlacementDaemon` method and performs no checks of its own.
