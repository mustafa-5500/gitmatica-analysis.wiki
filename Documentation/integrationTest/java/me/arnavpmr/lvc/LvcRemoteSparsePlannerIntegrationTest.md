# LvcRemoteSparsePlannerIntegrationTest

> **Software Detailed Documentation:** [LvcRemoteSparsePlannerIntegrationTest_SDD.md](./LvcRemoteSparsePlannerIntegrationTest_SDD.md)  
> **Source File:** [LvcRemoteSparsePlannerIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcRemoteSparsePlannerIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcRemoteSparsePlannerIntegrationTest (Constructor)](#lvcremotesparseplannerintegrationtest-constructor)
- [runAll](#runall)
- [remoteServuxSparsePlannerTracksVerifierVisibleBlockEntityInventory](#remoteservuxsparseplannertracksverifiervisibleblockentityinventory)
- [remoteServuxSparsePlannerRequiresAuthoritativeInventoryAfterReconnect](#remoteservuxsparseplannerrequiresauthoritativeinventoryafterreconnect)
- [remoteCommandSparsePlannerBuildsBlockStateOnlySchematic](#remotecommandsparseplannerbuildsblockstateonlyschematic)
- [remoteCommandSparsePlannerSkipsUntrackedGaps](#remotecommandsparseplannerskipsuntrackedgaps)
- [remoteCommandSparsePlannerRejectsUnreadableBlocks](#remotecommandsparseplannerrejectsunreadableblocks)
- [See Also](#see-also)


## Usage

`LvcRemoteSparsePlannerIntegrationTest` exercises `LvcRemoteSparseTargetPlanner` as the include filter of `LvcSemanticSchematicBuilder`: it commits a target snapshot with `LvcSemanticRepository.initProject`, builds a sparse Litematica schematic from a live `FakeWorldReader`, and asserts which blocks the planner includes or skips for the `SERVUX` and `COMMANDS` world backends. Every case calls `bootstrapMinecraft()` first because Litematica block-state containers need bootstrapped registries. The suite is invoked from `LvcSemanticStorageIntegrationTest.runAll()`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRemoteSparsePlannerIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcRemoteSparsePlannerIntegrationTest (Constructor)

### Signature
```java
private LvcRemoteSparsePlannerIntegrationTest()
```

### Description
Private no-op constructor that keeps this static test suite non-instantiable.

### Parameters
None.

### Returns
`LvcRemoteSparsePlannerIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Registers and executes the five planner scenarios in source order through `IntegrationTestSupport.run`, which reports each case as `[PASS]`/`[FAIL]` and rethrows the first failure. `LvcSemanticStorageIntegrationTest.runAll()` calls it as part of the semantic storage layer checks.

### Parameters
None.

### Returns
`void`

---

## remoteServuxSparsePlannerTracksVerifierVisibleBlockEntityInventory

### Signature
```java
private static void remoteServuxSparsePlannerTracksVerifierVisibleBlockEntityInventory() throws Exception
```

### Description
Initializes a four-block furnace line whose target inventories differ in item, name, or presence, then plans a `SERVUX` sparse paste against a live world where three inventories changed and one only had non-inventory NBT drift. Only verifier-visible inventory differences may be included: the name/timer-only block becomes `STRUCTURE_VOID`, the three inventory diffs stay furnaces, and the planner counts four scanned blocks, three block-entity mismatches, and no ignored targets.

### Parameters
None.

### Returns
`void`

---

## remoteServuxSparsePlannerRequiresAuthoritativeInventoryAfterReconnect

### Signature
```java
private static void remoteServuxSparsePlannerRequiresAuthoritativeInventoryAfterReconnect() throws Exception
```

### Description
Builds a target container with an encoded empty inventory and passes it to two planners: one whose reader exposes the furnace block but no block-entity data, and one with a fresh authoritative diamond inventory. The missing post-reconnect inventory must be skipped because it cannot be distinguished from an empty target, while the authoritative inventory must be included and counted as one block-entity mismatch.

### Parameters
None.

### Returns
`void`

---

## remoteCommandSparsePlannerBuildsBlockStateOnlySchematic

### Signature
```java
private static void remoteCommandSparsePlannerBuildsBlockStateOnlySchematic() throws Exception
```

### Description
Initializes a three-block site containing a stored container inventory and a different block state, then plans a `COMMANDS` sparse paste over a live world with two block-state differences. The planner must skip block-entity-only targets, include the two block-state diffs as block mutations, record one ignored block-entity target, never read live block-entity NBT, and queue the furnace XP cleanup candidate for the extra furnace.

### Parameters
None.

### Returns
`void`

---

## remoteCommandSparsePlannerSkipsUntrackedGaps

### Signature
```java
private static void remoteCommandSparsePlannerSkipsUntrackedGaps() throws Exception
```

### Description
Uses two one-block regions separated by an untracked gap and a live world that differs only in the right region. The built schematic must skip the unchanged left region as `STRUCTURE_VOID`, include the changed right block, and report only `right` as an affected region.

### Parameters
None.

### Returns
`void`

---

## remoteCommandSparsePlannerRejectsUnreadableBlocks

### Signature
```java
private static void remoteCommandSparsePlannerRejectsUnreadableBlocks() throws Exception
```

### Description
Marks the tracked position unreadable in the live reader and asks a `COMMANDS` planner to include a target. The planner must throw an `IOException` whose message contains `cannot read tracked block` and must not count the aborted block as scanned.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcRemoteSparsePlannerIntegrationTest_SDD.md](./LvcRemoteSparsePlannerIntegrationTest_SDD.md)
