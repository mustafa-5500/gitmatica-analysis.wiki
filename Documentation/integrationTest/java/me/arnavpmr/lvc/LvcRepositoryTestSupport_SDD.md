# LvcRepositoryTestSupport — Software Detailed Design

> **API Documentation:** [LvcRepositoryTestSupport.md](./LvcRepositoryTestSupport.md)  
> **Source File:** [LvcRepositoryTestSupport.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcRepositoryTestSupport.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `expectedResolvedConflictState()`](#5-expectedresolvedconflictstate)
- [6. `assertRejectedProjectName()`](#6-assertrejectedprojectname)
- [7. `assertCreateBranchRejected()`](#7-assertcreatebranchrejected)
- [8. `assertDeleteBranchRejected()`](#8-assertdeletebranchrejected)
- [9. `assertRenameBranchRejected()`](#9-assertrenamebranchrejected)
- [10. `assertBranchTipRejected()`](#10-assertbranchtiprejected)
- [11. `assertMergeRestoreJournal()`](#11-assertmergerestorejournal)
- [12. `createTwoCommitRepo()`](#12-createtwocommitrepo)
- [13. `createInitialCommit()`](#13-createinitialcommit)
- [14. `commitSingleBlock()`](#14-commitsingleblock)
- [15. `commitCurrent()`](#15-commitcurrent)
- [16. `readOnlyChunk()`](#16-readonlychunk)


## Usage

The branch, merge, checkout/undo, and repository integration suites use this class through a static wildcard import, so it is loaded whenever those suites run. It creates repositories in `Files.createTempDirectory` directories, commits content through `LvcSemanticRepository`, and asserts on `LvcGitBranchOps`, `LvcProjectPaths`, and `LvcOperationJournal` results. Everything is synchronous and filesystem- and JGit-bound; the helpers do not touch Minecraft world state beyond the `FakeWorldReader` they are handed, and they perform no cleanup of the temporary directories.

---

## 1. Overview

`LvcRepositoryTestSupport` centralizes the boilerplate that the repository-oriented integration tests would otherwise repeat. Its factory methods produce a deterministic two-commit project: a one-block site named `main` captured from a `FakeWorldReader` that defaults to stone, followed by a commit that changes the origin block to dirt. Its reader method loads the single stored chunk back through `LvcChunkStore` and `LvcChunkCodec` so tests can assert tracked ordinals without open-coding object lookup.

The second responsibility is negative assertions. The `assert*Rejected` helpers call the production operation, require it to throw, and check that the message contains a caller-supplied fragment, which keeps user-facing error wording under test. `assertMergeRestoreJournal` verifies the complete `LvcOperationJournal` entry written after a successful merge, including the operation name, the `restore` phase, all branch/commit fields, and a non-blank checksum. `expectedResolvedConflictState` maps each `LvcBranchMergeConflictResolution` to the block state the merge should choose.

Nested types:
- `SemanticRepo` (`record`)  -  bundles `path` (`Path`), `reader` (`FakeWorldReader`), `first` (`LvcSemanticRepository.CommitResult`), and `second` (`LvcSemanticRepository.CommitResult`); its implicit accessors are `path()`, `reader()`, `first()`, and `second()`, and it declares no extra members.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRepositoryTestSupport.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcRepositoryTestSupport.java
skinparam packageStyle rectangle

rectangle "LvcRepositoryTestSupport.java" <<FileLevel>> as file_LvcRepositoryTestSupport {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRepositoryTestSupport {
    component "LvcRepositoryTestSupport.java::<b>LvcRepositoryTestSupport()</b>" <<FunctionLevel>> as m_1
    component "LvcRepositoryTestSupport.java::<b>SemanticRepo()</b>" <<FunctionLevel>> as m_2
    component "LvcRepositoryTestSupport.java::<b>assertBranchTipRejected()</b>" <<FunctionLevel>> as m_3
    component "LvcRepositoryTestSupport.java::<b>assertCreateBranchRejected()</b>" <<FunctionLevel>> as m_4
    component "LvcRepositoryTestSupport.java::<b>assertDeleteBranchRejected()</b>" <<FunctionLevel>> as m_5
    component "LvcRepositoryTestSupport.java::<b>assertMergeRestoreJournal()</b>" <<FunctionLevel>> as m_6
    component "LvcRepositoryTestSupport.java::<b>assertRejectedProjectName()</b>" <<FunctionLevel>> as m_7
    component "LvcRepositoryTestSupport.java::<b>assertRenameBranchRejected()</b>" <<FunctionLevel>> as m_8
    component "LvcRepositoryTestSupport.java::<b>commitCurrent()</b>" <<FunctionLevel>> as m_9
    component "LvcRepositoryTestSupport.java::<b>commitSingleBlock()</b>" <<FunctionLevel>> as m_10
    component "LvcRepositoryTestSupport.java::<b>createInitialCommit()</b>" <<FunctionLevel>> as m_11
    component "LvcRepositoryTestSupport.java::<b>createTwoCommitRepo()</b>" <<FunctionLevel>> as m_12
    component "LvcRepositoryTestSupport.java::<b>expectedResolvedConflictState()</b>" <<FunctionLevel>> as m_13
    component "LvcRepositoryTestSupport.java::<b>readOnlyChunk()</b>" <<FunctionLevel>> as m_14
  }
}

cloud "LvcIntPosition()" as ext_18
cloud "assertEquals()" as ext_8
cloud "assertNotNull()" as ext_7
cloud "assertTrue()" as ext_2
cloud "checksum()" as ext_10
cloud "commitSite()" as ext_13
cloud "contains()" as ext_3
cloud "createAndCheckoutBranch()" as ext_4
cloud "decode()" as ext_23
cloud "deleteBranch()" as ext_5
cloud "initProject()" as ext_19
cloud "localBranchTipCommitId()" as ext_1
cloud "next()" as ext_22
cloud "operation()" as ext_9
cloud "placementAt()" as ext_15
cloud "player()" as ext_16
cloud "read()" as ext_6
cloud "readManifest()" as ext_14
cloud "readObject()" as ext_24
cloud "renameBranch()" as ext_12
cloud "repositoryDirectory()" as ext_11
cloud "setBlock()" as ext_17
cloud "singleLineSite()" as ext_20
cloud "site()" as ext_21

m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_4 --> ext_4
m_4 --> ext_2
m_4 --> ext_3
m_5 --> ext_5
m_5 --> ext_2
m_5 --> ext_3
m_6 --> ext_6
m_6 --> ext_7
m_6 --> ext_8
m_6 --> ext_9
m_6 --> ext_2
m_6 --> ext_10
m_7 --> ext_11
m_7 --> ext_2
m_7 --> ext_3
m_8 --> ext_12
m_8 --> ext_2
m_8 --> ext_3
m_9 --> ext_13
m_9 --> ext_14
m_9 --> ext_15
m_9 --> ext_16
m_10 --> ext_17
m_10 --> ext_18
m_10 --> ext_13
m_10 --> ext_15
m_10 --> ext_16
m_11 --> ext_19
m_11 --> ext_20
m_11 --> ext_15
m_11 --> ext_16
m_12 <--> m_11
m_12 <--> m_10
m_12 --> m_2
m_14 --> ext_14
m_14 --> ext_21
m_14 --> ext_22
m_14 --> ext_23
m_14 --> ext_24
@enduml
```

PlantUML sources: [light theme](LvcRepositoryTestSupport_decomposition_light.puml) · [dark theme](LvcRepositoryTestSupport_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import me.arnavpmr.lvc.git.LvcBranchMergeConflictResolution;
import me.arnavpmr.lvc.project.LvcProjectPaths;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.placementAt;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.player;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.singleLineSite;
import java.nio.file.Files;
import java.nio.file.Path;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.task.LvcOperationJournal;
```

- `LvcSemanticRepository`  -  project initialization, manifest reads, site commits, and the `CommitResult` type.
- `LvcGitBranchOps`  -  branch creation, deletion, rename, and tip lookup used by the rejection helpers.
- `LvcBranchMergeConflictResolution`  -  the enum mapped by `expectedResolvedConflictState`.
- `LvcProjectPaths`  -  repository-name validation exercised by `assertRejectedProjectName`.
- Static `LvcIntegrationFixtures` imports  -  `singleLineSite`, `placementAt`, and `player` build the default repository fixtures.
- `Files`, `Path`  -  temporary directory creation and path parameters.
- `LvcChunk`, `LvcIntPosition`, `LvcManifest`  -  origin-block mutation, chunk decoding, and manifest access in `readOnlyChunk`.
- `LvcChunkCodec`, `LvcChunkStore`  -  object loading and decoding for `readOnlyChunk`.
- `LvcOperationJournal`  -  reading and validating the merge recovery entry.

---

## 3. Class Declaration

```java
final class LvcRepositoryTestSupport
{
```

A package-private final utility class that declares only static helpers, a private constructor, and one nested record.

---

## 4. Constructor

```java
private LvcRepositoryTestSupport()
```

Empty private constructor that makes the helper class non-instantiable.

---

## 5. `expectedResolvedConflictState()`

```java
static String expectedResolvedConflictState(LvcBranchMergeConflictResolution resolution)
```

An exhaustive `switch` expression returns `minecraft:stone` for `BASE`, `minecraft:gold_block` for `INCOMING`, and `minecraft:dirt` for `YOURS`. The merge-resolution integration case uses it as the expected block at the conflicting position, so the helper and the resolution semantics stay in one place. A new enum constant would make this method fail to compile rather than silently returning a stale value.

---

## 6. `assertRejectedProjectName()`

```java
static void assertRejectedProjectName(Path runDir, String name)
```

Calls `LvcProjectPaths.repositoryDirectory(runDir, name)` inside a `try` block and throws `AssertionError("project name should be rejected: " + name)` if it returns. An `IllegalArgumentException` is caught and its message must contain `LVC repository name`; the check runs through `IntegrationTestSupport.assertTrue`, so a different exception type or message fails with the helper's diagnostic.

---

## 7. `assertCreateBranchRejected()`

```java
static void assertCreateBranchRejected(Path repoDir, String branchName, String expectedMessage)
```

Calls `LvcGitBranchOps.createAndCheckoutBranch(repoDir, branchName)` and expects an exception. If the call succeeds, the helper throws `AssertionError("branch name should be rejected: " + branchName)`; otherwise it requires the exception message to contain `expectedMessage` via `IntegrationTestSupport.assertTrue`. Catch type is `Exception`, so both validation failures and wrapped JGit failures are accepted as long as the message matches.

---

## 8. `assertDeleteBranchRejected()`

```java
static void assertDeleteBranchRejected(Path repoDir, String branchName, String expectedMessage)
```

Calls `LvcGitBranchOps.deleteBranch(repoDir, branchName)` and expects an exception with a message containing `expectedMessage`. A successful deletion throws `AssertionError("branch delete should be rejected: " + branchName)`; the case that deletes the checked-out branch, a missing branch, or a blank name uses this helper.

---

## 9. `assertRenameBranchRejected()`

```java
static void assertRenameBranchRejected(Path repoDir, String oldName, String newName, String expectedMessage)
```

Calls `LvcGitBranchOps.renameBranch(repoDir, oldName, newName)` and expects an exception whose message contains `expectedMessage`. If the rename succeeds, the helper raises an `AssertionError` that includes both names, which makes the failing rename pair visible in the suite output.

---

## 10. `assertBranchTipRejected()`

```java
static void assertBranchTipRejected(Path repoDir, String branchName, String expectedMessage)
```

Calls `LvcGitBranchOps.localBranchTipCommitId(repoDir, branchName)` and expects an exception whose message contains `expectedMessage`; success fails with `AssertionError("branch tip lookup should be rejected: " + branchName)`. Checkout tests use it to prove that switching to a missing branch fails loudly instead of silently doing nothing.

---

## 11. `assertMergeRestoreJournal()`

```java
static void assertMergeRestoreJournal(Path repoDir, String targetCommit, String targetBranch, String sourceBranch, String previousHead) throws Exception
```

Reads the pending journal entry with `LvcOperationJournal.read(repoDir)` and asserts it is non-null. It then compares `entry.operation()` with `LvcOperationJournal.Operation.MERGE.name()`, requires `entry.phase()` to be `restore`, and checks `targetCommit()`, `targetBranch()`, `sourceBranch()`, and `previousHead()` against the arguments. Finally it requires a non-null, non-blank checksum, so a merge that forgot to persist or checksum its recovery record fails immediately.

---

## 12. `createTwoCommitRepo()`

```java
static SemanticRepo createTwoCommitRepo(String name) throws Exception
```

Creates a temporary directory with prefix `lvc-semantic-git-` and a `FakeWorldReader` whose default block is `minecraft:stone`. It calls `createInitialCommit(repoDir, name, reader, name + "One")` for the first version, then `commitSingleBlock(repoDir, first, reader, "minecraft:dirt", name + "Two", "second")` so the second version differs at `(0,0,0)`. The two commit results, the path, and the reader are wrapped in a `SemanticRepo` record, which keeps the fixture state consistent for the caller.

---

## 13. `createInitialCommit()`

```java
static LvcSemanticRepository.CommitResult createInitialCommit(Path repoDir, String projectName, FakeWorldReader reader, String playerName) throws Exception
```

Delegates to `LvcSemanticRepository.initProject` with the one-block `singleLineSite()` fixture, placement `(0,0,0)`, the supplied reader, and `player(playerName)`. The helper makes no assertions and returns the `CommitResult` directly, so callers can use the manifest or commit id from the initialization.

---

## 14. `commitSingleBlock()`

```java
static LvcSemanticRepository.CommitResult commitSingleBlock(Path repoDir, LvcSemanticRepository.CommitResult previous, FakeWorldReader reader, String blockState, String playerName, String message) throws Exception
```

Writes `blockState` to `new LvcIntPosition(0, 0, 0)` in the fake world before committing, so the captured content differs from `previous` only at that block. It then calls `LvcSemanticRepository.commitSite` with `previous.manifest()`, site `main`, placement `(0,0,0)`, the reader, the player, and the message. The manifest argument means callers must pass the immediate predecessor result rather than re-reading the working tree.

---

## 15. `commitCurrent()`

```java
static LvcSemanticRepository.CommitResult commitCurrent(Path repoDir, FakeWorldReader reader, String playerName, String message) throws Exception
```

Reads the manifest back from disk with `LvcSemanticRepository.readManifest(repoDir)` and commits site `main` against it with placement `(0,0,0)`. This is the variant used when a test does not retain the previous `CommitResult`, for example after switching branches. The returned `commit()` is `null` when the captured content matches the current commit, and callers must handle that.

---

## 16. `readOnlyChunk()`

```java
static LvcChunk readOnlyChunk(Path repoDir) throws Exception
```

Reads the working-tree manifest and takes `manifest.site("main").fullHashes().values().iterator().next()`, the first chunk hash. It loads that object with `LvcChunkStore.readObject(repoDir, objectId)` and decodes it with `LvcChunkCodec.decode`. The helper assumes the fixture site has exactly one chunk; tests then assert `blockStateAtTrackedOrdinal` values on the decoded chunk.
