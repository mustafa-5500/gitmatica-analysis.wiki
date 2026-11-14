# LvcBranchIntegrationTest

> **Software Detailed Documentation:** [LvcBranchIntegrationTest_SDD.md](./LvcBranchIntegrationTest_SDD.md)  
> **Source File:** [LvcBranchIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcBranchIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcBranchIntegrationTest (Constructor)](#lvcbranchintegrationtest-constructor)
- [runAll](#runall)
- [commitHistoryRemainsScopedToBranchAfterCheckout](#commithistoryremainsscopedtobranchaftercheckout)
- [headCommitDetectionComparesResolvedGitCommits](#headcommitdetectioncomparesresolvedgitcommits)
- [headPointerNameShowsBranchOrDetachedCommit](#headpointernameshowsbranchordetachedcommit)
- [detachedHeadAtBranchTipCanReattachWithoutRestore](#detachedheadatbranchtipcanreattachwithoutrestore)
- [detachedOlderHeadCanReattachAfterCheckingOutBranchTip](#detachedolderheadcanreattachaftercheckingoutbranchtip)
- [createBranchShowsBranchStartAndLaterCommits](#createbranchshowsbranchstartandlatercommits)
- [createBranchRejectsDuplicateInvalidAndEmptyRepoInputs](#createbranchrejectsduplicateinvalidandemptyrepoinputs)
- [deleteBranchRemovesNonCurrentBranchAndRejectsProtectedInputs](#deletebranchremovesnoncurrentbranchandrejectsprotectedinputs)
- [renameBranchUpdatesRefsMetadataAndRejectsInvalidInputs](#renamebranchupdatesrefsmetadataandrejectsinvalidinputs)
- [See Also](#see-also)


## Usage

`LvcBranchIntegrationTest` is the branch-lifecycle suite for the semantic repository: it checks out commits, creates, deletes, and renames branches, and verifies how `HEAD`, branch refs, and branch-start metadata move together. `LvcRepositoryIntegrationTest.runAll()` invokes it after the project-repository suite. Every scenario builds a throwaway repository under `Files.createTempDirectory` with the `LvcRepositoryTestSupport` helpers `createTwoCommitRepo` and `commitSingleBlock`, drives the real refs through `LvcGitBranchOps`, and inspects history through `LvcGitHistoryOps`; JGit is opened directly only to read refs and config keys. Failures are raised through `IntegrationTestSupport` assertions, so the first broken expectation aborts the suite.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBranchIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcBranchIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcBranchIntegrationTest.java" <<FileLevel>> as file_LvcBranchIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcBranchIntegrationTest {
    component "LvcBranchIntegrationTest.java::<b>LvcBranchIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcBranchIntegrationTest.java::<b>commitHistoryRemainsScopedToBranchAfterCheckout()</b>" <<FunctionLevel>> as m_2
    component "LvcBranchIntegrationTest.java::<b>createBranchRejectsDuplicateInvalidAndEmptyRepoInputs()</b>" <<FunctionLevel>> as m_3
    component "LvcBranchIntegrationTest.java::<b>createBranchShowsBranchStartAndLaterCommits()</b>" <<FunctionLevel>> as m_4
    component "LvcBranchIntegrationTest.java::<b>deleteBranchRemovesNonCurrentBranchAndRejectsProtectedInputs()</b>" <<FunctionLevel>> as m_5
    component "LvcBranchIntegrationTest.java::<b>detachedHeadAtBranchTipCanReattachWithoutRestore()</b>" <<FunctionLevel>> as m_6
    component "LvcBranchIntegrationTest.java::<b>detachedOlderHeadCanReattachAfterCheckingOutBranchTip()</b>" <<FunctionLevel>> as m_7
    component "LvcBranchIntegrationTest.java::<b>headCommitDetectionComparesResolvedGitCommits()</b>" <<FunctionLevel>> as m_8
    component "LvcBranchIntegrationTest.java::<b>headPointerNameShowsBranchOrDetachedCommit()</b>" <<FunctionLevel>> as m_9
    component "LvcBranchIntegrationTest.java::<b>renameBranchUpdatesRefsMetadataAndRejectsInvalidInputs()</b>" <<FunctionLevel>> as m_10
    component "LvcBranchIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "LvcProject()" as ext_19
cloud "assertCreateBranchRejected()" as ext_10
cloud "assertDeleteBranchRejected()" as ext_23
cloud "assertEquals()" as ext_6
cloud "assertRenameBranchRejected()" as ext_28
cloud "assertTrue()" as ext_7
cloud "checkoutBranchToWorkingTree()" as ext_17
cloud "checkoutCommitToWorkingTree()" as ext_4
cloud "commit()" as ext_5
cloud "commitSingleBlock()" as ext_16
cloud "contains()" as ext_8
cloud "createAndCheckoutBranch()" as ext_9
cloud "createTwoCommitRepo()" as ext_1
cloud "deleteBranch()" as ext_21
cloud "headMatchesCommit()" as ext_25
cloud "headPointerName()" as ext_12
cloud "init()" as ext_11
cloud "isDetachedHead()" as ext_13
cloud "listCommits()" as ext_2
cloud "listLocalBranches()" as ext_20
cloud "localBranchTipCommitId()" as ext_27
cloud "of()" as ext_15
cloud "path()" as ext_3
cloud "reattachHeadToBranchIfAtTip()" as ext_24
cloud "renameBranch()" as ext_26
cloud "resolve()" as ext_22
cloud "resolveHead()" as ext_14
cloud "run()" as ext_29
cloud "summarize()" as ext_18

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_3 --> ext_1
m_3 --> ext_9
m_3 --> ext_3
m_3 --> ext_10
m_3 --> ext_11
m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_9
m_4 --> ext_6
m_4 --> ext_12
m_4 --> ext_7
m_4 --> ext_13
m_4 --> ext_5
m_4 --> ext_14
m_4 --> ext_15
m_4 --> ext_16
m_4 --> ext_17
m_4 --> ext_18
m_4 --> ext_19
m_4 --> ext_20
m_4 --> ext_8
m_5 --> ext_1
m_5 --> ext_9
m_5 --> ext_3
m_5 --> ext_16
m_5 --> ext_17
m_5 --> ext_21
m_5 --> ext_6
m_5 --> ext_7
m_5 --> ext_20
m_5 --> ext_8
m_5 --> ext_12
m_5 --> ext_2
m_5 --> ext_15
m_5 --> ext_5
m_5 --> ext_22
m_5 --> ext_23
m_6 --> ext_1
m_6 --> ext_4
m_6 --> ext_3
m_6 --> ext_5
m_6 --> ext_7
m_6 --> ext_13
m_6 --> ext_24
m_6 --> ext_6
m_6 --> ext_14
m_7 --> ext_1
m_7 --> ext_4
m_7 --> ext_3
m_7 --> ext_5
m_7 --> ext_7
m_7 --> ext_13
m_7 --> ext_24
m_7 --> ext_6
m_7 --> ext_14
m_8 --> ext_1
m_8 --> ext_7
m_8 --> ext_25
m_8 --> ext_3
m_8 --> ext_5
m_8 --> ext_4
m_9 --> ext_1
m_9 --> ext_6
m_9 --> ext_12
m_9 --> ext_3
m_9 --> ext_4
m_9 --> ext_5
m_10 --> ext_1
m_10 --> ext_9
m_10 --> ext_3
m_10 --> ext_16
m_10 --> ext_2
m_10 --> ext_26
m_10 --> ext_6
m_10 --> ext_12
m_10 --> ext_7
m_10 --> ext_20
m_10 --> ext_8
m_10 --> ext_5
m_10 --> ext_27
m_10 --> ext_22
m_10 --> ext_17
m_10 --> ext_28
m_11 --> ext_29
@enduml
```

PlantUML sources: [light theme](LvcBranchIntegrationTest_decomposition_light.puml) · [dark theme](LvcBranchIntegrationTest_decomposition_dark.puml)

---

## LvcBranchIntegrationTest (Constructor)

### Signature
```java
private LvcBranchIntegrationTest()
```

### Description
Private no-op constructor that keeps this static suite non-instantiable.

### Parameters
None.

### Returns
`LvcBranchIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Registers and executes the nine branch scenarios in source order through `IntegrationTestSupport.run`, which labels each case, prints `[PASS]`/`[FAIL]`, prints the stack trace of a failure, and rethrows it. Each case creates its own repository, so the cases share no state.

### Parameters
None.

### Returns
`void`

---

## commitHistoryRemainsScopedToBranchAfterCheckout

### Signature
```java
private static void commitHistoryRemainsScopedToBranchAfterCheckout() throws Exception
```

### Description
Creates a two-commit repository named `Branch Scoped History`, snapshots the ids from `LvcGitHistoryOps.listCommits`, and checks out the first commit with `LvcGitBranchOps.checkoutCommitToWorkingTree`. Listing commits again must return the identical id list, still including the branch tip, so a detached checkout does not shrink the branch-scoped history.

### Parameters
None.

### Returns
`void`

---

## headCommitDetectionComparesResolvedGitCommits

### Signature
```java
private static void headCommitDetectionComparesResolvedGitCommits() throws Exception
```

### Description
On the attached branch, `headMatchesCommit` must accept the newest commit's full id and reject the older commit's id. After checking out the older commit by id, `headMatchesCommit` must accept an eight-character short id for the detached `HEAD`, showing that abbreviated ids are resolved to Git commits before comparison.

### Parameters
None.

### Returns
`void`

---

## headPointerNameShowsBranchOrDetachedCommit

### Signature
```java
private static void headPointerNameShowsBranchOrDetachedCommit() throws Exception
```

### Description
Asserts that `headPointerName` returns `LvcGitBranchOps.DEFAULT_BRANCH` while `HEAD` is attached. After checking out the first commit by full id, it must instead return the first eight characters of that commit id, which is the detached `HEAD` label used by the UI.

### Parameters
None.

### Returns
`void`

---

## detachedHeadAtBranchTipCanReattachWithoutRestore

### Signature
```java
private static void detachedHeadAtBranchTipCanReattachWithoutRestore() throws Exception
```

### Description
Checks out the second commit by id, which detaches `HEAD`, then calls `reattachHeadToBranchIfAtTip` with the default branch. The call must return `true`, leave `HEAD` attached, and keep `LvcRepository.resolveHead` at the same commit; after checking out the older first commit, a second reattach call must return `false` and leave `HEAD` detached.

### Parameters
None.

### Returns
`void`

---

## detachedOlderHeadCanReattachAfterCheckingOutBranchTip

### Signature
```java
private static void detachedOlderHeadCanReattachAfterCheckingOutBranchTip() throws Exception
```

### Description
Checks out the older first commit, then checks out the branch tip by commit id and calls `reattachHeadToBranchIfAtTip`. Reattaching must succeed, attach `HEAD` to the default branch, and leave `resolveHead` at the selected tip commit.

### Parameters
None.

### Returns
`void`

---

## createBranchShowsBranchStartAndLaterCommits

### Signature
```java
private static void createBranchShowsBranchStartAndLaterCommits() throws Exception
```

### Description
Creates `feature/build` from the two-commit main branch and asserts the returned name, the attached `HEAD`, an unchanged `resolveHead`, and a branch history containing only the start commit. A gold-block commit on the branch must appear on top of that start commit; switching back to main must leave main's two-commit history untouched, `LvcProjectCatalog.summarize` must report `3` versions, and `listLocalBranches` must contain both branches.

### Parameters
None.

### Returns
`void`

---

## createBranchRejectsDuplicateInvalidAndEmptyRepoInputs

### Signature
```java
private static void createBranchRejectsDuplicateInvalidAndEmptyRepoInputs() throws Exception
```

### Description
Creates `feature/valid` and then requires `createAndCheckoutBranch` to fail with the listed message fragments for a duplicate (`feature/valid` and case-insensitive `FEATURE/VALID`), a blank name, `HEAD`, a `refs/` prefix, embedded whitespace, and `bad..branch`. A freshly `Git.init`-ed repository with no commits must reject its first branch with `Create the first version`.

### Parameters
None.

### Returns
`void`

---

## deleteBranchRemovesNonCurrentBranchAndRejectsProtectedInputs

### Signature
```java
private static void deleteBranchRemovesNonCurrentBranchAndRejectsProtectedInputs() throws Exception
```

### Description
Creates `feature/delete`, adds a feature commit, switches back to main, and deletes the branch. The returned name must match, the branch must vanish from `listLocalBranches`, `HEAD` must stay on main with its two commits, the `lvcBranchStart` config entry and the `refs/heads/feature/delete` ref must be gone, while the feature commit object is still resolvable until Git GC. Deleting the checked-out branch, a missing branch, and a blank name must be rejected with the listed messages.

### Parameters
None.

### Returns
`void`

---

## renameBranchUpdatesRefsMetadataAndRejectsInvalidInputs

### Signature
```java
private static void renameBranchUpdatesRefsMetadataAndRejectsInvalidInputs() throws Exception
```

### Description
Renames the checked-out `feature/old` to `feature/new` and asserts the returned name, the attached `HEAD`, the ref list, the preserved branch tip and history, the moved `lvcBranchStart` metadata, the `lvc.historyBranch` value `refs/heads/feature/new`, and the new ref. After switching to main, renaming the non-current branch to `feature/renamed` must keep `HEAD` on main while still moving the branch-start metadata; eight invalid rename inputs (duplicate target, missing source, blank name, `HEAD`, `refs/` prefix, whitespace, `bad..branch`, same name) must be rejected.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcBranchIntegrationTest_SDD.md](./LvcBranchIntegrationTest_SDD.md)
