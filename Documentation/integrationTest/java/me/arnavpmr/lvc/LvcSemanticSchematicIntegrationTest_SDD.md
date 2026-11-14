# LvcSemanticSchematicIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcSemanticSchematicIntegrationTest.md](./LvcSemanticSchematicIntegrationTest.md)  
> **Source File:** [LvcSemanticSchematicIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticSchematicIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `semanticAirSchematicPreservesCommitRegions()`](#6-semanticairschematicpreservescommitregions)
- [7. `semanticWorkingTreeSchematicLoadsFullHashes()`](#7-semanticworkingtreeschematicloadsfullhashes)
- [8. `semanticSparseSchematicUsesStructureVoidForSkippedBlocks()`](#8-semanticsparseschematicusesstructurevoidforskippedblocks)
- [9. `semanticWorkingTreeSchematicLoadsBlockEntityNbt()`](#9-semanticworkingtreeschematicloadsblockentitynbt)
- [10. `semanticWorkingTreeSchematicPromotesContainerComponents()`](#10-semanticworkingtreeschematicpromotescontainercomponents)
- [11. `semanticCommitExportUsesSelectedCommit()`](#11-semanticcommitexportusesselectedcommit)


## Usage

The suite runs from `LvcSemanticStorageIntegrationTest.runAll()` after the overlay-cache suite. Its scenarios create semantic repositories in `Files.createTempDirectory` directories, commit content captured from `FakeWorldReader`, and call `LvcSemanticSchematicBuilder` and `LvcSemanticProjectOperations` on the integration-test thread. Because the assertions read `Blocks` and `CompoundTag`, every case first calls `bootstrapMinecraft()` to initialize the Minecraft registries; no client world, tick loop, or Litematica placement is required.

---

## 1. Overview

`LvcSemanticSchematicIntegrationTest` covers the read side of the semantic store: turning a committed manifest plus chunk objects into `LitematicaSchematic` instances that Litematica can load. It validates the three build entry points used by the mod — a working-tree build that resolves full hashes from the repository, an air build used to clear previously placed regions, and a chunk-at-a-time `BuildSession` that applies a block-inclusion predicate and fills skipped positions with `minecraft:structure_void`. It also validates block-entity translation: stored NBT is rebased to region-local coordinates and component-form container data is promoted to the `Items` list Litematica understands.

The final case covers commit export. `buildSemanticCommitSchematic` must render the exact commit requested rather than the working tree, and `exportCommitToLitematic` must write a deterministic `<project>-<shortId>.litematic` file whose name and path repeat on re-export. The export directory is deliberately outside the repository so the suite can assert that exporting never dirties the Git working tree.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticSchematicIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcSemanticSchematicIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcSemanticSchematicIntegrationTest.java" <<FileLevel>> as file_LvcSemanticSchematicIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticSchematicIntegrationTest {
    component "LvcSemanticSchematicIntegrationTest.java::<b>LvcSemanticSchematicIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticSchematicIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticSchematicIntegrationTest.java::<b>semanticAirSchematicPreservesCommitRegions()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticSchematicIntegrationTest.java::<b>semanticCommitExportUsesSelectedCommit()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticSchematicIntegrationTest.java::<b>semanticSparseSchematicUsesStructureVoidForSkippedBlocks()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticSchematicIntegrationTest.java::<b>semanticWorkingTreeSchematicLoadsBlockEntityNbt()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticSchematicIntegrationTest.java::<b>semanticWorkingTreeSchematicLoadsFullHashes()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticSchematicIntegrationTest.java::<b>semanticWorkingTreeSchematicPromotesContainerComponents()</b>" <<FunctionLevel>> as m_8
  }
}

cloud "LvcIntPosition()" as ext_13
cloud "assertEquals()" as ext_8
cloud "assertNotNull()" as ext_9
cloud "assertTrue()" as ext_18
cloud "beginSchematicBuild()" as ext_19
cloud "blockPosToList()" as ext_11
cloud "blockStateString()" as ext_26
cloud "bootstrapMinecraft()" as ext_2
cloud "buildAirSchematic()" as ext_7
cloud "buildSemanticCommitSchematic()" as ext_16
cloud "buildWorkingTreeSchematic()" as ext_28
cloud "commit()" as ext_15
cloud "commitSite()" as ext_14
cloud "exportCommitToLitematic()" as ext_17
cloud "includedBlocks()" as ext_24
cloud "initProject()" as ext_3
cloud "isComplete()" as ext_21
cloud "of()" as ext_10
cloud "placementAt()" as ext_5
cloud "player()" as ext_6
cloud "processNextChunk()" as ext_22
cloud "put()" as ext_29
cloud "readObject()" as ext_20
cloud "result()" as ext_23
cloud "run()" as ext_1
cloud "setBlock()" as ext_12
cloud "setBlockEntity()" as ext_27
cloud "singleLineSite()" as ext_4
cloud "structureVoidBlocks()" as ext_25

m_2 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_9
m_3 --> ext_10
m_3 --> ext_11
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_4 --> ext_5
m_4 --> ext_6
m_4 --> ext_12
m_4 --> ext_13
m_4 --> ext_14
m_4 --> ext_9
m_4 --> ext_15
m_4 --> ext_16
m_4 --> ext_8
m_4 --> ext_17
m_4 --> ext_18
m_5 --> ext_2
m_5 --> ext_12
m_5 --> ext_13
m_5 --> ext_3
m_5 --> ext_4
m_5 --> ext_5
m_5 --> ext_6
m_5 --> ext_19
m_5 --> ext_20
m_5 --> ext_21
m_5 --> ext_22
m_5 --> ext_23
m_5 --> ext_9
m_5 --> ext_8
m_5 --> ext_24
m_5 --> ext_25
m_6 --> ext_2
m_6 --> ext_26
m_6 --> ext_27
m_6 --> ext_13
m_6 --> ext_3
m_6 --> ext_4
m_6 --> ext_5
m_6 --> ext_6
m_6 --> ext_28
m_6 --> ext_9
m_6 --> ext_8
m_7 --> ext_2
m_7 --> ext_12
m_7 --> ext_13
m_7 --> ext_3
m_7 --> ext_4
m_7 --> ext_5
m_7 --> ext_6
m_7 --> ext_28
m_7 --> ext_9
m_7 --> ext_8
m_7 --> ext_10
m_7 --> ext_11
m_8 --> ext_2
m_8 --> ext_26
m_8 --> ext_29
m_8 --> ext_27
m_8 --> ext_13
m_8 --> ext_3
m_8 --> ext_4
m_8 --> ext_5
m_8 --> ext_6
m_8 --> ext_28
m_8 --> ext_9
m_8 --> ext_8
@enduml
```

PlantUML sources: [light theme](LvcSemanticSchematicIntegrationTest_decomposition_light.puml) · [dark theme](LvcSemanticSchematicIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.semantic.LvcSemanticProjectOperations;
import me.arnavpmr.lvc.semantic.LvcExportResult;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.blockPosToList;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.bootstrapMinecraft;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.objectId;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.placementAt;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.player;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.singleLineSite;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Map;
import net.minecraft.core.BlockPos;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.nbt.ListTag;
import net.minecraft.world.level.block.Blocks;
import org.eclipse.jgit.api.Git;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.semantic.LvcSemanticSchematicBuilder;
import me.arnavpmr.lvc.storage.LvcChunkStore;
```

- `LvcSemanticRepository`  -  project initialization and commit-site results used to produce fixture versions.
- `LvcSemanticProjectOperations`, `LvcExportResult`  -  the commit-schematic build and litematic export under test, including the result's `fileName()`/`file()`.
- Static `LvcIntegrationFixtures` imports  -  `bootstrapMinecraft`, `singleLineSite`, `placementAt`, `player`, and `blockPosToList` build the fixtures and expected region offsets; `objectId` is imported but shadowed by the sparse-build lambda parameter, so the helper is never called in this file.
- `Files`, `Path`  -  temporary repositories, output directories, and file-existence assertions.
- `List`, `Map`  -  expected region offsets and the block-entity map type.
- Minecraft (`BlockPos`, `CompoundTag`, `ListTag`, `Blocks`)  -  block-entity construction and restored-state assertions.
- `Git`  -  opens the project to assert a clean status after export.
- `LvcMinecraftWorldReader`  -  converts `Blocks.CHEST.defaultBlockState()` into the block-state string the fake reader returns.
- `LvcIntPosition`  -  positions mutated in the fake world.
- `LvcSemanticSchematicBuilder`  -  the working-tree, air, and session builders under test.
- `LvcChunkStore`  -  supplies the object-reader lambda used by the sparse build session.

---

## 3. Class Declaration

```java
final class LvcSemanticSchematicIntegrationTest
{
```

A package-private final class with only static members and a private constructor: a `runAll`-style suite driven by `IntegrationTestSupport.run`.

---

## 4. Constructor

```java
private LvcSemanticSchematicIntegrationTest()
```

Empty private constructor that prevents instantiation of the static suite.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Runs the six scenarios through `IntegrationTestSupport.run`, which labels each case with a human-readable title, prints `[PASS]`/`[FAIL]`, and rethrows the first failure. Registration order is working-tree full hashes, air schematic, sparse schematic, block-entity NBT, container components, and commit export; it differs from the declaration order of `semanticAirSchematicPreservesCommitRegions`, which is declared first but registered second. Every scenario bootstraps Minecraft itself, so the order does not affect registry initialization.

---

## 6. `semanticAirSchematicPreservesCommitRegions()`

```java
private static void semanticAirSchematicPreservesCommitRegions() throws Exception
```

Calls `bootstrapMinecraft()`, initializes a two-block site at placement `(4,5,6)`, and calls `LvcSemanticSchematicBuilder.buildAirSchematic(manifest, "main", placementAt(4,5,6))`. The resulting schematic must have exactly one sub-region, the `Line` container must exist, its offset must be `[0,0,0]` in list form, and both container cells must equal `Blocks.AIR.defaultBlockState()`. The case fixes the contract that an air schematic keeps the commit's region geometry and only replaces content.

---

## 7. `semanticWorkingTreeSchematicLoadsFullHashes()`

```java
private static void semanticWorkingTreeSchematicLoadsFullHashes() throws Exception
```

Builds a repository whose `Line` region holds stone at `(0,0,0)` and dirt at `(1,0,0)`, then calls `buildWorkingTreeSchematic(repoDir, init.manifest(), "main", placementAt(0,0,0))`. `getSubRegionContainer("Line")` must be non-null, the schematic must have one sub-region at offset `[0,0,0]`, and the two cells must be `Blocks.STONE` and `Blocks.DIRT`. This is the resolution path used for the normal tracking overlay, where every region hash in the manifest is a full-content hash.

---

## 8. `semanticSparseSchematicUsesStructureVoidForSkippedBlocks()`

```java
private static void semanticSparseSchematicUsesStructureVoidForSkippedBlocks() throws Exception
```

Creates the same two-block repository and calls the six-argument `beginSchematicBuild`, passing `LvcChunkStore.readObject(repoDir, objectId)` as the `ChunkObjectReader`, `null` as the loot-preview `ServerLevel`, and `(block, parsedState) -> block.projectPos().x() == 1` as the inclusion predicate. The session is drained with `while (!session.isComplete()) session.processNextChunk()`, then `session.result()` is inspected: block `0` must be `Blocks.STRUCTURE_VOID` because it was filtered out, block `1` must remain `Blocks.DIRT`, and the session counters must report one included and one structure-void block. The case documents how sparse/selection-limited overlays preserve geometry without painting excluded blocks.

---

## 9. `semanticWorkingTreeSchematicLoadsBlockEntityNbt()`

```java
private static void semanticWorkingTreeSchematicLoadsBlockEntityNbt() throws Exception
```

Places a chest block state at `(0,0,0)` and stores a `CompoundTag` with `id` `minecraft:chest`, `custom_name` `LVC Test Chest`, and coordinates `123`, `64`, `-9`. After `buildWorkingTreeSchematic`, the block-entity map for region `Line` must contain an entry at `new BlockPos(0,0,0)` whose id and custom name match and whose `x`, `y`, and `z` integers are all `0`. The assertion pins the rebasing rule: stored NBT keeps its payload but is rewritten to region-local coordinates.

---

## 10. `semanticWorkingTreeSchematicPromotesContainerComponents()`

```java
private static void semanticWorkingTreeSchematicPromotesContainerComponents() throws Exception
```

Builds a chest block entity whose `components` compound contains a `minecraft:container` list with one slot compound: `slot` `4` and an `item` compound with id `minecraft:purple_shulker_box` and count `5`. After building the schematic, the restored NBT must expose an `Items` list of size `1` whose first compound has byte `Slot` `4`, id `minecraft:purple_shulker_box`, and integer `count` `5`. This covers Minecraft's component-based container format, which Litematica cannot read directly, so the builder rewrites it to the legacy `Items` layout.

---

## 11. `semanticCommitExportUsesSelectedCommit()`

```java
private static void semanticCommitExportUsesSelectedCommit() throws Exception
```

Commits a two-block `ExportProject` and then commits a dirt change at `(1,0,0)`, asserting the second `commitSite` produced a commit. `LvcSemanticProjectOperations.buildSemanticCommitSchematic` is called for both commit ids: the initial schematic must contain stone at `(1,0,0)` and the updated one dirt, proving the build reads the selected commit instead of the working tree. `exportCommitToLitematic` is then called twice for the initial commit into the same output directory: both results must report `ExportProject-<first 8 chars of the commit id>.litematic`, the `file()` paths must be equal, and both files must exist, so a re-export overwrites one deterministic file. The final JGit check requires a clean status, confirming that writing outside the repository does not touch tracked files.
