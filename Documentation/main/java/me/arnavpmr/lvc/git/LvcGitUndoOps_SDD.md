# LvcGitUndoOps — Software Detailed Design

> **API Documentation:** [LvcGitUndoOps.md](./LvcGitUndoOps.md)  
> **Source File:** [LvcGitUndoOps.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitUndoOps.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `latestCommitUndoTarget()` (Path)](#5-latestcommitundotarget-path)
- [6. `undoLatestCommitKeepChanges()`](#6-undolatestcommitkeepchanges)
- [7. `undoLatestCommitDeleteChanges()`](#7-undolatestcommitdeletechanges)
- [8. `undoLatestCommit()`](#8-undolatestcommit)
- [9. `latestCommitUndoTarget()` (Repository)](#9-latestcommitundotarget-repository)


## Usage

`LvcGitUndoOps` backs the "delete latest version" action of `LvcVersionDeleteWorkflow`. The workflow calls `latestCommitUndoTarget` when it needs the parent commit and branch for a remote delete, and calls `undoLatestCommitKeepChanges` for the keep-changes action; the delete-changes variant runs through a `LvcSemanticCheckoutTask` that rewinds the world before touching Git. The class itself writes no `LvcOperationJournal` entry, so an interrupted keep-changes reset has no recovery record. It keeps no state, opens and closes its own `Git`/`RevWalk` per call, and every method requires the repository to be on a local branch with at least two commits.

---

## 1. Overview

Gitmatica exposes undo as "delete the newest version", not as Git's `revert`: the branch is moved back to the first parent of its tip, so the removed commit becomes unreachable instead of being compensated by a new commit. `LvcGitUndoOps` owns that move. It encapsulates the two preconditions that make the operation safe — a local branch is checked out, and the tip has a parent — and the two reset modes the GUI offers: `MIXED` keeps the deleted version's files in the working tree as uncommitted changes, `HARD` throws them away as well.

The target computation is deliberately separated from the mutation: `latestCommitUndoTarget(Path)` is read-only and is also used to drive a remote delete, because the caller needs the parent commit and branch name without performing the local reset. Both mutations funnel through one private `undoLatestCommit` that opens the repository once, resets, and refreshes the remembered history branch with `LvcGitBranchMetadata.rememberCurrentBranch` so branch bookkeeping survives the rewrite. Failures are always `IOException` or `GitAPIException`, and no reset happens until the target has been validated.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitUndoOps.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcGitUndoOps.java
skinparam packageStyle rectangle

rectangle "LvcGitUndoOps.java" <<FileLevel>> as file_LvcGitUndoOps {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGitUndoOps {
    component "LvcGitUndoOps.java::<b>LvcGitUndoOps()</b>" <<FunctionLevel>> as m_1
    component "LvcGitUndoOps.java::<b>latestCommitUndoTarget()</b>" <<FunctionLevel>> as m_2
    component "LvcGitUndoOps.java::<b>undoLatestCommit()</b>" <<FunctionLevel>> as m_3
    component "LvcGitUndoOps.java::<b>undoLatestCommitDeleteChanges()</b>" <<FunctionLevel>> as m_4
    component "LvcGitUndoOps.java::<b>undoLatestCommitKeepChanges()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "LvcLatestCommitUndoResult()" as ext_7
cloud "LvcLatestCommitUndoTarget()" as ext_3
cloud "currentBranch()" as ext_1
cloud "debug()" as ext_4
cloud "rememberCurrentBranch()" as ext_6
cloud "reset()" as ext_5
cloud "resolveHeadCommitId()" as ext_2

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_3 <--> m_2
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_4 <--> m_3
m_5 <--> m_3
@enduml
```

PlantUML sources: [light theme](LvcGitUndoOps_decomposition_light.puml) · [dark theme](LvcGitUndoOps_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

```java
import java.io.IOException;
import java.nio.file.Path;
import java.util.Objects;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.api.ResetCommand;
import org.eclipse.jgit.api.errors.GitAPIException;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import me.arnavpmr.lvc.LvcDiagnostics;
```

- JGit API (`Git`, `ResetCommand`, `GitAPIException`)  -  opening the repository, choosing `MIXED` versus `HARD`, and signalling reset failures.
- JGit model (`Constants`, `ObjectId`, `Repository`, `RevCommit`, `RevWalk`)  -  HEAD resolution, branch-name derivation and parent traversal.
- Gitmatica (`LvcDiagnostics` and the package-local `LvcGitBranchOps`)  -  debug tracing plus HEAD/branch resolution shared with the other Git operations.
- Java (`IOException`, `Path`, `Objects`)  -  checked failures, repository location and the null guard on `repositoryDirectory`.

---

## 3. Class Declaration

```java
public final class LvcGitUndoOps
{
```

`public final` with a private constructor: the two undo variants and the read-only target probe are the only surface, and `LvcVersionDeleteWorkflow` calls them directly from the GUI package.

---

## 4. Constructor

```java
private LvcGitUndoOps()
```

Empty private constructor; all behaviour is static and the class has no configurable state.

---

## 5. `latestCommitUndoTarget()` (Path)

```java
public static LvcLatestCommitUndoTarget latestCommitUndoTarget(Path repositoryDirectory) throws IOException
```

Null-checks the path, opens `Git` and a `RevWalk` on the repository in one try-with-resources, and delegates to the package-private overload that does the actual inspection. It performs no checks of its own, so all validation errors come from the delegate: detached HEAD, a branch without commits, and a root commit are each reported as a distinct `IOException`. Being read-only, it is also used by the remote delete path to obtain the parent commit and branch name, and it leaves the repository untouched.

---

## 6. `undoLatestCommitKeepChanges()`

```java
public static LvcLatestCommitUndoResult undoLatestCommitKeepChanges(Path repositoryDirectory)
        throws GitAPIException, IOException
```

One-line delegation to `undoLatestCommit(repositoryDirectory, ResetCommand.ResetType.MIXED, "keep changes")`. `MIXED` moves the branch pointer and the index but not the working tree, so the files of the removed version remain on disk as uncommitted changes — the player can inspect them, and the next save can commit them again. The operation description is only used in the debug log written by the shared implementation.

---

## 7. `undoLatestCommitDeleteChanges()`

```java
public static LvcLatestCommitUndoResult undoLatestCommitDeleteChanges(Path repositoryDirectory)
        throws GitAPIException, IOException
```

Delegation to `undoLatestCommit` with `ResetCommand.ResetType.HARD` and the description `"delete changes"`, which rewinds the working tree as well as the branch, so the removed version's content is gone. The current GUI delete-changes path performs the world restore through `LvcSemanticCheckoutTask` before touching Git, so this variant is the direct Git-only counterpart and is exercised by `LvcCheckoutUndoIntegrationTest`.

---

## 8. `undoLatestCommit()`

```java
private static LvcLatestCommitUndoResult undoLatestCommit(Path repositoryDirectory,
                                                          ResetCommand.ResetType resetType,
                                                          String operationDescription)
        throws GitAPIException, IOException
```

The shared mutation. It null-checks `repositoryDirectory`, opens `Git` and a `RevWalk`, calls `latestCommitUndoTarget(repository, revWalk)` and logs the branch, commit and parent together with the operation description before changing anything. It then calls `git.reset().setMode(resetType).setRef(target.parentCommitId()).call()` and `LvcGitBranchMetadata.rememberCurrentBranch(repository)` so the history branch is recorded even though HEAD did not change branch. The returned `LvcLatestCommitUndoResult` is built from the already-computed target rather than from a second repository read, which keeps it consistent with the reset that was performed.

---

## 9. `latestCommitUndoTarget()` (Repository)

```java
private static LvcLatestCommitUndoTarget latestCommitUndoTarget(Repository repository, RevWalk revWalk)
        throws IOException
```

The validation core. `LvcGitBranchOps.currentBranch` throws when HEAD is not on a local branch, whose full name then loses the `Constants.R_HEADS` prefix to become the short branch name used in the result. `LvcGitBranchOps.resolveHeadCommitId` returns the tip id; a null id means the branch has no commits and produces `IOException("Create the first version before deleting a version")`. The tip is parsed, and `getParentCount() == 0` produces `IOException("Cannot delete the only version")` — a root commit cannot be removed because there would be nothing to reset to. Otherwise `getParent(0)` is parsed and the method returns the full tip id, the full parent id and the branch name; the first parent is used deliberately, so deleting the newest version of a merge would drop the merge commit and keep the first-parent line.
