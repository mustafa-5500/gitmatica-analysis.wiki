# LvcSemanticStorageIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcSemanticStorageIntegrationTest.md](./LvcSemanticStorageIntegrationTest.md)  
> **Source File:** [LvcSemanticStorageIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticStorageIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)


## Usage

The class sits between the top-level `LvcIntegrationTestSuite` and the seven semantic suites: `LvcIntegrationTestSuite.runAll()` calls it after `LvcOperationRecoveryIntegrationTest.runAll()`, and it calls the per-area suites synchronously on the calling thread. It is stateless, holds no fixtures, and exists only to keep the top-level suite readable. A failure surfaces through `IntegrationTestSupport.run`, which prints `[FAIL]` with the case name and rethrows, so the whole run stops there.

---

## 1. Overview

`LvcSemanticStorageIntegrationTest` is a thin dispatcher for the storage side of the verification stack. It owns no assertions and no setup; it fixes the execution order of the chunk-codec, manifest, capture/scan, repository-lifecycle, overlay-cache, schematic-export, and remote-sparse-planner suites so that the low-level encoding suites run before the repository and export suites that depend on the same content formats.

Because every delegated suite builds throwaway repositories under the system temp directory, the aggregator itself needs no setup or cleanup and has no threading contract beyond "run it on the thread that drives the suite". The class is package-private and never instantiated; its only contract is that the seven suites are invoked exactly once and in the listed order.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticStorageIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcSemanticStorageIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcSemanticStorageIntegrationTest.java" <<FileLevel>> as file_LvcSemanticStorageIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticStorageIntegrationTest {
    component "LvcSemanticStorageIntegrationTest.java::<b>LvcSemanticStorageIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticStorageIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_2
  }
}

m_2 --> m_2
@enduml
```

PlantUML sources: [light theme](LvcSemanticStorageIntegrationTest_decomposition_light.puml) · [dark theme](LvcSemanticStorageIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

No imports are declared: every delegated suite is a sibling package-private class in `me.arnavpmr.lvc`, so no library or Minecraft type is needed by this file.

---

## 3. Class Declaration

```java
final class LvcSemanticStorageIntegrationTest
{
```

The class is `final` and package-private with a private constructor, which marks it as a non-instantiable static aggregator that only the same package's suite runner is meant to call.

---

## 4. Constructor

```java
private LvcSemanticStorageIntegrationTest()
```

Empty private constructor that makes the aggregator non-instantiable; it has no initialization work because the class has no fields.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Calls the seven suites in hard-coded order: `LvcSemanticChunkStorageIntegrationTest`, `LvcSemanticManifestIntegrationTest`, `LvcSemanticCaptureScanIntegrationTest`, `LvcSemanticRepositoryLifecycleIntegrationTest`, `LvcSemanticOverlayCacheIntegrationTest`, `LvcSemanticSchematicIntegrationTest`, and `LvcRemoteSparsePlannerIntegrationTest`. Failures are not caught or aggregated, so an exception from any delegated `runAll()` ends the sequence immediately and is rethrown to the caller (`LvcIntegrationTestSuite.runAll()`). The method reads or writes no state of its own.
