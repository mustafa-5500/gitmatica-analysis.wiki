# LvcServerClientSyncPlanTask — Software Detailed Design

> **API Documentation:** [LvcServerClientSyncPlanTask.md](./LvcServerClientSyncPlanTask.md)  
> **Source File:** [LvcServerClientSyncPlanTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcServerClientSyncPlanTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `init()`](#6-init)
- [7. `step()`](#7-step)
- [8. `result()`](#8-result)
- [9. `updateProgressHud()`](#9-updateprogresshud)


## Usage

This is the third leg of Gitmatica's three-way authoritative scan, and it only exists inside that pipeline. `LvcAuthoritativeScanSync.onClientStaleScanComplete` has just received `LvcClientServerStaleScanTask.Result`, whose `clientStates()` map holds the block-state strings the client currently shows at tracked positions of stale chunks; this task is constructed with that map and the server world, scheduled through `LvcTaskScheduling.scheduleForWorld(serverWorld, syncPlanTask)`, and therefore runs on the server thread a few positions per tick. Its `Result` flows into `LvcAuthoritativeScanSync.finishOrScheduleSync`, which finishes the operation when the set is empty or hands the positions to `LvcAuthoritativeClientSyncTask`. The task keeps the shared operation handle (`releaseLockOnSuccess = false`); the chain releases it when the final stage completes.

---

## 1. Overview

A three-way scan asks three questions in sequence: which chunks changed on the server relative to the commit (server scan), which of those chunks the client still renders stale (client-versus-server scan), and, finally, which exact blocks the client must be told about. This class answers the last question by comparing raw block-state strings, not chunks: for every position the client scan captured, it reads the current server state, formats it with `LvcMinecraftWorldReader.blockStateString`, and compares it to the captured client string. Matches are left alone; mismatches are accumulated as packed `BlockPos.asLong()` values and become the work list for the client-sync task.

Two constraints shape the implementation. The scan must be safe to run against a live server world, so only positions inside loaded chunks (`serverWorld.hasChunk` for the position's section coordinates) are compared; a position whose chunk is not loaded is skipped entirely rather than treated as a difference, which avoids sending sync work that could not be verified. The scan must also be resumable across ticks without duplicating work, so the candidate positions are flattened into a sorted `long[]` and consumed by a cursor, one position per `step()`; the sorted order makes progress monotonic and HUD numbers meaningful.

The nested `Result` record is the only output. It stores the mismatch set as a `LongOpenHashSet` and the number of candidates examined, and it copies the set both in its compact constructor and in its overridden accessor, so the long-lived set inside the task cannot be mutated by the consumer that schedules the follow-up client sync.

Nested types:

- `Result`  -  a package-private `record Result(LongOpenHashSet syncPositions, int checkedPositions)` with a compact constructor that defensively copies `syncPositions` and an overridden `syncPositions()` accessor that returns a new copy; `checkedPositions()` is the implicit accessor and reports `positions.length`, i.e. all candidates including skipped unloaded positions.

---

## Decomposition Diagram

Function-level call decomposition for `LvcServerClientSyncPlanTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcServerClientSyncPlanTask.java
skinparam packageStyle rectangle

rectangle "LvcServerClientSyncPlanTask.java" <<FileLevel>> as file_LvcServerClientSyncPlanTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcServerClientSyncPlanTask {
    component "LvcServerClientSyncPlanTask.java::<b>Result()</b>" <<FunctionLevel>> as m_1
    component "LvcServerClientSyncPlanTask.java::<b>init()</b>" <<FunctionLevel>> as m_2
    component "LvcServerClientSyncPlanTask.java::<b>result()</b>" <<FunctionLevel>> as m_3
    component "LvcServerClientSyncPlanTask.java::<b>step()</b>" <<FunctionLevel>> as m_4
    component "LvcServerClientSyncPlanTask.java::<b>syncPositions()</b>" <<FunctionLevel>> as m_5
    component "LvcServerClientSyncPlanTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "blockStateString()" as ext_5
cloud "clear()" as ext_6
cloud "debug()" as ext_1
cloud "getDisplayName()" as ext_7
cloud "handle()" as ext_2
cloud "info()" as ext_3
cloud "of()" as ext_4

m_1 <--> m_5
m_2 --> ext_1
m_2 --> ext_2
m_2 --> m_6
m_4 <--> m_1
m_4 --> ext_3
m_4 --> ext_2
m_4 <--> m_5
m_4 --> ext_4
m_4 --> ext_5
m_6 --> ext_6
m_6 --> ext_7
@enduml
```

PlantUML sources: [light theme](LvcServerClientSyncPlanTask_decomposition_light.puml) · [dark theme](LvcServerClientSyncPlanTask_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.nio.file.Path;
import java.util.Objects;
import javax.annotation.Nullable;
import it.unimi.dsi.fastutil.longs.Long2ObjectOpenHashMap;
import it.unimi.dsi.fastutil.longs.LongArrays;
import it.unimi.dsi.fastutil.longs.LongOpenHashSet;
import net.minecraft.core.BlockPos;
import net.minecraft.core.SectionPos;
import net.minecraft.server.level.ServerLevel;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.util.StringUtils;
```

- `Path`, `Objects`, `Nullable`  -  the repository path field, null checks, and the nullable completed result.
- `Long2ObjectOpenHashMap`, `LongArrays`, `LongOpenHashSet`  -  the fastutil map of packed positions to client states, the primitive sort for the work array, and the mismatch set.
- `BlockPos`, `SectionPos`, `ServerLevel`  -  packed-position decoding, chunk-loaded test, and the authoritative world.
- `LvcDiagnostics`  -  the debug start line and the info completion line.
- `LvcMinecraftWorldReader`  -  `blockStateString`, which produces the canonical string used on both sides of the comparison.
- `GuiBase`, `StringUtils`  -  HUD colour constants and the translated chunk-progress label.

---

## 3. Class Declaration

```java
final class LvcServerClientSyncPlanTask extends LvcChunkedTaskBase<LvcServerClientSyncPlanTask.Result>
{
```

`final` and package-private: the class is a single-purpose stage of one pipeline, constructible only from `me.arnavpmr.lvc.task`, and its result type is its own nested record. Extending `LvcChunkedTaskBase` gives it the per-tick `execute` loop with the default 25 ms budget and requires `step()`/`result()`; the generic parameter fixes the callbacks to `LvcTaskCallbacks<Result>`. It inherits the epoch-aware removal and one-shot callback delivery from `LvcTaskBase`, which matters because the scan can span many ticks and a world unload must drop it.

---

## 4. Instance Fields

```java
private final Path repositoryDirectory;
private final ServerLevel serverWorld;
private final String siteId;
private final Long2ObjectOpenHashMap<String> clientStates;
private final long[] positions;
private final LongOpenHashSet syncPositions;
private int nextPosition;
@Nullable private Result result;
```

| Field | Type | Description |
|-------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root, used only in the diagnostic messages emitted by `init()` and `step()`. |
| `serverWorld` | `ServerLevel` | Authoritative world read during `step()`; the task never writes to it. |
| `siteId` | `String` | Site identifier used only in diagnostics. |
| `clientStates` | `Long2ObjectOpenHashMap<String>` | Private copy of the client scan's packed-position to block-state-string map; read with `get` in `step()`, never modified. |
| `positions` | `long[]` | Sorted keys of `clientStates`; defines the deterministic work order and the progress total. |
| `syncPositions` | `LongOpenHashSet` | Accumulates mismatching packed positions; copied into `Result`. |
| `nextPosition` | `int` | Cursor into `positions`; also the HUD progress numerator. |
| `result` | `@Nullable Result` | Set once when the cursor is exhausted; `null` before that. |

---

## 5. Constructor

```java
LvcServerClientSyncPlanTask(LvcOperationHandle handle,
                            Path repositoryDirectory,
                            ServerLevel serverWorld,
                            String siteId,
                            Long2ObjectOpenHashMap<String> clientStates,
                            LvcTaskCallbacks<Result> callbacks,
                            boolean releaseLockOnSuccess)
```

The constructor first calls `super(handle, "LVC Plan Client Sync", callbacks, releaseLockOnSuccess)`, which applies the default `LvcChunkedTaskBase` budget of 25 ms and captures the epoch. It then null-checks and stores `repositoryDirectory`, `serverWorld`, and `siteId`, copies `clientStates` into a new `Long2ObjectOpenHashMap` (so the caller's map — which is itself a defensive copy from the stale-scan result — cannot be mutated underneath the task), and flattens the key set with `keySet().toLongArray()` followed by `LongArrays.quickSort`. Sorting is the only ordering step: it gives the task a stable cursor, deterministic diagnostics, and a HUD number that only increases.

---

## 6. `init()`

```java
public void init()
```

Called by the scheduler before the first tick. It emits one debug line containing the repository, site id, and `positions.length` (`"three-way scan exact sync compare initialized ..."`), then refreshes the HUD. The method performs no validation and builds no state: world type, dimension, and repository validity were the responsibility of the preceding scan stages, and the constructor already froze all inputs. Because it cannot throw, the only way this task fails later is through an exception inside `step()`, which `LvcChunkedTaskBase.execute` converts into `fail(Exception)`.

---

## 7. `step()`

```java
protected boolean step()
```

Processes a single candidate position per call, which keeps each tick window bounded by the 25 ms budget rather than by the number of positions:

1. If `nextPosition >= positions.length` there is nothing left; build `new Result(new LongOpenHashSet(syncPositions), positions.length)`, log the info line with `checkedPositions` and the size of the accessor's copied set, and return `true`.
2. Otherwise read `packedPos = positions[nextPosition]`, increment `nextPosition`, and decode it with `BlockPos.of(packedPos)`.
3. If `serverWorld.hasChunk(SectionPos.blockToSectionCoord(x), SectionPos.blockToSectionCoord(z))`, format the server state with `LvcMinecraftWorldReader.blockStateString(serverWorld.getBlockState(pos))` and compare it to `clientStates.get(packedPos)` with `Objects.equals`. If they differ, add `packedPos` to `syncPositions`.
4. Return `false`.

Two behaviours are worth noting. Positions in unloaded chunks are silently skipped and therefore never appear in `syncPositions`, while still counting toward `checkedPositions`; and the comparison is string equality, so any property difference (orientation, waterlogged, growth stage) counts as a needed sync, not just block type. The step is read-only on the server world.

---

## 8. `result()`

```java
protected Result result()
```

Returns `Objects.requireNonNull(this.result, "result")`. `LvcChunkedTaskBase.execute` invokes it only after `step()` returned `true`, so in normal operation the field is always set; calling it early is a programming error and surfaces as a `NullPointerException` rather than as an empty or partial plan. The returned record is immutable by construction and its set accessor copies again, so the consumer can iterate or retain it without affecting the task.

---

## 9. `updateProgressHud()`

```java
protected void updateProgressHud()
```

Rebuilds `infoHudLines` as two lines: the display name in `GuiBase.TXT_WHITE + GuiBase.TXT_BOLD` with `GuiBase.TXT_RST`, and `StringUtils.translate("gitmatica.gui.label.lvc_project.task_chunks", nextPosition, positions.length)`. Since `nextPosition` is incremented once per processed position, the counter also includes positions skipped because their server chunk was not loaded, matching `checkedPositions` semantics. The method is called from `init()` and by `execute` after each tick window; it reads no world state.
