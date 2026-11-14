# LvcProjectSummary — Software Detailed Design

> **API Documentation:** [LvcProjectSummary.md](./LvcProjectSummary.md)  
> **Source File:** [LvcProjectSummary.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/project/LvcProjectSummary.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

`LvcProjectSummary` is the value returned by `LvcProjectCatalog.summarize` and stored in that class's `PROJECT_SUMMARY_CACHE`. The browser widget calls `summarize` from `onSelectionChange`, so the record is normally created on the client GUI thread, and the integration tests construct it indirectly through the same catalog call. It is a transient read model: nothing serializes it to disk, it holds no file handles, and every component is immutable, so it can be kept and rendered across frames without re-reading the repository.

---

## 1. Overview

The record exists to separate the expensive part of showing a project from the cheap part: `LvcProjectCatalog.summarize` performs the manifest read and the Git history walk, then hands the result to the UI as a small immutable tuple. That tuple contains exactly the three values the project browser needs for its info panel - the manifest name, the number of versions, and the tracking overlay origin - and deliberately omits the repository path, manifest object, and commit list.

The type declares no behavior and no invariants of its own. The producing code guarantees that `name` comes from a successfully decoded [`LvcManifest`](../model/LvcManifest.md), that `versionCount` is a non-negative commit count, and that `origin` is either a live tracking placement origin or `null`; the record neither validates nor copies those values. `origin` is annotated `@Nullable` to make the "project discovered but not currently loaded" state explicit at the type level.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectSummary.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/project/LvcProjectSummary.java
skinparam packageStyle rectangle

rectangle "LvcProjectSummary.java" <<FileLevel>> as file_LvcProjectSummary {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectSummary {
    component "LvcProjectSummary.java::<b>LvcProjectSummary()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcProjectSummary_decomposition_light.puml) · [dark theme](LvcProjectSummary_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.project;
```

```java
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
```

- `javax.annotation.Nullable`  -  marks the `origin` component as legitimately absent.
- `net.minecraft.core.BlockPos`  -  type of the tracking overlay origin.

The record depends only on the Minecraft position type and the nullability annotation; it does not import the catalog, Git or Litematica types that produce its values.

---

## 3. Class Declaration

```java
public record LvcProjectSummary(String name, int versionCount, @Nullable BlockPos origin)
{
```

A `public` record with three components and no implemented interfaces. It is implicitly final, the generated accessors `name()`, `versionCount()` and `origin()` are the only members, and there is no compact constructor, so the canonical constructor performs no validation, normalization or defensive copying.

---

## 4. Instance Fields

```java
private final String name;
private final int versionCount;
@Nullable private final BlockPos origin;
```

| Field | Type | Description |
|-------|------|-------------|
| `name` | `String` | Manifest display name of the project; read once by the catalog and never reassigned. |
| `versionCount` | `int` | Number of commits reachable from all local branches at summary time; a snapshot, not a live count. |
| `origin` | `@Nullable BlockPos` | Tracking placement origin at summary time, or `null` when no placement is attached. |

The three fields are the private final fields generated for the record components; the component accessors are implicit and no setter exists.
