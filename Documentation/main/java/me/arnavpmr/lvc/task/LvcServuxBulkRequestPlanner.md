# LvcServuxBulkRequestPlanner

> **Software Detailed Documentation:** [LvcServuxBulkRequestPlanner_SDD.md](./LvcServuxBulkRequestPlanner_SDD.md)  
> **Source File:** [LvcServuxBulkRequestPlanner.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcServuxBulkRequestPlanner.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcServuxBulkRequestPlanner (Constructor)](#lvcservuxbulkrequestplanner-constructor)
- [create](#create)
- [totalColumns](#totalcolumns)
- [completedColumns](#completedcolumns)
- [ensureAllReady](#ensureallready)
- [ensureReadyForCurrentChunk](#ensurereadyforcurrentchunk)
- [consumeCompletedColumns](#consumecompletedcolumns)
- [requestMoreColumns](#requestmorecolumns)
- [realColumnsFor](#realcolumnsfor)
- [chunkMinY](#chunkminy)
- [YRange (record)](#yrange-record)
- [merge](#merge)
- [See Also](#see-also)


## Usage

`LvcServuxBulkRequestPlanner` spaces out the Litematica/Servux bulk entity-data requests that a Servux-backed capture needs. It flattens an `LvcSiteWorkPlan` into the distinct real Minecraft chunk columns the site touches, merges the world-Y span each column must deliver, then drip-feeds requests — at most eight per step with thirty-two outstanding — while a task repeatedly calls `ensureReadyForCurrentChunk` or `ensureAllReady` from its `step()` method. Tasks create it with `create(LvcSiteWorkPlan)` only when the resolved backend is `SERVUX`; the class is package-private, so every caller lives in `me.arnavpmr.lvc.task`. A planner is single-use, is not thread-safe, and must only be driven from the task step that owns the capture.

---

## Decomposition Diagram

Function-level call decomposition for `LvcServuxBulkRequestPlanner.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `MAX_IN_FLIGHT_COLUMNS` (`int`)  -  Hard cap of `32` columns that may have an unanswered Servux request at once.
- `MAX_REQUESTS_PER_STEP` (`int`)  -  Cap of `8` new requests opened by one `requestMoreColumns` call, so a single task step cannot flood the connection.
- `origin` (`LvcIntPosition`)  -  Site origin, i.e. the world position of project position `0,0,0`; used to turn LVC chunk coordinates into columns and world Y levels.
- `rangesByColumn` (`Map<ChunkPos, YRange>`)  -  `LinkedHashMap` keyed by real Minecraft column holding the merged Y span that column must answer for; its size is the total column count.
- `columnsInOrder` (`List<ChunkPos>`)  -  Columns in first-seen plan order, so requests are issued deterministically; `nextRequestIndex` walks this list.
- `completedColumns` (`Set<ChunkPos>`)  -  Columns `EntityDataManager` has reported complete; both readiness predicates read this set.
- `requestedColumns` (`Set<ChunkPos>`)  -  Every column ever requested, which stops a column from being requested twice when the cursor advances past an already-complete entry.
- `inFlightColumns` (`Set<ChunkPos>`)  -  Requested but not yet complete columns; compared against `MAX_IN_FLIGHT_COLUMNS`.
- `nextRequestIndex` (`int`)  -  Monotonic cursor into `columnsInOrder`; it never rewinds, so each list position is offered at most once.

---

## LvcServuxBulkRequestPlanner (Constructor)

### Signature
```java
private LvcServuxBulkRequestPlanner(LvcSiteWorkPlan plan)
```

### Description
Pre-computes the whole request table. It stores `plan.origin()`, then walks `plan.chunks()`; for each `LvcSiteWorkPlan.ChunkWork` it derives the chunk's bottom world Y from `coordinate.y()`, expands the chunk's block footprint into real columns with `realColumnsFor`, appends previously unseen columns to `columnsInOrder`, and merges the chunk's Y range into `rangesByColumn`. The constructor performs no I/O and issues no requests; every set is left empty and `nextRequestIndex` at zero.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `plan` | `LvcSiteWorkPlan` | Site plan whose `origin()` and `chunks()` are read once; the caller validates non-null in `create`. |

### Returns
`LvcServuxBulkRequestPlanner` instance.

---

## create

### Signature
```java
static LvcServuxBulkRequestPlanner create(LvcSiteWorkPlan plan)
```

### Description
The only construction path. It rejects a null plan with `NullPointerException("plan")` and otherwise delegates to the private constructor, which builds the full column/Y-range table eagerly.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `plan` | `LvcSiteWorkPlan` | Work plan for the site being captured; must be non-null and fully built. |

### Returns
A planner with every column known and no request issued.

---

## totalColumns

### Signature
```java
int totalColumns()
```

### Description
Returns the number of distinct real columns that must reply before a site-wide wait can finish, i.e. `rangesByColumn.size()`. It is the denominator used by the readiness check and by the progress lines logged by `consumeCompletedColumns` and `requestMoreColumns`.

### Parameters
None.

### Returns
`int` total column count.

---

## completedColumns

### Signature
```java
int completedColumns()
```

### Description
Returns how many columns have been harvested as complete. Long-lived phases print it against `totalColumns()` — `LvcRemoteServerApplyTask` shows `Servux columns: completed / total` on its progress HUD while it waits in `REQUEST_SERVUX_DATA`.

### Parameters
None.

### Returns
`int` completed column count.

---

## ensureAllReady

### Signature
```java
boolean ensureAllReady(LvcOperationHandle handle, String phaseName)
```

### Description
Site-wide wait used by remote apply. It first harvests columns that `EntityDataManager.hasCompletedChunk` now reports complete, then opens up to `MAX_REQUESTS_PER_STEP` new requests, and finally reports whether every column is complete. It is normally called once per task step and returns `false` while anything is still outstanding; the planner has no timeout of its own, so a reply that never arrives keeps the caller waiting.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Active operation handle, used only to tag the debug lines. |
| `phaseName` | `String` | Short phase label prefixed to the debug output, e.g. `"remote server apply"`. |

### Returns
`true` when `completedColumns() >= totalColumns()`, otherwise `false`.

---

## ensureReadyForCurrentChunk

### Signature
```java
boolean ensureReadyForCurrentChunk(LvcCaptureSession session, LvcOperationHandle handle, String phaseName)
```

### Description
Chunk-by-chunk wait used by semantic scan, init and commit. It refreshes completion and requests exactly like `ensureAllReady`, then returns `true` only if every real column overlapped by `session.currentChunkWork()` is in `completedColumns`. `currentChunkWork()` throws `IllegalStateException` once the session is complete, so callers must test `session.isComplete()` first.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `session` | `LvcCaptureSession` | Capture session whose next chunk is about to be captured; must not be complete. |
| `handle` | `LvcOperationHandle` | Active operation handle, used only to tag the debug lines. |
| `phaseName` | `String` | Short phase label prefixed to the debug output, e.g. `"semantic scan"`. |

### Returns
`true` when all columns of the current LVC chunk have replied.

---

## consumeCompletedColumns

### Signature
```java
private void consumeCompletedColumns(EntityDataManager entityDataManager, LvcOperationHandle handle, String phaseName)
```

### Description
Promotes finished columns. For each in-flight column that `EntityDataManager.hasCompletedChunk` reports complete it counts whether `LvcServuxBulkEntityCache.hasReply` also has data, calls `markCompletedChunkDirty` so Litematica refreshes its cached view, and moves the column from `inFlightColumns` to `completedColumns`. A single debug line reports the batch size, the number of completions without a reply, and the running progress; nothing is logged when no column completed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entityDataManager` | `EntityDataManager` | Litematica manager queried for per-column completion. |
| `handle` | `LvcOperationHandle` | Active operation handle, used only to tag the debug line. |
| `phaseName` | `String` | Short phase label prefixed to the debug line. |

### Returns
`void`

---

## requestMoreColumns

### Signature
```java
private void requestMoreColumns(EntityDataManager entityDataManager, LvcOperationHandle handle, String phaseName)
```

### Description
Opens new requests while `inFlightColumns` is below `MAX_IN_FLIGHT_COLUMNS`, fewer than `MAX_REQUESTS_PER_STEP` requests were opened in this call, and `nextRequestIndex` has not exhausted `columnsInOrder`. Already requested or completed columns are skipped. For an accepted column it registers the Y span with `LvcServuxBulkEntityCache.beginRequest` (which also drops any stale reply for that column) and then calls `EntityDataManager.requestServuxBulkEntityData` with the same range. A column missing from `rangesByColumn` fails with `NullPointerException("Servux Y range missing for " + column)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entityDataManager` | `EntityDataManager` | Litematica manager that sends the bulk entity-data request. |
| `handle` | `LvcOperationHandle` | Active operation handle, used only to tag the debug line. |
| `phaseName` | `String` | Short phase label prefixed to the debug line. |

### Returns
`void`

---

## realColumnsFor

### Signature
```java
private List<ChunkPos> realColumnsFor(LvcChunkCoordinate coordinate)
```

### Description
Maps one LVC chunk to the real Minecraft columns it covers. It expands the chunk's `LvcChunk.DEFAULT_SIZE` block footprint from `origin`, converts the min and max block coordinates with `SectionPos.blockToSectionCoord`, and emits every column in between, X-major then Z. Because a 16-block LVC chunk can straddle a column boundary when the origin is not chunk-aligned, the result holds one, two or four columns.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | LVC chunk coordinate from the site plan. |

### Returns
A new mutable `List<ChunkPos>` with at least one column.

---

## chunkMinY

### Signature
```java
private int chunkMinY(LvcChunkCoordinate coordinate)
```

### Description
Returns `origin.y() + coordinate.y() * LvcChunk.DEFAULT_SIZE`, the lowest world Y of the LVC chunk. The constructor adds `LvcChunk.DEFAULT_SIZE - 1` to obtain the inclusive top of the span.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | LVC chunk coordinate from the site plan. |

### Returns
`int` world Y of the chunk's bottom layer.

---

## YRange (record)

### Signature
```java
private record YRange(int minY, int maxY)
```

### Description
Inclusive world-Y span requested for one column. When several LVC chunks overlap the same column — typically stacked vertically — their spans are merged into one range so the column is requested exactly once. The record enforces no invariants of its own: the components are whatever `chunkMinY` and its `+ DEFAULT_SIZE - 1` produced, and `merge` only widens them.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `minY` | `int` | Inclusive bottom world Y of the request. |
| `maxY` | `int` | Inclusive top world Y of the request. |

### Returns
`YRange` instance.

---

## merge

### Signature
```java
private static YRange merge(YRange first, YRange second)
```

### Description
Combiner used as the remapping function of `Map.merge`. It keeps `Math.min` of the two `minY` values and `Math.max` of the two `maxY` values, returning a new record that covers both inputs.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `first` | `YRange` | Range already stored for the column. |
| `second` | `YRange` | Range contributed by the chunk being added. |

### Returns
A `YRange` spanning both inputs.

---

## See Also

- **Software Detailed Design:** [LvcServuxBulkRequestPlanner_SDD.md](./LvcServuxBulkRequestPlanner_SDD.md)
