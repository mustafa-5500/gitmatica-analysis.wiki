# LvcServuxWorldReader

> **Software Detailed Documentation:** [LvcServuxWorldReader_SDD.md](./LvcServuxWorldReader_SDD.md)  
> **Source File:** [LvcServuxWorldReader.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcServuxWorldReader.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcServuxWorldReader (Constructor)](#lvcservuxworldreader-constructor)
- [LvcServuxWorldReader (Constructor, boolean)](#lvcservuxworldreader-constructor-boolean)
- [canReadAt](#canreadat)
- [blockStateAt](#blockstateat)
- [blockEntityNbtAt](#blockentitynbtat)
- [entityRecordsInChunk](#entityrecordsinchunk)
- [entityRecordsFromServuxBulk](#entityrecordsfromservuxbulk)
- [nestedPassengerUuids](#nestedpassengeruuids)
- [collectNestedPassengerUuids](#collectnestedpassengeruuids)
- [entityUuid](#entityuuid)
- [entityRecordsFromClientWorld](#entityrecordsfromclientworld)
- [realColumnsFor](#realcolumnsfor)
- [servuxProjectPosition](#servuxprojectposition)
- [chunkPosFor](#chunkposfor)
- [floor](#floor)
- [See Also](#see-also)


## Usage

`LvcServuxWorldReader` is the [`LvcWorldReader`](LvcWorldReader.md) implementation used when a capture runs through a Servux server, which is the `SERVUX` case of `LvcWorldBackend`. `LvcWorldBackend.createReader` constructs it, and [`LvcCaptureSession`](LvcCaptureSession.md) consumes it one 16x16x16 project chunk at a time. Block states always come from the loaded client chunks through `LvcBlockStateOnlyWorldReader`, while block entities and entities prefer the raw Servux bulk reply recorded by [`LvcServuxBulkEntityCache`](LvcServuxBulkEntityCache.md) and fall back to Litematica's `EntityDataManager` caches and the live client world. Callers must keep the tracked chunks loaded; when `requireFreshBulkReply` is set they must also wait until the bulk reply for the chunk's columns has arrived, because `canReadAt` reports such columns as unreadable until then.

---

## Decomposition Diagram

Function-level call decomposition for `LvcServuxWorldReader.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `blockStateReader` (`LvcBlockStateOnlyWorldReader`)  -  Delegate that answers `canReadAt` and formats block states from the same client level; created by the constructor and never replaced.
- `world` (`Level`)  -  Client level used for registry access, the `getBlockEntity` presence check, and `getEntities` in the fallback path; non-null, validated by the constructor.
- `requireFreshBulkReply` (`boolean`)  -  When `true`, `canReadAt` refuses any column without a recorded Servux bulk reply; assigned once by the constructor.

---

## LvcServuxWorldReader (Constructor)

### Signature
```java
public LvcServuxWorldReader(Level world)
```

### Description
Delegates to the two-argument constructor with `requireFreshBulkReply` set to `false`, so entity and block-entity data may come from the Litematica caches or the live client world whenever no bulk reply exists for a column.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Client level to read from; must be non-null. |

### Returns
`LvcServuxWorldReader` instance.

---

## LvcServuxWorldReader (Constructor, boolean)

### Signature
```java
public LvcServuxWorldReader(Level world, boolean requireFreshBulkReply)
```

### Description
Stores the world after an `Objects.requireNonNull(world, "world")` guard, builds a `LvcBlockStateOnlyWorldReader` over the same level, and records the flag. A `null` world throws `NullPointerException` with the message `world`; the constructor performs no I/O and sends no bulk-data request, so replies are only ever read from the cache.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Client level to read from; must be non-null. |
| `requireFreshBulkReply` | `boolean` | `true` to make every read require a recorded bulk reply for the position's column, `false` to allow cache and live-world fallbacks. |

### Returns
`LvcServuxWorldReader` instance.

---

## canReadAt

### Signature
```java
public boolean canReadAt(LvcIntPosition worldPos)
```

### Description
Returns `false` when `blockStateReader.canReadAt` reports the position's chunk as not loaded. Otherwise, when `requireFreshBulkReply` is set, it also requires `LvcServuxBulkEntityCache.hasReply` for the column computed with `SectionPos.blockToSectionCoord` on X and Z; with the flag clear, any loaded position is readable.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | Absolute world position being captured; its X/Z select the chunk column. |

### Returns
`true` when an authoritative block state can be read from this position, `false` for an unloaded chunk or a missing required bulk reply.

---

## blockStateAt

### Signature
```java
public String blockStateAt(LvcIntPosition worldPos) throws IOException
```

### Description
Delegates to the block-state-only reader, which reads `Level.getBlockState(BlockPos)` and formats it with `LvcMinecraftWorldReader.blockStateString` through a per-instance identity cache. Servux replies carry entities and block entities only, so block states always reflect the client's loaded chunk.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | Absolute world position whose block state is requested. |

### Returns
Canonical block-state string such as `minecraft:repeater[delay=3,facing=north,locked=true,powered=false]`, with property names sorted by name and no brackets when the block has no properties.

---

## blockEntityNbtAt

### Signature
```java
@Nullable
public byte[] blockEntityNbtAt(LvcIntPosition worldPos) throws IOException
```

### Description
When a bulk reply exists for the position's column, the answer comes only from `LvcServuxBulkEntityCache.blockEntityAt`: a tile absent from the reply yields `null` even if Litematica holds a cached tag, which keeps fresh and cached data from being mixed. Without a reply, the method returns `null` when `Level.getBlockEntity` is null, and otherwise encodes Litematica's `EntityDataManager` cache entry for the position when it is present and non-empty. Encoding goes through `LvcCanonicalNbt.encodeBlockEntity`, which can throw `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | Absolute world position of the block entity. |

### Returns
Canonical block-entity NBT bytes, or `null` when the position has no block entity or no usable tag.

---

## entityRecordsInChunk

### Signature
```java
public List<LvcChunk.EntityRecord> entityRecordsInChunk(LvcChunkCoordinate coordinate, LvcIntPosition origin,
                                                        BitSet mask, int sizeX, int sizeY, int sizeZ) throws IOException
```

### Description
Resolves the vanilla chunk columns the project chunk overlaps with `realColumnsFor`, then chooses one strategy for the whole chunk: if every column has a recorded bulk reply it reads the Servux payload (`entityRecordsFromServuxBulk`), otherwise it scans the live client world (`entityRecordsFromClientWorld`). The all-or-nothing test prevents a single chunk record list from mixing request-relative Servux positions with absolute world positions.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Project chunk coordinate; multiplied by the chunk size to get the chunk's project-space minimum. |
| `origin` | `LvcIntPosition` | Project origin, the world position of project coordinate `(0, 0, 0)`; must be the plan's origin. |
| `mask` | `BitSet` | Tracked mask of the chunk, indexed by `LvcCapturePlanner.index(x, y, z, sizeX, sizeY)`; only set positions produce records. |
| `sizeX` | `int` | Chunk size on X; capture always passes `LvcChunk.DEFAULT_SIZE`. |
| `sizeY` | `int` | Chunk size on Y; capture always passes `LvcChunk.DEFAULT_SIZE`. |
| `sizeZ` | `int` | Chunk size on Z; capture always passes `LvcChunk.DEFAULT_SIZE`. |

### Returns
Project-relative entity records for entities inside both the chunk bounds and the tracked mask; empty when nothing qualifies.

---

## entityRecordsFromServuxBulk

### Signature
```java
private List<LvcChunk.EntityRecord> entityRecordsFromServuxBulk(LvcChunkCoordinate coordinate, LvcIntPosition origin,
                                                                BitSet mask, int sizeX, int sizeY, int sizeZ,
                                                                List<ChunkPos> columns) throws IOException
```

### Description
Iterates every cache entry of every column and keeps the entities that belong to this project chunk. A per-call `Set` of runtime ids drops repeated `entityId` values, a set built by `nestedPassengerUuids` drops entities that appear nested under a `Passengers` list, and entries carrying `RootVehicle` or no `Pos` are skipped. Surviving entities are mapped from request-relative to project coordinates, bounds-checked against the chunk and its mask, and encoded with `LvcEntityNbt.captureServuxBulkProjectRelative`; the method ends with a `LvcDiagnostics.debug` line reporting the chunk key, column count, record count and both skip counters.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Project chunk coordinate, used for the local-coordinate offset and the log line. |
| `origin` | `LvcIntPosition` | Project origin subtracted from every entity position. |
| `mask` | `BitSet` | Tracked mask; positions whose mask bit is clear are skipped. |
| `sizeX` | `int` | Chunk size on X. |
| `sizeY` | `int` | Chunk size on Y. |
| `sizeZ` | `int` | Chunk size on Z. |
| `columns` | `List<ChunkPos>` | Vanilla columns of this project chunk, all of which must satisfy `LvcServuxBulkEntityCache.hasReply`. |

### Returns
Entity records built from the bulk payload; never null, possibly empty, and ordered by column then by reply order.

---

## nestedPassengerUuids

### Signature
```java
private Set<UUID> nestedPassengerUuids(List<ChunkPos> columns)
```

### Description
Walks all cache entries of the given columns and calls `collectNestedPassengerUuids` on each tag, returning the union of passenger UUIDs. The set is used to discard passenger copies that Servux also reports as top-level entries, so one ride yields one record.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `columns` | `List<ChunkPos>` | Columns whose cached entries are scanned, at any nesting depth. |

### Returns
Mutable `Set<UUID>` of decodable passenger UUIDs; empty when no entry carries `Passengers`.

---

## collectNestedPassengerUuids

### Signature
```java
private void collectNestedPassengerUuids(CompoundTag entityNbt, Set<UUID> uuids)
```

### Description
Returns immediately when the tag has no `Passengers` list. Otherwise it reads each list element as a compound, adds its decodable UUID via `entityUuid`, and recurses into the element so vehicles inside vehicles are covered.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entityNbt` | `CompoundTag` | Entity tag to scan; not modified. |
| `uuids` | `Set<UUID>` | Accumulator that receives every passenger UUID found. |

### Returns
`void`

---

## entityUuid

### Signature
```java
@Nullable
private UUID entityUuid(CompoundTag entityNbt)
```

### Description
Returns `null` when the tag has no `UUID` field; otherwise decodes it with `UUIDUtil.AUTHLIB_CODEC` using `world.registryAccess().createSerializationContext(NbtOps.INSTANCE)` and returns `Optional.orElse(null)`, so an undecodable value is treated the same as a missing one.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entityNbt` | `CompoundTag` | Entity tag whose `UUID` field is decoded. |

### Returns
The entity UUID, or `null` when absent or undecodable.

---

## entityRecordsFromClientWorld

### Signature
```java
private List<LvcChunk.EntityRecord> entityRecordsFromClientWorld(LvcChunkCoordinate coordinate, LvcIntPosition origin,
                                                                 BitSet mask, int sizeX, int sizeY, int sizeZ) throws IOException
```

### Description
Fallback used when at least one column of the chunk lacks a bulk reply. It builds the chunk's world-space `AABB`, queries `Level.getEntities` with `EntityUtils.NOT_PLAYER`, skips passengers and repeated UUIDs, and keeps entities whose floored position maps inside both the chunk bounds and the tracked mask. The NBT comes from Litematica's `EntityDataManager` cache when that cache has a non-empty tag, otherwise from `LvcEntityNbt.captureProjectRelative(entity, this.world, origin)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Project chunk coordinate, used for the local-coordinate offset. |
| `origin` | `LvcIntPosition` | Project origin subtracted from entity positions. |
| `mask` | `BitSet` | Tracked mask; positions whose mask bit is clear are skipped. |
| `sizeX` | `int` | Chunk size on X. |
| `sizeY` | `int` | Chunk size on Y. |
| `sizeZ` | `int` | Chunk size on Z. |

### Returns
Project-relative entity records in `Level.getEntities` order; empty when no entity qualifies.

---

## realColumnsFor

### Signature
```java
private static List<ChunkPos> realColumnsFor(LvcChunkCoordinate coordinate, LvcIntPosition origin, int sizeX, int sizeZ)
```

### Description
Computes the block range `origin + coordinate * size` through `+ size - 1` on X and Z, converts both ends with `SectionPos.blockToSectionCoord`, and lists every column in the resulting rectangle in X-major, Z-minor order. Y is ignored, so a chunk that spans two block columns on an axis produces two entries on that axis.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Project chunk coordinate. |
| `origin` | `LvcIntPosition` | Project origin; only its X and Z are read. |
| `sizeX` | `int` | Chunk size on X in blocks, positive. |
| `sizeZ` | `int` | Chunk size on Z in blocks, positive. |

### Returns
Mutable `List<ChunkPos>` sized for the full rectangle, never empty for positive sizes.

---

## servuxProjectPosition

### Signature
```java
private static Vec3 servuxProjectPosition(CompoundTag entityNbt, ChunkPos chunkPos, int minY, LvcIntPosition origin)
```

### Description
Converts a request-relative Servux position into project coordinates: the `Pos` vector is read with `fi.dy.masa.malilib.util.nbt.NbtUtils.getVec3dCodec`, then `chunkPos.getMinBlockX()` and `getMinBlockZ()` plus `minY` are added and the origin is subtracted on each axis. The tag must already contain a decodable `Pos`, because the returned vector is dereferenced without a null check.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entityNbt` | `CompoundTag` | Entity tag containing a request-relative `Pos`. |
| `chunkPos` | `ChunkPos` | Column the request covered; supplies its minimum block X and Z. |
| `minY` | `int` | Minimum Y of the request, from `LvcServuxBulkEntityCache.Entry.minY()`. |
| `origin` | `LvcIntPosition` | Project origin subtracted from the absolute result. |

### Returns
`Vec3` in project coordinates; the fractional part of the original position is preserved.

---

## chunkPosFor

### Signature
```java
public static ChunkPos chunkPosFor(LvcSiteWorkPlan.ChunkWork work, LvcIntPosition origin)
```

### Description
Maps a work-plan chunk to its vanilla column: it forms the project position `(coordinate.x * LvcChunk.DEFAULT_SIZE, 0, coordinate.z * LvcChunk.DEFAULT_SIZE)`, offsets it by the origin, and converts X and Z with `SectionPos.blockToSectionCoord`. Only the corner column is returned, and the method currently has no call sites in the source tree.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `work` | `LvcSiteWorkPlan.ChunkWork` | Work item whose `coordinate()` is converted; must be non-null. |
| `origin` | `LvcIntPosition` | Project origin added before the section conversion. |

### Returns
`ChunkPos` of the chunk's minimum corner; Y is ignored.

---

## floor

### Signature
```java
private static int floor(double value)
```

### Description
Casts `Math.floor(value)` to `int`, the same floor-based mapping used for entity bounds checks so a negative coordinate rounds down rather than toward zero.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `double` | Coordinate component to floor. |

### Returns
Floored value as `int`.

---

## See Also

- **Software Detailed Design:** [LvcServuxWorldReader_SDD.md](./LvcServuxWorldReader_SDD.md)
