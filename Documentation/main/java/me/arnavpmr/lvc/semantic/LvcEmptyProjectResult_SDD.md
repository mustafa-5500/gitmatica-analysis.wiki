# LvcEmptyProjectResult — Software Detailed Design

> **API Documentation:** [LvcEmptyProjectResult.md](./LvcEmptyProjectResult.md)  
> **Source File:** [LvcEmptyProjectResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcEmptyProjectResult.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

Produced by `LvcSemanticProjectOperations.createEmptyProject`, which normalizes the requested name, rejects an existing directory with `FileAlreadyExistsException`, creates the directory, and initializes an empty semantic repository through `LvcSemanticRepository.initEmptyProject`. The project browser consumes the result on the GUI thread immediately after creation to refresh its list, recreate its widgets and show the success message; the integration tests use it to inspect the new repository. The record performs no I/O and assumes the directory it names still exists.

---

## 1. Overview

Creating a project produces two values that the caller needs together: the on-disk repository directory, for follow-up repository operations and catalog refreshes, and the normalized project name, for user-facing messages and for matching the manifest. `createEmptyProject` computes both while doing the work — the name is normalized by `LvcProjectPaths.normalizeDisplayName` and the directory by `LvcProjectPaths.repositoryDirectory` — so returning them together avoids recomputing the normalization rule at every call site.

The type is a passive pair with no invariants of its own. `repositoryDirectory` is expected to be an existing directory that the creator has just made, and `projectName` is expected to be the non-blank name written into the manifest and the `main` site. Neither component is checked in the canonical constructor, because only the creating operation knows those preconditions; a caller that fabricates the record is responsible for them.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcEmptyProjectResult.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcEmptyProjectResult.java
skinparam packageStyle rectangle

rectangle "LvcEmptyProjectResult.java" <<FileLevel>> as file_LvcEmptyProjectResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcEmptyProjectResult {
    component "LvcEmptyProjectResult.java::<b>LvcEmptyProjectResult()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcEmptyProjectResult_decomposition_light.puml) · [dark theme](LvcEmptyProjectResult_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import java.nio.file.Path;
```

- `java.nio.file.Path`  -  type of the created repository directory component.

The record depends only on the JDK; it deliberately keeps no reference to the Git repository object or the manifest.

---

## 3. Class Declaration

```java
public record LvcEmptyProjectResult(Path repositoryDirectory, String projectName)
{
```

A `public` record with two components, implicitly final and implementing no interfaces. It declares no constructor or method, so both components are set and read through the implicit canonical constructor and accessors.

---

## 4. Instance Fields

```java
private final Path repositoryDirectory;
private final String projectName;
```

| Field | Type | Description |
|-------|------|-------------|
| `repositoryDirectory` | `Path` | Project repository directory created by `createEmptyProject`; expected to exist when read. |
| `projectName` | `String` | Normalized display name written to the manifest and used in success messages. |

The two fields are the private final fields generated for the record components; the accessors are implicit.
