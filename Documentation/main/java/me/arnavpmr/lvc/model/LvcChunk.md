# LvcChunk

> **Software Detailed Documentation:** [LvcChunk_SDD.md](./LvcChunk_SDD.md)  
> **Source File:** [LvcChunk.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/model/LvcChunk.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcChunk (Constructor)](#lvcchunk-constructor)
- [LvcChunk (Constructor: no entities)](#lvcchunk-constructor-no-entities)
- [fromTrackedBlockStates (default size)](#fromtrackedblockstates-default-size)
- [fromTrackedBlockStates (explicit size)](#fromtrackedblockstates-explicit-size)
- [fromTrackedContent (without entities)](#fromtrackedcontent-without-entities)
- [fromTrackedContent (with entities)](#fromtrackedcontent-with-entities)
- [sizeX](#sizex)
- [sizeY](#sizey)
- [sizeZ](#sizez)
- [volume](#volume)
- [trackedMask](#trackedmask)
- [isTracked](#istracked)
- [trackedCount](#trackedcount)
- [palette](#palette)
- [blockStateIndices](#blockstateindices)
- [blockEntities](#blockentities)
- [entities](#entities)
- [blockStateAtTrackedOrdinal](#blockstateattrackedordinal)
- [validate](#validate)
- [requireTrackedIndex](#requiretrackedindex)
- [requirePositive](#requirepositive)
- [copyMask](#copymask)
- [copyBlockEntities](#copyblockentities)
- [copyEntities](#copyentities)
- [compareBytes](#comparebytes)
- [BlockEntityRecord (record)](#blockentityrecord-record)
- [BlockEntityRecord (Constructor)](#blockentityrecord-constructor)
- [canonicalNbt (BlockEntityRecord)](#canonicalnbt-blockentityrecord)
- [EntityRecord (record)](#entityrecord-record)
- [EntityRecord (Constructor)](#entityrecord-constructor)
- [canonicalNbt (EntityRecord)](#canonicalnbt-entityrecord)
- [See Also](#see-also)


## Usage

`LvcChunk` is an immutable snapshot of one sub-chunk of a site: which local positions are tracked, the block state at each tracked position, and the canonical NBT of the block entities and entities found there. `LvcCaptureSession` builds chunks with `fromTrackedContent` while scanning the world, `LvcChunkCodec` serializes and decodes them, and merge, checkout and schematic code read them back through `LvcTrackedBlockCursor` and `LvcSemanticSchematicBuilder`. Every array and collection is copied on the way in and on the way out, so instances can be handed to background task threads without further synchronization. Callers constructing a chunk directly must supply exactly one block state per tracked bit of the mask, in increasing bit-index order.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChunk.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/model/LvcChunk.java
skinparam packageStyle rectangle

rectangle "LvcChunk.java" <<FileLevel>> as file_LvcChunk {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcChunk {
    component "LvcChunk.java::<b>BlockEntityRecord()</b>" <<FunctionLevel>> as m_1
    component "LvcChunk.java::<b>EntityRecord()</b>" <<FunctionLevel>> as m_2
    component "LvcChunk.java::<b>LvcChunk()</b>" <<FunctionLevel>> as m_3
    component "LvcChunk.java::<b>blockEntities()</b>" <<FunctionLevel>> as m_4
    component "LvcChunk.java::<b>blockStateAtTrackedOrdinal()</b>" <<FunctionLevel>> as m_5
    component "LvcChunk.java::<b>blockStateIndices()</b>" <<FunctionLevel>> as m_6
    component "LvcChunk.java::<b>canonicalNbt()</b>" <<FunctionLevel>> as m_7
    component "LvcChunk.java::<b>compareBytes()</b>" <<FunctionLevel>> as m_8
    component "LvcChunk.java::<b>copyBlockEntities()</b>" <<FunctionLevel>> as m_9
    component "LvcChunk.java::<b>copyEntities()</b>" <<FunctionLevel>> as m_10
    component "LvcChunk.java::<b>copyMask()</b>" <<FunctionLevel>> as m_11
    component "LvcChunk.java::<b>entities()</b>" <<FunctionLevel>> as m_12
    component "LvcChunk.java::<b>fromTrackedBlockStates()</b>" <<FunctionLevel>> as m_13
    component "LvcChunk.java::<b>fromTrackedContent()</b>" <<FunctionLevel>> as m_14
    component "LvcChunk.java::<b>isTracked()</b>" <<FunctionLevel>> as m_15
    component "LvcChunk.java::<b>palette()</b>" <<FunctionLevel>> as m_16
    component "LvcChunk.java::<b>requirePositive()</b>" <<FunctionLevel>> as m_17
    component "LvcChunk.java::<b>requireTrackedIndex()</b>" <<FunctionLevel>> as m_18
    component "LvcChunk.java::<b>sizeX()</b>" <<FunctionLevel>> as m_19
    component "LvcChunk.java::<b>sizeY()</b>" <<FunctionLevel>> as m_20
    component "LvcChunk.java::<b>sizeZ()</b>" <<FunctionLevel>> as m_21
    component "LvcChunk.java::<b>trackedCount()</b>" <<FunctionLevel>> as m_22
    component "LvcChunk.java::<b>trackedMask()</b>" <<FunctionLevel>> as m_23
    component "LvcChunk.java::<b>validate()</b>" <<FunctionLevel>> as m_24
    component "LvcChunk.java::<b>volume()</b>" <<FunctionLevel>> as m_25
  }
}

cloud "compare()" as ext_1
cloud "index()" as ext_2
cloud "of()" as ext_3
cloud "put()" as ext_4

m_1 <--> m_7
m_2 <--> m_7
m_3 <--> m_17
m_3 <--> m_11
m_3 <--> m_25
m_3 <--> m_9
m_3 <--> m_10
m_3 --> m_24
m_8 --> ext_1
m_9 <--> m_1
m_9 --> ext_2
m_9 <--> m_7
m_10 <--> m_2
m_10 <--> m_7
m_10 <--> m_8
m_13 <--> m_14
m_13 --> ext_3
m_14 --> ext_4
m_14 --> m_3
m_18 <--> m_25
m_24 --> m_18
m_24 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcChunk_decomposition_light.puml) · [dark theme](LvcChunk_decomposition_dark.puml)

---

## Fields

- `DEFAULT_SIZE` (`int`)  -  Chunk extent per axis, exactly `16`; every capture path uses it.
- `DEFAULT_VOLUME` (`int`)  -  Number of positions in a default chunk, exactly `DEFAULT_SIZE * DEFAULT_SIZE * DEFAULT_SIZE` (4096).
- `sizeX` (`int`)  -  Extent along X in blocks; strictly positive.
- `sizeY` (`int`)  -  Extent along Y in blocks; strictly positive.
- `sizeZ` (`int`)  -  Extent along Z in blocks; strictly positive.
- `trackedMask` (`BitSet`)  -  Private clone of the tracked-position mask; bit *i* addresses local position *i* in X-fastest order.
- `palette` (`List<String>`)  -  Immutable block-state palette; non-null and non-blank entries.
- `blockStateIndices` (`int[]`)  -  Private palette index per tracked position, ordered by increasing mask bit index; length equals the mask cardinality.
- `blockEntities` (`List<BlockEntityRecord>`)  -  Immutable block-entity records, each anchored to a tracked mask index.
- `entities` (`List<EntityRecord>`)  -  Immutable entity records, sorted by canonical NBT bytes.

---

## LvcChunk (Constructor)

### Signature
```java
public LvcChunk(int sizeX, int sizeY, int sizeZ, BitSet trackedMask, List<String> palette, int[] blockStateIndices,
                    List<BlockEntityRecord> blockEntities, List<EntityRecord> entities)
```

### Description
Canonical constructor: it validates and defensively copies every component. Sizes must be positive, the mask is cloned and rejected when its highest set bit is at or beyond `volume()`, the palette is copied with `List.copyOf`, the index array is cloned, block-entity and entity records are deep-copied (entities additionally sorted by canonical NBT), and `validate()` then cross-checks indices against the mask. Inconsistencies throw `IllegalArgumentException`; null components throw `NullPointerException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sizeX` | `int` | Extent along X; must be greater than zero. |
| `sizeY` | `int` | Extent along Y; must be greater than zero. |
| `sizeZ` | `int` | Extent along Z; must be greater than zero. |
| `trackedMask` | `BitSet` | Tracked positions; copied, and no set bit may reach `sizeX * sizeY * sizeZ`. |
| `palette` | `List<String>` | Block-state strings; copied, entries must be non-blank. |
| `blockStateIndices` | `int[]` | One palette index per tracked position, in increasing mask bit order. |
| `blockEntities` | `List<BlockEntityRecord>` | Block entities inside the chunk; copied and required to sit on tracked positions. |
| `entities` | `List<EntityRecord>` | Non-block entities inside the chunk; copied and sorted by NBT bytes. |

### Returns
`LvcChunk` instance.

---

## LvcChunk (Constructor: no entities)

### Signature
```java
public LvcChunk(int sizeX, int sizeY, int sizeZ, BitSet trackedMask, List<String> palette, int[] blockStateIndices,
                    List<BlockEntityRecord> blockEntities)
```

### Description
Delegates to the canonical constructor with an empty entity list. It lets callers that hold only block states and block entities — tests and block-state-only comparisons — construct a chunk without materializing an empty entity list.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sizeX` | `int` | Extent along X; must be greater than zero. |
| `sizeY` | `int` | Extent along Y; must be greater than zero. |
| `sizeZ` | `int` | Extent along Z; must be greater than zero. |
| `trackedMask` | `BitSet` | Tracked positions; copied. |
| `palette` | `List<String>` | Block-state strings; copied. |
| `blockStateIndices` | `int[]` | One palette index per tracked position. |
| `blockEntities` | `List<BlockEntityRecord>` | Block entities inside the chunk; copied. |

### Returns
`LvcChunk` instance with no entities.

---

## fromTrackedBlockStates (default size)

### Signature
```java
public static LvcChunk fromTrackedBlockStates(BitSet trackedMask, List<String> trackedBlockStates)
```

### Description
Builds a `DEFAULT_SIZE` cube by delegating to the explicit-size overload. `trackedBlockStates` must hold one block state per set bit of `trackedMask`, ordered by increasing bit index; a length mismatch is rejected by the constructor's `validate()`. Integration fixtures and tests use this short form.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `trackedMask` | `BitSet` | Positions to record; the chunk volume is 4096. |
| `trackedBlockStates` | `List<String>` | One block state per tracked position, in mask order. |

### Returns
A 16×16×16 `LvcChunk` without block entities or entities.

---

## fromTrackedBlockStates (explicit size)

### Signature
```java
public static LvcChunk fromTrackedBlockStates(int sizeX, int sizeY, int sizeZ, BitSet trackedMask, List<String> trackedBlockStates)
```

### Description
Builds a block-state-only chunk of the given size by forwarding to `fromTrackedContent` with an empty block-entity list. The mask is interpreted in that same size, so callers changing the extent must also recompute the mask.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sizeX` | `int` | Extent along X. |
| `sizeY` | `int` | Extent along Y. |
| `sizeZ` | `int` | Extent along Z. |
| `trackedMask` | `BitSet` | Positions to record within the given volume. |
| `trackedBlockStates` | `List<String>` | One block state per tracked position, in mask order. |

### Returns
A `LvcChunk` of the requested size without entities.

---

## fromTrackedContent (without entities)

### Signature
```java
public static LvcChunk fromTrackedContent(int sizeX, int sizeY, int sizeZ, BitSet trackedMask, List<String> trackedBlockStates,
                                             List<BlockEntityRecord> blockEntities)
```

### Description
Forwards to the entity-aware overload with `List.of()`. The block-state list must still match the mask cardinality; the delegated `fromTrackedContent` performs palette compaction and construction.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sizeX` | `int` | Extent along X. |
| `sizeY` | `int` | Extent along Y. |
| `sizeZ` | `int` | Extent along Z. |
| `trackedMask` | `BitSet` | Positions to record. |
| `trackedBlockStates` | `List<String>` | One block state per tracked position, in mask order. |
| `blockEntities` | `List<BlockEntityRecord>` | Block entities inside the chunk; copied. |

### Returns
A `LvcChunk` without entities.

---

## fromTrackedContent (with entities)

### Signature
```java
public static LvcChunk fromTrackedContent(int sizeX, int sizeY, int sizeZ, BitSet trackedMask, List<String> trackedBlockStates,
                                             List<BlockEntityRecord> blockEntities, List<EntityRecord> entities)
```

### Description
Compacts `trackedBlockStates` into a palette in first-occurrence order using a `LinkedHashMap`, emitting one palette index per list entry, then constructs the chunk. A null list or null entry throws `NullPointerException`; a list whose length differs from `trackedMask.cardinality()` is rejected by `validate()` with `IllegalArgumentException`. This is the path `LvcCaptureSession` and the merge engine use to rebuild chunks from captured or merged content.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sizeX` | `int` | Extent along X. |
| `sizeY` | `int` | Extent along Y. |
| `sizeZ` | `int` | Extent along Z. |
| `trackedMask` | `BitSet` | Positions to record. |
| `trackedBlockStates` | `List<String>` | One block state per tracked position, in mask order; duplicates share a palette entry. |
| `blockEntities` | `List<BlockEntityRecord>` | Block entities inside the chunk; copied. |
| `entities` | `List<EntityRecord>` | Non-block entities inside the chunk; copied and sorted. |

### Returns
A `LvcChunk` with palette-compacted block states and sorted entities.

---

## sizeX

### Signature
```java
public int sizeX()
```

### Description
Returns the X extent stored at construction. The value is fixed for the lifetime of the instance because the class is final and exposes no mutator, so callers can use it to compute local positions.

### Parameters
None.

### Returns
`int` extent along X.

---

## sizeY

### Signature
```java
public int sizeY()
```

### Description
Returns the Y extent stored at construction. It participates in `volume()` and in the X-fastest local indexing used by `LvcCapturePlanner`.

### Parameters
None.

### Returns
`int` extent along Y.

---

## sizeZ

### Signature
```java
public int sizeZ()
```

### Description
Returns the Z extent stored at construction. Serialization writes the three extents as unsigned shorts, so decoded chunks always expose values in the 0-65535 range.

### Parameters
None.

### Returns
`int` extent along Z.

---

## volume

### Signature
```java
public int volume()
```

### Description
Returns `sizeX * sizeY * sizeZ`, the number of local positions the tracked mask can address. It is recomputed on every call rather than stored, so the value always agrees with the three extents.

### Parameters
None.

### Returns
`int` volume in blocks.

---

## trackedMask

### Signature
```java
public BitSet trackedMask()
```

### Description
Returns a defensive clone of the tracked mask. Bit *i* corresponds to local position *i* in X-fastest order, which is the same index space as `BlockEntityRecord.index` and the index consumed by `isTracked`. Callers may mutate the returned clone freely.

### Parameters
None.

### Returns
A new `BitSet` with the same set bits as the internal mask.

---

## isTracked

### Signature
```java
public boolean isTracked(int index)
```

### Description
Reports whether the local position at `index` is tracked, by reading the internal mask directly (no clone). It performs no explicit bounds check, so a negative index throws `IndexOutOfBoundsException` from `BitSet`; indexes beyond the volume simply read as `false` when they are non-negative.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `index` | `int` | Local position index in X-fastest order; must be non-negative. |

### Returns
`true` when the position is tracked, otherwise `false`.

---

## trackedCount

### Signature
```java
public int trackedCount()
```

### Description
Returns `trackedMask.cardinality()`, the number of tracked positions, which is also the length of the palette-index array and the exclusive upper bound for `blockStateAtTrackedOrdinal`. `validate()` enforces that agreement, so the count can be trusted for indexing.

### Parameters
None.

### Returns
`int` number of tracked positions.

---

## palette

### Signature
```java
public List<String> palette()
```

### Description
Returns the immutable palette. Entries are ordered by first appearance of each block state in the list passed to `fromTrackedContent`, or by the order supplied to the constructor; duplicates were collapsed into one entry. `validate()` guarantees every entry is non-null and non-blank.

### Parameters
None.

### Returns
Unmodifiable `List<String>` of block-state strings.

---

## blockStateIndices

### Signature
```java
public int[] blockStateIndices()
```

### Description
Returns a clone of the palette-index array. Entry *n* is the palette index of the *n*-th tracked position, ordered by increasing mask bit index; the array length therefore always equals `trackedCount()`, and every value indexes a valid palette entry after validation.

### Parameters
None.

### Returns
A new `int[]` with one palette index per tracked position.

---

## blockEntities

### Signature
```java
public List<BlockEntityRecord> blockEntities()
```

### Description
Returns the immutable block-entity list in capture order. Each record's `index` is a tracked mask index, matching `LvcTrackedBlockCursor.blockEntitiesByIndex`, and validation guarantees at most one record per position.

### Parameters
None.

### Returns
Unmodifiable `List<BlockEntityRecord>`.

---

## entities

### Signature
```java
public List<EntityRecord> entities()
```

### Description
Returns the immutable entity list. The constructor sorts it with `compareBytes` on canonical NBT, so the same set of entities always serializes identically regardless of capture order — a requirement for content-addressed object ids.

### Parameters
None.

### Returns
Unmodifiable `List<EntityRecord>` sorted by canonical NBT bytes.

---

## blockStateAtTrackedOrdinal

### Signature
```java
public String blockStateAtTrackedOrdinal(int ordinal)
```

### Description
Resolves the block state for the *ordinal*-th tracked position, i.e. `palette.get(blockStateIndices[ordinal])`. The ordinal is a compact tracked index (0 for the first set bit), not the mask index; `LvcTrackedBlockCursor` supplies matching ordinals. There is no explicit bounds check, so an ordinal outside `[0, trackedCount())` throws `ArrayIndexOutOfBoundsException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ordinal` | `int` | Position in the compact tracked sequence; must be in `[0, trackedCount())`. |

### Returns
The block-state string recorded for that tracked position.

---

## validate

### Signature
```java
private void validate()
```

### Description
Private consistency check run by the constructor after all defensive copies. It rejects an index count that differs from the mask cardinality, palette indexes outside the palette, blank palette entries, block entities whose index is not a tracked position, and duplicate block entities at the same position. Every failure is an `IllegalArgumentException`; entity records are not checked because they carry no position index.

### Parameters
None.

### Returns
`void`

---

## requireTrackedIndex

### Signature
```java
private void requireTrackedIndex(int index, String label)
```

### Description
Private helper used by `validate()` for block entities. It requires `0 <= index < volume()` and a set bit at that position in `trackedMask`; otherwise it throws `IllegalArgumentException` naming the record kind and index. It reads the internal mask directly, so it is only valid after the mask has been copied.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `index` | `int` | Local position index to verify. |
| `label` | `String` | Record kind used in the exception message. |

### Returns
`void`

---

## requirePositive

### Signature
```java
private static int requirePositive(int value, String name)
```

### Description
Private guard applied to the three sizes. A value `<= 0` throws `IllegalArgumentException("<name> must be positive")`; otherwise the value is returned so it can be assigned in the constructor's initializer.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `int` | Candidate extent. |
| `name` | `String` | Component name used in the exception message. |

### Returns
The same `value`, now known to be positive.

---

## copyMask

### Signature
```java
private static BitSet copyMask(BitSet mask, int volume)
```

### Description
Null-checks and clones the tracked mask, then rejects masks whose highest set bit is at or beyond `volume` using `BitSet.length()` (`LVC chunk tracked mask exceeds chunk volume`). It does not pre-size or trim the clone, so the copy may keep a larger capacity while still addressing no position outside the volume.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mask` | `BitSet` | Caller-owned mask; must be non-null. |
| `volume` | `int` | Number of addressable local positions. |

### Returns
A cloned mask with no set bit at or beyond `volume`.

---

## copyBlockEntities

### Signature
```java
private static List<BlockEntityRecord> copyBlockEntities(List<BlockEntityRecord> blockEntities)
```

### Description
Deep-copies each record by constructing a new `BlockEntityRecord(record.index(), record.canonicalNbt())`; the record's own constructor clones the NBT array, and `canonicalNbt()` already handed out a clone, so the chunk never aliases caller arrays. The result is made unmodifiable with `List.copyOf`, which also rejects null elements. A null list fails the initial `Objects.requireNonNull`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntities` | `List<BlockEntityRecord>` | Source records; non-null with non-null elements. |

### Returns
Unmodifiable deep copy of the block-entity list.

---

## copyEntities

### Signature
```java
private static List<EntityRecord> copyEntities(List<EntityRecord> entities)
```

### Description
Deep-copies the entity records and sorts them with `compareBytes` on their canonical NBT, giving a canonical order independent of capture order. The sorted list is made unmodifiable. A null list or null element throws `NullPointerException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entities` | `List<EntityRecord>` | Source records; non-null with non-null elements. |

### Returns
Unmodifiable, byte-sorted deep copy of the entity list.

---

## compareBytes

### Signature
```java
private static int compareBytes(byte[] left, byte[] right)
```

### Description
Compares two byte arrays lexicographically with `Byte.compareUnsigned` per byte and falls back to `Integer.compare` on the lengths when one array is a prefix of the other. Unsigned comparison keeps the ordering stable across platforms, which is what makes entity serialization deterministic.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `left` | `byte[]` | First array; non-null. |
| `right` | `byte[]` | Second array; non-null. |

### Returns
A negative value, zero or a positive value following unsigned lexicographic order.

---

## BlockEntityRecord (record)

### Signature
```java
public record BlockEntityRecord(int index, byte[] canonicalNbt)
```

### Description
Nested record pairing a local position with the canonical NBT of the block entity there. `index` is a tracked mask index in `[0, volume())` — the same index space as the tracked mask and `LvcTrackedBlockCursor` — not the compact tracked ordinal. The record clones its array on construction and on every accessor call, so it is immutable, but the generated record equality compares the array by reference; callers needing value equality must compare `canonicalNbt()` contents themselves.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `index` | `int` | Tracked mask index of the block entity's position. |
| `canonicalNbt` | `byte[]` | Canonical NBT payload; cloned into and out of the record. |

### Returns
`BlockEntityRecord` instance.

---

## BlockEntityRecord (Constructor)

### Signature
```java
public BlockEntityRecord
```

### Description
Compact canonical constructor that rejects a null array with `NullPointerException` and stores a clone, so later mutation of the caller's array cannot change the record. It does not validate the index; that check belongs to the enclosing chunk's `validate()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `index` | `int` | Tracked mask index. |
| `canonicalNbt` | `byte[]` | NBT payload; non-null and cloned. |

### Returns
`BlockEntityRecord` instance.

---

## canonicalNbt (BlockEntityRecord)

### Signature
```java
public byte[] canonicalNbt()
```

### Description
Overridden accessor returning a fresh clone of the stored NBT bytes on every call, so callers cannot mutate the record's state through the returned array. Because the override replaces the implicit accessor, the generated `equals`/`hashCode`/`toString` are unaffected and still use the internal array reference.

### Parameters
None.

### Returns
A new `byte[]` copy of the canonical NBT payload.

---

## EntityRecord (record)

### Signature
```java
public record EntityRecord(byte[] canonicalNbt)
```

### Description
Nested record holding only the canonical NBT of one non-block entity inside the chunk, such as an item frame or armor stand. Position is carried inside the NBT itself, and the chunk keeps records sorted by these bytes so serialization and hashing are deterministic. Like `BlockEntityRecord`, it clones on construction and access, while record equality compares the array by reference.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `canonicalNbt` | `byte[]` | Canonical NBT payload; cloned into and out of the record. |

### Returns
`EntityRecord` instance.

---

## EntityRecord (Constructor)

### Signature
```java
public EntityRecord
```

### Description
Compact canonical constructor that rejects a null array with `NullPointerException` and stores a clone. No positional or NBT validation is performed; entity payloads are produced by the capture readers and treated as opaque bytes by the chunk.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `canonicalNbt` | `byte[]` | NBT payload; non-null and cloned. |

### Returns
`EntityRecord` instance.

---

## canonicalNbt (EntityRecord)

### Signature
```java
public byte[] canonicalNbt()
```

### Description
Overridden accessor returning a fresh clone of the stored entity NBT, matching `BlockEntityRecord`'s defensive contract. It is called by `copyEntities` and by `LvcChunkCodec` when writing the entity section of a chunk object.

### Parameters
None.

### Returns
A new `byte[]` copy of the canonical NBT payload.

---

## See Also

- **Software Detailed Design:** [LvcChunk_SDD.md](./LvcChunk_SDD.md)
