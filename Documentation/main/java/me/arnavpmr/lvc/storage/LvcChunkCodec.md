# LvcChunkCodec

> **Software Detailed Documentation:** [LvcChunkCodec_SDD.md](./LvcChunkCodec_SDD.md)  
> **Source File:** [LvcChunkCodec.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcChunkCodec.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcChunkCodec (Constructor)](#lvcchunkcodec-constructor)
- [encode](#encode)
- [encodeHashContent](#encodehashcontent)
- [encodeStorageBytes](#encodestoragebytes)
- [encodeTrackedContent (LvcChunk)](#encodetrackedcontent-lvcchunk)
- [encodeTrackedBlockStateContent](#encodetrackedblockstatecontent)
- [encodeTrackedContent (LvcChunk, boolean)](#encodetrackedcontent-lvcchunk-boolean)
- [trackedBlockEntities](#trackedblockentities)
- [encodeTrackedBlockEntityContent](#encodetrackedblockentitycontent)
- [trackedInventoryItems](#trackedinventoryitems)
- [projectedItemsFromLegacyItems](#projecteditemsfromlegacyitems)
- [projectedItemsFromComponents](#projecteditemsfromcomponents)
- [projectedComponentItem](#projectedcomponentitem)
- [projectedItem (CompoundTag, int)](#projecteditem-compoundtag-int)
- [projectedItem (int, String, int)](#projecteditem-int-string-int)
- [slot](#slot)
- [canonicalTrackedBlockState](#canonicaltrackedblockstate)
- [decode](#decode)
- [decodeHashContent](#decodehashcontent)
- [readStorageBytes](#readstoragebytes)
- [maskToBytes](#masktobytes)
- [bytesToMask](#bytestomask)
- [writeBlockEntities](#writeblockentities)
- [readBlockEntities](#readblockentities)
- [writeEntities](#writeentities)
- [readEntities](#readentities)
- [writeString](#writestring)
- [readString](#readstring)
- [writeVarUInt](#writevaruint)
- [readVarUInt](#readvaruint)
- [See Also](#see-also)


## Usage

`LvcChunkCodec` is the only serializer for LVC chunk objects: it converts an `LvcChunk` into the hash-content bytes whose SHA-256 is the object id, wraps those bytes in the on-disk storage header, and parses stored bytes back into a chunk. Capture sessions, the semantic merge engine, the commit chunk cache, verification samplers and schematic builders call it statically, normally through [`LvcChunkStore`](./LvcChunkStore.md). The two encodings must not be confused: `encodeHashContent` produces the payload that is hashed, while `encode` and `encodeStorageBytes` produce the payload that is stored. The class is never instantiated and keeps no state, and callers must supply a valid [`LvcChunk`](../model/LvcChunk.md) because the codec writes sizes, mask cardinality and block-entity positions without re-validating them.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChunkCodec.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcChunkCodec.java
skinparam packageStyle rectangle

rectangle "LvcChunkCodec.java" <<FileLevel>> as file_LvcChunkCodec {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcChunkCodec {
    component "LvcChunkCodec.java::<b>LvcChunkCodec()</b>" <<FunctionLevel>> as m_1
    component "LvcChunkCodec.java::<b>ProjectedItem()</b>" <<FunctionLevel>> as m_2
    component "LvcChunkCodec.java::<b>bytesToMask()</b>" <<FunctionLevel>> as m_3
    component "LvcChunkCodec.java::<b>canonicalTrackedBlockState()</b>" <<FunctionLevel>> as m_4
    component "LvcChunkCodec.java::<b>decode()</b>" <<FunctionLevel>> as m_5
    component "LvcChunkCodec.java::<b>decodeHashContent()</b>" <<FunctionLevel>> as m_6
    component "LvcChunkCodec.java::<b>encode()</b>" <<FunctionLevel>> as m_7
    component "LvcChunkCodec.java::<b>encodeHashContent()</b>" <<FunctionLevel>> as m_8
    component "LvcChunkCodec.java::<b>encodeStorageBytes()</b>" <<FunctionLevel>> as m_9
    component "LvcChunkCodec.java::<b>encodeTrackedBlockEntityContent()</b>" <<FunctionLevel>> as m_10
    component "LvcChunkCodec.java::<b>encodeTrackedBlockStateContent()</b>" <<FunctionLevel>> as m_11
    component "LvcChunkCodec.java::<b>encodeTrackedContent()</b>" <<FunctionLevel>> as m_12
    component "LvcChunkCodec.java::<b>maskToBytes()</b>" <<FunctionLevel>> as m_13
    component "LvcChunkCodec.java::<b>projectedComponentItem()</b>" <<FunctionLevel>> as m_14
    component "LvcChunkCodec.java::<b>projectedItem()</b>" <<FunctionLevel>> as m_15
    component "LvcChunkCodec.java::<b>projectedItemsFromComponents()</b>" <<FunctionLevel>> as m_16
    component "LvcChunkCodec.java::<b>projectedItemsFromLegacyItems()</b>" <<FunctionLevel>> as m_17
    component "LvcChunkCodec.java::<b>readBlockEntities()</b>" <<FunctionLevel>> as m_18
    component "LvcChunkCodec.java::<b>readEntities()</b>" <<FunctionLevel>> as m_19
    component "LvcChunkCodec.java::<b>readStorageBytes()</b>" <<FunctionLevel>> as m_20
    component "LvcChunkCodec.java::<b>readString()</b>" <<FunctionLevel>> as m_21
    component "LvcChunkCodec.java::<b>readVarUInt()</b>" <<FunctionLevel>> as m_22
    component "LvcChunkCodec.java::<b>slot()</b>" <<FunctionLevel>> as m_23
    component "LvcChunkCodec.java::<b>trackedBlockEntities()</b>" <<FunctionLevel>> as m_24
    component "LvcChunkCodec.java::<b>trackedInventoryItems()</b>" <<FunctionLevel>> as m_25
    component "LvcChunkCodec.java::<b>writeBlockEntities()</b>" <<FunctionLevel>> as m_26
    component "LvcChunkCodec.java::<b>writeEntities()</b>" <<FunctionLevel>> as m_27
    component "LvcChunkCodec.java::<b>writeString()</b>" <<FunctionLevel>> as m_28
    component "LvcChunkCodec.java::<b>writeVarUInt()</b>" <<FunctionLevel>> as m_29
  }
}

cloud "BlockEntityRecord()" as ext_19
cloud "EntityRecord()" as ext_20
cloud "LvcChunk()" as ext_2
cloud "blockEntities()" as ext_11
cloud "blockStateIndices()" as ext_10
cloud "canonicalNbt()" as ext_22
cloud "contains()" as ext_18
cloud "count()" as ext_25
cloud "decodeUnnamedCompound()" as ext_13
cloud "encodeUnnamed()" as ext_15
cloud "entities()" as ext_12
cloud "fromTrackedContent()" as ext_16
cloud "id()" as ext_24
cloud "index()" as ext_23
cloud "of()" as ext_17
cloud "palette()" as ext_9
cloud "put()" as ext_14
cloud "read()" as ext_1
cloud "readUnsignedVarInt()" as ext_21
cloud "sizeX()" as ext_4
cloud "sizeY()" as ext_5
cloud "sizeZ()" as ext_6
cloud "trackedMask()" as ext_7
cloud "volume()" as ext_8
cloud "write()" as ext_3
cloud "writeUnsignedVarInt()" as ext_26

m_5 <--> m_6
m_5 <--> m_20
m_6 <--> m_3
m_6 <--> m_22
m_6 <--> m_21
m_6 <--> m_18
m_6 <--> m_19
m_6 --> ext_1
m_6 --> ext_2
m_7 <--> m_9
m_7 <--> m_8
m_8 --> ext_3
m_8 --> ext_4
m_8 --> ext_5
m_8 --> ext_6
m_8 <--> m_13
m_8 --> ext_7
m_8 --> ext_8
m_8 --> m_29
m_8 --> ext_9
m_8 --> m_28
m_8 --> ext_10
m_8 --> m_26
m_8 --> ext_11
m_8 --> m_27
m_8 --> ext_12
m_9 --> ext_3
m_10 --> ext_13
m_10 <--> m_25
m_10 --> ext_14
m_10 --> ext_15
m_11 <--> m_12
m_12 --> ext_10
m_12 <--> m_4
m_12 --> ext_9
m_12 <--> m_8
m_12 --> ext_16
m_12 --> ext_4
m_12 --> ext_5
m_12 --> ext_6
m_12 --> ext_7
m_12 <--> m_24
m_12 --> ext_11
m_12 --> ext_17
m_14 <--> m_15
m_15 --> m_2
m_16 --> ext_18
m_16 --> ext_17
m_16 <--> m_14
m_16 --> ext_14
m_16 <--> m_23
m_17 <--> m_15
m_17 <--> m_23
m_17 --> ext_14
m_18 <--> m_22
m_18 --> ext_19
m_19 <--> m_22
m_19 --> ext_20
m_21 <--> m_22
m_22 --> ext_21
m_23 --> ext_18
m_24 <--> m_10
m_24 --> ext_22
m_24 --> ext_19
m_24 --> ext_23
m_25 --> ext_18
m_25 <--> m_17
m_25 <--> m_16
m_25 <--> m_23
m_25 --> ext_24
m_25 --> ext_25
m_26 --> m_29
m_26 --> ext_22
m_26 --> ext_23
m_26 --> ext_3
m_27 --> m_29
m_27 --> ext_22
m_27 --> ext_3
m_28 --> m_29
m_28 --> ext_3
m_29 --> ext_26
@enduml
```

PlantUML sources: [light theme](LvcChunkCodec_decomposition_light.puml) · [dark theme](LvcChunkCodec_decomposition_dark.puml)

---

## Fields

- `STORAGE_MODE` (`String`)  -  Storage-mode label `"raw"`; passed to diagnostics to state that chunk objects are stored uncompressed behind the storage header.
- `STORAGE_MAGIC` (`byte[]`)  -  Private eight-byte prefix `{'L','V','C','C','H','R','1',0}` prepended to stored object bytes; written by `encodeStorageBytes` and consumed by `readStorageBytes`.
- `STORAGE_HEADER_LENGTH` (`int`)  -  `STORAGE_MAGIC.length`, i.e. `8`; the exact number of bytes the storage wrapper adds on top of hash content, so `encode(chunk).length` equals `encodeHashContent(chunk).length + STORAGE_HEADER_LENGTH`.
- `CONTENT_MAGIC` (`byte[]`)  -  Private eight-byte prefix `{'L','V','C','C','H','N','3',0}` at the start of hash content; the `3` marks the current content-format revision and is validated by `decodeHashContent`.

---

## LvcChunkCodec (Constructor)

### Signature
```java
private LvcChunkCodec()
```

### Description
Private no-op constructor that makes the utility class non-instantiable; every operation is a static method.

### Parameters
None.

### Returns
`LvcChunkCodec` instance.

---

## encode

### Signature
```java
public static byte[] encode(LvcChunk chunk) throws IOException
```

### Description
Produces the persisted object bytes by composing `encodeHashContent(chunk)` with `encodeStorageBytes`, so the result is storage magic followed by content magic and the chunk payload. The content bytes are computed first, which means the object id can be derived from the intermediate value with `LvcChunkStore.objectId`. A null chunk fails in `encodeHashContent`'s `Objects.requireNonNull`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunk` | [`LvcChunk`](../model/LvcChunk.md) | Chunk to serialize; must be non-null and already valid (positive sizes, mask cardinality matching `blockStateIndices`). |

### Returns
`byte[]`  -  newly allocated storage-framed object bytes.

---

## encodeHashContent

### Signature
```java
public static byte[] encodeHashContent(LvcChunk chunk) throws IOException
```

### Description
Writes the hash-content form: `CONTENT_MAGIC`, a zero flags short, three size shorts, the packed tracked mask with a 16-bit byte length, the palette count and UTF-8 palette strings, one varuint palette index per tracked cell, then the block-entity and entity sections. Values are taken verbatim from `trackedMask()`, `palette()`, `blockStateIndices()`, `blockEntities()` and `entities()`, so block states are not normalized and the palette numbering is not rebuilt. This is the payload hashed for full object ids, and its length differs from `encode` output by exactly `STORAGE_HEADER_LENGTH`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunk` | [`LvcChunk`](../model/LvcChunk.md) | Chunk to encode; must be non-null. Sizes are written as 16-bit values, so dimensions above 65535 do not round-trip. |

### Returns
`byte[]`  -  newly allocated, unframed hash-content bytes.

---

## encodeStorageBytes

### Signature
```java
public static byte[] encodeStorageBytes(byte[] hashContentBytes) throws IOException
```

### Description
Returns a new array containing `STORAGE_MAGIC` followed by the supplied bytes. It does not validate that the payload starts with `CONTENT_MAGIC` and does not hash it, so it is a pure framing helper; the caller is responsible for passing hash content.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `hashContentBytes` | `byte[]` | Complete hash-content payload to frame; must be non-null. |

### Returns
`byte[]`  -  storage magic plus a copy of the content bytes.

---

## encodeTrackedContent (LvcChunk)

### Signature
```java
public static byte[] encodeTrackedContent(LvcChunk chunk) throws IOException
```

### Description
Builds the tracked-view payload by delegating to the private `encodeTrackedContent(chunk, true)`, so block states are normalized and block entities are reduced to their projected inventory while entities are dropped. This is the payload whose SHA-256 becomes a tracked hash, used by capture and by `LvcSemanticRepository` when recomputing tracked hashes from full objects.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunk` | [`LvcChunk`](../model/LvcChunk.md) | Chunk to project and encode; must be non-null and valid. |

### Returns
`byte[]`  -  unframed hash content of the rebuilt tracked chunk.

---

## encodeTrackedBlockStateContent

### Signature
```java
public static byte[] encodeTrackedBlockStateContent(LvcChunk chunk) throws IOException
```

### Description
Delegates to `encodeTrackedContent(chunk, false)`, producing a tracked view of block states only; block entities and entities are omitted instead of being projected. `LvcSemanticRepository.computeTrackedHashesFromFullObjects` selects it when tracked hashes must ignore container contents.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunk` | [`LvcChunk`](../model/LvcChunk.md) | Chunk to project and encode; must be non-null and valid. |

### Returns
`byte[]`  -  unframed hash content with an empty block-entity list and no entities.

---

## encodeTrackedContent (LvcChunk, boolean)

### Signature
```java
private static byte[] encodeTrackedContent(LvcChunk chunk, boolean includeBlockEntities) throws IOException
```

### Description
Shared implementation: it maps every entry of `chunk.blockStateIndices()` through `canonicalTrackedBlockState`, optionally replaces the block-entity list with `trackedBlockEntities(...)`, rebuilds a chunk with `LvcChunk.fromTrackedContent` and delegates to `encodeHashContent`. The rebuild re-deduplicates the palette in first-occurrence order and revalidates sizes, mask cardinality and block-entity positions, so two chunks with equal tracked content encode to identical bytes regardless of their original palette layout. `includeBlockEntities` controls only the `Items` projection; entity records are always discarded.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunk` | [`LvcChunk`](../model/LvcChunk.md) | Source chunk; must be non-null. |
| `includeBlockEntities` | `boolean` | `true` to include projected inventory block entities, `false` to omit all block entities. |

### Returns
`byte[]`  -  unframed hash content of the rebuilt tracked chunk.

---

## trackedBlockEntities

### Signature
```java
private static List<LvcChunk.BlockEntityRecord> trackedBlockEntities(List<LvcChunk.BlockEntityRecord> blockEntities) throws IOException
```

### Description
Projects each record through `encodeTrackedBlockEntityContent`, keeping the original tracked `index()` and substituting the inventory-only NBT. Records that project to `null` (no reportable items) are dropped, so empty containers never appear in tracked content. Decode and encode failures propagate as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntities` | `List<LvcChunk.BlockEntityRecord>` | Full canonical block-entity records from the source chunk. |

### Returns
`List<LvcChunk.BlockEntityRecord>`  -  projected records in their original order, without entries that have no items.

---

## encodeTrackedBlockEntityContent

### Signature
```java
@Nullable
public static byte[] encodeTrackedBlockEntityContent(byte[] canonicalNbt) throws IOException
```

### Description
Decodes the canonical unnamed NBT blob with `LvcCanonicalNbt.decodeUnnamedCompound`, projects its inventory via `trackedInventoryItems`, and re-encodes a fresh compound containing only an `Items` list. The result ignores every other block-entity field (custom names, timers, item NBT), which makes tracked comparison stable; callers such as `LvcRemoteSparseTargetPlanner` and `LvcTrackedBlockEntityPayload` compare these bytes directly. Returns `null` when no item passes the projection filter.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `canonicalNbt` | `byte[]` | Unnamed canonical NBT of one block entity; must be non-null and contain a compound tag. |

### Returns
`byte[]`  -  canonical NBT of a compound holding only `Items`, or `null` when the block entity has no reportable items.

---

## trackedInventoryItems

### Signature
```java
private static ListTag trackedInventoryItems(CompoundTag blockEntity)
```

### Description
Chooses the inventory representation: when the compound contains an `Items` key it parses legacy item entries, otherwise it reads the component form from `components`. The returned `ListTag` holds new compounds with exactly the `slot`, `id` and `count` keys, ordered by ascending slot because the underlying projection uses a `TreeMap`; an empty list means nothing is verifier-visible.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntity` | `CompoundTag` | Decoded canonical block-entity compound; not modified. |

### Returns
`ListTag`  -  projected item list, possibly empty.

---

## projectedItemsFromLegacyItems

### Signature
```java
private static List<ProjectedItem> projectedItemsFromLegacyItems(ListTag itemTags)
```

### Description
Iterates the legacy `Items` entries, reads each slot from the `Slot` byte through `slot(...)` and projects the entry with `projectedItem(CompoundTag, int)`. Accepted items are collected in a `TreeMap` keyed by slot, so a repeated slot keeps the last entry and the returned immutable list is slot-sorted; invalid entries are silently skipped.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `itemTags` | `ListTag` | Legacy item list; non-compound elements are read as empty compounds and therefore rejected. |

### Returns
`List<ProjectedItem>`  -  accepted items sorted by slot; may be empty.

---

## projectedItemsFromComponents

### Signature
```java
private static List<ProjectedItem> projectedItemsFromComponents(CompoundTag blockEntity)
```

### Description
Requires a `components` compound and then a `minecraft:container` list, falling back to the plain `container` key; a missing or non-list container yields an empty list. Each element supplies an integer `slot` (default `-1`) and an `item` tag normalized by `projectedComponentItem`, and the results are deduplicated by slot like the legacy path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntity` | `CompoundTag` | Decoded canonical block-entity compound that has no legacy `Items` key. |

### Returns
`List<ProjectedItem>`  -  accepted component items sorted by slot; may be empty.

---

## projectedComponentItem

### Signature
```java
@Nullable
private static ProjectedItem projectedComponentItem(@Nullable Tag itemTag, int slot)
```

### Description
Normalizes one component entry: a compound tag is read with `projectedItem(CompoundTag, int)`, any other non-null tag is read with `asString()` (empty when it is not a string) and paired with count 1, and `null` becomes an empty id. The tuple then passes through `projectedItem(int, String, int)`, so air, blank ids, negative slots and non-positive counts all return `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `itemTag` | `Tag` | `item` value of a container slot; may be `null`. |
| `slot` | `int` | Container slot index; negative values are rejected. |

### Returns
`ProjectedItem`  -  accepted projection, or `null` when the entry is not reportable.

---

## projectedItem (CompoundTag, int)

### Signature
```java
@Nullable
private static ProjectedItem projectedItem(CompoundTag item, int slot)
```

### Description
Reads the item id from `id` (default `""`) and the stack size from `count`, falling back to the legacy `Count` key and then to `1`. It applies no filtering itself and delegates acceptance to `projectedItem(int, String, int)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `item` | `CompoundTag` | Item compound from either the legacy or the component schema. |
| `slot` | `int` | Slot index carried over from the enclosing entry. |

### Returns
`ProjectedItem`  -  accepted projection, or `null` when the tuple is rejected.

---

## projectedItem (int, String, int)

### Signature
```java
@Nullable
private static ProjectedItem projectedItem(int slot, String id, int count)
```

### Description
Holds the single acceptance rule for inventory projection: reject a negative slot, a blank id, `"minecraft:air"` and a count of zero or less; otherwise create the private `ProjectedItem` record. Keeping the rule in one method is what makes legacy and component inventories produce identical tracked bytes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `slot` | `int` | Container slot index. |
| `id` | `String` | Item identifier such as `"minecraft:stone"`. |
| `count` | `int` | Stack size; must be positive. |

### Returns
`ProjectedItem`  -  accepted projection, or `null` when filtered out.

---

## slot

### Signature
```java
private static int slot(CompoundTag tag, String key)
```

### Description
Returns `-1` when `tag` does not contain `key`; otherwise reads the value as a byte and widens it with `Byte.toUnsignedInt`, because legacy NBT stores slot numbers as signed bytes. The `-1` sentinel is what causes `projectedItem` to reject entries without a usable slot.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `tag` | `CompoundTag` | Legacy item compound. |
| `key` | `String` | Slot key to read, normally `"Slot"`. |

### Returns
`int`  -  slot in `0..255`, or `-1` when the key is absent.

---

## canonicalTrackedBlockState

### Signature
```java
public static String canonicalTrackedBlockState(String blockState)
```

### Description
Folds the two air variants onto plain air: `"minecraft:cave_air"` and `"minecraft:void_air"` both return `"minecraft:air"`, and every other string is returned unchanged. It is applied on both sides of tracked comparisons so an air variant cannot cause a false mismatch.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockState` | `String` | Block-state string; must be non-null. |

### Returns
`String`  -  canonical tracked state, either the input itself or `"minecraft:air"`.

---

## decode

### Signature
```java
public static LvcChunk decode(byte[] bytes) throws IOException
```

### Description
Strips the storage header with `readStorageBytes` and delegates to `decodeHashContent`. Structural problems throw `IOException`, whereas semantic problems detected by the `LvcChunk` constructor (out-of-range palette index, untracked or duplicate block-entity position, zero size) surface as `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `bytes` | `byte[]` | Complete stored object bytes, including `STORAGE_MAGIC`; must be non-null. |

### Returns
[`LvcChunk`](../model/LvcChunk.md)  -  fully validated chunk reconstructed from the payload.

---

## decodeHashContent

### Signature
```java
private static LvcChunk decodeHashContent(byte[] bytes) throws IOException
```

### Description
Validates `CONTENT_MAGIC`, rejects non-zero flags, reads the three unsigned-short sizes, recomputes the volume, and enforces that the mask byte length is exactly `(volume + 7) / 8`. It then reads the packed mask, the palette, exactly `trackedMask.cardinality()` varuint indices, the block entities and the entities, and finally rejects any trailing byte. Stream-declared counts are used to pre-size lists, so corrupt input can cause a very large allocation before the payload is fully checked; overflow of the size product throws `ArithmeticException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `bytes` | `byte[]` | Unframed hash-content payload beginning with `CONTENT_MAGIC`. |

### Returns
[`LvcChunk`](../model/LvcChunk.md)  -  decoded chunk; construction performs the remaining semantic validation.

---

## readStorageBytes

### Signature
```java
private static byte[] readStorageBytes(byte[] bytes) throws IOException
```

### Description
Requires the input to be longer than `STORAGE_MAGIC` (a bare header is rejected) and compares the first eight bytes against the magic, throwing `IOException("Invalid LVC chunk storage magic")` on mismatch. On success it returns a copy of everything after the header and never mutates the input.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `bytes` | `byte[]` | Stored object bytes to unframe. |

### Returns
`byte[]`  -  copy of the hash-content payload with the storage header removed.

---

## maskToBytes

### Signature
```java
static byte[] maskToBytes(BitSet mask, int volume)
```

### Description
Packs a tracked mask into `(volume + 7) / 8` bytes, mapping bit `index` to `1 << (index & 7)` of byte `index >> 3` (least-significant-bit-first). A set bit at or beyond `volume` throws `IllegalArgumentException("LVC chunk tracked mask exceeds chunk volume")`, which is the write-side guard against oversized masks.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mask` | `BitSet` | Tracked positions; must not contain bits at or above `volume`. |
| `volume` | `int` | Chunk volume used to size the array and bound the mask. |

### Returns
`byte[]`  -  newly allocated packed mask of length `(volume + 7) / 8`.

---

## bytesToMask

### Signature
```java
static BitSet bytesToMask(byte[] bytes, int volume) throws IOException
```

### Description
Verifies that the array length equals `(volume + 7) / 8` and sets bits `0..volume-1` that are on in the packed bytes; bits above `volume` in the last byte are ignored. A wrong length throws `IOException("Invalid LVC chunk tracked mask byte length")`, and the returned `BitSet` never aliases the input.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `bytes` | `byte[]` | Packed mask bytes read from the stream. |
| `volume` | `int` | Expected chunk volume in cells. |

### Returns
`BitSet`  -  newly allocated mask restricted to `volume` bits.

---

## writeBlockEntities

### Signature
```java
private static void writeBlockEntities(DataOutputStream out, List<LvcChunk.BlockEntityRecord> blockEntities) throws IOException
```

### Description
Writes the record count as a varuint, then each record as a 16-bit tracked index, a varuint NBT byte length and the NBT bytes. The index goes through `writeShort`, so only the low 16 bits are representable and chunk volumes above 65536 do not round-trip; the NBT blobs are emitted verbatim.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `out` | `DataOutputStream` | Destination stream positioned at the block-entity section. |
| `blockEntities` | `List<LvcChunk.BlockEntityRecord>` | Records to write, in chunk order. |

### Returns
`void`

---

## readBlockEntities

### Signature
```java
private static List<LvcChunk.BlockEntityRecord> readBlockEntities(DataInputStream in) throws IOException
```

### Description
Reads the varuint count, then per record an unsigned-short index, a varuint NBT length and exactly that many bytes; a short read throws `EOFException("Unexpected end of LVC block entity payload")`. Duplicate or untracked positions are not detected here and are rejected later by the `LvcChunk` constructor.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `in` | `DataInputStream` | Stream positioned at the block-entity section. |

### Returns
`List<LvcChunk.BlockEntityRecord>`  -  records in stream order; may be empty.

---

## writeEntities

### Signature
```java
private static void writeEntities(DataOutputStream out, List<LvcChunk.EntityRecord> entities) throws IOException
```

### Description
Writes the entity count as a varuint and then each canonical NBT blob with a varuint byte-length prefix. Entities carry no position field; their canonical bytes are their identity, and `LvcChunk` sorts them by those bytes when it is constructed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `out` | `DataOutputStream` | Destination stream positioned at the entity section. |
| `entities` | `List<LvcChunk.EntityRecord>` | Entity records to write, already in chunk order. |

### Returns
`void`

---

## readEntities

### Signature
```java
private static List<LvcChunk.EntityRecord> readEntities(DataInputStream in) throws IOException
```

### Description
Reads the varuint count and then that many length-prefixed NBT blobs, each requiring exactly the declared number of bytes; truncation throws `EOFException("Unexpected end of LVC entity payload")`. Records are returned in stream order without positional metadata.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `in` | `DataInputStream` | Stream positioned at the entity section. |

### Returns
`List<LvcChunk.EntityRecord>`  -  entity records in stream order; may be empty.

---

## writeString

### Signature
```java
private static void writeString(DataOutputStream out, String value) throws IOException
```

### Description
Encodes `value` as UTF-8, writes its byte length as a varuint and then the bytes; there is no character-count prefix and no modified UTF-8. The byte array is materialized before anything is written, so a null value fails before the stream is touched.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `out` | `DataOutputStream` | Destination stream. |
| `value` | `String` | Palette entry to encode; must be non-null. |

### Returns
`void`

---

## readString

### Signature
```java
private static String readString(DataInputStream in) throws IOException
```

### Description
Reads a varuint byte length, then exactly that many bytes decoded with `StandardCharsets.UTF_8`. A premature end of stream throws `EOFException("Unexpected end of LVC chunk string")`; no separate length cap is enforced.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `in` | `DataInputStream` | Stream positioned at a length-prefixed string. |

### Returns
`String`  -  decoded palette entry.

---

## writeVarUInt

### Signature
```java
private static void writeVarUInt(DataOutputStream out, int value) throws IOException
```

### Description
Delegates to `LvcBinaryIO.writeUnsignedVarInt`, which emits seven bits per byte, low group first, with the high bit marking continuation. Negative values are rejected there with `IllegalArgumentException`; all call sites pass counts, byte lengths or palette indices.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `out` | `DataOutputStream` | Destination stream. |
| `value` | `int` | Non-negative value to encode. |

### Returns
`void`

---

## readVarUInt

### Signature
```java
private static int readVarUInt(DataInputStream in) throws IOException
```

### Description
Delegates to `LvcBinaryIO.readUnsignedVarInt` with the payload label `"LVC chunk"`, so an overlong encoding throws `IOException("LVC chunk varuint is too long")`. It is used for every count, string length, NBT length and palette index in the content format.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `in` | `DataInputStream` | Stream positioned at a varuint field. |

### Returns
`int`  -  decoded non-negative value.

---

## See Also

- **Software Detailed Design:** [LvcChunkCodec_SDD.md](./LvcChunkCodec_SDD.md)
