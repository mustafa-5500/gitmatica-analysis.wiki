# LvcSemanticCheckoutPreflight — Software Detailed Design

> **API Documentation:** [LvcSemanticCheckoutPreflight.md](./LvcSemanticCheckoutPreflight.md)  
> **Source File:** [LvcSemanticCheckoutPreflight.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticCheckoutPreflight.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

The record is built inside `LvcSemanticProjectOperations.preflightSemanticActiveSite`, the private routine shared by `preflightSemanticCheckout` and `preflightSemanticClearArea`. Both entry points require a semantic project, resolve the authoritative server level, read the active site and placement, reject an empty region list and a dimension mismatch, then run the capture scan inside `LvcWorldAccess.runOnSemanticCaptureWorld`; the result is constructed on the server thread that executes that action and is safe to read afterwards because it contains only a value-based scan result and an `int`. At this revision no in-tree code calls either entry point - the GUI checkout flow goes through `LvcSemanticCheckoutTask` and Clear Area through [`LvcSemanticClearTask`](../task/LvcSemanticClearTask.md) - so the record is the return contract of the synchronous operations API rather than part of a live GUI flow.

---

## 1. Overview

A semantic checkout or Clear Area must not start while the world differs from the checked-out manifest: checkout would overwrite the player's edits, and Clear Area removes blocks based on the project's tracked set. This record is the answer to that question, split into the two facts callers need: `scanResult`, the chunk-level comparison between the live world and the persisted site, and `regionCount`, the size of the site in tracked sub-regions so user-facing messages can state it.

The scan is produced by comparing `LvcCaptureEngine.scanSite(project.site(), project.placement(), new LvcMinecraftWorldReader(authoritativeWorld))` against `LvcSemanticRepository.computeTrackedHashesFromFullObjects(repositoryDirectory, project.site())` with `LvcSemanticScanResult.compare`. When the comparison is dirty and reports no unknown (unloaded) chunks, the private preflight additionally samples up to `PREFLIGHT_MISMATCH_SAMPLE_LIMIT` (8) mismatches with `LvcSemanticScanMismatchSampler.sample` and, if the authoritative world is a `ServerLevel`, queues `LvcAuthoritativeClientSyncTask.schedule` for the mismatched block-state positions when any are found; the returned record therefore conveys both "this is dirty" and "a client resync has been requested". The record itself adds no invariants: both components are assigned by the implicit canonical constructor, `LvcSemanticScanResult` is already immutable (its constructor copies the sample list), and `regionCount` is simply `project.site().regions().size()`.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticCheckoutPreflight.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticCheckoutPreflight.java
skinparam packageStyle rectangle

rectangle "LvcSemanticCheckoutPreflight.java" <<FileLevel>> as file_LvcSemanticCheckoutPreflight {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticCheckoutPreflight {
    component "LvcSemanticCheckoutPreflight.java::<b>LvcSemanticCheckoutPreflight()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcSemanticCheckoutPreflight_decomposition_light.puml) · [dark theme](LvcSemanticCheckoutPreflight_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

The file declares no imports. `LvcSemanticScanResult` is in the same package, `int` is primitive, and no library type appears in the declaration.

---

## 3. Class Declaration

```java
public record LvcSemanticCheckoutPreflight(LvcSemanticScanResult scanResult, int regionCount)
{
```

A public record with two components, no interfaces and no base class. It is implicitly final, exposes `scanResult()` and `regionCount()`, and declares no constructor, method or nested type; the canonical constructor is implicit and performs no validation or copying.

---

## 4. Instance Fields

```java
private final LvcSemanticScanResult scanResult;
private final int regionCount;
```

| Field | Type | Description |
|-------|------|-------------|
| `scanResult` | `LvcSemanticScanResult` | Immutable chunk-by-chunk comparison of the live world with the active site's manifest; produced by the preflight, never null. |
| `regionCount` | `int` | Number of tracked sub-regions of the active site at preflight time; assigned once, non-negative in produced instances. |

The fields are the private final fields generated for the record components; their accessors are implicit.
