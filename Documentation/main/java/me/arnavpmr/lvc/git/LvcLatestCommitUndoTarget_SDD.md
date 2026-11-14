# LvcLatestCommitUndoTarget — Software Detailed Design

> **API Documentation:** [LvcLatestCommitUndoTarget.md](./LvcLatestCommitUndoTarget.md)  
> **Source File:** [LvcLatestCommitUndoTarget.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcLatestCommitUndoTarget.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `shortCommitId()`](#5-shortcommitid)
- [6. `shortParentCommitId()`](#6-shortparentcommitid)
- [7. `shortCommit()`](#7-shortcommit)


## Usage

The record is the plan for a "delete latest version" operation, produced by `LvcGitUndoOps.latestCommitUndoTarget(Path)` and by the private overload used inside `LvcGitUndoOps.undoLatestCommit`. Both callers run on the client thread, and the public overload opens and closes its own `Git` and `RevWalk`, so the returned value is a self-contained string snapshot rather than a live repository view. `LvcVersionDeleteWorkflow` uses it on the remote path to obtain the branch to edit and the parent commit to reset to; on the local path `LvcGitUndoOps` consumes it and copies the same three components into a `LvcLatestCommitUndoResult` after the reset succeeds. The record itself is immutable and holds no thread-affine state.

---

## 1. Overview

Deleting a version requires knowing, before anything is modified, which commit would be dropped, where the branch would move, and which branch is involved - the local reset needs all three, and the remote path needs the last two to send to the server. This record is that pre-flight answer, so the GUI can show and use the target without the mutation logic having run yet.

Construction is guarded by `LvcGitUndoOps`, not by the record. The private helper first calls `LvcGitBranchOps.currentBranch`, which rejects a detached HEAD with `IOException("LVC repository is not on a local branch")` and yields the full ref name that the helper shortens by stripping `Constants.R_HEADS`. It then resolves HEAD through `LvcGitBranchOps.resolveHeadCommitId`; when that returns `null` it throws `IOException("Create the first version before deleting a version")`. The parsed HEAD commit must have at least one parent, otherwise `IOException("Cannot delete the only version")` is thrown, so a target never describes removing the root commit. Finally it parses the first parent, so both ids in the record refer to commits that exist in the object database at construction time.

The record's value is a snapshot: it records the parent *id*, and `LvcGitUndoOps.undoLatestCommit` resets to that id, so the reset is pinned to what was displayed even if the branch advances between planning and execution. Its shape is identical to `LvcLatestCommitUndoResult`, including a duplicated private `shortCommit` helper; the two types stay separate so that "planned" and "performed" cannot be confused at a call site, and nothing enforces the non-null components - a hand-built instance can violate every invariant the factory maintains.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcLatestCommitUndoTarget.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcLatestCommitUndoTarget.java
skinparam packageStyle rectangle

rectangle "LvcLatestCommitUndoTarget.java" <<FileLevel>> as file_LvcLatestCommitUndoTarget {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcLatestCommitUndoTarget {
    component "LvcLatestCommitUndoTarget.java::<b>LvcLatestCommitUndoTarget()</b>" <<FunctionLevel>> as m_1
    component "LvcLatestCommitUndoTarget.java::<b>shortCommit()</b>" <<FunctionLevel>> as m_2
    component "LvcLatestCommitUndoTarget.java::<b>shortCommitId()</b>" <<FunctionLevel>> as m_3
    component "LvcLatestCommitUndoTarget.java::<b>shortParentCommitId()</b>" <<FunctionLevel>> as m_4
  }
}

m_1 <--> m_3
m_1 <--> m_2
m_1 <--> m_4
m_3 <--> m_2
m_4 <--> m_2
@enduml
```

PlantUML sources: [light theme](LvcLatestCommitUndoTarget_decomposition_light.puml) · [dark theme](LvcLatestCommitUndoTarget_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

The file declares no imports: it uses only `java.lang` types (`String`, `Math`).

---

## 3. Class Declaration

```java
public record LvcLatestCommitUndoTarget(String commitId, String parentCommitId, String branchName)
{
```

A public record, so it is implicitly final with private final fields, canonical accessors, value-based `equals`/`hashCode`/`toString`, and an implicit canonical constructor. No explicit constructor, validation block, or nullability annotation is declared.

---

## 4. Instance Fields

```java
private final String commitId;
private final String parentCommitId;
private final String branchName;
```

| Field | Type | Description |
|-------|------|-------------|
| `commitId` | `String` | Full SHA-1 of the commit a reset would remove; HEAD's object name at planning time. |
| `parentCommitId` | `String` | Full SHA-1 of that commit's first parent, the reset destination. |
| `branchName` | `String` | Short name of the current local branch, with `refs/heads/` removed. |

All three are assigned once by the canonical constructor and never mutated.

---

## 5. `shortCommitId()`

```java
public String shortCommitId()
```

Calls `shortCommit(this.commitId)` and returns the abbreviated removed-commit id, recomputing it on every call. At this revision no in-tree caller reads it: the delete flow uses the history entry's `shortId()` for its messages and passes the full `parentCommitId()` wherever a revision string is needed. A null component fails with `NullPointerException` rather than returning a fallback value.

---

## 6. `shortParentCommitId()`

```java
public String shortParentCommitId()
```

Calls `shortCommit(this.parentCommitId)` and returns the abbreviated reset destination. It is the symmetric accessor to `shortCommitId()` and, like it, has no in-tree caller at this revision - the remote-delete path passes the full `parentCommitId()` because the server resolves it as a revision. No other member depends on it.

---

## 7. `shortCommit()`

```java
private static String shortCommit(String commitId)
```

Implements the shared truncation: `commitId.substring(0, Math.min(8, commitId.length()))`. The `min` guard keeps short inputs safe - a seven-character id is returned whole and an empty string returns an empty string - while longer ids are cut to eight characters. It performs no hex validation, appends no ellipsis, handles no null, and is duplicated verbatim in `LvcLatestCommitUndoResult`, so a change to the abbreviation length has to be made in both records.
