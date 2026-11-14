# LvcSemanticWorldApplier — Software Detailed Design

> **API Documentation:** [LvcSemanticWorldApplier.md](./LvcSemanticWorldApplier.md)  
> **Source File:** [LvcSemanticWorldApplier.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticWorldApplier.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `validateChunkTargets()`](#6-validatechunktargets)
- [7. `restoreChunk()` (chunk)](#7-restorechunk-chunk)
- [8. `restoreChunk()` (chunk, forceClientSync)](#8-restorechunk-chunk-forceclientsync)
- [9. `blockEntitiesByIndex()`](#9-blockentitiesbyindex)
- [10. `clearLiveEntitiesInTrackedArea()` (placement, world)](#10-clearliveentitiesintrackedarea-placement-world)
- [11. `clearLiveEntitiesInTrackedArea()` (placement, world, mutationCallback)](#11-clearliveentitiesintrackedarea-placement-world-mutationcallback)
- [12. `clearLiveEntitiesInTrackedArea()` (origin, world, mutationCallback)](#12-clearliveentitiesintrackedarea-origin-world-mutationcallback)
- [13. `spawnStoredEntitiesForChunk()`](#13-spawnstoredentitiesforchunk)
- [14. `discardExistingEntitiesWithUuids()`](#14-discardexistingentitieswithuuids)
- [15. `findEntityInLevel()`](#15-findentityinlevel)
- [16. `clearBlock()`](#16-clearblock)
- [17. `restoreBlock()`](#17-restoreblock)
- [18. `forceBlockState()`](#18-forceblockstate)
- [19. `syncRestoredBlock()`](#19-syncrestoredblock)
- [20. `validateRestoreTarget()`](#20-validaterestoretarget)
- [21. `withPasteUpdateSuppression()`](#21-withpasteupdatesuppression)
- [22. `parseBlockState()`](#22-parseblockstate)
- [23. `parseRestoreBlockState()`](#23-parserestoreblockstate)
- [24. `isRestoredStateAcceptable()`](#24-isrestoredstateacceptable)
- [25. `withPositionContext()`](#25-withpositioncontext)
- [26. `decodeBlockEntity()`](#26-decodeblockentity)
- [27. `WorldMutation` (interface)](#27-worldmutation-interface)
- [28. `run()` (WorldMutation)](#28-run-worldmutation)
- [29. `EntityMutationCallback` (interface)](#29-entitymutationcallback-interface)
- [30. `onEntityMutation()` (EntityMutationCallback)](#30-onentitymutation-entitymutationcallback)
- [31. `EntityRegionBounds` (record)](#31-entityregionbounds-record)
- [32. `of()` (EntityRegionBounds)](#32-of-entityregionbounds)
- [33. `contains()` (EntityRegionBounds)](#33-contains-entityregionbounds)


## Usage

`LvcSemanticWorldApplier` is the only class in the semantic layer that writes blocks and entities into a live level. [`LvcSemanticRestoreEngine`](../task/LvcSemanticRestoreEngine.md) drives it from Litematica task ticks for checkout, discard and clear operations, passing the `ServerLevel` it owns; [`LvcSemanticCheckoutTask`](../task/LvcSemanticCheckoutTask.md) uses the validation/parsing helpers during preflight, and [`LvcAuthoritativeClientSyncTask`](../task/LvcAuthoritativeClientSyncTask.md) uses `syncRestoredBlock` for the final client-facing resend. The class is never constructed and carries no per-operation state: its only shared state is the static block-state parse cache, so every call inherits the calling thread, which must be the thread that owns the level (or at least a thread allowed to mutate it).

---

## 1. Overview

`LvcSemanticWorldApplier` turns the immutable representation of a chunk — a tracked mask, a palette-indexed state array, block-entity payloads and entity NBT records — back into world state. It owns three groups of operations: block placement (`restoreBlock`, `forceBlockState`, `clearBlock`, `syncRestoredBlock` and the chunk-level `restoreChunk`), entity replacement (`clearLiveEntitiesInTrackedArea`, `spawnStoredEntitiesForChunk` with its private UUID helpers), and the parsing/validation plumbing shared by the restore and preflight paths (`validateRestoreTarget`, `parseBlockState`, `parseRestoreBlockState`, `isRestoredStateAcceptable`, `decodeBlockEntity`, `withPositionContext`, `withPasteUpdateSuppression`). The helpers that the checkout preflight and the rewrite scanner must share — `validateRestoreTarget`, `parseRestoreBlockState`, `isRestoredStateAcceptable` and `withPositionContext` — are public precisely so those callers reach the same decisions the applier will make later; the remaining helpers stay private.

The class protects a small set of invariants. No block is written outside world build limits or into an unloaded chunk, because every writer calls `validateRestoreTarget` first. Block updates are suppressed for a whole chunk/rewrite batch through Litematica's `WorldUtils` flag, and the flag is always restored. Stored block states are parsed against `LitematicaSchematic.MINECRAFT_DATA_VERSION`, all air variants are normalized to `Blocks.AIR`, and a placement is only accepted when the read-back state equals the target (or both are air). Existing block entities are detached with a client-invisible barrier before the new state is written, then reloaded from canonical NBT with `loadWithComponents` so no comparator or neighbour notification fires. Entity restore is best-effort and defensive: players are never discarded or spawned from stored data, duplicate UUIDs across chunks are skipped, and per-record failures are logged and skipped instead of aborting the operation. Palettes are still fail-fast: an invalid state string or undecodable payload becomes an `IOException` carrying the chunk, mask index, ordinal and both coordinate systems.

Nested types:
- `WorldMutation`  -  private functional interface for a suppressed block-mutation body; returns an `int` count and may throw `IOException`.
- `EntityMutationCallback`  -  public functional interface used by the entity-clearing overloads to notify the caller once before the first discard.
- `EntityRegionBounds`  -  private record pairing a manifest region with its world-space `AABB`, plus `of` and `contains` helpers.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticWorldApplier.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticWorldApplier.java
skinparam packageStyle rectangle

rectangle "LvcSemanticWorldApplier.java" <<FileLevel>> as file_LvcSemanticWorldApplier {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticWorldApplier {
    component "LvcSemanticWorldApplier.java::<b>EntityRegionBounds()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticWorldApplier.java::<b>LvcSemanticWorldApplier()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticWorldApplier.java::<b>blockEntitiesByIndex()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticWorldApplier.java::<b>clearBlock()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticWorldApplier.java::<b>clearLiveEntitiesInTrackedArea()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticWorldApplier.java::<b>contains()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticWorldApplier.java::<b>decodeBlockEntity()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticWorldApplier.java::<b>discardExistingEntitiesWithUuids()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticWorldApplier.java::<b>findEntityInLevel()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticWorldApplier.java::<b>forceBlockState()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticWorldApplier.java::<b>isRestoredStateAcceptable()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticWorldApplier.java::<b>of()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticWorldApplier.java::<b>parseBlockState()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticWorldApplier.java::<b>parseRestoreBlockState()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticWorldApplier.java::<b>restoreBlock()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticWorldApplier.java::<b>restoreChunk()</b>" <<FunctionLevel>> as m_16
    component "LvcSemanticWorldApplier.java::<b>spawnStoredEntitiesForChunk()</b>" <<FunctionLevel>> as m_17
    component "LvcSemanticWorldApplier.java::<b>syncRestoredBlock()</b>" <<FunctionLevel>> as m_18
    component "LvcSemanticWorldApplier.java::<b>validateChunkTargets()</b>" <<FunctionLevel>> as m_19
    component "LvcSemanticWorldApplier.java::<b>validateRestoreTarget()</b>" <<FunctionLevel>> as m_20
    component "LvcSemanticWorldApplier.java::<b>withPasteUpdateSuppression()</b>" <<FunctionLevel>> as m_21
    component "LvcSemanticWorldApplier.java::<b>withPositionContext()</b>" <<FunctionLevel>> as m_22
  }
}

cloud "LvcUserActionException()" as ext_16
cloud "blockEntityBytes()" as ext_10
cloud "blockState()" as ext_11
cloud "canonicalNbt()" as ext_14
cloud "debug()" as ext_15
cloud "decodeUnnamedCompound()" as ext_7
cloud "discard()" as ext_6
cloud "entities()" as ext_12
cloud "fromList()" as ext_1
cloud "id()" as ext_3
cloud "key()" as ext_18
cloud "materializeForWorld()" as ext_13
cloud "offset()" as ext_2
cloud "position()" as ext_4
cloud "run()" as ext_17
cloud "setBlock()" as ext_5
cloud "storedBlocks()" as ext_9
cloud "warn()" as ext_8

m_1 <--> m_12
m_1 --> ext_1
m_1 --> ext_2
m_1 <--> m_1
m_1 --> ext_3
m_1 <--> m_6
m_1 --> ext_4
m_3 <--> m_3
m_4 --> m_20
m_4 --> ext_5
m_5 <--> m_12
m_5 <--> m_6
m_5 --> ext_6
m_6 --> ext_4
m_7 --> ext_7
m_8 <--> m_9
m_8 --> ext_6
m_10 --> m_20
m_10 --> ext_5
m_10 <--> m_11
m_12 --> ext_1
m_12 --> ext_2
m_12 <--> m_1
m_12 --> ext_3
m_14 <--> m_13
m_15 --> m_20
m_15 --> ext_5
m_15 <--> m_11
m_15 --> ext_8
m_16 <--> m_21
m_16 --> ext_9
m_16 --> ext_10
m_16 --> ext_11
m_16 <--> m_14
m_16 <--> m_7
m_16 --> m_15
m_16 <--> m_22
m_17 --> ext_12
m_17 --> ext_13
m_17 --> ext_14
m_17 --> ext_8
m_17 <--> m_8
m_17 --> ext_15
m_19 --> ext_9
m_19 --> ext_10
m_19 --> m_20
m_19 --> ext_11
m_19 <--> m_13
m_19 <--> m_7
m_19 <--> m_22
m_20 --> ext_16
m_21 --> ext_17
m_22 --> ext_18
@enduml
```

PlantUML sources: [light theme](LvcSemanticWorldApplier_decomposition_light.puml) · [dark theme](LvcSemanticWorldApplier_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import java.io.IOException;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import net.minecraft.core.SectionPos;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.Container;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.entity.BlockEntity;
import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.phys.AABB;
import net.minecraft.world.phys.Vec3;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcUserActionException;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.storage.LvcCanonicalNbt;
import me.arnavpmr.lvc.util.LvcEntityNbt;
import fi.dy.masa.litematica.schematic.LitematicaSchematic;
import fi.dy.masa.litematica.util.BlockUtils;
import fi.dy.masa.litematica.util.EntityUtils;
import fi.dy.masa.litematica.util.WorldUtils;
import fi.dy.masa.malilib.util.nbt.NbtView;
```

- `java.io.IOException`, `javax.annotation.Nullable`  -  the checked failure type every mutation/decoding method declares and the nullability markers on payloads and `findEntityInLevel`.
- `java.util.HashSet`, `java.util.Set`, `java.util.UUID`  -  UUID deduplication when clearing entities and when tracking already-restored entity trees.
- `java.util.List`, `java.util.Map`  -  region vectors/UUID lists and the block-entity index map returned by `blockEntitiesByIndex`.
- `java.util.Objects`  -  the `requireNonNull(blockState, "blockState")` guard in `parseBlockState`.
- `java.util.concurrent.ConcurrentHashMap`, `java.util.concurrent.ConcurrentMap`  -  the static block-state parse cache shared across callers.
- `java.util.HashMap` is imported but no longer referenced in the body; the map construction it used to support now lives in `LvcTrackedBlockCursor.blockEntitiesByIndex`.
- `net.minecraft.core.BlockPos`, `SectionPos`  -  world positions and block-to-chunk-coordinate conversion for bounds checks, diagnostics and per-section lookups.
- `net.minecraft.nbt.CompoundTag`  -  decoded block-entity payloads and entity NBT materialized for spawning.
- `net.minecraft.server.level.ServerLevel`  -  the level type required for UUID-conflict entity scans.
- `net.minecraft.world.Container`, `BlockEntity`, `Level`, `Block`, `Blocks`, `BlockState`  -  the block/block-entity mutation primitives, the air/barrier states and the `UPDATE_*` flag constants.
- `net.minecraft.world.entity.Entity`, `Player`  -  discard/spawn calls, passenger traversal and the player guard.
- `net.minecraft.world.phys.AABB`, `Vec3`  -  region query boxes and entity position containment.
- `me.arnavpmr.lvc.LvcDiagnostics`, `LvcUserActionException`  -  warn/debug output for skipped entities and the reason-carrying exception thrown for invalid restore targets.
- `me.arnavpmr.lvc.model.*`  -  `LvcChunk`/`LvcChunkCoordinate` for stored data and error context, `LvcIntPosition` for origin math, `LvcManifest` for site regions, `LvcSitePlacement` for the placement-origin overloads.
- `LvcCanonicalNbt`, `LvcEntityNbt`  -  decode block-entity payloads and materialize stored entity trees into world coordinates.
- `fi.dy.masa.litematica.schematic.LitematicaSchematic`  -  supplies `MINECRAFT_DATA_VERSION` to the block-state parser.
- `fi.dy.masa.litematica.util.BlockUtils`, `EntityUtils`, `WorldUtils`  -  state-string parsing, entity creation/spawn and the player filter, and paste update suppression.
- `fi.dy.masa.malilib.util.nbt.NbtView`  -  wraps a decoded tag with the level's registry access so `BlockEntity.loadWithComponents` can consume it.

---

## 3. Class Declaration

```java
public final class LvcSemanticWorldApplier
{
```

`final` with only a private constructor: a non-instantiable utility class. It has no base class and implements no interface; its static methods are the semantic layer's write API, and the three nested types are implementation details except for the public `EntityMutationCallback`.

---

## 4. Instance Fields

```java
private static final int RESTORE_BLOCK_FLAGS;
private static final int BLOCK_ENTITY_RESET_FLAGS;
private static final int CLEAR_BLOCK_FLAGS;
private static final ConcurrentMap<String, BlockState> BLOCK_STATE_PARSE_CACHE;
```

| Field | Type | Description |
|-------|------|-------------|
| `RESTORE_BLOCK_FLAGS` | `int` | `Block.UPDATE_CLIENTS \| Block.UPDATE_KNOWN_SHAPE`; passed to every `setBlock` that writes a restored block, so clients receive the new state while shape updates stay suppressed. |
| `BLOCK_ENTITY_RESET_FLAGS` | `int` | `Block.UPDATE_INVISIBLE \| Block.UPDATE_KNOWN_SHAPE`; the barrier that detaches an existing block entity is not sent to clients, so no barrier ever appears on screen. |
| `CLEAR_BLOCK_FLAGS` | `int` | Literal `0x32` (`0x20` drop suppression, `0x10` known shape, `0x2` client update); used for both the barrier and air writes of `clearBlock` so clearing never drops items. |
| `BLOCK_STATE_PARSE_CACHE` | `ConcurrentMap<String, BlockState>` | Process-wide memoization keyed by the exact palette string; populated with `putIfAbsent` and never cleared. Values are successfully parsed states only; failures are never cached. |

---

## 5. Constructor

```java
private LvcSemanticWorldApplier()
```

Private no-op constructor that makes the utility class non-instantiable. It performs no initialization; the four static fields get their values from constant expressions and the cache from a `ConcurrentHashMap` constructor call.

---

## 6. `validateChunkTargets()`

```java
public static void validateChunkTargets(Level world, LvcIntPosition origin, LvcChunkCoordinate coordinate,
                                        LvcChunk chunk) throws IOException
```

Walks `LvcTrackedBlockCursor.storedBlocks(coordinate, origin, chunk)`, so it sees exactly the positions, ordinals and payloads the restore path will later use. For each block it calls `validateRestoreTarget`, reads `block.blockState()`, parses it with `parseBlockState` and decodes the payload with `decodeBlockEntity`, but performs no writes. `blockState` starts as `null` and is assigned only after the target check, which is why a bounds/load failure is reported with the `<unread>` marker; `blockEntityBytes` is captured before the `try` so payload presence is always known. Any exception is wrapped with the action `"validate"` by `withPositionContext` and rethrown, aborting the chunk at the first bad block.

---

## 7. `restoreChunk()` (chunk)

```java
public static int restoreChunk(Level world, LvcIntPosition origin, LvcChunkCoordinate coordinate,
                               LvcChunk chunk) throws IOException
```

Convenience overload that delegates to `restoreChunk(world, origin, coordinate, chunk, false)`. It exists so callers that never force a client sync do not have to pass the flag.

---

## 8. `restoreChunk()` (chunk, forceClientSync)

```java
public static int restoreChunk(Level world, LvcIntPosition origin, LvcChunkCoordinate coordinate,
                               LvcChunk chunk, boolean forceClientSync) throws IOException
```

Wraps the whole per-chunk loop in `withPasteUpdateSuppression`, enabling `WorldUtils` suppression once and restoring it in `finally` even when a block fails. For each stored block it parses the state with `parseRestoreBlockState` (normalizing air), decodes the payload with `decodeBlockEntity` and calls `restoreBlock` with `forceBlockEntityRefresh = false` and the caller's `forceClientSync`; the counter advances only after `restoreBlock` returns. A failure is wrapped with the action `"restore"` and aborts the chunk, leaving the blocks already written in place — the method is not a transaction, which is why callers run the preflight comparisons first. The returned count is the number of tracked blocks in the chunk when no exception occurred.

---

## 9. `blockEntitiesByIndex()`

```java
public static Map<Integer, byte[]> blockEntitiesByIndex(LvcChunk chunk)
```

One-line delegation to `LvcTrackedBlockCursor.blockEntitiesByIndex`, which builds a fresh `HashMap` from each `LvcChunk.BlockEntityRecord.index()` to a cloned `canonicalNbt()`. It is a convenience wrapper on the applier's public surface; no call site in the current tree uses it, because `storedBlocks` calls `LvcTrackedBlockCursor.blockEntitiesByIndex` directly and the schematic exporter builds its own `ChunkView` from `chunk.blockEntities()`. The returned map is mutable and per-call, and the payload arrays are clones, so callers may keep or modify them without affecting the chunk.

---

## 10. `clearLiveEntitiesInTrackedArea()` (placement, world)

```java
public static int clearLiveEntitiesInTrackedArea(LvcManifest.Site site, LvcSitePlacement placement, Level world) throws IOException
```

Delegates with `LvcIntPosition.fromList(placement.origin())` and an empty callback, for callers that do not need a mutation notification. The origin list shape is enforced by `fromList`, which throws `IllegalArgumentException` for anything other than exactly three integers; the placement's `dimension` is not checked here, so the caller must pass the level that matches it.

---

## 11. `clearLiveEntitiesInTrackedArea()` (placement, world, mutationCallback)

```java
public static int clearLiveEntitiesInTrackedArea(LvcManifest.Site site, LvcSitePlacement placement,
                                                 Level world, EntityMutationCallback mutationCallback) throws IOException
```

Adds the callback to the placement-based overload and delegates to the origin-based implementation after converting `placement.origin()`. It performs no level or dimension validation of its own and returns the delegated distinct-entity count.

---

## 12. `clearLiveEntitiesInTrackedArea()` (origin, world, mutationCallback)

```java
public static int clearLiveEntitiesInTrackedArea(LvcManifest.Site site, LvcIntPosition origin,
                                                 Level world, EntityMutationCallback mutationCallback) throws IOException
```

Builds one `EntityRegionBounds` per `site.regions()` entry, then queries each region with `world.getEntities((Entity) null, bounds, EntityUtils.NOT_PLAYER)`. A returned entity is skipped when it is a player, is already removed, or fails the record's half-open `contains` check, and a UUID `HashSet` ensures a candidate is discarded at most once even when regions overlap. The callback is invoked exactly once, immediately before the first `discard()`, so a callback failure aborts before anything is removed; later regions reuse the same set and never notify again. The method returns the number of distinct entities discarded and, because it only touches loaded entities, does not call `validateRestoreTarget`.

---

## 13. `spawnStoredEntitiesForChunk()`

```java
public static int spawnStoredEntitiesForChunk(Level world, LvcIntPosition origin, LvcChunk chunk,
                                              Set<UUID> restoredEntityUuids) throws IOException
```

Iterates `chunk.entities()` and materializes each payload with `LvcEntityNbt.materializeForWorld`, which decodes the canonical tag, strips runtime entity ids and offsets the whole tree by `origin`; its `IOException` propagates and aborts the chunk. `EntityUtils.createEntityAndPassengersFromNBT` builds the entity tree and a null result is logged and skipped. Before spawning, the method collects the UUIDs of the entity and its passengers and rejects the record when any UUID is already in `restoredEntityUuids` (a duplicate stored across chunks) or when any tree member is a player; otherwise it discards server-side entities holding those UUIDs so the stored entity can take over the identity. A final `IllegalStateException` from `spawnEntityAndPassengersInWorld` is logged and skipped, and only a successful spawn adds the tree's UUIDs to the caller's set and increments the returned count.

---

## 14. `discardExistingEntitiesWithUuids()`

```java
private static int discardExistingEntitiesWithUuids(Level world, List<UUID> uuids)
```

Returns `0` immediately unless `world instanceof ServerLevel`, which keeps the applier safe if a client level is ever passed. It walks the UUID list through a `HashSet` so duplicates are examined once, calls `findEntityInLevel` for each and discards a match unless it is a player. The returned count feeds the caller's debug log; the method itself does no logging and does not modify the input list.

---

## 15. `findEntityInLevel()`

```java
@Nullable
private static Entity findEntityInLevel(ServerLevel world, UUID uuid)
```

Iterates `world.getAllEntities()` and returns the first entity whose `getUUID()` equals `uuid`, or `null` when no loaded entity matches. There is no spatial index behind it, so each call is linear in the loaded entity count; it is only used by the restore path, where a stored entity tree has a small fixed number of UUIDs.

---

## 16. `clearBlock()`

```java
public static boolean clearBlock(Level world, BlockPos pos) throws IOException
```

Validates the target before touching the world, so out-of-bounds or unloaded positions fail without a mutation. An air block returns `false` unchanged. When a block entity is present it clears container contents (only when the entity is a `Container`) and sets a barrier with `CLEAR_BLOCK_FLAGS`, then sets air; the barrier step forces the old block entity to be removed rather than carried into the new state, and the flag literal suppresses drops. Without a block entity only the air write happens. The boolean result is the caller's signal that the position actually changed.

---

## 17. `restoreBlock()`

```java
public static void restoreBlock(Level world, BlockPos pos, BlockState state, @Nullable CompoundTag blockEntityNbt,
                                boolean forceBlockEntityRefresh, boolean forceClientSync) throws IOException
```

Validates the target and performs a two-phase placement. If a block entity currently exists, or `forceBlockEntityRefresh` is set with a payload, it clears container contents and writes a barrier with `BLOCK_ENTITY_RESET_FLAGS`, which removes the old entity without a client-visible barrier. It then writes `state` with `RESTORE_BLOCK_FLAGS`, reads the position back and rejects a result that `isRestoredStateAcceptable` does not accept, naming the expected state, the found state and `setBlock`'s return value in the `IOException`. When a payload is present it reloads the block entity through `NbtView.getReader(tag, world.registryAccess())` and `loadWithComponents`, bypassing comparator/neighbour notifications; a missing block entity is only a warning, while a load failure becomes `IOException("Failed to restore LVC block entity at ...")`. `forceClientSync` sends the state explicitly when `setBlock` reports that nothing changed.

---

## 18. `forceBlockState()`

```java
public static void forceBlockState(Level world, BlockPos pos, BlockState state, boolean forceClientSync) throws IOException
```

Repeats `restoreBlock`'s verification without the barrier or block-entity phases: it writes `state` with `RESTORE_BLOCK_FLAGS`, reads the position back and throws `IOException("Failed to reassert LVC block ...")` when the result is not acceptable. It is meant for reasserting a state on a block whose block entity must not be disturbed, and `forceClientSync` resends the state when `setBlock` reported no change. No production code in the current tree calls it; the restore/checkout flows use `restoreBlock`.

---

## 19. `syncRestoredBlock()`

```java
public static void syncRestoredBlock(Level world, BlockPos pos)
```

Reads `world.getBlockState(pos)` and calls `Level.sendBlockUpdated(pos, state, state, RESTORE_BLOCK_FLAGS)`. On the `ServerLevel` used by `LvcAuthoritativeClientSyncTask` that broadcasts the state to tracking clients, which is how positions rewritten under update suppression become visible; passing the same state as old and new makes it an authoritative re-send rather than a transition. The method performs no validation and no write, so callers must pass a position that is already loaded and valid.

---

## 20. `validateRestoreTarget()`

```java
public static void validateRestoreTarget(Level world, BlockPos pos) throws IOException
```

Runs two checks in order: `world.isInWorldBounds(pos)` and `world.hasChunk(SectionPos.blockToSectionCoord(x), blockToSectionCoord(z))`. Each failure throws `LvcUserActionException` — a subclass of `IOException` — carrying `OUT_OF_WORLD_BOUNDS` or `TRACKED_CHUNK_UNLOADED` plus a message naming the position, so the GUI layer can map the failure to a specific user message instead of a generic IO error. The check is cheap and side-effect free; every block-writing method repeats it per block because chunks can unload between steps of a long task.

---

## 21. `withPasteUpdateSuppression()`

```java
private static int withPasteUpdateSuppression(Level world, WorldMutation mutation) throws IOException
```

Reads `WorldUtils.shouldPreventBlockUpdates(world)`, enables suppression with `WorldUtils.setShouldPreventBlockUpdates(world, true)` and runs the mutation. The previous value is restored in `finally`, including when the mutation throws, so a failed chunk cannot leave the shared paste flag stuck on and affect unrelated Litematica operations. The mutation's `int` result is returned unchanged.

---

## 22. `parseBlockState()`

```java
private static BlockState parseBlockState(String blockState) throws IOException
```

Null-checks the string with `Objects.requireNonNull(blockState, "blockState")`, consults `BLOCK_STATE_PARSE_CACHE` and returns a hit immediately. On a miss it calls `BlockUtils.getBlockStateFromString(blockState, LitematicaSchematic.MINECRAFT_DATA_VERSION)`; an empty `Optional` becomes `IOException("Invalid LVC block state: " + blockState)`. The result is stored with `putIfAbsent`, and whichever thread wins the race supplies the shared instance, so one string maps to one `BlockState` for the process lifetime. Failures are not cached, so a repeated bad string re-parses and re-throws.

---

## 23. `parseRestoreBlockState()`

```java
public static BlockState parseRestoreBlockState(String blockState) throws IOException
```

Parses through `parseBlockState` and collapses every air state — `minecraft:air`, `minecraft:cave_air`, `minecraft:void_air` — to `Blocks.AIR.defaultBlockState()`. The normalized value is what the restore path writes and what preflight compares against, so a stored cave_air and live air are treated as the same target. The cache keeps the un-normalized parsed value; the normalization runs on every call.

---

## 24. `isRestoredStateAcceptable()`

```java
public static boolean isRestoredStateAcceptable(BlockState currentState, BlockState targetState)
```

Returns `true` when the two states are `equals`, or when both report `isAir()`; the air clause is what lets a live `minecraft:cave_air` satisfy a stored target that `parseRestoreBlockState` normalized to `minecraft:air`. Every other difference — block identity or any property — is a mismatch, which makes `restoreBlock` throw and makes the preflight scanner record the chunk as dirty.

---

## 25. `withPositionContext()`

```java
public static IOException withPositionContext(String action, LvcChunkCoordinate coordinate, int maskIndex, int trackedOrdinal,
                                               LvcIntPosition projectPos, BlockPos blockPos, @Nullable String blockState,
                                               @Nullable byte[] blockEntityNbt, Exception cause)
```

Formats one diagnostic line from the block's identities: `blockPos`, its real chunk coordinates derived with `SectionPos.blockToSectionCoord`, the project position, the LVC chunk `key()`, the mask index and tracked ordinal, the palette state or `<unread>`, and whether payload bytes were present. It appends `cause.getMessage()` only when that message is non-null and non-blank, then returns `new IOException(message, cause)`; it never returns null and never throws. Callers use it with `throw`, so the original exception survives as the cause while the top-level message carries everything needed to locate a bad palette entry or payload.

---

## 26. `decodeBlockEntity()`

```java
@Nullable
public static CompoundTag decodeBlockEntity(@Nullable byte[] bytes, BlockPos pos) throws IOException
```

Returns `null` for a null array; otherwise decodes the bytes with `LvcCanonicalNbt.decodeUnnamedCompound`, which expects the unnamed root tag the chunk codec writes, then stamps the absolute `x`, `y`, `z` integers from `pos` into the compound. Canonical payloads are encoded with those three keys removed by `LvcCanonicalNbt.encodeBlockEntity`, so the stamp is what makes the tag loadable by `BlockEntity.loadWithComponents`; any pre-existing coordinate keys would be overwritten. Malformed NBT surfaces as the decoder's `IOException`, and the input array is never modified.

---

## 27. `WorldMutation` (interface)

```java
@FunctionalInterface
private interface WorldMutation
```

Private functional interface that gives `withPasteUpdateSuppression` a checked-exception-capable, `int`-returning body. It is declared inside the applier so the suppressed body can be passed as a lambda from `restoreChunk` without exposing a public callback type; `@FunctionalInterface` documents the single abstract method.

---

## 28. `run()` (WorldMutation)

```java
int run() throws IOException
```

Abstract method implemented by the lambda that performs the chunk's block writes. It returns the number of applied blocks, which `withPasteUpdateSuppression` forwards to its caller; an `IOException` propagates after the previous suppression flag has been restored.

---

## 29. `EntityMutationCallback` (interface)

```java
@FunctionalInterface
public interface EntityMutationCallback
```

Public nested functional interface through which the entity-clearing overloads tell a caller that the world is about to change. `LvcSemanticRestoreEngine` implements it as a call to its `notifyWorldMutation`, which writes the operation journal before the first mutation and may throw `IOException`; the interface exists so the applier does not depend on any task class.

---

## 30. `onEntityMutation()` (EntityMutationCallback)

```java
void onEntityMutation() throws IOException
```

Called once per clear operation, immediately before the first `Entity.discard()`. If it throws, the exception propagates out of `clearLiveEntitiesInTrackedArea` and no entity has been discarded yet, which is why the call site deliberately notifies before mutating. The placement overload that omits the callback passes an empty implementation.

---

## 31. `EntityRegionBounds` (record)

```java
private record EntityRegionBounds(String id, LvcIntPosition min, LvcIntPosition size, AABB bounds)
```

Private record used only by the entity clear loop. It precomputes one region's world-space `AABB` so the expensive conversion is done once and the same box is used for the broad-phase query and the containment test. `id`, `min` and `size` are carried along for context but not consulted after construction; the canonical constructor is implicit and performs no validation because `of` supplies already-parsed values.

---

## 32. `of()` (EntityRegionBounds)

```java
private static EntityRegionBounds of(LvcManifest.Region region, LvcIntPosition origin)
```

Reads `region.min()` and `region.size()` through `LvcIntPosition.fromList` (which rejects anything other than three integers with `IllegalArgumentException`), offsets the minimum by `origin`, and builds the `AABB` with maximum `worldMin + size`. The box is therefore half-open: a one-block region spans exactly one block position, and the maximum corner itself is outside the region. `region.id()` is copied into the record for context.

---

## 33. `contains()` (EntityRegionBounds)

```java
private boolean contains(Entity entity)
```

Tests `entity.position()` against `bounds` on all three axes with minimum inclusive and maximum exclusive. It runs after `world.getEntities` because that query returns any entity whose bounding box intersects the region, whereas restore semantics want only entities actually standing inside it. The check uses the position point rather than the entity's bounding box, so tall or wide entities are judged by their `position()` value.
