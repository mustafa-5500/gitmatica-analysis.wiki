# LvcBranchMergeConflictResolution — Software Detailed Design

> **API Documentation:** [LvcBranchMergeConflictResolution.md](./LvcBranchMergeConflictResolution.md)  
> **Source File:** [LvcBranchMergeConflictResolution.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcBranchMergeConflictResolution.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

A constant is selected in the merge-conflict dialog when [`LvcBranchMergeOps`](./LvcBranchMergeOps.md) reports an unresolvable conflict, then travels through the merge workflow into `LvcBranchMergeOps.mergeBranch(..., @Nullable LvcBranchMergeConflictResolution)` and on to the semantic merge engine, which runs on a background task thread. Because the value is an immutable enum constant rather than a mutable flag, it can cross that thread boundary safely, and the same merge can be retried with a different constant without extra state. `null` is the distinct "no decision yet" state used by the three-argument merge overload.

---

## 1. Overview

`LvcBranchMergeConflictResolution` exists so the conflict dialog and the merge engine share one closed vocabulary for "which side wins". It keeps the engine on a single exhaustive `switch` instead of a set of booleans, and it prevents the UI from expressing combinations that the engine cannot honour. The constants identify the three commits of a three-way merge: `BASE` the merge base, `INCOMING` the source branch, and `YOURS` the currently checked-out target branch.

When a resolution is supplied, it is consulted at every conflict site the engine has: manifest metadata (`chooseManifestMetadata`), site addition and deletion (`resolvedSite`), chunk addition, deletion and shape mismatch (`resolveChunkRef`), and individual block payloads (`choosePayload`). For chunks whose tracked content genuinely diverged, `chooseEntityPayload` also takes the hidden entity payload from the selected side in one go. Before the chosen side's objects are referenced, the engine materialises them into the repository through `LvcMergeObjectResolver.ensureObject` or `ensureSiteObjects`, so the selection never points at an object that is absent locally. Integration fixtures encode the side mapping directly: `BASE` produces the base block state, `INCOMING` the source branch state and `YOURS` the target branch state, while a non-conflicting edit from the other branch is still merged into the result.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBranchMergeConflictResolution.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcBranchMergeConflictResolution.java
skinparam packageStyle rectangle

rectangle "LvcBranchMergeConflictResolution.java" <<FileLevel>> as file_LvcBranchMergeConflictResolution {
}

@enduml
```

PlantUML sources: [light theme](LvcBranchMergeConflictResolution_decomposition_light.puml) · [dark theme](LvcBranchMergeConflictResolution_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

The enum declares no imports; it has no dependencies beyond the language itself and sits in the same package as the merge engine that consumes it.

---

## 3. Class Declaration

```java
public enum LvcBranchMergeConflictResolution
{
```

A plain three-constant enum with no constructor, fields or methods: the only generated members are `values()` and `valueOf(String)`, and the declaration order matches the button order presented by the conflict dialog.

---

## 4. Instance Fields

```java
BASE,
INCOMING,
YOURS
```

| Field | Type | Description |
|-------|------|-------------|
| `BASE` | `LvcBranchMergeConflictResolution` | Selects the merge-base commit's content for every conflict; the base objects are materialised into the repository before use. |
| `INCOMING` | `LvcBranchMergeConflictResolution` | Selects the source branch's content for every conflict, matching the blocks the incoming branch committed. |
| `YOURS` | `LvcBranchMergeConflictResolution` | Selects the currently checked-out target branch's content for every conflict. |
