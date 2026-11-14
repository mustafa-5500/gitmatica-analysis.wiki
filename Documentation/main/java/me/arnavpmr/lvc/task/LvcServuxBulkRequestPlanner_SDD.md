# LvcServuxBulkRequestPlanner — Software Detailed Design

> **API Documentation:** [LvcServuxBulkRequestPlanner.md](./LvcServuxBulkRequestPlanner.md)  
> **Source File:** [LvcServuxBulkRequestPlanner.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcServuxBulkRequestPlanner.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `create()`](#6-create)
- [7. `totalColumns()`](#7-totalcolumns)
- [8. `completedColumns()`](#8-completedcolumns)
- [9. `ensureAllReady()`](#9-ensureallready)
- [10. `ensureReadyForCurrentChunk()`](#10-ensurereadyforcurrentchunk)
- [11. `consumeCompletedColumns()`](#11-consumecompletedcolumns)
- [12. `requestMoreColumns()`](#12-requestmorecolumns)
- [13. `realColumnsFor()`](#13-realcolumnsfor)
- [14. `chunkMinY()`](#14-chunkminy)
- [15. `YRange` (record)](#15-yrange-record)
- [16. `merge()`](#16-merge)


## Usage

`LvcServuxBulkRequestPlanner` is built by the Servux-backed task steps — `LvcSemanticScanTask`, `LvcSemanticInitProjectTask`, `LvcSemanticCommitTask` and `LvcRemoteServerApplyTask` — immediately after they create their work plan and their reader, and it lives exactly as long as that task. Each task's `step()` calls the readiness predicate before touching the next chunk (or before the build phase), so requests trickle out over many ticks instead of being sent in one burst. Everything runs on the thread that drives the Litematica task scheduler and that owns `EntityDataManager`; the class has no locks, no async work, and no lifecycle beyond the task that holds it.

---

## 1. Overview

The class solves one concrete problem: a Servux bulk entity request is expensive and per-column, while a capture is per LVC chunk, and several LVC chunks (stacked vertically, or offset from the chunk grid) map onto the same real Minecraft column. The planner flattens the plan into a stable, de-duplicated `Map<ChunkPos, YRange>` plus an ordered list of columns, then meters requests against two caps so the server is never asked for more than thirty-two columns at a time and never more than eight new columns per task step. Collaborators are `LvcSiteWorkPlan` (input), `LvcServuxBulkEntityCache` (request registration and reply presence) and Litematica's `EntityDataManager` (request dispatch and completion signalling).

The invariants it protects are: a column is requested at most once per planner; its requested Y range covers every LVC chunk that touches that column; and a column only counts as ready after `EntityDataManager.hasCompletedChunk` says so — the planner never infers completion from cache contents. Waiters are pure so callers can poll them every step: the two `ensure*` methods only move state forward and return a boolean.

Nested types: `YRange` — private record holding the inclusive `minY`/`maxY` world span for one column, with a static `merge` used as the `Map.merge` remapping function.

---

## Decomposition Diagram

Function-level call decomposition for `LvcServuxBulkRequestPlanner.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcServuxBulkRequestPlanner.java
skinparam packageStyle rectangle

rectangle "LvcServuxBulkRequestPlanner.java" <<FileLevel>> as file_LvcServuxBulkRequestPlanner {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcServuxBulkRequestPlanner {
    component "LvcServuxBulkRequestPlanner.java::<b>LvcServuxBulkRequestPlanner()</b>" <<FunctionLevel>> as m_1
    component "LvcServuxBulkRequestPlanner.java::<b>YRange()</b>" <<FunctionLevel>> as m_2
    component "LvcServuxBulkRequestPlanner.java::<b>chunkMinY()</b>" <<FunctionLevel>> as m_3
    component "LvcServuxBulkRequestPlanner.java::<b>completedColumns()</b>" <<FunctionLevel>> as m_4
    component "LvcServuxBulkRequestPlanner.java::<b>consumeCompletedColumns()</b>" <<FunctionLevel>> as m_5
    component "LvcServuxBulkRequestPlanner.java::<b>create()</b>" <<FunctionLevel>> as m_6
    component "LvcServuxBulkRequestPlanner.java::<b>ensureAllReady()</b>" <<FunctionLevel>> as m_7
    component "LvcServuxBulkRequestPlanner.java::<b>ensureReadyForCurrentChunk()</b>" <<FunctionLevel>> as m_8
    component "LvcServuxBulkRequestPlanner.java::<b>merge()</b>" <<FunctionLevel>> as m_9
    component "LvcServuxBulkRequestPlanner.java::<b>realColumnsFor()</b>" <<FunctionLevel>> as m_10
    component "LvcServuxBulkRequestPlanner.java::<b>requestMoreColumns()</b>" <<FunctionLevel>> as m_11
    component "LvcServuxBulkRequestPlanner.java::<b>totalColumns()</b>" <<FunctionLevel>> as m_12
  }
}

cloud "beginRequest()" as ext_9
cloud "chunks()" as ext_2
cloud "contains()" as ext_8
cloud "currentChunkWork()" as ext_7
cloud "debug()" as ext_5
cloud "getInstance()" as ext_6
cloud "hasReply()" as ext_3
cloud "origin()" as ext_1
cloud "remove()" as ext_4

m_1 --> ext_1
m_1 --> ext_2
m_1 <--> m_3
m_1 <--> m_10
m_1 <--> m_9
m_1 <--> m_2
m_2 <--> m_9
m_2 <--> m_2
m_5 --> ext_3
m_5 --> ext_4
m_5 --> ext_5
m_5 <--> m_12
m_6 --> m_1
m_7 --> ext_6
m_7 --> m_5
m_7 --> m_11
m_7 <--> m_12
m_8 --> ext_7
m_8 --> ext_6
m_8 --> m_5
m_8 --> m_11
m_8 <--> m_10
m_8 --> ext_8
m_9 <--> m_2
m_11 --> ext_8
m_11 --> ext_9
m_11 --> ext_5
m_11 <--> m_12
@enduml
```

PlantUML sources: [light theme](LvcServuxBulkRequestPlanner_decomposition_light.puml) · [dark theme](LvcServuxBulkRequestPlanner_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import net.minecraft.core.SectionPos;
import net.minecraft.world.level.ChunkPos;
import fi.dy.masa.litematica.data.EntityDataManager;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.capture.LvcCaptureSession;
import me.arnavpmr.lvc.capture.LvcSiteWorkPlan;
import me.arnavpmr.lvc.capture.LvcServuxBulkEntityCache;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
```

- `java.util.ArrayList`, `java.util.LinkedHashMap`, `java.util.HashSet`  -  column-order list, the insertion-ordered per-column Y-range map, and the three column sets.
- `java.util.List`, `java.util.Map`, `java.util.Set`  -  the collection types used for the field declarations and the `realColumnsFor` return value.
- `java.util.Objects`  -  `requireNonNull` in `create` and in `requestMoreColumns`' range lookup.
- `net.minecraft.core.SectionPos`, `net.minecraft.world.level.ChunkPos`  -  converting block coordinates to real column coordinates and keying the maps by column.
- `fi.dy.masa.litematica.data.EntityDataManager`  -  the Litematica manager that dispatches Servux bulk requests and reports which columns finished.
- `me.arnavpmr.lvc.LvcDiagnostics`  -  per-step debug lines tagged with the operation handle.
- `me.arnavpmr.lvc.capture.LvcSiteWorkPlan`  -  the plan being flattened into columns; supplies `origin()` and `chunks()`.
- `me.arnavpmr.lvc.capture.LvcCaptureSession`  -  the session whose `currentChunkWork()` defines the chunk a readiness check waits for.
- `me.arnavpmr.lvc.capture.LvcServuxBulkEntityCache`  -  `beginRequest` clears and registers a column request; `hasReply` feeds the "completed without reply" diagnostic.
- `me.arnavpmr.lvc.model.LvcChunk`  -  `DEFAULT_SIZE`, the LVC chunk extent used for both block and Y arithmetic.
- `me.arnavpmr.lvc.model.LvcChunkCoordinate`, `me.arnavpmr.lvc.model.LvcIntPosition`  -  plan chunk coordinates and the site origin.

The class is package-private and depends only on the task package's siblings, Litematica and vanilla Minecraft; it deliberately does not touch the repository or Git.

---

## 3. Class Declaration

```java
final class LvcServuxBulkRequestPlanner
{
```

`final` and package-private: only the task classes in `me.arnavpmr.lvc.task` can construct or reach it, and the request policy cannot be extended or swapped. It implements no interface and has no superclass; the entire visible surface is the `create` factory, two `int` accessors and two readiness predicates.

---

## 4. Instance Fields

```java
private static final int MAX_IN_FLIGHT_COLUMNS;
private static final int MAX_REQUESTS_PER_STEP;
private final LvcIntPosition origin;
private final Map<ChunkPos, YRange> rangesByColumn;
private final List<ChunkPos> columnsInOrder;
private final Set<ChunkPos> completedColumns;
private final Set<ChunkPos> requestedColumns;
private final Set<ChunkPos> inFlightColumns;
private int nextRequestIndex;
```

| Field | Type | Description |
|-------|------|-------------|
| `MAX_IN_FLIGHT_COLUMNS` | `int` | Constant `32`; the ceiling on unanswered requests. |
| `MAX_REQUESTS_PER_STEP` | `int` | Constant `8`; the ceiling on new requests opened per `requestMoreColumns` call. |
| `origin` | `LvcIntPosition` | Site origin copied from the plan; never mutated, read by `realColumnsFor` and `chunkMinY`. |
| `rangesByColumn` | `Map<ChunkPos, YRange>` | `LinkedHashMap`, filled in the constructor and never structurally changed afterwards; its size is `totalColumns()`. |
| `columnsInOrder` | `List<ChunkPos>` | Append-only list in first-seen plan order; the request cursor indexes it. |
| `completedColumns` | `Set<ChunkPos>` | Grows monotonically as columns finish; never shrinks. |
| `requestedColumns` | `Set<ChunkPos>` | Grows monotonically; the duplicate-request guard. |
| `inFlightColumns` | `Set<ChunkPos>` | Grows in `requestMoreColumns` and shrinks in `consumeCompletedColumns`. |
| `nextRequestIndex` | `int` | Monotonic cursor; written only by `requestMoreColumns`. |

All mutable state is confined to the owning task's step calls; nothing is synchronized.

---

## 5. Constructor

```java
private LvcServuxBulkRequestPlanner(LvcSiteWorkPlan plan)
```

Initialization is a single deterministic pass with no side effects outside the object: `origin` is taken from the plan, then every `ChunkWork` of `plan.chunks()` is visited in plan order. For each chunk it computes the bottom world Y (`chunkMinY`) and the inclusive top (`minY + LvcChunk.DEFAULT_SIZE - 1`), then walks `realColumnsFor`; a column not yet in `rangesByColumn` is appended to `columnsInOrder` so first-seen order is preserved, and `Map.merge` with `YRange::merge` widens the stored span. The result is a fully populated but idle planner: no request has been registered with `LvcServuxBulkEntityCache` and none has been sent to `EntityDataManager`.

---

## 6. `create()`

```java
static LvcServuxBulkRequestPlanner create(LvcSiteWorkPlan plan)
```

Static factory sole entry point for the task classes. It guards the argument with `Objects.requireNonNull(plan, "plan")` and returns a fresh instance, so a null plan fails immediately at the call site rather than surfacing later as a missing Y range. Callers create exactly one planner per task and keep it in a `@Nullable` field that is null whenever the backend is not `SERVUX`.

---

## 7. `totalColumns()`

```java
int totalColumns()
```

Returns `rangesByColumn.size()`. Because the map is filled only by the constructor and never modified afterwards, the value is the fixed denominator of every progress line and of `ensureAllReady`'s comparison. Tasks pass it to their initialization diagnostics and to the `Servux columns: completed / total` HUD line.

---

## 8. `completedColumns()`

```java
int completedColumns()
```

Returns `completedColumns.size()`, which `consumeCompletedColumns` increments. The two readiness predicates use it directly: `ensureAllReady` compares it with `totalColumns()`, and both procedures log it alongside the in-flight count so a stuck phase can be diagnosed from the log alone.

---

## 9. `ensureAllReady()`

```java
boolean ensureAllReady(LvcOperationHandle handle, String phaseName)
```

The site-wide wait. It obtains `EntityDataManager.getInstance()` once, calls `consumeCompletedColumns` and then `requestMoreColumns` with the same handle and phase label, and returns `completedColumns.size() >= totalColumns()`. `LvcRemoteServerApplyTask` calls it while its phase is `REQUEST_SERVUX_DATA`; on `false` it returns `false` from `step()` so the scheduler runs it again next tick, and on `true` it switches to the build phase. The method itself cannot fail and never blocks.

---

## 10. `ensureReadyForCurrentChunk()`

```java
boolean ensureReadyForCurrentChunk(LvcCaptureSession session, LvcOperationHandle handle, String phaseName)
```

The per-chunk wait used by scan, init and commit. It first reads `session.currentChunkWork()`, which throws `IllegalStateException("LVC capture session is complete")` when the session has nothing left — callers guard with `isComplete()`. It then performs the same consume/request pair as `ensureAllReady` and finally walks `realColumnsFor(work.coordinate())`, returning `false` on the first column not in `completedColumns`. Note that it only requires the current chunk's columns, so later chunks may still be in flight, but the request pump always runs first, so a chunk deep in the plan is usually already requested by the time it is needed.

---

## 11. `consumeCompletedColumns()`

```java
private void consumeCompletedColumns(EntityDataManager entityDataManager, LvcOperationHandle handle, String phaseName)
```

Returns immediately when `inFlightColumns` is empty. Otherwise it snapshots the in-flight columns whose `entityDataManager.hasCompletedChunk(column)` returns `true` into a local list before mutating anything, then for each: counts it as "completed without reply" when `LvcServuxBulkEntityCache.hasReply(column)` is `false`, calls `entityDataManager.markCompletedChunkDirty(column)`, removes it from `inFlightColumns` and adds it to `completedColumns`. The `markCompletedChunkDirty` call is what makes Litematica drop its cached entity data for that column, so a later reader sees the fresh reply; the reply-less counter exists because completion can be signalled for a column whose Servux reply was dropped, in which case `LvcServuxWorldReader` falls back to the client cache. A single debug line at the end reports `completed`, `completedWithoutReply`, running `completedColumns/total` and `inFlight`.

---

## 12. `requestMoreColumns()`

```java
private void requestMoreColumns(EntityDataManager entityDataManager, LvcOperationHandle handle, String phaseName)
```

Pumps the request cursor under three limits: `inFlightColumns.size() < MAX_IN_FLIGHT_COLUMNS`, `requestedThisStep < MAX_REQUESTS_PER_STEP`, and `nextRequestIndex < columnsInOrder.size()`. The loop takes `columnsInOrder.get(nextRequestIndex++)` and `continue`s when the column is already requested or completed, so the per-step budget is never consumed by skips. For an accepted column it resolves the Y range with `Objects.requireNonNull(..., "Servux Y range missing for " + column)`, calls `LvcServuxBulkEntityCache.beginRequest(column, minY, maxY)` — which stores the range and clears any stale reply and block-entity data for that column — then calls `entityDataManager.requestServuxBulkEntityData(column, minY, maxY)`, and finally records the column in `requestedColumns` and `inFlightColumns`. The debug line reports the batch size and running totals; it is emitted only when at least one request was opened.

---

## 13. `realColumnsFor()`

```java
private List<ChunkPos> realColumnsFor(LvcChunkCoordinate coordinate)
```

Translates one LVC chunk into real columns. World minimum block coordinates are `origin.x() + coordinate.x() * LvcChunk.DEFAULT_SIZE` and the same for Z; the maximum is `min + DEFAULT_SIZE - 1`. Both extremes are converted with `SectionPos.blockToSectionCoord`, which floors to the containing column, and the cross product of the X and Z column indexes is emitted with X as the outer loop. The `ArrayList` is pre-sized with the computed column count, so the common single-column case allocates one list with one element. The method is called from the constructor and from every readiness check, and it allocates a fresh list each time rather than caching per-chunk results.

---

## 14. `chunkMinY()`

```java
private int chunkMinY(LvcChunkCoordinate coordinate)
```

Returns `origin.y() + coordinate.y() * LvcChunk.DEFAULT_SIZE`. It is the only place the vertical layout of an LVC chunk is encoded on the request side, and the constructor is its only caller; the arithmetic is plain `int` addition and multiplication with no overflow guard, which is safe because plan coordinates are small.

---

## 15. `YRange` (record)

```java
private record YRange(int minY, int maxY)
```

Nested value type holding the inclusive world-Y span requested for a column. It is private to the planner and exists so `Map.merge` can widen spans without an extra mutable holder; the components are inclusive on both ends, matching the range arguments of `EntityDataManager.requestServuxBulkEntityData` and of `LvcServuxBulkEntityCache.beginRequest`. The record declares no compact constructor and no validation: `maxY` is always `minY + DEFAULT_SIZE - 1` at creation, and `merge` can only make the interval larger.

---

## 16. `merge()`

```java
private static YRange merge(YRange first, YRange second)
```

Remapping function for `Map.merge`. It returns `new YRange(Math.min(first.minY, second.minY), Math.max(first.maxY, second.maxY))`, so a column shared by vertically adjacent LVC chunks is requested with the union of their spans rather than one request per chunk. Being a static method reference (`YRange::merge`), it has no access to planner state and is trivially testable by inspection.
