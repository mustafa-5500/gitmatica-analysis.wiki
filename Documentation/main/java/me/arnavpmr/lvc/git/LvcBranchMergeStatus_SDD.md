# LvcBranchMergeStatus — Software Detailed Design

> **API Documentation:** [LvcBranchMergeStatus.md](./LvcBranchMergeStatus.md)  
> **Source File:** [LvcBranchMergeStatus.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcBranchMergeStatus.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

The value is set once per successful `LvcBranchMergeOps.mergeBranch` call and read by the merge workflow, either directly after the call returns or inside the world-restore task callback. It is an immutable enum constant, so holding it across the asynchronous restore scheduling is safe. Failed merges never produce a status at all: conflicts, a detached HEAD, a dirty working tree or a missing branch raise exceptions instead.

---

## 1. Overview

`LvcBranchMergeStatus` is the outcome tag of a branch merge. It exists so the UI and tests can distinguish the three structurally different results without re-deriving them from commit ids: a merge that had nothing to do, a merge that only moved a ref, and a merge that created a commit. Each constant implies a different set of guarantees about the accompanying [`LvcBranchMergeResult`](./LvcBranchMergeResult.md) fields, in particular which commit `commitId` names and whether `mergedChunks` can be non-zero.

The constants mirror the merge algorithm's decision order. `LvcBranchMergeOps` first asks whether the source commit is already merged into the current commit (`RevWalk.isMergedInto`), which yields `UP_TO_DATE`; then whether the current commit is merged into the source, which yields `FAST_FORWARD` and is implemented as `git reset --hard` to the source commit; otherwise it runs the three-way semantic merge and commits the result as a two-parent merge commit, yielding `MERGED`. There is deliberately no error constant — every failure is an exception — and no intermediate "in progress" state, because the journal, not this enum, tracks whether a merge was interrupted.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBranchMergeStatus.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcBranchMergeStatus.java
skinparam packageStyle rectangle

rectangle "LvcBranchMergeStatus.java" <<FileLevel>> as file_LvcBranchMergeStatus {
}

@enduml
```

PlantUML sources: [light theme](LvcBranchMergeStatus_decomposition_light.puml) · [dark theme](LvcBranchMergeStatus_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

The enum declares no imports; it is referenced by the merge result record in the same package.

---

## 3. Class Declaration

```java
public enum LvcBranchMergeStatus
{
```

A plain enum with three constants, no constructor, no fields and no methods beyond the generated `values()` and `valueOf(String)`.

---

## 4. Instance Fields

```java
UP_TO_DATE,
FAST_FORWARD,
MERGED
```

| Field | Type | Description |
|-------|------|-------------|
| `UP_TO_DATE` | `LvcBranchMergeStatus` | No ref moved and no commit was written; the target manifest is counted for the reported region total. |
| `FAST_FORWARD` | `LvcBranchMergeStatus` | The target ref was reset to the source commit; the source manifest supplies the reported region total. |
| `MERGED` | `LvcBranchMergeStatus` | A merge commit was written and the merged manifest supplies the reported region total and merged chunk count. |
