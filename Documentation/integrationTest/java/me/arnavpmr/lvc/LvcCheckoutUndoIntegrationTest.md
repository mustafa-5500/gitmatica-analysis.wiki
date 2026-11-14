# LvcCheckoutUndoIntegrationTest

> **Software Detailed Documentation:** [LvcCheckoutUndoIntegrationTest_SDD.md](./LvcCheckoutUndoIntegrationTest_SDD.md)  
> **Source File:** [LvcCheckoutUndoIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcCheckoutUndoIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcCheckoutUndoIntegrationTest (Constructor)](#lvccheckoutundointegrationtest-constructor)
- [runAll](#runall)
- [checkoutUpdatesSemanticWorkingTreeWhilePreservingVisibleHistory](#checkoutupdatessemanticworkingtreewhilepreservingvisiblehistory)
- [sameTipBranchCheckoutPreservesDirtyTrackedFiles](#sametipbranchcheckoutpreservesdirtytrackedfiles)
- [commitAfterCheckoutIsRejectedWhileHeadIsDetached](#commitaftercheckoutisrejectedwhileheadisdetached)
- [resetWorkingTreeToHeadDiscardsTrackedDirtyChanges](#resetworkingtreetoheaddiscardstrackeddirtychanges)
- [undoLatestCommitKeepChangesPreservesDirtyWorkingTree](#undolatestcommitkeepchangespreservesdirtyworkingtree)
- [saveVersionAfterKeepChangesUndoRecommitsDirtyWorkingTree](#saveversionafterkeepchangesundorecommitsdirtyworkingtree)
- [undoLatestCommitDeleteChangesHardResetsToParent](#undolatestcommitdeletechangeshardresetstoparent)
- [checkoutBranchAndResetToCommitMovesBranchTip](#checkoutbranchandresettocommitmovesbranchtip)
- [checkoutCanContinueAfterResettingDirtyWorkingTree](#checkoutcancontinueafterresettingdirtyworkingtree)
- [See Also](#see-also)


## Usage

`LvcCheckoutUndoIntegrationTest` covers semantic working-tree checkout and undo: switching to a commit or branch must rebuild `lvc.json` while keeping branch history visible, dirty tracked files must survive a same-tip branch switch, commits must be refused while `HEAD` is detached, resetting must clean tracked edits but leave untracked files, and the two undo modes must differ in whether they keep or hard-reset the deleted commit's content. Cases use temporary repositories created by the `LvcRepositoryTestSupport` helpers `createTwoCommitRepo`, `createInitialCommit`, and `commitSingleBlock`, plus `FakeWorldReader`. `LvcRepositoryIntegrationTest.runAll()` invokes the suite.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCheckoutUndoIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcCheckoutUndoIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcCheckoutUndoIntegrationTest.java" <<FileLevel>> as file_LvcCheckoutUndoIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCheckoutUndoIntegrationTest {
    component "LvcCheckoutUndoIntegrationTest.java::<b>LvcCheckoutUndoIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcCheckoutUndoIntegrationTest.java::<b>checkoutBranchAndResetToCommitMovesBranchTip()</b>" <<FunctionLevel>> as m_2
    component "LvcCheckoutUndoIntegrationTest.java::<b>checkoutCanContinueAfterResettingDirtyWorkingTree()</b>" <<FunctionLevel>> as m_3
    component "LvcCheckoutUndoIntegrationTest.java::<b>checkoutUpdatesSemanticWorkingTreeWhilePreservingVisibleHistory()</b>" <<FunctionLevel>> as m_4
    component "LvcCheckoutUndoIntegrationTest.java::<b>commitAfterCheckoutIsRejectedWhileHeadIsDetached()</b>" <<FunctionLevel>> as m_5
    component "LvcCheckoutUndoIntegrationTest.java::<b>resetWorkingTreeToHeadDiscardsTrackedDirtyChanges()</b>" <<FunctionLevel>> as m_6
    component "LvcCheckoutUndoIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_7
    component "LvcCheckoutUndoIntegrationTest.java::<b>sameTipBranchCheckoutPreservesDirtyTrackedFiles()</b>" <<FunctionLevel>> as m_8
    component "LvcCheckoutUndoIntegrationTest.java::<b>saveVersionAfterKeepChangesUndoRecommitsDirtyWorkingTree()</b>" <<FunctionLevel>> as m_9
    component "LvcCheckoutUndoIntegrationTest.java::<b>undoLatestCommitDeleteChangesHardResetsToParent()</b>" <<FunctionLevel>> as m_10
    component "LvcCheckoutUndoIntegrationTest.java::<b>undoLatestCommitKeepChangesPreservesDirtyWorkingTree()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "LvcIntPosition()" as ext_22
cloud "assertBranchTipRejected()" as ext_33
cloud "assertEquals()" as ext_5
cloud "assertNotNull()" as ext_35
cloud "assertTrue()" as ext_11
cloud "checkoutBranchAndResetToCommit()" as ext_8
cloud "checkoutBranchToWorkingTree()" as ext_32
cloud "checkoutCommitToWorkingTree()" as ext_16
cloud "commit()" as ext_6
cloud "commitSingleBlock()" as ext_4
cloud "commitSite()" as ext_23
cloud "contains()" as ext_26
cloud "createAndCheckoutBranch()" as ext_2
cloud "createInitialCommit()" as ext_28
cloud "createTwoCommitRepo()" as ext_1
cloud "exists()" as ext_30
cloud "hasUncommittedChanges()" as ext_12
cloud "headPointerName()" as ext_9
cloud "id()" as ext_20
cloud "listCommits()" as ext_19
cloud "localBranchTipCommitId()" as ext_7
cloud "of()" as ext_27
cloud "path()" as ext_3
cloud "placementAt()" as ext_24
cloud "player()" as ext_25
cloud "readManifest()" as ext_18
cloud "readString()" as ext_29
cloud "resetWorkingTreeToHead()" as ext_15
cloud "resolve()" as ext_14
cloud "resolveHead()" as ext_10
cloud "run()" as ext_31
cloud "setBlock()" as ext_21
cloud "site()" as ext_17
cloud "undoLatestCommitDeleteChanges()" as ext_36
cloud "undoLatestCommitKeepChanges()" as ext_34
cloud "writeString()" as ext_13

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
m_3 --> ext_1
m_3 --> ext_13
m_3 --> ext_3
m_3 --> ext_14
m_3 --> ext_11
m_3 --> ext_12
m_3 --> ext_15
m_3 --> ext_16
m_3 --> ext_6
m_3 --> ext_5
m_3 --> ext_10
m_3 --> ext_17
m_3 --> ext_18
m_4 --> ext_1
m_4 --> ext_19
m_4 --> ext_3
m_4 --> ext_16
m_4 --> ext_6
m_4 --> ext_5
m_4 --> ext_17
m_4 --> ext_18
m_4 --> ext_10
m_4 --> ext_11
m_4 --> ext_20
m_5 --> ext_1
m_5 --> ext_16
m_5 --> ext_3
m_5 --> ext_6
m_5 --> ext_21
m_5 --> ext_22
m_5 --> ext_23
m_5 --> ext_24
m_5 --> ext_25
m_5 --> ext_11
m_5 --> ext_26
m_5 --> ext_14
m_5 --> ext_5
m_5 --> ext_19
m_5 --> ext_27
m_6 --> ext_28
m_6 --> ext_14
m_6 --> ext_29
m_6 --> ext_13
m_6 --> ext_11
m_6 --> ext_12
m_6 --> ext_15
m_6 --> ext_5
m_6 --> ext_6
m_6 --> ext_10
m_6 --> ext_30
m_7 --> ext_31
m_8 --> ext_1
m_8 --> ext_2
m_8 --> ext_3
m_8 --> ext_14
m_8 --> ext_32
m_8 --> ext_13
m_8 --> ext_11
m_8 --> ext_12
m_8 --> ext_5
m_8 --> ext_6
m_8 --> ext_7
m_8 --> ext_9
m_8 --> ext_29
m_8 --> ext_26
m_8 --> ext_33
m_9 --> ext_1
m_9 --> ext_34
m_9 --> ext_3
m_9 --> ext_5
m_9 --> ext_6
m_9 --> ext_10
m_9 --> ext_11
m_9 --> ext_12
m_9 --> ext_23
m_9 --> ext_18
m_9 --> ext_24
m_9 --> ext_25
m_9 --> ext_35
m_9 --> ext_17
m_10 --> ext_1
m_10 --> ext_3
m_10 --> ext_14
m_10 --> ext_29
m_10 --> ext_13
m_10 --> ext_11
m_10 --> ext_12
m_10 --> ext_36
m_10 --> ext_5
m_10 --> ext_6
m_10 --> ext_10
m_10 --> ext_17
m_10 --> ext_18
m_11 --> ext_1
m_11 --> ext_3
m_11 --> ext_14
m_11 --> ext_29
m_11 --> ext_13
m_11 --> ext_11
m_11 --> ext_12
m_11 --> ext_34
m_11 --> ext_5
m_11 --> ext_6
m_11 --> ext_10
m_11 --> ext_17
m_11 --> ext_18
@enduml
```

PlantUML sources: [light theme](LvcCheckoutUndoIntegrationTest_decomposition_light.puml) · [dark theme](LvcCheckoutUndoIntegrationTest_decomposition_dark.puml)

---

## LvcCheckoutUndoIntegrationTest (Constructor)

### Signature
```java
private LvcCheckoutUndoIntegrationTest()
```

### Description
Private no-op constructor that keeps this static test suite non-instantiable.

### Parameters
None.

### Returns
`LvcCheckoutUndoIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Registers and executes the nine checkout/undo scenarios in source order through `IntegrationTestSupport.run`, which labels each case and rethrows the first failure. `LvcRepositoryIntegrationTest.runAll()` calls it after the project, branch, and merge suites.

### Parameters
None.

### Returns
`void`

---

## checkoutUpdatesSemanticWorkingTreeWhilePreservingVisibleHistory

### Signature
```java
private static void checkoutUpdatesSemanticWorkingTreeWhilePreservingVisibleHistory() throws Exception
```

### Description
Captures the two-commit repository's history, checks out the first commit with `LvcGitBranchOps.checkoutCommitToWorkingTree`, and asserts that the working-tree `lvc.json` matches the first commit's manifest and that `HEAD` points at the first commit. `LvcGitHistoryOps.listCommits` must return the same ids in the same order as before and still include both the checked-out and the newer branch commit.

### Parameters
None.

### Returns
`void`

---

## sameTipBranchCheckoutPreservesDirtyTrackedFiles

### Signature
```java
private static void sameTipBranchCheckoutPreservesDirtyTrackedFiles() throws Exception
```

### Description
Creates `feature/same-tip` at the second commit, switches back to the default branch, and dirties `lvc.json`. After `checkoutBranchToWorkingTree` returns to the feature branch, `HEAD` must be attached to it, the dirty content must still be present, and `hasUncommittedChanges` must still be true because both branches share the same tip, so there is nothing to overwrite. A missing branch is then checked to be rejected with `Branch does not exist`.

### Parameters
None.

### Returns
`void`

---

## commitAfterCheckoutIsRejectedWhileHeadIsDetached

### Signature
```java
private static void commitAfterCheckoutIsRejectedWhileHeadIsDetached() throws Exception
```

### Description
Checks out the first commit, changes a world block, and calls `LvcSemanticRepository.commitSite`. The commit must fail with an `IOException` containing `HEAD is detached`, `HEAD` must remain on the first commit, and branch history must stay exactly `[second, first]` with no commit created on a detached head.

### Parameters
None.

### Returns
`void`

---

## resetWorkingTreeToHeadDiscardsTrackedDirtyChanges

### Signature
```java
private static void resetWorkingTreeToHeadDiscardsTrackedDirtyChanges() throws Exception
```

### Description
Dirties `lvc.json` and creates an untracked `local-notes.txt`, then calls `LvcGitBranchOps.resetWorkingTreeToHead`. The working tree must become clean, `HEAD` must stay on the same commit, the manifest must be restored to its committed content, and the untracked file must still exist because resetting `HEAD` does not run a clean.

### Parameters
None.

### Returns
`void`

---

## undoLatestCommitKeepChangesPreservesDirtyWorkingTree

### Signature
```java
private static void undoLatestCommitKeepChangesPreservesDirtyWorkingTree() throws Exception
```

### Description
Dirties the manifest with a trailing whitespace edit and calls `LvcGitUndoOps.undoLatestCommitKeepChanges`. The result must identify the deleted commit and its parent, `HEAD` must move to the parent, the working tree must remain dirty, and the kept manifest must still carry the deleted commit's content.

### Parameters
None.

### Returns
`void`

---

## saveVersionAfterKeepChangesUndoRecommitsDirtyWorkingTree

### Signature
```java
private static void saveVersionAfterKeepChangesUndoRecommitsDirtyWorkingTree() throws Exception
```

### Description
Performs a keep-changes undo, which moves `HEAD` to the first commit and leaves the semantic files dirty, then commits the working tree through `LvcSemanticRepository.commitSite`. The new commit must be created on top of the first commit as its only parent, become `HEAD`, preserve the kept full hashes, and clean the working tree.

### Parameters
None.

### Returns
`void`

---

## undoLatestCommitDeleteChangesHardResetsToParent

### Signature
```java
private static void undoLatestCommitDeleteChangesHardResetsToParent() throws Exception
```

### Description
Dirties the manifest and calls `LvcGitUndoOps.undoLatestCommitDeleteChanges`. The result must identify the deleted commit and its parent, `HEAD` must move to the parent, the working tree must be clean, and the manifest must be restored to the parent's content, showing that this mode discards the deleted commit's changes.

### Parameters
None.

### Returns
`void`

---

## checkoutBranchAndResetToCommitMovesBranchTip

### Signature
```java
private static void checkoutBranchAndResetToCommitMovesBranchTip() throws Exception
```

### Description
Creates `feature/reset` and adds a feature commit on it, then calls `LvcGitBranchOps.checkoutBranchAndResetToCommit` with the second commit. The branch must be checked out, `HEAD` and the branch tip must both move to the rollback commit, and the working tree must end clean.

### Parameters
None.

### Returns
`void`

---

## checkoutCanContinueAfterResettingDirtyWorkingTree

### Signature
```java
private static void checkoutCanContinueAfterResettingDirtyWorkingTree() throws Exception
```

### Description
Dirties the manifest, resets the working tree to `HEAD`, and then checks out the first commit. The reset must clear the blocking changes so checkout succeeds, `HEAD` must move to the first commit, and the working-tree manifest must match that commit.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcCheckoutUndoIntegrationTest_SDD.md](./LvcCheckoutUndoIntegrationTest_SDD.md)
