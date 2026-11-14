# LvcSemanticCaptureScanIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcSemanticCaptureScanIntegrationTest.md](./LvcSemanticCaptureScanIntegrationTest.md)  
> **Source File:** [LvcSemanticCaptureScanIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticCaptureScanIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `captureStoresGapsAsUntrackedPositions()`](#6-capturestoresgapsasuntrackedpositions)
- [7. `captureChangesOnlyTheIntersectingStorageChunkHash()`](#7-capturechangesonlytheintersectingstoragechunkhash)
- [8. `captureAppliesLocalSiteOriginBeforeReadingWorld()`](#8-captureapplieslocalsiteoriginbeforereadingworld)
- [9. `semanticScanHashesWithoutWritingObjects()`](#9-semanticscanhasheswithoutwritingobjects)
- [10. `semanticScanDetectsBlockEntityInventoryChanges()`](#10-semanticscandetectsblockentityinventorychanges)
- [11. `semanticScanIgnoresEntityOnlyChanges()`](#11-semanticscanignoresentityonlychanges)
- [12. `semanticRestoreModesHandleBlockEntityOnlyChangesByOperation()`](#12-semanticrestoremodeshandleblockentityonlychangesbyoperation)
- [13. `semanticScanComparesTrackedHashesNotObjectReferences()`](#13-semanticscancomparestrackedhashesnotobjectreferences)
- [14. `semanticScanPreflightCanIgnoreStaleStoredTrackedHashes()`](#14-semanticscanpreflightcanignorestalestoredtrackedhashes)
- [15. `semanticScanReportsUnavailableChunksAsUnknown()`](#15-semanticscanreportsunavailablechunksasunknown)


## Usage

The suite is called from `LvcSemanticStorageIntegrationTest.runAll()`, after the chunk-storage and manifest suites. Each case creates its own temporary repository and `FakeWorldReader`, so the cases are order-independent and never touch the Minecraft client or tick thread. The suite does not bootstrap Minecraft itself; it relies on the process-wide `Bootstrap.bootStrap()` performed by the earlier `LvcVerifierHiddenMismatchIntegrationTest` run inside `LvcIntegrationTestSuite`. Capture and scan calls are synchronous, and all assertions are made on returned hashes, decoded chunks, and store paths.

---

## 1. Overview

`LvcSemanticCaptureScanIntegrationTest` pins down the semantic definition of build content. It checks that capture stores only the positions covered by manifest regions (leaving gaps untracked), that capture hashes are per `16³` storage chunk and reused when a chunk is untouched, and that the site placement's origin is added before any world read. It then checks the other half of the contract: `scanSite` produces tracked hashes only and writes no objects, block-entity inventory data participates in the tracked hash while custom names and timer tags do not, entities do not participate in tracked hashes at all, and chunk states classify as unchanged, changed, unknown, or removed.

Data flow per case: build a `LvcManifest.Site` with `LvcSemanticTestSupport.validatedSingleSite` or `LvcIntegrationFixtures.singleLineSite`, feed a populated `FakeWorldReader` to `LvcCaptureEngine.captureSite` (commit) or `LvcCaptureEngine.scanSite` (preflight), then compare the result with stored tracked hashes through `LvcSemanticScanResult.compare`. Chunk payloads are read back with `LvcSemanticTestSupport.readOnlyCapturedChunk`, which decodes the single captured object from `LvcChunkStore`.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticCaptureScanIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcSemanticCaptureScanIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcSemanticCaptureScanIntegrationTest.java" <<FileLevel>> as file_LvcSemanticCaptureScanIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticCaptureScanIntegrationTest {
    component "LvcSemanticCaptureScanIntegrationTest.java::<b>LvcSemanticCaptureScanIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticCaptureScanIntegrationTest.java::<b>captureAppliesLocalSiteOriginBeforeReadingWorld()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticCaptureScanIntegrationTest.java::<b>captureChangesOnlyTheIntersectingStorageChunkHash()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticCaptureScanIntegrationTest.java::<b>captureStoresGapsAsUntrackedPositions()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticCaptureScanIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticCaptureScanIntegrationTest.java::<b>semanticRestoreModesHandleBlockEntityOnlyChangesByOperation()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticCaptureScanIntegrationTest.java::<b>semanticScanComparesTrackedHashesNotObjectReferences()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticCaptureScanIntegrationTest.java::<b>semanticScanDetectsBlockEntityInventoryChanges()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticCaptureScanIntegrationTest.java::<b>semanticScanHashesWithoutWritingObjects()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticCaptureScanIntegrationTest.java::<b>semanticScanIgnoresEntityOnlyChanges()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticCaptureScanIntegrationTest.java::<b>semanticScanPreflightCanIgnoreStaleStoredTrackedHashes()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticCaptureScanIntegrationTest.java::<b>semanticScanReportsUnavailableChunksAsUnknown()</b>" <<FunctionLevel>> as m_12
  }
}

cloud "EntityRecord()" as ext_36
cloud "LvcIntPosition()" as ext_8
cloud "Region()" as ext_3
cloud "Result()" as ext_23
cloud "assertEquals()" as ext_10
cloud "assertTrue()" as ext_6
cloud "blockEntityReadCount()" as ext_33
cloud "blockStateString()" as ext_27
cloud "captureSite()" as ext_4
cloud "changedChunks()" as ext_32
cloud "checkout()" as ext_19
cloud "clean()" as ext_25
cloud "clear()" as ext_20
cloud "compare()" as ext_24
cloud "computeTrackedHashesFromFullObjects()" as ext_42
cloud "contains()" as ext_7
cloud "dirtyChunks()" as ext_34
cloud "discard()" as ext_18
cloud "entityPayload()" as ext_37
cloud "entityReadCount()" as ext_39
cloud "exists()" as ext_11
cloud "inventoryBlockEntity()" as ext_29
cloud "isTracked()" as ext_15
cloud "objectId()" as ext_22
cloud "objectPath()" as ext_12
cloud "of()" as ext_2
cloud "palette()" as ext_16
cloud "placementAt()" as ext_5
cloud "readOnlyCapturedChunk()" as ext_13
cloud "resetBlockEntityReadCount()" as ext_30
cloud "resetEntityReadCount()" as ext_38
cloud "restoreStoredEntities()" as ext_21
cloud "run()" as ext_17
cloud "scanSite()" as ext_31
cloud "setBlock()" as ext_9
cloud "setBlockEntity()" as ext_28
cloud "setEntities()" as ext_35
cloud "setUnavailable()" as ext_43
cloud "singleLineSite()" as ext_26
cloud "trackedCount()" as ext_14
cloud "trackedHashesForComparison()" as ext_41
cloud "validatedSingleSite()" as ext_1
cloud "withHashRefs()" as ext_40

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_9
m_3 --> ext_8
m_3 --> ext_10
m_3 --> ext_6
m_3 --> ext_11
m_3 --> ext_12
m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_9
m_4 --> ext_8
m_4 --> ext_4
m_4 --> ext_5
m_4 --> ext_13
m_4 --> ext_10
m_4 --> ext_14
m_4 --> ext_6
m_4 --> ext_15
m_4 --> ext_16
m_5 --> ext_17
m_6 --> ext_18
m_6 --> ext_19
m_6 --> ext_20
m_6 --> ext_6
m_6 --> ext_21
m_7 --> ext_22
m_7 --> ext_23
m_7 --> ext_2
m_7 --> ext_24
m_7 --> ext_6
m_7 --> ext_25
m_7 --> ext_10
m_8 --> ext_26
m_8 --> ext_5
m_8 --> ext_27
m_8 --> ext_28
m_8 --> ext_8
m_8 --> ext_29
m_8 --> ext_4
m_8 --> ext_30
m_8 --> ext_31
m_8 --> ext_24
m_8 --> ext_10
m_8 --> ext_32
m_8 --> ext_6
m_8 --> ext_33
m_8 --> ext_25
m_9 --> ext_26
m_9 --> ext_5
m_9 --> ext_4
m_9 --> ext_9
m_9 --> ext_8
m_9 --> ext_31
m_9 --> ext_24
m_9 --> ext_6
m_9 --> ext_25
m_9 --> ext_10
m_9 --> ext_32
m_9 --> ext_34
m_9 --> ext_11
m_9 --> ext_12
m_10 --> ext_26
m_10 --> ext_5
m_10 --> ext_35
m_10 --> ext_2
m_10 --> ext_36
m_10 --> ext_37
m_10 --> ext_4
m_10 --> ext_38
m_10 --> ext_31
m_10 --> ext_24
m_10 --> ext_6
m_10 --> ext_25
m_10 --> ext_10
m_10 --> ext_39
m_11 --> ext_26
m_11 --> ext_5
m_11 --> ext_4
m_11 --> ext_40
m_11 --> ext_2
m_11 --> ext_22
m_11 --> ext_31
m_11 --> ext_24
m_11 --> ext_41
m_11 --> ext_42
m_11 --> ext_10
m_11 --> ext_32
m_11 --> ext_6
m_11 --> ext_25
m_12 --> ext_26
m_12 --> ext_5
m_12 --> ext_4
m_12 --> ext_43
m_12 --> ext_8
m_12 --> ext_31
m_12 --> ext_24
m_12 --> ext_10
m_12 --> ext_6
m_12 --> ext_25
@enduml
```

PlantUML sources: [light theme](LvcSemanticCaptureScanIntegrationTest_decomposition_light.puml) · [dark theme](LvcSemanticCaptureScanIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.semantic.LvcSemanticScanResult;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.inventoryBlockEntity;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.objectId;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.placementAt;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.singleLineSite;
import static me.arnavpmr.lvc.LvcSemanticTestSupport.*;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Map;
import java.util.Set;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.world.level.block.Blocks;
import me.arnavpmr.lvc.capture.LvcCaptureEngine;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.task.LvcSemanticRestoreEngine;
```

- Static helpers  -  `inventoryBlockEntity`, `objectId`, `placementAt`, and `singleLineSite` from `LvcIntegrationFixtures`, plus the wildcard import of `LvcSemanticTestSupport` for `validatedSingleSite`, `readOnlyCapturedChunk`, and `entityPayload`.
- `java.nio.file`, `java.util`  -  temporary repository directories and list/map/set assertions.
- `CompoundTag`, `Blocks`  -  block-entity NBT payloads and furnace block states in the inventory scenarios.
- `LvcCaptureEngine`, `LvcMinecraftWorldReader`  -  the capture/scan entry points and the block-state string helper.
- `me.arnavpmr.lvc.model`  -  chunk, chunk-coordinate, position, manifest, and placement value types.
- `LvcChunkStore`, `LvcSemanticRepository`  -  object-path existence checks and tracked-hash recomputation from stored objects.
- `LvcSemanticScanResult`, `LvcSemanticRestoreEngine`  -  the comparison result and the restore-option policy under test.

---

## 3. Class Declaration

```java
final class LvcSemanticCaptureScanIntegrationTest
{
```

A package-private final class with only static members and a private constructor: it is a plain `runAll`-style suite, not a JUnit test, so it needs no test framework or instance lifecycle.

---

## 4. Constructor

```java
private LvcSemanticCaptureScanIntegrationTest()
```

Empty private constructor that prevents instantiation of the static suite.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Runs the ten scenarios in declaration order by passing a display name and a method reference to `IntegrationTestSupport.run`. That helper prints `[PASS] <name>` on success and `[FAIL] <name>` plus a stack trace on failure, rethrowing the original `Exception` or wrapping a non-`Exception` `Throwable` in a `RuntimeException`. Because each case builds its own repository, a failure aborts the remaining cases but leaves no shared state behind.

---

## 6. `captureStoresGapsAsUntrackedPositions()`

```java
private static void captureStoresGapsAsUntrackedPositions() throws Exception
```

Creates a validated site from two `LvcManifest.Region`s of size `1×1×1` at `(0,0,0)` and `(2,0,0)`, so position `(1,0,0)` belongs to no region. A `FakeWorldReader` defaults to `minecraft:stone` but reports `minecraft:diamond_block` at the gap, then `LvcCaptureEngine.captureSite` captures at placement `(0,0,0)`. `readOnlyCapturedChunk` asserts the capture produced exactly one chunk and decodes it, after which the test verifies `trackedCount() == 2`, tracked flags `true`/`false`/`true` for positions 0/1/2, and a palette containing only `minecraft:stone`. The gap case guards against implementations that track an entire bounding box or that record untracked positions as air.

---

## 7. `captureChangesOnlyTheIntersectingStorageChunkHash()`

```java
private static void captureChangesOnlyTheIntersectingStorageChunkHash() throws Exception
```

Captures a single region `17×1×1` starting at the origin, which spans storage chunks `0,0,0` and `1,0,0`. The fake reader then changes position `(16,0,0)` to `minecraft:dirt` and the site is captured again. The assertions require two full hashes in the first result, identical key sets for full and tracked hashes, unchanged `0,0,0` hashes for both maps, and differing `1,0,0` hashes. Finally both `LvcChunkStore.objectPath` lookups must exist: the reused object for the untouched chunk and the new object for the changed chunk.

---

## 8. `captureAppliesLocalSiteOriginBeforeReadingWorld()`

```java
private static void captureAppliesLocalSiteOriginBeforeReadingWorld() throws Exception
```

Captures a `16×1×16` region with placement `(5,64,5)` and inspects `FakeWorldReader.requestedPositions`, which records every `blockStateAt` lookup. The test requires both the local site origin `(5,64,5)` and `(20,64,20)` to appear, showing the placement offset is added before reading and that a project-relative chunk starting at origin `(0,0,0)` can cross Minecraft chunk boundaries once offset.

---

## 9. `semanticScanHashesWithoutWritingObjects()`

```java
private static void semanticScanHashesWithoutWritingObjects() throws Exception
```

Commits a one-block site (`singleLineSite(1)`), then changes `(8,0,0)`, which is outside the tracked region. `scanSite` followed by `compare` against `committed.trackedHashes()` must be clean with one unchanged chunk. The test then changes the tracked block to `minecraft:dirt` and scans again: the comparison must report one changed and one dirty chunk, `fullHashes()` must be empty because scans skip full hashing, and `LvcChunkStore.objectPath` for the new tracked hash must not exist because scans never write objects.

---

## 10. `semanticScanDetectsBlockEntityInventoryChanges()`

```java
private static void semanticScanDetectsBlockEntityInventoryChanges() throws Exception
```

Builds a furnace site whose block entity is `inventoryBlockEntity("minecraft:stone", "Tracked Name")` and commits it. Four situations are checked. First, changing the inventory item to `minecraft:dirt` must produce one changed chunk, a different tracked hash, and at least one block-entity read. Second, changing only the custom name to `Renamed` must scan clean with unchanged tracked hashes, though the NBT is still read. Third, adding `CookTime`/`BurnTime` timer tags must also scan clean with unchanged hashes. Fourth, a full `captureSite` on the timer state must produce a different full hash (the payload is stored) while keeping the tracked hash equal to the committed one, again with block-entity reads counted.

---

## 11. `semanticScanIgnoresEntityOnlyChanges()`

```java
private static void semanticScanIgnoresEntityOnlyChanges() throws Exception
```

Commits a one-block site after placing an `LvcChunk.EntityRecord` for `minecraft:armor_stand` through `entityPayload` and `FakeWorldReader.setEntities`. Replacing it with an item frame and scanning must stay clean, keep the tracked hashes equal, and leave `entityReadCount()` at zero, proving `scanSite` never calls `entityRecordsInChunk`. A subsequent full capture must read entities (`entityReadCount() > 0`) and change the full hash while the tracked hash remains identical.

---

## 12. `semanticRestoreModesHandleBlockEntityOnlyChangesByOperation()`

```java
private static void semanticRestoreModesHandleBlockEntityOnlyChangesByOperation()
```

Pure policy assertions on `LvcSemanticRestoreEngine.Options`: `discard("head")` and `checkout("target")` must both return `true` from `restoreBlockEntityOnlyChanges()` because tracked hashes include container inventories, so that drift is real build content. `clear()` must report `targetMode() == LvcSemanticRestoreEngine.TargetMode.CLEAR` and `restoreStoredEntities() == false`, i.e. the clear operation pastes air and does not respawn stored entities.

---

## 13. `semanticScanComparesTrackedHashesNotObjectReferences()`

```java
private static void semanticScanComparesTrackedHashesNotObjectReferences()
```

Constructs an `LvcCaptureEngine.Result` directly from maps: a full hash for `0,0,0` that differs from any stored object, a tracked hash that matches the committed value, and an empty unknown set. `LvcSemanticScanResult.compare` must classify the chunk as unchanged and the result as clean, which documents that dirtiness is decided by tracked content and not by full-object identity. The unused `oldFullObject` value only exists to assert that the two full ids really differ.

---

## 14. `semanticScanPreflightCanIgnoreStaleStoredTrackedHashes()`

```java
private static void semanticScanPreflightCanIgnoreStaleStoredTrackedHashes() throws Exception
```

Commits a site, then builds `staleManifestSite` with `site.withHashRefs(committed.fullHashes(), Map.of("0,0,0", objectId("stale tracked hash")))`, so the stored tracked hash no longer matches the objects it points at. Scanning the unchanged world and comparing against `trackedHashesForComparison()` must report one changed chunk: the false dirty preflight the test is guarding against. Recomputing the hashes with `LvcSemanticRepository.computeTrackedHashesFromFullObjects(repoDir, staleManifestSite)` must reproduce `committed.trackedHashes()` and make the comparison clean.

---

## 15. `semanticScanReportsUnavailableChunksAsUnknown()`

```java
private static void semanticScanReportsUnavailableChunksAsUnknown() throws Exception
```

Commits a 17-block line so the site covers two storage chunks, then marks `(16,0,0)` unreadable with `FakeWorldReader.setUnavailable`, which makes `canReadAt` return `false` for that position. The scan's comparison must report one unknown chunk, one unchanged chunk, zero removed chunks, and a result that is not clean. This pins the distinction between "cannot read" and "content disappeared", which preflight relies on to avoid treating chunk-load failures as deletions.
