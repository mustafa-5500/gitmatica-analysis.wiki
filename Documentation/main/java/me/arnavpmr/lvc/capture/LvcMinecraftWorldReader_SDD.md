# LvcMinecraftWorldReader — Software Detailed Design

> **API Documentation:** [LvcMinecraftWorldReader.md](./LvcMinecraftWorldReader.md)  
> **Source File:** [LvcMinecraftWorldReader.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcMinecraftWorldReader.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `canReadAt()`](#6-canreadat)
- [7. `blockStateAt()`](#7-blockstateat)
- [8. `blockEntityNbtAt()`](#8-blockentitynbtat)
- [9. `entityRecordsInChunk()`](#9-entityrecordsinchunk)
- [10. `blockStateString()`](#10-blockstatestring)
- [11. `cachedBlockStateString()`](#11-cachedblockstatestring)
- [12. `dimensionId()`](#12-dimensionid)
- [13. `toBlockPos()`](#13-toblockpos)
- [14. `floor()`](#14-floor)
- [15. `propertyValueName()`](#15-propertyvaluename)


## Usage

This is the reader behind the `DIRECT` backend: `LvcWorldBackend.resolve` picks it when the level is a `ServerLevel` or when `Minecraft.hasSingleplayerServer()` is true, and `createReader` returns a fresh instance per capture. [`LvcCaptureSession`](LvcCaptureSession.md) calls it once per tracked position from the client thread, and `LvcSemanticProjectOperations` uses it for synchronous authoritative scans. It has no state beyond the level reference and a per-instance state-string cache, so its lifetime is one capture; it must not be used from an async thread, because every accessor touches the `Level` and the interned `BlockState` instances directly.

---

## 1. Overview

The class is the lossless baseline for capture: block states, block-entity NBT and entity NBT all come straight from the in-memory level, so the records it produces are the reference that the Servux and command backends approximate. Its other job is canonicalization. `blockStateString` defines the single string form of a block state used everywhere in Gitmatica, and its two rules — collapse every air variant to `minecraft:air`, and sort properties by name — are what keep chunk hashes stable across sessions and across backends. `LvcBlockStateOnlyWorldReader` reuses the formatter, and the integration tests assert the exact output, so the format is effectively part of the storage contract.

Collaborators: [`LvcChunk`](../model/LvcChunk.md) and its `EntityRecord`; `LvcCanonicalNbt` for block-entity bytes; `LvcEntityNbt.captureProjectRelative` for entity bytes; `EntityUtils.NOT_PLAYER` from Litematica as the entity predicate; `LvcCapturePlanner` for the mask index formula used by the entity path. The invariants: block-entity NBT is always produced with `saveWithFullMetadata` so an id and position are present, entity NBT is always project-relative, and each entity is emitted at most once per chunk even when the bounding box query returns it twice.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcMinecraftWorldReader.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcMinecraftWorldReader.java
skinparam packageStyle rectangle

rectangle "LvcMinecraftWorldReader.java" <<FileLevel>> as file_LvcMinecraftWorldReader {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcMinecraftWorldReader {
    component "LvcMinecraftWorldReader.java::<b>LvcMinecraftWorldReader()</b>" <<FunctionLevel>> as m_1
    component "LvcMinecraftWorldReader.java::<b>blockEntityNbtAt()</b>" <<FunctionLevel>> as m_2
    component "LvcMinecraftWorldReader.java::<b>blockStateAt()</b>" <<FunctionLevel>> as m_3
    component "LvcMinecraftWorldReader.java::<b>blockStateString()</b>" <<FunctionLevel>> as m_4
    component "LvcMinecraftWorldReader.java::<b>cachedBlockStateString()</b>" <<FunctionLevel>> as m_5
    component "LvcMinecraftWorldReader.java::<b>canReadAt()</b>" <<FunctionLevel>> as m_6
    component "LvcMinecraftWorldReader.java::<b>dimensionId()</b>" <<FunctionLevel>> as m_7
    component "LvcMinecraftWorldReader.java::<b>entityRecordsInChunk()</b>" <<FunctionLevel>> as m_8
    component "LvcMinecraftWorldReader.java::<b>floor()</b>" <<FunctionLevel>> as m_9
    component "LvcMinecraftWorldReader.java::<b>propertyValueName()</b>" <<FunctionLevel>> as m_10
    component "LvcMinecraftWorldReader.java::<b>toBlockPos()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "EntityRecord()" as ext_7
cloud "LvcIntPosition()" as ext_3
cloud "captureProjectRelative()" as ext_6
cloud "encodeBlockEntity()" as ext_1
cloud "getValue()" as ext_8
cloud "index()" as ext_5
cloud "offset()" as ext_4
cloud "put()" as ext_2

m_2 <--> m_11
m_2 --> ext_1
m_3 <--> m_5
m_3 <--> m_11
m_4 <--> m_10
m_5 <--> m_4
m_5 --> ext_2
m_8 --> ext_3
m_8 --> ext_4
m_8 <--> m_9
m_8 --> ext_5
m_8 --> ext_6
m_8 --> ext_7
m_9 <--> m_9
m_10 --> ext_8
@enduml
```

PlantUML sources: [light theme](LvcMinecraftWorldReader_decomposition_light.puml) · [dark theme](LvcMinecraftWorldReader_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.capture;
```

```java
import java.io.IOException;
import java.util.ArrayList;
import java.util.BitSet;
import java.util.Comparator;
import java.util.HashSet;
import java.util.IdentityHashMap;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.UUID;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import net.minecraft.core.SectionPos;
import net.minecraft.core.registries.BuiltInRegistries;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.entity.BlockEntity;
import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.level.block.state.properties.Property;
import net.minecraft.world.phys.AABB;
import fi.dy.masa.litematica.util.EntityUtils;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.storage.LvcCanonicalNbt;
import me.arnavpmr.lvc.util.LvcEntityNbt;
```

- `java.io.IOException`  -  declared by `blockEntityNbtAt` and `entityRecordsInChunk`; encoding can fail.
- `java.util.ArrayList`, `Comparator`, `List`  -  property list and its name-based sort, plus the entity records.
- `java.util.BitSet`  -  the tracked mask applied to entities.
- `java.util.HashSet`, `Set`, `UUID`  -  per-chunk entity dedupe by UUID.
- `java.util.IdentityHashMap`, `Map`  -  the interned-state to string cache.
- `java.util.Objects`  -  null guards in the constructor and `blockStateString`.
- `javax.annotation.Nullable`  -  marks the block-entity payload as optional.
- `net.minecraft.core.BlockPos`, `SectionPos`  -  position conversion and chunk-loaded test.
- `net.minecraft.core.registries.BuiltInRegistries`  -  block id lookup for the state string.
- `net.minecraft.nbt.CompoundTag`  -  serialized block-entity tag.
- `net.minecraft.world.entity.Entity`, `Level`, `AABB`  -  the entity bounding-box query.
- `net.minecraft.world.level.block.entity.BlockEntity`  -  block-entity lookup and full-metadata save.
- `net.minecraft.world.level.block.state.BlockState`, `...properties.Property`  -  state inspection and property value serialization.
- `fi.dy.masa.litematica.util.EntityUtils`  -  `NOT_PLAYER`, the predicate that excludes players from capture.
- `me.arnavpmr.lvc.model.LvcChunk`, `LvcChunkCoordinate`, `LvcIntPosition`  -  the produced record type and coordinates.
- `me.arnavpmr.lvc.storage.LvcCanonicalNbt`  -  canonical block-entity encoding.
- `me.arnavpmr.lvc.util.LvcEntityNbt`  -  project-relative entity encoding.

---

## 3. Class Declaration

```java
public final class LvcMinecraftWorldReader implements LvcWorldReader
{
```

`final` and stateless apart from its cache, implementing `LvcWorldReader` so `LvcCaptureSession` can treat it as one backend among three. The static formatter and `dimensionId` are public precisely because other subsystems need the canonical string without needing a reader instance.

---

## 4. Instance Fields

```java
private final Level world;
private final Map<BlockState, String> blockStateStringCache;
```

| Field | Type | Description |
|-------|------|-------------|
| `world` | `Level` | The level every accessor reads; final, non-null. Nothing is cached from it except state strings, so the reader sees later world changes. |
| `blockStateStringCache` | `Map<BlockState, String>` | Identity-keyed cache of formatted states; written lazily by `cachedBlockStateString`, never cleared, and safe only on the owning thread. |

---

## 5. Constructor

```java
public LvcMinecraftWorldReader(Level world)
```

Validates and stores the level with `Objects.requireNonNull(world, "world")`; a null argument throws `NullPointerException("world")` before the instance is usable. The cache is created by the field initializer, so the constructor itself allocates nothing else and performs no reads.

---

## 6. `canReadAt()`

```java
public boolean canReadAt(LvcIntPosition worldPos)
```

Converts X and Z with `SectionPos.blockToSectionCoord` and asks `Level.hasChunk`. Y is not consulted, so a position above or below the build height in a loaded column is considered readable; `getBlockState` then answers air, and the tracker's mask decides whether the position matters at all. The method is cheap and side-effect free, which is why the capture loop can call it per position before every read.

---

## 7. `blockStateAt()`

```java
public String blockStateAt(LvcIntPosition worldPos)
```

One `getBlockState` call on `toBlockPos(worldPos)`, then the identity cache. The override drops the `throws IOException` from the interface because a live level cannot fail, so callers of the concrete type do not need to handle I/O. Because the cache is keyed by instance, repeated reads inside a chunk resolve to the same string object and the formatter runs only once per distinct state.

---

## 8. `blockEntityNbtAt()`

```java
@Nullable
public byte[] blockEntityNbtAt(LvcIntPosition worldPos) throws IOException
```

Returns `null` for a position without a block entity. Otherwise it serializes with `saveWithFullMetadata(world.registryAccess())`; the "full metadata" variant is required because the canonical record must carry the block entity id and its position for a later restore, and it also lets modded block entities persist their extra fields. The resulting `CompoundTag` goes through `LvcCanonicalNbt.encodeBlockEntity`, which normalizes it into the byte format all backends share and is the only source of `IOException` in this path.

---

## 9. `entityRecordsInChunk()`

```java
public List<LvcChunk.EntityRecord> entityRecordsInChunk(LvcChunkCoordinate coordinate, LvcIntPosition origin,
                                                        BitSet mask, int sizeX, int sizeY, int sizeZ) throws IOException
```

Derives `chunkMinProject` and `chunkMinWorld`, builds an `AABB` from that corner to corner plus the chunk sizes, and calls `Level.getEntities((Entity) null, bounds, EntityUtils.NOT_PLAYER)`. The `null` class filter means "any entity", and the predicate excludes players because a player standing in a build is not part of it. Iteration then applies, in order: skip passengers (`isPassenger()`), skip a UUID already recorded (`captured.add` returning false), skip a floored local position outside the chunk, skip a position whose mask bit is clear. Survivors are encoded by `LvcEntityNbt.captureProjectRelative(entity, world, origin)`, which returns `null` when the entity type has no key, and only non-null bytes are added. Result order follows the level's entity iteration, which is why `LvcChunk.copyEntities` sorts records by bytes before storing them.

---

## 10. `blockStateString()`

```java
public static String blockStateString(BlockState state)
```

The canonical formatter. After a `requireNonNull(state, "state")` guard it returns `minecraft:air` for any `state.isAir()`, so cave air and void air do not create distinct palette entries. Otherwise it starts from `BuiltInRegistries.BLOCK.getKey(state.getBlock()).toString()`, returns early when the state has no properties, and otherwise sorts the properties by `Property::getName` before appending `[name=value,name=value]` with commas and no spaces. Property values come from `propertyValueName`, i.e. `Property.getName(value)`. The sort is the important part: it removes the state's internal property iteration order from the output, so two states that differ only in property order cannot produce different strings.

---

## 11. `cachedBlockStateString()`

```java
private String cachedBlockStateString(BlockState state)
```

A get-or-compute over the `IdentityHashMap`. Identity semantics are correct because block states are interned — the registry holds one instance per state, and `getBlockState` returns those instances — so an identity hit is a state hit. A miss computes `blockStateString(state)` and stores it; there is no eviction, which is acceptable because the number of distinct states in a level is bounded by its block palette.

---

## 12. `dimensionId()`

```java
public static String dimensionId(Level world)
```

Returns `world.dimension().identifier().toString()`. Project validation, the tracking overlay, the project browser and the semantic operations all compare this string against a placement's stored dimension, so defining it here keeps every comparison using the same namespace form.

---

## 13. `toBlockPos()`

```java
private static BlockPos toBlockPos(LvcIntPosition position)
```

Copies the three components into a `BlockPos`. Keeping the conversion in one private helper means `blockStateAt` and `blockEntityNbtAt` cannot disagree about axis order.

---

## 14. `floor()`

```java
private static int floor(double value)
```

`(int) Math.floor(value)`, used by the entity path. A plain cast would truncate toward zero and map an entity at `y = -0.5` to `0`, putting it in the wrong block; flooring matches how Minecraft assigns block membership.

---

## 15. `propertyValueName()`

```java
private static <T extends Comparable<T>> String propertyValueName(BlockState state, Property<T> property)
```

Generic bridge between the untyped `Property<?>` list and `Property.getValue`: `T` is inferred from the wildcard capture, so `property.getName(state.getValue(property))` type-checks without a cast. `Property.getName(value)` is the serialized form used by commands and NBT, which is what makes the canonical string readable and round-trippable.
