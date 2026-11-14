# LvcChunk — Software Detailed Design

> **API Documentation:** [LvcChunk.md](./LvcChunk.md)  
> **Source File:** [LvcChunk.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/model/LvcChunk.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. Constructor (no entities)](#6-constructor-no-entities)
- [7. `fromTrackedBlockStates()` (default size)](#7-fromtrackedblockstates-default-size)
- [8. `fromTrackedBlockStates()` (explicit size)](#8-fromtrackedblockstates-explicit-size)
- [9. `fromTrackedContent()` (without entities)](#9-fromtrackedcontent-without-entities)
- [10. `fromTrackedContent()` (with entities)](#10-fromtrackedcontent-with-entities)
- [11. `sizeX()`](#11-sizex)
- [12. `sizeY()`](#12-sizey)
- [13. `sizeZ()`](#13-sizez)
- [14. `volume()`](#14-volume)
- [15. `trackedMask()`](#15-trackedmask)
- [16. `isTracked()`](#16-istracked)
- [17. `trackedCount()`](#17-trackedcount)
- [18. `palette()`](#18-palette)
- [19. `blockStateIndices()`](#19-blockstateindices)
- [20. `blockEntities()`](#20-blockentities)
- [21. `entities()`](#21-entities)
- [22. `blockStateAtTrackedOrdinal()`](#22-blockstateattrackedordinal)
- [23. `validate()`](#23-validate)
- [24. `requireTrackedIndex()`](#24-requiretrackedindex)
- [25. `requirePositive()`](#25-requirepositive)
- [26. `copyMask()`](#26-copymask)
- [27. `copyBlockEntities()`](#27-copyblockentities)
- [28. `copyEntities()`](#28-copyentities)
- [29. `compareBytes()`](#29-comparebytes)
- [30. `BlockEntityRecord` (record)](#30-blockentityrecord-record)
- [31. `BlockEntityRecord()` (constructor)](#31-blockentityrecord-constructor)
- [32. `canonicalNbt()` (BlockEntityRecord)](#32-canonicalnbt-blockentityrecord)
- [33. `EntityRecord` (record)](#33-entityrecord-record)
- [34. `EntityRecord()` (constructor)](#34-entityrecord-constructor)
- [35. `canonicalNbt()` (EntityRecord)](#35-canonicalnbt-entityrecord)


## Usage

`LvcChunk` is created by the capture pipeline on the task-scheduler thread that executes `LvcCaptureSession.captureChunk`, decoded by `LvcChunkCodec` inside merge, checkout and scan tasks, and read by the schematic builder. Its lifecycle is short and value-like: it is built from one chunk's worth of world data, encoded to a hash/content object pair, and then either discarded or kept by a merge result. Because every component is copied into unmodifiable form, an instance can cross from a background task to the client thread without locking, and its canonical ordering of entities is what allows identical content to produce identical object ids.

---

## 1. Overview

`LvcChunk` stores the semantic content of one sub-chunk of a site. Tracked positions are a `BitSet` over local indexes in X-fastest order; the block state of each tracked position is stored indirectly as a palette index in a compact array whose *n*-th entry belongs to the *n*-th set bit. Block entities and entities are stored as canonical NBT byte arrays, which keeps the model independent of Minecraft classes so codecs and tests can round-trip chunks without a world. The class is the unit of content addressing: `LvcChunkCodec` serializes these fields, `LvcChunkStore` hashes the bytes, and the manifest stores one hash per chunk key.

The invariants it protects are: sizes are positive; no tracked bit lies outside the volume; palette entries are non-blank; there is exactly one palette index per tracked position and every index references the palette; block entities sit on tracked positions with no duplicates; and entities are in canonical byte order. All of this is enforced in the constructor via `validate()`, so any constructed instance is internally consistent and downstream code can index without re-checking. The nested records `BlockEntityRecord` and `EntityRecord` are the two content-carrying value types and are documented separately below.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChunk.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.model;
```

```java
import java.util.ArrayList;
import java.util.BitSet;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
```

- `java.util.BitSet`  -  tracked-position mask, copied in and out of the model.
- `java.util.ArrayList`, `java.util.LinkedHashMap`  -  palette construction in `fromTrackedContent` and the mutable copies built by the copy helpers.
- `java.util.HashSet`, `java.util.Set`  -  duplicate block-entity detection in `validate()`.
- `java.util.List`, `java.util.Map`  -  palette, record lists and the palette lookup map type.
- `java.util.Objects`  -  null guards for the constructor and the copy helpers.

There is no Minecraft, Gson or JGit dependency: the model is plain Java, and NBT is handled as opaque `byte[]` so serialization concerns stay in `me.arnavpmr.lvc.storage`.

---

## 3. Class Declaration

```java
public final class LvcChunk
{
```

A `public final` class with no superclass and no interfaces. Finality is load-bearing: every field is `private final` and the constructor is the only mutation point, so subclasses cannot expose or modify the internal state, and defensive copies in the accessors give callers value semantics.

---

## 4. Instance Fields

```java
public static final int DEFAULT_SIZE;
public static final int DEFAULT_VOLUME;
private final int sizeX;
private final int sizeY;
private final int sizeZ;
private final BitSet trackedMask;
private final List<String> palette;
private final int[] blockStateIndices;
private final List<BlockEntityRecord> blockEntities;
private final List<EntityRecord> entities;
```

| Field | Type | Description |
|-------|------|-------------|
| `DEFAULT_SIZE` | `int` | Constant `16`, the chunk extent per axis used by every capture path. |
| `DEFAULT_VOLUME` | `int` | Constant `DEFAULT_SIZE * DEFAULT_SIZE * DEFAULT_SIZE` (4096), the default mask capacity. |
| `sizeX` | `int` | X extent, positive and final. |
| `sizeY` | `int` | Y extent, positive and final. |
| `sizeZ` | `int` | Z extent, positive and final. |
| `trackedMask` | `BitSet` | Private clone; never handed out directly, only through `trackedMask()`. |
| `palette` | `List<String>` | Unmodifiable `List.copyOf` copy of the supplied palette. |
| `blockStateIndices` | `int[]` | Private clone of the palette-index array; exposed only as a clone. |
| `blockEntities` | `List<BlockEntityRecord>` | Unmodifiable deep copy; one record per block-entity position. |
| `entities` | `List<EntityRecord>` | Unmodifiable deep copy sorted by canonical NBT bytes. |

---

## 5. Constructor

```java
public LvcChunk(int sizeX, int sizeY, int sizeZ, BitSet trackedMask, List<String> palette, int[] blockStateIndices,
                    List<BlockEntityRecord> blockEntities, List<EntityRecord> entities)
```

Initialization runs in a fixed order: the three sizes pass through `requirePositive`, the mask through `copyMask` (which is why the volume used for the bounds check is already valid), the palette through `List.copyOf`, the index array through `clone()`, and both record lists through the deep-copy helpers, with entities additionally sorted. Only after all fields are assigned does the constructor call `validate()`, so the cross-field checks (index count vs. mask cardinality, block-entity positions) operate on the final defensive copies. A failure leaves no partially initialized object visible, and exceptions are `IllegalArgumentException` for semantic problems or `NullPointerException` for null components.

---

## 6. Constructor (no entities)

```java
public LvcChunk(int sizeX, int sizeY, int sizeZ, BitSet trackedMask, List<String> palette, int[] blockStateIndices,
                    List<BlockEntityRecord> blockEntities)
```

Delegates to the canonical constructor with `List.of()` for entities. It exists so callers that hold only block-state and block-entity data — integration tests and block-state-only comparisons — do not need to materialize an empty list. All validation still runs in the canonical constructor.

---

## 7. `fromTrackedBlockStates()` (default size)

```java
public static LvcChunk fromTrackedBlockStates(BitSet trackedMask, List<String> trackedBlockStates)
```

Delegates to `fromTrackedBlockStates(DEFAULT_SIZE, DEFAULT_SIZE, DEFAULT_SIZE, trackedMask, trackedBlockStates)`. It fixes the extent at 16 per axis, which is what capture uses; any bit set at or beyond index 4096 is rejected later by `copyMask`. The method is a convenience for fixtures rather than a capture entry point.

---

## 8. `fromTrackedBlockStates()` (explicit size)

```java
public static LvcChunk fromTrackedBlockStates(int sizeX, int sizeY, int sizeZ, BitSet trackedMask, List<String> trackedBlockStates)
```

Delegates to `fromTrackedContent` with an empty block-entity list, so the chunk is block-state-only. The mask is not rescaled: callers that change the extent must build the mask in that same local index space. Palette compaction and validation happen in the delegate.

---

## 9. `fromTrackedContent()` (without entities)

```java
public static LvcChunk fromTrackedContent(int sizeX, int sizeY, int sizeZ, BitSet trackedMask, List<String> trackedBlockStates,
                                             List<BlockEntityRecord> blockEntities)
```

Delegates to the entity-aware overload with `List.of()`. It keeps the call sites that predate entity tracking source-compatible while routing through the same palette-compaction code, so palette order and validation behaviour cannot diverge between the two factories.

---

## 10. `fromTrackedContent()` (with entities)

```java
public static LvcChunk fromTrackedContent(int sizeX, int sizeY, int sizeZ, BitSet trackedMask, List<String> trackedBlockStates,
                                             List<BlockEntityRecord> blockEntities, List<EntityRecord> entities)
```

The main factory. It null-checks the block-state list, allocates an index array of the same length, and walks the list once: for each state it looks up a `LinkedHashMap` palette, appending a new entry when the state is first seen, and records the resulting index. The map's key order becomes the palette, so palette numbering is first-occurrence order and identical inputs always produce identical palettes. It then constructs the chunk, where `validate()` enforces that the list length equals `trackedMask.cardinality()` — a mismatch means the caller skipped or added a tracked position and is rejected rather than silently shifted.

---

## 11. `sizeX()`

```java
public int sizeX()
```

Returns the final `sizeX` field. The value is used by `LvcCapturePlanner.projectPosition` and `LvcTrackedBlockCursor` to convert mask indexes back into local coordinates, so it must agree with the mask's index space; the constructor's positive-size rule guarantees it is usable as a divisor.

---

## 12. `sizeY()`

```java
public int sizeY()
```

Returns the final `sizeY` field. Along with `sizeX` it defines the X-fastest local index formula `x + sizeX * (y + sizeY * z)` shared with `LvcCapturePlanner.index`, which is why the model exposes extents instead of a single volume.

---

## 13. `sizeZ()`

```java
public int sizeZ()
```

Returns the final `sizeZ` field. `LvcChunkCodec` writes the extents as unsigned shorts, so values above 65535 would not round-trip; capture only ever passes `DEFAULT_SIZE`.

---

## 14. `volume()`

```java
public int volume()
```

Multiplies the three extents on each call. It is the upper bound used by `requireTrackedIndex` and the value compared against `BitSet.length()` in `copyMask`, so it must be computed from validated positive sizes (it is). The multiplication is plain `int` arithmetic with no overflow check in this class; real extents are tiny (capture uses 16), and `LvcChunkCodec.decode` independently rejects headers whose volume overflows via `Math.multiplyExact`.

---

## 15. `trackedMask()`

```java
public BitSet trackedMask()
```

Returns `(BitSet) trackedMask.clone()`. The defensive copy matters because `BitSet` is mutable and callers such as codecs iterate it: returning the field would let a caller clear bits and desynchronize the mask from the palette-index array. The returned clone preserves bit positions but not necessarily the internal capacity, which is irrelevant to all consumers.

---

## 16. `isTracked()`

```java
public boolean isTracked(int index)
```

Reads the internal mask directly, without cloning, for a single-position query. `BitSet.get` throws `IndexOutOfBoundsException` for a negative index and returns `false` for non-negative indexes beyond the capacity, so callers must pass a local index; no clamp to `volume()` is applied. Integration tests use it to assert exactly which positions a capture recorded.

---

## 17. `trackedCount()`

```java
public int trackedCount()
```

Returns `trackedMask.cardinality()`, recomputed by `BitSet` on each call. It is the contract that ties the three representations together: `validate()` requires `blockStateIndices.length == trackedCount()`, and `blockStateAtTrackedOrdinal` accepts ordinals below it. Callers that iterate tracked content use it as the loop bound.

---

## 18. `palette()`

```java
public List<String> palette()
```

Returns the stored palette, which is already an unmodifiable `List.copyOf` from the constructor. Because the list is immutable, no clone is needed. Its order is first-occurrence order from `fromTrackedContent`, and `validate()` guarantees every entry is non-null and non-blank; indices returned by `blockStateIndices()` are valid positions in this list.

---

## 19. `blockStateIndices()`

```java
public int[] blockStateIndices()
```

Returns `blockStateIndices.clone()`. Each element is a palette index for one tracked position, in increasing mask bit order, so the array is the bridge between the sparse mask and the compact tracked ordinal used by `blockStateAtTrackedOrdinal` and `LvcTrackedBlockCursor`. Cloning is required because `LvcChunkCodec` iterates the array and callers may sort or otherwise modify their copy.

---

## 20. `blockEntities()`

```java
public List<BlockEntityRecord> blockEntities()
```

Returns the unmodifiable list built by `copyBlockEntities`. Record `index()` values are tracked mask indexes — the same space as `trackedMask` bits — which lets `LvcTrackedBlockCursor.blockEntitiesByIndex` build a lookup without a second translation. Ordering is the caller's capture order; `validate()` guarantees uniqueness per position but does not sort, because block entities serialize with their explicit index.

---

## 21. `entities()`

```java
public List<EntityRecord> entities()
```

Returns the unmodifiable list built by `copyEntities`, which sorts records by `compareBytes` on canonical NBT. Canonical ordering is a functional requirement, not a nicety: `LvcChunkCodec.encodeHashContent` writes entities in list order and the object id is a hash of those bytes, so two chunks with the same entities captured in different orders must produce the same id. Records carry no index; position lives inside the NBT.

---

## 22. `blockStateAtTrackedOrdinal()`

```java
public String blockStateAtTrackedOrdinal(int ordinal)
```

Resolves `palette.get(blockStateIndices[ordinal])` in one step. The ordinal is the compact tracked index supplied by `LvcTrackedBlockCursor.Position.trackedOrdinal()`; the mask index of the same block is a different number and must not be passed here. There is no explicit range check, so a negative or too-large ordinal throws `ArrayIndexOutOfBoundsException`; the palette lookup itself cannot fail because `validate()` checked every index.

---

## 23. `validate()`

```java
private void validate()
```

Private consistency pass called at the end of the canonical constructor. It first compares `blockStateIndices.length` with `trackedMask.cardinality()` and rejects a mismatch, then checks every index against the palette size, then rejects null/blank palette entries. Finally it walks the block entities: each index must satisfy `requireTrackedIndex`, and a `HashSet` rejects duplicates. Entity records are deliberately not inspected. Failures are `IllegalArgumentException` with a message naming the violated rule and value.

---

## 24. `requireTrackedIndex()`

```java
private void requireTrackedIndex(int index, String label)
```

Private positional guard used only by `validate()`. It combines the range check (`index >= 0 && index < volume()`) with a mask lookup so that a block entity on an untracked position is rejected, and throws `IllegalArgumentException` including the label and index. It reads `trackedMask` directly rather than calling the cloning accessor, which keeps validation allocation-free.

---

## 25. `requirePositive()`

```java
private static int requirePositive(int value, String name)
```

Private static guard used for the three extents. It throws `IllegalArgumentException(name + " must be positive")` for values `<= 0` and returns the value otherwise, which lets the constructor assign fields without a separate validation block. The name is the field identifier (`sizeX`, `sizeY`, `sizeZ`), so failures point at the offending axis.

---

## 26. `copyMask()`

```java
private static BitSet copyMask(BitSet mask, int volume)
```

Null-checks the mask, clones it, and compares `copy.length()` — the index of the highest set bit plus one — against `volume`, throwing `LVC chunk tracked mask exceeds chunk volume` when a bit lies outside the chunk. Using `length()` rather than capacity means a large-capacity but sparse mask is accepted, which is what capture produces (`new BitSet(volume)`). The clone is returned, so the caller's mask can be reused.

---

## 27. `copyBlockEntities()`

```java
private static List<BlockEntityRecord> copyBlockEntities(List<BlockEntityRecord> blockEntities)
```

Deep-copies each record with `new BlockEntityRecord(record.index(), record.canonicalNbt())`. That call chain clones the array twice (once in the accessor, once in the record's constructor), which is redundant but harmless and guarantees no aliasing between the chunk and the caller's records. The result is wrapped with `List.copyOf`, giving an unmodifiable list and rejecting null elements; a null input list fails the leading `Objects.requireNonNull`.

---

## 28. `copyEntities()`

```java
private static List<EntityRecord> copyEntities(List<EntityRecord> entities)
```

Deep-copies the entity records, sorts the mutable copy with `compareBytes` on `canonicalNbt()`, and wraps it with `List.copyOf`. Sorting here rather than at encode time means every consumer — merge comparison, hashing, decoding round-trips — sees the same order. A null list or null element throws `NullPointerException`.

---

## 29. `compareBytes()`

```java
private static int compareBytes(byte[] left, byte[] right)
```

Compares byte arrays byte-by-byte using `Byte.compareUnsigned` over the common prefix and falls back to comparing lengths when one array is a prefix of the other. Unsigned comparison avoids sign-extension surprises with NBT payloads and makes the ordering independent of platform. The comparator is total and consistent with `equals` on the byte contents, and it assumes non-null arrays because callers pass record payloads.

---

## 30. `BlockEntityRecord` (record)

```java
public record BlockEntityRecord(int index, byte[] canonicalNbt)
```

Nested record carrying one block entity. `index` is a tracked mask index in `[0, volume())`, i.e. the bit position in the chunk's mask and the same index `LvcTrackedBlockCursor.blockEntitiesByIndex` keys on; it is not the compact tracked ordinal. The record is deliberately a pure value with defensive array handling, because `LvcChunkCodec` writes `index` as an unsigned short followed by the NBT bytes, and both fields must survive round-trips unchanged.

---

## 31. `BlockEntityRecord()` (constructor)

```java
public BlockEntityRecord
```

Compact canonical constructor. It calls `Objects.requireNonNull(canonicalNbt, "canonicalNbt")` and then assigns `canonicalNbt = canonicalNbt.clone()`, so the record stores a private copy and a caller's later mutation cannot alter it. It does not reject blank payloads or negative indexes; index validity is a chunk-level rule checked by `LvcChunk.validate()`, and the codec can represent an empty NBT payload.

---

## 32. `canonicalNbt()` (BlockEntityRecord)

```java
public byte[] canonicalNbt()
```

Explicit override of the implicit record accessor that returns `this.canonicalNbt.clone()` on every call. Without it, `LvcChunkCodec` and merge code could mutate the stored bytes in place; with it, every consumer gets an independent array at the cost of one allocation per read. The generated `equals`/`hashCode` still use the array reference, so two records with equal bytes are not `equals`, and merge code compares `canonicalNbt()` contents explicitly.

---

## 33. `EntityRecord` (record)

```java
public record EntityRecord(byte[] canonicalNbt)
```

Nested record for one non-block entity, holding only canonical NBT. Position and type are encoded in the payload, and `LvcChunk.copyEntities` sorts records by these bytes, so the record has no fields beyond the array and no ordering responsibility of its own. Readers (`LvcMinecraftWorldReader`, `LvcServuxWorldReader`) construct these records after canonicalizing the entity NBT.

---

## 34. `EntityRecord()` (constructor)

```java
public EntityRecord
```

Compact canonical constructor that null-checks and clones the payload, exactly like `BlockEntityRecord`'s constructor minus the index. Blank or empty payloads are accepted at this level; the record's job is immutability, not NBT semantics.

---

## 35. `canonicalNbt()` (EntityRecord)

```java
public byte[] canonicalNbt()
```

Explicit override returning `this.canonicalNbt.clone()`, matching the block-entity record's contract. `LvcChunkCodec` calls it once per entity when writing the entity section, and `copyEntities` calls it again when sorting, so both the encoded bytes and the ordering are derived from the same defensive read.
