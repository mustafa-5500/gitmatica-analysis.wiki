# LvcSemanticSchematicBuilder — Software Detailed Design

> **API Documentation:** [LvcSemanticSchematicBuilder.md](./LvcSemanticSchematicBuilder.md)  
> **Source File:** [LvcSemanticSchematicBuilder.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticSchematicBuilder.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `buildWorkingTreeSchematic()` (Path)](#5-buildworkingtreeschematic-path)
- [6. `buildWorkingTreeSchematic()` (Path, ServerLevel)](#6-buildworkingtreeschematic-path-serverlevel)
- [7. `buildSchematic()` (ChunkObjectReader)](#7-buildschematic-chunkobjectreader)
- [8. `buildSchematic()` (ChunkObjectReader, ServerLevel)](#8-buildschematic-chunkobjectreader-serverlevel)
- [9. `beginSchematicBuild()` (ChunkObjectReader)](#9-beginschematicbuild-chunkobjectreader)
- [10. `beginSchematicBuild()` (ChunkObjectReader, ServerLevel)](#10-beginschematicbuild-chunkobjectreader-serverlevel)
- [11. `beginSchematicBuild()` (ChunkObjectReader, ServerLevel, BlockInclusionPredicate)](#11-beginschematicbuild-chunkobjectreader-serverlevel-blockinclusionpredicate)
- [12. `buildAirSchematic()`](#12-buildairschematic)
- [13. `BuildSession` (class)](#13-buildsession-class)
- [14. `BuildSession()` (constructor)](#14-buildsession-constructor)
- [15. `isComplete()`](#15-iscomplete)
- [16. `processedChunks()`](#16-processedchunks)
- [17. `totalChunks()`](#17-totalchunks)
- [18. `includedBlocks()`](#18-includedblocks)
- [19. `structureVoidBlocks()`](#19-structurevoidblocks)
- [20. `processNextChunk()`](#20-processnextchunk)
- [21. `result()`](#21-result)
- [22. `createRegionViews()`](#22-createregionviews)
- [23. `createRegionsByChunk()`](#23-createregionsbychunk)
- [24. `uniqueRegionName()`](#24-uniqueregionname)
- [25. `createSelection()`](#25-createselection)
- [26. `readChunks()`](#26-readchunks)
- [27. `ChunkObjectReader` (interface)](#27-chunkobjectreader-interface)
- [28. `readObject()`](#28-readobject)
- [29. `BlockInclusionPredicate` (interface)](#29-blockinclusionpredicate-interface)
- [30. `include()`](#30-include)
- [31. `TargetBlock` (record)](#31-targetblock-record)
- [32. `blockEntityBytes()`](#32-blockentitybytes)
- [33. `createContainerMap()`](#33-createcontainermap)
- [34. `createBlockEntityMap()`](#34-createblockentitymap)
- [35. `createEntityListMap()`](#35-createentitylistmap)
- [36. `populateSchematicChunk()`](#36-populateschematicchunk)
- [37. `populateSchematic()`](#37-populateschematic)
- [38. `resolveChunkBlock()`](#38-resolvechunkblock)
- [39. `parseBlockState()`](#39-parseblockstate)
- [40. `decodeBlockEntity()`](#40-decodeblockentity)
- [41. `promoteContainerComponentItems()`](#41-promotecontainercomponentitems)
- [42. `itemStackFromContainerComponentSlot()`](#42-itemstackfromcontainercomponentslot)
- [43. `blockPosToArray()`](#43-blockpostoarray)
- [44. `blockPosFromList()`](#44-blockposfromlist)
- [45. `blockPosFromIntPosition()`](#45-blockposfromintposition)
- [46. `RegionView` (record)](#46-regionview-record)
- [47. `contains()` (LvcIntPosition)](#47-contains-lvcintposition)
- [48. `contains()` (Vec3)](#48-contains-vec3)
- [49. `ChunkBlock` (record)](#49-chunkblock-record)
- [50. `BuildStats` (record)](#50-buildstats-record)
- [51. `ChunkView` (record)](#51-chunkview-record)
- [52. `from()`](#52-from)


## Usage

`LvcSemanticSchematicBuilder` is the read-side bridge from content-addressed LVC chunk objects to a Litematica schematic. The overlay, export, remote-apply and commit-snapshot paths call the eager helpers (`buildWorkingTreeSchematic`, `buildSchematic`) when a blocking build is acceptable, or open a `BuildSession` with `beginSchematicBuild` and step it from a chunked task. A session is mutable and single-threaded: it is created on the task or client thread, advanced with `processNextChunk()` once per step, and finalized with `result()` after the last chunk. The air variant `buildAirSchematic` runs without any object reader.

---

## 1. Overview

Gitmatica stores a project as chunk objects plus a manifest that maps chunk coordinates to object ids. This class reconstructs a Litematica schematic without a live world: it creates an empty schematic whose sub-regions mirror the manifest regions, decodes each full chunk object, maps every tracked local index back to project coordinates with `LvcCapturePlanner.projectPosition`, and writes block states, block entities and entities into the matching region containers. It also rewrites block-entity coordinates to region-local positions, promotes modern container components into legacy `Items` lists, optionally rolls loot tables through `LvcLootTablePreview`, and optionally filters blocks through a `BlockInclusionPredicate` (replacing excluded blocks with `Blocks.STRUCTURE_VOID`).

The class is a pure static utility. The nested value records (`RegionView`, `ChunkView`, `TargetBlock`, `ChunkBlock`, `BuildStats`) carry intermediate state, while the public `BuildSession` owns all mutable build state and counters. Only `site.fullHashes()` is read; tracked hashes belong to comparison code, so the schematic always reflects the complete chunk objects. The active path is incremental (`beginSchematicBuild`/`processNextChunk`/`result`); an older dense path (`readChunks` plus `populateSchematic`) remains in the file but has no callers.

Nested types:

- `BuildSession`  -  public incremental build state; holds the schematic, region maps, chunk references and counters.
- `ChunkObjectReader`  -  functional interface resolving a manifest object id to stored chunk bytes.
- `BlockInclusionPredicate`  -  functional filter deciding between the real block state and structure void.
- `TargetBlock`  -  public record describing one block offered to the predicate.
- `RegionView`  -  private record pairing a manifest region with its unique schematic name and cached bounds.
- `ChunkBlock`  -  private record holding a resolved block state and optional block-entity NBT for the dense path.
- `BuildStats`  -  private record aggregating per-chunk counters.
- `ChunkView`  -  private record with immutable maps built from a decoded `LvcChunk`, plus its `from` factory.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticSchematicBuilder.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import java.io.ByteArrayInputStream;
import java.io.DataInputStream;
import java.io.IOException;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.BitSet;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import com.google.gson.JsonArray;
import com.google.gson.JsonObject;
import com.google.gson.JsonPrimitive;
import net.minecraft.core.BlockPos;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.nbt.ListTag;
import net.minecraft.nbt.NbtAccounter;
import net.minecraft.nbt.NbtIo;
import net.minecraft.nbt.Tag;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.phys.Vec3;

import fi.dy.masa.litematica.schematic.LitematicaSchematic;
import fi.dy.masa.litematica.schematic.LitematicaSchematic.EntityInfo;
import fi.dy.masa.litematica.schematic.container.LitematicaBlockStateContainer;
import fi.dy.masa.litematica.selection.AreaSelection;
import fi.dy.masa.litematica.util.BlockUtils;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.capture.LvcCapturePlanner;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.util.LvcEntityNbt;
import me.arnavpmr.lvc.util.LvcLootTablePreview;
```

- `java.io` and `java.nio.file.Path`  -  NBT decoding from byte arrays, checked I/O, and the working-tree repository path.
- `java.util`  -  region/container maps, the chunk-to-region index, the `BitSet` walk in `ChunkView.from`, collections and null guards.
- `com.google.gson`  -  hand-built `AreaSelection` JSON for Litematica.
- `net.minecraft.core.BlockPos`, `net.minecraft.nbt`, `net.minecraft.world.phys.Vec3`  -  coordinates, block-entity NBT, and entity positions.
- `net.minecraft.server.level.ServerLevel`, `net.minecraft.world.level.block.Blocks`, `BlockState`  -  optional loot-preview world, structure-void marker, and parsed block states.
- Litematica imports  -  schematic allocation, sub-region containers and maps, `AreaSelection`, and palette parsing through `BlockUtils`.
- Gitmatica imports  -  diagnostics, capture planning, the chunk model, the codec/store and the entity/loot helpers.

---

## 3. Class Declaration

```java
public final class LvcSemanticSchematicBuilder
{
```

A `public final` utility class with no superclass or interfaces and a private no-op constructor; every operation is static, and extension is impossible. It is client-side code because it allocates Litematica schematics and parses Minecraft block states, but the only world object it touches is the optional `ServerLevel` used for loot materialization.

---

## 4. Constructor

```java
private LvcSemanticSchematicBuilder()
```

Empty private constructor whose only purpose is to make the utility class non-instantiable. It has no initialization, no side effects and no collaborators.

---

## 5. `buildWorkingTreeSchematic()` (Path)

```java
public static LitematicaSchematic buildWorkingTreeSchematic(Path repositoryDirectory, LvcManifest manifest,
                                                     String siteId, LvcSitePlacement placement) throws IOException
```

Convenience entry point that delegates to the five-argument overload with `lootPreviewWorld` set to `null`, so no loot-table work is done. The file-system guard and the object reader binding live in the delegate, which means a null repository directory fails there rather than here.

---

## 6. `buildWorkingTreeSchematic()` (Path, ServerLevel)

```java
public static LitematicaSchematic buildWorkingTreeSchematic(Path repositoryDirectory, LvcManifest manifest,
                                                     String siteId, LvcSitePlacement placement,
                                                     @javax.annotation.Nullable ServerLevel lootPreviewWorld) throws IOException
```

This overload binds the builder to the working tree: it requires `repositoryDirectory` with `Objects.requireNonNull(..., "repositoryDirectory")` and calls `buildSchematic` with `objectId -> LvcChunkStore.readObject(repositoryDirectory, objectId)`. Each manifest full hash is therefore read from `objects/sha256/<first-two-hex>/<hash>.lvcchunk`; a missing or unreadable object propagates as the `IOException` raised by `Files.readAllBytes`. Passing a `lootPreviewWorld` enables container loot materialization for every processed chunk.

---

## 7. `buildSchematic()` (ChunkObjectReader)

```java
public static LitematicaSchematic buildSchematic(LvcManifest manifest, String siteId, LvcSitePlacement placement,
                                          ChunkObjectReader objectReader) throws IOException
```

Delegates to the loot-preview overload with a `null` world. It exists so callers that have no server level, such as commit export, do not need to pass an explicit null.

---

## 8. `buildSchematic()` (ChunkObjectReader, ServerLevel)

```java
public static LitematicaSchematic buildSchematic(LvcManifest manifest, String siteId, LvcSitePlacement placement,
                                          ChunkObjectReader objectReader,
                                          @javax.annotation.Nullable ServerLevel lootPreviewWorld) throws IOException
```

Eager driver: it calls `beginSchematicBuild`, then loops `while (!session.isComplete()) session.processNextChunk()` and returns `session.result()`. All work happens on the calling thread, so callers on the client thread should prefer the session form when the site is large. Exceptions from the reader, `LvcChunkCodec.decode`, block-state parsing, the inclusion predicate or entity NBT decoding propagate unchanged, and the partially filled schematic is discarded.

---

## 9. `beginSchematicBuild()` (ChunkObjectReader)

```java
public static BuildSession beginSchematicBuild(LvcManifest manifest, String siteId, LvcSitePlacement placement,
                                               ChunkObjectReader objectReader) throws IOException
```

Delegates to the full overload with `lootPreviewWorld = null` and `blockInclusionPredicate = null`, which means every tracked block is included and no loot is rolled.

---

## 10. `beginSchematicBuild()` (ChunkObjectReader, ServerLevel)

```java
public static BuildSession beginSchematicBuild(LvcManifest manifest, String siteId, LvcSitePlacement placement,
                                               ChunkObjectReader objectReader,
                                               @javax.annotation.Nullable ServerLevel lootPreviewWorld) throws IOException
```

Delegates to the full overload with `blockInclusionPredicate = null` while forwarding the loot-preview world. It is the form used by overlay builds, where loot preview matters but every block must be present.

---

## 11. `beginSchematicBuild()` (ChunkObjectReader, ServerLevel, BlockInclusionPredicate)

```java
public static BuildSession beginSchematicBuild(LvcManifest manifest, String siteId, LvcSitePlacement placement,
                                               ChunkObjectReader objectReader,
                                               @javax.annotation.Nullable ServerLevel lootPreviewWorld,
                                               @javax.annotation.Nullable BlockInclusionPredicate blockInclusionPredicate) throws IOException
```

The real entry point. It null-checks the manifest, site id, placement and reader, resolves the site with `manifest.site(siteId)` (unknown ids throw `IllegalArgumentException`), and rejects an empty region list with `IOException("LVC project has no sub-regions to load as a schematic")`. It then converts regions with `createRegionViews`, derives the world origin from `placement.origin()`, builds the `AreaSelection` with `createSelection` and asks `LitematicaSchematic.createEmptySchematic(selection, "LVC")` for the target. A `null` schematic raises `IOException("Failed to create semantic LVC schematic")`; otherwise the `BuildSession` constructor resolves every sub-region container, block-entity map and entity list, failing with `IOException` if Litematica did not create one. Only the placement origin is consumed here; the placement dimension is validated by the calling task, not by this class.

---

## 12. `buildAirSchematic()`

```java
public static LitematicaSchematic buildAirSchematic(LvcManifest manifest, String siteId,
                                                    LvcSitePlacement placement) throws IOException
```

Creates a region-shaped but empty schematic for clear and air-overlay operations. It shares only the selection and region plumbing with the build path: it does not create a session, does not read chunks, and does not apply a predicate. The site must have at least one region (`IOException("LVC project has no sub-regions to clear")`), a null Litematica result raises `IOException("Failed to create semantic LVC clear schematic")`, and success sets the metadata name to `manifest.name()`, the creation time to `System.currentTimeMillis()` and the modification time to now.

---

## 13. `BuildSession` (class)

```java
public static final class BuildSession
```

Public incremental state machine returned by `beginSchematicBuild`. Every chunk reference from `site.fullHashes()` is frozen at construction, so the work list cannot change while a task is stepping the build; the mutable lists and maps owned by the Litematica schematic are filled chunk by chunk. The class is not thread-safe and must be advanced from a single thread.

State:

| Field | Type | Description |
|-------|------|-------------|
| `projectName` | `String` | Metadata name applied in `result()`. |
| `objectReader` | `ChunkObjectReader` | Resolver used for each object id. |
| `schematic` | `LitematicaSchematic` | Target schematic; filled in place. |
| `regions` | `List<RegionView>` | Immutable region views in manifest order. |
| `chunkRefs` | `List<Map.Entry<String, String>>` | Frozen `fullHashes` entries; iteration order is the site's sorted chunk-key order (the manifest map is a `TreeMap`). |
| `containers` | `Map<String, LitematicaBlockStateContainer>` | Sub-region block-state containers by schematic name. |
| `blockEntityMaps` | `Map<String, Map<BlockPos, CompoundTag>>` | Mutable per-region block-entity maps. |
| `entityLists` | `Map<String, List<EntityInfo>>` | Mutable per-region entity lists. |
| `regionsByChunk` | `Map<LvcChunkCoordinate, List<RegionView>>` | Immutable inverse index over 16-block chunks. |
| `blockStateCache` | `Map<String, BlockState>` | Session-wide palette-string parse cache; a plain `HashMap`. |
| `worldOrigin` | `BlockPos` | Placement origin added to project coordinates. |
| `lootPreviewWorld` | `ServerLevel` | Optional loot-preview world; `null` disables materialization. |
| `nextChunkIndex` | `int` | Cursor into `chunkRefs`. |
| `blockEntityCount` | `int` | Diagnostic total of block entities written. |
| `entityCount` | `int` | Diagnostic total of entities appended. |
| `promotedContainerComponents` | `int` | Diagnostic total of promoted component containers. |
| `materializedContainerLootTables` | `int` | Diagnostic total of successfully filled loot containers. |
| `failedContainerLootTables` | `int` | Diagnostic total of loot materialization failures. |
| `includedBlocks` | `int` | Public total of real block states written. |
| `structureVoidBlocks` | `int` | Public total of structure-void blocks written. |
| `blockInclusionPredicate` | `BlockInclusionPredicate` | Optional filter; `null` includes everything. |

---

## 14. `BuildSession()` (constructor)

```java
private BuildSession(String projectName, LvcManifest.Site site, ChunkObjectReader objectReader,
                     LitematicaSchematic schematic, List<RegionView> regions, BlockPos worldOrigin,
                     @javax.annotation.Nullable ServerLevel lootPreviewWorld,
                     @javax.annotation.Nullable BlockInclusionPredicate blockInclusionPredicate) throws IOException
```

Initialization is ordered so that all required collaborators and Litematica state exist before the session becomes reachable. It assigns the project name, reader and schematic through `Objects.requireNonNull`, copies the region list with `List.copyOf`, freezes `site.fullHashes().entrySet()` with `List.copyOf`, resolves the containers, block-entity maps and entity lists for every region, and builds the chunk-to-region index. Only the site's full hashes are read; the remaining site metadata is not retained. Missing Litematica state for a region aborts the constructor with `IOException`, and the empty-schematic check in the caller guarantees a non-null schematic.

---

## 15. `isComplete()`

```java
public boolean isComplete()
```

Compares `nextChunkIndex` with `chunkRefs.size()`. It is a pure read with no side effects and no bounds concerns; a session whose site has no full hashes reports `true` before any call to `processNextChunk()`.

---

## 16. `processedChunks()`

```java
public int processedChunks()
```

Returns the cursor `nextChunkIndex`, i.e. the number of chunk references already consumed. Task overlays pair it with `totalChunks()` for the progress label.

---

## 17. `totalChunks()`

```java
public int totalChunks()
```

Returns `chunkRefs.size()`, fixed at construction from the site's full-hash map. The value is also the exclusive upper bound used by `isComplete()`.

---

## 18. `includedBlocks()`

```java
public int includedBlocks()
```

Returns the cumulative `includedBlocks` counter maintained by `processNextChunk()`. A block increments it once when it falls inside at least one region and the predicate accepted it, even if overlapping regions each received a copy; blocks outside every region are never counted.

---

## 19. `structureVoidBlocks()`

```java
public int structureVoidBlocks()
```

Returns the cumulative `structureVoidBlocks` counter, fed by the same loop. It counts blocks whose predicate returned `false`, each counted once regardless of region overlap, and remains `0` when no predicate was supplied.

---

## 20. `processNextChunk()`

```java
public void processNextChunk() throws IOException
```

The per-step algorithm is: return immediately when complete; take `chunkRefs.get(nextChunkIndex)`; parse the key with `LvcChunkCoordinate.parse`; read the object bytes through `objectReader`; decode with `LvcChunkCodec.decode`; look up the regions recorded for that coordinate, defaulting to an empty list; delegate to `populateSchematicChunk`; fold the returned `BuildStats` into the seven aggregate counters; and increment `nextChunkIndex`. A chunk with no overlapping region is still read, decoded and scanned, but writes nothing, which can happen after regions were edited without recapturing every object. Because the cursor increments only after successful population, any failure (reader `IOException`, codec `IOException`, `IllegalArgumentException` from a bad key or block state, predicate `IOException`, entity NBT without `Pos`) leaves the chunk pending. The containers may already contain partial writes from the failed attempt, and a retry can append the same entities again, so a task that retries must accept that duplication.

---

## 21. `result()`

```java
public LitematicaSchematic result()
```

Guards with `isComplete()` and throws `IllegalStateException("LVC schematic build session is not complete")` otherwise. On success it writes metadata name `projectName`, creation time `System.currentTimeMillis()` and a modification time of now, emits one `LvcDiagnostics.debug` line with regions, chunks, cached block states, included/structure-void blocks, block entities, entities and the three loot/component counters plus the `lootPreviewWorld`/`sparse` flags, and returns the session's schematic instance. The metadata stamp and the log are repeated if the method is called again, but the returned object is always the same schematic.

---

## 22. `createRegionViews()`

```java
private static List<RegionView> createRegionViews(LvcManifest.Site site)
```

Builds the region views in `site.regions()` order. For each region it computes a unique `schematicName` through `uniqueRegionName` and converts `region.min()` and `region.size()` with `LvcIntPosition.fromList`. That conversion throws `IllegalArgumentException` for a list that does not have exactly three entries, so malformed manifests fail here before any schematic allocation; a null coordinate element fails on unboxing inside `LvcIntPosition`. The result is returned as an immutable `List.copyOf`.

---

## 23. `createRegionsByChunk()`

```java
private static Map<LvcChunkCoordinate, List<RegionView>> createRegionsByChunk(List<RegionView> regions)
```

Computes, for each region, the inclusive range of chunk coordinates its block bounds touch and appends the region to every coordinate in that triple loop. Both ends use `Math.floorDiv` by `LvcChunk.DEFAULT_SIZE` (`16`), which is what makes negative coordinates work and hard-codes the default chunk extent rather than reading the manifest's configured size. The intermediate map is then converted to immutable value lists and an immutable `Map.copyOf`, and the map's iteration order is unspecified, which is harmless because lookups are by coordinate.

---

## 24. `uniqueRegionName()`

```java
private static String uniqueRegionName(LvcManifest.Region region, Set<String> usedNames)
```

Derives the preferred name as the trimmed `region.name()` when it is non-null and non-blank, otherwise `region.id()`. It calls `usedNames.add(candidate)` and, while that fails, rebuilds the candidate as `base + " (" + region.id() + ")"` and then `base + " (" + region.id() + "-" + suffix + ")"` for incrementing suffix values beginning at 3. The `suffix == 2` branch omits the numeric suffix on the first collision, so the candidate sequence is `name`, `name (id)`, `name (id-3)`, `name (id-4)`, and so on. Uniqueness is required because Litematica keys its container, block-entity and entity state by sub-region name.

---

## 25. `createSelection()`

```java
private static AreaSelection createSelection(String projectName, LvcSitePlacement placement, List<RegionView> regions)
```

Converts the region geometry into the JSON form expected by `AreaSelection.fromJson`. The origin is converted with `blockPosFromList` and written as a three-element array; each region becomes a box whose `pos1` is the origin plus `region.min()` and whose `pos2` is `pos1 + size - 1`, giving inclusive bounds. The first box name is repeated in `current` when regions exist, and the values are wrapped in a single `JsonObject` with `name`, `origin`, `boxes` and, when present, `current`. No schema validation is done here, so a malformed placement origin fails in `blockPosFromList` with `IllegalArgumentException`.

---

## 26. `readChunks()`

```java
private static Map<LvcChunkCoordinate, ChunkView> readChunks(LvcManifest.Site site, ChunkObjectReader objectReader) throws IOException
```

Reads every `site.fullHashes()` entry, parses its key, decodes the object with `LvcChunkCodec.decode` and converts it with `ChunkView.from`, returning an immutable map. It is the batch input expected by the dense `populateSchematic` path. The method has no callers in the current source; the incremental session exists precisely to avoid decoding a whole site up front, so this is legacy plumbing that is kept compilable but unused.

---

## 27. `ChunkObjectReader` (interface)

```java
@FunctionalInterface
public interface ChunkObjectReader
```

Functional abstraction over object storage. Binding a lambda keeps the builder independent of JGit and of the working tree: `buildWorkingTreeSchematic` binds `LvcChunkStore.readObject`, `LvcSemanticExportTask` and `LvcRemoteServerApplyTask` bind readers over a commit tree, and `LvcSemanticOverlayTask` switches between the working tree and its source commit. Implementations must return complete storage bytes (magic header included) and must throw `IOException` rather than returning null.

---

## 28. `readObject()`

```java
byte[] readObject(String objectId) throws IOException
```

Returns the stored bytes for one manifest hash reference. The builder calls it with values from `site.fullHashes()`, so the id is a `sha256:<hex>` string; mapping that id to a path or blob is the implementation's responsibility. Any failure is expected as `IOException`, which the session propagates to its caller.

---

## 29. `BlockInclusionPredicate` (interface)

```java
@FunctionalInterface
public interface BlockInclusionPredicate
```

Optional policy hook used by the remote sparse-apply path. `LvcRemoteSparseTargetPlanner.include` implements it to read the current world state, record mismatches and return `true` only for blocks that actually need mutation, which keeps mostly-identical pastes small. The predicate is consulted for every tracked block of every processed chunk, whether or not the block lies inside a region.

---

## 30. `include()`

```java
boolean include(TargetBlock block, BlockState parsedState) throws IOException
```

Receives the full target description plus the already-parsed state, so implementations do not have to parse the palette string again. Returning `false` writes `Blocks.STRUCTURE_VOID` at the position instead of the target block and suppresses the block entity. A thrown `IOException` aborts the chunk and the build; `LvcRemoteSparseTargetPlanner` uses that to report an unreadable tracked position.

---

## 31. `TargetBlock` (record)

```java
public record TargetBlock(LvcChunkCoordinate coordinate, int maskIndex, LvcIntPosition projectPos,
                          LvcIntPosition worldPos, BlockPos blockPos, String blockState,
                          @javax.annotation.Nullable byte[] blockEntityBytes)
```

Value type handed to the predicate. `coordinate` and `maskIndex` tie the block back to its decoded chunk, `projectPos` is site-relative and `worldPos`/`blockPos` are world-absolute after adding the placement origin. `blockState` is the untransformed palette string so the predicate can canonicalise it with the same helpers the capture path uses, and `blockEntityBytes` is the canonical NBT or null. There is no compact constructor and therefore no defensive copy on the way in; only the overridden accessor clones, which is sufficient because the builder constructs the record from a `ChunkView` that already owns its arrays.

---

## 32. `blockEntityBytes()`

```java
public byte[] blockEntityBytes()
```

Explicit override of the implicit record accessor that clones the stored array on every call, or returns null when there is no payload. It prevents a predicate from mutating the bytes that `populateSchematicChunk` subsequently decodes. The generated `equals`/`hashCode` still compare the array by reference, but predicates only read the value.

---

## 33. `createContainerMap()`

```java
private static Map<String, LitematicaBlockStateContainer> createContainerMap(LitematicaSchematic schematic,
                                                                             List<RegionView> regions) throws IOException
```

Resolves the block-state container for every region after the empty schematic has been created and fails loudly when Litematica did not create one: `IOException("Missing Litematica container for LVC region: " + name)`. The lookup key is `RegionView.schematicName()`, the same name written into the selection boxes, so a naming mismatch surfaces here rather than as silently missing blocks. The outer map is copied with `Map.copyOf`.

---

## 34. `createBlockEntityMap()`

```java
private static Map<String, Map<BlockPos, CompoundTag>> createBlockEntityMap(LitematicaSchematic schematic,
                                                                            List<RegionView> regions) throws IOException
```

Resolves each region's mutable block-entity map with `getBlockEntityMapForRegion` and throws `IOException("Missing Litematica block entity map for LVC region: " + name)` when it is null. The inner maps stay mutable because `populateSchematicChunk` inserts tags as chunks are processed; only the outer map is frozen. Keys inserted later are region-local `BlockPos` values.

---

## 35. `createEntityListMap()`

```java
private static Map<String, List<EntityInfo>> createEntityListMap(LitematicaSchematic schematic,
                                                                 List<RegionView> regions) throws IOException
```

Resolves each region's mutable entity list and throws `IOException("Missing Litematica entity list for LVC region: " + name)` when absent. The lists stay mutable for `populateSchematicChunk` to append `EntityInfo` entries; the outer map is immutable.

---

## 36. `populateSchematicChunk()`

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

The block loop visits every entry of `chunk.blockStatesByIndex()`. For each mask index it computes the project position with `LvcCapturePlanner.projectPosition(coordinate, index, chunk.sizeX(), chunk.sizeY(), chunk.sizeZ())`, adds `worldOrigin`, parses the state through the shared cache (a mapping-function failure escapes as `IllegalArgumentException` wrapping the parse `IOException`), builds a `TargetBlock`, and evaluates the predicate once. It then visits every containing region: an excluded block writes `Blocks.STRUCTURE_VOID` and skips its block entity, while an included block writes the parsed state and, when NBT exists, decodes it, promotes component items, optionally materializes loot, rewrites `x`/`y`/`z` to region-local values and inserts it into that region's map. The block loop counts `includedBlocks` or `structureVoidBlocks` once per block that matched at least one region, while `blockEntityCount` and the promotion/loot counters accumulate per region.

The entity loop follows. Each `LvcChunk.EntityRecord` is inspected with `LvcEntityNbt.position`, which throws `IOException` when the payload lacks `Pos`; the first region whose half-open bounds contain the point receives `LvcEntityNbt.materializeForRegion(entity.canonicalNbt(), region.min())` wrapped in a new `EntityInfo`, and the loop breaks so an entity is never duplicated across overlapping regions. Entities outside every region are dropped silently. Loot materialization is attempted for every included block entity when `lootPreviewWorld` is non-null, but `LvcLootTablePreview` itself returns `UNCHANGED` when the tag already carries `Items`, which is the case for containers just promoted from components; results are counted as `MATERIALIZED` or `FAILED`, and `UNCHANGED` is ignored.

---

## 37. `populateSchematic()`

```java
private static void populateSchematic(LitematicaSchematic schematic, List<RegionView> regions,
                                      Map<LvcChunkCoordinate, ChunkView> chunks) throws IOException
```

Dense alternative that fills every local cell of every region instead of walking the chunks' sparse tracked masks. For each cell it calls `resolveChunkBlock`, parses the state, writes it to the container, and, for non-null NBT, decodes the block entity, promotes component items and inserts it with region-local `x`/`y`/`z`. It does not process entities, does not apply a predicate, does not materialize loot and does not count anything. The method has no callers in the current source and is retained together with `readChunks()`; both would be removed together if the legacy path were deleted.

---

## 38. `resolveChunkBlock()`

```java
private static ChunkBlock resolveChunkBlock(LvcIntPosition projectPos, Map<LvcChunkCoordinate, ChunkView> chunks) throws IOException
```

Finds the owning chunk by `Math.floorDiv(projectPos.x(), 16)` (likewise Y and Z) and raises `IOException("LVC manifest is missing full hash for tracked subchunk " + coordinate.key())` when the map has no entry. It then converts to a local index with `LvcCapturePlanner.index(Math.floorMod(projectPos.x(), chunk.sizeX()), ..., chunk.sizeX(), chunk.sizeY())`, deliberately using the chunk's own extents rather than the assumed 16. A null state at that index produces `IOException("LVC chunk " + coordinate.key() + " does not contain tracked block " + projectPos)`, because the chunk exists but does not track that position. The returned `ChunkBlock` carries the palette string and possibly-null block-entity bytes.

---

## 39. `parseBlockState()`

```java
private static BlockState parseBlockState(String blockState) throws IOException
```

Calls `BlockUtils.getBlockStateFromString(blockState, LitematicaSchematic.MINECRAFT_DATA_VERSION)` and converts an empty `Optional` into `IOException("Invalid LVC block state: " + blockState)`. The data version argument is what lets Litematica resolve states written by a different Minecraft version. Callers cache the result per palette string, so this parser is not on a hot path for repeated states.

---

## 40. `decodeBlockEntity()`

```java
private static CompoundTag decodeBlockEntity(byte[] canonicalNbt) throws IOException
```

Wraps the payload in a `DataInputStream` over a `ByteArrayInputStream` and calls `NbtIo.readAnyTag` with `NbtAccounter.unlimitedHeap()`, so no size limit is imposed on stored block-entity NBT. A tag that is not a `CompoundTag` raises `IOException("LVC block entity payload is not a compound tag")`; malformed NBT propagates the reader's own exception. Try-with-resources closes the stream, and the input array is never modified.

---

## 41. `promoteContainerComponentItems()`

```java
private static boolean promoteContainerComponentItems(CompoundTag blockEntity)
```

Early-returns `false` when the tag already has an `Items` list or has no `components` compound, which keeps legacy and already-promoted data untouched. It looks up `minecraft:container`, falls back to `container`, requires a non-empty `ListTag`, and walks the slots: each compound contributes `slot` (default `-1`) and an item via `itemStackFromContainerComponentSlot`; invalid slots (`< 0` or `> 255`) and missing items are skipped. Surviving items receive a `Slot` byte and are installed as `blockEntity.put("Items", items)`; the method returns `true` only when the new list is non-empty. Because the inserted `Items` list satisfies `LvcLootTablePreview`'s first guard, a later loot-preview call returns `UNCHANGED` for promoted containers.

---

## 42. `itemStackFromContainerComponentSlot()`

```java
private static CompoundTag itemStackFromContainerComponentSlot(CompoundTag componentSlot)
```

Implements the two encodings accepted by the container component: an inline compound item tag is returned as a `copy()`, while a string value is treated as an item id and wrapped in a fresh `CompoundTag` with an `id` entry. Anything else, including a missing `item` tag or a blank id, yields `null` so the caller skips the slot. A synthesized tag carries only `id`; the caller then adds the `Slot` byte.

---

## 43. `blockPosToArray()`

```java
private static JsonArray blockPosToArray(BlockPos pos)
```

Creates a `JsonArray` with the X, Y and Z components in that order. It is used for the selection origin and for the `pos1`/`pos2` of every box so all coordinates share one serialization shape.

---

## 44. `blockPosFromList()`

```java
private static BlockPos blockPosFromList(List<Integer> values)
```

Validates that the list is non-null and has exactly three entries, throwing `IllegalArgumentException("LVC position must contain three coordinates")` otherwise, then constructs an immutable `BlockPos`. A null entry is not checked explicitly; it fails with `NullPointerException` when `BlockPos` unboxes it, which callers treat as malformed placement data.

---

## 45. `blockPosFromIntPosition()`

```java
private static BlockPos blockPosFromIntPosition(LvcIntPosition position)
```

Straight coordinate conversion used for box corners and loot-preview positions; it performs no range checking because `LvcIntPosition` values were already derived from manifest geometry.

---

## 46. `RegionView` (record)

```java
private record RegionView(LvcManifest.Region region, String schematicName, LvcIntPosition min, LvcIntPosition size)
```

Private value type that decouples the build from the manifest record. `schematicName` is the unique Litematica sub-region key, while `min` and `size` cache the bounds so hot loops do not re-parse the integer lists. The original `region` component is kept for traceability but is not read after construction. The only behavior is the two `contains` overloads.

---

## 47. `contains()` (LvcIntPosition)

```java
private boolean contains(LvcIntPosition position)
```

Compares each integer coordinate against `[min, min + size)` and returns true only when all three axes pass. The upper bound is exclusive, matching the box convention where `pos2 = pos1 + size - 1`. There is no null check and no validation that `size` is positive; manifests are validated before reaching this code.

---

## 48. `contains()` (Vec3)

```java
private boolean contains(Vec3 position)
```

The entity-position variant of the same half-open test, reading the public `x`, `y` and `z` fields and promoting the integer bounds to `double`. No flooring is applied, so an entity exactly on the upper boundary is not contained; this is what makes the first-region-wins break in `populateSchematicChunk` unambiguous for adjacent regions.

---

## 49. `ChunkBlock` (record)

```java
private record ChunkBlock(String blockState, byte[] blockEntityNbt)
```

Result of `resolveChunkBlock` for the dense path: the palette string plus canonical block-entity NBT, which is null when the tracked position has no block entity. Accessors are implicit and no defensive copying is done because the bytes are consumed immediately by the same thread.

---

## 50. `BuildStats` (record)

```java
private record BuildStats(int blockEntities, int entities, int promotedContainerComponents,
                          int materializedContainerLootTables, int failedContainerLootTables,
                          int includedBlocks, int structureVoidBlocks)
```

Per-chunk counter bundle returned by `populateSchematicChunk` so the session can fold seven values with one call. The component order matches the order in which `processNextChunk()` accumulates the session totals. It only ever carries non-negative counts.

---

## 51. `ChunkView` (record)

```java
private record ChunkView(int sizeX, int sizeY, int sizeZ, Map<Integer, String> blockStatesByIndex,
                         Map<Integer, byte[]> blockEntitiesByIndex, List<LvcChunk.EntityRecord> entities)
```

Immutable, map-based view of a decoded chunk. The maps are keyed by tracked mask index and built by `from`, so block lookup is O(1) without exposing the chunk's internal arrays, and the original entity records are reused because `LvcChunk` already returns an immutable list. The view is per-chunk and short-lived; it is the unit passed into `populateSchematicChunk`.

---

## 52. `from()`

```java
private static ChunkView from(LvcChunk chunk)
```

Copies a decoded chunk into the view. It reads `chunk.trackedMask()` once and walks the set bits with `nextSetBit`, assigning `chunk.blockStateAtTrackedOrdinal(ordinal)` to each mask index while incrementing the tracked ordinal; a parallel loop copies `BlockEntityRecord.index()` and `canonicalNbt()` into the block-entity map. The extents come from the chunk, and `chunk.entities()` is kept as returned. Both maps are frozen with `Map.copyOf`, so later reads cannot observe mutations of the chunk and the view is safe to hold across steps.
