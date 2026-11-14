# LvcSemanticScanMismatchSampler

> **Software Detailed Documentation:** [LvcSemanticScanMismatchSampler_SDD.md](./LvcSemanticScanMismatchSampler_SDD.md)  
> **Source File:** [LvcSemanticScanMismatchSampler.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticScanMismatchSampler.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticScanMismatchSampler (Constructor)](#lvcsemanticscanmismatchsampler-constructor)
- [sample](#sample)
- [mismatchedBlockStatePositions](#mismatchedblockstatepositions)
- [dirtyKeys](#dirtykeys)
- [sampleChangedChunk](#samplechangedchunk)
- [collectChangedChunkPositions](#collectchangedchunkpositions)
- [See Also](#see-also)


## Usage

`LvcSemanticScanMismatchSampler` is a static diagnostic helper used after a scan has already found tracked-hash differences. Scan, commit, and checkout-preflight code call `sample` to turn a chunk-level hash mismatch into concrete block coordinates with expected and actual block states, or `mismatchedBlockStatePositions` to obtain the packed positions needed for a client re-sync. Both operations decode the chunk object referenced by `site.fullHashes()` from the repository and compare it with live world states at `placement.origin`, so the placement must describe the same world being read. The class is never instantiated; callers must first verify that the scan is dirty and contains no unknown chunks, otherwise there is nothing to sample.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticScanMismatchSampler.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticScanMismatchSampler.java
skinparam packageStyle rectangle

rectangle "LvcSemanticScanMismatchSampler.java" <<FileLevel>> as file_LvcSemanticScanMismatchSampler {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticScanMismatchSampler {
    component "LvcSemanticScanMismatchSampler.java::<b>LvcSemanticScanMismatchSampler()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticScanMismatchSampler.java::<b>collectChangedChunkPositions()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticScanMismatchSampler.java::<b>dirtyKeys()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticScanMismatchSampler.java::<b>mismatchedBlockStatePositions()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticScanMismatchSampler.java::<b>sample()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticScanMismatchSampler.java::<b>sampleChangedChunk()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "LvcSemanticScanMismatch()" as ext_18
cloud "blockStateAtTrackedOrdinal()" as ext_11
cloud "blockStateString()" as ext_12
cloud "canonicalTrackedBlockState()" as ext_10
cloud "chunks()" as ext_14
cloud "contains()" as ext_15
cloud "create()" as ext_13
cloud "decode()" as ext_2
cloud "encodeTrackedContent()" as ext_20
cloud "key()" as ext_1
cloud "objectId()" as ext_19
cloud "of()" as ext_17
cloud "offset()" as ext_9
cloud "origin()" as ext_16
cloud "projectPosition()" as ext_5
cloud "readObject()" as ext_3
cloud "sizeX()" as ext_6
cloud "sizeY()" as ext_7
cloud "sizeZ()" as ext_8
cloud "trackedMask()" as ext_4

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_2 --> ext_9
m_2 --> ext_10
m_2 --> ext_11
m_2 --> ext_12
m_4 <--> m_3
m_4 --> ext_13
m_4 --> ext_14
m_4 --> ext_1
m_4 --> ext_15
m_4 --> m_2
m_4 --> ext_16
m_5 --> ext_17
m_5 <--> m_3
m_5 --> ext_13
m_5 --> ext_14
m_5 --> ext_1
m_5 --> ext_15
m_5 --> ext_18
m_5 --> m_6
m_5 --> ext_16
m_6 --> ext_1
m_6 --> ext_18
m_6 --> ext_2
m_6 --> ext_3
m_6 --> ext_4
m_6 --> ext_5
m_6 --> ext_6
m_6 --> ext_7
m_6 --> ext_8
m_6 --> ext_9
m_6 --> ext_10
m_6 --> ext_11
m_6 --> ext_12
m_6 --> ext_19
m_6 --> ext_20
@enduml
```

PlantUML sources: [light theme](LvcSemanticScanMismatchSampler_decomposition_light.puml) · [dark theme](LvcSemanticScanMismatchSampler_decomposition_dark.puml)

---

## LvcSemanticScanMismatchSampler (Constructor)

### Signature
```java
private LvcSemanticScanMismatchSampler()
```

### Description
Private no-op constructor that keeps the utility class non-instantiable.

### Parameters
None.

### Returns
`LvcSemanticScanMismatchSampler` instance.

---

## sample

### Signature
```java
public static List<LvcSemanticScanMismatch> sample(Path repositoryDirectory, LvcManifest.Site site,
                                                                      LvcSitePlacement placement, Level world,
                                                                      Map<String, String> expectedTrackedHashes,
                                                                      LvcCaptureEngine.Result scan, int limit) throws IOException
```

### Description
Computes the dirty chunk keys, then walks `LvcSiteWorkPlan.create(site, placement).chunks()` and samples only dirty chunks. For a chunk with both an expected and a captured tracked hash it delegates to `sampleChangedChunk`, which decodes the stored chunk object and compares canonical tracked block states against `world.getBlockState`; a missing expected or captured hash instead produces a synthetic chunk-level sample whose position is `"<chunk>"`. Sampling stops as soon as `limit` entries have been collected, and `limit <= 0` returns an empty list without touching the repository.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root containing the content-addressed `objects/` tree; must exist and hold the site's full objects. |
| `site` | `LvcManifest.Site` | Site whose `fullHashes()` map identifies each chunk object and whose regions define the work plan. |
| `placement` | `LvcSitePlacement` | Placement whose origin is added to chunk-local positions to produce world coordinates. |
| `world` | `Level` | Authoritative level read for actual block states; only read, never modified. |
| `expectedTrackedHashes` | `Map<String, String>` | Tracked hashes derived from HEAD, keyed by chunk key. |
| `scan` | `LvcCaptureEngine.Result` | Scan result providing the captured `trackedHashes()` and `unknownChunks()`. |
| `limit` | `int` | Maximum number of samples; values `<= 0` yield an empty list. |

### Returns
`List<LvcSemanticScanMismatch>`  -  immutable list with at most `limit` samples, in work-plan chunk order.

---

## mismatchedBlockStatePositions

### Signature
```java
public static LongOpenHashSet mismatchedBlockStatePositions(Path repositoryDirectory, LvcManifest.Site site,
                                                               LvcSitePlacement placement, Level world,
                                                               Map<String, String> expectedTrackedHashes,
                                                               LvcCaptureEngine.Result scan) throws IOException
```

### Description
Same dirty-chunk discovery as `sample`, but collects the packed `BlockPos.asLong()` of every differing tracked block instead of describing it, with no limit. Chunks whose expected or captured hash is missing are skipped entirely, because they have no block-level comparison to contribute. The returned set is the input shape expected by `LvcAuthoritativeClientSyncTask.schedule`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root containing the site's chunk objects. |
| `site` | `LvcManifest.Site` | Site providing `fullHashes()` and the region set. |
| `placement` | `LvcSitePlacement` | Placement origin used to project chunk-local positions into world coordinates. |
| `world` | `Level` | Authoritative level read for actual block states. |
| `expectedTrackedHashes` | `Map<String, String>` | Tracked hashes derived from HEAD, keyed by chunk key. |
| `scan` | `LvcCaptureEngine.Result` | Scan result with captured `trackedHashes()` and `unknownChunks()`. |

### Returns
`LongOpenHashSet`  -  mutable, caller-owned set of packed positions whose live state differs; empty when no chunk is dirty.

---

## dirtyKeys

### Signature
```java
private static Set<String> dirtyKeys(Map<String, String> expectedTrackedHashes, LvcCaptureEngine.Result scan)
```

### Description
Builds a `TreeSet` union of the expected and captured hash keys, removes every key reported in `scan.unknownChunks()` (a chunk the scan could not read is not evidence of a difference), and keeps only keys whose expected and captured tracked hashes are not `Objects.equals`. The `TreeSet` makes the resulting chunk order deterministic across runs.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `expectedTrackedHashes` | `Map<String, String>` | Tracked hashes derived from HEAD. |
| `scan` | `LvcCaptureEngine.Result` | Scan result supplying captured hashes and unknown chunks. |

### Returns
`Set<String>`  -  sorted chunk keys whose tracked hashes differ and are known to the scan.

---

## sampleChangedChunk

### Signature
```java
private static void sampleChangedChunk(Path repositoryDirectory, LvcManifest.Site site, LvcIntPosition origin,
                                           Level world, LvcSiteWorkPlan.ChunkWork work,
                                           List<LvcSemanticScanMismatch> samples, int limit) throws IOException
```

### Description
Per-chunk worker for `sample`. It first looks up `site.fullHashes()`; a missing object id adds a synthetic `"<missing full object ref>"` sample and returns. Otherwise it decodes the object with `LvcChunkCodec.decode(LvcChunkStore.readObject(...))`, walks the chunk's tracked mask in ordinal order, projects each index to a world position via `LvcCapturePlanner.projectPosition` and `origin.offset`, and compares `canonicalTrackedBlockState(chunk.blockStateAtTrackedOrdinal(ordinal))` with `LvcMinecraftWorldReader.blockStateString(world.getBlockState(blockPos))`. It returns immediately after adding a sample that reaches `limit`; if the hash differed but no block state differed, it appends a diagnostic `"<tracked hash ...>"` sample so the mismatch is still reported.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root used to read the chunk object. |
| `site` | `LvcManifest.Site` | Site whose `fullHashes()` entry names the object for this chunk. |
| `origin` | `LvcIntPosition` | Absolute placement origin added to chunk-local positions. |
| `world` | `Level` | Level read for actual block states. |
| `work` | `LvcSiteWorkPlan.ChunkWork` | Chunk coordinate and tracked mask being sampled. |
| `samples` | `List<LvcSemanticScanMismatch>` | Output list appended to in place. |
| `limit` | `int` | Maximum total sample count the caller accepts. |

### Returns
`void`

---

## collectChangedChunkPositions

### Signature
```java
private static void collectChangedChunkPositions(Path repositoryDirectory, LvcManifest.Site site, LvcIntPosition origin,
                                                     Level world, LvcSiteWorkPlan.ChunkWork work,
                                                     LongOpenHashSet positions) throws IOException
```

### Description
Unlimited position collector behind `mismatchedBlockStatePositions`. It returns without action when `site.fullHashes()` has no object id for the chunk, decodes the object otherwise, and adds `blockPos.asLong()` for every tracked block whose canonical stored state differs from the live state. No synthetic entries are produced and no limit is applied.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root used to read the chunk object. |
| `site` | `LvcManifest.Site` | Site whose `fullHashes()` entry names the object for this chunk. |
| `origin` | `LvcIntPosition` | Absolute placement origin added to chunk-local positions. |
| `world` | `Level` | Level read for actual block states. |
| `work` | `LvcSiteWorkPlan.ChunkWork` | Chunk coordinate and tracked mask being scanned. |
| `positions` | `LongOpenHashSet` | Output set receiving packed positions of differing blocks. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcSemanticScanMismatchSampler_SDD.md](./LvcSemanticScanMismatchSampler_SDD.md)
