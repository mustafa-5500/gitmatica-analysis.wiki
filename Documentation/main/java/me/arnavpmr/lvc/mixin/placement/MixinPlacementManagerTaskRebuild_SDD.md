# MixinPlacementManagerTaskRebuild — Software Detailed Design

> **API Documentation:** [MixinPlacementManagerTaskRebuild.md](./MixinPlacementManagerTaskRebuild.md)  
> **Source File:** [MixinPlacementManagerTaskRebuild.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTaskRebuild.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `buildTask()`](#4-buildtask)
- [5. `gitmatica$task()`](#5-gitmaticatask)
- [6. `gitmatica$activePlacements()`](#6-gitmaticaactiveplacements)
- [7. `gitmatica$unloadStaleChunk()`](#7-gitmaticaunloadstalechunk)
- [8. `gitmatica$samePlacements()`](#8-gitmaticasameplacements)


## Usage

The mixin is applied to `fi.dy.masa.litematica.schematic.placement.PlacementManagerTaskRebuild` at class load and is never instantiated or referenced by Gitmatica code. Its single `@Overwrite` runs inside `PlacementManagerDaemonHandler`, which ticks on the client thread and executes one queued rebuild at a time, so the body has no locking and assumes client-thread state (`Minecraft.getInstance().level`, `DataManager`). The returned `Runnable` is created when Litematica schedules the rebuild and executed later, once per chunk.

---

## 1. Overview

Litematica's rebuild task builds a chunk from the placements that touch it and then replaces that chunk in the schematic world. Between scheduling and execution the player can delete, disable, or replace a placement, so the stock task can publish a chunk assembled from a placement that no longer exists, leaving stale blocks until something else rebuilds the chunk. This mixin exists to close that window: it re-reads the active placement set at the start of the run, assembles the proto chunk, and re-reads the set again immediately before `replaceChunk`, discarding the work and requesting another rebuild if the identity set changed.

Collaborators: `SchematicPlacementManager` (`getPlacementPartsInChunk`, `getAllSchematicsPlacements`, `markChunkForRebuild`, `setVisibleSubChunksNeedsUpdate`), `WorldPlacingUtils.placeToProtoChunk`, `ProtoChunkSchematic`/`ChunkSchematic`, and the placement daemon through the `GitmaticaPlacementDaemon` interface (`gitmatica$removeRebuildTasksFor`, `gitmatica$removeAllTasksFor`). Task coordinates and the schematic-world supplier come from `GitmaticaPlacementTaskContext`, added to the same task instance by `MixinPlacementManagerTask`.

Invariant: `replaceChunk` is only reached when the placement set observed after assembly is set-equal to the set the chunk was built from; every other exit path either leaves the chunk unloaded or marks it for rebuild.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinPlacementManagerTaskRebuild.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTaskRebuild.java
skinparam packageStyle rectangle

rectangle "MixinPlacementManagerTaskRebuild.java" <<FileLevel>> as file_MixinPlacementManagerTaskRebuild {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinPlacementManagerTaskRebuild {
    component "MixinPlacementManagerTaskRebuild.java::<b>activePlacements()</b>" <<FunctionLevel>> as m_1
    component "MixinPlacementManagerTaskRebuild.java::<b>buildTask()</b>" <<FunctionLevel>> as m_2
    component "MixinPlacementManagerTaskRebuild.java::<b>samePlacements()</b>" <<FunctionLevel>> as m_3
    component "MixinPlacementManagerTaskRebuild.java::<b>task()</b>" <<FunctionLevel>> as m_4
    component "MixinPlacementManagerTaskRebuild.java::<b>unloadStaleChunk()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "chunkPos()" as ext_9
cloud "chunkX()" as ext_1
cloud "chunkZ()" as ext_2
cloud "clear()" as ext_10
cloud "contains()" as ext_6
cloud "getInstance()" as ext_8
cloud "getPlacement()" as ext_3
cloud "isEnabled()" as ext_5
cloud "of()" as ext_4
cloud "worldSupplier()" as ext_7

m_1 <--> m_4
m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
m_1 --> ext_4
m_1 --> ext_5
m_1 --> ext_6
m_2 <--> m_4
m_2 --> ext_7
m_2 --> ext_8
m_2 <--> m_1
m_2 --> m_5
m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_9
m_2 <--> m_3
m_2 --> ext_10
m_5 <--> m_4
m_5 --> ext_1
m_5 --> ext_2
@enduml
```

PlantUML sources: [light theme](MixinPlacementManagerTaskRebuild_decomposition_light.puml) · [dark theme](MixinPlacementManagerTaskRebuild_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.placement;
```

```java
import java.util.ArrayList;
import java.util.Collection;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.Overwrite;
import org.spongepowered.asm.mixin.Unique;

import net.minecraft.client.Minecraft;
import net.minecraft.client.multiplayer.ClientLevel;
import net.minecraft.world.level.ChunkPos;

import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.config.Configs;
import fi.dy.masa.litematica.schematic.placement.PlacementManagerDaemonHandler;
import fi.dy.masa.litematica.schematic.placement.PlacementManagerTaskRebuild;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacementManager;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacementManager.PlacementPart;
import fi.dy.masa.litematica.util.WorldPlacingUtils;
import fi.dy.masa.litematica.world.ChunkSchematic;
import fi.dy.masa.litematica.world.ChunkSchematicState;
import fi.dy.masa.litematica.world.ProtoChunkSchematic;
import fi.dy.masa.litematica.world.WorldSchematic;
import fi.dy.masa.litematica.util.WorldUtils;
import me.arnavpmr.lvc.integration.litematica.placement.GitmaticaPlacementDaemon;
import me.arnavpmr.lvc.integration.litematica.placement.GitmaticaPlacementTaskContext;
```

- `java.util`  -  the placement snapshot (`ArrayList`, `LinkedHashSet`) and set/collection comparison helpers.
- Mixin annotations (`Mixin`, `Overwrite`, `Unique`)  -  class application, the replacement of the target method, and the namespaced private helpers.
- `net.minecraft.*` (`Minecraft`, `ClientLevel`, `ChunkPos`)  -  client-world presence check and chunk addressing.
- `fi.dy.masa.litematica.*`  -  the target class, the placement manager and daemon, the schematic world and proto-chunk pipeline, and the `LOAD_ENTIRE_SCHEMATICS`/chunk-loaded gates.
- `me.arnavpmr.lvc.integration.litematica.placement.*`  -  the `GitmaticaPlacementTaskContext` and `GitmaticaPlacementDaemon` extension interfaces the body casts to.

---

## 3. Class Declaration

```java
@Mixin(PlacementManagerTaskRebuild.class)
abstract class MixinPlacementManagerTaskRebuild
{
```

`@Mixin` targets Litematica's concrete rebuild task; the class is package-private and abstract because it is never instantiated as itself. It extends no target superclass and declares no `@Shadow` members; instead it reads the task state through the `GitmaticaPlacementTaskContext` cast in `gitmatica$task()`. The `@Overwrite` gains control at exactly the point where the chunk is published, which an `@Inject` could not do because Litematica's own publish step has to be suppressed, not wrapped.

---

## 4. `buildTask()`

```java
@Overwrite
protected Runnable buildTask()
```

The overwrite returns a lambda that performs one chunk rebuild. Ordered behaviour:

1. Fetch `SchematicPlacementManager` from `DataManager`, the `WorldSchematic` from `gitmatica$task().gitmatica$worldSupplier().get()`, and `Minecraft.getInstance().level`.
2. If the client level is `null`, call `PlacementManagerDaemonHandler.INSTANCE.clearAllTasks()` and return.
3. If `gitmatica$activePlacements(manager)` is empty, call `gitmatica$unloadStaleChunk(schematicWorld)` and return  -  the chunk must disappear, not stay stale.
4. If `Configs.Generic.LOAD_ENTIRE_SCHEMATICS.getBooleanValue()` is set, or `WorldUtils.isClientChunkLoaded(clientWorld, chunkX, chunkZ)` is true, unload an existing chunk (entities first, then `unloadChunk`) and `loadChunk`, calling `setVisibleSubChunksNeedsUpdate()` after each step that changes chunk presence.
5. If the chunk still is not present, return.
6. Build `new ProtoChunkSchematic(new ChunkSchematic(schematicWorld, chunkPos))`, set its state to `ChunkSchematicState.PROTO`, and apply `WorldPlacingUtils.placeToProtoChunk` for every placement in the active list.
7. Recompute the active list and compare with `gitmatica$samePlacements`. On mismatch, `protoChunk.clear()`, then either `gitmatica$unloadStaleChunk` (current list empty) or `manager.markChunkForRebuild` (a new rebuild will pick up the new set), and return without touching the chunk.
8. On match, `unloadEntitiesByChunk`, `getChunkSource().replaceChunk(...)` with `protoChunk.getWrapped()`, and `spawnAllEntitiesNow(schematicWorld)`.
9. After the placement loop: `protoChunk.clear()`, remove the chunk's rebuild tasks through `GitmaticaPlacementDaemon.gitmatica$removeRebuildTasksFor`, `scheduleChunkRenders`, and mark visible sub-chunks dirty. The early return at step 3 guarantees the active list was non-empty here, so this tail always runs on a chunk that was just assembled.

The method mutates only schematic-world state and manager flags; it never touches the client world. Every early return is a deliberate no-op for that chunk, so the daemon's queue drains rather than retrying immediately.

---

## 5. `gitmatica$task()`

```java
@Unique
private GitmaticaPlacementTaskContext gitmatica$task()
```

Casts `this` to `GitmaticaPlacementTaskContext` and is called at every point where the chunk coordinates or world supplier are needed, which keeps the repeated cast in one place. The cast succeeds because mixin merges `MixinPlacementManagerTask`'s implementation into `PlacementManagerTask`, the superclass of the target; if that sibling mixin were missing, the first cast would throw `ClassCastException` inside the daemon task.

---

## 6. `gitmatica$activePlacements()`

```java
@Unique
private List<SchematicPlacement> gitmatica$activePlacements(
        SchematicPlacementManager manager)
```

Iterates `manager.getPlacementPartsInChunk(chunkX, chunkZ)` and adds `part.getPlacement()` to a `LinkedHashSet`, which de-duplicates placements that contribute more than one placement part to the chunk. When nothing touches the chunk it returns the immutable `List.of()`. Otherwise it fetches `manager.getAllSchematicsPlacements()` once and copies the placements that are both `isEnabled()` and still in that list into an `ArrayList`; disabled placements and placements unregistered mid-tick are therefore excluded from both the build and the identity comparison.

---

## 7. `gitmatica$unloadStaleChunk()`

```java
@Unique
private void gitmatica$unloadStaleChunk(WorldSchematic schematicWorld)
```

First removes every daemon task for the chunk (`gitmatica$removeAllTasksFor`), so no queued rebuild can resurrect the chunk, then unloads the chunk's entities and the chunk itself. The order matters: tasks are removed before the chunk disappears, so a concurrently queued run for the same chunk cannot reload it. Called both when the chunk has no active placements and when a rebuild detects that the last placement vanished during assembly.

---

## 8. `gitmatica$samePlacements()`

```java
@Unique
private boolean gitmatica$samePlacements(
        Collection<SchematicPlacement> expected,
        Collection<SchematicPlacement> current)
```

Implements set equality without allocating: equal `size()` and `expected.containsAll(current)` plus `current.containsAll(expected)` together reject added, removed, and replaced placements. Placement instances are compared by identity/equality of the `SchematicPlacement` objects themselves, so a deleted-and-recreated placement for the same region is treated as a change and the proto chunk is rebuilt instead of published.
