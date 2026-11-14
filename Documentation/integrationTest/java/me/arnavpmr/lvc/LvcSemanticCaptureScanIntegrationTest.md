# LvcSemanticCaptureScanIntegrationTest

> **Software Detailed Documentation:** [LvcSemanticCaptureScanIntegrationTest_SDD.md](./LvcSemanticCaptureScanIntegrationTest_SDD.md)  
> **Source File:** [LvcSemanticCaptureScanIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticCaptureScanIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticCaptureScanIntegrationTest (Constructor)](#lvcsemanticcapturescanintegrationtest-constructor)
- [runAll](#runall)
- [captureStoresGapsAsUntrackedPositions](#capturestoresgapsasuntrackedpositions)
- [captureChangesOnlyTheIntersectingStorageChunkHash](#capturechangesonlytheintersectingstoragechunkhash)
- [captureAppliesLocalSiteOriginBeforeReadingWorld](#captureapplieslocalsiteoriginbeforereadingworld)
- [semanticScanHashesWithoutWritingObjects](#semanticscanhasheswithoutwritingobjects)
- [semanticScanDetectsBlockEntityInventoryChanges](#semanticscandetectsblockentityinventorychanges)
- [semanticScanIgnoresEntityOnlyChanges](#semanticscanignoresentityonlychanges)
- [semanticRestoreModesHandleBlockEntityOnlyChangesByOperation](#semanticrestoremodeshandleblockentityonlychangesbyoperation)
- [semanticScanComparesTrackedHashesNotObjectReferences](#semanticscancomparestrackedhashesnotobjectreferences)
- [semanticScanPreflightCanIgnoreStaleStoredTrackedHashes](#semanticscanpreflightcanignorestalestoredtrackedhashes)
- [semanticScanReportsUnavailableChunksAsUnknown](#semanticscanreportsunavailablechunksasunknown)
- [See Also](#see-also)


## Usage

`LvcSemanticCaptureScanIntegrationTest` exercises the semantic capture and scan pipeline that Gitmatica uses to decide whether a build is dirty: `LvcCaptureEngine.captureSite` writes chunk objects and returns full/tracked hashes, `LvcCaptureEngine.scanSite` recomputes only tracked hashes, and `LvcSemanticScanResult.compare` classifies the difference. Every case runs against a throwaway repository under `Files.createTempDirectory` and a `FakeWorldReader`, so no live world, task scheduler, or Minecraft client is needed. The suite is invoked by `LvcSemanticStorageIntegrationTest.runAll()`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticCaptureScanIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcSemanticCaptureScanIntegrationTest (Constructor)

### Signature
```java
private LvcSemanticCaptureScanIntegrationTest()
```

### Description
Private no-op constructor that keeps this static test suite non-instantiable.

### Parameters
None.

### Returns
`LvcSemanticCaptureScanIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Registers and executes the ten capture/scan scenarios in source order through `IntegrationTestSupport.run`, which labels each case, prints `[PASS]`/`[FAIL]`, and rethrows the first failure. The suite is called from `LvcSemanticStorageIntegrationTest.runAll()` as part of the semantic storage layer checks.

### Parameters
None.

### Returns
`void`

---

## captureStoresGapsAsUntrackedPositions

### Signature
```java
private static void captureStoresGapsAsUntrackedPositions() throws Exception
```

### Description
Captures a site whose two 1×1×1 regions leave `(1,0,0)` outside every region while the fake world reports `minecraft:diamond_block` there. The decoded chunk must track exactly the two region positions, leave the gap untracked (neither tracked air nor the real world block), and keep the gap block out of the palette.

### Parameters
None.

### Returns
`void`

---

## captureChangesOnlyTheIntersectingStorageChunkHash

### Signature
```java
private static void captureChangesOnlyTheIntersectingStorageChunkHash() throws Exception
```

### Description
Captures a 17-block line that spans two LVC storage chunks, changes only the block at `(16,0,0)`, and captures again. The `0,0,0` chunk's full and tracked hashes must be reused, the `1,0,0` chunk's must change, and the chunk objects for both captures must exist in `LvcChunkStore`.

### Parameters
None.

### Returns
`void`

---

## captureAppliesLocalSiteOriginBeforeReadingWorld

### Signature
```java
private static void captureAppliesLocalSiteOriginBeforeReadingWorld() throws Exception
```

### Description
Captures a 16×1×16 region with the site placement at `(5,64,5)` and inspects the fake reader's recorded requests. Reads must land at the local origin `(5,64,5)` and at `(20,64,20)`, proving the origin offset is applied before the world read so a project-relative LVC chunk can cross Minecraft chunk boundaries.

### Parameters
None.

### Returns
`void`

---

## semanticScanHashesWithoutWritingObjects

### Signature
```java
private static void semanticScanHashesWithoutWritingObjects() throws Exception
```

### Description
Commits a one-block site, changes a block outside the tracked region, and compares the scan with the committed tracked hashes; that comparison must be clean. Changing the tracked block must then report one changed/dirty chunk, produce no full hashes, and leave the newly hashed chunk object absent from the store.

### Parameters
None.

### Returns
`void`

---

## semanticScanDetectsBlockEntityInventoryChanges

### Signature
```java
private static void semanticScanDetectsBlockEntityInventoryChanges() throws Exception
```

### Description
Commits a furnace whose block-entity inventory holds `minecraft:stone`, then changes the inventory item, only the custom name, and only the `CookTime`/`BurnTime` timer tags. Inventory changes must dirty the tracked hash, while name- and timer-only changes must stay clean even though a full capture stores a different full hash for them.

### Parameters
None.

### Returns
`void`

---

## semanticScanIgnoresEntityOnlyChanges

### Signature
```java
private static void semanticScanIgnoresEntityOnlyChanges() throws Exception
```

### Description
Commits a chunk containing an armor-stand entity record and replaces it with an item frame. A scan must stay clean without reading entity NBT (`entityReadCount` stays zero), while a full capture must store a different full hash and still leave the tracked hash unchanged.

### Parameters
None.

### Returns
`void`

---

## semanticRestoreModesHandleBlockEntityOnlyChangesByOperation

### Signature
```java
private static void semanticRestoreModesHandleBlockEntityOnlyChangesByOperation()
```

### Description
Asserts the restore options' block-entity policy without touching a repository. `LvcSemanticRestoreEngine.Options.discard("head")` and `.checkout("target")` must both restore block-entity-only drift because tracked hashes include inventories, while `.clear()` must target `CLEAR` and must not respawn stored entities.

### Parameters
None.

### Returns
`void`

---

## semanticScanComparesTrackedHashesNotObjectReferences

### Signature
```java
private static void semanticScanComparesTrackedHashesNotObjectReferences()
```

### Description
Builds an `LvcCaptureEngine.Result` whose full hash differs from the stored one but whose tracked hash matches it. The comparison must be clean with one unchanged chunk, showing that preflight dirtiness is driven by tracked content rather than full-object ids.

### Parameters
None.

### Returns
`void`

---

## semanticScanPreflightCanIgnoreStaleStoredTrackedHashes

### Signature
```java
private static void semanticScanPreflightCanIgnoreStaleStoredTrackedHashes() throws Exception
```

### Description
Rewrites the committed site with a stale tracked hash while keeping the full hashes, then scans an unchanged world. Comparing against the stale value yields a false dirty chunk, whereas tracked hashes recomputed by `LvcSemanticRepository.computeTrackedHashesFromFullObjects` match the committed hashes and keep the preflight clean.

### Parameters
None.

### Returns
`void`

---

## semanticScanReportsUnavailableChunksAsUnknown

### Signature
```java
private static void semanticScanReportsUnavailableChunksAsUnknown() throws Exception
```

### Description
Commits a 17-block line spanning two chunks and marks the position in the second chunk unreadable. The comparison must classify that chunk as unknown, keep the readable chunk unchanged, report no removed chunks, and mark the result not clean.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcSemanticCaptureScanIntegrationTest_SDD.md](./LvcSemanticCaptureScanIntegrationTest_SDD.md)
