# GitmaticaPlacementDaemon — Software Detailed Design

> **API Documentation:** [GitmaticaPlacementDaemon.md](./GitmaticaPlacementDaemon.md)  
> **Source File:** [GitmaticaPlacementDaemon.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/placement/GitmaticaPlacementDaemon.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$removeRebuildTasksFor()`](#4-gitmaticaremoverebuildtasksfor)
- [5. `gitmatica$removeAllTasksFor()`](#5-gitmaticaremovealltasksfor)


## Usage

`GitmaticaPlacementDaemon` is implemented by the `PlacementManagerDaemonAccess` mixin rather than by a Gitmatica class, so it has no construction or lifecycle of its own. Its only caller is `MixinPlacementManagerTaskRebuild`: the `@Overwrite` of `PlacementManagerTaskRebuild.buildTask()` casts `PlacementManagerDaemonHandler.INSTANCE` to this interface inside the runnable that Litematica executes when a queued rebuild runs. Both calls therefore happen on the client tick path that owns the placement daemon and the schematic world; the interface adds no synchronization and assumes the handler singleton is alive.

---

## 1. Overview

Litematica's `PlacementManagerDaemonHandler` schedules per-column rebuild work for the schematic world. `MixinPlacementManagerTaskRebuild` replaces Litematica's rebuild runnable with a version that validates the covering placements twice and only then commits a proto chunk into the schematic world, which makes cancellation an explicit part of the design. Two clean-up moments need the daemon's own queue: after a successful commit the column's rebuild tasks must go away so the daemon does not schedule the same work again, and when the column has no enabled placements left every task for it must be dropped before the chunk is unloaded, otherwise a delayed rebuild could publish data for placements that no longer exist.

The two entry points that do this, `removeRebuildTasksFor(int, int)` and `removeAllTasksFor(int, int)`, are `protected` in Litematica, so Gitmatica declares this interface and adds it to the handler through `PlacementManagerDaemonAccess`, whose `@Invoker` methods provide the bodies. Call sites stay typed against this Gitmatica interface, and only `me.arnavpmr.lvc.mixin.access` knows the Litematica method names. Both operations are per-column and identity-based: the chunk coordinates select the daemon's queued tasks, and neither has a return value, so callers cannot tell whether anything matched.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaPlacementDaemon.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/placement/GitmaticaPlacementDaemon.java
skinparam packageStyle rectangle

rectangle "GitmaticaPlacementDaemon.java" <<FileLevel>> as file_GitmaticaPlacementDaemon {
}

@enduml
```

PlantUML sources: [light theme](GitmaticaPlacementDaemon_decomposition_light.puml) · [dark theme](GitmaticaPlacementDaemon_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.placement;
```

The file declares no imports: both signatures use only `int` parameters, so the interface has no compile-time dependency on Litematica or Minecraft types. That keeps the contract usable from any package that already has a reason to hold a `PlacementManagerDaemonHandler`.

---

## 3. Class Declaration

```java
public interface GitmaticaPlacementDaemon
{
```

A plain `public` interface with no supertypes, fields, or constructors, declaring two methods. Its implementation is `PlacementManagerDaemonAccess`, a `public interface` annotated `@Mixin(PlacementManagerDaemonHandler.class)` that extends this one; both accessor methods carry `@Override` plus `@Invoker`, so the handler gains exactly these two methods with the `gitmatica$`-prefixed names. The accessor is listed in the `client` array of the required `gitmatica.mixins.json`, so the cast used by the rebuild task succeeds in the normal client environment.

---

## 4. `gitmatica$removeRebuildTasksFor()`

```java
void gitmatica$removeRebuildTasksFor(int chunkX, int chunkZ);
```

Removes the rebuild tasks the daemon has queued for the given chunk column, so a column that was just assembled and written into the schematic world is not rebuilt again. `PlacementManagerDaemonAccess` supplies the body with `@Invoker("removeRebuildTasksFor")` over Litematica's protected method; `MixinPlacementManagerTaskRebuild` calls it after `replaceChunk(...)` and `spawnAllEntitiesNow(...)` (or when no placements remain by that point) and before `scheduleChunkRenders(...)` and `setVisibleSubChunksNeedsUpdate()`. The call is plain interface dispatch with no checks: the coordinates are used as supplied, and the caller must already be on the daemon's thread.

---

## 5. `gitmatica$removeAllTasksFor()`

```java
void gitmatica$removeAllTasksFor(int chunkX, int chunkZ);
```

Drops every placement-daemon task queued for the chunk column — the broader sweep compared with the rebuild-only method above. `MixinPlacementManagerTaskRebuild.gitmatica$unloadStaleChunk(...)` invokes it when the column's placement set has become empty, then unloads that column's entities and the chunk itself from the schematic world, so no queued task can rebuild a column that is being removed. Like the rebuild variant, `PlacementManagerDaemonAccess` implements it with `@Invoker("removeAllTasksFor")` and the call performs no validation, so an outdated column coordinate silently matches nothing.
