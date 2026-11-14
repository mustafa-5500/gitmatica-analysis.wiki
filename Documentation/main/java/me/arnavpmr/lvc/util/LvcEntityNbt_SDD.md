# LvcEntityNbt — Software Detailed Design

> **API Documentation:** [LvcEntityNbt.md](./LvcEntityNbt.md)  
> **Source File:** [LvcEntityNbt.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/util/LvcEntityNbt.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `captureProjectRelative()` (Entity)](#5-captureprojectrelative-entity)
- [6. `captureProjectRelative()` (CompoundTag)](#6-captureprojectrelative-compoundtag)
- [7. `captureServuxBulkProjectRelative()`](#7-captureservuxbulkprojectrelative)
- [8. `materializeForWorld()`](#8-materializeforworld)
- [9. `materializeForRegion()`](#9-materializeforregion)
- [10. `position()` (byte[])](#10-position-byte)
- [11. `position()` (CompoundTag)](#11-position-compoundtag)
- [12. `offsetEntityTree()`](#12-offsetentitytree)
- [13. `stripRuntimeEntityFields()`](#13-stripruntimeentityfields)
- [14. `offsetEntityCoordinates()`](#14-offsetentitycoordinates)
- [15. `offsetEntityNonPositionCoordinates()`](#15-offsetentitynonpositioncoordinates)
- [16. `floor()`](#16-floor)


## Usage

Entity capture runs inside the capture tasks and readers on a worker thread, while materialization runs inside restore and export tasks; `LvcEntityNbt` itself is never constructed, holds no state, and has no thread affinity beyond the caller's. Each capture path turns one entity into bytes that are stored in a chunk object, and the materialize paths turn those same bytes back into a tag for the world or a schematic region. Because the bytes are content-addressed and compared between commits, the class must be deterministic: the input position is always expressed relative to the site origin and session-local ids are always removed.

---

## 1. Overview

`LvcEntityNbt` owns the representation of an entity inside an LVC chunk object. The stored form is the vanilla entity NBT plus a forced `id`, with every coordinate translated into project space (relative to the site placement origin) and the payload encoded as an unnamed root tag by `LvcCanonicalNbt`. Capture produces that form from three different sources  -  a live `Entity`, a cached `CompoundTag` with a live fallback, and a Servux bulk-response tag whose `Pos` is chunk-relative  -  and restore converts it back either to world space (`materializeForWorld`) or to region-local space (`materializeForRegion`).

The collaborators are narrow: malilib's `NbtView` supplies a registry-aware writer for `Entity.save`, `NbtUtils.getVec3dCodec`/`putVec3dCodec` read and write `Pos`, `EntityType.getKey` provides the registry id, and `LvcCanonicalNbt` performs the byte encoding. The class protects four invariants: every stored payload has an `id`; no runtime ids (`LastEntityID`, `entityId`) remain; `Pos`, `TileX/Y/Z`, `block_pos`, and `SleepingX/Y/Z` all receive the same translation as the root and every passenger; and the output bytes depend only on the entity state and the origin, never on the session.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcEntityNbt.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/util/LvcEntityNbt.java
skinparam packageStyle rectangle

rectangle "LvcEntityNbt.java" <<FileLevel>> as file_LvcEntityNbt {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcEntityNbt {
    component "LvcEntityNbt.java::<b>LvcEntityNbt()</b>" <<FunctionLevel>> as m_1
    component "LvcEntityNbt.java::<b>captureProjectRelative()</b>" <<FunctionLevel>> as m_2
    component "LvcEntityNbt.java::<b>captureServuxBulkProjectRelative()</b>" <<FunctionLevel>> as m_3
    component "LvcEntityNbt.java::<b>floor()</b>" <<FunctionLevel>> as m_4
    component "LvcEntityNbt.java::<b>materializeForRegion()</b>" <<FunctionLevel>> as m_5
    component "LvcEntityNbt.java::<b>materializeForWorld()</b>" <<FunctionLevel>> as m_6
    component "LvcEntityNbt.java::<b>offsetEntityCoordinates()</b>" <<FunctionLevel>> as m_7
    component "LvcEntityNbt.java::<b>offsetEntityNonPositionCoordinates()</b>" <<FunctionLevel>> as m_8
    component "LvcEntityNbt.java::<b>offsetEntityTree()</b>" <<FunctionLevel>> as m_9
    component "LvcEntityNbt.java::<b>position()</b>" <<FunctionLevel>> as m_10
    component "LvcEntityNbt.java::<b>stripRuntimeEntityFields()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "contains()" as ext_1
cloud "decodeUnnamedCompound()" as ext_3
cloud "encodeUnnamed()" as ext_2
cloud "offset()" as ext_5
cloud "read()" as ext_4
cloud "remove()" as ext_6

m_2 --> ext_1
m_2 --> m_11
m_2 --> m_9
m_2 <--> m_4
m_2 --> ext_2
m_3 --> ext_1
m_3 --> m_11
m_3 --> m_8
m_3 --> m_9
m_3 --> ext_2
m_4 <--> m_4
m_5 --> ext_3
m_5 --> m_11
m_5 --> m_9
m_6 --> ext_3
m_6 --> m_11
m_6 --> m_9
m_7 --> m_8
m_8 --> ext_1
m_8 --> ext_4
m_8 --> ext_5
m_9 --> m_7
m_9 --> ext_1
m_9 --> m_9
m_11 --> ext_6
m_11 --> ext_1
m_11 --> m_11
@enduml
```

PlantUML sources: [light theme](LvcEntityNbt_decomposition_light.puml) · [dark theme](LvcEntityNbt_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.util;
```

```java
import java.io.IOException;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.nbt.ListTag;
import net.minecraft.resources.Identifier;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.entity.decoration.BlockAttachedEntity;
import net.minecraft.world.entity.decoration.HangingEntity;
import net.minecraft.world.level.ChunkPos;
import net.minecraft.world.level.Level;
import net.minecraft.world.phys.Vec3;
import fi.dy.masa.malilib.util.nbt.NbtUtils;
import fi.dy.masa.malilib.util.nbt.NbtView;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.storage.LvcCanonicalNbt;
```

- Minecraft entity and NBT types (`Entity`, `EntityType`, `CompoundTag`, `ListTag`, `Level`, `ChunkPos`, `BlockPos`, `Vec3`, `HangingEntity`, `BlockAttachedEntity`)  -  serializing live entities, walking and mutating tags, and addressing the attachment and sleeping fields.
- malilib NBT helpers (`NbtView`, `NbtUtils`)  -  `NbtView.getWriter(world.registryAccess())` supplies the registry-aware writer that `Entity.save` requires, and `NbtUtils` reads/writes `Pos` as a codec-backed vector.
- Gitmatica model and storage ([`LvcIntPosition`](../model/LvcIntPosition.md), [`LvcCanonicalNbt`](../storage/LvcCanonicalNbt.md))  -  origin arithmetic and the unnamed-root encoding used for stored payloads.
- `java.io.IOException` and `javax.annotation.Nullable`  -  the checked failure surface of encoding/decoding and the explicit "cannot capture" return value.

---

## 3. Class Declaration

```java
public final class LvcEntityNbt
{
```

`final` with a private constructor and only static methods: a stateless conversion utility with no extension point.

---

## 4. Constructor

```java
private LvcEntityNbt()
```

Empty private constructor that makes the utility class non-instantiable; it has no side effects.

---

## 5. `captureProjectRelative()` (Entity)

```java
@Nullable
public static byte[] captureProjectRelative(Entity entity, Level world, LvcIntPosition origin) throws IOException
```

Opens a registry-aware writer with `NbtView.getWriter(world.registryAccess())` and calls `entity.save`; a `false` result returns `null`, because an entity that refuses to serialize must not enter a chunk object. The written root is read back with `view.readNbt()` (a `null` root falls back to an empty `CompoundTag`), the registry id from `EntityType.getKey` is written to `id`, and a `null` id returns `null`. `stripRuntimeEntityFields` then removes the per-session ids, `offsetEntityTree` translates the root and every passenger by `-origin`, and the method rewrites `Pos` from the live coordinates minus the origin. An independent `instanceof HangingEntity` branch writes project-relative `TileX/Y/Z`, an independent `instanceof BlockAttachedEntity` branch stores a project-relative `block_pos` through `BlockPos.CODEC`, and present sleeping coordinates are replaced with the floor of the project position. The completed tag is returned as unnamed-root bytes by `LvcCanonicalNbt.encodeUnnamed`.

---

## 6. `captureProjectRelative()` (CompoundTag)

```java
@Nullable
public static byte[] captureProjectRelative(CompoundTag sourceTag, Entity fallbackEntity, Level world,
                                            LvcIntPosition origin) throws IOException
```

This overload avoids a fresh `Entity.save` when a serialized tag already exists  -  its caller passes the EntityDataManager cache and the live entity only to fill gaps. It copies `sourceTag` so the caller's cache entry is never mutated, resolves the fallback type's registry key (returning `null` when that key is unavailable), inserts `id` only when the tag has none, strips runtime ids, and reads `Pos`. A missing `Pos` is replaced from `fallbackEntity`'s live coordinates before `offsetEntityTree` applies `-origin`; `Pos` is then overwritten with the exact absolute position minus the origin. Unlike the entity overload, `TileX/Y/Z` and `block_pos` are synthesized from the fallback entity only when absent, so data already present in the tag wins. `world` is not read in this overload because the tag needs no registry access, and encoding is the only source of `IOException`.

---

## 7. `captureServuxBulkProjectRelative()`

```java
@Nullable
public static byte[] captureServuxBulkProjectRelative(CompoundTag sourceTag, ChunkPos chunkPos, int minY,
                                                      LvcIntPosition origin) throws IOException
```

Servux reports each entity's `Pos` relative to the requested chunk column and vertical range, so this method re-anchors it: project X is `Pos.x + chunkPos.getMinBlockX() - origin.x()`, project Y is `Pos.y + minY - origin.y()`, and project Z is `Pos.z + chunkPos.getMinBlockZ() - origin.z()`. The source tag is copied, runtime ids are stripped, the computed project position replaces `Pos`, and the secondary coordinates (`Tile*`, `block_pos`, `Sleeping*`) are shifted by `-origin` with `offsetEntityNonPositionCoordinates`. The root is not passed through `offsetEntityTree`, because its `Pos` has already been rewritten; the `Passengers` list is handled separately, and each passenger compound is run through `offsetEntityTree` on the assumption that nested passenger positions are absolute. A tag missing `id` or `Pos` returns `null`; a `Pos` present with the wrong shape passes that check, yields a null vector from `NbtUtils.getVec3dCodec`, and is dereferenced without a guard, so the method throws `NullPointerException`.

---

## 8. `materializeForWorld()`

```java
public static CompoundTag materializeForWorld(byte[] canonicalNbt, LvcIntPosition origin) throws IOException
```

Decodes the payload with `LvcCanonicalNbt.decodeUnnamedCompound` (which throws `IOException` when the root is not a compound), strips runtime ids again in case the payload still carries them, and applies `+origin` with `offsetEntityTree`. The result is a world-space tag whose `Pos`, attachment, and sleeping coordinates are absolute, which is what `LvcSemanticWorldApplier.spawnStoredEntitiesForChunk` needs before calling `EntityUtils.createEntityAndPassengersFromNBT`. The tag is freshly decoded and owned by the caller.

---

## 9. `materializeForRegion()`

```java
public static CompoundTag materializeForRegion(byte[] canonicalNbt, LvcIntPosition regionMin) throws IOException
```

Uses the same decode-and-strip sequence as `materializeForWorld` but translates by `-regionMin`, so the returned coordinates are local to a schematic region rather than to the world. `LvcSemanticSchematicBuilder` calls it for each captured entity that falls inside a region and passes the resulting position and tag to Litematica's `EntityInfo`. The method does not test whether the entity still lies inside the region  -  membership was decided by the caller against the project-space position  -  and `IOException` comes from decoding only.

---

## 10. `position()` (byte[])

```java
public static Vec3 position(byte[] canonicalNbt) throws IOException
```

Byte-array convenience overload: it decodes the payload with `LvcCanonicalNbt.decodeUnnamedCompound` and delegates to `position(CompoundTag)`. Its `IOException` contract is the union of the decode failure (non-compound root) and the delegate's missing-`Pos` failure.

---

## 11. `position()` (CompoundTag)

```java
public static Vec3 position(CompoundTag tag) throws IOException
```

Reads `Pos` through `NbtUtils.getVec3dCodec` and translates a `null` result into `IOException("LVC entity payload is missing Pos")`; a present but malformed vector is therefore reported the same way as a missing key. The tag is not modified. Callers use it to learn an entity's project-space position before deciding which export region owns it, and again after materialization to obtain the region-local position.

---

## 12. `offsetEntityTree()`

```java
private static void offsetEntityTree(CompoundTag tag, int x, int y, int z)
```

Applies `offsetEntityCoordinates` to the given tag, then iterates the `Passengers` list and recurses into each `getCompoundOrEmpty` entry, so a root and all of its riders move by the same delta. Only keys that already exist are touched, which keeps the helper valid for entity types without attachment or sleeping state. The recursion terminates because the NBT `Passengers` structure is finite and acyclic.

---

## 13. `stripRuntimeEntityFields()`

```java
private static void stripRuntimeEntityFields(CompoundTag tag)
```

Removes the `LastEntityID` and `entityId` keys and recurses through `Passengers` to remove them there too. Those fields hold ids assigned per session, so leaving them in place would make two otherwise identical entities produce different canonical bytes and break the content-addressed chunk format; the method only deletes keys and never throws.

---

## 14. `offsetEntityCoordinates()`

```java
private static void offsetEntityCoordinates(CompoundTag tag, int x, int y, int z)
```

Translates `Pos` when it is present by rewriting it through `NbtUtils.putVec3dCodec`, then delegates every non-position coordinate to `offsetEntityNonPositionCoordinates`. The split exists so a caller that has already computed a new `Pos` (the Servux path) can reuse the secondary-coordinate handling without translating `Pos` twice.

---

## 15. `offsetEntityNonPositionCoordinates()`

```java
private static void offsetEntityNonPositionCoordinates(CompoundTag tag, int x, int y, int z)
```

Adds the delta to each present integer at `TileX`, `TileY`, and `TileZ`; reads `block_pos` with `BlockPos.CODEC`, offsets the position, and stores it back; and adds the delta to each present `SleepingX`, `SleepingY`, and `SleepingZ`. No key is created when absent, so the tag shape is preserved exactly.

---

## 16. `floor()`

```java
private static int floor(double value)
```

Returns `(int) Math.floor(value)`, used to derive integer sleeping coordinates from a fractional entity position. The cast matches the block-coordinate convention used elsewhere in the capture code.
