# LvcGitBranchMetadata — Software Detailed Design

> **API Documentation:** [LvcGitBranchMetadata.md](./LvcGitBranchMetadata.md)  
> **Source File:** [LvcGitBranchMetadata.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitBranchMetadata.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `historyBranchRef()`](#6-historybranchref)
- [7. `pushBranchRef()`](#7-pushbranchref)
- [8. `configureRemoteTracking()`](#8-configureremotetracking)
- [9. `rememberCurrentBranch()`](#9-remembercurrentbranch)
- [10. `rememberBranchStart()`](#10-rememberbranchstart)
- [11. `clearBranchStart()`](#11-clearbranchstart)
- [12. `moveBranchMetadata()`](#12-movebranchmetadata)
- [13. `branchStartCommit()`](#13-branchstartcommit)
- [14. `rememberHistoryBranch()`](#14-rememberhistorybranch)
- [15. `isLocalBranch()`](#15-islocalbranch)


## Usage

`LvcGitBranchMetadata` sits between the Git operations and the repository's `StoredConfig`: `LvcGitBranchOps`, `LvcGitHistoryOps`, `LvcGitRemoteOps` and `LvcGitUndoOps` call it whenever they need to record or query which branch carries the LVC history and where a branch started. It is never constructed, and GUI code reaches it only through those operation classes. Calls happen on the client thread inside blocking JGit operations, and because every mutator ends in `config.save()` (a synchronous write of `.git/config`) the class must not be used concurrently with another writer of the same repository.

---

## 1. Overview

Gitmatica can leave the repository on a detached HEAD: checking out an old version by commit id (`LvcGitBranchOps.checkoutCommitToWorkingTree`) moves `HEAD` to a commit instead of a branch. The version history still belongs to a branch, so the mod needs to remember it independently of `HEAD`. `LvcGitBranchMetadata` keeps that memory in the `lvc` section of `.git/config` under `historyBranch`, and it falls back through the current branch, the configured value, `refs/heads/main` and the first local branch so a repository created elsewhere still resolves.

The second responsibility is branch provenance: `[lvcBranchStart "<branch>"] commit` records where a branch was created so `LvcGitHistoryOps` can bound the history view, and the value is migrated or removed when a branch is renamed or deleted. The invariants are that a recorded history branch is always a resolvable local branch when one exists, that `HEAD` is only reported when the repository genuinely has no local branch, and that every value written here is checked before writing so unrelated operations do not rewrite `.git/config` on each call. All errors surface as `IOException` from JGit's config or ref database.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitBranchMetadata.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcGitBranchMetadata.java
skinparam packageStyle rectangle

rectangle "LvcGitBranchMetadata.java" <<FileLevel>> as file_LvcGitBranchMetadata {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGitBranchMetadata {
    component "LvcGitBranchMetadata.java::<b>LvcGitBranchMetadata()</b>" <<FunctionLevel>> as m_1
    component "LvcGitBranchMetadata.java::<b>branchStartCommit()</b>" <<FunctionLevel>> as m_2
    component "LvcGitBranchMetadata.java::<b>clearBranchStart()</b>" <<FunctionLevel>> as m_3
    component "LvcGitBranchMetadata.java::<b>configureRemoteTracking()</b>" <<FunctionLevel>> as m_4
    component "LvcGitBranchMetadata.java::<b>historyBranchRef()</b>" <<FunctionLevel>> as m_5
    component "LvcGitBranchMetadata.java::<b>isLocalBranch()</b>" <<FunctionLevel>> as m_6
    component "LvcGitBranchMetadata.java::<b>moveBranchMetadata()</b>" <<FunctionLevel>> as m_7
    component "LvcGitBranchMetadata.java::<b>pushBranchRef()</b>" <<FunctionLevel>> as m_8
    component "LvcGitBranchMetadata.java::<b>rememberBranchStart()</b>" <<FunctionLevel>> as m_9
    component "LvcGitBranchMetadata.java::<b>rememberCurrentBranch()</b>" <<FunctionLevel>> as m_10
    component "LvcGitBranchMetadata.java::<b>rememberHistoryBranch()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "resolve()" as ext_3
cloud "save()" as ext_1
cloud "setString()" as ext_2

m_3 --> ext_1
m_4 <--> m_5
m_4 <--> m_6
m_4 --> ext_2
m_5 <--> m_6
m_5 --> m_11
m_5 --> ext_3
m_7 <--> m_2
m_7 --> ext_2
m_7 --> ext_1
m_8 <--> m_5
m_8 <--> m_6
m_9 <--> m_2
m_9 --> ext_2
m_9 --> ext_1
m_10 <--> m_6
m_10 --> m_11
m_11 --> ext_2
m_11 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcGitBranchMetadata_decomposition_light.puml) · [dark theme](LvcGitBranchMetadata_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

```java
import java.io.IOException;
import java.util.List;
import javax.annotation.Nullable;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Ref;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.lib.StoredConfig;
```

- JGit repository model (`Constants`, `ObjectId`, `Ref`, `Repository`, `StoredConfig`)  -  ref-name constants, the stored start commit, local-branch enumeration through `getRefsByPrefix`, and the config object that is mutated.
- Java (`IOException`, `List`, `javax.annotation.Nullable`)  -  checked failures from JGit, the branch-list result, and the nullability of `getFullBranch()` and `branchStartCommit`.

---

## 3. Class Declaration

```java
final class LvcGitBranchMetadata
{
```

Package-private and `final` with a private constructor: the class is an internal helper of the `git` package, not part of the mod's public surface, and holds no instance state.

---

## 4. Instance Fields

```java
private static final String GIT_CONFIG_SECTION;
private static final String GIT_CONFIG_HISTORY_BRANCH_KEY;
private static final String GIT_CONFIG_BRANCH_START_SECTION;
private static final String GIT_CONFIG_BRANCH_START_KEY;
```

| Field | Type | Description |
|-------|------|-------------|
| `GIT_CONFIG_SECTION` | `String` | Section name `"lvc"`; holds repository-wide Gitmatica settings and is never written with a subsection. |
| `GIT_CONFIG_HISTORY_BRANCH_KEY` | `String` | Key `"historyBranch"` inside `[lvc]`; normally holds a full ref name and is read back by `historyBranchRef` and `moveBranchMetadata`. |
| `GIT_CONFIG_BRANCH_START_SECTION` | `String` | Section name `"lvcBranchStart"`; each short branch name becomes its own subsection. |
| `GIT_CONFIG_BRANCH_START_KEY` | `String` | Key `"commit"` inside `[lvcBranchStart "<branch>"]`; the value is `ObjectId.name()` of the commit the branch was created from. |

---

## 5. Constructor

```java
private LvcGitBranchMetadata()
```

Empty private constructor; all behaviour is static and no instance is ever needed.

---

## 6. `historyBranchRef()`

```java
static String historyBranchRef(Repository repository) throws IOException
```

Resolves the branch that owns the LVC history in four steps. If `getFullBranch()` already names a local branch, that ref is remembered with `rememberHistoryBranch` and returned, which also keeps the config in sync after an ordinary checkout. Otherwise the configured `lvc.historyBranch` value is used when it is non-blank and `repository.resolve` finds it — this is the detached-HEAD path, and it deliberately does not rewrite the config. If that fails, `Constants.R_HEADS + LvcGitBranchOps.DEFAULT_BRANCH` (`refs/heads/main`) is tried when it resolves, then the first ref from `getRefsByPrefix(Constants.R_HEADS)`; both are remembered before being returned. When the repository has no local branch at all the method returns `Constants.HEAD` without writing, and `pushBranchRef` is what turns that into an error.

---

## 7. `pushBranchRef()`

```java
static String pushBranchRef(Repository repository) throws IOException
```

Calls `historyBranchRef` and accepts the result only when `isLocalBranch` is true, so a detached repository cannot push the ambiguous `HEAD` ref. A non-local result throws `IOException("LVC repository has no local branch to push")`, which `LvcGitRemoteOps.push` propagates to the GUI as a failed push.

---

## 8. `configureRemoteTracking()`

```java
static void configureRemoteTracking(Repository repository, StoredConfig config) throws IOException
```

Resolves the history branch and returns immediately when it is not a local branch, leaving the config untouched. For a local branch it derives the short name by stripping `Constants.R_HEADS` and writes `branch.<short>.remote = "origin"` plus `branch.<short>.merge = "refs/heads/<short>"` into the caller's `StoredConfig`. The method intentionally does not save: `LvcGitRemoteOps.setRemote` sets `remote.origin.url` and `remote.origin.fetch` on the same config object and persists everything with one `save()`, so a failure cannot leave a half-written remote configuration.

---

## 9. `rememberCurrentBranch()`

```java
static void rememberCurrentBranch(Repository repository) throws IOException
```

Re-reads `getFullBranch()` and records it through `rememberHistoryBranch` only when it names a local branch. It is the detach-safe variant used after checkouts (`LvcGitBranchOps`), after the undo reset (`LvcGitUndoOps`) and before checking out a raw commit id, where forcing a history branch would be wrong.

---

## 10. `rememberBranchStart()`

```java
static void rememberBranchStart(Repository repository, String branchName, ObjectId startCommit) throws IOException
```

Reads the stored start commit through `branchStartCommit` and compares it with `startCommit.name()`; only a difference triggers `config.setString(...)` followed by `config.save()`. The comparison keeps repeated branch-creation attempts from rewriting `.git/config`, and the save is the only place this method can fail.

---

## 11. `clearBranchStart()`

```java
static void clearBranchStart(Repository repository, String branchName) throws IOException
```

Removes the complete `[lvcBranchStart "<branchName>"]` section with `unsetSection` and saves. It is called by `LvcGitBranchOps.deleteBranch` after the ref is gone, so a later branch reusing the same name does not inherit a stale start commit.

---

## 12. `moveBranchMetadata()`

```java
static void moveBranchMetadata(Repository repository, String oldName, String newName) throws IOException
```

Migrates both pieces of metadata when a branch is renamed, in one config save. It captures the old start commit first, then unsets the `lvcBranchStart` sections for the new and the old name so a pre-existing entry for `newName` cannot survive, and re-inserts the captured commit under `newName` when it is non-null and non-blank. Finally, if `lvc.historyBranch` equals `refs/heads/<oldName>` it is rewritten to `refs/heads/<newName>`; if it points elsewhere it is left alone. `LvcGitBranchOps.renameBranch` calls this after the JGit rename succeeded, so a failure while saving leaves the ref renamed and the stored metadata still describing the old name.

---

## 13. `branchStartCommit()`

```java
@Nullable
static String branchStartCommit(Repository repository, String branchName)
```

Direct config read of `[lvcBranchStart "<branchName>"] commit`, returning `null` when the section or key is absent. It performs no validation and no caching: `LvcGitHistoryOps` resolves the returned id and only uses it when it is an ancestor of the branch tip.

---

## 14. `rememberHistoryBranch()`

```java
static void rememberHistoryBranch(Repository repository, String fullBranch) throws IOException
```

Writes `lvc.historyBranch` and saves, but only when the stored value differs from `fullBranch`, so repeated checkouts of the same branch produce no config writes. The caller is responsible for passing a full ref name; this method neither normalizes nor validates it.

---

## 15. `isLocalBranch()`

```java
private static boolean isLocalBranch(@Nullable String branch)
```

Single null-safe predicate: `branch != null && branch.startsWith(Constants.R_HEADS)`. It handles the `null` that `Repository.getFullBranch()` returns for an unborn or corrupt HEAD and rejects refs from other namespaces (`refs/tags/`, `refs/remotes/`) as well as raw commit ids.
