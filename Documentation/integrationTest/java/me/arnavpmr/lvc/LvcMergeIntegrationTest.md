# LvcMergeIntegrationTest

> **Software Detailed Documentation:** [LvcMergeIntegrationTest_SDD.md](./LvcMergeIntegrationTest_SDD.md)  
> **Source File:** [LvcMergeIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcMergeIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcMergeIntegrationTest (Constructor)](#lvcmergeintegrationtest-constructor)
- [runAll](#runall)
- [mergeBranchFastForwardsCurrentBranch](#mergebranchfastforwardscurrentbranch)
- [mergeBranchCreatesSemanticTwoParentMergeCommit](#mergebranchcreatessemantictwoparentmergecommit)
- [mergeBranchCancelsSemanticConflictsWithoutMovingHead](#mergebranchcancelssemanticconflictswithoutmovinghead)
- [mergeBranchConflictsWhenSameInventoryChangesDifferently](#mergebranchconflictswhensameinventorychangesdifferently)
- [mergeBranchConflictResolutionAcceptsBaseIncomingAndYours](#mergebranchconflictresolutionacceptsbaseincomingandyours)
- [See Also](#see-also)


## Usage

`LvcMergeIntegrationTest` exercises `LvcBranchMergeOps.mergeBranch` against real temporary semantic repositories: a fast-forward, a semantic two-parent merge, two conflict cancellations, and the three conflict resolutions. `LvcRepositoryIntegrationTest.runAll()` invokes it after the branch suite. Fixtures come from `LvcIntegrationFixtures` (`twoBlockSite`, `singleLineSite`, `inventoryBlockEntity`, `placementAt`, `player`) and `LvcRepositoryTestSupport` (`createTwoCommitRepo`, `commitSingleBlock`, `commitCurrent`, `readOnlyChunk`, `assertMergeRestoreJournal`), with `FakeWorldReader` supplying world content; JGit and `LvcGitTreeReader` are used only to inspect parents and tree contents.

---

## Decomposition Diagram

Function-level call decomposition for `LvcMergeIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcMergeIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcMergeIntegrationTest.java" <<FileLevel>> as file_LvcMergeIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcMergeIntegrationTest {
    component "LvcMergeIntegrationTest.java::<b>LvcMergeIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcMergeIntegrationTest.java::<b>mergeBranchCancelsSemanticConflictsWithoutMovingHead()</b>" <<FunctionLevel>> as m_2
    component "LvcMergeIntegrationTest.java::<b>mergeBranchConflictResolutionAcceptsBaseIncomingAndYours()</b>" <<FunctionLevel>> as m_3
    component "LvcMergeIntegrationTest.java::<b>mergeBranchConflictsWhenSameInventoryChangesDifferently()</b>" <<FunctionLevel>> as m_4
    component "LvcMergeIntegrationTest.java::<b>mergeBranchCreatesSemanticTwoParentMergeCommit()</b>" <<FunctionLevel>> as m_5
    component "LvcMergeIntegrationTest.java::<b>mergeBranchFastForwardsCurrentBranch()</b>" <<FunctionLevel>> as m_6
    component "LvcMergeIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "LvcIntPosition()" as ext_7
cloud "assertEquals()" as ext_11
cloud "assertMergeRestoreJournal()" as ext_30
cloud "assertTrue()" as ext_13
cloud "blockStateAtTrackedOrdinal()" as ext_20
cloud "checkoutBranchToWorkingTree()" as ext_9
cloud "commit()" as ext_15
cloud "commitCurrent()" as ext_8
cloud "commitSingleBlock()" as ext_38
cloud "contains()" as ext_14
cloud "createAndCheckoutBranch()" as ext_5
cloud "createTwoCommitRepo()" as ext_36
cloud "exists()" as ext_33
cloud "expectedResolvedConflictState()" as ext_24
cloud "hasUncommittedChanges()" as ext_18
cloud "headPointerName()" as ext_29
cloud "initProject()" as ext_1
cloud "inventoryBlockEntity()" as ext_26
cloud "localBranchTipCommitId()" as ext_17
cloud "mergeBranch()" as ext_10
cloud "objectPath()" as ext_34
cloud "objectRepositoryPath()" as ext_32
cloud "of()" as ext_22
cloud "path()" as ext_37
cloud "placementAt()" as ext_3
cloud "player()" as ext_4
cloud "read()" as ext_21
cloud "readCommitFile()" as ext_35
cloud "readManifest()" as ext_31
cloud "readOnlyChunk()" as ext_19
cloud "reason()" as ext_12
cloud "resolve()" as ext_23
cloud "resolveHead()" as ext_16
cloud "run()" as ext_39
cloud "setBlock()" as ext_6
cloud "setBlockEntity()" as ext_25
cloud "singleLineSite()" as ext_27
cloud "site()" as ext_28
cloud "twoBlockSite()" as ext_2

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
m_3 --> ext_22
m_3 --> ext_1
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
m_3 --> ext_23
m_3 --> ext_15
m_3 --> ext_19
m_3 --> ext_24
m_3 --> ext_20
m_3 --> ext_13
m_3 --> ext_18
m_4 --> ext_7
m_4 --> ext_25
m_4 --> ext_26
m_4 --> ext_1
m_4 --> ext_27
m_4 --> ext_3
m_4 --> ext_4
m_4 --> ext_5
m_4 --> ext_8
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
m_4 --> ext_21
m_5 --> ext_1
m_5 --> ext_2
m_5 --> ext_3
m_5 --> ext_4
m_5 --> ext_5
m_5 --> ext_6
m_5 --> ext_7
m_5 --> ext_8
m_5 --> ext_9
m_5 --> ext_28
m_5 --> ext_10
m_5 --> ext_11
m_5 --> ext_29
m_5 --> ext_30
m_5 --> ext_15
m_5 --> ext_31
m_5 --> ext_32
m_5 --> ext_13
m_5 --> ext_33
m_5 --> ext_34
m_5 --> ext_23
m_5 --> ext_35
m_5 --> ext_19
m_5 --> ext_20
m_6 --> ext_36
m_6 --> ext_5
m_6 --> ext_37
m_6 --> ext_38
m_6 --> ext_9
m_6 --> ext_10
m_6 --> ext_4
m_6 --> ext_11
m_6 --> ext_15
m_6 --> ext_29
m_6 --> ext_16
m_6 --> ext_30
m_6 --> ext_23
m_7 --> ext_39
@enduml
```

PlantUML sources: [light theme](LvcMergeIntegrationTest_decomposition_light.puml) · [dark theme](LvcMergeIntegrationTest_decomposition_dark.puml)

---

## LvcMergeIntegrationTest (Constructor)

### Signature
```java
private LvcMergeIntegrationTest()
```

### Description
Private no-op constructor that keeps this static suite non-instantiable.

### Parameters
None.

### Returns
`LvcMergeIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Registers and runs the five merge scenarios in source order through `IntegrationTestSupport.run`, which labels each case, prints `[PASS]`/`[FAIL]`, and rethrows the first failure. Each scenario creates its own repository, so no state is shared between them.

### Parameters
None.

### Returns
`void`

---

## mergeBranchFastForwardsCurrentBranch

### Signature
```java
private static void mergeBranchFastForwardsCurrentBranch() throws Exception
```

### Description
Creates `feature/ff`, adds a gold-block commit, returns to the default branch, and merges the feature branch. The result must be `FAST_FORWARD` with the feature commit as `commitId`; the default branch stays checked out and moves to the feature tip, the merge journal must record the restore phase with the source branch and previous head, and a `RevWalk` over `HEAD` must show exactly one parent, proving no merge commit was created.

### Parameters
None.

### Returns
`void`

---

## mergeBranchCreatesSemanticTwoParentMergeCommit

### Signature
```java
private static void mergeBranchCreatesSemanticTwoParentMergeCommit() throws Exception
```

### Description
Builds a two-block repository, changes the second block on `feature/semantic`, changes the first block on main, and merges. The result must be `MERGED` with `mergedChunks()` equal to `1`; the merge commit must have main and the feature tip as parents, the working-tree manifest must reference a newly written chunk object while the obsolete target object is pruned from disk, and the merged chunk must contain main's `minecraft:dirt` at ordinal `0` and the feature's `minecraft:gold_block` at ordinal `1`. `LvcGitTreeReader` confirms the pruned object survives in the target parent's tree but not in the merge commit.

### Parameters
None.

### Returns
`void`

---

## mergeBranchCancelsSemanticConflictsWithoutMovingHead

### Signature
```java
private static void mergeBranchCancelsSemanticConflictsWithoutMovingHead() throws Exception
```

### Description
Makes main and `feature/conflict` set the same tracked block to different states and asserts that `mergeBranch` throws `LvcMergeConflictException` with reason `BLOCK_PAYLOAD` and a message containing `conflict`. Afterwards `HEAD` must still be main's commit, the feature branch tip must be unchanged, the working tree must be clean and still checked out at main's content, and `LvcOperationJournal.read` must return `null` because no restore was started.

### Parameters
None.

### Returns
`void`

---

## mergeBranchConflictsWhenSameInventoryChangesDifferently

### Signature
```java
private static void mergeBranchConflictsWhenSameInventoryChangesDifferently() throws Exception
```

### Description
Puts a furnace inventory at the tracked position, changes it to `minecraft:gold_ingot` on `feature/inventory-conflict` and to `minecraft:diamond` on main, then merges. The merge must be rejected with `LvcMergeConflictException` of reason `BLOCK_PAYLOAD`, leaving `HEAD`, the source branch tip, the clean working tree, the checked-out furnace content, and the absent recovery journal exactly as in the block conflict case.

### Parameters
None.

### Returns
`void`

---

## mergeBranchConflictResolutionAcceptsBaseIncomingAndYours

### Signature
```java
private static void mergeBranchConflictResolutionAcceptsBaseIncomingAndYours() throws Exception
```

### Description
Repeats the conflicting merge once per `LvcBranchMergeConflictResolution` value (`BASE`, `INCOMING`, `YOURS`), passing the resolution to the four-argument `mergeBranch`. Every run must produce `MERGED` with the expected two parents, choose the requested side for the conflicting block (`minecraft:stone`, `minecraft:gold_block`, or `minecraft:dirt` from `expectedResolvedConflictState`), keep the non-conflicting incoming `minecraft:emerald_block` edit, and leave the working tree clean.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcMergeIntegrationTest_SDD.md](./LvcMergeIntegrationTest_SDD.md)
