# LvcProjectCreationResult — Software Detailed Design

> **API Documentation:** [LvcProjectCreationResult.md](./LvcProjectCreationResult.md)  
> **Source File:** [LvcProjectCreationResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcProjectCreationResult.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

The record is the terminal value of project creation. In the GUI path, [`LvcSemanticInitProjectTask`](../task/LvcSemanticInitProjectTask.md) runs capture, object publish and commit across several task steps and calls `result()` only after the COMMIT phase set `committed`; that `result()` cleans the staging store, deletes the operation journal, seeds the tracking overlay origin and returns this record. `LvcCreateProjectAction` consumes it on the task-callback thread to open `GuiLvcProjectManager` and post the success message, then drops it. The synchronous [`LvcSemanticProjectOperations`](./LvcSemanticProjectOperations.md).`createProject` produces the same pair directly on the calling thread. The record holds no world, repository handle or mutable state, so it can cross threads freely.

---

## 1. Overview

Project creation has two entry points that must report the same thing. `LvcSemanticProjectOperations.createProject` performs the work inline, while `LvcSemanticInitProjectTask` spreads it over capture, publish and commit phases; both end with a repository directory and one commit containing the manifest plus the captured chunk objects, and both call `LvcTrackingOverlayService.seedTrackingOverlayOrigin` with the placement before returning. This record is the shared, typed return value for that pair, which lets `LvcTaskCallbacks<LvcProjectCreationResult>` stay generic and gives the GUI a single object with which to open the project manager.

The two components are produced by the same steps in both paths: the directory comes from `LvcProjectPaths.repositoryDirectory(gameRunDirectory, displayName)` and is created before any commit is attempted (the task path also recycles a directory left behind by an interrupted init), while an existing non-recyclable directory fails with `FileAlreadyExistsException` before any result exists. `commitId` is `RevCommit.getName()` of the initialising commit returned by `LvcCapturePublishCommitFlow.initProject` or `LvcSemanticRepository.initProjectFromCapture`. The type protects no invariant itself: the canonical constructor is implicit and public, both component types are immutable so no defensive copies are needed, and equality is value-based over the `Path` and `String`.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectCreationResult.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcProjectCreationResult.java
skinparam packageStyle rectangle

rectangle "LvcProjectCreationResult.java" <<FileLevel>> as file_LvcProjectCreationResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectCreationResult {
    component "LvcProjectCreationResult.java::<b>LvcProjectCreationResult()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcProjectCreationResult_decomposition_light.puml) · [dark theme](LvcProjectCreationResult_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import java.nio.file.Path;
```

- `java.nio.file.Path`  -  type of the `repositoryDirectory` component. Nothing else is imported: `String` is in `java.lang`.

---

## 3. Class Declaration

```java
public record LvcProjectCreationResult(Path repositoryDirectory, String commitId)
{
```

A public record with two components, no interfaces and no base class. It is implicitly final, exposes `repositoryDirectory()` and `commitId()`, and declares no constructor, method or nested type of its own.

---

## 4. Instance Fields

```java
private final Path repositoryDirectory;
private final String commitId;
```

| Field | Type | Description |
|-------|------|-------------|
| `repositoryDirectory` | `Path` | Existing project repository root; normalized by `LvcProjectPaths`, absolute only if the producer's game directory was absolute. |
| `commitId` | `String` | Full SHA-1 of the initialising commit; assigned once by the canonical constructor and never mutated. |

The fields are the private final fields generated for the record components; their accessors are implicit.
