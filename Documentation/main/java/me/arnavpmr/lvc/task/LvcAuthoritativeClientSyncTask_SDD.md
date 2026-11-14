# LvcAuthoritativeClientSyncTask — Software Detailed Design

> **API Documentation:** [LvcAuthoritativeClientSyncTask.md](./LvcAuthoritativeClientSyncTask.md)  
> **Source File:** [LvcAuthoritativeClientSyncTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcAuthoritativeClientSyncTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `schedule()` (positions)](#6-schedule-positions)
- [7. `schedule()` (positions, listener)](#7-schedule-positions-listener)
- [8. `setCompletionListener()`](#8-setcompletionlistener)
- [9. `execute()`](#9-execute)
- [10. `shouldRemove()`](#10-shouldremove)
- [11. `toArray()`](#11-toarray)
- [12. `renderSections()`](#12-rendersections)
- [13. `scheduleClientRenderRefresh()`](#13-scheduleclientrenderrefresh)
- [14. `refreshClientRenderSections()`](#14-refreshclientrendersections)
- [15. `executionDeadlineNanos()`](#15-executiondeadlinenanos)
- [16. `compareBySection()`](#16-comparebysection)
- [17. `sectionKey()`](#17-sectionkey)
- [18. `sectionX()`](#18-sectionx)
- [19. `sectionY()`](#19-sectiony)
- [20. `sectionZ()`](#20-sectionz)


## Usage

Callers in `LvcSemanticCheckoutTask`, `LvcSemanticRestoreEngine`, `LvcAuthoritativeScanSync`, and `LvcSemanticProjectOperations` schedule this task after they have corrected the authoritative server world, handing it the exact block positions whose client state may be stale. The task lives in Litematica's `TaskScheduler` as a one-tick-interval server task and is therefore executed on the server thread; its render work is the only part that hops to the client thread via `Minecraft.execute`. Its lifetime is normally a few ticks, but a large position set is deliberately spread across ticks by the deadline logic. It owns no `LvcOperationHandle` and does not register callbacks, so a caller that needs to know when syncing finished must pass an `ICompletionListener`; the epoch guard inside `setCompletionListener` keeps that listener from firing after the world unloads.

---

## 1. Overview

`LvcAuthoritativeClientSyncTask` exists because a server-side restore or preflight repair can leave the authoritative `ServerLevel` correct while the connected client still displays the old blocks: the server changed the state but never sent an update, or the update was lost. The task walks a deduplicated set of packed block positions, and for each position whose chunk is loaded it calls `LvcSemanticWorldApplier.syncRestoredBlock`, which re-broadcasts the current state with `world.sendBlockUpdated(pos, state, state, RESTORE_BLOCK_FLAGS)`. Once all positions are processed, it marks every affected client section dirty so the client rebuilds its chunk meshes.

The design is shaped by three constraints. First, the work must be bounded: `executionDeadlineNanos` derives a deadline from the last 100 tick durations, capping the task at 10 ms and at whatever remains of a 50 ms tick budget. Second, positions are sorted by section so the deadline check can be deferred to section boundaries, letting one section finish in the same call that runs out of time. Third, the task outlives a single tick and may be abandoned by a world unload, so a `LvcTaskEpoch` snapshot guards both the completion listener and the queued render refresh; `shouldRemove` also drops the task as soon as the epoch changes.

Unlike `LvcTaskBase` subclasses, this task extends Litematica's `TaskBase` directly because it needs no operation handle, no callbacks record, and no InfoHud renderer. It still implements the package-private `LvcWorldTask` marker so `LvcTaskRegistry.abortActiveOperationForWorldUnload()` removes it from both schedulers during a world unload. `positions` is copied and sorted once in the constructor, so `execute` never allocates per-position collections and never revisits a position.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcAuthoritativeClientSyncTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcAuthoritativeClientSyncTask.java
skinparam packageStyle rectangle

rectangle "LvcAuthoritativeClientSyncTask.java" <<FileLevel>> as file_LvcAuthoritativeClientSyncTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcAuthoritativeClientSyncTask {
    component "LvcAuthoritativeClientSyncTask.java::<b>compareBySection()</b>" <<FunctionLevel>> as m_1
    component "LvcAuthoritativeClientSyncTask.java::<b>execute()</b>" <<FunctionLevel>> as m_2
    component "LvcAuthoritativeClientSyncTask.java::<b>executionDeadlineNanos()</b>" <<FunctionLevel>> as m_3
    component "LvcAuthoritativeClientSyncTask.java::<b>refreshClientRenderSections()</b>" <<FunctionLevel>> as m_4
    component "LvcAuthoritativeClientSyncTask.java::<b>renderSections()</b>" <<FunctionLevel>> as m_5
    component "LvcAuthoritativeClientSyncTask.java::<b>schedule()</b>" <<FunctionLevel>> as m_6
    component "LvcAuthoritativeClientSyncTask.java::<b>scheduleClientRenderRefresh()</b>" <<FunctionLevel>> as m_7
    component "LvcAuthoritativeClientSyncTask.java::<b>sectionKey()</b>" <<FunctionLevel>> as m_8
    component "LvcAuthoritativeClientSyncTask.java::<b>sectionX()</b>" <<FunctionLevel>> as m_9
    component "LvcAuthoritativeClientSyncTask.java::<b>sectionY()</b>" <<FunctionLevel>> as m_10
    component "LvcAuthoritativeClientSyncTask.java::<b>sectionZ()</b>" <<FunctionLevel>> as m_11
    component "LvcAuthoritativeClientSyncTask.java::<b>setCompletionListener()</b>" <<FunctionLevel>> as m_12
    component "LvcAuthoritativeClientSyncTask.java::<b>shouldRemove()</b>" <<FunctionLevel>> as m_13
    component "LvcAuthoritativeClientSyncTask.java::<b>toArray()</b>" <<FunctionLevel>> as m_14
  }
}

cloud "compare()" as ext_1
cloud "debug()" as ext_4
cloud "getInstance()" as ext_7
cloud "guard()" as ext_9
cloud "hasNext()" as ext_5
cloud "isCurrent()" as ext_8
cloud "of()" as ext_2
cloud "scheduleForWorld()" as ext_6
cloud "syncRestoredBlock()" as ext_3

m_1 --> ext_1
m_1 <--> m_9
m_1 <--> m_11
m_1 <--> m_10
m_2 <--> m_3
m_2 --> ext_2
m_2 --> ext_3
m_2 <--> m_8
m_2 --> m_7
m_2 --> ext_4
m_4 --> ext_4
m_5 <--> m_8
m_5 --> ext_5
m_6 --> m_12
m_6 --> ext_6
m_6 --> ext_4
m_7 --> ext_7
m_7 <--> m_2
m_7 --> ext_8
m_7 --> m_4
m_7 --> ext_4
m_8 <--> m_9
m_8 <--> m_10
m_8 <--> m_11
m_12 --> m_12
m_12 --> ext_9
m_13 --> ext_8
m_13 <--> m_13
m_14 --> ext_5
@enduml
```

PlantUML sources: [light theme](LvcAuthoritativeClientSyncTask_decomposition_light.puml) · [dark theme](LvcAuthoritativeClientSyncTask_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import it.unimi.dsi.fastutil.longs.LongIterator;
import it.unimi.dsi.fastutil.longs.LongOpenHashSet;
import it.unimi.dsi.fastutil.longs.LongArrays;
import javax.annotation.Nullable;
import net.minecraft.client.Minecraft;
import net.minecraft.client.multiplayer.ClientLevel;
import net.minecraft.core.BlockPos;
import net.minecraft.core.SectionPos;
import net.minecraft.resources.ResourceKey;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.util.Util;
import net.minecraft.util.profiling.ProfilerFiller;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.semantic.LvcSemanticWorldApplier;

import fi.dy.masa.litematica.scheduler.tasks.TaskBase;
import fi.dy.masa.malilib.interfaces.ICompletionListener;
```

- fastutil (`LongIterator`, `LongOpenHashSet`, `LongArrays`)  -  packed-position input set, duplicate removal for sections, and sorting.
- Minecraft world types (`BlockPos`, `SectionPos`, `ServerLevel`, `Level`, `ResourceKey`)  -  decoding packed positions, section math, and dimension identity.
- Minecraft client types (`Minecraft`, `ClientLevel`)  -  client-thread render invalidation after the sync completes.
- Timing (`Util`, `ProfilerFiller`)  -  nanosecond clocks and the Litematica task signature.
- Gitmatica (`LvcDiagnostics`, `LvcSemanticWorldApplier`)  -  debug logging and the block re-broadcast primitive.
- Litematica/Malilib (`TaskBase`, `ICompletionListener`)  -  scheduler integration and completion notification.
- `javax.annotation.Nullable`  -  documents that the completion listener may be absent.

---

## 3. Class Declaration

```java
public final class LvcAuthoritativeClientSyncTask extends TaskBase implements LvcWorldTask
{
```

`final` because the traversal logic is fixed. Extending Litematica's `TaskBase` provides `name`, `finished`, the completion-listener plumbing, and a default `shouldRemove`; the class adds `LvcWorldTask` (an empty package-private marker) so world-unload cleanup can identify and remove it from `TaskScheduler.getInstanceClient()` and `TaskScheduler.getInstanceServer()`. It deliberately does not extend `LvcTaskBase`, because it has no `LvcOperationHandle` and reports completion only through the optional listener.

---

## 4. Instance Fields

```java
private static final long MAX_SYNC_WORK_NANOS;
private static final long MAX_TOTAL_TICK_NANOS;
private final ServerLevel world;
private final long[] positions;
private final long[] renderSections;
private final LvcTaskEpoch taskEpoch;
private int nextPosition;
```

| Field | Type | Description |
|-------|------|-------------|
| `MAX_SYNC_WORK_NANOS` | `long` | `10_000_000L`; per-call cap on sync time. |
| `MAX_TOTAL_TICK_NANOS` | `long` | `50_000_000L`; tick budget the deadline logic subtracts measured tick time from. |
| `world` | `ServerLevel` | Authoritative level; used for chunk-loaded checks, block updates, and tick-time sampling. |
| `positions` | `long[]` | Section-sorted copy of the caller's set; never modified after construction. |
| `renderSections` | `long[]` | Distinct sorted section keys derived from `positions`; never modified. |
| `taskEpoch` | `LvcTaskEpoch` | Epoch captured at construction, compared on completion and before the queued render refresh. |
| `nextPosition` | `int` | Cursor into `positions`; incremented exactly once per processed position. |

---

## 5. Constructor

```java
LvcAuthoritativeClientSyncTask(ServerLevel world, LongOpenHashSet positions)
```

The constructor is package-private so the only creation path is the static `schedule` factory, which guarantees the listener is installed through the epoch guard. It stores the world, eagerly converts the caller's set with `toArray` (which also sorts it), and derives `renderSections` from the sorted positions. The inherited `name` is set to `"LVC Sync Client State"`, which is what Litematica displays in its task list. `taskEpoch` is initialized by its field initializer rather than in the constructor body, so the captured epoch cannot be separated from object construction.

---

## 6. `schedule()` (positions)

```java
public static void schedule(ServerLevel world, LongOpenHashSet positions)
```

Delegates to the three-argument overload with a `null` completion listener. It exists so restore and checkout code that only wants a best-effort client refresh does not have to mention Litematica's listener type. Because the delegate returns immediately for an empty set, this overload silently does nothing when there is nothing to sync.

---

## 7. `schedule()` (positions, listener)

```java
public static boolean schedule(ServerLevel world, LongOpenHashSet positions, ICompletionListener completionListener)
```

The single functional factory. When `positions` is empty it returns `false` without creating a task, which callers use as the signal that no client sync was needed. Otherwise it constructs the task, calls `setCompletionListener` (which wraps the listener in the epoch guard), schedules it with `LvcTaskScheduling.scheduleForWorld(world, task)`, logs a debug line containing the dimension id and position count, and returns `true`. `scheduleForWorld` selects `TaskScheduler.getInstanceServer()` for a `ServerLevel` and schedules the task with an interval of one tick, so it is re-executed every tick until `shouldRemove` reports `true`.

---

## 8. `setCompletionListener()`

```java
public void setCompletionListener(@Nullable ICompletionListener listener)
```

Overrides Litematica's setter and passes `taskEpoch.guard(listener)` to the superclass instead of the raw listener. The guard returns `null` for a `null` listener and otherwise returns a wrapper whose `onTaskCompleted` and `onTaskAborted` only forward when `isCurrent()` still holds. This prevents a caller's handle from being released or its callbacks from running after a world unload replaced the epoch, which is exactly when Litematica aborts tasks.

---

## 9. `execute()`

```java
public boolean execute(ProfilerFiller profiler)
```

The tick body. It first computes the deadline; if the deadline has already passed it returns `false` without doing anything, leaving the task alive for the next tick. Otherwise it enters a loop that reads `positions[nextPosition]`, decodes it with `BlockPos.of`, and — only when `world.hasChunk` reports the chunk loaded for the block's section coordinates — calls `LvcSemanticWorldApplier.syncRestoredBlock(this.world, pos)`. The position is consumed regardless of the chunk check, so unloaded positions are skipped rather than retried.

After incrementing `nextPosition` it breaks when the array is exhausted. On the first iteration it initialises `currentSection` from the starting position; afterwards it breaks when the deadline has passed and the next position belongs to a different section, then updates `currentSection`. This means the loop always finishes the section it is currently in, even past the deadline, and never splits a section arbitrarily. Once the loop exits, `finished` is set from the cursor, and on completion it calls `scheduleClientRenderRefresh()` and logs a debug summary. The return value is `finished`, which makes Litematica drop the task.

---

## 10. `shouldRemove()`

```java
public boolean shouldRemove()
```

Returns `true` when the captured epoch is no longer current, when `finished` is set, or when the Litematica superclass reports its own removal condition. The epoch clause is the safety net for a world unload: even if the scheduler fails to abort the task, it will be removed on the next tick and its callback will be suppressed.

---

## 11. `toArray()`

```java
private static long[] toArray(LongOpenHashSet positions)
```

Allocates a `long[positions.size()]`, drains the set through a `LongIterator` without boxing, and sorts the array with `LongArrays.quickSort(values, LvcAuthoritativeClientSyncTask::compareBySection)`. Sorting in the constructor (rather than per tick) is what makes the section-boundary deadline check in `execute` possible. An empty set yields an empty array.

---

## 12. `renderSections()`

```java
private static long[] renderSections(long[] positions)
```

Builds a `LongOpenHashSet` of `sectionKey(...)` for every position, drains it into an array, and sorts it with the natural `quickSort`. The set deduplicates sections, so a site spanning many blocks per section produces one invalidation entry per section instead of one per block. The returned array is stored as-is and never mutated; `scheduleClientRenderRefresh` clones it before handing it to another thread.

---

## 13. `scheduleClientRenderRefresh()`

```java
private void scheduleClientRenderRefresh()
```

Does nothing when `renderSections` is empty, so a sync with no positions still completes quietly. Otherwise it captures the dimension and clones the section array, obtains `Minecraft.getInstance()`, and submits a lambda with `minecraft.execute`. The lambda re-checks `taskEpoch.isCurrent()` before calling `refreshClientRenderSections`, so a queued refresh from a previous world is dropped instead of touching the wrong level. A debug line is logged at queue time (not at execution time), recording the dimension and number of sections.

---

## 14. `refreshClientRenderSections()`

```java
private static void refreshClientRenderSections(Minecraft minecraft, ResourceKey<Level> dimension, long[] sections)
```

Runs on the client thread. It reads `minecraft.level`; when the level is `null` or its dimension does not equal the captured dimension, it logs a debug line explaining that the refresh was skipped and returns. Otherwise it iterates the section array and calls `clientLevel.setSectionDirtyWithNeighbors(SectionPos.x(section), SectionPos.y(section), SectionPos.z(section))` for each, which marks the section and its neighbouring sections dirty so block faces on section borders also rebuild. A final debug line records the section count and the mode `'section_dirty_with_neighbors'`.

---

## 15. `executionDeadlineNanos()`

```java
private long executionDeadlineNanos()
```

Implements the adaptive budget. It reads `now` from `Util.getNanos()` and the tick duration stored at slot `world.getServer().getTickCount() % 100` of the server's 100-entry tick-time history (`getTickTimesNanos()`), computes `tickHeadroom = max(0, MAX_TOTAL_TICK_NANOS - vanillaTickTime)`, and returns `now + min(MAX_SYNC_WORK_NANOS, tickHeadroom)`. If the server is already at or over the 50 ms budget the headroom is zero and `execute` performs no sync work this tick; an idle server allows the full 10 ms. The result is an absolute timestamp, not a duration.

---

## 16. `compareBySection()`

```java
private static int compareBySection(long left, long right)
```

Compares section `x`, then section `z`, then section `y`, and finally the raw packed value so the ordering is total and deterministic. Section coordinates are computed by `sectionX`/`sectionY`/`sectionZ` from packed block positions. Grouping by `x` then `z` then `y` matches the horizontal-first traversal that is cheapest for client chunk updates.

---

## 17. `sectionKey()`

```java
private static long sectionKey(long packedPos)
```

Returns `SectionPos.asLong(sectionX(packedPos), sectionY(packedPos), sectionZ(packedPos))`, the packed section coordinate used to deduplicate and sort `renderSections`. It is also the value compared in `execute` to decide whether the deadline lands on a section boundary.

---

## 18. `sectionX()`

```java
private static int sectionX(long packedPos)
```

Extracts the block `x` with `BlockPos.getX` and converts it with `SectionPos.blockToSectionCoord`, which floors negative coordinates.

---

## 19. `sectionY()`

```java
private static int sectionY(long packedPos)
```

Extracts the block `y` with `BlockPos.getY` and converts it with `SectionPos.blockToSectionCoord`; used only for ordering and for the render invalidation coordinates.

---

## 20. `sectionZ()`

```java
private static int sectionZ(long packedPos)
```

Extracts the block `z` with `BlockPos.getZ` and converts it with `SectionPos.blockToSectionCoord`; used for ordering, section keys, and render invalidation.
