# LvcSemanticSchematicBuilder

> **Software Detailed Documentation:** [LvcSemanticSchematicBuilder_SDD.md](./LvcSemanticSchematicBuilder_SDD.md)  
> **Source File:** [LvcSemanticSchematicBuilder.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticSchematicBuilder.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticSchematicBuilder (Constructor)](#lvcsemanticschematicbuilder-constructor)
- [buildWorkingTreeSchematic (Path)](#buildworkingtreeschematic-path)
- [buildWorkingTreeSchematic (Path, ServerLevel)](#buildworkingtreeschematic-path-serverlevel)
- [buildSchematic (ChunkObjectReader)](#buildschematic-chunkobjectreader)
- [buildSchematic (ChunkObjectReader, ServerLevel)](#buildschematic-chunkobjectreader-serverlevel)
- [beginSchematicBuild (ChunkObjectReader)](#beginschematicbuild-chunkobjectreader)
- [beginSchematicBuild (ChunkObjectReader, ServerLevel)](#beginschematicbuild-chunkobjectreader-serverlevel)
- [beginSchematicBuild (ChunkObjectReader, ServerLevel, BlockInclusionPredicate)](#beginschematicbuild-chunkobjectreader-serverlevel-blockinclusionpredicate)
- [buildAirSchematic](#buildairschematic)
- [BuildSession (class)](#buildsession-class)
- [BuildSession (Constructor)](#buildsession-constructor)
- [isComplete](#iscomplete)
- [processedChunks](#processedchunks)
- [totalChunks](#totalchunks)
- [includedBlocks](#includedblocks)
- [structureVoidBlocks](#structurevoidblocks)
- [processNextChunk](#processnextchunk)
- [result](#result)
- [createRegionViews](#createregionviews)
- [createRegionsByChunk](#createregionsbychunk)
- [uniqueRegionName](#uniqueregionname)
- [createSelection](#createselection)
- [readChunks](#readchunks)
- [ChunkObjectReader (interface)](#chunkobjectreader-interface)
- [readObject](#readobject)
- [BlockInclusionPredicate (interface)](#blockinclusionpredicate-interface)
- [include](#include)
- [TargetBlock (record)](#targetblock-record)
- [blockEntityBytes (TargetBlock)](#blockentitybytes-targetblock)
- [createContainerMap](#createcontainermap)
- [createBlockEntityMap](#createblockentitymap)
- [createEntityListMap](#createentitylistmap)
- [populateSchematicChunk](#populateschematicchunk)
- [populateSchematic](#populateschematic)
- [resolveChunkBlock](#resolvechunkblock)
- [parseBlockState](#parseblockstate)
- [decodeBlockEntity](#decodeblockentity)
- [promoteContainerComponentItems](#promotecontainercomponentitems)
- [itemStackFromContainerComponentSlot](#itemstackfromcontainercomponentslot)
- [blockPosToArray](#blockpostoarray)
- [blockPosFromList](#blockposfromlist)
- [blockPosFromIntPosition](#blockposfromintposition)
- [RegionView (record)](#regionview-record)
- [contains (LvcIntPosition)](#contains-lvcintposition)
- [contains (Vec3)](#contains-vec3)
- [ChunkBlock (record)](#chunkblock-record)
- [BuildStats (record)](#buildstats-record)
- [ChunkView (record)](#chunkview-record)
- [from](#from)
- [See Also](#see-also)


## Usage

`LvcSemanticSchematicBuilder` turns the chunk objects recorded in an LVC manifest into a `LitematicaSchematic` that Litematica can render, paste or export. It is the read side of the semantic pipeline: the overlay, export, remote-apply and commit-snapshot paths either open a `BuildSession` with `beginSchematicBuild` and step one chunk per scheduler tick, or call the eager `buildSchematic`/`buildWorkingTreeSchematic` helpers when a blocking call is acceptable. Every entry point is static and the class is never instantiated. Callers supply a `ChunkObjectReader` mapping a manifest object id to chunk bytes; the working-tree overload wires `LvcChunkStore.readObject` itself. The manifest site must have at least one region, and the placement must carry an origin of exactly three coordinates.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticSchematicBuilder.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticSchematicBuilder.java
skinparam packageStyle rectangle

rectangle "LvcSemanticSchematicBuilder.java" <<FileLevel>> as file_LvcSemanticSchematicBuilder {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticSchematicBuilder {
    component "LvcSemanticSchematicBuilder.java::<b>BuildSession()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticSchematicBuilder.java::<b>BuildStats()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticSchematicBuilder.java::<b>ChunkBlock()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticSchematicBuilder.java::<b>ChunkView()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticSchematicBuilder.java::<b>LvcSemanticSchematicBuilder()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticSchematicBuilder.java::<b>RegionView()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticSchematicBuilder.java::<b>TargetBlock()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticSchematicBuilder.java::<b>beginSchematicBuild()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticSchematicBuilder.java::<b>blockEntityBytes()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticSchematicBuilder.java::<b>blockPosFromIntPosition()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticSchematicBuilder.java::<b>blockPosFromList()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticSchematicBuilder.java::<b>blockPosToArray()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticSchematicBuilder.java::<b>buildAirSchematic()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticSchematicBuilder.java::<b>buildSchematic()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticSchematicBuilder.java::<b>buildWorkingTreeSchematic()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticSchematicBuilder.java::<b>contains()</b>" <<FunctionLevel>> as m_16
    component "LvcSemanticSchematicBuilder.java::<b>createBlockEntityMap()</b>" <<FunctionLevel>> as m_17
    component "LvcSemanticSchematicBuilder.java::<b>createContainerMap()</b>" <<FunctionLevel>> as m_18
    component "LvcSemanticSchematicBuilder.java::<b>createEntityListMap()</b>" <<FunctionLevel>> as m_19
    component "LvcSemanticSchematicBuilder.java::<b>createRegionViews()</b>" <<FunctionLevel>> as m_20
    component "LvcSemanticSchematicBuilder.java::<b>createRegionsByChunk()</b>" <<FunctionLevel>> as m_21
    component "LvcSemanticSchematicBuilder.java::<b>createSelection()</b>" <<FunctionLevel>> as m_22
    component "LvcSemanticSchematicBuilder.java::<b>decodeBlockEntity()</b>" <<FunctionLevel>> as m_23
    component "LvcSemanticSchematicBuilder.java::<b>from()</b>" <<FunctionLevel>> as m_24
    component "LvcSemanticSchematicBuilder.java::<b>includedBlocks()</b>" <<FunctionLevel>> as m_25
    component "LvcSemanticSchematicBuilder.java::<b>isComplete()</b>" <<FunctionLevel>> as m_26
    component "LvcSemanticSchematicBuilder.java::<b>itemStackFromContainerComponentSlot()</b>" <<FunctionLevel>> as m_27
    component "LvcSemanticSchematicBuilder.java::<b>parseBlockState()</b>" <<FunctionLevel>> as m_28
    component "LvcSemanticSchematicBuilder.java::<b>populateSchematic()</b>" <<FunctionLevel>> as m_29
    component "LvcSemanticSchematicBuilder.java::<b>populateSchematicChunk()</b>" <<FunctionLevel>> as m_30
    component "LvcSemanticSchematicBuilder.java::<b>processNextChunk()</b>" <<FunctionLevel>> as m_31
    component "LvcSemanticSchematicBuilder.java::<b>processedChunks()</b>" <<FunctionLevel>> as m_32
    component "LvcSemanticSchematicBuilder.java::<b>promoteContainerComponentItems()</b>" <<FunctionLevel>> as m_33
    component "LvcSemanticSchematicBuilder.java::<b>readChunks()</b>" <<FunctionLevel>> as m_34
    component "LvcSemanticSchematicBuilder.java::<b>resolveChunkBlock()</b>" <<FunctionLevel>> as m_35
    component "LvcSemanticSchematicBuilder.java::<b>result()</b>" <<FunctionLevel>> as m_36
    component "LvcSemanticSchematicBuilder.java::<b>structureVoidBlocks()</b>" <<FunctionLevel>> as m_37
    component "LvcSemanticSchematicBuilder.java::<b>totalChunks()</b>" <<FunctionLevel>> as m_38
    component "LvcSemanticSchematicBuilder.java::<b>uniqueRegionName()</b>" <<FunctionLevel>> as m_39
  }
}

cloud "LvcIntPosition()" as ext_17
cloud "blockEntities()" as ext_4
cloud "blockEntitiesByIndex()" as ext_21
cloud "blockEntityNbt()" as ext_19
cloud "blockState()" as ext_18
cloud "blockStateAtTrackedOrdinal()" as ext_3
cloud "canonicalNbt()" as ext_6
cloud "debug()" as ext_30
cloud "decode()" as ext_27
cloud "entities()" as ext_10
cloud "fromList()" as ext_14
cloud "getValue()" as ext_15
cloud "id()" as ext_31
cloud "include()" as ext_22
cloud "index()" as ext_5
cloud "key()" as ext_29
cloud "materializeContainerLoot()" as ext_23
cloud "materializeForRegion()" as ext_25
cloud "of()" as ext_28
cloud "offset()" as ext_16
cloud "origin()" as ext_12
cloud "parse()" as ext_26
cloud "position()" as ext_24
cloud "projectPosition()" as ext_20
cloud "put()" as ext_2
cloud "readObject()" as ext_13
cloud "site()" as ext_11
cloud "sizeX()" as ext_7
cloud "sizeY()" as ext_8
cloud "sizeZ()" as ext_9
cloud "trackedMask()" as ext_1

m_1 <--> m_18
m_1 <--> m_17
m_1 <--> m_19
m_1 <--> m_21
m_4 <--> m_24
m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_4 --> ext_5
m_4 --> ext_6
m_4 <--> m_4
m_4 --> ext_7
m_4 --> ext_8
m_4 --> ext_9
m_4 --> ext_10
m_6 <--> m_16
m_7 <--> m_9
m_8 --> ext_11
m_8 <--> m_20
m_8 <--> m_11
m_8 --> ext_12
m_8 <--> m_22
m_8 --> m_1
m_13 --> ext_11
m_13 <--> m_22
m_13 <--> m_20
m_14 <--> m_8
m_14 <--> m_26
m_14 --> m_31
m_14 <--> m_36
m_15 <--> m_14
m_15 --> ext_13
m_17 --> ext_2
m_18 --> ext_2
m_19 --> ext_2
m_20 <--> m_6
m_20 <--> m_39
m_20 --> ext_14
m_21 --> ext_2
m_21 --> ext_15
m_22 <--> m_11
m_22 --> ext_12
m_22 <--> m_12
m_22 --> ext_16
m_22 <--> m_10
m_24 --> ext_1
m_24 --> ext_2
m_24 --> ext_3
m_24 --> ext_4
m_24 --> ext_5
m_24 --> ext_6
m_24 <--> m_4
m_24 --> ext_7
m_24 --> ext_8
m_24 --> ext_9
m_24 --> ext_10
m_29 --> ext_17
m_29 <--> m_35
m_29 <--> m_28
m_29 --> ext_18
m_29 --> ext_19
m_29 <--> m_23
m_29 <--> m_33
m_29 --> ext_2
m_30 --> ext_20
m_30 --> ext_7
m_30 --> ext_8
m_30 --> ext_9
m_30 --> ext_17
m_30 --> ext_15
m_30 <--> m_28
m_30 --> ext_21
m_30 <--> m_7
m_30 --> ext_22
m_30 <--> m_16
m_30 <--> m_23
m_30 <--> m_33
m_30 --> ext_23
m_30 --> ext_16
m_30 <--> m_10
m_30 --> ext_2
m_30 --> ext_10
m_30 --> ext_24
m_30 --> ext_6
m_30 --> ext_25
m_30 --> m_2
m_31 <--> m_26
m_31 --> ext_26
m_31 --> ext_27
m_31 --> ext_13
m_31 --> ext_15
m_31 --> ext_28
m_31 <--> m_30
m_31 <--> m_24
m_31 --> ext_4
m_31 --> ext_10
m_31 <--> m_25
m_31 <--> m_37
m_33 <--> m_16
m_33 <--> m_27
m_33 --> ext_2
m_34 --> ext_26
m_34 --> ext_27
m_34 --> ext_13
m_34 --> ext_15
m_34 --> ext_2
m_34 <--> m_24
m_35 --> ext_29
m_35 --> ext_7
m_35 --> ext_8
m_35 --> ext_9
m_35 --> ext_5
m_35 --> m_3
m_35 --> ext_21
m_36 <--> m_26
m_36 --> ext_30
m_39 --> ext_31
@enduml
```

PlantUML sources: [light theme](LvcSemanticSchematicBuilder_decomposition_light.puml) · [dark theme](LvcSemanticSchematicBuilder_decomposition_dark.puml)

---

## LvcSemanticSchematicBuilder (Constructor)

### Signature
```java
private LvcSemanticSchematicBuilder()
```

### Description
Private no-op constructor that keeps the final utility class non-instantiable; all behavior is exposed through static methods and the nested `BuildSession` type.

### Parameters
None.

### Returns
`LvcSemanticSchematicBuilder` instance.

---

## buildWorkingTreeSchematic (Path)

### Signature
```java
public static LitematicaSchematic buildWorkingTreeSchematic(Path repositoryDirectory, LvcManifest manifest,
                                                     String siteId, LvcSitePlacement placement) throws IOException
```

### Description
Convenience overload that forwards to the five-argument form with `lootPreviewWorld` set to `null`, so container loot tables are not materialized. The repository directory is not checked here; the delegate performs the null guard.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root that contains the `objects` directory; must be non-null. |
| `manifest` | `LvcManifest` | Project manifest holding the site and its full chunk hashes. |
| `siteId` | `String` | Id of the site to build; passed to `manifest.site`. |
| `placement` | `LvcSitePlacement` | Site-to-world origin applied on top of project coordinates. |

### Returns
A fully populated `LitematicaSchematic` whose metadata name is `manifest.name()`.

---

## buildWorkingTreeSchematic (Path, ServerLevel)

### Signature
```java
public static LitematicaSchematic buildWorkingTreeSchematic(Path repositoryDirectory, LvcManifest manifest,
                                                     String siteId, LvcSitePlacement placement,
                                                     @javax.annotation.Nullable ServerLevel lootPreviewWorld) throws IOException
```

### Description
Eager working-tree build. It requires `repositoryDirectory` (a `NullPointerException` naming the parameter otherwise) and runs `buildSchematic` with a reader that resolves every full hash through `LvcChunkStore.readObject`, so a missing object file surfaces as the `IOException` from `Files.readAllBytes`. A non-null `lootPreviewWorld` enables container loot-table materialization while block entities are placed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root containing the content-addressed object store; non-null. |
| `manifest` | `LvcManifest` | Project manifest holding the site and its full chunk hashes. |
| `siteId` | `String` | Id of the site to build. |
| `placement` | `LvcSitePlacement` | Site-to-world origin applied on top of project coordinates. |
| `lootPreviewWorld` | `ServerLevel` | Optional authoritative server level used to roll container loot tables; `null` leaves loot NBT untouched. |

### Returns
A populated `LitematicaSchematic` built from the working-tree chunk objects.

---

## buildSchematic (ChunkObjectReader)

### Signature
```java
public static LitematicaSchematic buildSchematic(LvcManifest manifest, String siteId, LvcSitePlacement placement,
                                          ChunkObjectReader objectReader) throws IOException
```

### Description
Delegates to the loot-preview overload with a `null` world, so no loot materialization is attempted. It is equivalent to opening a session and draining it in one call.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Project manifest holding the site and chunk hashes; non-null. |
| `siteId` | `String` | Id of the site to build. |
| `placement` | `LvcSitePlacement` | Site-to-world origin applied on top of project coordinates. |
| `objectReader` | `ChunkObjectReader` | Resolves object ids to stored chunk bytes; non-null. |

### Returns
A fully populated `LitematicaSchematic`.

---

## buildSchematic (ChunkObjectReader, ServerLevel)

### Signature
```java
public static LitematicaSchematic buildSchematic(LvcManifest manifest, String siteId, LvcSitePlacement placement,
                                          ChunkObjectReader objectReader,
                                          @javax.annotation.Nullable ServerLevel lootPreviewWorld) throws IOException
```

### Description
Runs the build to completion on the calling thread: it opens a session with `beginSchematicBuild`, calls `processNextChunk()` until `isComplete()`, then returns `result()`. Failures from the reader, the chunk codec, block-state parsing, the inclusion predicate or entity NBT decoding propagate and leave the partially filled schematic unreachable. Use `beginSchematicBuild` when the work must be spread over scheduler ticks.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Project manifest holding the site and chunk hashes. |
| `siteId` | `String` | Id of the site to build. |
| `placement` | `LvcSitePlacement` | Site-to-world origin applied on top of project coordinates. |
| `objectReader` | `ChunkObjectReader` | Resolves object ids to stored chunk bytes. |
| `lootPreviewWorld` | `ServerLevel` | Optional server level used to roll container loot tables; `null` disables loot materialization. |

### Returns
A fully populated `LitematicaSchematic` with metadata stamped by `BuildSession.result()`.

---

## beginSchematicBuild (ChunkObjectReader)

### Signature
```java
public static BuildSession beginSchematicBuild(LvcManifest manifest, String siteId, LvcSitePlacement placement,
                                               ChunkObjectReader objectReader) throws IOException
```

### Description
Forwards to the full form with both optional collaborators `null`: no loot preview and no block-inclusion predicate. Every tracked block that falls inside a region is written.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Project manifest; non-null. |
| `siteId` | `String` | Site id resolved through `manifest.site`. |
| `placement` | `LvcSitePlacement` | Site-to-world origin; non-null. |
| `objectReader` | `ChunkObjectReader` | Object id to bytes resolver; non-null. |

### Returns
A `BuildSession` that has not processed any chunk yet.

---

## beginSchematicBuild (ChunkObjectReader, ServerLevel)

### Signature
```java
public static BuildSession beginSchematicBuild(LvcManifest manifest, String siteId, LvcSitePlacement placement,
                                               ChunkObjectReader objectReader,
                                               @javax.annotation.Nullable ServerLevel lootPreviewWorld) throws IOException
```

### Description
Forwards to the full form with a `null` block-inclusion predicate while keeping the optional loot-preview world.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Project manifest; non-null. |
| `siteId` | `String` | Site id resolved through `manifest.site`. |
| `placement` | `LvcSitePlacement` | Site-to-world origin; non-null. |
| `objectReader` | `ChunkObjectReader` | Object id to bytes resolver; non-null. |
| `lootPreviewWorld` | `ServerLevel` | Optional server level used for container loot materialization. |

### Returns
A `BuildSession` configured for loot preview and full block inclusion.

---

## beginSchematicBuild (ChunkObjectReader, ServerLevel, BlockInclusionPredicate)

### Signature
```java
public static BuildSession beginSchematicBuild(LvcManifest manifest, String siteId, LvcSitePlacement placement,
                                               ChunkObjectReader objectReader,
                                               @javax.annotation.Nullable ServerLevel lootPreviewWorld,
                                               @javax.annotation.Nullable BlockInclusionPredicate blockInclusionPredicate) throws IOException
```

### Description
Creates the empty Litematica schematic and the incremental builder around it. The four required arguments are null-checked, the site is resolved with `manifest.site(siteId)` (unknown ids throw `IllegalArgumentException`), and a site with no regions is rejected with `IOException`. Each manifest region becomes a `RegionView` with a schematic-unique sub-region name, and an `AreaSelection` is built from boxes offset by the placement origin; `LitematicaSchematic.createEmptySchematic` then allocates the containers, block-entity maps and entity lists captured by the session. A `null` schematic from Litematica, or a missing sub-region container/map, raises `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Project manifest holding the site and its full chunk hashes; non-null. |
| `siteId` | `String` | Id of the site to build; must exist in the manifest. |
| `placement` | `LvcSitePlacement` | Site-to-world origin; only `origin()` is read, and its list must hold exactly three integers. |
| `objectReader` | `ChunkObjectReader` | Object id to stored chunk bytes resolver; non-null. |
| `lootPreviewWorld` | `ServerLevel` | Optional authoritative world used to roll container loot tables during block-entity placement; may be null. |
| `blockInclusionPredicate` | `BlockInclusionPredicate` | Optional per-block filter; `null` includes every block, `false` writes `minecraft:structure_void`. |

### Returns
A `BuildSession` holding the empty schematic and all per-region state; complete immediately when the site has no full hashes.

---

## buildAirSchematic

### Signature
```java
public static LitematicaSchematic buildAirSchematic(LvcManifest manifest, String siteId,
                                                    LvcSitePlacement placement) throws IOException
```

### Description
Creates an empty schematic whose sub-regions cover the site's region boxes at the placement origin, without reading any chunk object, and stamps its metadata with `manifest.name()` and current timestamps. Clear and air-overlay callers apply the result as all-air content, so the project area is cleared. The method rejects a site without regions with `IOException("LVC project has no sub-regions to clear")` and a `null` schematic with `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Project manifest; non-null, and its site must have regions. |
| `siteId` | `String` | Id of the site to cover; unknown ids throw `IllegalArgumentException`. |
| `placement` | `LvcSitePlacement` | Site-to-world origin; only `origin()` is read, and its list must hold exactly three integers. |

### Returns
A region-sized `LitematicaSchematic` containing only default (air) block states.

---

## BuildSession (class)

### Signature
```java
public static final class BuildSession
```

### Description
Single-threaded incremental builder returned by `beginSchematicBuild`. It owns the schematic being filled, the per-region containers and block-entity/entity maps, the frozen list of `site.fullHashes()` entries in the site's sorted chunk-key order, the chunk-to-region index, the placement origin and the running counters. `processNextChunk()` advances exactly one chunk reference, and `result()` exposes the schematic only once `isComplete()` is true. The loot-preview world and inclusion predicate are fixed at construction, so every chunk is processed under the same policy.

### Parameters
None.

### Returns
`BuildSession`  -  the session type; instances are created only by `beginSchematicBuild`.

---

## BuildSession (Constructor)

### Signature
```java
private BuildSession(String projectName, LvcManifest.Site site, ChunkObjectReader objectReader,
                     LitematicaSchematic schematic, List<RegionView> regions, BlockPos worldOrigin,
                     @javax.annotation.Nullable ServerLevel lootPreviewWorld,
                     @javax.annotation.Nullable BlockInclusionPredicate blockInclusionPredicate) throws IOException
```

### Description
Private constructor called only by `beginSchematicBuild`. Initialization order: null-check and assign the project name, reader, schematic and region list; freeze `site.fullHashes().entrySet()` into `chunkRefs`; resolve the Litematica container, block-entity map and entity list for every region (each lookup throws `IOException` when the schematic lacks that sub-region state); index the regions by the 16-block chunks they overlap; then store the origin and the two optional collaborators.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | Metadata name applied by `result()`; non-null. |
| `site` | `LvcManifest.Site` | Site whose `fullHashes()` supply the chunk references; non-null and already known to have regions. |
| `objectReader` | `ChunkObjectReader` | Object resolver used while processing chunks; non-null. |
| `schematic` | `LitematicaSchematic` | Empty schematic created by `beginSchematicBuild`; non-null. |
| `regions` | `List<RegionView>` | Region views in manifest order; copied with `List.copyOf`. |
| `worldOrigin` | `BlockPos` | Placement origin added to project coordinates; non-null. |
| `lootPreviewWorld` | `ServerLevel` | Optional server level for container loot materialization; may be null. |
| `blockInclusionPredicate` | `BlockInclusionPredicate` | Optional block filter; may be null. |

### Returns
`BuildSession` instance ready to process chunks.

---

## isComplete

### Signature
```java
public boolean isComplete()
```

### Description
Reports whether `nextChunkIndex` has reached the number of chunk references. It has no side effects; a session for a site whose `fullHashes()` is empty is complete immediately.

### Parameters
None.

### Returns
`true` when all chunk references have been processed.

---

## processedChunks

### Signature
```java
public int processedChunks()
```

### Description
Returns `nextChunkIndex`, the number of chunk references already consumed. Progress displays use it together with `totalChunks()`.

### Parameters
None.

### Returns
`int` count of processed chunks, from `0` to `totalChunks()`.

---

## totalChunks

### Signature
```java
public int totalChunks()
```

### Description
Returns the number of frozen chunk references taken from `site.fullHashes()` at construction. The value never changes during the session.

### Parameters
None.

### Returns
`int` total number of chunk references to process.

---

## includedBlocks

### Signature
```java
public int includedBlocks()
```

### Description
Returns the cumulative number of tracked blocks written as real block states. A block is counted once even when overlapping regions receive a copy, and blocks outside every region are not counted; the counter grows as `processNextChunk()` runs.

### Parameters
None.

### Returns
`int` included block count.

---

## structureVoidBlocks

### Signature
```java
public int structureVoidBlocks()
```

### Description
Returns the cumulative number of tracked blocks replaced with `Blocks.STRUCTURE_VOID` because the inclusion predicate returned `false`. It stays `0` when no predicate was supplied, and it counts each block once regardless of overlapping regions.

### Parameters
None.

### Returns
`int` structure-void block count.

---

## processNextChunk

### Signature
```java
public void processNextChunk() throws IOException
```

### Description
Processes the chunk reference at `nextChunkIndex` and then advances the cursor. It parses the manifest key with `LvcChunkCoordinate.parse`, obtains the object bytes from `objectReader`, decodes them with `LvcChunkCodec.decode`, looks up the regions overlapping that chunk coordinate, and delegates placement to `populateSchematicChunk`; the returned `BuildStats` are folded into the aggregate counters. A chunk that overlaps no region is still read and decoded, but writes nothing. Failures leave the cursor unchanged, so the chunk stays pending; the containers may already hold partial writes from the failed attempt, and a retry can append entities a second time.

### Parameters
None.

### Returns
`void`

---

## result

### Signature
```java
public LitematicaSchematic result()
```

### Description
Returns the schematic only after the final chunk; an incomplete session throws `IllegalStateException("LVC schematic build session is not complete")`. On success it stamps the metadata with the project name, the current creation time and a fresh modification time, logs one `LvcDiagnostics.debug` line containing region, chunk, cache, block, entity and loot counters, and returns the same mutable schematic held by the session. Calling it again repeats the metadata stamp and the log.

### Parameters
None.

### Returns
The populated `LitematicaSchematic` built by this session.

---

## createRegionViews

### Signature
```java
private static List<RegionView> createRegionViews(LvcManifest.Site site)
```

### Description
Creates one `RegionView` per `site.regions()` entry, preserving manifest order and assigning each a `schematicName` that is unique within the site. Positions are converted with `LvcIntPosition.fromList`, which throws `IllegalArgumentException` unless a list holds exactly three integers. The result is an immutable `List.copyOf`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Site whose regions are converted; must be non-null. |

### Returns
Unmodifiable `List<RegionView>` in manifest region order.

---

## createRegionsByChunk

### Signature
```java
private static Map<LvcChunkCoordinate, List<RegionView>> createRegionsByChunk(List<RegionView> regions)
```

### Description
Builds the inverse index used while processing chunks. For each region it computes the inclusive chunk range covering the region's block bounds and adds the region to every coordinate in that range; both bounds use `Math.floorDiv` against `LvcChunk.DEFAULT_SIZE` (`16`), so negative project coordinates map correctly. The returned map and each value list are immutable copies.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `regions` | `List<RegionView>` | Region views to index. |

### Returns
`Map` from chunk coordinate to the unmodifiable list of regions overlapping it.

---

## uniqueRegionName

### Signature
```java
private static String uniqueRegionName(LvcManifest.Region region, Set<String> usedNames)
```

### Description
Chooses the Litematica sub-region name: `region.name()` trimmed, or `region.id()` when the name is null or blank. The name is registered in `usedNames`; if it is already taken, the method appends `" (" + region.id() + ")"`, then `" (" + region.id() + "-" + suffix + ")"` with `suffix` starting at `3`, until the name is unique. Uniqueness matters because these names are the keys of Litematica's container, block-entity and entity maps.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `region` | `LvcManifest.Region` | Manifest region supplying the preferred name and id. |
| `usedNames` | `Set<String>` | Mutable set of names already assigned; the chosen name is added to it. |

### Returns
A non-empty sub-region name not previously present in `usedNames`.

---

## createSelection

### Signature
```java
private static AreaSelection createSelection(String projectName, LvcSitePlacement placement, List<RegionView> regions)
```

### Description
Serializes the `AreaSelection` handed to Litematica. The JSON carries the project name, the placement origin as a three-element array, one box per region and, when regions exist, a `current` field naming the first box. Each box uses inclusive bounds: `pos1` is the placement origin plus `region.min()`, and `pos2` is `pos1 + region.size() - 1`; the parsed result is returned by `AreaSelection.fromJson`. Box offsets are world-absolute, so callers passing origin `(0,0,0)` obtain project-relative coordinates.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | Selection name written into the JSON. |
| `placement` | `LvcSitePlacement` | Supplies the origin offset; its origin list must have three integers. |
| `regions` | `List<RegionView>` | Regions converted to boxes; may be empty. |

### Returns
`AreaSelection` parsed from the generated JSON.

---

## readChunks

### Signature
```java
private static Map<LvcChunkCoordinate, ChunkView> readChunks(LvcManifest.Site site, ChunkObjectReader objectReader) throws IOException
```

### Description
Reads and decodes every entry of `site.fullHashes()` into an immutable `Map<LvcChunkCoordinate, ChunkView>`. It is the input factory for the dense `populateSchematic` path; the incremental session builds one `ChunkView` at a time instead. The method currently has no callers in this class, and reader or codec failures propagate.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Site whose full hashes are read. |
| `objectReader` | `ChunkObjectReader` | Resolves each object id to chunk bytes. |

### Returns
Immutable map from chunk coordinate to decoded `ChunkView`.

---

## ChunkObjectReader (interface)

### Signature
```java
@FunctionalInterface
public interface ChunkObjectReader
```

### Description
Functional interface through which the builder obtains stored chunk bytes without depending on JGit or the filesystem. `buildWorkingTreeSchematic` binds `LvcChunkStore.readObject`; export and remote-apply tasks bind readers that fetch objects from a commit tree, and the overlay task switches between the working tree and its source commit. Implementations must return the full storage bytes accepted by `LvcChunkCodec.decode` and throw `IOException` when the object cannot be read.

### Parameters
None.

### Returns
`ChunkObjectReader`  -  the nested functional interface type.

---

## readObject

### Signature
```java
byte[] readObject(String objectId) throws IOException
```

### Description
Returns the bytes stored under `objectId`. The id is the manifest hash reference (`sha256:<hex>`); interpretation is up to the implementation, which typically maps it to an object path or a Git tree blob. The builder passes only non-null ids taken from the site's full-hash map.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `objectId` | `String` | Manifest hash reference such as `sha256:<hex>`; non-null. |

### Returns
`byte[]`  -  the stored chunk object bytes; non-null on success.

---

## BlockInclusionPredicate (interface)

### Signature
```java
@FunctionalInterface
public interface BlockInclusionPredicate
```

### Description
Functional filter consulted once per tracked block before it is written into the schematic. `LvcRemoteSparseTargetPlanner` implements it to compare the target with the current world and to collect only the blocks that actually need mutation. Returning `false` records a structure-void block instead of the target state; throwing aborts the chunk.

### Parameters
None.

### Returns
`BlockInclusionPredicate`  -  the nested functional interface type.

---

## include

### Signature
```java
boolean include(TargetBlock block, BlockState parsedState) throws IOException
```

### Description
Decides whether a tracked target block is written as its real state (`true`) or replaced with `Blocks.STRUCTURE_VOID` (`false`). It receives the fully resolved `TargetBlock`, including world coordinates and canonical block-entity bytes, plus the parsed `BlockState`, so an implementation can compare the target with the current world. A thrown `IOException` aborts the chunk and the whole build.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `block` | `TargetBlock` | Target position, palette string and block-entity payload; non-null. |
| `parsedState` | `BlockState` | Parsed state of `block.blockState()`; non-null. |

### Returns
`true` to write the block, `false` to write `Blocks.STRUCTURE_VOID` in its place.

---

## TargetBlock (record)

### Signature
```java
public record TargetBlock(LvcChunkCoordinate coordinate, int maskIndex, LvcIntPosition projectPos,
                          LvcIntPosition worldPos, BlockPos blockPos, String blockState,
                          @javax.annotation.Nullable byte[] blockEntityBytes)
```

### Description
Value object passed to a `BlockInclusionPredicate`. `coordinate` and `maskIndex` identify the source chunk and the chunk-local mask index; `projectPos` is relative to the site origin, while `worldPos` and `blockPos` are `projectPos` plus the placement origin. `blockState` is the palette string exactly as decoded from the LVC object, and `blockEntityBytes` is the canonical NBT payload or `null` when the position has no block entity. The record has no compact constructor, so the array is stored by reference and the overridden accessor is the only defensive boundary.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Chunk coordinate the block was decoded from. |
| `maskIndex` | `int` | Chunk-local tracked mask index; the key space of `ChunkView.blockStatesByIndex`. |
| `projectPos` | `LvcIntPosition` | Site-relative block position. |
| `worldPos` | `LvcIntPosition` | `projectPos` offset by the placement origin. |
| `blockPos` | `BlockPos` | Minecraft position for `worldPos`; same coordinates. |
| `blockState` | `String` | Block-state palette string from the LVC chunk. |
| `blockEntityBytes` | `byte[]` | Canonical block-entity NBT, or `null` when absent; cloned by the accessor. |

### Returns
`TargetBlock` instance.

---

## blockEntityBytes (TargetBlock)

### Signature
```java
public byte[] blockEntityBytes()
```

### Description
Returns a clone of the stored canonical NBT bytes, or `null` when the target has no block entity. Cloning prevents a predicate from mutating the array that `populateSchematicChunk` later decodes; because there is no constructor clone, this accessor is the only copy boundary.

### Parameters
None.

### Returns
A new `byte[]` copy of the block-entity payload, or `null`.

---

## createContainerMap

### Signature
```java
private static Map<String, LitematicaBlockStateContainer> createContainerMap(LitematicaSchematic schematic,
                                                                             List<RegionView> regions) throws IOException
```

### Description
Resolves `schematic.getSubRegionContainer(region.schematicName())` for every region. A `null` result means Litematica did not create a container for that box and raises `IOException("Missing Litematica container for LVC region: " + name)`. The map is keyed by schematic name and copied with `Map.copyOf`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematic` | `LitematicaSchematic` | Schematic created from the selection. |
| `regions` | `List<RegionView>` | Regions whose containers are resolved. |

### Returns
Immutable map from sub-region name to its `LitematicaBlockStateContainer`.

---

## createBlockEntityMap

### Signature
```java
private static Map<String, Map<BlockPos, CompoundTag>> createBlockEntityMap(LitematicaSchematic schematic,
                                                                            List<RegionView> regions) throws IOException
```

### Description
Resolves `schematic.getBlockEntityMapForRegion(region.schematicName())` for every region. A `null` map raises `IOException("Missing Litematica block entity map for LVC region: " + name)`. The returned maps are the mutable maps later filled with region-local `BlockPos` keys; only the outer map is copied.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematic` | `LitematicaSchematic` | Schematic created from the selection. |
| `regions` | `List<RegionView>` | Regions whose block-entity maps are resolved. |

### Returns
Immutable outer map from sub-region name to its mutable block-entity map.

---

## createEntityListMap

### Signature
```java
private static Map<String, List<EntityInfo>> createEntityListMap(LitematicaSchematic schematic,
                                                                 List<RegionView> regions) throws IOException
```

### Description
Resolves `schematic.getEntityListForRegion(region.schematicName())` for every region. A `null` list raises `IOException("Missing Litematica entity list for LVC region: " + name)`. The lists are the mutable lists later appended to by `populateSchematicChunk`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematic` | `LitematicaSchematic` | Schematic created from the selection. |
| `regions` | `List<RegionView>` | Regions whose entity lists are resolved. |

### Returns
Immutable outer map from sub-region name to its mutable entity list.

---

## populateSchematicChunk

### Signature
```java
private static BuildStats populateSchematicChunk(List<RegionView> regions,
                                           Map<String, LitematicaBlockStateContainer> containers,
                                           Map<String, Map<BlockPos, CompoundTag>> blockEntityMaps,
                                           Map<String, List<EntityInfo>> entityLists,
                                           Map<String, BlockState> blockStateCache,
                                           BlockPos worldOrigin, @javax.annotation.Nullable ServerLevel lootPreviewWorld,
                                           LvcChunkCoordinate coordinate, ChunkView chunk,
                                           @javax.annotation.Nullable BlockInclusionPredicate blockInclusionPredicate) throws IOException
```

### Description
Writes one decoded chunk into the region containers and returns its counters. For every tracked index it reconstructs the project position with `LvcCapturePlanner.projectPosition`, adds the placement origin for world coordinates, parses and caches the block state, builds a `TargetBlock` and asks the predicate whether to include it. Each containing region receives the real state or `Blocks.STRUCTURE_VOID` at region-local coordinates; included block entities are decoded, have container components promoted, may have loot materialized, get their `x`/`y`/`z` rewritten to region-local values and are inserted into that region's map. Entities are offset with `LvcEntityNbt.materializeForRegion` and appended to the first containing region; positions outside every region are ignored. Note that a block-state parse failure escapes as the `IllegalArgumentException` wrapping the `IOException` inside the `computeIfAbsent` lambda, and an entity payload with undecodable NBT or no `Pos` throws `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `regions` | `List<RegionView>` | Regions overlapping this chunk, possibly empty. |
| `containers` | `Map<String, LitematicaBlockStateContainer>` | Target block-state containers by sub-region name. |
| `blockEntityMaps` | `Map<String, Map<BlockPos, CompoundTag>>` | Target block-entity maps by sub-region name. |
| `entityLists` | `Map<String, List<EntityInfo>>` | Target entity lists by sub-region name. |
| `blockStateCache` | `Map<String, BlockState>` | Session-wide palette-string to parsed-state cache, mutated in place. |
| `worldOrigin` | `BlockPos` | Placement origin added to project coordinates. |
| `lootPreviewWorld` | `ServerLevel` | Optional world for container loot materialization; may be null. |
| `coordinate` | `LvcChunkCoordinate` | Coordinate of the chunk being processed. |
| `chunk` | `ChunkView` | Decoded chunk content. |
| `blockInclusionPredicate` | `BlockInclusionPredicate` | Optional per-block filter; may be null. |

### Returns
`BuildStats` with the block-entity, entity, component-promotion, loot, included-block and structure-void counts for this chunk.

---

## populateSchematic

### Signature
```java
private static void populateSchematic(LitematicaSchematic schematic, List<RegionView> regions,
                                      Map<LvcChunkCoordinate, ChunkView> chunks) throws IOException
```

### Description
Dense, currently unreferenced alternative to the incremental path: it walks every local position of every region, resolves the owning chunk with `resolveChunkBlock`, writes the parsed block state, and inserts block entities with region-local coordinates after promoting container components. Unlike `populateSchematicChunk` it copies no entities, applies no predicate, materializes no loot and counts nothing. Missing containers, block-entity maps, chunks or tracked positions raise `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematic` | `LitematicaSchematic` | Target schematic whose regions are filled. |
| `regions` | `List<RegionView>` | Regions to fill completely. |
| `chunks` | `Map<LvcChunkCoordinate, ChunkView>` | All decoded chunks, as produced by `readChunks`. |

### Returns
`void`

---

## resolveChunkBlock

### Signature
```java
private static ChunkBlock resolveChunkBlock(LvcIntPosition projectPos, Map<LvcChunkCoordinate, ChunkView> chunks) throws IOException
```

### Description
Locates the chunk that owns a project position: it computes the coordinate with `Math.floorDiv(position, LvcChunk.DEFAULT_SIZE)`, fails with `IOException` when the chunk map has no entry, then computes the X-fastest local index with `LvcCapturePlanner.index` using the chunk's own extents and reads the state at that index. A missing state means the chunk tracked other positions only, which also raises `IOException`. Block-entity NBT is returned alongside the state and may be `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectPos` | `LvcIntPosition` | Site-relative position to resolve. |
| `chunks` | `Map<LvcChunkCoordinate, ChunkView>` | Decoded chunks keyed by coordinate. |

### Returns
`ChunkBlock` with the palette string and optional canonical block-entity NBT.

---

## parseBlockState

### Signature
```java
private static BlockState parseBlockState(String blockState) throws IOException
```

### Description
Parses a palette string with `BlockUtils.getBlockStateFromString` against `LitematicaSchematic.MINECRAFT_DATA_VERSION`. An unparseable string raises `IOException("Invalid LVC block state: " + blockState)`. Results are cached per palette string by the chunk loop, so each distinct state is parsed once per session.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockState` | `String` | Block-state palette string from an LVC chunk. |

### Returns
The parsed `BlockState`.

---

## decodeBlockEntity

### Signature
```java
private static CompoundTag decodeBlockEntity(byte[] canonicalNbt) throws IOException
```

### Description
Reads one NBT tag from the canonical payload with `NbtIo.readAnyTag` and an `NbtAccounter.unlimitedHeap()` budget. A non-compound root tag raises `IOException("LVC block entity payload is not a compound tag")`, while malformed NBT propagates the reader's exception. The input stream is closed by try-with-resources and the payload array is not modified.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `canonicalNbt` | `byte[]` | Canonical block-entity payload from the chunk object. |

### Returns
The decoded `CompoundTag`.

---

## promoteContainerComponentItems

### Signature
```java
private static boolean promoteContainerComponentItems(CompoundTag blockEntity)
```

### Description
Compatibility shim for modern item components: when a block entity has no legacy `Items` list but carries a `components` compound with a `minecraft:container` (or `container`) list, it rebuilds an `Items` list from each slot's `slot` and `item` fields, skipping slots outside `0`-`255` and slots without an item. Every promoted item receives a `Slot` byte and the list is installed with `blockEntity.put("Items", items)`. It returns `true` only when at least one item was promoted; the added `Items` list also makes a later `LvcLootTablePreview.materializeContainerLoot` call return `UNCHANGED`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntity` | `CompoundTag` | Decoded block-entity tag, mutated in place. |

### Returns
`true` when an `Items` list was synthesized; `false` otherwise.

---

## itemStackFromContainerComponentSlot

### Signature
```java
private static CompoundTag itemStackFromContainerComponentSlot(CompoundTag componentSlot)
```

### Description
Converts one container-component slot to a legacy item tag. When `item` is a compound tag it is deep-copied; when it is a string item id it builds a fresh `CompoundTag` with `id`. A missing, empty or otherwise non-string item yields `null`, which makes the caller skip the slot.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `componentSlot` | `CompoundTag` | One entry of the container component list, holding `slot` and `item`. |

### Returns
A new item `CompoundTag`, or `null` when the slot carries no usable item.

---

## blockPosToArray

### Signature
```java
private static JsonArray blockPosToArray(BlockPos pos)
```

### Description
Appends `getX()`, `getY()` and `getZ()` to a new `JsonArray`. It is used for the selection origin and for both corners of every box.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Position to serialize. |

### Returns
`JsonArray` with three integer entries.

---

## blockPosFromList

### Signature
```java
private static BlockPos blockPosFromList(List<Integer> values)
```

### Description
Converts a manifest coordinate list to a `BlockPos`. A null list or one whose size is not exactly three throws `IllegalArgumentException("LVC position must contain three coordinates")`; a null element fails when `BlockPos` unboxes it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `values` | `List<Integer>` | Three coordinates in `x, y, z` order. |

### Returns
`BlockPos` with the listed coordinates.

---

## blockPosFromIntPosition

### Signature
```java
private static BlockPos blockPosFromIntPosition(LvcIntPosition position)
```

### Description
Converts an `LvcIntPosition` to a `BlockPos` without validation.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `LvcIntPosition` | Position to convert. |

### Returns
Equivalent `BlockPos`.

---

## RegionView (record)

### Signature
```java
private record RegionView(LvcManifest.Region region, String schematicName, LvcIntPosition min, LvcIntPosition size)
```

### Description
Private record pairing a manifest region with the name and cached bounds used during the build. `schematicName` is the unique Litematica sub-region key, while `min` and `size` are the region's block bounds relative to the site origin. The original `region` component is retained for reference but is not read after construction; the two `contains` overloads are its only behavior.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `region` | `LvcManifest.Region` | Source manifest region. |
| `schematicName` | `String` | Unique sub-region name used as the Litematica map key. |
| `min` | `LvcIntPosition` | Region minimum corner in project coordinates. |
| `size` | `LvcIntPosition` | Region extent per axis. |

### Returns
`RegionView` instance.

---

## contains (LvcIntPosition)

### Signature
```java
private boolean contains(LvcIntPosition position)
```

### Description
Half-open containment test on integer project coordinates: true when each axis satisfies `min <= value < min + size`. It performs no null check and does not validate the region size.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `LvcIntPosition` | Project position to test. |

### Returns
`true` when the position lies inside the region bounds.

---

## contains (Vec3)

### Signature
```java
private boolean contains(Vec3 position)
```

### Description
Same half-open test for an entity position, comparing the `double` components against the region bounds. A position exactly on the upper boundary belongs to the neighbouring region or to none; no rounding or floor is applied.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `Vec3` | Entity position in project coordinates. |

### Returns
`true` when the position lies inside the region bounds.

---

## ChunkBlock (record)

### Signature
```java
private record ChunkBlock(String blockState, byte[] blockEntityNbt)
```

### Description
Private record returned by `resolveChunkBlock`: the palette string and the canonical block-entity NBT for one local index, with the NBT `null` when the position has no block entity. Accessors are implicit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockState` | `String` | Block-state palette string. |
| `blockEntityNbt` | `byte[]` | Canonical block-entity payload, or `null`. |

### Returns
`ChunkBlock` instance.

---

## BuildStats (record)

### Signature
```java
private record BuildStats(int blockEntities, int entities, int promotedContainerComponents,
                          int materializedContainerLootTables, int failedContainerLootTables,
                          int includedBlocks, int structureVoidBlocks)
```

### Description
Private record aggregating the per-chunk counters returned by `populateSchematicChunk`, in the same order they are folded into the `BuildSession` totals.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntities` | `int` | Block entities written across all matching regions. |
| `entities` | `int` | Entities appended to a region. |
| `promotedContainerComponents` | `int` | Block entities whose component items were promoted to `Items`. |
| `materializedContainerLootTables` | `int` | Containers successfully filled from a loot table. |
| `failedContainerLootTables` | `int` | Containers whose loot table could not be materialized. |
| `includedBlocks` | `int` | Blocks written as real states. |
| `structureVoidBlocks` | `int` | Blocks written as structure void. |

### Returns
`BuildStats` instance.

---

## ChunkView (record)

### Signature
```java
private record ChunkView(int sizeX, int sizeY, int sizeZ, Map<Integer, String> blockStatesByIndex,
                         Map<Integer, byte[]> blockEntitiesByIndex, List<LvcChunk.EntityRecord> entities)
```

### Description
Private immutable view of an `LvcChunk` used by the population code: extents, tracked block-state strings keyed by mask index, block-entity NBT keyed by mask index, and the original entity records. The maps are immutable copies built by `from`, so the view can be cached or passed between steps without aliasing the chunk.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sizeX` | `int` | Chunk extent along X. |
| `sizeY` | `int` | Chunk extent along Y. |
| `sizeZ` | `int` | Chunk extent along Z. |
| `blockStatesByIndex` | `Map<Integer, String>` | Mask index to palette string for every tracked position. |
| `blockEntitiesByIndex` | `Map<Integer, byte[]>` | Mask index to canonical NBT for block entities. |
| `entities` | `List<LvcChunk.EntityRecord>` | Entity records carried by the chunk. |

### Returns
`ChunkView` instance.

---

## from

### Signature
```java
private static ChunkView from(LvcChunk chunk)
```

### Description
Factory that converts a decoded `LvcChunk`. It walks `chunk.trackedMask()` bit by bit, assigning `chunk.blockStateAtTrackedOrdinal(ordinal)` to each set mask index, copies `BlockEntityRecord.index()`/`canonicalNbt()` pairs into a map, and keeps `chunk.entities()` as-is. Both maps are wrapped with `Map.copyOf`; the tracked mask is read once.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunk` | `LvcChunk` | Decoded chunk to view; non-null. |

### Returns
Immutable `ChunkView` for the chunk.

---

## See Also

- **Software Detailed Design:** [LvcSemanticSchematicBuilder_SDD.md](./LvcSemanticSchematicBuilder_SDD.md)
