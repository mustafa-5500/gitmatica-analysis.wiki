# LvcBranchIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcBranchIntegrationTest.md](./LvcBranchIntegrationTest.md)  
> **Source File:** [LvcBranchIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcBranchIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `commitHistoryRemainsScopedToBranchAfterCheckout()`](#6-commithistoryremainsscopedtobranchaftercheckout)
- [7. `headCommitDetectionComparesResolvedGitCommits()`](#7-headcommitdetectioncomparesresolvedgitcommits)
- [8. `headPointerNameShowsBranchOrDetachedCommit()`](#8-headpointernameshowsbranchordetachedcommit)
- [9. `detachedHeadAtBranchTipCanReattachWithoutRestore()`](#9-detachedheadatbranchtipcanreattachwithoutrestore)
- [10. `detachedOlderHeadCanReattachAfterCheckingOutBranchTip()`](#10-detachedolderheadcanreattachaftercheckingoutbranchtip)
- [11. `createBranchShowsBranchStartAndLaterCommits()`](#11-createbranchshowsbranchstartandlatercommits)
- [12. `createBranchRejectsDuplicateInvalidAndEmptyRepoInputs()`](#12-createbranchrejectsduplicateinvalidandemptyrepoinputs)
- [13. `deleteBranchRemovesNonCurrentBranchAndRejectsProtectedInputs()`](#13-deletebranchremovesnoncurrentbranchandrejectsprotectedinputs)
- [14. `renameBranchUpdatesRefsMetadataAndRejectsInvalidInputs()`](#14-renamebranchupdatesrefsmetadataandrejectsinvalidinputs)


## Usage

The suite runs from `LvcRepositoryIntegrationTest.runAll()`, after `LvcProjectRepositoryIntegrationTest.runAll()` and before the merge suite. Each scenario builds a real semantic repository in a `Files.createTempDirectory` directory through `LvcRepositoryTestSupport`, exercises `LvcGitBranchOps` against the actual Git refs, and inspects the result through `LvcGitHistoryOps`, `LvcRepository.resolveHead`, and JGit. Everything is synchronous and runs on the integration-test thread; there is no Minecraft tick, task scheduler, or background JGit work involved, and the temporary repositories are left on disk for inspection.

---

## 1. Overview

`LvcBranchIntegrationTest` fixes the user-visible semantics of branches in an LVC repository. A branch is an ordinary Git ref, but Gitmatica adds two things on top of it: history listings are scoped to the focused branch rather than to a detached `HEAD`, and per-branch start metadata (`lvcBranchStart`) plus the `lvc.historyBranch` config value record where a branch began and which branch the history view follows. The suite asserts that creating, deleting, and renaming branches keeps the refs, the config metadata, `HEAD`, and the working tree consistent, and that invalid branch names are rejected with actionable messages.

The suite also documents the detached-`HEAD` contract. Checking out a commit detaches `HEAD`; `headMatchesCommit` must resolve short and full ids to the same commit; `headPointerName` must fall back to the eight-character commit id; and `reattachHeadToBranchIfAtTip` may only reattach when the detached commit is exactly the branch tip, so previewing an older version can never silently move a branch. A quick-return path exists for reattaching after the user checks the tip back out.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBranchIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.git.LvcGitHistoryOps;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import me.arnavpmr.lvc.git.LvcCommitInfo;
import me.arnavpmr.lvc.project.LvcProjectCatalog;
import me.arnavpmr.lvc.project.LvcProjectSummary;
import me.arnavpmr.lvc.project.LvcProject;
import static me.arnavpmr.lvc.LvcRepositoryTestSupport.*;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.Repository;
import me.arnavpmr.lvc.storage.LvcRepository;
```

- `LvcSemanticRepository`  -  the commit-result type used by the repository fixtures.
- `LvcGitHistoryOps`, `LvcGitBranchOps`, `LvcCommitInfo`  -  the history and branch operations under test, plus the commit-summary type that `listCommits` maps to ids.
- `LvcProjectCatalog`, `LvcProjectSummary`, `LvcProject`  -  the version-count assertion that spans all local branches.
- Static wildcard import of `LvcRepositoryTestSupport`  -  `createTwoCommitRepo`, `commitSingleBlock`, the three branch-rejection helpers, and the `SemanticRepo` record.
- `Files`, `Path`  -  temporary repositories and the empty-repository fixture.
- `List`  -  history and branch-list comparisons.
- JGit (`Git`, `Constants`, `Repository`)  -  direct ref and config inspection inside `try`-with-resources blocks.
- `LvcRepository`  -  the `resolveHead` assertions.

---

## 3. Class Declaration

```java
final class LvcBranchIntegrationTest
{
```

A package-private final class with only static members and a private constructor: it is a `runAll`-style suite driven by `IntegrationTestSupport.run`, not a JUnit test class.

---

## 4. Constructor

```java
private LvcBranchIntegrationTest()
```

Empty private constructor that prevents instantiation of the static suite.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Runs the nine branch scenarios in declaration order through `IntegrationTestSupport.run`, which labels each case with a human-readable title and prints `[PASS]` or `[FAIL]`, printing the stack trace and rethrowing the first failure. Every scenario creates its own repository with `createTwoCommitRepo`, so no mutable state is shared and execution order only affects console output. The method propagates any exception, so a failing case aborts the remaining branch scenarios.

---

## 6. `commitHistoryRemainsScopedToBranchAfterCheckout()`

```java
private static void commitHistoryRemainsScopedToBranchAfterCheckout() throws Exception
```

Snapshots the id list from `LvcGitHistoryOps.listCommits` for the two-commit repository, then checks out the first commit by full name with `LvcGitBranchOps.checkoutCommitToWorkingTree`, which detaches `HEAD`. The second `listCommits` call must return exactly the same ids in the same order, and the assertion explicitly requires the branch-tip id to remain visible. The case proves that commit listing follows the focused branch instead of the detached `HEAD`, so previewing an old version does not hide newer versions.

---

## 7. `headCommitDetectionComparesResolvedGitCommits()`

```java
private static void headCommitDetectionComparesResolvedGitCommits() throws Exception
```

On the attached default branch, `headMatchesCommit` must return `true` for the newest commit's full name and `false` for the older commit's name. The scenario then detaches `HEAD` by checking out the first commit and retries with an eight-character prefix of that commit name, which must now match. The case fixes the contract that the comparison resolves Git objects (including abbreviated ids) rather than comparing raw strings.

---

## 8. `headPointerNameShowsBranchOrDetachedCommit()`

```java
private static void headPointerNameShowsBranchOrDetachedCommit() throws Exception
```

While `HEAD` is attached, `headPointerName` must return `LvcGitBranchOps.DEFAULT_BRANCH`. After `checkoutCommitToWorkingTree` checks out the first commit by id, the same call must return the first eight characters of that commit name, the label the UI shows for a detached `HEAD`. The scenario performs no reattach, so it exercises only the display rule.

---

## 9. `detachedHeadAtBranchTipCanReattachWithoutRestore()`

```java
private static void detachedHeadAtBranchTipCanReattachWithoutRestore() throws Exception
```

Checks out the branch tip by commit id, which turns `HEAD` detached even though the commit is already the branch tip. `reattachHeadToBranchIfAtTip` must return `true`, `isDetachedHead` must become `false`, and `LvcRepository.resolveHead` must still equal the tip commit, proving that reattaching rewrites only the symbolic ref. The scenario then checks out the older first commit and calls the same method again: it must return `false` and leave `HEAD` detached, because reattaching an older commit would silently move the branch backwards.

---

## 10. `detachedOlderHeadCanReattachAfterCheckingOutBranchTip()`

```java
private static void detachedOlderHeadCanReattachAfterCheckingOutBranchTip() throws Exception
```

Detaches `HEAD` at the older first commit, then checks out the branch tip by commit id and calls `reattachHeadToBranchIfAtTip`. The call must succeed, leave `HEAD` attached to the default branch, and keep `LvcRepository.resolveHead` at the selected tip commit. This documents the recovery path a user follows after previewing an older version and returning to the tip.

---

## 11. `createBranchShowsBranchStartAndLaterCommits()`

```java
private static void createBranchShowsBranchStartAndLaterCommits() throws Exception
```

Creates `feature/build` with `createAndCheckoutBranch` and asserts the normalized returned name, the attached `HEAD` pointer, an unchanged `resolveHead` at the second commit, and a branch history containing only that start commit. A `commitSingleBlock` commit on the branch must add exactly one history entry on top of the start commit, while `checkoutBranchToWorkingTree(DEFAULT_BRANCH)` must restore the original two-entry main history unchanged. Finally `LvcProjectCatalog.summarize` must count `3` unique commits across all local branches, and `listLocalBranches` must contain both the default and the new branch.

---

## 12. `createBranchRejectsDuplicateInvalidAndEmptyRepoInputs()`

```java
private static void createBranchRejectsDuplicateInvalidAndEmptyRepoInputs() throws Exception
```

Creates `feature/valid` and then drives `assertCreateBranchRejected` through the validation table: an exact duplicate, the case-insensitive duplicate `FEATURE/VALID`, a blank name (`" "`), `HEAD`, `refs/heads/bad`, `bad branch`, and `bad..branch`. Each rejection is checked by a message fragment, so the case pins both the failure and the wording users see. A separate repository created with `Git.init().setDirectory(...).setInitialBranch(DEFAULT_BRANCH)` and no commits must reject branch creation with `Create the first version`.

---

## 13. `deleteBranchRemovesNonCurrentBranchAndRejectsProtectedInputs()`

```java
private static void deleteBranchRemovesNonCurrentBranchAndRejectsProtectedInputs() throws Exception
```

Creates `feature/delete`, adds a feature commit, returns to the default branch, and calls `deleteBranch`. The returned name must be the deleted branch, the branch must disappear from `listLocalBranches`, `HEAD` must stay on the default branch, and main history must remain `[second, first]`. A JGit block confirms that the `lvcBranchStart` config entry and the `refs/heads/feature/delete` ref are gone while the feature commit object is still resolvable, which shows deletion is a ref operation and leaves object cleanup to Git GC. The scenario closes with rejections for the checked-out branch, a missing branch, and a blank name.

---

## 14. `renameBranchUpdatesRefsMetadataAndRejectsInvalidInputs()`

```java
private static void renameBranchUpdatesRefsMetadataAndRejectsInvalidInputs() throws Exception
```

Renames the checked-out `feature/old` to `feature/new` and verifies the returned name, `headPointerName`, the branch list, the preserved tip commit and history, and the `lvcBranchStart` metadata moving to the new name; the `lvc.historyBranch` config value must become `refs/heads/feature/new` and the old ref must disappear. After switching to the default branch, renaming the non-current branch must keep `HEAD` on the default branch while still moving the branch-start metadata. Eight invalid inputs are then checked with `assertRenameBranchRejected`: duplicate target, missing source branch, blank target, `HEAD`, a `refs/` prefix, whitespace, `bad..branch`, and a rename to the same name, which must report `must be different`.
