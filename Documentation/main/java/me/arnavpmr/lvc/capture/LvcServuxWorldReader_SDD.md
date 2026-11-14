# LvcServuxWorldReader — Software Detailed Design

> **API Documentation:** [LvcServuxWorldReader.md](./LvcServuxWorldReader.md)  
> **Source File:** [LvcServuxWorldReader.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcServuxWorldReader.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. Constructor (boolean)](#6-constructor-boolean)
- [7. `canReadAt()`](#7-canreadat)
- [8. `blockStateAt()`](#8-blockstateat)
- [9. `blockEntityNbtAt()`](#9-blockentitynbtat)
- [10. `entityRecordsInChunk()`](#10-entityrecordsinchunk)
- [11. `entityRecordsFromServuxBulk()`](#11-entityrecordsfromservuxbulk)
- [12. `nestedPassengerUuids()`](#12-nestedpassengeruuids)
- [13. `collectNestedPassengerUuids()`](#13-collectnestedpassengeruuids)
- [14. `entityUuid()`](#14-entityuuid)
- [15. `entityRecordsFromClientWorld()`](#15-entityrecordsfromclientworld)
- [16. `realColumnsFor()`](#16-realcolumnsfor)
- [17. `servuxProjectPosition()`](#17-servuxprojectposition)
- [18. `chunkPosFor()`](#18-chunkposfor)
- [19. `floor()`](#19-floor)


## Usage

The reader sits between the capture loop and the network-supplied Servux data: `LvcWorldBackend.createReader` returns one for the `SERVUX` backend, and [`LvcCaptureSession`](LvcCaptureSession.md) calls `canReadAt`, `blockStateAt`, `blockEntityNbtAt` and `entityRecordsInChunk` once per tracked position while the task scheduler advances one chunk per tick. Reading happens on the client thread, so the level and Litematica caches are safe to touch; the only cross-thread contact is with [`LvcServuxBulkEntityCache`](LvcServuxBulkEntityCache.md), whose methods are synchronized because bulk replies are recorded from the netty handler thread. The instance is single-use and cheap: it holds no cursor state, so chunk order and progress live entirely in the capture session.

---

## 1. Overview

The class adapts Servux bulk-entity replies to the project-relative capture format. Servux sends each column's entities and tile entities as request-relative NBT attached to a `ChunkPos` and a Y range; the reader converts those positions into project coordinates (world position minus the plan origin), filters them against the 16x16x16 project chunk and its tracked mask, and re-encodes them through `LvcEntityNbt` so the resulting records are byte-comparable across sessions. Block states are not part of the Servux payload, so the class delegates them to `LvcBlockStateOnlyWorldReader`, which reads the loaded client chunk and shares `LvcMinecraftWorldReader.blockStateString` with the direct backend.

Collaborators are [`LvcServuxBulkEntityCache`](LvcServuxBulkEntityCache.md) for raw replies, Litematica's `EntityDataManager` for cached entity and block-entity tags, `LvcEntityNbt` and `LvcCanonicalNbt` for canonical encoding, [`LvcCapturePlanner`](LvcCapturePlanner.md) for the mask index formula, and `LvcDiagnostics` for the per-chunk counters. The invariant it protects is provenance: a block entity either comes entirely from a fresh reply or entirely from the Litematica cache, and a chunk's entity list comes from one source only, decided by `columns.stream().allMatch(LvcServuxBulkEntityCache::hasReply)`. That keeps request-relative offsets from being applied twice and keeps a partially replied chunk from producing a mixed record set.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcServuxWorldReader.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcServuxWorldReader.java
skinparam packageStyle rectangle

rectangle "LvcServuxWorldReader.java" <<FileLevel>> as file_LvcServuxWorldReader {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcServuxWorldReader {
    component "LvcServuxWorldReader.java::<b>LvcServuxWorldReader()</b>" <<FunctionLevel>> as m_1
    component "LvcServuxWorldReader.java::<b>blockEntityNbtAt()</b>" <<FunctionLevel>> as m_2
    component "LvcServuxWorldReader.java::<b>blockStateAt()</b>" <<FunctionLevel>> as m_3
    component "LvcServuxWorldReader.java::<b>canReadAt()</b>" <<FunctionLevel>> as m_4
    component "LvcServuxWorldReader.java::<b>chunkPosFor()</b>" <<FunctionLevel>> as m_5
    component "LvcServuxWorldReader.java::<b>collectNestedPassengerUuids()</b>" <<FunctionLevel>> as m_6
    component "LvcServuxWorldReader.java::<b>entityRecordsFromClientWorld()</b>" <<FunctionLevel>> as m_7
    component "LvcServuxWorldReader.java::<b>entityRecordsFromServuxBulk()</b>" <<FunctionLevel>> as m_8
    component "LvcServuxWorldReader.java::<b>entityRecordsInChunk()</b>" <<FunctionLevel>> as m_9
    component "LvcServuxWorldReader.java::<b>entityUuid()</b>" <<FunctionLevel>> as m_10
    component "LvcServuxWorldReader.java::<b>floor()</b>" <<FunctionLevel>> as m_11
    component "LvcServuxWorldReader.java::<b>nestedPassengerUuids()</b>" <<FunctionLevel>> as m_12
    component "LvcServuxWorldReader.java::<b>realColumnsFor()</b>" <<FunctionLevel>> as m_13
    component "LvcServuxWorldReader.java::<b>servuxProjectPosition()</b>" <<FunctionLevel>> as m_14
  }
}

cloud "EntityRecord()" as ext_11
cloud "LvcBlockStateOnlyWorldReader()" as ext_1
cloud "LvcIntPosition()" as ext_6
cloud "blockEntityAt()" as ext_3
cloud "captureProjectRelative()" as ext_10
cloud "captureServuxBulkProjectRelative()" as ext_15
cloud "chunkPos()" as ext_14
cloud "contains()" as ext_8
cloud "debug()" as ext_16
cloud "encodeBlockEntity()" as ext_4
cloud "entriesFor()" as ext_12
cloud "getInstance()" as ext_5
cloud "hasReply()" as ext_2
cloud "index()" as ext_9
cloud "key()" as ext_17
cloud "nbt()" as ext_13
cloud "offset()" as ext_7
cloud "read()" as ext_18

m_1 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_3 <--> m_3
m_4 <--> m_4
m_4 --> ext_2
m_5 --> ext_6
m_5 --> ext_7
m_6 --> ext_8
m_6 <--> m_10
m_6 --> m_6
m_7 --> ext_6
m_7 --> ext_7
m_7 <--> m_11
m_7 --> ext_9
m_7 --> ext_5
m_7 --> ext_10
m_7 --> ext_11
m_8 --> ext_6
m_8 <--> m_12
m_8 --> ext_12
m_8 --> ext_13
m_8 <--> m_10
m_8 --> ext_8
m_8 <--> m_14
m_8 --> ext_14
m_8 <--> m_11
m_8 --> ext_9
m_8 --> ext_15
m_8 --> ext_11
m_8 --> ext_16
m_8 --> ext_17
m_9 <--> m_13
m_9 <--> m_8
m_9 <--> m_7
m_10 --> ext_8
m_10 --> ext_18
m_11 <--> m_11
m_12 --> ext_12
m_12 --> m_6
m_12 --> ext_13
@enduml
```

PlantUML sources: [light theme](LvcServuxWorldReader_decomposition_light.puml) · [dark theme](LvcServuxWorldReader_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.capture;
```

```java
import java.io.IOException;
import java.util.ArrayList;
import java.util.BitSet;
import java.util.HashSet;
import java.util.List;
import java.util.Objects;
import java.util.Set;
import java.util.UUID;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import net.minecraft.core.SectionPos;
import net.minecraft.core.UUIDUtil;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.nbt.ListTag;
import net.minecraft.nbt.NbtOps;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.level.ChunkPos;
import net.minecraft.world.level.Level;
import net.minecraft.world.phys.AABB;
import net.minecraft.world.phys.Vec3;
import fi.dy.masa.litematica.data.EntityDataManager;
import fi.dy.masa.litematica.util.EntityUtils;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.storage.LvcCanonicalNbt;
import me.arnavpmr.lvc.util.LvcEntityNbt;
```

- `java.io.IOException`  -  declared by the two encoding paths and by `entityRecordsInChunk`; canonical NBT encoding can fail.
- `java.util.ArrayList`, `BitSet`, `HashSet`, `List`, `Set`, `UUID`  -  record lists, the tracked mask, dedupe sets, and entity identity.
- `java.util.Objects`  -  `requireNonNull` guard in the constructor.
- `javax.annotation.Nullable`  -  marks the block-entity payload and the decoded UUID as optional.
- `net.minecraft.core.BlockPos`, `SectionPos`, `UUIDUtil`  -  block positions, block-to-column conversion, and the UUID codec.
- `net.minecraft.nbt.CompoundTag`, `ListTag`, `NbtOps`  -  Servux payload inspection and UUID deserialization.
- `net.minecraft.world.entity.Entity`, `net.minecraft.world.level.Level`, `ChunkPos`  -  the fallback world scan and column keys.
- `net.minecraft.world.phys.AABB`, `Vec3`  -  query box and floating-point entity positions.
- `fi.dy.masa.litematica.data.EntityDataManager`, `fi.dy.masa.litematica.util.EntityUtils`  -  Litematica's per-entity/per-block-entity tag cache and its `NOT_PLAYER` predicate.
- `me.arnavpmr.lvc.LvcDiagnostics`  -  per-chunk debug counters.
- `me.arnavpmr.lvc.model.LvcChunk`, `LvcChunkCoordinate`, `LvcIntPosition`  -  the record type produced, the chunk key, and integer coordinates.
- `me.arnavpmr.lvc.storage.LvcCanonicalNbt`  -  canonical block-entity bytes.
- `me.arnavpmr.lvc.util.LvcEntityNbt`  -  request-relative and absolute entity capture.

---

## 3. Class Declaration

```java
public final class LvcServuxWorldReader implements LvcWorldReader
{
```

`final` and a single interface: the class is one backend implementation selected by `LvcWorldBackend`, with no extension point. Implementing `LvcWorldReader` means the capture session cannot tell it apart from the direct reader, so backend choice stays in `LvcWorldBackend.createReader`.

---

## 4. Instance Fields

```java
private final LvcBlockStateOnlyWorldReader blockStateReader;
private final Level world;
private final boolean requireFreshBulkReply;
```

| Field | Type | Description |
|-------|------|-------------|
| `blockStateReader` | `LvcBlockStateOnlyWorldReader` | Delegate created in the constructor over the same level; owns the block-state identity cache, so per-reader caching is shared across every position of a capture. |
| `world` | `Level` | Client level used for `getBlockEntity`, `getEntities`, and `registryAccess()` when decoding UUIDs; final and non-null. |
| `requireFreshBulkReply` | `boolean` | Strictness switch read only by `canReadAt`; `true` makes the reader usable only after the bulk reply for the column exists. |

---

## 5. Constructor

```java
public LvcServuxWorldReader(Level world)
```

Delegates to the two-argument constructor with `requireFreshBulkReply = false`. The default is permissive because a reader created for a one-off read (for example a scan that already accepted lossy data) should not fail just because no bulk request was ever issued.

---

## 6. Constructor (boolean)

```java
public LvcServuxWorldReader(Level world, boolean requireFreshBulkReply)
```

Initialization order is fixed: the world is validated with `Objects.requireNonNull(world, "world")`, then `blockStateReader` is built from that same validated world, then the flag is assigned. No Servux request is issued and no cache lookup happens here, so the object can be constructed before the bulk data exists; `requireFreshBulkReply = true` merely makes `canReadAt` report `false` until the reply appears. A null world aborts the constructor with `NullPointerException("world")` before any field is assigned.

---

## 7. `canReadAt()`

```java
public boolean canReadAt(LvcIntPosition worldPos)
```

Two gates in order. First the delegate's chunk-loaded check; a `false` there short-circuits and the Servux cache is never consulted. Second, only when `requireFreshBulkReply` is set, a `LvcServuxBulkEntityCache.hasReply` lookup for the column derived from `SectionPos.blockToSectionCoord` on X and Z. The method is a pure query: it does not request data, block, or wait, which is why the scheduled tasks call `LvcServuxBulkRequestPlanner` before each chunk instead of relying on this method to synchronize.

---

## 8. `blockStateAt()`

```java
public String blockStateAt(LvcIntPosition worldPos) throws IOException
```

Straight delegation to `blockStateReader.blockStateAt`. The delegate constructs a `BlockPos`, reads `Level.getBlockState`, and returns a cached canonical string from its `IdentityHashMap`, so repeated reads inside one chunk cost a hash lookup rather than string formatting. Servux does not transmit block states, so this path is identical to the `COMMANDS` backend and the reader inherits its limitation: the client must have the chunk loaded.

---

## 9. `blockEntityNbtAt()`

```java
@Nullable
public byte[] blockEntityNbtAt(LvcIntPosition worldPos) throws IOException
```

The method branches once on reply availability and then never mixes sources. With a reply, `LvcServuxBulkEntityCache.blockEntityAt` returns a defensive copy of the tile tag or `null`, and `null` is final: the Litematica cache is not consulted, so a tile the server omitted cannot reappear from stale client data. Without a reply, it requires a live `Level.getBlockEntity` to exist before reading `EntityDataManager.getInstance().getCache().getBlockEntityNbtFromCache(pos)`, which prevents caching a tag at a position whose block entity was since removed. Both non-empty tags go through `LvcCanonicalNbt.encodeBlockEntity`, whose `IOException` propagates to the capture session, where it aborts the chunk step.

---

## 10. `entityRecordsInChunk()`

```java
public List<LvcChunk.EntityRecord> entityRecordsInChunk(LvcChunkCoordinate coordinate, LvcIntPosition origin,
                                                        BitSet mask, int sizeX, int sizeY, int sizeZ) throws IOException
```

Resolves `columns = realColumnsFor(...)` once, then evaluates `columns.stream().allMatch(LvcServuxBulkEntityCache::hasReply)`. When every column has a reply the Servux path runs; otherwise the whole chunk falls back to the client-world scan, even if most columns did reply. That single decision is the class's central invariant, because the two paths interpret the same entity differently (request-relative versus absolute position), and mixing them inside one chunk would produce inconsistent records for the same build. Both branches return project-relative records; the caller does not learn which branch ran.

---

## 11. `entityRecordsFromServuxBulk()`

```java
private List<LvcChunk.EntityRecord> entityRecordsFromServuxBulk(LvcChunkCoordinate coordinate, LvcIntPosition origin,
                                                                BitSet mask, int sizeX, int sizeY, int sizeZ,
                                                                List<ChunkPos> columns) throws IOException
```

Algorithm, in order. It computes `chunkMinProject` from the coordinate times the chunk size and builds `passengerUuids` up front so the filter does not depend on iteration order. For each column, for each cached entry, it reads the optional `entityId` and the optional `UUID`; a runtime id already seen increments `skippedRuntimeDuplicates` and the entry is dropped, and a UUID present in `passengerUuids` increments `skippedPassengerEntries` and is dropped. Entries with `RootVehicle` or without `Pos` are then discarded, the remaining position is converted with `servuxProjectPosition`, floored, offset by `chunkMinProject`, range-checked against the chunk, and checked against the mask via `LvcCapturePlanner.index`. Survivors are encoded with `LvcEntityNbt.captureServuxBulkProjectRelative`, which returns `null` for tags without `id` or `Pos`, and only non-null bytes become records.

Two ordering details matter. The runtime id is registered (`capturedRuntimeIds.add`) before the `RootVehicle`, mask, and bounds tests, so the first entry carrying an id claims it even if that entry is then discarded; later duplicates stay skipped. And the runtime-id filter runs before the passenger filter, so a passenger copy that carries the same `entityId` as its vehicle is already gone. The trailing `LvcDiagnostics.debug` reports `coordinate.key()`, the column count, the record count, and both skip counters, which is the only observability into how much the server-side data was pruned.

---

## 12. `nestedPassengerUuids()`

```java
private Set<UUID> nestedPassengerUuids(List<ChunkPos> columns)
```

Builds the passenger UUID set for one chunk by walking every cached entry of every column and recursing through `collectNestedPassengerUuids`. The result is a fresh mutable `HashSet` owned by the caller, so the caller may keep it for the duration of `entityRecordsFromServuxBulk` without affecting the cache. Because it scans all entries rather than only top-level ones, a passenger nested two levels deep is still recognized when Servux also emits it as a standalone entity.

---

## 13. `collectNestedPassengerUuids()`

```java
private void collectNestedPassengerUuids(CompoundTag entityNbt, Set<UUID> uuids)
```

Recursive depth-first walk over the `Passengers` list. It returns immediately when the key is absent, otherwise reads the list with `getListOrEmpty`, takes each element with `getCompoundOrEmpty`, decodes its UUID through `entityUuid`, and recurses into the element. `entityUuid` returning `null` (missing or unreadable `UUID`) only means that particular passenger is not added; the walk continues, and malformed list entries degrade to empty compounds rather than throwing.

---

## 14. `entityUuid()`

```java
@Nullable
private UUID entityUuid(CompoundTag entityNbt)
```

Guards on `contains("UUID")` to avoid paying for a failed decode on the many entries that carry no UUID, then reads the field with `UUIDUtil.AUTHLIB_CODEC` and a serialization context built from `world.registryAccess()` and `NbtOps.INSTANCE`. `Optional.orElse(null)` collapses a decode failure into the same result as absence, so a corrupt UUID silently disables the passenger or duplicate filter for that entity instead of aborting the capture.

---

## 15. `entityRecordsFromClientWorld()`

```java
private List<LvcChunk.EntityRecord> entityRecordsFromClientWorld(LvcChunkCoordinate coordinate, LvcIntPosition origin,
                                                                 BitSet mask, int sizeX, int sizeY, int sizeZ) throws IOException
```

The pre-Servux behavior, kept as the fallback. It derives `chunkMinProject` and `chunkMinWorld`, builds an `AABB` from that corner to corner plus the chunk sizes, and asks `Level.getEntities((Entity) null, bounds, EntityUtils.NOT_PLAYER)` for candidates, excluding players because they are never part of a build. Each entity is skipped when `isPassenger()` is true or when its UUID was already recorded; the floored local coordinates are then range-checked and mask-checked exactly as in the Servux path. The tag source prefers Litematica's cached entity NBT when non-empty and otherwise serializes the live entity, so a partially synced client still produces records for entities the cache has seen.

---

## 16. `realColumnsFor()`

```java
private static List<ChunkPos> realColumnsFor(LvcChunkCoordinate coordinate, LvcIntPosition origin, int sizeX, int sizeZ)
```

Pure arithmetic, no world access. The project chunk is expanded to absolute block bounds (`origin + coordinate * size` and that plus `size - 1`), both ends are converted with `SectionPos.blockToSectionCoord`, and the rectangle is enumerated X-major with `new ArrayList<>` pre-sized to the product of the axis counts. Because a 16-block chunk aligned to the origin is exactly one column, the usual result is a single-element list; a non-aligned origin can produce up to four columns, which is precisely the condition that makes the "all columns replied" test meaningful. Y is ignored: Servux replies are per column regardless of height.

---

## 17. `servuxProjectPosition()`

```java
private static Vec3 servuxProjectPosition(CompoundTag entityNbt, ChunkPos chunkPos, int minY, LvcIntPosition origin)
```

Implements the Servux coordinate convention: request-relative X and Z are offsets from `chunkPos.getMinBlockX()`/`getMinBlockZ()`, and request-relative Y is an offset from the request's `minY`. The method adds those bases and subtracts the project origin, producing the project-space vector used for bounds checks; the fractional part is preserved so an entity standing at `x.7` stays distinguishable from one at `x.2`. The `Pos` vector is obtained from `NbtUtils.getVec3dCodec` without a null check, so every caller must have verified the key exists — `entityRecordsFromServuxBulk` does that with `!entityNbt.contains("Pos")`.

---

## 18. `chunkPosFor()`

```java
public static ChunkPos chunkPosFor(LvcSiteWorkPlan.ChunkWork work, LvcIntPosition origin)
```

Static mapping from a work item to the column of its minimum corner. It uses `LvcChunk.DEFAULT_SIZE` rather than the chunk's recorded sizes, because work-plan chunks are always default-sized, and it sets the Y component to `0` since only X and Z feed `SectionPos.blockToSectionCoord`. The method has no call sites in the current source tree; the Servux request planner keeps its own equivalent loop because it needs every column of a chunk, not just the corner.

---

## 19. `floor()`

```java
private static int floor(double value)
```

One-line helper: `(int) Math.floor(value)`. It is used for entity positions, where the plain `(int)` cast would round negative coordinates toward zero and push a block at `y = -0.5` into `y = 0`, so flooring keeps the local-coordinate math consistent with block membership.
