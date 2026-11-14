# LvcSemanticScanMismatch — Software Detailed Design

> **API Documentation:** [LvcSemanticScanMismatch.md](./LvcSemanticScanMismatch.md)  
> **Source File:** [LvcSemanticScanMismatch.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticScanMismatch.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `summary()`](#5-summary)


## Usage

Instances are produced on task threads by `LvcSemanticScanMismatchSampler.sample` during semantic scan, save-version and checkout-preflight, and are never written to the repository or the manifest. They live only inside the task's scan result for the duration of that operation and are emitted at `INFO` level through `summary()`. The record is immutable and safe to share once constructed.

---

## 1. Overview

A semantic comparison can fail at two granularities: a chunk's tracked hash can differ, or an individual tracked block state can differ. This record is a single display sample of either case. `LvcSemanticScanMismatchSampler` builds block-level entries from the expected canonical state in the HEAD chunk and the actual state read from the world, and builds chunk-level entries with sentinel strings when an expected or actual chunk is missing entirely or a tracked hash differs without any identifiable block-state difference. The sampler caps the list at the caller's limit and stops as soon as the cap is reached.

The record deliberately holds pre-formatted strings instead of structured coordinates or block states: its only consumers are diagnostic log lines, and the sampler already has the chunk and world position at hand. Consequently there is no validation, no normalization, and no relationship enforced between `position` and `chunkKey`; sentinel values such as `"<chunk>"` are legitimate content.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticScanMismatch.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticScanMismatch.java
skinparam packageStyle rectangle

rectangle "LvcSemanticScanMismatch.java" <<FileLevel>> as file_LvcSemanticScanMismatch {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticScanMismatch {
    component "LvcSemanticScanMismatch.java::<b>LvcSemanticScanMismatch()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticScanMismatch.java::<b>summary()</b>" <<FunctionLevel>> as m_2
  }
}

m_1 <--> m_2
@enduml
```

PlantUML sources: [light theme](LvcSemanticScanMismatch_decomposition_light.puml) · [dark theme](LvcSemanticScanMismatch_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

The file declares no imports; all four components are `java.lang.String`, so the record compiles against the Java language alone.

---

## 3. Class Declaration

```java
public record LvcSemanticScanMismatch(String chunkKey, String position, String expected, String actual)
{
```

A `public` record with four `String` components, implicitly final and implementing no interfaces. It declares no compact constructor, so the canonical constructor is implicit and stores the references as given; `summary()` is the only declared method.

---

## 4. Instance Fields

```java
private final String chunkKey;
private final String position;
private final String expected;
private final String actual;
```

| Field | Type | Description |
|-------|------|-------------|
| `chunkKey` | `String` | Chunk identifier in `LvcChunkCoordinate.key()` form (`"x,y,z"`). |
| `position` | `String` | Block coordinates or the `"<chunk>"` sentinel for a chunk-level mismatch. |
| `expected` | `String` | Canonical expected block state, or a `<...>` sentinel when unavailable. |
| `actual` | `String` | World block state read by the sampler, or a `<...>` sentinel when unavailable. |

The four fields are the private final fields generated for the record components; their accessors are implicit.

---

## 5. `summary()`

```java
public String summary()
```

Concatenates the components into the fixed template `"chunk " + this.chunkKey + " at " + this.position + ": expected " + this.expected + ", server " + this.actual`. It performs no escaping, trimming or null checks, so sentinel values appear verbatim and a null component would render as the literal text `null`. Scan, save-version and checkout-preflight tasks call it only when writing a diagnostic sample line.
