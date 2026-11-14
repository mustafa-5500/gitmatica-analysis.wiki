# LvcUpdateAreasResult — Software Detailed Design

> **API Documentation:** [LvcUpdateAreasResult.md](./LvcUpdateAreasResult.md)  
> **Source File:** [LvcUpdateAreasResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcUpdateAreasResult.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

`LvcSemanticProjectOperations.updateSemanticAreas` returns this record after re-capturing the active site with a region set derived from an `AreaSelection` and committing the updated manifest, hash indexes and chunk objects. The operation runs on the caller thread, resolves the semantic capture world and the active site, then delegates the capture and commit to `LvcCapturePublishCommitFlow.updateActiveSiteAreas`. The record is immutable; callers use it to report or log the resulting commit and region count, and it holds no repository handle besides the JGit commit it carries.

---

## 1. Overview

`LvcUpdateAreasResult` bundles the two facts a caller of update-areas needs from `LvcSemanticRepository.CommitResult`: which commit was created, if any, and how many sub-regions the active site now declares. The count comes from `result.manifest().site(activeSite.siteId()).regions().size()` after the update, so it reflects the whole updated region set rather than a delta. Keeping the count here avoids a second manifest read by callers that want to report the new area layout.

The `commit` component is nullable for the same reason `LvcSemanticRepository.CommitResult.commit()` is: `LvcRepository.commitFilePatterns` returns `null` when the filtered paths are clean, and update-areas can legitimately produce no repository change when the region set and captured content are unchanged. The annotation documents that contract; consumers that need the commit id must check for null first.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcUpdateAreasResult.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcUpdateAreasResult.java
skinparam packageStyle rectangle

rectangle "LvcUpdateAreasResult.java" <<FileLevel>> as file_LvcUpdateAreasResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcUpdateAreasResult {
    component "LvcUpdateAreasResult.java::<b>LvcUpdateAreasResult()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcUpdateAreasResult_decomposition_light.puml) · [dark theme](LvcUpdateAreasResult_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import javax.annotation.Nullable;
import org.eclipse.jgit.revwalk.RevCommit;
```

- `javax.annotation.Nullable`  -  marks the `commit` component as possibly null.
- `org.eclipse.jgit.revwalk.RevCommit`  -  JGit commit object exposed to callers that need the commit id or metadata.

The record couples the semantic result layer to JGit only through the public commit type; it does not open repositories or walk history.

---

## 3. Class Declaration

```java
public record LvcUpdateAreasResult(@Nullable RevCommit commit, int regionCount)
{
```

A `public` record with two components, implicitly final and implementing no interfaces. It declares no constructor or method: construction and access go through the implicit canonical constructor and the implicit `commit()` / `regionCount()` accessors.

---

## 4. Instance Fields

```java
private final @Nullable RevCommit commit;
private final int regionCount;
```

| Field | Type | Description |
|-------|------|-------------|
| `commit` | `@Nullable RevCommit` | Commit created for the updated areas, or `null` when nothing was committed. |
| `regionCount` | `int` | Number of sub-regions in the active site's manifest after the update. |

The two fields are the private final fields generated for the record components; the accessors are implicit.
