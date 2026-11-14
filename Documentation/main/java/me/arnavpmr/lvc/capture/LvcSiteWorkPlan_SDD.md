# LvcSiteWorkPlan — Software Detailed Design

> **API Documentation:** [LvcSiteWorkPlan.md](./LvcSiteWorkPlan.md)  
> **Source File:** [LvcSiteWorkPlan.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcSiteWorkPlan.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `create()`](#6-create)
- [7. `site()`](#7-site)
- [8. `placement()`](#8-placement)
- [9. `origin()`](#9-origin)
- [10. `chunks()`](#10-chunks)
- [11. `chunkCount()`](#11-chunkcount)
- [12. `blockCount()`](#12-blockcount)
- [13. `ChunkWork` (record)](#13-chunkwork-record)
- [14. `ChunkWork()` (constructor)](#14-chunkwork-constructor)


## Usage

A plan is built once at the start of a capture-style operation  -  `LvcSemanticInitProjectTask`, `LvcSemanticScanTask`, `LvcSemanticCommitTask`, `LvcSemanticDiscardTask`, `LvcRemoteServerApplyTask`, and `LvcClientServerStaleScanTask` all call `create` on their worker before touching the world  -  and is then read by `LvcCaptureSession` or walked directly one chunk per step. The plan is immutable, so it can be handed between the task thread, the client thread, and the server thread without copying; only the masks inside `ChunkWork` are mutable, and every consumer treats them as read-only. Construction is cheap relative to capture: it reads the manifest regions and allocates one `BitSet` per touched chunk, so a plan is meant to live for one operation, not to be cached across edits.

---

## 1. Overview

`LvcSiteWorkPlan` is the operation-scoped snapshot that turns a site's manifest geometry into an ordered list of chunk work items. Tasks need three things before they can read the world: the origin that maps project coordinates to world coordinates, the set of chunk coordinates to visit, and the exact set of block positions tracked inside each chunk. The plan computes and stores all three so that capture, scan, staleness, and apply paths cannot disagree about the footprint, and so that a task can report `chunkCount()`/`blockCount()` progress before it starts.

Key collaborators are `LvcCapturePlanner` (produces the coordinate-to-mask map), `LvcManifest.Site` and `LvcSitePlacement` (the immutable inputs), `LvcIntPosition` (origin conversion), and `LvcCaptureSession` (the main consumer, which iterates `chunks()` sequentially). The invariants are:

- **Snapshot semantics**  -  the chunk list is copied and each mask cloned, so mutating the caller's collections or the planner's returned masks cannot affect a plan in flight; the stored site and placement references are still live objects and are expected to be immutable manifest values.
- **Fixed chunk size**  -  the plan always uses the 16×16×16 default produced by `planSite(site)`; the placement's declared or manifest chunk size is not consulted.
- **Read-only masks**  -  `ChunkWork.mask()` returns the stored `BitSet`; the class relies on convention rather than encapsulation to keep it unchanged.
- **Counts are planning-time**  -  `blockCount` is the summed cardinality of the planned masks, not a live measure of what capture later reads.

Nested types: `ChunkWork`  -  a `record(LvcChunkCoordinate coordinate, BitSet mask)` pairing one chunk coordinate with its tracked mask; it has a compact constructor that null-checks and clones the mask, and no constants.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSiteWorkPlan.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcSiteWorkPlan.java
skinparam packageStyle rectangle

rectangle "LvcSiteWorkPlan.java" <<FileLevel>> as file_LvcSiteWorkPlan {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSiteWorkPlan {
    component "LvcSiteWorkPlan.java::<b>ChunkWork()</b>" <<FunctionLevel>> as m_1
    component "LvcSiteWorkPlan.java::<b>LvcSiteWorkPlan()</b>" <<FunctionLevel>> as m_2
    component "LvcSiteWorkPlan.java::<b>blockCount()</b>" <<FunctionLevel>> as m_3
    component "LvcSiteWorkPlan.java::<b>chunkCount()</b>" <<FunctionLevel>> as m_4
    component "LvcSiteWorkPlan.java::<b>chunks()</b>" <<FunctionLevel>> as m_5
    component "LvcSiteWorkPlan.java::<b>create()</b>" <<FunctionLevel>> as m_6
    component "LvcSiteWorkPlan.java::<b>origin()</b>" <<FunctionLevel>> as m_7
    component "LvcSiteWorkPlan.java::<b>placement()</b>" <<FunctionLevel>> as m_8
    component "LvcSiteWorkPlan.java::<b>site()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "fromList()" as ext_3
cloud "getValue()" as ext_2
cloud "planSite()" as ext_1

m_6 --> ext_1
m_6 --> ext_2
m_6 --> m_1
m_6 --> m_2
m_6 --> ext_3
m_6 <--> m_7
@enduml
```

PlantUML sources: [light theme](LvcSiteWorkPlan_decomposition_light.puml) · [dark theme](LvcSiteWorkPlan_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.capture;
```

```java
import java.util.ArrayList;
import java.util.BitSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
```

- `java.util.ArrayList`  -  accumulates the `ChunkWork` list inside `create`.
- `java.util.BitSet`  -  the mask type carried by `ChunkWork`.
- `java.util.List`, `java.util.Map`  -  the stored chunk list type and the planner's returned map that `create` iterates.
- `java.util.Objects`  -  `requireNonNull` guards in `create` and in the `ChunkWork` compact constructor.
- `me.arnavpmr.lvc.model.LvcChunkCoordinate`, `LvcIntPosition`  -  work-item coordinate and the origin value type.
- `me.arnavpmr.lvc.model.LvcManifest`, `LvcSitePlacement`  -  the site and placement inputs stored by the plan.

`LvcCapturePlanner` is in the same package, so it needs no import.

---

## 3. Class Declaration

```java
public final class LvcSiteWorkPlan
{
```

`final`, with a private constructor and no implemented interfaces: an immutable value object produced only by the `create` factory, so no subclass or alternate construction path can bypass the planning and copying logic.

---

## 4. Instance Fields

```java
private final LvcManifest.Site site;
private final LvcSitePlacement placement;
private final LvcIntPosition origin;
private final List<ChunkWork> chunks;
private final int blockCount;
```

All fields are `final` and assigned once in the constructor; there is no lazy initialization and no cached derived state beyond `blockCount`.

| Field | Type | Description |
|-------|------|-------------|
| `site` | `LvcManifest.Site` | Manifest site the plan represents; stored by reference and exposed through `site()`. |
| `placement` | `LvcSitePlacement` | Placement the plan was created for; stored by reference and exposed through `placement()`. |
| `origin` | `LvcIntPosition` | World position of project `(0, 0, 0)`, converted from `placement.origin()` once in `create`. |
| `chunks` | `List<ChunkWork>` | Immutable `List.copyOf` snapshot of the planned work items, one per touched chunk. |
| `blockCount` | `int` | Sum of the planned masks' cardinalities, fixed at planning time. |

---

## 5. Constructor

```java
private LvcSiteWorkPlan(LvcManifest.Site site, LvcSitePlacement placement,
                            LvcIntPosition origin, List<ChunkWork> chunks, int blockCount)
```

Assigns the five fields in declaration order, taking `List.copyOf(chunks)` so the plan keeps an unmodifiable list that is independent of the caller's `ArrayList`. It performs no null checks of its own  -  `create` has already established non-null inputs  -  and it does not clone the masks again, because each `ChunkWork` already cloned its own. A `null` element in `chunks` fails inside `List.copyOf` with `NullPointerException`.

---

## 6. `create()`

```java
public static LvcSiteWorkPlan create(LvcManifest.Site site, LvcSitePlacement placement)
```

Validates both inputs with `Objects.requireNonNull(site, "site")` and `Objects.requireNonNull(placement, "placement")`, then iterates `LvcCapturePlanner.planSite(site).entrySet()`. For each entry it clones the mask, appends a `ChunkWork`, and adds `mask.cardinality()` to a running block total; the clone is then cloned again by the `ChunkWork` compact constructor, so the plan is insulated from the planner's returned values. Finally it converts `placement.origin()` with `LvcIntPosition.fromList` and returns a new plan. The chosen chunk order is the map iteration order of `planSite`, which `Map.copyOf` leaves unspecified, so chunk order should not be relied on but never affects the resulting hashes.

---

## 7. `site()`

```java
public LvcManifest.Site site()
```

Returns the stored site reference. Tasks use it to read `id()`, `name()`, and `regions()` and to look the site up in the manifest; the plan never modifies or revalidates it. Because the reference is shared, a caller that builds a modified `Site` (for example with `withFullHashes`) must create a new plan rather than expecting this one to change.

---

## 8. `placement()`

```java
public LvcSitePlacement placement()
```

Returns the stored placement reference. The plan does not validate that `placement.dimension()` matches the world being captured or that its origin is inside world bounds; those checks belong to the calling task (`LvcSemanticProjectOperations` and the world applier), which rejects a wrong dimension before capture starts.

---

## 9. `origin()`

```java
public LvcIntPosition origin()
```

Returns the immutable project origin computed in `create`. Consumers lift project-relative coordinates into the world with `origin.offset(projectPos)`  -  `LvcCaptureSession` does this indirectly through `LvcTrackedBlockCursor`, and `LvcMinecraftWorldReader.entityRecordsInChunk` subtracts the origin from entity positions to recover project coordinates. Because the value is copied from the placement's `List<Integer>`, later mutation of that list (which is itself copied in `LvcSitePlacement`) cannot affect the plan.

---

## 10. `chunks()`

```java
public List<ChunkWork> chunks()
```

Returns the immutable chunk list built in `create`. `LvcCaptureSession` indexes it by its own progress counter (`plan.chunks().get(nextChunkIndex)`) and reports `chunkCount` as the total; `LvcServuxBulkRequestPlanner` and `LvcSemanticScanMismatchSampler` walk it to group work per chunk. The returned list is safe to share, but each element's `mask()` is the live `BitSet` stored in the record, so consumers must not set or clear bits on it.

---

## 11. `chunkCount()`

```java
public int chunkCount()
```

Returns `chunks.size()`, the number of chunk work items. It is called by `LvcCaptureSession.totalChunks()` and reported in the progress messages of `LvcRemoteServerApplyTask` and `LvcClientServerStaleScanTask`. A site with no regions produces a plan with zero chunks, which capture treats as an immediately complete session.

---

## 12. `blockCount()`

```java
public int blockCount()
```

Returns the summed mask cardinality recorded at planning time, i.e. the number of tracked positions the operation expects to read. It is reported alongside `chunkCount()` in the progress messages of `LvcSemanticDiscardTask` and `LvcClientServerStaleScanTask`; it is not recomputed if a mask changes, and it counts each position once even when several regions overlap because the planner unions the masks before the count is taken.

---

## 13. `ChunkWork` (record)

```java
public record ChunkWork(LvcChunkCoordinate coordinate, BitSet mask)
```

Nested record representing one unit of chunk work: which chunk to capture and which of its positions are tracked. Record equality and hash code are value-based (`BitSet.equals` compares set bits, `LvcChunkCoordinate` is a record), so two work items with equal content compare equal even though their masks are distinct objects. This is the element type consumed by `LvcCaptureSession.processNextChunk`, `LvcServuxBulkRequestPlanner`, and the mismatch sampler; the mask must stay readable for the life of the plan and must never be modified in place.

---

## 14. `ChunkWork()` (constructor)

```java
public ChunkWork
```

Compact canonical constructor that rejects a null coordinate and a null mask with `NullPointerException` (messages `"coordinate"` and `"mask"`) and replaces the mask component with `(BitSet) mask.clone()`. The clone is the record's only defensive measure: it guarantees that the caller's `BitSet` cannot change the work item later, and no check is made that the mask's capacity matches the chunk volume or that the coordinate has been planned. `create` already passes cloned masks, so this constructor clones a second time.
