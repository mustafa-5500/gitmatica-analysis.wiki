# LvcSemanticWorldClearResult — Software Detailed Design

> **API Documentation:** [LvcSemanticWorldClearResult.md](./LvcSemanticWorldClearResult.md)  
> **Source File:** [LvcSemanticWorldClearResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticWorldClearResult.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

Clear Area runs as an asynchronous task in the GUI ([`LvcSemanticClearTask`](../task/LvcSemanticClearTask.md), scheduled for the restore world) and as a blocking helper in `LvcSemanticProjectOperations.clearSemanticArea`. Both drive `LvcSemanticRestoreEngine` with `Options.clear()` until `processNextStep()` returns true, then read the engine counters and construct this record. The task path builds it in `result()`, logs the run, writes the `"clear"` refresh marker and deletes the operation journal before returning it to the callback; the caller consumes it on the thread that runs the task and discards it. The record holds no world, chunk or repository references, so it has no thread affinity.

---

## 1. Overview

Clearing a semantic area should end with the player being told what happened: how large the site was and how many blocks were removed. The record carries exactly those two numbers, keeping them independent of the `LvcSemanticRestoreEngine` instance, which is discarded once the operation completes.

The counters come from different places and have different meanings. `regionCount` is not an engine counter: it is `project.site().regions().size()` from the active manifest, cached in `LvcSemanticClearTask.init()` (field `regionCount`) because the site is no longer read when the result is built; the synchronous helper reads it directly from the site it just loaded. `clearedBlocks` is `LvcSemanticRestoreEngine.restoredBlocks()`, which in `TargetMode.CLEAR` is incremented only when `LvcSemanticWorldApplier.clearBlock` reports that the position was changed, so blocks already air do not inflate the count. The engine also tracks cleared entities and rewritten chunks, but the task only logs those (`clearedEntities`, `changedChunks`) and they are deliberately absent from the record.

Instances exist only after a successful run: `LvcSemanticClearTask.result()` is called by the task framework after `step()` returned completion, and `clearSemanticArea` constructs the record after its `while (!engine.processNextStep())` loop. Failures such as a non-semantic project, an unusable authoritative world, or a site with no tracked regions propagate as exceptions instead, so a record never represents a partial clear.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticWorldClearResult.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticWorldClearResult.java
skinparam packageStyle rectangle

rectangle "LvcSemanticWorldClearResult.java" <<FileLevel>> as file_LvcSemanticWorldClearResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticWorldClearResult {
    component "LvcSemanticWorldClearResult.java::<b>LvcSemanticWorldClearResult()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcSemanticWorldClearResult_decomposition_light.puml) · [dark theme](LvcSemanticWorldClearResult_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

The file declares no imports: both components are `int`, so no type name outside the package is referenced.

---

## 3. Class Declaration

```java
public record LvcSemanticWorldClearResult(int regionCount, int clearedBlocks)
{
```

A public record with two primitive components, no interfaces and no base class. It is implicitly final, exposes `regionCount()` and `clearedBlocks()`, and declares no constructor, method or nested type.

---

## 4. Instance Fields

```java
private final int regionCount;
private final int clearedBlocks;
```

| Field | Type | Description |
|-------|------|-------------|
| `regionCount` | `int` | Tracked sub-region count of the active site when the clear began; copied from the manifest, not derived from the engine. |
| `clearedBlocks` | `int` | Blocks actually changed to air by the restore engine; already-air positions are excluded. |

The fields are the private final fields generated for the record components; their accessors are implicit.
