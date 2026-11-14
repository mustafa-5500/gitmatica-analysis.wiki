# LvcSemanticSchematicIntegrationTest

> **Software Detailed Documentation:** [LvcSemanticSchematicIntegrationTest_SDD.md](./LvcSemanticSchematicIntegrationTest_SDD.md)  
> **Source File:** [LvcSemanticSchematicIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticSchematicIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticSchematicIntegrationTest (Constructor)](#lvcsemanticschematicintegrationtest-constructor)
- [runAll](#runall)
- [semanticAirSchematicPreservesCommitRegions](#semanticairschematicpreservescommitregions)
- [semanticWorkingTreeSchematicLoadsFullHashes](#semanticworkingtreeschematicloadsfullhashes)
- [semanticSparseSchematicUsesStructureVoidForSkippedBlocks](#semanticsparseschematicusesstructurevoidforskippedblocks)
- [semanticWorkingTreeSchematicLoadsBlockEntityNbt](#semanticworkingtreeschematicloadsblockentitynbt)
- [semanticWorkingTreeSchematicPromotesContainerComponents](#semanticworkingtreeschematicpromotescontainercomponents)
- [semanticCommitExportUsesSelectedCommit](#semanticcommitexportusesselectedcommit)
- [See Also](#see-also)


## Usage

`LvcSemanticSchematicIntegrationTest` verifies that LVC versions can be turned into Litematica schematics: working-tree builds, air (clear) builds, sparse builds that skip blocks, block-entity NBT restoration, container-component promotion, and deterministic `.litematic` export. `LvcSemanticStorageIntegrationTest.runAll()` invokes it after the overlay-cache suite. Every case starts with `bootstrapMinecraft()` because it touches `Blocks` and NBT classes, creates a temporary semantic repository from `LvcIntegrationFixtures` sites and `FakeWorldReader` content, and asserts against `fi.dy.masa.litematica.schematic.LitematicaSchematic` containers through `IntegrationTestSupport`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticSchematicIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcSemanticSchematicIntegrationTest (Constructor)

### Signature
```java
private LvcSemanticSchematicIntegrationTest()
```

### Description
Private no-op constructor that keeps this static suite non-instantiable.

### Parameters
None.

### Returns
`LvcSemanticSchematicIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Registers and runs the six schematic scenarios through `IntegrationTestSupport.run`, which prints `[PASS]`/`[FAIL]` and rethrows the first failure. The registration order starts with the working-tree case, then air, sparse, block-entity NBT, container components, and commit export.

### Parameters
None.

### Returns
`void`

---

## semanticAirSchematicPreservesCommitRegions

### Signature
```java
private static void semanticAirSchematicPreservesCommitRegions() throws Exception
```

### Description
Builds an air schematic from a single two-block region placed at `(4,5,6)` and asserts that one sub-region named `Line` survives with its local offset `[0,0,0]` and that both blocks are `Blocks.AIR`. The case checks the clear-overlay shape: commit regions are preserved as empty air rather than being dropped.

### Parameters
None.

### Returns
`void`

---

## semanticWorkingTreeSchematicLoadsFullHashes

### Signature
```java
private static void semanticWorkingTreeSchematicLoadsFullHashes() throws Exception
```

### Description
Commits a two-block site where the second block is `minecraft:dirt` and builds the schematic from the repository working tree. The `Line` container must exist at offset `[0,0,0]`, with `Blocks.STONE` at `(0,0,0)` and `Blocks.DIRT` at `(1,0,0)`, proving the builder reads the manifest's full-hash objects.

### Parameters
None.

### Returns
`void`

---

## semanticSparseSchematicUsesStructureVoidForSkippedBlocks

### Signature
```java
private static void semanticSparseSchematicUsesStructureVoidForSkippedBlocks() throws Exception
```

### Description
Starts a chunk-by-chunk build with `beginSchematicBuild`, passing `LvcChunkStore.readObject` as the object reader, a `null` loot-preview world, and a predicate that includes only blocks whose projected X is `1`. After draining the session with `processNextChunk`, the skipped block must become `Blocks.STRUCTURE_VOID`, the included block must keep `Blocks.DIRT`, and the session counters must report `includedBlocks() == 1` and `structureVoidBlocks() == 1`.

### Parameters
None.

### Returns
`void`

---

## semanticWorkingTreeSchematicLoadsBlockEntityNbt

### Signature
```java
private static void semanticWorkingTreeSchematicLoadsBlockEntityNbt() throws Exception
```

### Description
Stores a chest block entity with `id`, `custom_name` `LVC Test Chest`, and absolute coordinates `x=123`, `y=64`, `z=-9`, then builds the working-tree schematic and reads `getBlockEntityMapForRegion("Line")`. The restored NBT must keep the id and custom name but report local coordinates `0,0,0`, showing that stored block-entity positions are rebased to region-local space.

### Parameters
None.

### Returns
`void`

---

## semanticWorkingTreeSchematicPromotesContainerComponents

### Signature
```java
private static void semanticWorkingTreeSchematicPromotesContainerComponents() throws Exception
```

### Description
Stores a chest whose NBT contains a `components` compound with a `minecraft:container` list holding slot `4` and a `minecraft:purple_shulker_box` item of count `5`, then builds the schematic. The restored block entity must contain a one-entry `Items` list with byte `Slot` `4`, item id `minecraft:purple_shulker_box`, and `count` `5`, proving component-form containers are rewritten into the Litematica-readable `Items` layout.

### Parameters
None.

### Returns
`void`

---

## semanticCommitExportUsesSelectedCommit

### Signature
```java
private static void semanticCommitExportUsesSelectedCommit() throws Exception
```

### Description
Commits an initial two-block version and a later version that changes the second block to dirt. `buildSemanticCommitSchematic` must render the initial commit with stone and the updated commit with dirt; `exportCommitToLitematic` must produce `ExportProject-<shortId>.litematic`, overwrite the same deterministic path on a repeated export, and leave the project's Git status clean because the output directory is outside the repository.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcSemanticSchematicIntegrationTest_SDD.md](./LvcSemanticSchematicIntegrationTest_SDD.md)
