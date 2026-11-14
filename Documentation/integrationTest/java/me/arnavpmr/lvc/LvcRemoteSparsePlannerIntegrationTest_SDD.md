# LvcRemoteSparsePlannerIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcRemoteSparsePlannerIntegrationTest.md](./LvcRemoteSparsePlannerIntegrationTest.md)  
> **Source File:** [LvcRemoteSparsePlannerIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcRemoteSparsePlannerIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `remoteServuxSparsePlannerTracksVerifierVisibleBlockEntityInventory()`](#6-remoteservuxsparseplannertracksverifiervisibleblockentityinventory)
- [7. `remoteServuxSparsePlannerRequiresAuthoritativeInventoryAfterReconnect()`](#7-remoteservuxsparseplannerrequiresauthoritativeinventoryafterreconnect)
- [8. `remoteCommandSparsePlannerBuildsBlockStateOnlySchematic()`](#8-remotecommandsparseplannerbuildsblockstateonlyschematic)
- [9. `remoteCommandSparsePlannerSkipsUntrackedGaps()`](#9-remotecommandsparseplannerskipsuntrackedgaps)
- [10. `remoteCommandSparsePlannerRejectsUnreadableBlocks()`](#10-remotecommandsparseplannerrejectsunreadableblocks)


## Usage

The suite runs from `LvcSemanticStorageIntegrationTest.runAll()` after the capture/scan and schematic suites. It builds real `LitematicaSchematic` containers, so each case that asserts container content first calls `LvcIntegrationFixtures.bootstrapMinecraft()`. The planners are constructed directly against a `FakeWorldReader` and a committed `LvcManifest.Site`; no tick thread, task scheduler, or network backend is involved, and all JGit work is finished through the synchronous `initProject`/`beginSchematicBuild` calls.

---

## 1. Overview

`LvcRemoteSparsePlannerIntegrationTest` verifies the sparse-paste decision logic used when a remote world is displayed through Litematica. The planner is passed to `LvcSemanticSchematicBuilder.beginSchematicBuild` as its include callback: for every tracked target block it compares the stored target with the live world and reports whether that block belongs in the sparse schematic. `LvcWorldBackend.SERVUX` can read block-entity NBT, so container inventory differences are real, verifier-visible changes and are included; `LvcWorldBackend.COMMANDS` cannot read block-entity data, so block-entity-only targets are skipped and counted as ignored, and only block-state differences drive block mutations.

The suite asserts the shared contract of both backends: untracked gaps and unchanged blocks are skipped and become `Blocks.STRUCTURE_VOID` in the region container, changed blocks are included and counted by `BuildSession.includedBlocks()`, and the planner's counters (`scannedBlocks`, `stateMismatches`, `blockEntityMismatches`, `ignoredBlockEntityTargets`) agree with the resulting schematic. For `COMMANDS` it additionally checks `commandMutations()` and `furnaceXpCleanupCandidates()`, which the caller uses to apply exact block changes and clean up furnace experience after the paste.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRemoteSparsePlannerIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcRemoteSparsePlannerIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcRemoteSparsePlannerIntegrationTest.java" <<FileLevel>> as file_LvcRemoteSparsePlannerIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRemoteSparsePlannerIntegrationTest {
    component "LvcRemoteSparsePlannerIntegrationTest.java::<b>LvcRemoteSparsePlannerIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcRemoteSparsePlannerIntegrationTest.java::<b>remoteCommandSparsePlannerBuildsBlockStateOnlySchematic()</b>" <<FunctionLevel>> as m_2
    component "LvcRemoteSparsePlannerIntegrationTest.java::<b>remoteCommandSparsePlannerRejectsUnreadableBlocks()</b>" <<FunctionLevel>> as m_3
    component "LvcRemoteSparsePlannerIntegrationTest.java::<b>remoteCommandSparsePlannerSkipsUntrackedGaps()</b>" <<FunctionLevel>> as m_4
    component "LvcRemoteSparsePlannerIntegrationTest.java::<b>remoteServuxSparsePlannerRequiresAuthoritativeInventoryAfterReconnect()</b>" <<FunctionLevel>> as m_5
    component "LvcRemoteSparsePlannerIntegrationTest.java::<b>remoteServuxSparsePlannerTracksVerifierVisibleBlockEntityInventory()</b>" <<FunctionLevel>> as m_6
    component "LvcRemoteSparsePlannerIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "CommandMutation()" as ext_28
cloud "LvcIntPosition()" as ext_4
cloud "LvcRemoteSparseTargetPlanner()" as ext_11
cloud "Region()" as ext_37
cloud "TargetBlock()" as ext_34
cloud "affectedRegionIds()" as ext_31
cloud "assertEquals()" as ext_18
cloud "assertNotNull()" as ext_17
cloud "assertTrue()" as ext_30
cloud "beginSchematicBuild()" as ext_13
cloud "blockEntityMismatches()" as ext_23
cloud "blockEntityReadCount()" as ext_25
cloud "blockStateString()" as ext_2
cloud "bootstrapMinecraft()" as ext_1
cloud "commandMutations()" as ext_29
cloud "contains()" as ext_32
cloud "encodeBlockEntity()" as ext_39
cloud "finishSchematicBuild()" as ext_15
cloud "furnaceXpCleanupCandidates()" as ext_27
cloud "ignoredBlockEntityTargets()" as ext_24
cloud "include()" as ext_35
cloud "includedBlocks()" as ext_19
cloud "initProject()" as ext_7
cloud "inventoryBlockEntity()" as ext_6
cloud "of()" as ext_26
cloud "placementAt()" as ext_9
cloud "player()" as ext_10
cloud "put()" as ext_38
cloud "readObject()" as ext_14
cloud "result()" as ext_16
cloud "run()" as ext_40
cloud "scannedBlocks()" as ext_21
cloud "setBlock()" as ext_3
cloud "setBlockEntity()" as ext_5
cloud "setUnavailable()" as ext_33
cloud "singleLineSite()" as ext_8
cloud "site()" as ext_12
cloud "stateMismatches()" as ext_22
cloud "structureVoidBlocks()" as ext_20
cloud "validatedSingleSite()" as ext_36

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_2 --> ext_9
m_2 --> ext_10
m_2 --> ext_11
m_2 --> ext_12
m_2 --> ext_13
m_2 --> ext_14
m_2 --> ext_15
m_2 --> ext_16
m_2 --> ext_17
m_2 --> ext_18
m_2 --> ext_19
m_2 --> ext_20
m_2 --> ext_21
m_2 --> ext_22
m_2 --> ext_23
m_2 --> ext_24
m_2 --> ext_25
m_2 --> ext_26
m_2 --> ext_27
m_2 --> ext_28
m_2 --> ext_29
m_2 --> ext_30
m_2 --> ext_31
m_2 --> ext_32
m_3 --> ext_33
m_3 --> ext_4
m_3 --> ext_11
m_3 --> ext_8
m_3 --> ext_34
m_3 --> ext_35
m_3 --> ext_30
m_3 --> ext_32
m_3 --> ext_18
m_3 --> ext_21
m_4 --> ext_1
m_4 --> ext_36
m_4 --> ext_26
m_4 --> ext_37
m_4 --> ext_3
m_4 --> ext_4
m_4 --> ext_7
m_4 --> ext_9
m_4 --> ext_10
m_4 --> ext_11
m_4 --> ext_12
m_4 --> ext_13
m_4 --> ext_14
m_4 --> ext_15
m_4 --> ext_16
m_4 --> ext_17
m_4 --> ext_18
m_4 --> ext_19
m_4 --> ext_20
m_4 --> ext_31
m_5 --> ext_1
m_5 --> ext_2
m_5 --> ext_38
m_5 --> ext_34
m_5 --> ext_4
m_5 --> ext_39
m_5 --> ext_3
m_5 --> ext_11
m_5 --> ext_8
m_5 --> ext_30
m_5 --> ext_35
m_5 --> ext_5
m_5 --> ext_6
m_5 --> ext_18
m_5 --> ext_23
m_6 --> ext_1
m_6 --> ext_2
m_6 --> ext_3
m_6 --> ext_4
m_6 --> ext_5
m_6 --> ext_6
m_6 --> ext_7
m_6 --> ext_8
m_6 --> ext_9
m_6 --> ext_10
m_6 --> ext_11
m_6 --> ext_12
m_6 --> ext_13
m_6 --> ext_14
m_6 --> ext_15
m_6 --> ext_16
m_6 --> ext_17
m_6 --> ext_18
m_6 --> ext_21
m_6 --> ext_22
m_6 --> ext_23
m_6 --> ext_24
m_6 --> ext_25
m_6 --> ext_19
m_6 --> ext_20
m_7 --> ext_40
@enduml
```

PlantUML sources: [light theme](LvcRemoteSparsePlannerIntegrationTest_decomposition_light.puml) · [dark theme](LvcRemoteSparsePlannerIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import static me.arnavpmr.lvc.LvcIntegrationFixtures.bootstrapMinecraft;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.inventoryBlockEntity;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.objectId;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.placementAt;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.player;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.singleLineSite;
import static me.arnavpmr.lvc.LvcSemanticTestSupport.*;

import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Set;
import net.minecraft.core.BlockPos;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.nbt.ListTag;
import net.minecraft.world.level.block.Blocks;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.semantic.LvcSemanticSchematicBuilder;
import me.arnavpmr.lvc.storage.LvcCanonicalNbt;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.task.LvcRemoteSparseTargetPlanner;
import me.arnavpmr.lvc.world.LvcWorldBackend;
```

- Static fixture imports  -  `bootstrapMinecraft`, `inventoryBlockEntity`, `objectId`, `placementAt`, `player`, and `singleLineSite` from `LvcIntegrationFixtures`, plus the wildcard import of `LvcSemanticTestSupport` for `validatedSingleSite` and `finishSchematicBuild`.
- `java.nio.file`, `java.util`  -  temporary repositories and list/set assertions on mutations and affected regions.
- `BlockPos`, `CompoundTag`, `ListTag`, `Blocks`  -  command-mutation positions, inventory NBT, the empty `Items` list, and furnace/stone/dirt/structure-void states.
- `LvcMinecraftWorldReader`  -  converts `Blocks.FURNACE.defaultBlockState()` into the canonical block-state string stored in the manifest.
- `me.arnavpmr.lvc.model`  -  chunk-coordinate, position, and manifest value types used to address targets.
- `LvcSemanticSchematicBuilder`, `LvcCanonicalNbt`, `LvcChunkStore`  -  schematic building, canonical block-entity encoding, and object loading from the repository.
- `LvcSemanticRepository`, `LvcRemoteSparseTargetPlanner`, `LvcWorldBackend`  -  project initialization, the planner under test, and the backend selector.

---

## 3. Class Declaration

```java
final class LvcRemoteSparsePlannerIntegrationTest
{
```

A package-private final class with only static members and a private constructor, run as a `runAll`-style suite rather than through a test framework.

---

## 4. Constructor

```java
private LvcRemoteSparsePlannerIntegrationTest()
```

Empty private constructor that prevents instantiation of the static suite.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Runs the five planner scenarios in declaration order through `IntegrationTestSupport.run`, which prints `[PASS]`/`[FAIL]` per case and rethrows the first failure. The first case bootstraps Minecraft for every later case in the same process, but each case is otherwise independent because it creates its own temporary repository and fake reader.

---

## 6. `remoteServuxSparsePlannerTracksVerifierVisibleBlockEntityInventory()`

```java
private static void remoteServuxSparsePlannerTracksVerifierVisibleBlockEntityInventory() throws Exception
```

The target snapshot is a four-block furnace line at x = 0..3: position 0 holds `minecraft:stone` named `Stored Name`, position 1 holds `minecraft:diamond` named `Stored Inventory`, position 2 is a furnace with no block entity, and position 3 holds `minecraft:gold_ingot` named `Stored Inventory`. It is committed with `LvcSemanticRepository.initProject` on `singleLineSite(4)`. The live reader differs at every position except the block: 0 has the same stone inventory but renamed and with timer tags, 1 has `minecraft:dirt`, 2 has an unexpected `minecraft:emerald`, and 3 has no block entity at all. A `SERVUX` planner is passed to `beginSchematicBuild` as the include callback, the session is drained with `finishSchematicBuild`, and the `Line` container must show `STRUCTURE_VOID` at 0 (non-visible NBT drift) and furnaces at 1, 2, and 3 (inventory diffs). The counters must be four scanned blocks, zero block-state mismatches, three block-entity mismatches, zero ignored targets, four live block-entity reads, three included blocks, and one structure-void block.

---

## 7. `remoteServuxSparsePlannerRequiresAuthoritativeInventoryAfterReconnect()`

```java
private static void remoteServuxSparsePlannerRequiresAuthoritativeInventoryAfterReconnect() throws Exception
```

Builds a `TargetBlock` for a furnace at the origin whose stored block entity is an encoded empty furnace inventory (`id = minecraft:furnace`, empty `Items` list) and gives it to a `SERVUX` planner whose reader reports the furnace block but no block-entity data, as happens right after a reconnect. `include(target, Blocks.FURNACE.defaultBlockState())` must return `false`, because a missing post-reconnect inventory is indistinguishable from an empty target and a sparse paste must not overwrite server contents it could not read. A second planner with a reader that supplies a `minecraft:diamond` inventory named `Server Inventory` must return `true` and count one block-entity mismatch.

---

## 8. `remoteCommandSparsePlannerBuildsBlockStateOnlySchematic()`

```java
private static void remoteCommandSparsePlannerBuildsBlockStateOnlySchematic() throws Exception
```

The target is `singleLineSite(3)` captured from a reader where position 0 is a furnace with a stored diamond inventory, position 1 is `minecraft:dirt`, and the default stone fills position 2. The live reader reports a matching furnace at 0 (no block entity), default stone at 1 (so the stored dirt is a block-state mismatch), and a furnace at 2 (so the stored stone is a mismatch). Because the backend is `COMMANDS`, the planner must not read block-entity NBT (`liveReader.blockEntityReadCount() == 0`) and must skip the inventory-only target at 0 as `STRUCTURE_VOID`. The built `Line` container must contain dirt at 1 and stone at 2, with two included blocks and one structure-void block. The planner must report three scanned blocks, two state mismatches, zero block-entity mismatches, one ignored block-entity target, `furnaceXpCleanupCandidates()` equal to `[BlockPos(2,0,0)]`, `commandMutations()` containing exactly the dirt change at 1 and the stone change at 2, and `affectedRegionIds()` containing `line`.

---

## 9. `remoteCommandSparsePlannerSkipsUntrackedGaps()`

```java
private static void remoteCommandSparsePlannerSkipsUntrackedGaps() throws Exception
```

Defines two one-block regions, `Left` at `(0,0,0)` and `Right` at `(2,0,0)`, leaving `(1,0,0)` untracked, and commits them from a target reader where only the right position is dirt. The live reader stays on the default stone, so the left region is unchanged and the right region differs. A `COMMANDS` sparse build must produce `STRUCTURE_VOID` at `(0,0,0)` of the `Left` container and dirt at `(0,0,0)` of the `Right` container, with one included block, one structure-void block, and `affectedRegionIds()` exactly `Set.of("right")` so entity cleanup is limited to the touched region.

---

## 10. `remoteCommandSparsePlannerRejectsUnreadableBlocks()`

```java
private static void remoteCommandSparsePlannerRejectsUnreadableBlocks() throws Exception
```

The live reader reports stone by default but marks `(0,0,0)` unavailable, and a `COMMANDS` planner is given `singleLineSite(1)` plus a `TargetBlock` for that position with block state `minecraft:stone` and no block entity. Calling `include(block, Blocks.STONE.defaultBlockState())` must throw an `IOException` whose message contains `cannot read tracked block`; the test catches `java.io.IOException` explicitly and then asserts `scannedBlocks() == 0`, proving the planner aborts before counting or applying anything when the remote world cannot be read.
