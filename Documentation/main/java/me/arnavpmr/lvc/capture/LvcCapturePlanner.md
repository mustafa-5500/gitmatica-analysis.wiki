# LvcCapturePlanner

> **Software Detailed Documentation:** [LvcCapturePlanner_SDD.md](./LvcCapturePlanner_SDD.md)  
> **Source File:** [LvcCapturePlanner.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcCapturePlanner.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcCapturePlanner (Constructor)](#lvccaptureplanner-constructor)
- [planSite (Site)](#plansite-site)
- [planSite (Site, int, int, int)](#plansite-site-int-int-int)
- [index](#index)
- [projectPosition](#projectposition)
- [setIntersectionBits](#setintersectionbits)
- [See Also](#see-also)


## Usage

`LvcCapturePlanner` converts manifest geometry into capture work: `planSite` maps every `LvcManifest.Region` of a site onto the 16×16×16 chunk grid and returns, per touched `LvcChunkCoordinate`, a `BitSet` whose set bits are the tracked block positions inside that chunk. `LvcSiteWorkPlan.create` calls it once per site, and the resulting masks drive `LvcCaptureSession`, staleness scans, and the Servux bulk request planner. `index` and `projectPosition` are the shared, inverse conversions between a chunk-local bit index and project-relative coordinates, used by `LvcTrackedBlockCursor`, the world readers, and the semantic schematic builder. The class is a stateless utility and is never instantiated; callers must pass a site whose region vectors are three-element `List<Integer>` values, and chunk dimensions used for planning must be greater than zero.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCapturePlanner.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcCapturePlanner.java
skinparam packageStyle rectangle

rectangle "LvcCapturePlanner.java" <<FileLevel>> as file_LvcCapturePlanner {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCapturePlanner {
    component "LvcCapturePlanner.java::<b>LvcCapturePlanner()</b>" <<FunctionLevel>> as m_1
    component "LvcCapturePlanner.java::<b>index()</b>" <<FunctionLevel>> as m_2
    component "LvcCapturePlanner.java::<b>planSite()</b>" <<FunctionLevel>> as m_3
    component "LvcCapturePlanner.java::<b>projectPosition()</b>" <<FunctionLevel>> as m_4
    component "LvcCapturePlanner.java::<b>setIntersectionBits()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "LvcIntPosition()" as ext_2
cloud "fromList()" as ext_1

m_3 --> ext_1
m_3 --> m_5
m_4 --> ext_2
m_5 <--> m_2
@enduml
```

PlantUML sources: [light theme](LvcCapturePlanner_decomposition_light.puml) · [dark theme](LvcCapturePlanner_decomposition_dark.puml)

---

## LvcCapturePlanner (Constructor)

### Signature
```java
private LvcCapturePlanner()
```

### Description
Private no-op constructor that keeps this mask-and-index utility non-instantiable. Every member is static, so no instance is ever needed.

### Parameters
None.

### Returns
`LvcCapturePlanner` instance.

---

## planSite (Site)

### Signature
```java
public static Map<LvcChunkCoordinate, BitSet> planSite(LvcManifest.Site site)
```

### Description
Convenience overload that plans `site` with `LvcChunk.DEFAULT_SIZE` (`16`) on all three axes, matching the chunk format the rest of the capture pipeline emits. It delegates to the four-argument overload, which is where all region rasterization happens. The site's `regions()` list is read as-is; the manifest's declared `content.chunkSize` is not consulted.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Site whose regions are rasterized; non-null and expected to carry three-element `min`/`size` vectors. |

### Returns
`Map<LvcChunkCoordinate, BitSet>`  -  unmodifiable map from chunk coordinate to the mask of tracked positions inside that chunk; empty when the site has no regions.

---

## planSite (Site, int, int, int)

### Signature
```java
public static Map<LvcChunkCoordinate, BitSet> planSite(LvcManifest.Site site, int sizeX, int sizeY, int sizeZ)
```

### Description
Rasterizes every region of `site` into chunk masks. For each region it converts `min()` and `size()` with `LvcIntPosition.fromList`, computes the inclusive maximum as `min + size - 1`, and derives the touched chunk range with `Math.floorDiv`, so negative project coordinates land in negative chunk cells. Every chunk coordinate in that range gets a `BitSet` sized to the chunk volume, and `setIntersectionBits` sets each index whose block is inside both the region and the chunk cell; regions that overlap one chunk accumulate into the same mask. The method returns `Map.copyOf` of the accumulated `TreeMap`, which is an immutable snapshot with unspecified iteration order but whose `BitSet` values are live mutable objects the caller owns.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Site whose regions are rasterized; non-null. |
| `sizeX` | `int` | Chunk edge length on X; must be positive, normally `LvcChunk.DEFAULT_SIZE`. |
| `sizeY` | `int` | Chunk edge length on Y; must be positive. |
| `sizeZ` | `int` | Chunk edge length on Z; must be positive. |

### Returns
`Map<LvcChunkCoordinate, BitSet>`  -  one entry per chunk touched by at least one region; each mask has the chunk volume as its capacity and only in-region bits set.

---

## index

### Signature
```java
public static int index(int x, int y, int z, int sizeX, int sizeY)
```

### Description
Encodes chunk-local coordinates into the canonical bit index `x + sizeX * (y + sizeY * z)`: X changes fastest, then Y, then Z, matching the ascending index order that `LvcCaptureSession` reads block states in and the order `LvcChunk.fromTrackedContent` converts to tracked ordinals. It is the single index formula shared by the planner, `LvcMinecraftWorldReader`, `LvcServuxWorldReader`, and `LvcSemanticSchematicBuilder`. No bounds check is performed, so callers must keep `x < sizeX`, `y < sizeY`, and `z < sizeZ`; out-of-range inputs alias another position instead of failing.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Chunk-local X offset, in `[0, sizeX)`. |
| `y` | `int` | Chunk-local Y offset, in `[0, sizeY)`. |
| `z` | `int` | Chunk-local Z offset, in `[0, sizeZ)`. |
| `sizeX` | `int` | Chunk edge on X, used as the stride between Y layers. |
| `sizeY` | `int` | Chunk edge on Y, used as the stride between Z layers. |

### Returns
`int`  -  the mask index for the position.

---

## projectPosition

### Signature
```java
public static LvcIntPosition projectPosition(LvcChunkCoordinate coordinate, int localIndex, int sizeX, int sizeY, int sizeZ)
```

### Description
Decodes a mask index back into a project-relative position by taking `localX = localIndex % sizeX`, `localY = (localIndex / sizeX) % sizeY`, `localZ = localIndex / (sizeX * sizeY)`, then scaling the chunk coordinate by the chunk size. For indices in `[0, volume)` it is the exact inverse of `index`, which is what `LvcTrackedBlockCursor.positions` relies on when it turns mask bits into world positions. Indices at or beyond the volume, and negative indices, are not rejected and silently produce coordinates outside the chunk cell; a zero `sizeX` or `sizeY` throws `ArithmeticException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Chunk grid coordinate the index belongs to; non-null. |
| `localIndex` | `int` | Mask index inside the chunk, expected in `[0, sizeX * sizeY * sizeZ)`. |
| `sizeX` | `int` | Chunk edge on X; the divisor for the local X coordinate. |
| `sizeY` | `int` | Chunk edge on Y; the modulus for the local Y coordinate. |
| `sizeZ` | `int` | Chunk edge on Z; only used to document the expected index range, not in the arithmetic. |

### Returns
`LvcIntPosition`  -  project-relative position `(coordinate * size + local)` on each axis.

---

## setIntersectionBits

### Signature
```java
private static void setIntersectionBits(BitSet mask, LvcIntPosition regionMin, int regionMaxX, int regionMaxY, int regionMaxZ,
                                            LvcChunkCoordinate coordinate, int sizeX, int sizeY, int sizeZ)
```

### Description
Marks the blocks where one region overlaps one chunk cell. It computes the chunk's minimum corner as `coordinate * size`, clamps that box against the region's inclusive maximum on each axis, and then iterates Z, then Y, then X, setting the bit at `index(localX, localY, localZ, sizeX, sizeY)` for every contained block. The mask is mutated in place and must already have the chunk volume as its capacity; the method has no return value and no bounds check beyond the intersection it computes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mask` | `BitSet` | Mutable mask to set bits in; already created with the chunk volume as capacity. |
| `regionMin` | `LvcIntPosition` | Inclusive minimum corner of the region in project coordinates. |
| `regionMaxX` | `int` | Inclusive maximum X of the region. |
| `regionMaxY` | `int` | Inclusive maximum Y of the region. |
| `regionMaxZ` | `int` | Inclusive maximum Z of the region. |
| `coordinate` | `LvcChunkCoordinate` | Chunk cell being marked. |
| `sizeX` | `int` | Chunk edge on X, the local X stride. |
| `sizeY` | `int` | Chunk edge on Y, the local Y stride. |
| `sizeZ` | `int` | Chunk edge on Z; used for the chunk corner, not for indexing. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcCapturePlanner_SDD.md](./LvcCapturePlanner_SDD.md)
