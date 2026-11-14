# LvcBranchMergeOps — Software Detailed Design

> **API Documentation:** [LvcBranchMergeOps.md](./LvcBranchMergeOps.md)  
> **Source File:** [LvcBranchMergeOps.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcBranchMergeOps.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `mergeBranch()` (no conflict resolution)](#5-mergebranch-no-conflict-resolution)
- [6. `mergeBranch()` (with conflict resolution)](#6-mergebranch-with-conflict-resolution)
- [7. `writeMergeJournal()`](#7-writemergejournal)
- [8. `mergeBase()`](#8-mergebase)


## Usage

`LvcBranchMergeOps` is the Git half of the merge-branch flow in `LvcMergeWorkflow`. The workflow holds an `LvcOperationHandle`, runs a semantic scan, and then calls `mergeBranch` from the scan callback on the client thread, so the call blocks the thread that owns the repository while JGit reads commits, writes the working tree and creates the merge commit. The class has no fields and no lifecycle: every call opens and closes its own `Git` and `RevWalk`, and the only repository state it leaves behind is the updated working tree, the new Git objects and the operation journal entry. After a successful call the workflow schedules a `LvcSemanticDiscardTask` with operation `MERGE` to apply the new commit to the world; that task deletes the journal when it completes.

---

## 1. Overview

The class decides how one local branch is integrated into the checked-out branch and performs that integration. It first disqualifies states it cannot merge safely — detached HEAD, self-merge, unknown source branch, dirty working tree, branch without commits — and then classifies the two tips with `RevWalk.isMergedInto` to choose between "nothing to do", a hard reset (fast-forward) and a real three-way merge. The three-way path is delegated to `LvcSemanticMergeEngine`, which merges at chunk granularity rather than line granularity; this class owns everything around it: the journal checkpoints, writing the merged manifest and hash indexes to the working tree, deleting the chunk objects the merge made unreferenced via `LvcSemanticObjectPruner`, and the two-parent commit through `LvcRepository.commitFilePatternsWithParents`.

The invariants it protects are: the target branch is a local branch (`refs/heads/*`); a merge never starts with uncommitted changes; nothing is written before the semantic merge has succeeded, so a conflict leaves the repository exactly as it was; and a merge commit always records both tips as parents so later merges can find a common ancestor. The journal phases (`merge_git`, then `restore`) bracket the destructive reset and the commit, which lets `LvcProjectRecoveryWorkflow` recognise an interrupted merge on the next launch.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBranchMergeOps.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcBranchMergeOps.java
skinparam packageStyle rectangle

rectangle "LvcBranchMergeOps.java" <<FileLevel>> as file_LvcBranchMergeOps {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcBranchMergeOps {
    component "LvcBranchMergeOps.java::<b>LvcBranchMergeOps()</b>" <<FunctionLevel>> as m_1
    component "LvcBranchMergeOps.java::<b>mergeBase()</b>" <<FunctionLevel>> as m_2
    component "LvcBranchMergeOps.java::<b>mergeBranch()</b>" <<FunctionLevel>> as m_3
    component "LvcBranchMergeOps.java::<b>writeMergeJournal()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "LvcBranchMergeResult()" as ext_8
cloud "LvcMergeConflictException()" as ext_10
cloud "LvcUserActionException()" as ext_5
cloud "commitFilePatternsWithParents()" as ext_14
cloud "debug()" as ext_6
cloud "hasUncommittedChanges()" as ext_3
cloud "merge()" as ext_11
cloud "next()" as ext_1
cloud "normalizeLocalBranchName()" as ext_2
cloud "of()" as ext_15
cloud "pruneChangedObjects()" as ext_13
cloud "readCommitManifest()" as ext_7
cloud "reset()" as ext_9
cloud "resolve()" as ext_4
cloud "write()" as ext_16
cloud "writeVersionedProjectFiles()" as ext_12

m_2 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> m_4
m_3 --> ext_9
m_3 <--> m_2
m_3 --> ext_10
m_3 --> ext_11
m_3 --> ext_12
m_3 --> ext_13
m_3 --> ext_14
m_3 --> ext_15
m_4 --> ext_16
m_4 --> ext_6
@enduml
```

PlantUML sources: [light theme](LvcBranchMergeOps_decomposition_light.puml) · [dark theme](LvcBranchMergeOps_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import java.io.IOException;
import java.nio.file.Path;
import java.util.List;
import java.util.Objects;
import javax.annotation.Nullable;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.api.ResetCommand;
import org.eclipse.jgit.api.errors.GitAPIException;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Ref;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import org.eclipse.jgit.revwalk.filter.RevFilter;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcPlayerIdentity;
import me.arnavpmr.lvc.LvcUserActionException;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.storage.LvcHashIndexCodec;
import me.arnavpmr.lvc.storage.LvcRepository;
import me.arnavpmr.lvc.storage.LvcSemanticObjectPruner;
import me.arnavpmr.lvc.task.LvcOperationJournal;
```

- JGit API (`Git`, `ResetCommand`, `GitAPIException`)  -  opening the repository and hard-resetting the branch for the fast-forward case.
- JGit model (`Constants`, `ObjectId`, `Ref`, `Repository`, `RevCommit`, `RevWalk`, `RevFilter`)  -  ref lookups, commit resolution, ancestry checks and merge-base computation.
- Gitmatica storage (`LvcSemanticRepository`, `LvcRepository`, `LvcSemanticObjectPruner`, `LvcChunkStore`, `LvcHashIndexCodec`, `LvcManifest`)  -  reading commit manifests, materializing merged files, deleting unreferenced objects, and building the commit with explicit parents.
- Gitmatica core (`LvcDiagnostics`, `LvcPlayerIdentity`, `LvcUserActionException`)  -  debug tracing, commit identity, and the typed `MISSING_HEAD` failure.
- Task/Java (`LvcOperationJournal`, `IOException`, `Path`, `List`, `Objects`, `javax.annotation.Nullable`)  -  crash recovery journal, checked I/O, null checks and the nullable resolution parameter.

---

## 3. Class Declaration

```java
public final class LvcBranchMergeOps
{
```

`public final` with a private constructor: a static operations facade, public only because the `me.arnavpmr.lvc.gui` workflows and the integration tests call `mergeBranch` across package boundaries.

---

## 4. Constructor

```java
private LvcBranchMergeOps()
```

Empty private constructor; the class holds no state and exists purely as a namespace for the static merge operations.

---

## 5. `mergeBranch()` (no conflict resolution)

```java
public static LvcBranchMergeResult mergeBranch(Path repositoryDirectory, String sourceBranch,
                                               LvcPlayerIdentity player) throws IOException, GitAPIException
```

Trivial forwarder to the four-argument overload with `conflictResolution == null`. The `null` is meaningful: `LvcSemanticMergeEngine` treats it as "do not choose", so the first conflicting manifest, site or chunk raises `LvcMergeConflictException` before any file is written.

---

## 6. `mergeBranch()` (with conflict resolution)

```java
public static LvcBranchMergeResult mergeBranch(Path repositoryDirectory, String sourceBranch,
                                               LvcPlayerIdentity player,
                                               @Nullable LvcBranchMergeConflictResolution conflictResolution) throws IOException, GitAPIException
```

1. `Objects.requireNonNull` on `repositoryDirectory` and `player`, then `LvcGitBranchOps.normalizeLocalBranchName(sourceBranch)` trims the name, strips a leading `refs/heads/` and rejects a blank result.
2. A single try-with-resources opens `Git.open(repositoryDirectory.toFile())` and a `RevWalk` on its repository, so both are closed on every exit path including the throwing ones.
3. `repository.getFullBranch()` must start with `Constants.R_HEADS`; otherwise `IOException("Cannot merge while HEAD is detached")`. The target short name is the ref name minus that prefix.
4. In order: a self-merge is `IllegalArgumentException("Cannot merge a branch into itself")`, a missing `repository.exactRef("refs/heads/" + source)` is `IllegalArgumentException("Branch does not exist: ...")`, and `LvcGitBranchOps.hasUncommittedChanges(repositoryDirectory)` (which opens a second `Git` handle) is `IOException("Commit or discard changes before merging")`.
5. `HEAD^{commit}` and `refs/heads/<source>^{commit}` are resolved. A null HEAD is reported as `LvcUserActionException(LvcUserActionException.Reason.MISSING_HEAD)`; a null source tip as `IOException("Branch has no commit: ...")`. Both are then parsed with the shared `RevWalk` and logged.
6. `revWalk.isMergedInto(sourceCommit, currentCommit)` means the source is already contained in the target: the current manifest is read with `LvcSemanticRepository.readCommitManifest` and an `UP_TO_DATE` result is returned with `commitId` and `previousHead` both set to the current commit and `mergedChunks` 0.
7. `revWalk.isMergedInto(currentCommit, sourceCommit)` means a fast-forward is possible: a journal entry is written with phase `LvcOperationJournal.PHASE_MERGE_GIT` and a null target commit, then `git.reset().setMode(ResetCommand.ResetType.HARD).setRef(sourceCommit.getName())` moves the working tree, then a second entry with phase `"restore"` records the new tip. The source manifest is read and a `FAST_FORWARD` result returned with `previousHead` set to the old HEAD.
8. Otherwise the merge base is computed by `mergeBase` (a null base becomes `LvcMergeConflictException` with reason `NO_MERGE_BASE`), the current manifest is read, and `LvcSemanticMergeEngine.merge` merges the three manifests with the caller's `conflictResolution`. Only after that returns does the method journal `merge_git`, write `LvcSemanticRepository.writeVersionedProjectFiles`, prune with `LvcSemanticObjectPruner.pruneChangedObjects(repositoryDirectory, currentManifest, semanticMerge.manifest())` and commit `[lvc.json, indexes, objects]` with parents `[currentCommit, sourceCommit]`, message `Merge branch '<source>' into <target>` and `allowEmpty = true`.
9. A null commit from `LvcRepository.commitFilePatternsWithParents` is `IOException("Failed to create LVC merge commit")`; otherwise the journal is rewritten with phase `"restore"` and the merge commit id, and a `MERGED` result carries the merged region count and `semanticMerge.mergedChunks()`.

The journal entry deliberately stays on disk after the method returns: the follow-up `LvcSemanticDiscardTask` created by `LvcMergeWorkflow` with operation `MERGE` performs the world restore and deletes it. When a conflict is thrown, no journal entry has been written yet, so the repository is still in its pre-merge state.

---

## 7. `writeMergeJournal()`

```java
private static void writeMergeJournal(Path repositoryDirectory, @Nullable String targetCommit,
                                      String targetBranch, String sourceBranch, String previousHead,
                                      String phase) throws IOException
```

Thin wrapper over `LvcOperationJournal.write(repositoryDirectory, LvcOperationJournal.Operation.MERGE, targetCommit, targetBranch, sourceBranch, previousHead, phase)` that additionally emits a debug line with the repository, phase, target commit, source branch and previous HEAD. It exists to keep the two call sites (before the working-tree change and after the new tip is known) identical. `targetCommit` is null for the first call because the merge commit does not exist yet; the `IOException` from a failed journal write propagates, and for the first call that means the merge stops before any repository state changed.

---

## 8. `mergeBase()`

```java
@Nullable
private static RevCommit mergeBase(Repository repository, RevCommit currentCommit, RevCommit sourceCommit) throws IOException
```

Creates a second, short-lived `RevWalk` because the outer walk is being used for the ancestry checks and merge-base computation needs its own filter state. It sets `RevFilter.MERGE_BASE`, re-parses both commits from their ids, marks both as starts and returns the first commit produced, or `null` when the histories share no ancestor. The caller maps `null` to `LvcMergeConflictException.Reason.NO_MERGE_BASE`, since a semantic three-way merge is impossible without a base manifest.
