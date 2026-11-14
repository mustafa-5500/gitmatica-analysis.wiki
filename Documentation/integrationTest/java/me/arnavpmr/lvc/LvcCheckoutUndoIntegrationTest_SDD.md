# LvcCheckoutUndoIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcCheckoutUndoIntegrationTest.md](./LvcCheckoutUndoIntegrationTest.md)  
> **Source File:** [LvcCheckoutUndoIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcCheckoutUndoIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `checkoutUpdatesSemanticWorkingTreeWhilePreservingVisibleHistory()`](#6-checkoutupdatessemanticworkingtreewhilepreservingvisiblehistory)
- [7. `sameTipBranchCheckoutPreservesDirtyTrackedFiles()`](#7-sametipbranchcheckoutpreservesdirtytrackedfiles)
- [8. `commitAfterCheckoutIsRejectedWhileHeadIsDetached()`](#8-commitaftercheckoutisrejectedwhileheadisdetached)
- [9. `resetWorkingTreeToHeadDiscardsTrackedDirtyChanges()`](#9-resetworkingtreetoheaddiscardstrackeddirtychanges)
- [10. `undoLatestCommitKeepChangesPreservesDirtyWorkingTree()`](#10-undolatestcommitkeepchangespreservesdirtyworkingtree)
- [11. `saveVersionAfterKeepChangesUndoRecommitsDirtyWorkingTree()`](#11-saveversionafterkeepchangesundorecommitsdirtyworkingtree)
- [12. `undoLatestCommitDeleteChangesHardResetsToParent()`](#12-undolatestcommitdeletechangeshardresetstoparent)
- [13. `checkoutBranchAndResetToCommitMovesBranchTip()`](#13-checkoutbranchandresettocommitmovesbranchtip)
- [14. `checkoutCanContinueAfterResettingDirtyWorkingTree()`](#14-checkoutcancontinueafterresettingdirtyworkingtree)


## Usage

The suite runs from `LvcRepositoryIntegrationTest.runAll()`, after the project, branch, and merge suites. Every case builds a semantic repository with the `LvcRepositoryTestSupport` helpers and manipulates the real Git working tree through `LvcGitBranchOps`, `LvcGitUndoOps`, and `LvcSemanticRepository`; JGit is opened directly only to verify parents. The tests are synchronous and use `Files.writeString` with UTF-8 to create dirty tracked state, so they depend on a filesystem and on JGit's standard working-tree refresh, not on the Minecraft tick thread.

---

## 1. Overview

`LvcCheckoutUndoIntegrationTest` defines the user-facing semantics of moving around a project's history. A semantic repository stores each saved version as a commit whose tree contains `lvc.json` and the chunk objects; checking out a commit or branch rewrites that working tree but must not delete or reorder branch history, and `HEAD` may become detached. The suite pins down three consequences of that model: a commit is refused while `HEAD` is detached (so users cannot accidentally create an orphan commit), a same-tip branch switch is allowed to keep dirty tracked files because there is no content to overwrite, and `resetWorkingTreeToHead` discards tracked edits while leaving untracked files alone.

The undo cases document the two available modes of `LvcGitUndoOps`. `undoLatestCommitKeepChanges` moves `HEAD` to the parent without touching the working tree, so the deleted commit's content stays as uncommitted changes and can be re-saved; `undoLatestCommitDeleteChanges` performs a hard reset to the parent and cleans the working tree. The branch-reset case then verifies `checkoutBranchAndResetToCommit`, which is used for rollback flows: it checks out the branch and moves its tip, leaving `HEAD`, the branch ref, and the working tree consistent.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCheckoutUndoIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.git.LvcGitHistoryOps;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import me.arnavpmr.lvc.git.LvcGitUndoOps;
import me.arnavpmr.lvc.git.LvcLatestCommitUndoResult;
import me.arnavpmr.lvc.git.LvcCommitInfo;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.placementAt;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.player;
import static me.arnavpmr.lvc.LvcRepositoryTestSupport.*;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.storage.LvcRepository;
```

- `LvcSemanticRepository`  -  project initialization, manifest reads, commits, and the `MANIFEST` file name used to dirty the working tree.
- `LvcGitHistoryOps`, `LvcGitBranchOps`, `LvcGitUndoOps`, `LvcLatestCommitUndoResult`, `LvcCommitInfo`  -  the history, checkout/reset, and undo operations whose contracts are asserted.
- Static `placementAt`/`player` imports  -  placement and author arguments for explicit `commitSite` calls.
- Static wildcard import of `LvcRepositoryTestSupport`  -  `createTwoCommitRepo`, `createInitialCommit`, `commitSingleBlock`, `assertBranchTipRejected`, and the `SemanticRepo` record.
- `IOException`, `StandardCharsets`, `Files`, `Path`  -  dirty-file writes and expected errors.
- `java.util.List`  -  history comparisons.
- JGit imports (`Git`, `Constants`, `Repository`, `RevCommit`, `RevWalk`)  -  independent verification of the detached `HEAD` and commit parents.
- `LvcIntPosition`, `LvcRepository`  -  world block mutation and `resolveHead` checks.

---

## 3. Class Declaration

```java
final class LvcCheckoutUndoIntegrationTest
{
```

A package-private final class with only static members and a private constructor, run as a `runAll`-style suite without a test framework.

---

## 4. Constructor

```java
private LvcCheckoutUndoIntegrationTest()
```

Empty private constructor that prevents instantiation of the static suite.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Runs the nine scenarios in declaration order through `IntegrationTestSupport.run`, which prints `[PASS]`/`[FAIL]` and rethrows the first failure. Each case creates its own repository under `Files.createTempDirectory`, so the suite does not depend on shared state or execution order.

---

## 6. `checkoutUpdatesSemanticWorkingTreeWhilePreservingVisibleHistory()`

```java
private static void checkoutUpdatesSemanticWorkingTreeWhilePreservingVisibleHistory() throws Exception
```

Builds a two-commit repository and saves the branch history ids with `LvcGitHistoryOps.listCommits` before touching `HEAD`. `LvcGitBranchOps.checkoutCommitToWorkingTree` then checks out the first commit, after which `LvcSemanticRepository.readManifest` must report the first commit's `fullHashes()` and `LvcRepository.resolveHead` must equal the first commit's id. Calling `listCommits` again must return exactly the same id list in the same order, and both commits must still be present, so a detached checkout of an older commit does not hide or rewrite the branch's newer version.

---

## 7. `sameTipBranchCheckoutPreservesDirtyTrackedFiles()`

```java
private static void sameTipBranchCheckoutPreservesDirtyTrackedFiles() throws Exception
```

Creates `feature/same-tip` with `createAndCheckoutBranch`, records that its tip equals the second commit via `localBranchTipCommitId`, switches back to the default branch, and overwrites `lvc.json` with `dirty local edit`. Before the switch back to the feature branch, `hasUncommittedChanges` must be true. Because both branches point at the same commit, `checkoutBranchToWorkingTree` can attach `HEAD` to the feature branch (`headPointerName` returns the branch name) without overwriting anything: the file must still contain `dirty local edit` and the repository must still report uncommitted changes. The test closes by calling `assertBranchTipRejected(repo.path(), "feature/missing", "Branch does not exist")`, which checks that a missing branch fails with an informative message instead of a silent no-op.

---

## 8. `commitAfterCheckoutIsRejectedWhileHeadIsDetached()`

```java
private static void commitAfterCheckoutIsRejectedWhileHeadIsDetached() throws Exception
```

Checks out the first commit to detach `HEAD`, changes `(0,0,0)` to `minecraft:gold_block`, and calls `LvcSemanticRepository.commitSite` with the first commit's manifest. The call must throw an `IOException` whose message contains `HEAD is detached`; the test catches exactly that type and then verifies through JGit that the parsed `HEAD` is still the first commit. Finally the branch history must be exactly `[second, first]`, proving the rejected commit created no ref or object on `main`.

---

## 9. `resetWorkingTreeToHeadDiscardsTrackedDirtyChanges()`

```java
private static void resetWorkingTreeToHeadDiscardsTrackedDirtyChanges() throws Exception
```

Creates a single-commit repository, keeps the committed `lvc.json` text, then writes `local edits` to the manifest and creates an untracked `local-notes.txt`. After `LvcGitBranchOps.resetWorkingTreeToHead`, the repository must be clean, `HEAD` must still point at the same commit, the manifest content must equal the saved original, and the untracked file must still exist. The untracked assertion is the important one: reset-to-HEAD restores tracked files but must not behave like a clean that removes user files.

---

## 10. `undoLatestCommitKeepChangesPreservesDirtyWorkingTree()`

```java
private static void undoLatestCommitKeepChangesPreservesDirtyWorkingTree() throws Exception
```

Builds a two-commit repository and appends a newline plus a space (`"\n "`) to `lvc.json` so the working tree is dirty before the undo. `LvcGitUndoOps.undoLatestCommitKeepChanges` must return a result whose `commitId` is the second commit's name and whose `parentCommitId` is the first commit's name, move `HEAD` to the first commit, and leave `hasUncommittedChanges` true. `readManifest(...).site("main").fullHashes()` must still equal the deleted commit's hashes, confirming the keep-changes mode removes the commit but preserves its content as pending changes.

---

## 11. `saveVersionAfterKeepChangesUndoRecommitsDirtyWorkingTree()`

```java
private static void saveVersionAfterKeepChangesUndoRecommitsDirtyWorkingTree() throws Exception
```

Runs a keep-changes undo, asserts `HEAD` is the first commit and the semantic files are dirty, then calls `LvcSemanticRepository.commitSite` with `readManifest(repo.path())`, site `main`, placement `(0,0,0)`, the fixture reader, player `UndoKeepRecommit`, and message `recommit kept changes`. The returned `CommitResult` must have a non-null commit, its manifest `fullHashes()` must equal the second commit's hashes, `resolveHead` must equal the new commit, and the repository must be clean. A JGit `RevWalk` on the new commit must show exactly one parent equal to the first commit, so re-saving kept changes builds on the post-undo base rather than recreating the old history.

---

## 12. `undoLatestCommitDeleteChangesHardResetsToParent()`

```java
private static void undoLatestCommitDeleteChangesHardResetsToParent() throws Exception
```

Builds a two-commit repository, dirties the manifest by appending a newline plus a space (`"\n "`), and calls `LvcGitUndoOps.undoLatestCommitDeleteChanges`. The result must report the second commit as `commitId` and the first as `parentCommitId`, `HEAD` must move to the first commit, `hasUncommittedChanges` must be false, and `readManifest(...).site("main").fullHashes()` must equal the first commit's hashes. Together with the keep-changes case this pins the difference between the two undo modes: delete-changes discards the deleted version's working-tree content as well.

---

## 13. `checkoutBranchAndResetToCommitMovesBranchTip()`

```java
private static void checkoutBranchAndResetToCommitMovesBranchTip() throws Exception
```

Creates `feature/reset`, checks it out, and adds a third commit with `commitSingleBlock` (gold block, message `feature work`), after which the branch tip must equal that feature commit. `LvcGitBranchOps.checkoutBranchAndResetToCommit(repo.path(), branchName, repo.second().commit().getName())` must check the branch out (`headPointerName` equals the branch name), move `resolveHead` to the second commit, move `localBranchTipCommitId` to the second commit, and leave the working tree clean. This is the rollback path used when a user resets a branch to an earlier saved version.

---

## 14. `checkoutCanContinueAfterResettingDirtyWorkingTree()`

```java
private static void checkoutCanContinueAfterResettingDirtyWorkingTree() throws Exception
```

Dirties `lvc.json` in a two-commit repository, resets the working tree with `resetWorkingTreeToHead`, and then checks out the first commit. After the reset the checkout must succeed: the working tree must be clean, `HEAD` must equal the first commit and must no longer be the second, and the working-tree manifest's `fullHashes()` must match the first commit's manifest. The case documents the recovery sequence a user follows when checkout is blocked by local edits.
