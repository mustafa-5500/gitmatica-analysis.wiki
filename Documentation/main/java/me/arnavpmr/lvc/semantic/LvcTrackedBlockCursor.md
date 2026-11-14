# LvcTrackedBlockCursor

> **Software Detailed Documentation:** [LvcTrackedBlockCursor_SDD.md](./LvcTrackedBlockCursor_SDD.md)  
> **Source File:** [LvcTrackedBlockCursor.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcTrackedBlockCursor.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcTrackedBlockCursor (Constructor)](#lvctrackedblockcursor-constructor)
- [positions](#positions)
- [storedBlocks](#storedblocks)
- [blockEntitiesByIndex](#blockentitiesbyindex)
- [Position (record)](#position-record)
- [StoredBlock (record)](#storedblock-record)
- [blockEntityBytes (StoredBlock)](#blockentitybytes-storedblock)
- [See Also](#see-also)


## Usage

`LvcTrackedBlockCursor` walks the tracked blocks of a decoded `LvcChunk` in ascending mask-bit order  -  the same order in which tracked block states are stored (X fastest, then Y, then Z). `LvcCaptureSession`, `LvcClientServerStaleScanTask` and `LvcRemoteServerApplyTask` use `positions` to enumerate world positions for capture and staleness checks, while `LvcSemanticWorldApplier`, `LvcSemanticRestoreEngine` and `LvcSemanticCheckoutTask` use `storedBlocks` to pair each position with its palette block state and optional block-entity payload. Both entry points return lazy `Iterable`s over data already in memory; they perform no world access, so the caller decides on which thread to iterate. All methods are static and the class is never instantiated.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackedBlockCursor.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcTrackedBlockCursor.java
skinparam packageStyle rectangle

rectangle "LvcTrackedBlockCursor.java" <<FileLevel>> as file_LvcTrackedBlockCursor {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackedBlockCursor {
    component "LvcTrackedBlockCursor.java::<b>LvcTrackedBlockCursor()</b>" <<FunctionLevel>> as m_1
    component "LvcTrackedBlockCursor.java::<b>Position()</b>" <<FunctionLevel>> as m_2
    component "LvcTrackedBlockCursor.java::<b>StoredBlock()</b>" <<FunctionLevel>> as m_3
    component "LvcTrackedBlockCursor.java::<b>blockEntitiesByIndex()</b>" <<FunctionLevel>> as m_4
    component "LvcTrackedBlockCursor.java::<b>blockEntityBytes()</b>" <<FunctionLevel>> as m_5
    component "LvcTrackedBlockCursor.java::<b>hasNext()</b>" <<FunctionLevel>> as m_6
    component "LvcTrackedBlockCursor.java::<b>next()</b>" <<FunctionLevel>> as m_7
    component "LvcTrackedBlockCursor.java::<b>positions()</b>" <<FunctionLevel>> as m_8
    component "LvcTrackedBlockCursor.java::<b>storedBlocks()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "blockEntities()" as ext_1
cloud "blockStateAtTrackedOrdinal()" as ext_6
cloud "canonicalNbt()" as ext_4
cloud "index()" as ext_3
cloud "offset()" as ext_8
cloud "projectPosition()" as ext_7
cloud "put()" as ext_2
cloud "sizeX()" as ext_10
cloud "sizeY()" as ext_11
cloud "sizeZ()" as ext_12
cloud "trackedMask()" as ext_9
cloud "worldPos()" as ext_5

m_3 <--> m_5
m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_6 <--> m_6
m_7 <--> m_7
m_7 <--> m_3
m_7 --> ext_5
m_7 --> ext_6
m_8 <--> m_6
m_8 <--> m_7
m_8 --> ext_7
m_8 --> ext_8
m_8 --> m_2
m_9 <--> m_4
m_9 <--> m_8
m_9 --> ext_9
m_9 --> ext_10
m_9 --> ext_11
m_9 --> ext_12
m_9 <--> m_6
m_9 <--> m_7
m_9 <--> m_3
m_9 --> ext_5
m_9 --> ext_6
@enduml
```

PlantUML sources: [light theme](LvcTrackedBlockCursor_decomposition_light.puml) · [dark theme](LvcTrackedBlockCursor_decomposition_dark.puml)

---

## LvcTrackedBlockCursor (Constructor)

### Signature
```java
private LvcTrackedBlockCursor()
```

### Description
Private no-op constructor that prevents instantiation; the class exposes only static cursor factories and the two nested value records.

### Parameters
None.

### Returns
`LvcTrackedBlockCursor` instance.

---

## positions

### Signature
```java
public static Iterable<Position> positions(LvcChunkCoordinate coordinate, LvcIntPosition origin, BitSet mask,
                                           int sizeX, int sizeY, int sizeZ)
```

### Description
Returns a lazy `Iterable` over the set bits of `mask`, in ascending bit order. Each `Position` maps its bit through `LvcCapturePlanner.projectPosition` to project-relative coordinates, adds `origin` to obtain the world position, and records the bit's zero-based rank among set bits as `trackedOrdinal`, which is the index `LvcChunk.blockStateAtTrackedOrdinal` expects. The mask is cloned when the iterable is created, so later caller mutations do not affect iteration; each call to `iterator()` restarts from the lowest set bit, and `next()` relies on `hasNext()` rather than throwing on exhaustion.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Chunk cell the mask belongs to; its base supplies the chunk-local offset. |
| `origin` | `LvcIntPosition` | Placement origin added to every project position. |
| `mask` | `BitSet` | Tracked mask to walk; cloned, and bits beyond the chunk volume are not range-checked. |
| `sizeX` | `int` | Chunk edge length on X used by `projectPosition`; must be positive. |
| `sizeY` | `int` | Chunk edge length on Y used by `projectPosition`; must be positive. |
| `sizeZ` | `int` | Chunk edge length on Z used by `projectPosition`; must be positive. |

### Returns
`Iterable<Position>` yielding one `Position` per set bit, in ascending bit order.

---

## storedBlocks

### Signature
```java
public static Iterable<StoredBlock> storedBlocks(LvcChunkCoordinate coordinate, LvcIntPosition origin, LvcChunk chunk)
```

### Description
Returns a lazy `Iterable` over the chunk's tracked positions enriched with stored content. It first copies `chunk.blockEntities()` into a mask-index map, then delegates position iteration to `positions` using `chunk.trackedMask()`, `chunk.sizeX()`, `chunk.sizeY()` and `chunk.sizeZ()`; each `StoredBlock` carries `chunk.blockStateAtTrackedOrdinal(trackedOrdinal)` and the block-entity bytes registered at that `maskIndex` (or `null`).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Chunk cell being read. |
| `origin` | `LvcIntPosition` | Placement origin added to project positions. |
| `chunk` | `LvcChunk` | Decoded, validated chunk whose mask, sizes, palette and block entities supply the data. |

### Returns
`Iterable<StoredBlock>` yielding one entry per set bit, in ascending bit order.

---

## blockEntitiesByIndex

### Signature
```java
public static Map<Integer, byte[]> blockEntitiesByIndex(LvcChunk chunk)
```

### Description
Builds a mutable `HashMap` from tracked mask index to canonical block-entity NBT by iterating `chunk.blockEntities()` and keying on `BlockEntityRecord.index()`. Bytes come from the record's clone-returning accessor, so the map does not alias the chunk's internal arrays; `LvcChunk` rejects duplicate indices at construction, so no entry is overwritten.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunk` | `LvcChunk` | Decoded chunk whose block-entity records are indexed. |

### Returns
`Map<Integer, byte[]>` keyed by tracked mask index; empty when the chunk has no block entities.

---

## Position (record)

### Signature
```java
public record Position(LvcChunkCoordinate coordinate, int maskIndex, int trackedOrdinal,
                       LvcIntPosition projectPos, LvcIntPosition worldPos, BlockPos blockPos)
```

### Description
Value object describing one set bit. `maskIndex` is the raw chunk-local bit index (`x + sizeX * (y + sizeY * z)`), `trackedOrdinal` is its rank among set bits, `projectPos` is the site-relative coordinate, and `worldPos`/`blockPos` are `projectPos` plus the placement origin. There is no compact constructor or validation; instances are created only by `positions`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Chunk cell the block belongs to. |
| `maskIndex` | `int` | Chunk-local tracked mask index. |
| `trackedOrdinal` | `int` | Zero-based rank of the bit in ascending order; indexes the chunk's stored block states. |
| `projectPos` | `LvcIntPosition` | Project-relative block position. |
| `worldPos` | `LvcIntPosition` | `projectPos` offset by the placement origin. |
| `blockPos` | `BlockPos` | Minecraft position with the same coordinates as `worldPos`. |

### Returns
`Position` instance.

---

## StoredBlock (record)

### Signature
```java
public record StoredBlock(LvcChunkCoordinate coordinate, int maskIndex, int trackedOrdinal,
                          LvcIntPosition projectPos, LvcIntPosition worldPos, BlockPos blockPos,
                          String blockState, @Nullable byte[] blockEntityBytes)
```

### Description
A `Position` plus the chunk content stored for that block: the palette block-state string and the canonical block-entity NBT, or `null` when the position has none. The byte array is stored by reference and the overridden `blockEntityBytes()` accessor clones on read, so callers cannot corrupt the chunk's cached payload through it. Instances are created only by `storedBlocks`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Chunk cell the block belongs to. |
| `maskIndex` | `int` | Chunk-local tracked mask index. |
| `trackedOrdinal` | `int` | Zero-based rank of the bit; the index into the chunk's block-state list. |
| `projectPos` | `LvcIntPosition` | Project-relative block position. |
| `worldPos` | `LvcIntPosition` | `projectPos` offset by the placement origin. |
| `blockPos` | `BlockPos` | Minecraft position with the same coordinates as `worldPos`. |
| `blockState` | `String` | Palette block-state string read from the chunk. |
| `blockEntityBytes` | `byte[]` | Canonical block-entity NBT, or `null` when absent; cloned by the accessor. |

### Returns
`StoredBlock` instance.

---

## blockEntityBytes (StoredBlock)

### Signature
```java
public byte[] blockEntityBytes()
```

### Description
Overridden record accessor that returns a fresh copy of the canonical NBT and passes `null` through unchanged. Because the canonical constructor does not clone the array, this accessor is the only copy boundary between the chunk's payload map and callers.

### Parameters
None.

### Returns
A new `byte[]` copy of the block-entity payload, or `null` when the block has no block entity.

---

## See Also

- **Software Detailed Design:** [LvcTrackedBlockCursor_SDD.md](./LvcTrackedBlockCursor_SDD.md)
