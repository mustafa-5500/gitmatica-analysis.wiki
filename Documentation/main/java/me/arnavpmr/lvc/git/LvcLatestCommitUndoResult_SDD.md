# LvcLatestCommitUndoResult — Software Detailed Design

> **API Documentation:** [LvcLatestCommitUndoResult.md](./LvcLatestCommitUndoResult.md)  
> **Source File:** [LvcLatestCommitUndoResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcLatestCommitUndoResult.java)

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

The record is the return value of both synchronous undo calls in `LvcGitUndoOps`. Production code uses `undoLatestCommitKeepChanges` from `LvcVersionDeleteWorkflow`, on the client thread, when the player deletes the latest version and chooses "keep changes"; `undoLatestCommitDeleteChanges` is currently exercised only by `LvcCheckoutUndoIntegrationTest`. `LvcGitUndoOps.undoLatestCommit` resolves the target, calls `git.reset()`, updates the remembered branch with `LvcGitBranchMetadata.rememberCurrentBranch`, and only then builds the result, so the object's existence means the reset already happened. Nothing mutates the instance afterwards and no thread-affine state is held; the GUI immediately consumes `shortCommitId()` for its success message and discards the value.

---

## 1. Overview

Deleting the latest LVC version is a `git reset` to the previous commit, and the GUI has to tell the player which version disappeared and where the branch now stands. This record is exactly that report: the reset target commit, the commit it was reset to, and the branch that moved. `LvcGitUndoOps` already had those three values as a `LvcLatestCommitUndoTarget` before performing the reset, and the result copies all three components into a new instance rather than returning the target, which keeps "planned" and "done" distinguishable to callers.

The record deliberately validates nothing and holds no repository handle. The ids come from `RevCommit.getName()` and the branch name from `Repository.getFullBranch()` with `Constants.R_HEADS` stripped, so they are canonical Git spellings rather than display strings; shortening is left to `shortCommitId()` and `shortParentCommitId()`, which both delegate to the same private helper. Because the components are plain `String`s, the value can be logged, compared, and formatted on any thread, and the record's value-based `equals` compares two results by commit ids rather than by identity.

Two invariants hold for instances created in production: all three components are non-null, and the operation succeeded. `LvcGitUndoOps` produces the record only after `git.reset()` and `LvcGitBranchMetadata.rememberCurrentBranch` returned without throwing, and it copies from a target whose ids were parsed from real `RevCommit`s, so a `GitAPIException` or `IOException` propagates instead of yielding a partially filled result. The type does not itself enforce either invariant: the implicit canonical constructor is public and accepts nulls, and `shortCommit` would fail with `NullPointerException` on such an instance. The three members are duplicated verbatim by `LvcLatestCommitUndoTarget`; no common interface or base type factors them out.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcLatestCommitUndoResult.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcLatestCommitUndoResult.java
skinparam packageStyle rectangle

rectangle "LvcLatestCommitUndoResult.java" <<FileLevel>> as file_LvcLatestCommitUndoResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcLatestCommitUndoResult {
    component "LvcLatestCommitUndoResult.java::<b>LvcLatestCommitUndoResult()</b>" <<FunctionLevel>> as m_1
    component "LvcLatestCommitUndoResult.java::<b>shortCommit()</b>" <<FunctionLevel>> as m_2
    component "LvcLatestCommitUndoResult.java::<b>shortCommitId()</b>" <<FunctionLevel>> as m_3
    component "LvcLatestCommitUndoResult.java::<b>shortParentCommitId()</b>" <<FunctionLevel>> as m_4
  }
}

m_1 <--> m_3
m_1 <--> m_2
m_1 <--> m_4
m_3 <--> m_2
m_4 <--> m_2
@enduml
```

PlantUML sources: [light theme](LvcLatestCommitUndoResult_decomposition_light.puml) · [dark theme](LvcLatestCommitUndoResult_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

The file declares no imports: every type it mentions is in `java.lang` (`String`, `Math`).

---

## 3. Class Declaration

```java
public record LvcLatestCommitUndoResult(String commitId, String parentCommitId, String branchName)
{
```

A public record, so it is implicitly final and gets private final fields, canonical accessors, value-based `equals`/`hashCode`/`toString`, and an implicit canonical constructor. No explicit constructor or validation block is declared, and the components carry no nullability annotations because the undo path guarantees values for all three.

---

## 4. Instance Fields

```java
private final String commitId;
private final String parentCommitId;
private final String branchName;
```

| Field | Type | Description |
|-------|------|-------------|
| `commitId` | `String` | Full SHA-1 of the removed commit, copied from the undo target before the reset. |
| `parentCommitId` | `String` | Full SHA-1 of the removed commit's first parent, the reset destination. |
| `branchName` | `String` | Short name of the branch that was reset, with `refs/heads/` removed. |

All three are assigned once by the canonical constructor and never mutated.

---

## 5. `shortCommitId()`

```java
public String shortCommitId()
```

Calls `shortCommit(this.commitId)` and returns its result unchanged; there is no caching, so each call recomputes the substring. It exists because the GUI success message wants a compact identifier, and it is the only member the production code currently calls - `LvcVersionDeleteWorkflow` passes the value to `LvcGuiMessages.show` with the `gitmatica.message.lvc_project.deleted_version_keep_changes` key. A null `commitId` fails here with `NullPointerException` rather than returning a fallback value.

---

## 6. `shortParentCommitId()`

```java
public String shortParentCommitId()
```

Calls `shortCommit(this.parentCommitId)` and returns the result, giving the abbreviated form of the commit the branch was reset to. It mirrors `shortCommitId()` because a message may want to name both the removed commit and its replacement; at this revision no in-tree caller reads it, and nothing else in the class depends on it.

---

## 7. `shortCommit()`

```java
private static String shortCommit(String commitId)
```

The shared truncation helper: `commitId.substring(0, Math.min(8, commitId.length()))`. Eight characters matches the abbreviation the GUI uses elsewhere, and the `min` guard makes short inputs safe - an empty string returns an empty string instead of throwing, and a seven-character id is returned whole. It does not validate hex characters, append an ellipsis, or handle null, so a null component fails at `substring` with `NullPointerException`. The identical method is declared in `LvcLatestCommitUndoTarget`, so the two records must be kept in sync by hand.
