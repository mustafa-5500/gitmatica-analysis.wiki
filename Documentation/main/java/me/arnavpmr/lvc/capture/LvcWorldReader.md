# LvcWorldReader

> **Software Detailed Documentation:** [LvcWorldReader_SDD.md](./LvcWorldReader_SDD.md)  
> **Source File:** [LvcWorldReader.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcWorldReader.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [canReadAt](#canreadat)
- [blockStateAt](#blockstateat)
- [blockEntityNbtAt](#blockentitynbtat)
- [entityRecordsInChunk](#entityrecordsinchunk)
- [See Also](#see-also)


## Usage

`LvcWorldReader` is the capture-side abstraction over the world: it answers whether a position can be read, what its block state is, and what optional block-entity or entity data exists, without exposing Minecraft types to the capture loop. Gitmatica ships three implementations  -  `LvcMinecraftWorldReader` for singleplayer or a local server, `LvcServuxWorldReader` for a Servux-connected server, and `LvcBlockStateOnlyWorldReader` for the command fallback  -  and integration tests supply fakes. `LvcCaptureSession` is the consumer: it calls `canReadAt` before each tracked block, then `blockStateAt`, then `blockEntityNbtAt`, and calls `entityRecordsInChunk` only when full hashes are being computed. Implementors must return a canonical, non-blank block-state string and should keep `canReadAt` consistent with what `blockStateAt` can actually serve.

---

## Decomposition Diagram

Function-level call decomposition for `LvcWorldReader.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcWorldReader.java
skinparam packageStyle rectangle

rectangle "LvcWorldReader.java" <<FileLevel>> as file_LvcWorldReader {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcWorldReader {
    component "LvcWorldReader.java::<b>blockEntityNbtAt()</b>" <<FunctionLevel>> as m_1
    component "LvcWorldReader.java::<b>canReadAt()</b>" <<FunctionLevel>> as m_2
    component "LvcWorldReader.java::<b>entityRecordsInChunk()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "of()" as ext_1

m_3 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcWorldReader_decomposition_light.puml) · [dark theme](LvcWorldReader_decomposition_dark.puml)

---

## canReadAt

### Signature
```java
default boolean canReadAt(LvcIntPosition worldPos)
```

### Description
Default readiness gate that returns `true` for every position, so readers that cannot detect unloaded chunks (a cache-backed or test implementation) need not override it. The Minecraft-backed implementations narrow it to "the containing chunk column is loaded" (and, for `LvcServuxWorldReader` in fresh-reply mode, "a bulk reply has arrived"), and `LvcCaptureSession` uses the answer to decide between aborting the capture and marking the chunk unknown.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | World position about to be read; non-null. |

### Returns
`boolean`  -  whether the position can be read authoritatively; the default implementation always returns `true`.

---

## blockStateAt

### Signature
```java
String blockStateAt(LvcIntPosition worldPos) throws IOException
```

### Description
The single abstract member: returns the canonical block-state string at a world position, in the format produced by `LvcMinecraftWorldReader.blockStateString` (block registry key plus sorted `property=value` pairs, or `minecraft:air`). `LvcCaptureSession` appends the string to the chunk's block-state list in ascending mask-index order and rejects a `null` or blank value with `IOException`. Implementations that fetch state remotely use `IOException` to report a failed request.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | World position to read; expected to have passed `canReadAt`. |

### Returns
`String`  -  canonical block-state string; must be non-null and non-blank.

---

## blockEntityNbtAt

### Signature
```java
@Nullable
default byte[] blockEntityNbtAt(LvcIntPosition worldPos) throws IOException
```

### Description
Optional hook for the canonical NBT of the block entity at a position. The default returns `null`, which records no block entity; the direct and Servux readers return the bytes produced by `LvcCanonicalNbt.encodeBlockEntity`. `LvcCaptureSession` calls it for every tracked block in a chunk, counts the attempt, and stores a `LvcChunk.BlockEntityRecord` keyed by the position's mask index when the result is non-null.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | World position of the block whose block entity should be read. |

### Returns
`byte[]`  -  canonical block-entity NBT, or `null` when there is none or the backend does not capture block entities.

---

## entityRecordsInChunk

### Signature
```java
default List<LvcChunk.EntityRecord> entityRecordsInChunk(LvcChunkCoordinate coordinate, LvcIntPosition origin,
                                                             BitSet mask, int sizeX, int sizeY, int sizeZ) throws IOException
```

### Description
Optional hook for the non-player entities inside one chunk cell, called only during a full capture. The default returns `List.of()`, so a backend without entity access still produces valid chunks. Implementations are expected to convert world entity positions into the cell's mask index using `LvcCapturePlanner.index(localX, localY, localZ, sizeX, sizeY)` and to return a record only for indices where `mask` is set, in the order the chunk should hash them.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Chunk grid coordinate of the cell being captured. |
| `origin` | `LvcIntPosition` | World position of project coordinate `(0, 0, 0)` for the placed site. |
| `mask` | `BitSet` | Tracked positions of the chunk, indexed by `LvcCapturePlanner.index`. |
| `sizeX` | `int` | Chunk edge on X used for index conversion. |
| `sizeY` | `int` | Chunk edge on Y used for index conversion. |
| `sizeZ` | `int` | Chunk edge on Z, defining the cell's vertical extent. |

### Returns
`List<LvcChunk.EntityRecord>`  -  entity payloads to include in the chunk; empty when entities are not captured.

---

## See Also

- **Software Detailed Design:** [LvcWorldReader_SDD.md](./LvcWorldReader_SDD.md)
