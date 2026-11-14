# LvcBranchMergeResult — Software Detailed Design

> **API Documentation:** [LvcBranchMergeResult.md](./LvcBranchMergeResult.md)  
> **Source File:** [LvcBranchMergeResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcBranchMergeResult.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

Every successful `LvcBranchMergeOps.mergeBranch` call ends by building one of these records on the merge task's background thread and returning it to the merge workflow on the client side. The workflow then uses it twice: immediately, to decide between the up-to-date path and the restore path, and later, inside the restore task callback, to focus the new commit in the history list. The record holds only strings, an enum and two counters, so it can outlive the JGit repository handles that produced it without keeping a repository open.

---

## 1. Overview

`LvcBranchMergeResult` is the data contract between the Git-level merge code and the UI-level workflow. It answers three questions in one object: what kind of merge happened (`status`), which branches and commits were involved (`targetBranch`, `sourceBranch`, `commitId`, `previousHead`), and how large the result is (`regionCount`, `mergedChunks`). Keeping this as an immutable record avoids a family of overloads and lets the workflow pass a single value through restore scheduling, journal writing and diagnostics.

The record is created at the three exit points of `LvcBranchMergeOps.mergeBranch`, and the invariants tying the fields together come from those points rather than from the record itself. For `UP_TO_DATE`, `commitId` and `previousHead` both name the unchanged target head and `mergedChunks` is `0`. For `FAST_FORWARD`, `commitId` is the source tip that the target ref was reset to and `previousHead` is the old target head. For `MERGED`, `commitId` is the new merge commit and `previousHead` is the target head before the merge commit was written; `mergedChunks` comes from the semantic merge engine. `regionCount` is always derived by summing `regions().size()` over the sites of the manifest that is current after the merge, so it measures the resulting workspace, not the size of the change. The record performs no validation, and `previousHead` is the only nullable component.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBranchMergeResult.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcBranchMergeResult.java
skinparam packageStyle rectangle

rectangle "LvcBranchMergeResult.java" <<FileLevel>> as file_LvcBranchMergeResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcBranchMergeResult {
    component "LvcBranchMergeResult.java::<b>LvcBranchMergeResult()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcBranchMergeResult_decomposition_light.puml) · [dark theme](LvcBranchMergeResult_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

```java
import javax.annotation.Nullable;
```

- `javax.annotation.Nullable`  -  marks the `previousHead` component as possibly absent for readers and tooling.

The record has no dependency on JGit types: it stores plain ids and names, which is what makes it safe to hand to the GUI layer.

---

## 3. Class Declaration

```java
public record LvcBranchMergeResult(LvcBranchMergeStatus status, String targetBranch, String sourceBranch,
                                   String commitId, @Nullable String previousHead, int regionCount, int mergedChunks)
{
```

A `public` record, therefore implicitly `final` and extending `java.lang.Record`. The compact header is the complete API: accessors, `equals`, `hashCode` and `toString` are generated, no canonical constructor is written, and no extra methods are declared, so there is no validation or normalization layer between producer and consumer.

---

## 4. Instance Fields

```java
LvcBranchMergeStatus status;
String targetBranch;
String sourceBranch;
String commitId;
@Nullable String previousHead;
int regionCount;
int mergedChunks;
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | `LvcBranchMergeStatus` | Merge classification set by the exit point that built the record; drives caller messaging and whether a restore is scheduled. |
| `targetBranch` | `String` | Short name of the checked-out branch, sliced off `repository.getFullBranch()` after the detached-HEAD check in `mergeBranch`. |
| `sourceBranch` | `String` | Normalized source branch name produced by `LvcGitBranchOps.normalizeLocalBranchName`; never carries the `refs/heads/` prefix. |
| `commitId` | `String` | Resulting head id: unchanged target head, source tip or merge commit, depending on `status`. |
| `previousHead` | `@Nullable String` | Pre-merge target head used as the rollback anchor by the remote apply and recovery journal; nullable by contract. |
| `regionCount` | `int` | Sum of region counts over the sites of the post-merge manifest; informational, not a change count. |
| `mergedChunks` | `int` | Chunks counted by `LvcSemanticMergeEngine` as content-merged; zero on the two ref-only outcomes. |
