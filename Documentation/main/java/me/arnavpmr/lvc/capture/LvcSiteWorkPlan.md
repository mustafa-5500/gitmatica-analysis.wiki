# LvcSiteWorkPlan

> **Software Detailed Documentation:** [LvcSiteWorkPlan_SDD.md](./LvcSiteWorkPlan_SDD.md)  
> **Source File:** [LvcSiteWorkPlan.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcSiteWorkPlan.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSiteWorkPlan (Constructor)](#lvcsiteworkplan-constructor)
- [create](#create)
- [site](#site)
- [placement](#placement)
- [origin](#origin)
- [chunks](#chunks)
- [chunkCount](#chunkcount)
- [blockCount](#blockcount)
- [ChunkWork (record)](#chunkwork-record)
- [ChunkWork (Constructor)](#chunkwork-constructor)
- [See Also](#see-also)


## Usage

`LvcSiteWorkPlan` is the immutable description of one site capture: the manifest site, its placement, the derived project origin, and the per-chunk work items with their tracked masks. Capture-style tasks build a plan with `create` before touching the world and then walk `chunks()` one entry at a time, either through `LvcCaptureSession` or directly, so the chunk list and `blockCount` stay a stable snapshot even if the manifest object is later replaced. The constructor is private and the type is final; callers must satisfy `create`'s non-null contract, and because `ChunkWork.mask()` returns the stored `BitSet` rather than a copy, consumers must treat masks as read-only. Planning assumes the standard 16×16×16 chunk size and does not validate the placement's dimension.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSiteWorkPlan.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `site` (`LvcManifest.Site`)  -  Manifest site the plan was built from; non-null and returned unchanged by `site()`.
- `placement` (`LvcSitePlacement`)  -  Placement (dimension plus origin) the plan was built for; non-null and returned unchanged by `placement()`.
- `origin` (`LvcIntPosition`)  -  Snapshot of `placement.origin()` converted to a position: the world position of project coordinate `(0, 0, 0)`.
- `chunks` (`List<ChunkWork>`)  -  Immutable copy of the planned chunk work items, one per touched chunk, in the iteration order of `LvcCapturePlanner.planSite`.
- `blockCount` (`int`)  -  Total tracked block positions across all chunks, computed as the sum of the masks' cardinalities after overlapping regions were unioned.

---

## LvcSiteWorkPlan (Constructor)

### Signature
```java
private LvcSiteWorkPlan(LvcManifest.Site site, LvcSitePlacement placement,
                            LvcIntPosition origin, List<ChunkWork> chunks, int blockCount)
```

### Description
Private constructor used only by `create`. It stores the site, placement, and origin by reference, takes a defensive `List.copyOf` of the chunk list so later mutation of the caller's list cannot change the plan, and records `blockCount`. No validation, mask cloning, or recomputation happens here, so the invariants are established by the factory.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Manifest site; non-null, enforced by `create`. |
| `placement` | `LvcSitePlacement` | Placement the plan targets; non-null, enforced by `create`. |
| `origin` | `LvcIntPosition` | Precomputed project origin; non-null. |
| `chunks` | `List<ChunkWork>` | Work items to copy; non-null and free of null elements. |
| `blockCount` | `int` | Precomputed total tracked position count. |

### Returns
`LvcSiteWorkPlan` instance.

---

## create

### Signature
```java
public static LvcSiteWorkPlan create(LvcManifest.Site site, LvcSitePlacement placement)
```

### Description
Builds the plan for a site and placement. It null-checks both arguments, calls `LvcCapturePlanner.planSite(site)` with the default 16×16×16 chunk size, clones each returned mask into a `ChunkWork`, sums the cloned masks' cardinalities into `blockCount`, and converts `placement.origin()` with `LvcIntPosition.fromList` into the plan origin. Overlapping regions have already been unioned into single masks, so `blockCount` counts each tracked position once.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Site whose regions define the work; non-null, otherwise `NullPointerException` with message `"site"`. |
| `placement` | `LvcSitePlacement` | Placement supplying the origin; non-null, otherwise `NullPointerException` with message `"placement"`. |

### Returns
`LvcSiteWorkPlan`  -  a new plan whose `chunkCount()` is the number of chunks touched by the site's regions.

---

## site

### Signature
```java
public LvcManifest.Site site()
```

### Description
Returns the manifest site the plan was created from, unchanged. Tasks use it to read region metadata and to address the site in the manifest by id.

### Parameters
None.

### Returns
`LvcManifest.Site`  -  the stored site reference; never null for a plan produced by `create`.

---

## placement

### Signature
```java
public LvcSitePlacement placement()
```

### Description
Returns the placement the plan was created for. The plan does not compare `placement.dimension()` with any world; dimension checks are performed by the calling task before capture.

### Parameters
None.

### Returns
`LvcSitePlacement`  -  the stored placement reference; never null for a plan produced by `create`.

---

## origin

### Signature
```java
public LvcIntPosition origin()
```

### Description
Returns the world position corresponding to the plan's project coordinate `(0, 0, 0)`, derived once from `placement.origin()` through `LvcIntPosition.fromList`. Consumers add it to project-relative positions, for example `origin.offset(projectPos)` in `LvcCaptureSession` and `LvcTrackedBlockCursor`.

### Parameters
None.

### Returns
`LvcIntPosition`  -  immutable origin snapshot.

---

## chunks

### Signature
```java
public List<ChunkWork> chunks()
```

### Description
Returns the immutable list of chunk work items. The list itself cannot be modified, but each `ChunkWork.mask()` exposes the stored `BitSet`, so callers that only read bits are safe while callers that mutate a mask would corrupt the plan; `LvcCaptureSession` and `LvcTrackedBlockCursor` only read or clone it.

### Parameters
None.

### Returns
`List<ChunkWork>`  -  planned chunks in `LvcCapturePlanner.planSite` iteration order.

---

## chunkCount

### Signature
```java
public int chunkCount()
```

### Description
Returns the number of planned chunks, i.e. `chunks().size()`. It is the total used by `LvcCaptureSession.totalChunks()` to report progress.

### Parameters
None.

### Returns
`int`  -  number of chunk work items; `0` for a site with no regions.

---

## blockCount

### Signature
```java
public int blockCount()
```

### Description
Returns the number of tracked block positions across all planned chunks, computed when the plan was created. It is a planning-time measure reported in task progress messages, not a count of what capture actually read, and it is not recomputed if a mask is mutated afterwards.

### Parameters
None.

### Returns
`int`  -  summed mask cardinalities; `0` for a site with no regions.

---

## ChunkWork (record)

### Signature
```java
public record ChunkWork(LvcChunkCoordinate coordinate, BitSet mask)
```

### Description
Nested record pairing a chunk coordinate with the mask of tracked positions inside that chunk. The compact constructor null-checks both components and clones the mask, so later mutation of the caller's `BitSet` cannot change the record. Record equality is value-based for both components (`BitSet.equals` compares set bits), while `mask()` returns the stored instance without copying, so it must be treated as read-only.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Chunk grid coordinate of this work item. |
| `mask` | `BitSet` | Tracked positions inside the chunk, indexed by `LvcCapturePlanner.index`. |

### Returns
`ChunkWork` instance.

---

## ChunkWork (Constructor)

### Signature
```java
public ChunkWork
```

### Description
Compact canonical constructor that rejects null components with `NullPointerException` (messages `"coordinate"` and `"mask"`) and replaces `mask` with `(BitSet) mask.clone()`. The clone means the plan owns its masks even though `LvcCapturePlanner.planSite` and `LvcSiteWorkPlan.create` also copy them; no capacity or coordinate validation is performed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Chunk coordinate; non-null. |
| `mask` | `BitSet` | Mask to clone into the record; non-null. |

### Returns
`ChunkWork` instance.

---

## See Also

- **Software Detailed Design:** [LvcSiteWorkPlan_SDD.md](./LvcSiteWorkPlan_SDD.md)
