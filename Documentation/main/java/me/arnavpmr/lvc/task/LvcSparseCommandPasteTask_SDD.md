# LvcSparseCommandPasteTask — Software Detailed Design

> **API Documentation:** [LvcSparseCommandPasteTask.md](./LvcSparseCommandPasteTask.md)  
> **Source File:** [LvcSparseCommandPasteTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSparseCommandPasteTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `shouldRemove()`](#6-shouldremove)
- [7. `setCompletionListener()`](#7-setcompletionlistener)
- [8. `pasteBlock()`](#8-pasteblock)
- [9. `shouldSetBlock()`](#9-shouldsetblock)
- [10. `generateStrips()`](#10-generatestrips)
- [11. `getBlockStripLength()`](#11-getblockstriplength)


## Usage

This task is the last stage of a remote apply: `LvcRemoteServerApplyTask` has built a sparse Litematica schematic from the target commit, written it to a temporary file, registered a temporary `SchematicPlacement`, and then creates this task to place the result through Litematica's command paste path. It is scheduled on the client scheduler with `COMMAND_TASK_INTERVAL` and is driven entirely by Litematica's `TaskBase` tick loop, so it has no Git, repository, or network work of its own. Its lifetime is bounded by the world epoch captured at construction: once the world unloads, `shouldRemove()` reports stale, the scheduler drops the task, and the guarded completion listener suppresses the caller's cleanup callback.

---

## 1. Overview

Gitmatica's remote apply generally sends a sparse schematic: only blocks whose state actually differs are included, and every other position inside a region that the planner looked at is written as `Blocks.STRUCTURE_VOID` by the schematic builder. Without filtering, the inherited per-block predicate, strip builder, and paste call would treat such a cell like any other state, so the sentinel would surface as a block change and erase a block Gitmatica deliberately skipped. `LvcSparseCommandPasteTask` is the adapter that makes the sparse representation safe: it filters structure void at every decision point of the inherited paste pipeline while leaving every other aspect of command pasting to `TaskPasteSchematicPerChunkCommand`.

A second, independent concern is staleness. A command paste runs over multiple ticks and the player can leave the world in the middle of it; Litematica keeps scheduler tasks around, so a task constructed for the old level could otherwise keep issuing block changes or fire its completion listener while Gitmatica is tearing down its temporary placement. The class captures `LvcTaskEpoch.capture()` at construction, overrides `shouldRemove()` to report stale after an epoch change, and wraps the caller's `ICompletionListener` with `LvcTaskEpoch.guard` so completion and abort callbacks are dropped together with the task. Both guards use the same epoch, which `LvcTaskRegistry.abortActiveOperationForWorldUnload` increments exactly once per unload.

The paste itself is unchanged: `pasteBlock` and `shouldSetBlock` delegate to the superclass for non-void states, and `generateStrips` fills the work array the inherited paste loop consumes (a `0` cell means skip, a positive cell is a run length). The only semantic difference inside the array builder is that a structure-void cell always writes `0` and that run detection stops at structure void as well as at a state change.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSparseCommandPasteTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSparseCommandPasteTask.java
skinparam packageStyle rectangle

rectangle "LvcSparseCommandPasteTask.java" <<FileLevel>> as file_LvcSparseCommandPasteTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSparseCommandPasteTask {
    component "LvcSparseCommandPasteTask.java::<b>generateStrips()</b>" <<FunctionLevel>> as m_1
    component "LvcSparseCommandPasteTask.java::<b>getBlockStripLength()</b>" <<FunctionLevel>> as m_2
    component "LvcSparseCommandPasteTask.java::<b>pasteBlock()</b>" <<FunctionLevel>> as m_3
    component "LvcSparseCommandPasteTask.java::<b>setCompletionListener()</b>" <<FunctionLevel>> as m_4
    component "LvcSparseCommandPasteTask.java::<b>shouldRemove()</b>" <<FunctionLevel>> as m_5
    component "LvcSparseCommandPasteTask.java::<b>shouldSetBlock()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "guard()" as ext_1
cloud "isCurrent()" as ext_2

m_1 <--> m_2
m_3 --> m_3
m_4 --> m_4
m_4 --> ext_1
m_5 --> ext_2
m_5 <--> m_5
m_6 <--> m_6
@enduml
```

PlantUML sources: [light theme](LvcSparseCommandPasteTask_decomposition_light.puml) · [dark theme](LvcSparseCommandPasteTask_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.util.Collection;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import net.minecraft.core.Direction;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.level.chunk.ChunkAccess;
import net.minecraft.world.level.chunk.LevelChunk;
import fi.dy.masa.malilib.util.position.IntBoundingBox;
import fi.dy.masa.malilib.util.position.LayerRange;
import fi.dy.masa.malilib.interfaces.ICompletionListener;
import fi.dy.masa.litematica.config.Configs;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.litematica.scheduler.tasks.TaskPasteSchematicPerChunkCommand;
import fi.dy.masa.litematica.util.ReplaceBehavior;
import fi.dy.masa.litematica.world.ChunkSchematic;
```

- `Collection`, `Nullable`  -  the constructor's placement collection and the nullable completion listener.
- `BlockPos`, `Direction`, `Blocks`, `BlockState`, `ChunkAccess`, `LevelChunk`  -  paste positions, strip axis, the structure-void sentinel, and the schematic/client chunk views.
- `IntBoundingBox`, `LayerRange`  -  the chunk region passed to `generateStrips` and the construction-time layer range.
- `ICompletionListener`  -  the listener type that is epoch-guarded.
- `Configs`, `ReplaceBehavior`  -  `PASTE_IGNORE_BE_ENTIRELY` and the active replace mode consulted while building strips.
- `TaskPasteSchematicPerChunkCommand`, `ChunkSchematic`, `SchematicPlacement`  -  the Litematica superclass and the schematic-side types it pastes from.

---

## 3. Class Declaration

```java
final class LvcSparseCommandPasteTask extends TaskPasteSchematicPerChunkCommand implements LvcWorldTask
{
```

Package-private and `final`: only the `me.arnavpmr.lvc.task` package constructs it, and the class is a closed adaptation with no further extension point. `TaskPasteSchematicPerChunkCommand` supplies the scheduler integration, the per-chunk strip loop, the `mutablePos`/`replace` working state, and the overridable `pasteBlock`, `shouldSetBlock`, `generateStrips`, and `getBlockStripLength` hooks; this class overrides all four. `LvcWorldTask` is Gitmatica's empty marker interface, which `LvcTaskRegistry` uses to recognise tasks it may remove on world unload — implementing it keeps an in-flight command paste from surviving a level change.

---

## 4. Instance Fields

```java
private final LvcTaskEpoch taskEpoch;
```

| Field | Type | Description |
|-------|------|-------------|
| `taskEpoch` | `LvcTaskEpoch` | Immutable epoch snapshot taken by the field initializer at construction. Read by `shouldRemove()` and `setCompletionListener()`; never mutated, so the task always compares against the world it was created for. |

---

## 5. Constructor

```java
LvcSparseCommandPasteTask(Collection<SchematicPlacement> placements, LayerRange range, boolean changedBlocksOnly)
```

The constructor is a single `super(placements, range, changedBlocksOnly)` delegation; the epoch field initializer runs before that call, so the snapshot belongs to the world that existed when the caller created the task. No arguments are validated or copied: the parent keeps the collection and range, and the caller is expected to have produced a placement that is already registered with Litematica's placement manager. Configuration and schematic loading are the caller's responsibility; the constructor only wires the task for later scheduling.

---

## 6. `shouldRemove()`

```java
public boolean shouldRemove()
```

Called by Litematica's scheduler on every tick. It evaluates to `true` when either condition holds: the captured epoch is no longer current (`LvcTaskEpoch.isCurrent()` consults `LvcTaskRegistry.isCurrentWorldEpoch`), which means a world unload happened after construction; or `super.shouldRemove()` reports that the parent's work is finished. The epoch test is deliberately first and independent of the parent, so a task whose world vanished is removed even if the parent has not reported completion. Once removed, the scheduler no longer ticks the task, and the completion listener it was given is the guarded wrapper installed by `setCompletionListener()`, so a stop after the unload does not reach the caller's cleanup.

---

## 7. `setCompletionListener()`

```java
public void setCompletionListener(@Nullable ICompletionListener listener)
```

Overrides the parent setter to route the listener through `taskEpoch.guard(listener)`. The guard returns `null` for a `null` input; otherwise it returns a new `ICompletionListener` whose `onTaskCompleted` and `onTaskAborted` delegate only when `isCurrent()` is still true on the captured epoch. Because `LvcRemoteServerApplyTask`'s listener removes the temporary placement and restores the config scope, dropping the callbacks after an epoch change prevents cleanup from running against a world whose remote-apply state has already been discarded. The wrapping happens once, at registration time; later epoch changes are observed through the closure.

---

## 8. `pasteBlock()`

```java
protected void pasteBlock(BlockPos pos, LevelChunk schematicChunk, ChunkAccess clientChunk, boolean ignoreLimit)
```

The per-block hook used by the inherited paste paths. It reads `schematicChunk.getBlockState(pos)` and returns immediately when that state `is(Blocks.STRUCTURE_VOID)`; otherwise it calls `super.pasteBlock(pos, schematicChunk, clientChunk, ignoreLimit)` unchanged. The check is intentionally on the schematic chunk, not the client chunk: the question is whether the schematic wants a block at this position, and structure void means it does not. Returning early rather than substituting air is what keeps a skipped target untouched instead of clearing it.

---

## 9. `shouldSetBlock()`

```java
protected boolean shouldSetBlock(BlockState stateSchematic, BlockState stateClient)
```

The predicate the parent uses before scheduling a change. It returns `false` for `Blocks.STRUCTURE_VOID` and otherwise defers to `super.shouldSetBlock(stateSchematic, stateClient)`, preserving Litematica's normal replace behaviour for real blocks. Filtering here and in `pasteBlock` covers both the parent's decision predicate and its write path, so structure void is rejected before either one can act on it.

---

## 10. `generateStrips()`

```java
protected void generateStrips(int[][][] workArr, Direction stripDirection, IntBoundingBox box,
                              ChunkSchematic chunk, boolean ignoreBeFromFill)
```

This is the core override: it fills the chunk's strip array itself so structure void never becomes part of a run. The method caches `Configs.Generic.PASTE_IGNORE_BE_ENTIRELY`, the inherited `mutablePos`, and the inherited `replace` field, then derives `startX`/`startZ`/`endX`/`endZ` from the box with `& 0xF` and `worldMinY` from `chunk.getMinY()`. It iterates `y` over the full box and `z`/`x` over those local bounds, setting `mutablePos` (chunk-local coordinates) and reading the schematic state per cell:

- structure void — write `0` to `workArr[x][y - worldMinY][z]` and continue, so the run-building loop never consumes the cell;
- non-air state, or any state when `replace == ReplaceBehavior.ALL` — if the state has a block entity, `ignoreBeFromFill` writes `1` and continues (the cell becomes a one-block run) while `PASTE_IGNORE_BE_ENTIRELY` writes `0` and continues (the block entity is not pasted at all); otherwise it calls `getBlockStripLength(mutablePos, stripDirection, endX - x + 1, state, chunk)`, stores the length, and advances `x` by `length - 1`;
- air with a replace mode other than `ALL` — write `0`.

The array protocol is the one the inherited paste loop consumes: `0` marks a cell to skip, and a positive value is the run length starting at that cell, so `1` is a single block and `n > 1` a merged run. Because the structure-void cell is written as `0` here, it never enters the work array at all rather than being filtered later.

---

## 11. `getBlockStripLength()`

```java
protected int getBlockStripLength(BlockPos.MutableBlockPos pos, Direction direction, int maxLength,
                                  BlockState firstState, ChunkAccess chunk)
```

The run-length hook used by `generateStrips`. It starts at `length = 1` and loops while `length < maxLength`: move `pos` one block along `direction`, read `chunk.getBlockState(pos)`, and break when that state `is(Blocks.STRUCTURE_VOID)` or is not the same instance as `firstState` (`state != firstState`); otherwise increment `length`. The structure-void term is the behavioural addition over a plain equality scan — a void cell ends the run so the caller can mark it as a skip instead of extending a run across it. Reference inequality is used for the state comparison; block states are interned by the game, so identity equality is the intended state comparison. `pos` is left on the block that terminated the scan, so callers must reposition it before the next use.
