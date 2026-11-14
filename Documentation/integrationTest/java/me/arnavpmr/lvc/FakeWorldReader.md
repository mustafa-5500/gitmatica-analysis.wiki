# FakeWorldReader

> **Software Detailed Documentation:** [FakeWorldReader_SDD.md](./FakeWorldReader_SDD.md)  
> **Source File:** [FakeWorldReader.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/FakeWorldReader.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [FakeWorldReader (Constructor)](#fakeworldreader-constructor)
- [setBlock](#setblock)
- [setBlockEntity](#setblockentity)
- [setEntities](#setentities)
- [setUnavailable](#setunavailable)
- [blockEntityReadCount](#blockentityreadcount)
- [resetBlockEntityReadCount](#resetblockentityreadcount)
- [entityReadCount](#entityreadcount)
- [resetEntityReadCount](#resetentityreadcount)
- [canReadAt](#canreadat)
- [blockStateAt](#blockstateat)
- [blockEntityNbtAt](#blockentitynbtat)
- [entityRecordsInChunk](#entityrecordsinchunk)
- [See Also](#see-also)


## Usage

`FakeWorldReader` is the in-memory `LvcWorldReader` implementation that integration suites hand to `LvcSemanticRepository.initProject` and `commitSite` in place of a live Minecraft world. Tests configure block states, block-entity NBT, entity records, and unreadable positions through the setters, then optionally inspect `requestedPositions` or the read counters to see what capture actually queried. Every unconfigured position returns the constructor's `defaultBlock`, so fixtures stay small; the class is test-only, not thread-safe, and is never constructed by production code.

---

## Decomposition Diagram

Function-level call decomposition for `FakeWorldReader.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/FakeWorldReader.java
skinparam packageStyle rectangle

rectangle "FakeWorldReader.java" <<FileLevel>> as file_FakeWorldReader {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_FakeWorldReader {
    component "FakeWorldReader.java::<b>blockEntityNbtAt()</b>" <<FunctionLevel>> as m_1
    component "FakeWorldReader.java::<b>blockEntityReadCount()</b>" <<FunctionLevel>> as m_2
    component "FakeWorldReader.java::<b>blockStateAt()</b>" <<FunctionLevel>> as m_3
    component "FakeWorldReader.java::<b>canReadAt()</b>" <<FunctionLevel>> as m_4
    component "FakeWorldReader.java::<b>entityReadCount()</b>" <<FunctionLevel>> as m_5
    component "FakeWorldReader.java::<b>entityRecordsInChunk()</b>" <<FunctionLevel>> as m_6
    component "FakeWorldReader.java::<b>resetBlockEntityReadCount()</b>" <<FunctionLevel>> as m_7
    component "FakeWorldReader.java::<b>resetEntityReadCount()</b>" <<FunctionLevel>> as m_8
    component "FakeWorldReader.java::<b>setBlock()</b>" <<FunctionLevel>> as m_9
    component "FakeWorldReader.java::<b>setBlockEntity()</b>" <<FunctionLevel>> as m_10
    component "FakeWorldReader.java::<b>setEntities()</b>" <<FunctionLevel>> as m_11
    component "FakeWorldReader.java::<b>setUnavailable()</b>" <<FunctionLevel>> as m_12
  }
}

cloud "contains()" as ext_2
cloud "encodeBlockEntity()" as ext_1
cloud "of()" as ext_3
cloud "put()" as ext_4

m_1 --> ext_1
m_4 --> ext_2
m_6 --> ext_3
m_9 --> ext_4
m_10 --> ext_4
m_11 --> ext_4
@enduml
```

PlantUML sources: [light theme](FakeWorldReader_decomposition_light.puml) · [dark theme](FakeWorldReader_decomposition_dark.puml)

---

## Fields

- `requestedPositions` (`Set<LvcIntPosition>`)  -  package-private mutable set recording every position passed to `blockStateAt`; never cleared by this class, so it accumulates across captures.
- `defaultBlock` (`String`)  -  block-state id returned for positions without an explicit override; fixed at construction.
- `blocks` (`Map<LvcIntPosition, String>`)  -  per-position block-state overrides written by `setBlock`.
- `blockEntities` (`Map<LvcIntPosition, CompoundTag>`)  -  per-position block-entity tags written by `setBlockEntity`; encoded on read, not stored encoded.
- `entities` (`Map<LvcChunkCoordinate, List<LvcChunk.EntityRecord>>`)  -  entity records per chunk coordinate written by `setEntities`, defensively copied at write time.
- `unavailablePositions` (`Set<LvcIntPosition>`)  -  positions for which `canReadAt` returns `false`.
- `blockEntityReadCount` (`int`)  -  number of `blockEntityNbtAt` calls since the last reset.
- `entityReadCount` (`int`)  -  number of `entityRecordsInChunk` calls since the last reset.

---

## FakeWorldReader (Constructor)

### Signature
```java
FakeWorldReader(String defaultBlock)
```

### Description
Creates an empty reader whose fallback block state is `defaultBlock`. No validation is performed, so a `null` default would be returned as a `null` block state from `blockStateAt`; callers always pass a valid block-state id.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `defaultBlock` | `String` | Block-state id returned for every position that has no explicit override. |

### Returns
`FakeWorldReader` instance.

---

## setBlock

### Signature
```java
void setBlock(LvcIntPosition pos, String blockState)
```

### Description
Stores `blockState` as the block state for `pos`, replacing any previous override. Later `blockStateAt(pos)` calls return this value instead of `defaultBlock`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `LvcIntPosition` | World position to override. |
| `blockState` | `String` | Block-state id returned for that position. |

### Returns
`void`

---

## setBlockEntity

### Signature
```java
void setBlockEntity(LvcIntPosition pos, CompoundTag blockEntity)
```

### Description
Stores the block-entity tag for `pos`. `blockEntityNbtAt(pos)` encodes it through `LvcCanonicalNbt.encodeBlockEntity` on each read; the tag is held by reference and is not copied.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `LvcIntPosition` | World position that owns the block entity. |
| `blockEntity` | `CompoundTag` | Block-entity payload to return when read. |

### Returns
`void`

---

## setEntities

### Signature
```java
void setEntities(LvcChunkCoordinate coordinate, List<LvcChunk.EntityRecord> records)
```

### Description
Stores an immutable `List.copyOf(records)` for the chunk coordinate, so later mutations of the caller's list do not affect the fixture. `entityRecordsInChunk` returns this list, or an empty list when the coordinate was never configured.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Chunk whose entity records are being set. |
| `records` | `List<LvcChunk.EntityRecord>` | Entity records to return for that chunk. |

### Returns
`void`

---

## setUnavailable

### Signature
```java
void setUnavailable(LvcIntPosition pos)
```

### Description
Marks `pos` unreadable: `canReadAt(pos)` starts returning `false`. The mark does not remove any block or block-entity override already stored for the position.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `LvcIntPosition` | Position that capture must consider unavailable. |

### Returns
`void`

---

## blockEntityReadCount

### Signature
```java
int blockEntityReadCount()
```

### Description
Returns how many times `blockEntityNbtAt` has been called, including calls that returned `null`. Tests use it to assert that capture does not re-read block entities more often than expected.

### Parameters
None.

### Returns
`int`  -  the current read counter.

---

## resetBlockEntityReadCount

### Signature
```java
void resetBlockEntityReadCount()
```

### Description
Sets the block-entity read counter back to `0`, so a test can measure reads for one capture phase after setup work.

### Parameters
None.

### Returns
`void`

---

## entityReadCount

### Signature
```java
int entityReadCount()
```

### Description
Returns how many times `entityRecordsInChunk` has been called, including calls that returned an empty list.

### Parameters
None.

### Returns
`int`  -  the current entity read counter.

---

## resetEntityReadCount

### Signature
```java
void resetEntityReadCount()
```

### Description
Sets the entity read counter back to `0`.

### Parameters
None.

### Returns
`void`

---

## canReadAt

### Signature
```java
public boolean canReadAt(LvcIntPosition worldPos)
```

### Description
Implements `LvcWorldReader.canReadAt`: returns `true` unless the position was passed to `setUnavailable`. Capture treats a `false` result as an unloaded position.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | Position to test. |

### Returns
`boolean`  -  `false` only for positions marked unavailable.

---

## blockStateAt

### Signature
```java
public String blockStateAt(LvcIntPosition worldPos)
```

### Description
Implements `LvcWorldReader.blockStateAt`: records `worldPos` in `requestedPositions` and returns the override from `setBlock`, falling back to `defaultBlock`. Recording happens on every call, so the set shows exactly which positions capture sampled.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | Position whose block state is requested. |

### Returns
`String`  -  the configured or default block-state id; never `null` unless `defaultBlock` was `null`.

---

## blockEntityNbtAt

### Signature
```java
public byte[] blockEntityNbtAt(LvcIntPosition worldPos) throws IOException
```

### Description
Implements `LvcWorldReader.blockEntityNbtAt`: increments `blockEntityReadCount`, then returns `null` when no tag was configured for `worldPos` or `LvcCanonicalNbt.encodeBlockEntity(tag)` when one was. The `IOException` is part of the interface contract; this implementation has no failing path of its own.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | Position whose block-entity NBT is requested. |

### Returns
`byte[]`  -  canonical NBT bytes, or `null` when the position has no block entity.

---

## entityRecordsInChunk

### Signature
```java
public List<LvcChunk.EntityRecord> entityRecordsInChunk(LvcChunkCoordinate coordinate, LvcIntPosition origin, BitSet mask, int sizeX, int sizeY, int sizeZ)
```

### Description
Implements `LvcWorldReader.entityRecordsInChunk`: increments `entityReadCount` and returns the records configured for `coordinate`, or an empty list. The `origin`, `mask`, and size arguments are ignored because the fixture returns whole-chunk record lists verbatim.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Chunk whose entity records are requested. |
| `origin` | `LvcIntPosition` | Chunk origin supplied by capture; unused by this fake. |
| `mask` | `BitSet` | Tracked-block mask supplied by capture; unused by this fake. |
| `sizeX` | `int` | Chunk X size; unused by this fake. |
| `sizeY` | `int` | Chunk Y size; unused by this fake. |
| `sizeZ` | `int` | Chunk Z size; unused by this fake. |

### Returns
`List<LvcChunk.EntityRecord>`  -  configured records for the chunk, or an empty list.

---

## See Also

- **Software Detailed Design:** [FakeWorldReader_SDD.md](./FakeWorldReader_SDD.md)
