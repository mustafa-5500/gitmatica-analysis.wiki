# LvcChunkCodec — Software Detailed Design

> **API Documentation:** [LvcChunkCodec.md](./LvcChunkCodec.md)  
> **Source File:** [LvcChunkCodec.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcChunkCodec.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `encode()`](#6-encode)
- [7. `encodeHashContent()`](#7-encodehashcontent)
- [8. `encodeStorageBytes()`](#8-encodestoragebytes)
- [9. `encodeTrackedContent()` (LvcChunk)](#9-encodetrackedcontent-lvcchunk)
- [10. `encodeTrackedBlockStateContent()`](#10-encodetrackedblockstatecontent)
- [11. `encodeTrackedContent()` (LvcChunk, boolean)](#11-encodetrackedcontent-lvcchunk-boolean)
- [12. `trackedBlockEntities()`](#12-trackedblockentities)
- [13. `encodeTrackedBlockEntityContent()`](#13-encodetrackedblockentitycontent)
- [14. `trackedInventoryItems()`](#14-trackedinventoryitems)
- [15. `projectedItemsFromLegacyItems()`](#15-projecteditemsfromlegacyitems)
- [16. `projectedItemsFromComponents()`](#16-projecteditemsfromcomponents)
- [17. `projectedComponentItem()`](#17-projectedcomponentitem)
- [18. `projectedItem()` (CompoundTag, int)](#18-projecteditem-compoundtag-int)
- [19. `projectedItem()` (int, String, int)](#19-projecteditem-int-string-int)
- [20. `slot()`](#20-slot)
- [21. `canonicalTrackedBlockState()`](#21-canonicaltrackedblockstate)
- [22. `decode()`](#22-decode)
- [23. `decodeHashContent()`](#23-decodehashcontent)
- [24. `readStorageBytes()`](#24-readstoragebytes)
- [25. `maskToBytes()`](#25-masktobytes)
- [26. `bytesToMask()`](#26-bytestomask)
- [27. `writeBlockEntities()`](#27-writeblockentities)
- [28. `readBlockEntities()`](#28-readblockentities)
- [29. `writeEntities()`](#29-writeentities)
- [30. `readEntities()`](#30-readentities)
- [31. `writeString()`](#31-writestring)
- [32. `readString()`](#32-readstring)
- [33. `writeVarUInt()`](#33-writevaruint)
- [34. `readVarUInt()`](#34-readvaruint)


## Usage

`LvcChunkCodec` sits between the in-memory chunk model and the object store: capture builds an [`LvcChunk`](../model/LvcChunk.md), the codec produces both the tracked-hash payload and the storage bytes, and commit, merge, verification and schematic code later decode those bytes back into chunks. It is stateless and has no thread affinity — every method is static and works only on its arguments — so it can run on the capture task thread or on async commit and merge workers. All work is in-memory byte-array serialization; [`LvcChunkStore`](./LvcChunkStore.md) owns hashing and file persistence, and this class never touches the filesystem.

---

## 1. Overview

`LvcChunkCodec` owns the binary format of Gitmatica's chunk objects. Each object exists in two forms: *hash content* produced by `encodeHashContent`, whose SHA-256 digest is the object id, and *storage bytes* produced by `encodeStorageBytes`/`encode`, which prefix that content with a fixed eight-byte magic. Both forms are uncompressed (`STORAGE_MODE = "raw"`) and are versioned by their own magic (`LVCCHN3` for content, `LVCCHR1` for storage), so the storage wrapper can change independently of object identity. Decoding is the exact inverse and deliberately strict: wrong magic, non-zero flags, a mask length that disagrees with the declared volume, truncated NBT or string payloads and trailing bytes all abort with `IOException`.

The class also defines the *tracked view* used for tracked hashes. In that view block states are normalized (`minecraft:cave_air` and `minecraft:void_air` collapse to `minecraft:air`), block entities are reduced to the inventory tuples the verifier can compare (`slot`, `id`, `count`) and entity records are dropped. Tracked encoding rebuilds a chunk through `LvcChunk.fromTrackedContent` before encoding, which makes the bytes independent of the source palette numbering and of non-inventory block-entity NBT. Collaborators are `LvcChunk` (model, validation and record types), [`LvcCanonicalNbt`](./LvcCanonicalNbt.md) (deterministic unnamed NBT), `LvcBinaryIO` (varuint primitives, package-private) and `LvcChunkStore` (hashing and file I/O).

Nested types:

- `ProjectedItem` — a `private record ProjectedItem(int slot, String id, int count)` used only while projecting container inventories. It carries the container slot, the item id and the stack size after filtering; instances never escape the class and are converted to NBT by `trackedInventoryItems`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChunkCodec.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.storage;
```

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.EOFException;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.BitSet;
import java.util.List;
import java.util.Objects;
import java.util.TreeMap;
import javax.annotation.Nullable;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.nbt.ListTag;
import net.minecraft.nbt.Tag;
import me.arnavpmr.lvc.model.LvcChunk;
```

- `java.io` (`ByteArrayInputStream`, `ByteArrayOutputStream`, `DataInputStream`, `DataOutputStream`, `EOFException`, `IOException`) — in-memory framing with big-endian `DataInput`/`DataOutput` primitives, plus the truncation and format errors the codec reports.
- `java.nio.charset.StandardCharsets` — UTF-8 encoding of palette strings.
- `java.util` (`ArrayList`, `Arrays`, `BitSet`, `List`, `Objects`, `TreeMap`) — result lists, magic comparison, packed tracked mask, null guards and slot-ordered inventory projection.
- `javax.annotation.Nullable` — documents the nullable return of `encodeTrackedBlockEntityContent`, `projectedItem` and `projectedComponentItem`, and the nullable `itemTag` parameter.
- `net.minecraft.nbt` (`CompoundTag`, `ListTag`, `Tag`) — reads legacy and component inventories and builds the projected `Items` payload.
- `LvcChunk` — the model being serialized; also supplies `BlockEntityRecord` and `EntityRecord`.
- Same-package collaborators `LvcCanonicalNbt` and `LvcBinaryIO` need no imports.

---

## 3. Class Declaration

```java
public final class LvcChunkCodec
{
```

`final` together with a private constructor makes this a closed static utility: no instances, no state and no extension point. It implements no interface and is not registered anywhere; callers invoke the static methods directly.

---

## 4. Instance Fields

```java
public static final String STORAGE_MODE;
private static final byte[] STORAGE_MAGIC;
public static final int STORAGE_HEADER_LENGTH;
private static final byte[] CONTENT_MAGIC;
```

| Field | Type | Description |
|-------|------|-------------|
| `STORAGE_MODE` | `String` | Public constant `"raw"`, reported in diagnostics to identify the uncompressed storage framing. It is not written into the object bytes and plays no part in decoding. |
| `STORAGE_MAGIC` | `byte[]` | Private eight-byte prefix `{'L','V','C','C','H','R','1',0}` identifying a stored object. Written by `encodeStorageBytes`, validated and stripped by `readStorageBytes`; never exposed so callers cannot modify it. |
| `STORAGE_HEADER_LENGTH` | `int` | Public `STORAGE_MAGIC.length` (`8`), the exact overhead the storage wrapper adds over hash content. Used to reason about or assert object sizes. |
| `CONTENT_MAGIC` | `byte[]` | Private eight-byte prefix `{'L','V','C','C','H','N','3',0}` identifying hash content; the trailing `3` is the content-format revision. Written first by `encodeHashContent` and checked first by `decodeHashContent`. |

---

## 5. Constructor

```java
private LvcChunkCodec()
```

An empty private constructor that prevents instantiation of the utility class. It has no initialization work; all constants are static and initialized by the field declarations. Documenting it records the deliberate non-instantiable design rather than an oversight.

---

## 6. `encode()`

```java
public static byte[] encode(LvcChunk chunk) throws IOException
```

Composes the two public encoders in the only correct order: `encodeHashContent(chunk)` first, then `encodeStorageBytes(...)` over the result. It exists so callers that want the persisted form do not have to remember the framing step, and so the storage header is applied in exactly one place. The intermediate content bytes are discarded, which is why callers needing the object id must hash `encodeHashContent` themselves. `IOException` is declared for the content path; a null chunk fails in `encodeHashContent` with a `NullPointerException` naming `chunk`.

---

## 7. `encodeHashContent()`

```java
public static byte[] encodeHashContent(LvcChunk chunk) throws IOException
```

Serializes the chunk field by field in a fixed order the decoder mirrors: magic, a zero flags short, three size shorts, mask byte length plus packed mask, palette count plus UTF-8 palette strings, one varuint palette index per tracked cell, block entities, then entities. Every value comes straight from the `LvcChunk` accessors, so the caller's palette numbering and block-state strings are preserved rather than canonicalized; only the tracked path rebuilds them. Sizes and mask length use `writeShort`, which means dimensions above 65535 truncate silently, while `blockStateIndices()` is written verbatim because the model guarantees one index per set mask bit and in-range values. The returned array is exactly the payload hashed into full object ids; it is unframed and therefore not decodable by `decode`.

---

## 8. `encodeStorageBytes()`

```java
public static byte[] encodeStorageBytes(byte[] hashContentBytes) throws IOException
```

Framing is intentionally dumb: allocate a buffer, write `STORAGE_MAGIC`, write the supplied payload. No magic or content validation is performed, which lets `LvcSemanticMergeEngine` frame bytes it has just encoded without a second full parse. The declared `IOException` comes from `OutputStream.write(byte[])`; a `ByteArrayOutputStream` cannot actually fail, so for a non-null array the method always succeeds. The returned array is independent of the input.

---

## 9. `encodeTrackedContent()` (LvcChunk)

```java
public static byte[] encodeTrackedContent(LvcChunk chunk) throws IOException
```

Public convenience for the tracked view that includes inventories; the behavior lives entirely in the private overload called with `includeBlockEntities = true`. It exists so call sites such as capture and tracked-hash recomputation express intent without a boolean, and to keep the public API symmetric with `encodeTrackedBlockStateContent`. Null input and projection failures are those of the overload.

---

## 10. `encodeTrackedBlockStateContent()`

```java
public static byte[] encodeTrackedBlockStateContent(LvcChunk chunk) throws IOException
```

Delegates to `encodeTrackedContent(chunk, false)`, producing tracked bytes with a zero block-entity count and no entities. `LvcSemanticRepository.computeTrackedHashesFromFullObjects` selects this when tracked hashes must ignore containers, and the output is byte-identical to tracking a chunk that never had block entities. Failure behavior is again inherited from the private overload.

---

## 11. `encodeTrackedContent()` (LvcChunk, boolean)

```java
private static byte[] encodeTrackedContent(LvcChunk chunk, boolean includeBlockEntities) throws IOException
```

The algorithm has four steps: read `blockStateIndices()`, map each palette lookup through `canonicalTrackedBlockState` to obtain one state per tracked cell, optionally replace the block-entity list with `trackedBlockEntities(...)`, and rebuild via `LvcChunk.fromTrackedContent` before calling `encodeHashContent`. The rebuild step is the key design choice: it renumbers the palette by first occurrence and revalidates mask cardinality and block-entity positions, so the tracked encoding is a pure function of tracked semantics rather than of capture order or palette reuse. `includeBlockEntities` controls only the inventory projection; entity records are always discarded because they are not part of the tracked comparison. The method builds everything in memory, so a failure (`NullPointerException`, block-entity `IOException`, or an `IllegalArgumentException` from the rebuilt model) produces no partial output.

---

## 12. `trackedBlockEntities()`

```java
private static List<LvcChunk.BlockEntityRecord> trackedBlockEntities(List<LvcChunk.BlockEntityRecord> blockEntities) throws IOException
```

A filter-and-map over the block-entity list: each record keeps its tracked `index()` — the mask position, not the NBT, anchors the record — while its NBT is replaced by the projected inventory payload. Records that project to `null` are omitted, which is what makes removing the last item from a container change the tracked hash instead of leaving an empty record behind. Projection is fail-fast: one undecodable NBT blob aborts the whole tracked encode with `IOException`. The surviving records keep their original relative order.

---

## 13. `encodeTrackedBlockEntityContent()`

```java
@Nullable
public static byte[] encodeTrackedBlockEntityContent(byte[] canonicalNbt) throws IOException
```

This is the reusable projection primitive: it decodes the unnamed compound with `LvcCanonicalNbt.decodeUnnamedCompound`, extracts the inventory with `trackedInventoryItems`, and, when that list is non-empty, writes a fresh compound containing only `Items` through `LvcCanonicalNbt.encodeUnnamed`. The decode/normalize/encode sequence guarantees only `Items` survives, and because canonical NBT sorts compound keys while the item list is slot-sorted by construction, equal inventories always yield equal byte arrays. `null` is a meaningful answer rather than an error: it says the block entity contributes nothing to a tracked comparison. `IOException` covers input that is not a compound tag and canonical-encoding failures; the method is used both inside chunk tracking and directly by `LvcTrackedBlockEntityPayload` and `LvcRemoteSparseTargetPlanner`.

---

## 14. `trackedInventoryItems()`

```java
private static ListTag trackedInventoryItems(CompoundTag blockEntity)
```

The method bridges the two inventory schemas that live worlds can contain: older block entities with a top-level legacy `Items` list carrying `Slot` bytes, and newer component block entities carrying a `minecraft:container` component. The presence of `Items` alone selects the legacy parser, even if the list is empty; only otherwise is the component path attempted. Both paths are projected to the same `{slot,id,count}` shape and flattened into a new `ListTag` in ascending slot order, so the tracked hash does not depend on which schema the server used. Item components, custom names and every other key are deliberately discarded.

---

## 15. `projectedItemsFromLegacyItems()`

```java
private static List<ProjectedItem> projectedItemsFromLegacyItems(ListTag itemTags)
```

Legacy entries are read leniently: `getCompoundOrEmpty(i)` turns non-compound elements into empty compounds, missing `Slot` bytes become `-1`, and the shared filter drops both cases. Accepted items go into a `TreeMap` keyed by slot, which gives deterministic ascending order and last-wins behavior for the duplicate slots that malformed saves can contain. `List.copyOf` freezes the result so later stages cannot mutate the projection. No exception is thrown for bad entries; tolerance is intentional because capture reads whatever the world contains.

---

## 16. `projectedItemsFromComponents()`

```java
private static List<ProjectedItem> projectedItemsFromComponents(CompoundTag blockEntity)
```

The component path is optional by design: no `components` compound, no container component, or a container value that is not a `ListTag` all return `List.of()` instead of failing. The lookup prefers `minecraft:container` and falls back to the unprefixed `container` key. Each element supplies an integer `slot` (default `-1`) and an `item` tag normalized by `projectedComponentItem`, and duplicate slots again resolve last-wins through the `TreeMap`. This is the path that normalizes component-backed inventories so they hash identically to legacy containers.

---

## 17. `projectedComponentItem()`

```java
@Nullable
private static ProjectedItem projectedComponentItem(@Nullable Tag itemTag, int slot)
```

Component entries are polymorphic in practice: a slot's `item` may be a full compound, a plain string id or absent. The compound branch delegates to the shared compound reader, the string branch synthesizes count 1 from `asString().orElse("")`, and a null tag produces an empty id. All three paths end in `projectedItem(int, String, int)`, so there is exactly one definition of air, blank ids and invalid slots. The method never throws; unusable entries come back as `null`.

---

## 18. `projectedItem()` (CompoundTag, int)

```java
@Nullable
private static ProjectedItem projectedItem(CompoundTag item, int slot)
```

This overload only extracts the tuple and exists to keep schema knowledge out of the acceptance filter. The id defaults to `""` when `id` is absent, and the count prefers the lower-case `count` key, falls back to legacy `Count`, and finally to `1`. The fallback order matters: a component-format compound that also carries a stale `Count` still reads its modern value. Filtering and record construction are delegated to `projectedItem(int, String, int)`, so a rejected tuple returns `null`.

---

## 19. `projectedItem()` (int, String, int)

```java
@Nullable
private static ProjectedItem projectedItem(int slot, String id, int count)
```

The single acceptance rule for inventory projection: reject negative slots, blank ids, `"minecraft:air"` and counts of zero or less; otherwise create the private `ProjectedItem`. Returning `null` instead of throwing keeps projection tolerant of malformed live data, which matters because capture reads real block entities. This one filter is what makes legacy and component inventories encode to identical tracked bytes, and it is the only place `ProjectedItem` instances are constructed.

---

## 20. `slot()`

```java
private static int slot(CompoundTag tag, String key)
```

Legacy NBT stores slot indices as signed bytes, so `Byte.toUnsignedInt` is required for slots 128–255 to project correctly. The presence check is separate from the read so an absent key yields the `-1` sentinel instead of a plausible slot 0. No further range check is done here; `projectedItem(int, String, int)` decides whether the resulting slot is usable.

---

## 21. `canonicalTrackedBlockState()`

```java
public static String canonicalTrackedBlockState(String blockState)
```

The rule exists because `minecraft:cave_air` and `minecraft:void_air` are distinct state strings that the mod treats as equivalent to air, so hashing them raw would report changes that the canonical form hides. Only those two aliases are folded; no other state normalization is attempted and the input string is returned unchanged otherwise. The method is public because comparison code outside the codec (`LvcRemoteSparseTargetPlanner`, `LvcSemanticScanMismatchSampler`) must use the same canonical form on both sides. Null input is rejected with `Objects.requireNonNull`.

---

## 22. `decode()`

```java
public static LvcChunk decode(byte[] bytes) throws IOException
```

The public entry point accepts only storage-framed bytes; bare hash content is not decodable from outside the package because `decodeHashContent` is private. Splitting framing from parsing keeps storage-version handling in one small method and documents the failure taxonomy: `IOException` for malformed framing or content, `IllegalArgumentException` for values that are readable but semantically invalid. Callers normally obtain the bytes from `LvcChunkStore.readObject`, so file-level failures happen before this method is reached. A null array fails with `NullPointerException` naming `bytes`.

---

## 23. `decodeHashContent()`

```java
private static LvcChunk decodeHashContent(byte[] bytes) throws IOException
```

Reading is strictly sequential and mirrors `encodeHashContent`; the mask length is cross-checked against the volume before the mask is allocated, so a corrupt length is caught early. The palette is read before the indices, and the index count comes from the mask cardinality rather than the stream, which prevents unbounded index reads. Block entities and entities follow, and the trailing-byte check rejects concatenated or padded payloads so the object id is a function of exactly one encoding. The final `LvcChunk` constructor is the semantic gate for palette range and blanks, tracked block-entity positions, duplicates and positive sizes; it can throw `IllegalArgumentException`, and `Math.multiplyExact` can throw `ArithmeticException` if the three sizes overflow the volume. Stream-declared counts pre-size the `ArrayList`s, so hostile input can force a very large allocation before the payload is fully validated.

---

## 24. `readStorageBytes()`

```java
private static byte[] readStorageBytes(byte[] bytes) throws IOException
```

The length check is deliberately `<=`, so a payload consisting only of the header is rejected before the content parser can misinterpret an empty remainder. Only the first eight bytes are compared, and the returned array is a fresh range copy, so decoding never retains or mutates the caller's buffer. This is the only place the storage magic is interpreted; changing the framing means changing this method and `encodeStorageBytes` together.

---

## 25. `maskToBytes()`

```java
static byte[] maskToBytes(BitSet mask, int volume)
```

Bit packing walks set bits with `nextSetBit`, so cost is proportional to the number of tracked cells rather than the volume. Bit `index` is stored at `1 << (index & 7)` of byte `index >> 3`, matching the decoder exactly. The bounds check inside the loop is the last line of defense: `LvcChunk` already rejects masks longer than the volume, but the codec stays correct if it is ever called with an independent `BitSet`. A set bit at or beyond `volume` throws `IllegalArgumentException("LVC chunk tracked mask exceeds chunk volume")`.

---

## 26. `bytesToMask()`

```java
static BitSet bytesToMask(byte[] bytes, int volume) throws IOException
```

The length re-check is defensive rather than redundant: the caller has already validated the short read, but this method is package-visible and may be handed any array. Iterating exactly `volume` bits instead of all bytes means spare high bits in the last byte are ignored, which keeps encoding canonical when those bits are non-zero. A wrong array length throws `IOException("Invalid LVC chunk tracked mask byte length")`. The returned `BitSet` is freshly allocated and independent of the input array after return.

---

## 27. `writeBlockEntities()`

```java
private static void writeBlockEntities(DataOutputStream out, List<LvcChunk.BlockEntityRecord> blockEntities) throws IOException
```

The section is count-prefixed so the decoder can pre-size its list, and records are written in chunk order with their already-canonical NBT verbatim. Using `writeShort` for the tracked index caps representable positions at 65535, a deliberate size trade-off for the default 16×16×16 chunk with 4096 cells; larger chunk volumes would truncate on write and fail `LvcChunk` validation on read. Nothing here verifies that the index is tracked — the model enforced that at construction. A zero count is written for chunks without block entities.

---

## 28. `readBlockEntities()`

```java
private static List<LvcChunk.BlockEntityRecord> readBlockEntities(DataInputStream in) throws IOException
```

Each record is length-prefixed, so a truncated NBT blob is reported as `EOFException("Unexpected end of LVC block entity payload")` instead of failing later inside NBT parsing. Indices are read unsigned, matching `writeShort` on the encode side. The method performs no semantic checks: uniqueness and tracked status belong to `LvcChunk`, which keeps this layer purely structural. Records are appended in stream order, and the count is trusted for the initial `ArrayList` capacity.

---

## 29. `writeEntities()`

```java
private static void writeEntities(DataOutputStream out, List<LvcChunk.EntityRecord> entities) throws IOException
```

Entity payloads are opaque canonical NBT blobs; the codec never interprets them, which is why their bytes are their identity. Because `LvcChunk` sorts entity records by canonical bytes at construction, the section is deterministic for a given set of entities and two chunks with the same entities encode identically. The count is varuint-prefixed and zero when there are no entities.

---

## 30. `readEntities()`

```java
private static List<LvcChunk.EntityRecord> readEntities(DataInputStream in) throws IOException
```

With no index to read, the loop is simply count times `(varuint length, bytes)`. Truncation is detected by comparing the `readNBytes` result with the declared length and is reported as `EOFException("Unexpected end of LVC entity payload")`, keeping entity failures distinguishable from block-entity and string failures. Records are appended in stream order; the `LvcChunk` constructor then copies and sorts them. The count is trusted for capacity pre-allocation.

---

## 31. `writeString()`

```java
private static void writeString(DataOutputStream out, String value) throws IOException
```

Palette strings are length-prefixed with their UTF-8 byte count because the format does not use NBT's `writeUTF`. Materializing the encoded bytes first means the length is known before anything is written, so the prefix and payload cannot disagree. A null entry would fail in `getBytes`, but `LvcChunk` guarantees non-blank palette entries before any encode reaches this method.

---

## 32. `readString()`

```java
private static String readString(DataInputStream in) throws IOException
```

The reader trusts the varuint length, caps the read with `readNBytes`, and requires the returned length to match so a short stream is an error rather than a silently truncated string. Decoding uses `StandardCharsets.UTF_8`; there is no modified-UTF-8 handling and no extra charset validation. The only bound on length is the varuint range and available memory, which keeps the format compact but puts the responsibility for sane palette sizes on the writer.

---

## 33. `writeVarUInt()`

```java
private static void writeVarUInt(DataOutputStream out, int value) throws IOException
```

A thin wrapper that routes all varuint writes through `LvcBinaryIO.writeUnsignedVarInt`, the same implementation used by `LvcHashIndexCodec`. That method emits seven bits per byte, low group first, setting the high bit while more groups follow. The negative-value check lives there and throws `IllegalArgumentException`, so a negative length cannot silently produce an invalid stream. Every call site passes a non-negative list size, byte length or palette index.

---

## 34. `readVarUInt()`

```java
private static int readVarUInt(DataInputStream in) throws IOException
```

All variable-length fields in the content format share this entry point, which is why `LvcBinaryIO.readUnsignedVarInt` receives the payload label `"LVC chunk"` for its `IOException("LVC chunk varuint is too long")` message. The shared reader stops after five groups, so a malformed stream cannot make the decoder loop indefinitely. Returned values are trusted for pre-allocation and loop bounds, the known trade-off of the compact format.
