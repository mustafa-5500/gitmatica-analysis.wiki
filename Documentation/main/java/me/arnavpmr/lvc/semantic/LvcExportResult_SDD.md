# LvcExportResult — Software Detailed Design

> **API Documentation:** [LvcExportResult.md](./LvcExportResult.md)  
> **Source File:** [LvcExportResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcExportResult.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

Created only after a successful write: `LvcSemanticProjectOperations.exportCommitToLitematic` builds the commit schematic, resolves the deterministic base name with `LvcLitematicExportFiles.commitBaseName`, and calls `LvcLitematicExportFiles.writeDeterministic`; `LvcSemanticExportTask` performs the same build/write sequence asynchronously over several ticks and assigns the record as its task result. The record performs no I/O, so it is safe to hand to a task callback or a test assertion. It describes one write and is not updated if the file is later replaced or deleted.

---

## 1. Overview

An export has two identities that callers care about: where the file landed and what to call it in a message. `LvcLitematicExportFiles` already produces both together — `LitematicExportFile` pairs the resolved `Path` with the sanitized base name — and this record carries that pair across the API and task boundary so the GUI does not have to re-derive the file name from the path.

The naming rule is deterministic: `commitBaseName` trims the manifest project name and appends the first eight characters of the commit id, `litematicOutputPath` sanitizes the name and ensures the `.litematic` extension, and the writer opens the file with overwrite enabled. Exporting the same commit again therefore returns an equal path and name, which is exactly what the schematic integration test asserts. The record adds no validation; the producing code has already written the file and resolved both values.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcExportResult.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcExportResult.java
skinparam packageStyle rectangle

rectangle "LvcExportResult.java" <<FileLevel>> as file_LvcExportResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcExportResult {
    component "LvcExportResult.java::<b>LvcExportResult()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcExportResult_decomposition_light.puml) · [dark theme](LvcExportResult_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import java.nio.file.Path;
```

- `java.nio.file.Path`  -  type of the exported file component.

The record uses only the JDK and has no Litematica or JGit dependency, so it can travel through task callbacks without exposing schematic internals.

---

## 3. Class Declaration

```java
public record LvcExportResult(Path file, String fileName)
{
```

A `public` record with two components, implicitly final and implementing no interfaces. It declares no constructor or method; both components are set and read through the implicit canonical constructor and accessors.

---

## 4. Instance Fields

```java
private final Path file;
private final String fileName;
```

| Field | Type | Description |
|-------|------|-------------|
| `file` | `Path` | Normalized output path of the written `.litematic` file. |
| `fileName` | `String` | Base name, with extension, used for the write and for user messages. |

The two fields are the private final fields generated for the record components; the accessors are implicit.
