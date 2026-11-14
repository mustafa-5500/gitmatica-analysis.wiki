# LvcAuthoritativeClientSyncTask

> **Software Detailed Documentation:** [LvcAuthoritativeClientSyncTask_SDD.md](./LvcAuthoritativeClientSyncTask_SDD.md)  
> **Source File:** [LvcAuthoritativeClientSyncTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcAuthoritativeClientSyncTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcAuthoritativeClientSyncTask (Constructor)](#lvcauthoritativeclientsynctask-constructor)
- [schedule (positions)](#schedule-positions)
- [schedule (positions, listener)](#schedule-positions-listener)
- [setCompletionListener](#setcompletionlistener)
- [execute](#execute)
- [shouldRemove](#shouldremove)
- [toArray](#toarray)
- [renderSections](#rendersections)
- [scheduleClientRenderRefresh](#scheduleclientrenderrefresh)
- [refreshClientRenderSections](#refreshclientrendersections)
- [executionDeadlineNanos](#executiondeadlinenanos)
- [compareBySection](#comparebysection)
- [sectionKey](#sectionkey)
- [sectionX](#sectionx)
- [sectionY](#sectiony)
- [sectionZ](#sectionz)
- [See Also](#see-also)


## Usage

`LvcAuthoritativeClientSyncTask` re-synchronises client-side block states after a restore, checkout preflight, or three-way scan has already made the authoritative `ServerLevel` correct but the client copy may still render stale blocks. Callers build a `LongOpenHashSet` of `BlockPos.asLong()` values and call one of the two static `schedule` factories; the task is queued on the server task scheduler with a one-tick interval and walks the positions under a bounded per-call deadline. The factories return whether a task was actually scheduled, and the overload that accepts an `ICompletionListener` lets the caller release its operation handle only after the sync finishes. Construction is package-private, so `schedule` is the only supported entry point.

---

## Decomposition Diagram

Function-level call decomposition for `LvcAuthoritativeClientSyncTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `MAX_SYNC_WORK_NANOS` (`long`)  -  Constant `10_000_000L`; hard cap of sync work per `execute` call (10 ms).
- `MAX_TOTAL_TICK_NANOS` (`long`)  -  Constant `50_000_000L`; total tick budget used to derive the remaining headroom (50 ms).
- `world` (`ServerLevel`)  -  Authoritative level whose current block states are re-sent; non-null.
- `positions` (`long[]`)  -  Unique packed block positions sorted by section `x`, then `z`, then `y`, then raw long value.
- `renderSections` (`long[]`)  -  Sorted, distinct packed section positions derived from `positions`; used for client render invalidation.
- `taskEpoch` (`LvcTaskEpoch`)  -  World epoch captured at construction; guards completion callbacks and the queued render refresh.
- `nextPosition` (`int`)  -  Index of the next position to process; only ever increases.

---

## LvcAuthoritativeClientSyncTask (Constructor)

### Signature
```java
LvcAuthoritativeClientSyncTask(ServerLevel world, LongOpenHashSet positions)
```

### Description
Package-private constructor used only by the `schedule` factories. It stores the world, converts the position set into a section-sorted `long[]` via `toArray`, derives the distinct sorted render sections via `renderSections`, and sets the inherited Litematica task name to `"LVC Sync Client State"`. The world epoch is captured by the `taskEpoch` field initializer, so it always reflects construction time.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `ServerLevel` | Authoritative server level that owns the positions; must not be null. |
| `positions` | `LongOpenHashSet` | Packed `BlockPos` values to re-send; consumed eagerly, so the caller may mutate its set afterwards. |

### Returns
`LvcAuthoritativeClientSyncTask` instance.

---

## schedule (positions)

### Signature
```java
public static void schedule(ServerLevel world, LongOpenHashSet positions)
```

### Description
Convenience overload for callers that need no completion notification; it delegates to `schedule(world, positions, null)` and therefore schedules nothing at all when the set is empty.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `ServerLevel` | Authoritative level to re-sync. |
| `positions` | `LongOpenHashSet` | Packed block positions; an empty set is a no-op. |

### Returns
`void`

---

## schedule (positions, listener)

### Signature
```java
public static boolean schedule(ServerLevel world, LongOpenHashSet positions, ICompletionListener completionListener)
```

### Description
Creates and schedules the task when `positions` is non-empty: it constructs the instance, installs the listener through the epoch-guarded `setCompletionListener`, registers it with `LvcTaskScheduling.scheduleForWorld`, and logs a debug line with the dimension and position count. An empty set schedules nothing and returns `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `ServerLevel` | Authoritative level to re-sync; also selects the server task scheduler. |
| `positions` | `LongOpenHashSet` | Packed block positions to re-send; may be empty. |
| `completionListener` | `ICompletionListener` | Litematica listener notified on completion/abort, or `null`; delivery is suppressed once the world epoch changes. |

### Returns
`boolean`  -  `true` when a task was scheduled, `false` when `positions` was empty.

---

## setCompletionListener

### Signature
```java
public void setCompletionListener(@Nullable ICompletionListener listener)
```

### Description
Overrides the Litematica setter to wrap the listener in `taskEpoch.guard(listener)`, so `onTaskCompleted`/`onTaskAborted` are dropped once the world unloads and the epoch advances. A `null` listener stays `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `listener` | `ICompletionListener` | Listener to guard, or `null` for none. |

### Returns
`void`

---

## execute

### Signature
```java
public boolean execute(ProfilerFiller profiler)
```

### Description
Processes positions until `executionDeadlineNanos()` is reached. Each position is decoded with `BlockPos.of`; if its chunk is loaded (`world.hasChunk` on the section coordinates) the block update is re-sent through `LvcSemanticWorldApplier.syncRestoredBlock`, otherwise the position is skipped but still consumed. The deadline only stops the loop on a section boundary, so a section's positions stay together; positions are never processed twice because `nextPosition` only moves forward. When the array is exhausted it sets `finished`, queues the client render refresh, logs completion, and returns `true`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `profiler` | `ProfilerFiller` | Litematica's tick profiler; passed through but not used by this task. |

### Returns
`boolean`  -  `true` when all positions have been processed, which makes Litematica remove the task.

---

## shouldRemove

### Signature
```java
public boolean shouldRemove()
```

### Description
Removes the task when the world epoch is no longer current, when the position array has been exhausted, or when the Litematica base class reports another removal condition. The epoch check prevents a task from a previous world from staying in the scheduler.

### Parameters
None.

### Returns
`boolean`  -  `true` when the task should be dropped by the scheduler.

---

## toArray

### Signature
```java
private static long[] toArray(LongOpenHashSet positions)
```

### Description
Copies the set into a `long[]` using a `LongIterator`, then sorts it with `LongArrays.quickSort(values, LvcAuthoritativeClientSyncTask::compareBySection)` so positions of the same section are contiguous in `x`, `z`, `y` order.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `positions` | `LongOpenHashSet` | Packed positions to copy and sort; not modified. |

### Returns
`long[]`  -  new sorted array, possibly empty.

---

## renderSections

### Signature
```java
private static long[] renderSections(long[] positions)
```

### Description
Collects the `sectionKey` of every position into a `LongOpenHashSet`, copies that set into an array, and sorts it ascending. The result is the exact set of client sections that must be invalidated once the sync completes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `positions` | `long[]` | Section-sorted packed positions produced by `toArray`. |

### Returns
`long[]`  -  sorted distinct section keys, possibly empty.

---

## scheduleClientRenderRefresh

### Signature
```java
private void scheduleClientRenderRefresh()
```

### Description
Queues render invalidation on the client thread. It returns immediately when `renderSections` is empty; otherwise it captures the dimension and a clone of the section array, then calls `Minecraft.getInstance().execute(...)`, whose lambda re-checks `taskEpoch.isCurrent()` before invoking `refreshClientRenderSections`. A debug line records the dimension and section count at queue time.

### Parameters
None.

### Returns
`void`

---

## refreshClientRenderSections

### Signature
```java
private static void refreshClientRenderSections(Minecraft minecraft, ResourceKey<Level> dimension, long[] sections)
```

### Description
Runs on the client thread. It skips with a debug log when `minecraft.level` is null or belongs to a different dimension; otherwise it calls `ClientLevel.setSectionDirtyWithNeighbors` for every section so the client rebuilds those chunk meshes, and logs the completed refresh with mode `'section_dirty_with_neighbors'`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `minecraft` | `Minecraft` | Client instance whose `level` is invalidated. |
| `dimension` | `ResourceKey<Level>` | Dimension the sections belong to; the refresh is skipped if the client level differs. |
| `sections` | `long[]` | Packed section positions to mark dirty, including neighbors. |

### Returns
`void`

---

## executionDeadlineNanos

### Signature
```java
private long executionDeadlineNanos()
```

### Description
Computes `now + min(MAX_SYNC_WORK_NANOS, max(0, MAX_TOTAL_TICK_NANOS - vanillaTickTime))`, where `vanillaTickTime` is the entry at `getTickTimesNanos()[getTickCount() % 100]`. A server already spending most of its tick therefore gets little or no sync work, while an idle server gets the full 10 ms cap.

### Parameters
None.

### Returns
`long`  -  absolute `Util.getNanos()` deadline for this `execute` call.

---

## compareBySection

### Signature
```java
private static int compareBySection(long left, long right)
```

### Description
Orders packed positions by section `x`, then section `z`, then section `y`, and finally by the raw packed value. The section-first ordering is what allows `execute` to stop only between sections.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `left` | `long` | First packed position. |
| `right` | `long` | Second packed position. |

### Returns
`int`  -  negative, zero, or positive per `Comparator` convention.

---

## sectionKey

### Signature
```java
private static long sectionKey(long packedPos)
```

### Description
Returns `SectionPos.asLong` of the position's section coordinates, giving the packed key used to deduplicate and sort render sections.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `packedPos` | `long` | Packed block position. |

### Returns
`long`  -  packed section position containing the block.

---

## sectionX

### Signature
```java
private static int sectionX(long packedPos)
```

### Description
Decodes the block `x` coordinate from the packed position and converts it to a section coordinate with `SectionPos.blockToSectionCoord`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `packedPos` | `long` | Packed block position. |

### Returns
`int`  -  section `x` coordinate.

---

## sectionY

### Signature
```java
private static int sectionY(long packedPos)
```

### Description
Decodes the block `y` coordinate from the packed position and converts it to a section coordinate with `SectionPos.blockToSectionCoord`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `packedPos` | `long` | Packed block position. |

### Returns
`int`  -  section `y` coordinate.

---

## sectionZ

### Signature
```java
private static int sectionZ(long packedPos)
```

### Description
Decodes the block `z` coordinate from the packed position and converts it to a section coordinate with `SectionPos.blockToSectionCoord`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `packedPos` | `long` | Packed block position. |

### Returns
`int`  -  section `z` coordinate.

---

## See Also

- **Software Detailed Design:** [LvcAuthoritativeClientSyncTask_SDD.md](./LvcAuthoritativeClientSyncTask_SDD.md)
