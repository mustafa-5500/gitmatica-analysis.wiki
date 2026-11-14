# LvcIntegrationFixtures — Software Detailed Design

> **API Documentation:** [LvcIntegrationFixtures.md](./LvcIntegrationFixtures.md)  
> **Source File:** [LvcIntegrationFixtures.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcIntegrationFixtures.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `singleLineSite()` (no-arg)](#5-singlelinesite-no-arg)
- [6. `singleLineSite()` (int)](#6-singlelinesite-int)
- [7. `twoBlockSite()`](#7-twoblocksite)
- [8. `placementAt()`](#8-placementat)
- [9. `player()`](#9-player)
- [10. `bootstrapMinecraft()`](#10-bootstrapminecraft)
- [11. `itemList()`](#11-itemlist)
- [12. `inventoryBlockEntity()`](#12-inventoryblockentity)
- [13. `singleBlockEntityChunk()`](#13-singleblockentitychunk)
- [14. `areaSelectionFromBoxes()`](#14-areaselectionfromboxes)
- [15. `boxJson()`](#15-boxjson)
- [16. `objectId()`](#16-objectid)
- [17. `blockPosToList()`](#17-blockpostolist)


## Usage

Every integration suite in `me.arnavpmr.lvc` imports the fixture methods it needs statically; `LvcRepositoryTestSupport` also depends on `singleLineSite`, `placementAt`, and `player`. The class builds values, not running state: manifests, placements, player identities, NBT compounds, chunks, and Litematica selection JSON. Suites that reach Minecraft block-state or NBT code call `bootstrapMinecraft()` once before using those values. All helpers are synchronous, allocate fresh immutable values, and require no cleanup.

---

## 1. Overview

`LvcIntegrationFixtures` removes duplicated fixture code from the repository, schematic, and overlay integration suites. It defines the canonical small site used across those suites — site `main` in `minecraft:overworld` with a single region named `Line` — in one-block, parameterized, and two-block variants, so tests can describe a project without hand-assembling `LvcManifest.Site` and `LvcManifest.Region` objects. It also centralizes deterministic player identities, so commit metadata is reproducible.

The second group of helpers supports content tests: `bootstrapMinecraft` initializes the Minecraft registries, `itemList` and `inventoryBlockEntity` construct legacy container NBT, `singleBlockEntityChunk` encodes that NBT into a chunk through `LvcCanonicalNbt`, and `areaSelectionFromBoxes`/`boxJson` build the JSON form of a Litematica area selection. `objectId` exposes the content-addressed object id rule, and `blockPosToList` converts between `BlockPos` and the manifest's integer lists.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcIntegrationFixtures.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcIntegrationFixtures.java
skinparam packageStyle rectangle

rectangle "LvcIntegrationFixtures.java" <<FileLevel>> as file_LvcIntegrationFixtures {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcIntegrationFixtures {
    component "LvcIntegrationFixtures.java::<b>LvcIntegrationFixtures()</b>" <<FunctionLevel>> as m_1
    component "LvcIntegrationFixtures.java::<b>areaSelectionFromBoxes()</b>" <<FunctionLevel>> as m_2
    component "LvcIntegrationFixtures.java::<b>blockPosToList()</b>" <<FunctionLevel>> as m_3
    component "LvcIntegrationFixtures.java::<b>bootstrapMinecraft()</b>" <<FunctionLevel>> as m_4
    component "LvcIntegrationFixtures.java::<b>boxJson()</b>" <<FunctionLevel>> as m_5
    component "LvcIntegrationFixtures.java::<b>inventoryBlockEntity()</b>" <<FunctionLevel>> as m_6
    component "LvcIntegrationFixtures.java::<b>itemList()</b>" <<FunctionLevel>> as m_7
    component "LvcIntegrationFixtures.java::<b>objectId()</b>" <<FunctionLevel>> as m_8
    component "LvcIntegrationFixtures.java::<b>placementAt()</b>" <<FunctionLevel>> as m_9
    component "LvcIntegrationFixtures.java::<b>player()</b>" <<FunctionLevel>> as m_10
    component "LvcIntegrationFixtures.java::<b>singleBlockEntityChunk()</b>" <<FunctionLevel>> as m_11
    component "LvcIntegrationFixtures.java::<b>singleLineSite()</b>" <<FunctionLevel>> as m_12
    component "LvcIntegrationFixtures.java::<b>twoBlockSite()</b>" <<FunctionLevel>> as m_13
  }
}

cloud "BlockEntityRecord()" as ext_6
cloud "LvcPlayerIdentity()" as ext_4
cloud "LvcSitePlacement()" as ext_3
cloud "Region()" as ext_9
cloud "Site()" as ext_8
cloud "encodeBlockEntity()" as ext_7
cloud "fromTrackedContent()" as ext_5
cloud "of()" as ext_1
cloud "put()" as ext_2

m_3 --> ext_1
m_6 --> ext_2
m_6 <--> m_7
m_8 <--> m_8
m_9 --> ext_3
m_9 --> ext_1
m_10 --> ext_4
m_11 --> ext_5
m_11 --> ext_1
m_11 --> ext_6
m_11 --> ext_7
m_12 --> ext_8
m_12 --> ext_1
m_12 --> ext_9
m_13 --> ext_8
m_13 --> ext_1
m_13 --> ext_9
@enduml
```

PlantUML sources: [light theme](LvcIntegrationFixtures_decomposition_light.puml) · [dark theme](LvcIntegrationFixtures_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import java.nio.charset.StandardCharsets;
import java.util.BitSet;
import java.util.List;
import java.util.Map;
import java.util.UUID;
import com.google.gson.JsonArray;
import com.google.gson.JsonObject;
import com.google.gson.JsonPrimitive;
import net.minecraft.DetectedVersion;
import net.minecraft.SharedConstants;
import net.minecraft.core.BlockPos;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.nbt.ListTag;
import net.minecraft.server.Bootstrap;
import fi.dy.masa.litematica.selection.AreaSelection;
import fi.dy.masa.malilib.util.data.json.JsonUtils;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.storage.LvcCanonicalNbt;
import me.arnavpmr.lvc.storage.LvcChunkStore;
```

- Java utility imports (`StandardCharsets`, `BitSet`, `List`, `Map`, `UUID`)  -  player UUID derivation, chunk masks, site component lists, empty hash maps, and identities.
- Gson (`JsonArray`, `JsonObject`, `JsonPrimitive`)  -  builds the area-selection JSON consumed by `AreaSelection.fromJson`.
- Minecraft (`DetectedVersion`, `SharedConstants`, `Bootstrap`, `BlockPos`, `CompoundTag`, `ListTag`)  -  registry bootstrap, position handling, and NBT construction.
- Litematica/MaLiLib (`AreaSelection`, `JsonUtils`)  -  the target selection type and its block-position JSON helper.
- LVC model/storage (`LvcChunk`, `LvcManifest`, `LvcSitePlacement`, `LvcCanonicalNbt`, `LvcChunkStore`)  -  the manifest site/region records, placement record, canonical block-entity encoding, and object-id computation.

---

## 3. Class Declaration

```java
final class LvcIntegrationFixtures
{
```

A package-private final class with only static factory helpers and a private constructor.

---

## 4. Constructor

```java
private LvcIntegrationFixtures()
```

Empty private constructor that makes the fixture holder non-instantiable.

---

## 5. `singleLineSite()` (no-arg)

```java
static LvcManifest.Site singleLineSite()
```

Returns `singleLineSite(1)`, the default one-block site. Keeping the no-arg overload means the common fixture does not have to spell out the size, while the parameterized overload below remains the single implementation.

---

## 6. `singleLineSite()` (int)

```java
static LvcManifest.Site singleLineSite(int sizeX)
```

Constructs `new LvcManifest.Site("main", "Main", "minecraft:overworld", regions, Map.of())` with one `LvcManifest.Region("line", "Line", List.of(0, 0, 0), List.of(sizeX, 1, 1))`. The five-argument `Site` constructor derives the hash-index path and copies the empty map into both full and tracked hashes, so the fixture begins with no content references. `sizeX` controls how many blocks along X the single region tracks, which determines how many tracked ordinals exist in the captured chunk.

---

## 7. `twoBlockSite()`

```java
static LvcManifest.Site twoBlockSite()
```

Same site and region identity as `singleLineSite`, but the region size is `[2,1,1]`. Semantic merge tests use it so each branch can edit a different tracked block within the same chunk and the merge can combine both edits.

---

## 8. `placementAt()`

```java
static LvcSitePlacement placementAt(int x, int y, int z)
```

Returns `new LvcSitePlacement("minecraft:overworld", List.of(x, y, z))`. The placement carries the dimension and world origin that commits and schematic builds use to map tracked chunk positions into world coordinates.

---

## 9. `player()`

```java
static LvcPlayerIdentity player(String name)
```

Builds `new LvcPlayerIdentity(name, UUID.nameUUIDFromBytes(name.getBytes(StandardCharsets.UTF_8)))`. `nameUUIDFromBytes` is Java's name-based (version 3) UUID derivation, so the same player name always maps to the same UUID and commit metadata stays deterministic across runs. Different names produce different identities, which the resolution loop relies on when it suffixes names with the resolution constant.

---

## 10. `bootstrapMinecraft()`

```java
static void bootstrapMinecraft()
```

Calls `SharedConstants.setVersion(DetectedVersion.BUILT_IN)` and then `Bootstrap.bootStrap()`. The first call supplies the built-in game version that `SharedConstants` normally receives from the game bootstrap; the second populates the block, item, and NBT registries. Schematic and NBT tests must call this before touching `Blocks`, `CompoundTag`, or codecs that resolve block states.

---

## 11. `itemList()`

```java
static ListTag itemList(int count, String itemId)
```

Creates a `ListTag`, appends one `CompoundTag` with byte `Slot` `0`, string `id` set to `itemId`, and integer `count`, and returns the list. This mirrors the item stack layout Litematica reads from block entities, which lets `inventoryBlockEntity` produce recognizable container contents.

---

## 12. `inventoryBlockEntity()`

```java
static CompoundTag inventoryBlockEntity(String itemId, String customName)
```

Creates a furnace block entity: string `id` `minecraft:furnace`, string `CustomName` from `customName`, `Items` from `itemList(1, itemId)`, and absolute coordinates `123`, `64`, `-20`. The non-local coordinates are metadata only; they intentionally force schematic-building tests to prove that NBT positions are rewritten to region-local coordinates.

---

## 13. `singleBlockEntityChunk()`

```java
static LvcChunk singleBlockEntityChunk(CompoundTag blockEntity) throws Exception
```

Allocates a `BitSet` of `LvcChunk.DEFAULT_VOLUME`, sets only bit `0`, and calls `LvcChunk.fromTrackedContent` with `LvcChunk.DEFAULT_SIZE` on all three axes, the mask, palette `List.of("minecraft:furnace")`, and one `LvcChunk.BlockEntityRecord` at ordinal `0` whose payload is `LvcCanonicalNbt.encodeBlockEntity(blockEntity)`. The result is a valid one-block chunk carrying the encoded block entity, suitable for storage and serialization tests. The method declares `Exception` because canonical encoding can fail.

---

## 14. `areaSelectionFromBoxes()`

```java
static AreaSelection areaSelectionFromBoxes(String name, List<JsonObject> boxes)
```

Builds the JSON representation of a Litematica area selection: a `current` primitive naming the first box (empty string when `boxes` is empty), a `name` primitive, and a `boxes` array containing the supplied objects in order. The root is passed to `AreaSelection.fromJson`, so the returned instance has been validated by Litematica's own deserializer.

---

## 15. `boxJson()`

```java
static JsonObject boxJson(String name, BlockPos pos1, BlockPos pos2)
```

Creates a `JsonObject` with `name`, `pos1`, and `pos2`, encoding both corners with `JsonUtils.blockPosToJson`. The result feeds `areaSelectionFromBoxes` and matches the schema Litematica writes for selection boxes.

---

## 16. `objectId()`

```java
static String objectId(String value)
```

Returns `LvcChunkStore.objectId(value.getBytes(StandardCharsets.UTF_8))`, the same content hash used when chunk objects are stored. Tests can therefore compute the expected object id for a known payload before any write happens.

---

## 17. `blockPosToList()`

```java
static List<Integer> blockPosToList(BlockPos pos)
```

Returns `List.of(pos.getX(), pos.getY(), pos.getZ())`, the manifest's integer-vector form. Schematic tests compare region offsets and regions' minimum coordinates with these lists, which avoids depending on `BlockPos.equals` or on serialized strings.
