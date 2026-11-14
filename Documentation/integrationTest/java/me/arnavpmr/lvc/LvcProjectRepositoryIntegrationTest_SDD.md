# LvcProjectRepositoryIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcProjectRepositoryIntegrationTest.md](./LvcProjectRepositoryIntegrationTest.md)  
> **Source File:** [LvcProjectRepositoryIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcProjectRepositoryIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `semanticRepoCommitsUseCurrentBranchHeadAndHistoryListsNewestFirst()`](#6-semanticrepocommitsusecurrentbranchheadandhistorylistsnewestfirst)
- [7. `projectServiceListsSemanticRepositoriesAndPushesToRemote()`](#7-projectservicelistssemanticrepositoriesandpushestoremote)
- [8. `projectRepositoryNamesCannotEscapeProjectRoot()`](#8-projectrepositorynamescannotescapeprojectroot)
- [9. `projectSuccessPathsStartAtMinecraftDirectory()`](#9-projectsuccesspathsstartatminecraftdirectory)
- [10. `projectServiceDeletesSemanticRepositoriesRecursively()`](#10-projectservicedeletessemanticrepositoriesrecursively)
- [11. `remoteUrlConfigCanBeCreatedAndEdited()`](#11-remoteurlconfigcanbecreatedandedited)
- [12. `pushUsesLastActiveBranchWhileHeadIsDetached()`](#12-pushuseslastactivebranchwhileheadisdetached)


## Usage

The suite runs from `LvcRepositoryIntegrationTest.runAll()`, which is reached from `LvcIntegrationTestSuite` and the standalone `LvcRepositoryIntegrationTest.main`. It combines the storage layer (`LvcSemanticRepository`), the Git operation layer (`LvcGitBranchOps`, `LvcGitHistoryOps`, `LvcGitRemoteOps`), and the project layer (`LvcProjectPaths`, `LvcProjectCatalog`, `LvcProject`). Every case uses a temporary run directory and, where a repository is needed, a `FakeWorldReader`-backed project created by the `LvcRepositoryTestSupport` helpers; remotes are real bare JGit repositories created in another temporary directory.

---

## 1. Overview

`LvcProjectRepositoryIntegrationTest` protects the boundary between a Gitmatica project directory and the Git repository inside it. On the storage side it verifies that a semantic commit is a normal child of the current branch tip: the parent comes from the repository's `HEAD`, not from whichever `LvcManifest` instance the caller passes, and the commit lands on `main` so history stays linear and newest-first. On the project side it verifies that `LvcProjectPaths` cannot be tricked into escaping the run directory, that display paths are always reported relative to `.minecraft/gitmatica-projects`, and that `LvcProjectCatalog.deleteProject` refuses to delete a directory that is not a valid semantic repository.

The remote cases document the contract of `LvcGitRemoteOps`: `setRemote` accepts only non-blank HTTPS URLs, trims them, writes `remote.origin.url`, the `+refs/heads/*:refs/remotes/origin/*` fetch refspec, and the current branch's `remote`/`merge` settings, and leaves the previous configuration untouched when validation fails. `push` resolves the branch to publish from the last active branch, so a detached `HEAD` (created by checking out an old commit) does not stop a push or move the checked-out commit.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectRepositoryIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcProjectRepositoryIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcProjectRepositoryIntegrationTest.java" <<FileLevel>> as file_LvcProjectRepositoryIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectRepositoryIntegrationTest {
    component "LvcProjectRepositoryIntegrationTest.java::<b>LvcProjectRepositoryIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcProjectRepositoryIntegrationTest.java::<b>projectRepositoryNamesCannotEscapeProjectRoot()</b>" <<FunctionLevel>> as m_2
    component "LvcProjectRepositoryIntegrationTest.java::<b>projectServiceDeletesSemanticRepositoriesRecursively()</b>" <<FunctionLevel>> as m_3
    component "LvcProjectRepositoryIntegrationTest.java::<b>projectServiceListsSemanticRepositoriesAndPushesToRemote()</b>" <<FunctionLevel>> as m_4
    component "LvcProjectRepositoryIntegrationTest.java::<b>projectSuccessPathsStartAtMinecraftDirectory()</b>" <<FunctionLevel>> as m_5
    component "LvcProjectRepositoryIntegrationTest.java::<b>pushUsesLastActiveBranchWhileHeadIsDetached()</b>" <<FunctionLevel>> as m_6
    component "LvcProjectRepositoryIntegrationTest.java::<b>remoteUrlConfigCanBeCreatedAndEdited()</b>" <<FunctionLevel>> as m_7
    component "LvcProjectRepositoryIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_8
    component "LvcProjectRepositoryIntegrationTest.java::<b>semanticRepoCommitsUseCurrentBranchHeadAndHistoryListsNewestFirst()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "assertEquals()" as ext_4
cloud "assertRejectedProjectName()" as ext_5
cloud "assertTrue()" as ext_11
cloud "build()" as ext_18
cloud "checkoutCommitToWorkingTree()" as ext_23
cloud "commit()" as ext_19
cloud "commitSingleBlock()" as ext_29
cloud "contains()" as ext_13
cloud "createInitialCommit()" as ext_7
cloud "createTwoCommitRepo()" as ext_22
cloud "deleteProject()" as ext_10
cloud "exists()" as ext_12
cloud "filter()" as ext_9
cloud "hasRemote()" as ext_26
cloud "id()" as ext_31
cloud "init()" as ext_15
cloud "listCommits()" as ext_30
cloud "listProjects()" as ext_14
cloud "message()" as ext_32
cloud "minecraftDisplayPath()" as ext_20
cloud "normalize()" as ext_2
cloud "of()" as ext_21
cloud "path()" as ext_24
cloud "push()" as ext_17
cloud "remoteOriginUrl()" as ext_27
cloud "reposDirectory()" as ext_1
cloud "repositoryDirectory()" as ext_3
cloud "resolve()" as ext_6
cloud "resolveHead()" as ext_25
cloud "run()" as ext_28
cloud "setRemote()" as ext_16
cloud "writeString()" as ext_8

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_3 --> ext_3
m_3 --> ext_1
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_9
m_3 --> ext_10
m_3 --> ext_11
m_3 --> ext_12
m_3 --> ext_13
m_4 --> ext_1
m_4 --> ext_6
m_4 --> ext_7
m_4 --> ext_14
m_4 --> ext_4
m_4 --> ext_15
m_4 --> ext_16
m_4 --> ext_17
m_4 --> ext_18
m_4 --> ext_19
m_4 --> ext_11
m_4 --> ext_13
m_5 --> ext_3
m_5 --> ext_20
m_5 --> ext_4
m_5 --> ext_21
m_5 --> ext_11
m_5 --> ext_13
m_6 --> ext_22
m_6 --> ext_23
m_6 --> ext_24
m_6 --> ext_19
m_6 --> ext_6
m_6 --> ext_15
m_6 --> ext_16
m_6 --> ext_17
m_6 --> ext_18
m_6 --> ext_4
m_6 --> ext_11
m_6 --> ext_13
m_6 --> ext_25
m_7 --> ext_7
m_7 --> ext_11
m_7 --> ext_26
m_7 --> ext_16
m_7 --> ext_4
m_7 --> ext_27
m_7 --> ext_13
m_8 --> ext_28
m_9 --> ext_7
m_9 --> ext_29
m_9 --> ext_4
m_9 --> ext_6
m_9 --> ext_19
m_9 --> ext_30
m_9 --> ext_31
m_9 --> ext_32
@enduml
```

PlantUML sources: [light theme](LvcProjectRepositoryIntegrationTest_decomposition_light.puml) · [dark theme](LvcProjectRepositoryIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.git.LvcGitRemoteOps;
import me.arnavpmr.lvc.git.LvcGitHistoryOps;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import me.arnavpmr.lvc.git.LvcCommitInfo;
import me.arnavpmr.lvc.project.LvcProjectPaths;
import me.arnavpmr.lvc.project.LvcProjectCatalog;
import me.arnavpmr.lvc.project.LvcProject;
import static me.arnavpmr.lvc.LvcRepositoryTestSupport.*;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import org.eclipse.jgit.storage.file.FileRepositoryBuilder;
import me.arnavpmr.lvc.storage.LvcRepository;
```

- `LvcSemanticRepository`  -  project initialization, manifest reads, and commits under test.
- `LvcGitRemoteOps`, `LvcGitHistoryOps`, `LvcGitBranchOps`, `LvcCommitInfo`  -  the Git operations whose remote, history, and branch contracts are asserted.
- `LvcProjectPaths`, `LvcProjectCatalog`, `LvcProject`  -  project directory resolution, listing, and deletion.
- Static wildcard import of `LvcRepositoryTestSupport`  -  `createInitialCommit`, `commitSingleBlock`, `createTwoCommitRepo`, `assertRejectedProjectName`, and `SemanticRepo`.
- `java.io.IOException`, `java.nio.charset.StandardCharsets`, `java.nio.file`  -  file writes with explicit UTF-8 and temporary directories.
- `java.util.List`  -  project, history, and push-status lists.
- JGit imports (`Git`, `Constants`, `ObjectId`, `Repository`, `RevCommit`, `RevWalk`, `FileRepositoryBuilder`)  -  independent verification of refs, parents, and config, plus bare remote creation and inspection.
- `LvcRepository`  -  `resolveHead` checks around checkout and push.

---

## 3. Class Declaration

```java
final class LvcProjectRepositoryIntegrationTest
{
```

A package-private final class with only static members and a private constructor, invoked as a `runAll`-style suite rather than through a test framework.

---

## 4. Constructor

```java
private LvcProjectRepositoryIntegrationTest()
```

Empty private constructor that prevents instantiation of the static suite.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Runs the seven scenarios in declaration order through `IntegrationTestSupport.run`, which prints `[PASS]`/`[FAIL]` and rethrows the first failure. Each case creates its own temporary directories, so order only affects which failure is reported first.

---

## 6. `semanticRepoCommitsUseCurrentBranchHeadAndHistoryListsNewestFirst()`

```java
private static void semanticRepoCommitsUseCurrentBranchHeadAndHistoryListsNewestFirst() throws Exception
```

Creates three commits with `createInitialCommit` (`ParentOne`) and two `commitSingleBlock` calls that set `(0,0,0)` to `minecraft:dirt` (`ParentTwo`, message `update from world`) and `minecraft:gold_block` (`ParentThree`, message `ignore stale supplied parent`). The test opens the repository with `Git.open` and asserts the full branch is `refs/heads/` plus `LvcGitBranchOps.DEFAULT_BRANCH`, then walks `HEAD` with `RevWalk`: the parsed head must equal `third.commit().getId()`, have exactly one parent, and that parent must equal `second.commit().getId()`, proving the parent is the branch tip rather than a manifest-supplied id. It finally checks `LvcGitHistoryOps.listCommits` returns three entries with `third` first, its message, and `first` last.

---

## 7. `projectServiceListsSemanticRepositoriesAndPushesToRemote()`

```java
private static void projectServiceListsSemanticRepositoriesAndPushesToRemote() throws Exception
```

Creates `Valid Project` (initialized) and `Not Git` (empty) under `LvcProjectPaths.reposDirectory(runDir)`, then calls `LvcProjectCatalog.listProjects(runDir)`: only the initialized repository may be listed, with name `Valid Project` and the expected directory. The second half initializes a bare repository at `<temp>/remote.git`, configures it as the origin with `LvcGitRemoteOps.setRemote(validRepo, remoteDir.toUri().toString())`, and pushes. A `FileRepositoryBuilder` opened on the bare repository must resolve `refs/heads/` plus the default branch to the created commit, and at least one push status string must contain that ref name.

---

## 8. `projectRepositoryNamesCannotEscapeProjectRoot()`

```java
private static void projectRepositoryNamesCannotEscapeProjectRoot() throws Exception
```

Resolves `Direct Project` with `LvcProjectPaths.repositoryDirectory(runDir, name)` and asserts its normalized parent equals the normalized `LvcProjectPaths.reposDirectory(runDir)`, confirming normal names resolve one level below `gitmatica-projects`. It then calls `assertRejectedProjectName` for `.`, `..`, `../escape`, `nested/project`, and `nested\project`; that helper expects `repositoryDirectory` to throw an `IllegalArgumentException` whose message contains `LVC repository name`, so separators and traversal segments cannot produce a directory outside the repository root.

---

## 9. `projectSuccessPathsStartAtMinecraftDirectory()`

```java
private static void projectSuccessPathsStartAtMinecraftDirectory() throws Exception
```

Computes `LvcProjectPaths.minecraftDisplayPath(runDir, repositoryDirectory)` for `Display Project` and requires the result to equal `Path.of(".minecraft", LvcProjectPaths.REPOS_DIRECTORY, "Display Project")`, which is the path shown in user-facing "project created" messages. It then passes `runDir.resolveSibling("outside")` and expects an `IllegalArgumentException` whose message contains `inside the Minecraft game directory`, because display paths only exist for directories under the run directory.

---

## 10. `projectServiceDeletesSemanticRepositoriesRecursively()`

```java
private static void projectServiceDeletesSemanticRepositoriesRecursively() throws Exception
```

Creates `Delete Me` through `LvcProjectPaths.repositoryDirectory` and initializes it, then adds `scratch/nested/untracked.txt`, `scratch/nested/read-only.txt` (marked read-only), and a read-only regular file inside `.git/objects` to exercise deletion of non-writable content. After `LvcProjectCatalog.deleteProject(runDir, validRepo)`, the whole repository directory must no longer exist. A second directory `Not LVC` inside the repos root gets `scratch/keep.txt`, and `deleteProject` on it must throw an `IOException` whose message contains `Not a valid LVC project repository`; the kept file must still exist, so the safety check runs before any recursive delete.

---

## 11. `remoteUrlConfigCanBeCreatedAndEdited()`

```java
private static void remoteUrlConfigCanBeCreatedAndEdited() throws Exception
```

Starts from an initialized repository with no origin (`hasRemote` must be `false`), then calls `LvcGitRemoteOps.setRemote` with `"  " + firstRemoteUrl + "  "`. `hasRemote` must become `true` and `remoteOriginUrl` must equal the trimmed first URL. A second `setRemote` with `secondRemoteUrl` must update `remote.origin.url` and write the fixed fetch refspec `+refs/heads/*:refs/remotes/origin/*`, `branch.<default>.remote = origin`, and `branch.<default>.merge = refs/heads/<default>`. A blank URL must fail with an `IllegalArgumentException` containing `must not be blank`, and an SSH URL (`git@github.com:example/ssh.git`) must fail with one containing `SSH remotes are not supported`; after both failures `remoteOriginUrl` must still be `secondRemoteUrl`, so validation happens before any config write.

---

## 12. `pushUsesLastActiveBranchWhileHeadIsDetached()`

```java
private static void pushUsesLastActiveBranchWhileHeadIsDetached() throws Exception
```

Creates a two-commit repository with `createTwoCommitRepo("Detached Push")` and calls `LvcGitBranchOps.checkoutCommitToWorkingTree` with the first commit's name, which detaches `HEAD`. After configuring a bare remote and pushing, the remote's `refs/heads/<default>` must equal `repo.second().commit().getId()` (the last active branch tip, not the detached commit), and a push status must mention the branch. Finally `LvcRepository.resolveHead(repo.path())` must still equal the first commit's id, documenting that publishing a detached branch does not move the checked-out `HEAD`.
