# LvcMergeIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcMergeIntegrationTest.md](./LvcMergeIntegrationTest.md)  
> **Source File:** [LvcMergeIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcMergeIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `mergeBranchFastForwardsCurrentBranch()`](#6-mergebranchfastforwardscurrentbranch)
- [7. `mergeBranchCreatesSemanticTwoParentMergeCommit()`](#7-mergebranchcreatessemantictwoparentmergecommit)
- [8. `mergeBranchCancelsSemanticConflictsWithoutMovingHead()`](#8-mergebranchcancelssemanticconflictswithoutmovinghead)
- [9. `mergeBranchConflictsWhenSameInventoryChangesDifferently()`](#9-mergebranchconflictswhensameinventorychangesdifferently)
- [10. `mergeBranchConflictResolutionAcceptsBaseIncomingAndYours()`](#10-mergebranchconflictresolutionacceptsbaseincomingandyours)


## Usage

The suite runs from `LvcRepositoryIntegrationTest.runAll()` after the branch suite. Each scenario creates a semantic repository in a `Files.createTempDirectory` directory, commits real chunk objects through `LvcSemanticRepository.commitSite`, and calls `LvcBranchMergeOps.mergeBranch` on the integration-test thread. The suite depends on JGit's working-tree and ref operations and on `LvcOperationJournal` writes under the repository; there is no tick-thread or task-scheduler involvement, and no world restore is performed, so a successful merge intentionally leaves a `restore` journal entry behind.

---

## 1. Overview

`LvcMergeIntegrationTest` defines what merging a branch means for LVC content. Because a saved version is a commit whose tree stores `lvc.json` plus chunk objects, Git's own three-way merge cannot merge two edits inside the same chunk; `LvcBranchMergeOps` therefore merges at block and block-entity granularity. The suite pins the two successful shapes: a fast-forward when the current branch is an ancestor of the source tip, and a true semantic merge commit when both branches have diverged. It asserts that merged content combines non-conflicting edits inside one chunk and that the merge commit has the current tip as first parent and the source tip as second parent.

The remaining cases pin failure and recovery behavior. When the same tracked block or block entity changed differently on both sides, the merge must be canceled with a typed `LvcMergeConflictException` before any ref, working-tree, or journal change, and the three conflict-resolution modes must let the caller pick the base, incoming, or current side while still applying non-conflicting incoming edits. `assertMergeRestoreJournal` verifies the journal that tells the recovery flow which content must be pushed back into the world after a successful merge.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcMergeIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.git.LvcBranchMergeOps;
import me.arnavpmr.lvc.git.LvcGitTreeReader;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import me.arnavpmr.lvc.git.LvcBranchMergeResult;
import me.arnavpmr.lvc.git.LvcBranchMergeConflictResolution;
import me.arnavpmr.lvc.git.LvcBranchMergeStatus;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.inventoryBlockEntity;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.placementAt;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.player;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.singleLineSite;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.twoBlockSite;
import static me.arnavpmr.lvc.LvcRepositoryTestSupport.*;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import me.arnavpmr.lvc.git.LvcMergeConflictException;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.storage.LvcRepository;
import me.arnavpmr.lvc.task.LvcOperationJournal;
```

- `LvcSemanticRepository`  -  project initialization, site commits, and manifest reads.
- `LvcBranchMergeOps`, `LvcBranchMergeResult`, `LvcBranchMergeStatus`, `LvcBranchMergeConflictResolution`, `LvcMergeConflictException`  -  the merge operation, its result/status/resolution types, and the typed conflict failure.
- `LvcGitTreeReader`  -  reads a blob from a specific commit's tree to prove which objects the merge commit carries.
- `LvcGitBranchOps`  -  branch creation, checkout, head pointer, and branch-tip lookups used to set up and verify each case.
- Static `LvcIntegrationFixtures` imports  -  `twoBlockSite`, `singleLineSite`, `placementAt`, `player`, and `inventoryBlockEntity` build the scenario content.
- Static wildcard import of `LvcRepositoryTestSupport`  -  `createTwoCommitRepo`, `commitSingleBlock`, `commitCurrent`, `readOnlyChunk`, `assertMergeRestoreJournal`, and the `SemanticRepo` record.
- `Files`, `Path`, `List`  -  temporary repositories, manifest reads, and the resolution list.
- JGit (`Git`, `Constants`, `Repository`, `RevCommit`, `RevWalk`)  -  parent and `HEAD` inspections.
- `LvcChunk`, `LvcIntPosition`, `LvcChunkStore`, `LvcRepository`  -  merged-content assertions, block mutation, object paths, and `resolveHead`.
- `LvcOperationJournal`  -  asserts that a conflict leaves no recovery journal while a successful merge writes one.

---

## 3. Class Declaration

```java
final class LvcMergeIntegrationTest
{
```

A package-private final class with only static members and a private constructor: a `runAll`-style suite driven by `IntegrationTestSupport.run`.

---

## 4. Constructor

```java
private LvcMergeIntegrationTest()
```

Empty private constructor that prevents instantiation of the static suite.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Runs the five merge scenarios in declaration order through `IntegrationTestSupport.run`, which labels each case, prints `[PASS]`/`[FAIL]`, prints a failure stack trace, and rethrows the first failure. Each scenario constructs its own repository, so the suite shares no state across cases.

---

## 6. `mergeBranchFastForwardsCurrentBranch()`

```java
private static void mergeBranchFastForwardsCurrentBranch() throws Exception
```

Builds a two-commit repository, creates `feature/ff`, and adds a gold-block commit with `commitSingleBlock` before switching back to the default branch. `mergeBranch(path, branchName, player("FastForwardMerger"))` must return `FAST_FORWARD` with `commitId` equal to the feature commit name; `headPointerName` must still report the default branch and `LvcRepository.resolveHead` must equal the feature commit id. `assertMergeRestoreJournal` then checks the journal written for the post-merge world restore using the feature commit as target, the default branch as target branch, `feature/ff` as source branch, and the old tip as previous head. A `RevWalk` over `HEAD` confirms a single parent, so a fast-forward does not create a merge commit.

---

## 7. `mergeBranchCreatesSemanticTwoParentMergeCommit()`

```java
private static void mergeBranchCreatesSemanticTwoParentMergeCommit() throws Exception
```

Initializes a two-block site, changes block `(1,0,0)` to `minecraft:gold_block` on `feature/semantic`, then changes block `(0,0,0)` to `minecraft:dirt` and resets block `(1,0,0)` to `minecraft:stone` on main, so both branches diverge within the same LVC chunk. The merge must report `MERGED`, `mergedChunks()` equal to `1`, and the default branch still checked out, with the restore journal pointing at the merge commit and main's commit as previous head. The merged manifest's `"0,0,0"` object must differ from main's object, the obsolete object file must be pruned from the working tree, and the object repository path must not appear in the merge commit's tree even though it is still present in the first parent's tree (`LvcGitTreeReader.readCommitFile`). The two parents must be main's commit first and the feature commit second, and `readOnlyChunk` must report `minecraft:dirt` at ordinal `0` and `minecraft:gold_block` at ordinal `1`.

---

## 8. `mergeBranchCancelsSemanticConflictsWithoutMovingHead()`

```java
private static void mergeBranchCancelsSemanticConflictsWithoutMovingHead() throws Exception
```

Sets `(0,0,0)` to `minecraft:gold_block` on `feature/conflict` and to `minecraft:dirt` on main, then calls `mergeBranch` and requires it to throw `LvcMergeConflictException` with reason `BLOCK_PAYLOAD` and a message containing `conflict`; a completed call would fail the test with an `AssertionError`. After the exception, `HEAD` must equal main's commit, the source branch tip must be unchanged, `hasUncommittedChanges` must be `false`, the checked-out chunk must still hold main's `minecraft:dirt`, and `LvcOperationJournal.read` must return `null` because the merge was rejected before any journal could be written.

---

## 9. `mergeBranchConflictsWhenSameInventoryChangesDifferently()`

```java
private static void mergeBranchConflictsWhenSameInventoryChangesDifferently() throws Exception
```

Initializes a single-block site whose furnace block entity holds a `minecraft:stone` inventory built by `inventoryBlockEntity`, changes that inventory to `minecraft:gold_ingot` on `feature/inventory-conflict` and to `minecraft:diamond` on main, and merges. The merge must be rejected with `LvcMergeConflictException` of reason `BLOCK_PAYLOAD` and a message containing `conflict`. As in the block-conflict case, `HEAD` and the source branch must not move, the working tree must be clean and still show `minecraft:furnace`, and no recovery journal may exist, so inventory payload conflicts follow the same cancel-before-mutation rule.

---

## 10. `mergeBranchConflictResolutionAcceptsBaseIncomingAndYours()`

```java
private static void mergeBranchConflictResolutionAcceptsBaseIncomingAndYours() throws Exception
```

Loops over `BASE`, `INCOMING`, and `YOURS`, creating a fresh two-block repository for each value with a player name suffixed by the resolution. The feature branch changes block `0` to `minecraft:gold_block` and block `1` to `minecraft:emerald_block`; main changes block `0` to `minecraft:dirt` and block `1` back to `minecraft:stone`. The four-argument `mergeBranch` must return `MERGED` and create a two-parent commit whose parents are main's and the feature commit in that order. `readOnlyChunk` must show the side chosen by `expectedResolvedConflictState(resolution)` for block `0` (`minecraft:stone`, `minecraft:gold_block`, or `minecraft:dirt`) and the incoming `minecraft:emerald_block` for the non-conflicting block `1`, with a clean working tree at the end.
