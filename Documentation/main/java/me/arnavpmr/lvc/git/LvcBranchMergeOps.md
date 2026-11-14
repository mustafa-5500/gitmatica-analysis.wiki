# LvcBranchMergeOps

> **Software Detailed Documentation:** [LvcBranchMergeOps_SDD.md](./LvcBranchMergeOps_SDD.md)  
> **Source File:** [LvcBranchMergeOps.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcBranchMergeOps.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcBranchMergeOps (Constructor)](#lvcbranchmergeops-constructor)
- [mergeBranch (no conflict resolution)](#mergebranch-no-conflict-resolution)
- [mergeBranch (with conflict resolution)](#mergebranch-with-conflict-resolution)
- [writeMergeJournal](#writemergejournal)
- [mergeBase](#mergebase)
- [See Also](#see-also)


## Usage

`LvcBranchMergeOps` is the static entry point for merging one local LVC branch into the branch that is currently checked out. `LvcMergeWorkflow` calls it after its semantic scan reports no unsaved and no unloaded tracked chunks, so the repository is expected to be on a local branch with a clean working tree; the class still re-checks both conditions and fails instead of guessing. A call is blocking JGit work over a real repository, and it either fast-forwards the working tree, creates a two-parent merge commit, or returns `UP_TO_DATE` without changing anything. Semantic conflicts are reported by exception rather than by a partial result, so callers must handle `LvcMergeConflictException` and re-run the merge with an explicit `LvcBranchMergeConflictResolution`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBranchMergeOps.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcBranchMergeOps (Constructor)

### Signature
```java
private LvcBranchMergeOps()
```

### Description
Empty private constructor that makes the utility class non-instantiable; every operation is a static method.

### Parameters
None.

### Returns
`LvcBranchMergeOps` instance.

---

## mergeBranch (no conflict resolution)

### Signature
```java
public static LvcBranchMergeResult mergeBranch(Path repositoryDirectory, String sourceBranch,
                                               LvcPlayerIdentity player) throws IOException, GitAPIException
```

### Description
Convenience overload that forwards to `mergeBranch(Path, String, LvcPlayerIdentity, LvcBranchMergeConflictResolution)` with a `null` resolution. That `null` is the "abort on conflict" mode: any semantic conflict in manifest metadata, sites or chunk contents is thrown as `LvcMergeConflictException` instead of being resolved. No validation happens here; all checks live in the delegated overload.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC working directory that contains the Git repository to merge in. |
| `sourceBranch` | `String` | Existing local branch to merge from, as a short name or a `refs/heads/` ref. |
| `player` | [`LvcPlayerIdentity`](../LvcPlayerIdentity.md) | Author/committer recorded on a created merge commit. |

### Returns
`LvcBranchMergeResult` - the outcome, with status `UP_TO_DATE`, `FAST_FORWARD` or `MERGED`.

---

## mergeBranch (with conflict resolution)

### Signature
```java
public static LvcBranchMergeResult mergeBranch(Path repositoryDirectory, String sourceBranch,
                                               LvcPlayerIdentity player,
                                               @Nullable LvcBranchMergeConflictResolution conflictResolution) throws IOException, GitAPIException
```

### Description
Merges `sourceBranch` into the checked-out branch and reports which of the three outcomes happened. The method normalizes the source name, rejects a detached HEAD, a merge into itself, a missing source branch and uncommitted changes, then classifies the two commit tips with `RevWalk.isMergedInto`: `UP_TO_DATE` returns immediately, `FAST_FORWARD` hard-resets the branch to the source commit, and everything else runs `LvcSemanticMergeEngine.merge`, materializes the merged manifest through `LvcSemanticRepository.writeVersionedProjectFiles`, deletes the chunk objects the merge left unreferenced and commits with both tips as parents. `LvcOperationJournal` merge entries are written before the reset and around the commit so an interrupted merge is detectable. Failures are an `IllegalArgumentException` for unusable branch arguments, `LvcUserActionException` with reason `MISSING_HEAD` when the branch has no commits, `LvcMergeConflictException` when no semantic merge can be produced, and `IOException`/`GitAPIException` for repository and JGit errors; a detected conflict is raised before anything is written.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC working directory containing the Git repository; must not be null. |
| `sourceBranch` | `String` | Branch to merge from; trimmed and stripped of the `refs/heads/` prefix, must exist as a local branch. |
| `player` | [`LvcPlayerIdentity`](../LvcPlayerIdentity.md) | Author/committer recorded on a created merge commit. |
| `conflictResolution` | [`LvcBranchMergeConflictResolution`](LvcBranchMergeConflictResolution.md) | Policy applied to conflicting metadata, sites and chunks: `BASE`, `INCOMING` or `YOURS`; `null` propagates the conflict. |

### Returns
`LvcBranchMergeResult` - status, target and source branch names, the resulting commit id (`previousHead()` is always the pre-merge HEAD), the total region count of the resulting manifest, and the number of chunks rewritten by the semantic merge (0 for up-to-date and fast-forward).

---

## writeMergeJournal

### Signature
```java
private static void writeMergeJournal(Path repositoryDirectory, @Nullable String targetCommit,
                                      String targetBranch, String sourceBranch, String previousHead,
                                      String phase) throws IOException
```

### Description
Writes a `LvcOperationJournal.Operation.MERGE` entry through `LvcOperationJournal.write(...)`, then logs a debug line naming the repository, phase, target commit, source branch and previous HEAD. It is called with `LvcOperationJournal.PHASE_MERGE_GIT` and a `null` target commit before the working tree is touched, and again with phase `"restore"` once the new tip is known. A failure propagates as `IOException`; for the first call that means the merge aborts before any repository state changed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository whose journal file is written. |
| `targetCommit` | `String` | Commit the merge is heading for, or `null` while the merge commit does not exist yet. |
| `targetBranch` | `String` | Short name of the branch being merged into. |
| `sourceBranch` | `String` | Short name of the branch merged from. |
| `previousHead` | `String` | Commit id HEAD pointed at before the merge. |
| `phase` | `String` | Journal phase marker, e.g. `merge_git` or `restore`. |

### Returns
`void`

---

## mergeBase

### Signature
```java
@Nullable
private static RevCommit mergeBase(Repository repository, RevCommit currentCommit, RevCommit sourceCommit) throws IOException
```

### Description
Finds the common ancestor of the two branch tips with a dedicated `RevWalk` configured with `RevFilter.MERGE_BASE`; both commits are re-parsed and marked as starts, and only the first result is returned. A `null` result means the histories are unrelated, which the caller turns into `LvcMergeConflictException` with reason `NO_MERGE_BASE`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Repository used to create the temporary merge-base walk. |
| `currentCommit` | `RevCommit` | Tip of the checked-out branch. |
| `sourceCommit` | `RevCommit` | Tip of the branch being merged in. |

### Returns
`RevCommit` - the merge base, or `null` when the commits share no ancestor.

---

## See Also

- **Software Detailed Design:** [LvcBranchMergeOps_SDD.md](./LvcBranchMergeOps_SDD.md)
