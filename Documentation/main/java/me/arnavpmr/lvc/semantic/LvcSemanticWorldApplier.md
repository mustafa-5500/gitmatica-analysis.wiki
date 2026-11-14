# LvcSemanticWorldApplier

> **Software Detailed Documentation:** [LvcSemanticWorldApplier_SDD.md](./LvcSemanticWorldApplier_SDD.md)  
> **Source File:** [LvcSemanticWorldApplier.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticWorldApplier.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticWorldApplier (Constructor)](#lvcsemanticworldapplier-constructor)
- [validateChunkTargets](#validatechunktargets)
- [restoreChunk (chunk)](#restorechunk-chunk)
- [restoreChunk (chunk, forceClientSync)](#restorechunk-chunk-forceclientsync)
- [blockEntitiesByIndex](#blockentitiesbyindex)
- [clearLiveEntitiesInTrackedArea (placement, world)](#clearliveentitiesintrackedarea-placement-world)
- [clearLiveEntitiesInTrackedArea (placement, world, mutationCallback)](#clearliveentitiesintrackedarea-placement-world-mutationcallback)
- [clearLiveEntitiesInTrackedArea (origin, world, mutationCallback)](#clearliveentitiesintrackedarea-origin-world-mutationcallback)
- [spawnStoredEntitiesForChunk](#spawnstoredentitiesforchunk)
- [discardExistingEntitiesWithUuids](#discardexistingentitieswithuuids)
- [findEntityInLevel](#findentityinlevel)
- [clearBlock](#clearblock)
- [restoreBlock](#restoreblock)
- [forceBlockState](#forceblockstate)
- [syncRestoredBlock](#syncrestoredblock)
- [validateRestoreTarget](#validaterestoretarget)
- [withPasteUpdateSuppression](#withpasteupdatesuppression)
- [parseBlockState](#parseblockstate)
- [parseRestoreBlockState](#parserestoreblockstate)
- [isRestoredStateAcceptable](#isrestoredstateacceptable)
- [withPositionContext](#withpositioncontext)
- [decodeBlockEntity](#decodeblockentity)
- [WorldMutation (interface)](#worldmutation-interface)
- [run](#run)
- [EntityMutationCallback (interface)](#entitymutationcallback-interface)
- [onEntityMutation](#onentitymutation)
- [EntityRegionBounds (record)](#entityregionbounds-record)
- [of](#of)
- [contains](#contains)
- [See Also](#see-also)


## Usage

`LvcSemanticWorldApplier` is the write side of the semantic layer: a stateless helper that turns stored LVC chunk data back into live blocks and entities in a level. [`LvcSemanticRestoreEngine`](../task/LvcSemanticRestoreEngine.md) calls the block, entity and clear methods during checkout, discard and clear operations; [`LvcSemanticCheckoutTask`](../task/LvcSemanticCheckoutTask.md) uses the validation and parsing helpers during preflight; [`LvcAuthoritativeClientSyncTask`](../task/LvcAuthoritativeClientSyncTask.md) calls `syncRestoredBlock` after the restore. The class is never instantiated and holds no per-operation state. Every world-mutating method expects to run on the thread that owns the level, and the block writers call `validateRestoreTarget` themselves before touching the world.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticWorldApplier.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `RESTORE_BLOCK_FLAGS` (`int`)  -  `Block.UPDATE_CLIENTS | Block.UPDATE_KNOWN_SHAPE`, the flag set passed to every `setBlock` that writes a restored LVC block.
- `BLOCK_ENTITY_RESET_FLAGS` (`int`)  -  `Block.UPDATE_INVISIBLE | Block.UPDATE_KNOWN_SHAPE`, the flags for the intermediate barrier placement that drops an existing block entity without notifying clients.
- `CLEAR_BLOCK_FLAGS` (`int`)  -  literal `0x32` (client update `0x2`, known shape `0x10`, drop suppression `0x20`) used by the clear path so clearing does not spawn item drops.
- `BLOCK_STATE_PARSE_CACHE` (`ConcurrentMap<String, BlockState>`)  -  process-wide, unbounded memoization of state strings parsed by `parseBlockState`; it is never cleared and is safe for concurrent readers.

---

## LvcSemanticWorldApplier (Constructor)

### Signature
```java
private LvcSemanticWorldApplier()
```

### Description
Private no-op constructor that prevents instantiation; every declared member is static.

### Parameters
None.

### Returns
`LvcSemanticWorldApplier` instance.

---

## validateChunkTargets

### Signature
```java
public static void validateChunkTargets(Level world, LvcIntPosition origin, LvcChunkCoordinate coordinate,
                                        LvcChunk chunk) throws IOException
```

### Description
Dry-runs the restore path for every stored block of `chunk` without writing to the world: it validates each target position, reads the palette state, parses it and decodes the block-entity bytes. The first failure is rethrown through `withPositionContext` with the action `"validate"` and the block's position data; success returns normally.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level used for the bounds and chunk-load checks; it is not mutated. |
| `origin` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Site placement origin; a world position is `origin + projectPos`. |
| `coordinate` | [`LvcChunkCoordinate`](../model/LvcChunkCoordinate.md) | LVC chunk being validated, used to derive positions from its tracked mask. |
| `chunk` | [`LvcChunk`](../model/LvcChunk.md) | Chunk record whose tracked mask and palette supply the blocks to check. |

### Returns
`void`

---

## restoreChunk (chunk)

### Signature
```java
public static int restoreChunk(Level world, LvcIntPosition origin, LvcChunkCoordinate coordinate,
                               LvcChunk chunk) throws IOException
```

### Description
Convenience overload that restores with `forceClientSync` disabled; it delegates to the five-argument method.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Target level; each block is validated before it is written. |
| `origin` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Site placement origin used to map project positions into the world. |
| `coordinate` | [`LvcChunkCoordinate`](../model/LvcChunkCoordinate.md) | LVC chunk whose stored blocks are applied. |
| `chunk` | [`LvcChunk`](../model/LvcChunk.md) | Chunk record holding the tracked mask, palette states and block-entity payloads. |

### Returns
`int`  -  number of blocks successfully restored.

---

## restoreChunk (chunk, forceClientSync)

### Signature
```java
public static int restoreChunk(Level world, LvcIntPosition origin, LvcChunkCoordinate coordinate,
                               LvcChunk chunk, boolean forceClientSync) throws IOException
```

### Description
Restores every stored block of one chunk under a single Litematica block-update suppression window, so the chunk applies like a paste instead of triggering neighbour reactions block by block. For each tracked block it parses the palette state, decodes the block-entity payload and calls `restoreBlock`; the count is incremented after each successful block. A failure is wrapped with the action `"restore"` and aborts the chunk, and the suppression flag is restored in a `finally` block.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Target level; each block is validated before it is written. |
| `origin` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Site placement origin used to map project positions into the world. |
| `coordinate` | [`LvcChunkCoordinate`](../model/LvcChunkCoordinate.md) | LVC chunk whose stored blocks are applied. |
| `chunk` | [`LvcChunk`](../model/LvcChunk.md) | Chunk record holding the tracked mask, palette states and block-entity payloads. |
| `forceClientSync` | `boolean` | Forwarded to `restoreBlock`: resend the state to clients when `setBlock` reports no change. |

### Returns
`int`  -  number of blocks successfully restored.

---

## blockEntitiesByIndex

### Signature
```java
public static Map<Integer, byte[]> blockEntitiesByIndex(LvcChunk chunk)
```

### Description
Delegates to `LvcTrackedBlockCursor.blockEntitiesByIndex` and returns a new `HashMap` from tracked-mask index to the canonical NBT bytes of the block entity at that index. Entries exist only for positions that store a block entity; each returned array is a fresh clone.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunk` | [`LvcChunk`](../model/LvcChunk.md) | Chunk whose block-entity records are indexed. |

### Returns
`Map<Integer, byte[]>`  -  mutable map keyed by tracked-mask index; possibly empty.

---

## clearLiveEntitiesInTrackedArea (placement, world)

### Signature
```java
public static int clearLiveEntitiesInTrackedArea(LvcManifest.Site site, LvcSitePlacement placement, Level world) throws IOException
```

### Description
Convenience overload for callers that need no mutation notification: it derives the origin from `placement.origin()` and passes a no-op callback to the origin-based method.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | [`LvcManifest.Site`](../model/LvcManifest.md) | Site whose regions define the area to sweep. |
| `placement` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Placement supplying the site origin; its origin list must hold three integers. |
| `world` | `Level` | Level to remove entities from. |

### Returns
`int`  -  number of distinct entities discarded.

---

## clearLiveEntitiesInTrackedArea (placement, world, mutationCallback)

### Signature
```java
public static int clearLiveEntitiesInTrackedArea(LvcManifest.Site site, LvcSitePlacement placement,
                                                 Level world, EntityMutationCallback mutationCallback) throws IOException
```

### Description
Convenience overload that converts `placement.origin()` with `LvcIntPosition.fromList` and delegates to the origin-based method.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | [`LvcManifest.Site`](../model/LvcManifest.md) | Site whose regions define the area to sweep. |
| `placement` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Placement supplying the site origin; its origin list must hold three integers. |
| `world` | `Level` | Level to remove entities from. |
| `mutationCallback` | `EntityMutationCallback` | Invoked once before the first discard. |

### Returns
`int`  -  number of distinct entities discarded.

---

## clearLiveEntitiesInTrackedArea (origin, world, mutationCallback)

### Signature
```java
public static int clearLiveEntitiesInTrackedArea(LvcManifest.Site site, LvcIntPosition origin,
                                                 Level world, EntityMutationCallback mutationCallback) throws IOException
```

### Description
Discards every non-player entity whose position lies inside one of `site.regions()` as placed at `origin`. Each region's world-space `AABB` is queried with `world.getEntities(..., EntityUtils.NOT_PLAYER)` and the results are filtered again by `contains`, so an entity is removed only when its position is inside the box; UUIDs deduplicate hits across overlapping regions, and the callback fires exactly once, immediately before the first discard. Returns the number of distinct entities discarded.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | [`LvcManifest.Site`](../model/LvcManifest.md) | Site whose regions define the area to sweep. |
| `origin` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Site placement origin added to each region's `min`. |
| `world` | `Level` | Level to remove entities from. |
| `mutationCallback` | `EntityMutationCallback` | Notified once before the first discard so the caller can record that the world is about to change. |

### Returns
`int`  -  number of distinct entities discarded (`0` when the regions are empty or contain no matching entity).

---

## spawnStoredEntitiesForChunk

### Signature
```java
public static int spawnStoredEntitiesForChunk(Level world, LvcIntPosition origin, LvcChunk chunk,
                                              Set<UUID> restoredEntityUuids) throws IOException
```

### Description
Rebuilds the non-block entities stored in `chunk`. Each `EntityRecord`'s canonical NBT is materialized with `LvcEntityNbt.materializeForWorld`, created together with its passengers, and spawned only if no UUID in its tree is already in `restoredEntityUuids`, no entity in the tree is a player, and the spawn does not throw `IllegalStateException`; existing server-side entities holding those UUIDs are discarded first. Successful UUIDs are added to `restoredEntityUuids`, and skipped records are reported through `LvcDiagnostics`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level to spawn into; it must be a `ServerLevel` for UUID-conflict discards to happen. |
| `origin` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Site placement origin used to offset the stored entity tree into world coordinates. |
| `chunk` | [`LvcChunk`](../model/LvcChunk.md) | Chunk whose entity records are restored. |
| `restoredEntityUuids` | `Set<UUID>` | Caller-owned set of UUIDs already restored; it is read and appended to, never copied. |

### Returns
`int`  -  number of entity records spawned (`0` when the chunk stores no entities or all are skipped).

---

## discardExistingEntitiesWithUuids

### Signature
```java
private static int discardExistingEntitiesWithUuids(Level world, List<UUID> uuids)
```

### Description
Discards the currently loaded entities that already use one of `uuids`, skipping players and deduplicating the list. Only a `ServerLevel` is searched: on any other `Level` the method returns `0` without touching the world. Each UUID costs a full `getAllEntities()` scan through `findEntityInLevel`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level searched for UUID conflicts; non-server levels are ignored. |
| `uuids` | `List<UUID>` | UUIDs of a stored entity tree; may contain duplicates and is not modified. |

### Returns
`int`  -  number of existing non-player entities discarded.

---

## findEntityInLevel

### Signature
```java
@Nullable
private static Entity findEntityInLevel(ServerLevel world, UUID uuid)
```

### Description
Scans `world.getAllEntities()` linearly and returns the first entity whose `getUUID()` equals `uuid`, or `null` when no loaded entity matches. It backs the UUID-conflict check before a stored entity is spawned and is O(n) in the number of loaded entities per call.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `ServerLevel` | Server level whose loaded entities are scanned. |
| `uuid` | `UUID` | UUID to look for. |

### Returns
The matching `Entity`, or `null` when none is loaded.

---

## clearBlock

### Signature
```java
public static boolean clearBlock(Level world, BlockPos pos) throws IOException
```

### Description
Validates the target and then removes the block at `pos`. An air position is left untouched and reported with `false`. When a block entity is present its container contents are cleared and the position is first set to a barrier with `CLEAR_BLOCK_FLAGS` (drop suppression is part of the flag literal) before being set to air, which guarantees the block entity is removed; without a block entity the position goes straight to air.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level whose block is cleared. |
| `pos` | `BlockPos` | World position to clear; must pass the restore-target validation. |

### Returns
`boolean`  -  `true` when a non-air block was cleared, `false` when the position already held air.

---

## restoreBlock

### Signature
```java
public static void restoreBlock(Level world, BlockPos pos, BlockState state, @Nullable CompoundTag blockEntityNbt,
                                boolean forceBlockEntityRefresh, boolean forceClientSync) throws IOException
```

### Description
Places `state` at `pos` and verifies the result. An existing block entity is detached first by clearing any container contents and setting a barrier with `BLOCK_ENTITY_RESET_FLAGS`; the same barrier step runs when `forceBlockEntityRefresh` is set and a payload exists even if no block entity is currently present. A non-null payload is then loaded into the placed block entity through `NbtView` and `loadWithComponents`, which applies the NBT without comparator or neighbour notifications. An unacceptable resulting state or a block-entity load failure throws `IOException`; a missing block entity only logs a warning and returns after the block itself was placed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level receiving the block; the caller is expected to have updates suppressed. |
| `pos` | `BlockPos` | World position to write; must pass the restore-target validation. |
| `state` | `BlockState` | Target block state to place. |
| `blockEntityNbt` | `CompoundTag` | Block-entity payload with absolute coordinates, or `null` for a block without stored NBT. |
| `forceBlockEntityRefresh` | `boolean` | Forces the barrier round-trip when a payload exists, so the block entity is recreated from scratch. |
| `forceClientSync` | `boolean` | Sends a block update when `setBlock` reports that nothing changed. |

### Returns
`void`

---

## forceBlockState

### Signature
```java
public static void forceBlockState(Level world, BlockPos pos, BlockState state, boolean forceClientSync) throws IOException
```

### Description
Re-asserts `state` at `pos` without block-entity handling or the barrier round-trip, then verifies the resulting state and throws an `IOException` naming the expected and found states when the placement did not take. `forceClientSync` triggers `sendBlockUpdated` when `setBlock` reports that nothing changed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level receiving the block state. |
| `pos` | `BlockPos` | World position to re-assert; must pass the restore-target validation. |
| `state` | `BlockState` | Block state to place. |
| `forceClientSync` | `boolean` | Resends the state to clients when the placement made no change. |

### Returns
`void`

---

## syncRestoredBlock

### Signature
```java
public static void syncRestoredBlock(Level world, BlockPos pos)
```

### Description
Reads the current block state at `pos` and sends it to clients with `sendBlockUpdated(pos, state, state, RESTORE_BLOCK_FLAGS)`. It is used by `LvcAuthoritativeClientSyncTask` on a `ServerLevel` to make client worlds match positions restored without normal block updates; it neither validates the target nor mutates the level.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level whose state is read and broadcast. |
| `pos` | `BlockPos` | Position whose current state is sent. |

### Returns
`void`

---

## validateRestoreTarget

### Signature
```java
public static void validateRestoreTarget(Level world, BlockPos pos) throws IOException
```

### Description
Checks that `pos` is inside the level's build limits and that its chunk is loaded, throwing `LvcUserActionException` (an `IOException`) with reason `OUT_OF_WORLD_BOUNDS` or `TRACKED_CHUNK_UNLOADED` and a message naming the position. Every block-mutating entry point calls it before writing.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level whose bounds and loaded chunks are checked. |
| `pos` | `BlockPos` | Position that is about to be written. |

### Returns
`void`

---

## withPasteUpdateSuppression

### Signature
```java
private static int withPasteUpdateSuppression(Level world, WorldMutation mutation) throws IOException
```

### Description
Runs `mutation` with Litematica's block-update suppression enabled. It reads the current `WorldUtils.shouldPreventBlockUpdates` value, sets it to `true`, runs the mutation and restores the previous value in a `finally` block, so a thrown `IOException` cannot leave suppression on.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level whose suppression flag is toggled for the duration of the mutation. |
| `mutation` | `WorldMutation` | Body that performs the block writes and returns a count. |

### Returns
`int`  -  the value returned by `mutation.run()`.

---

## parseBlockState

### Signature
```java
private static BlockState parseBlockState(String blockState) throws IOException
```

### Description
Parses a palette state string with `BlockUtils.getBlockStateFromString(blockState, LitematicaSchematic.MINECRAFT_DATA_VERSION)` and memoizes the result in `BLOCK_STATE_PARSE_CACHE`. A null string fails in `Objects.requireNonNull`; a string the parser cannot resolve throws `IOException("Invalid LVC block state: ...")`. A `putIfAbsent` race is resolved in favour of the already stored value, so concurrent callers share one `BlockState` instance.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockState` | `String` | Palette entry such as `minecraft:stone`; non-null and non-empty for a successful parse. |

### Returns
Parsed `BlockState`, exactly as written (no air normalization).

---

## parseRestoreBlockState

### Signature
```java
public static BlockState parseRestoreBlockState(String blockState) throws IOException
```

### Description
Parses a palette string through `parseBlockState` and normalizes anything `isAir()` — including `minecraft:cave_air` and `minecraft:void_air` — to `Blocks.AIR.defaultBlockState()`. Restore code uses this so every stored air variant becomes plain air.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockState` | `String` | Palette entry to parse and normalize. |

### Returns
Parsed `BlockState`, with all air variants replaced by `Blocks.AIR.defaultBlockState()`.

---

## isRestoredStateAcceptable

### Signature
```java
public static boolean isRestoredStateAcceptable(BlockState currentState, BlockState targetState)
```

### Description
Compares the world's current state with the target: equal states are accepted, and so is any air/air pair, because air variants are interchangeable for restore purposes. Everything else is rejected and causes `restoreBlock` or the preflight scan to treat the position as mismatched.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentState` | `BlockState` | State currently present in the world. |
| `targetState` | `BlockState` | State the stored chunk wants at the position. |

### Returns
`boolean`  -  `true` when the states are equal or both `isAir()`.

---

## withPositionContext

### Signature
```java
public static IOException withPositionContext(String action, LvcChunkCoordinate coordinate, int maskIndex, int trackedOrdinal,
                                               LvcIntPosition projectPos, BlockPos blockPos, @Nullable String blockState,
                                               @Nullable byte[] blockEntityNbt, Exception cause)
```

### Description
Builds the standard diagnostic `IOException` for one block. The message names the failed action, the world position, the project position, the LVC chunk key, the real chunk coordinates computed from `blockPos`, the mask index, the tracked ordinal, the state string (`<unread>` when null) and whether a block-entity payload was present. The cause's message is appended when non-blank, and the cause is attached to the returned exception.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `String` | Verb phrase inserted into `"Failed to <action> LVC block at ..."`, e.g. `"restore"`. |
| `coordinate` | [`LvcChunkCoordinate`](../model/LvcChunkCoordinate.md) | LVC chunk of the failing block; its `key()` is included. |
| `maskIndex` | `int` | Tracked-mask index of the block within its chunk volume. |
| `trackedOrdinal` | `int` | Compact ordinal among set mask bits, used to index the palette. |
| `projectPos` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Site-local position of the block. |
| `blockPos` | `BlockPos` | World position of the block. |
| `blockState` | `String` | Palette state, or `null` when it could not be read before the failure. |
| `blockEntityNbt` | `byte[]` | Stored payload bytes, or `null`; only presence is recorded. |
| `cause` | `Exception` | Failure being wrapped; attached as the exception cause. |

### Returns
`IOException`  -  a new exception with the assembled message and the supplied cause.

---

## decodeBlockEntity

### Signature
```java
@Nullable
public static CompoundTag decodeBlockEntity(@Nullable byte[] bytes, BlockPos pos) throws IOException
```

### Description
Decodes a stored canonical block-entity payload with `LvcCanonicalNbt.decodeUnnamedCompound` and writes the absolute `x`, `y`, `z` integers from `pos` into the compound, which is what `BlockEntity.loadWithComponents` expects. Canonical payloads are encoded without those coordinate keys, so the stamp supplies them. A null payload returns `null`; invalid NBT throws `IOException` from the decoder. The input array is not modified.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `bytes` | `byte[]` | Canonical unnamed-compound payload, or `null`. |
| `pos` | `BlockPos` | World position whose coordinates are stamped into the decoded tag. |

### Returns
`CompoundTag`  -  a new tag with absolute coordinates, or `null` when `bytes` was null.

---

## WorldMutation (interface)

### Signature
```java
@FunctionalInterface
private interface WorldMutation
```

### Description
Nested functional interface for a body that must run under block-update suppression. `withPasteUpdateSuppression` is its only consumer; it may throw `IOException` and returns an `int` count.

### Parameters
None.

### Returns
`WorldMutation`  -  the functional interface implemented by lambdas passed to `withPasteUpdateSuppression`.

---

## run

### Signature
```java
int run() throws IOException
```

### Description
Performs the block mutations and returns their count. The result is forwarded unchanged by `withPasteUpdateSuppression` after the previous suppression flag has been restored.

### Parameters
None.

### Returns
`int`  -  caller-defined result, normally the number of blocks restored.

---

## EntityMutationCallback (interface)

### Signature
```java
@FunctionalInterface
public interface EntityMutationCallback
```

### Description
Nested functional interface through which the entity-clearing overloads notify a caller that the world is about to be mutated. It exists so the restore engine can record the mutation once per operation without the applier depending on task classes.

### Parameters
None.

### Returns
`EntityMutationCallback`  -  the functional interface implemented by callers of the entity-clearing overloads.

---

## onEntityMutation

### Signature
```java
void onEntityMutation() throws IOException
```

### Description
Called once, immediately before the first entity is discarded in `clearLiveEntitiesInTrackedArea`; if it throws, nothing has been discarded yet. `LvcSemanticRestoreEngine` uses it to write the operation journal before the world changes.

### Parameters
None.

### Returns
`void`

---

## EntityRegionBounds (record)

### Signature
```java
private record EntityRegionBounds(String id, LvcIntPosition min, LvcIntPosition size, AABB bounds)
```

### Description
Nested record combining one manifest region with its world-space bounding box: `min` and `size` are the site-local values from `LvcManifest.Region`, `bounds` is the box translated by the placement origin and used for the entity query. The canonical constructor is implicit and performs no validation; `of` is the only construction path used by the class, and only `bounds` is consulted after construction (`id`, `min` and `size` are carried along for context).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `id` | `String` | Region id, copied from `LvcManifest.Region.id()`. |
| `min` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Site-local minimum corner. |
| `size` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Site-local extent per axis. |
| `bounds` | `AABB` | World-space box `[origin + min, origin + min + size)` used for queries and containment. |

### Returns
`EntityRegionBounds`  -  immutable region descriptor used by the entity clear loop.

---

## of

### Signature
```java
private static EntityRegionBounds of(LvcManifest.Region region, LvcIntPosition origin)
```

### Description
Converts a manifest region into world-space bounds: it reads `region.min()` and `region.size()` with `LvcIntPosition.fromList`, adds `origin` to the minimum, and builds an `AABB` whose maximum is the minimum plus the size (so the box is half-open). A region vector without exactly three integers fails in `LvcIntPosition.fromList` with `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `region` | [`LvcManifest.Region`](../model/LvcManifest.md) | Manifest region supplying `id`, `min` and `size`. |
| `origin` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Site placement origin added to the region minimum. |

### Returns
`EntityRegionBounds`  -  the region's world-space box.

---

## contains

### Signature
```java
private boolean contains(Entity entity)
```

### Description
Tests the entity's `position()` against the stored `bounds` on all three axes: minimum inclusive, maximum exclusive. It is used after the coarse `AABB` query to exclude entities that the query returned but whose position lies just outside the region.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entity` | `Entity` | Entity whose current position is tested. |

### Returns
`boolean`  -  `true` when the entity position lies inside the half-open box.

---

## See Also

- **Software Detailed Design:** [LvcSemanticWorldApplier_SDD.md](./LvcSemanticWorldApplier_SDD.md)
