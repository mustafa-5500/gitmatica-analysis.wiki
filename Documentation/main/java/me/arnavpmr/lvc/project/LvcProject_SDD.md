# LvcProject — Software Detailed Design

> **API Documentation:** [LvcProject.md](./LvcProject.md)  
> **Source File:** [LvcProject.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/project/LvcProject.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

`LvcProject` is the currency exchanged between the project catalog and the project browser: `LvcProjectCatalog.listProjects` returns a `List<LvcProject>`, the browser holds the selected instance in a field and creates one on demand from a `DirectoryEntry`, and `LvcProjectCatalog.summarize` consumes the `directory()` component to open the repository. The record is immutable and holds no open handles, so the browser can keep the same instance in GUI state across frames without lifecycle management. Its only caller obligation is that `directory` points at the repository the name describes; nothing in the record enforces that.

---

## 1. Overview

`LvcProject` is the minimal project identity used by the project-management UI: a human-readable name paired with the filesystem location of the LVC repository. It exists so listing, selection, and summarization code can exchange one value instead of separate strings and paths, and so the record's generated accessors and value equality line up with how callers use it -- the integration tests, for example, compare both `name()` and `directory()` of the entries returned by `LvcProjectCatalog.listProjects`.

The type is deliberately passive. The implicit canonical constructor stores the two references unchanged: it does not trim the name, normalize the path, resolve it against the game directory, or verify that the directory exists or contains a `.git` directory. Those rules live upstream in `LvcProjectPaths` (which builds and confines repository paths) and in `LvcProjectCatalog.isProjectRepository` (which filters listing candidates). A `LvcProject` therefore represents a project the caller has already validated, and `LvcProjectCatalog.summarize` re-normalizes the path before opening it.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProject.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/project/LvcProject.java
skinparam packageStyle rectangle

rectangle "LvcProject.java" <<FileLevel>> as file_LvcProject {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProject {
    component "LvcProject.java::<b>LvcProject()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcProject_decomposition_light.puml) · [dark theme](LvcProject_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.project;
```

```java
import java.nio.file.Path;
```

- `java.nio.file.Path`  -  the repository-location component type.

The record has no Minecraft, JGit, or Litematica dependency, so it can be created and compared in headless integration tests as well as in the GUI.

---

## 3. Class Declaration

```java
public record LvcProject(String name, Path directory)
{
```

A public record with two components: it is implicitly final, and the compiler generates private final fields, the `name()` and `directory()` accessors, and value-based `equals`, `hashCode`, and `toString`. It declares no constructor, no methods, no interfaces, and no annotations; construction is the compiler-generated canonical constructor, which performs no validation.

---

## 4. Instance Fields

```java
private final String name;
private final Path directory;
```

| Field | Type | Description |
|-------|------|-------------|
| `name` | `String` | Project display name, usually the repository directory's file name; stored verbatim and never mutated. Not checked for `null` or blankness. |
| `directory` | `Path` | Repository working-tree path as supplied by the catalog or browser; stored verbatim, not normalized or existence-checked, never mutated. |

Both fields are record components; the record has no derived or cached state, and the two references are exactly the values passed to the canonical constructor.
