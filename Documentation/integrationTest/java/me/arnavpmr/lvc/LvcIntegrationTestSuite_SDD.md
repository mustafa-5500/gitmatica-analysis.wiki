# LvcIntegrationTestSuite — Software Detailed Design

> **API Documentation:** [LvcIntegrationTestSuite.md](./LvcIntegrationTestSuite.md)  
> **Source File:** [LvcIntegrationTestSuite.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcIntegrationTestSuite.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)


## Usage

This class is the single authoritative list of integration suites for Gitmatica. The Gradle `integrationTest` task runs `me.arnavpmr.lvc.LvcRepositoryIntegrationTest` as its main class, and that entry point calls `LvcIntegrationTestSuite.runAll()`, which in turn calls each suite's own static `runAll()`. Everything executes synchronously on the JVM main thread with no client, server or tick loop, so the ordering below is also the ordering in which static Minecraft bootstrap, temp repositories and registry state are created and torn down.

---

## 1. Overview

`LvcIntegrationTestSuite` exists to keep one obvious run order in one file. Each delegated suite is itself a static aggregator that runs its own named cases  -  most register them through `IntegrationTestSupport.run`, while `LvcVerifierHiddenMismatchIntegrationTest` uses its own local `run`/`assertEquals`/`assertTrue` helpers  -  so this class only has to sequence the suites, not the individual cases. Two properties of that sequence matter. First, `LvcVerifierHiddenMismatchIntegrationTest.runAll()` calls `SharedConstants.setVersion(DetectedVersion.BUILT_IN)` and `Bootstrap.bootStrap()`, which initializes the vanilla registries for the whole process; the block-inspection, repository, recovery and semantic suites that come after it depend on that bootstrap. Second, the suites that assert process-global state  -  `LvcTaskRegistryIntegrationTest` and the two epoch assertions  -  run late, after the repository suites have released their handles, and `LvcSemanticStorageIntegrationTest` runs last because it starts the largest number of real JGit repositories and temp worlds.

The collaborator set is therefore the nine suite classes, of which seven are siblings in `me.arnavpmr.lvc` and two are imported from other packages. The class itself has no error handling: a failing case is reported with a stack trace by whichever harness the suite uses and then rethrown, so `runAll` propagates the first exception and every later suite is skipped. That is intentional  -  a partially green run would hide ordering-dependent damage.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcIntegrationTestSuite.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcIntegrationTestSuite.java
skinparam packageStyle rectangle

rectangle "LvcIntegrationTestSuite.java" <<FileLevel>> as file_LvcIntegrationTestSuite {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcIntegrationTestSuite {
    component "LvcIntegrationTestSuite.java::<b>LvcIntegrationTestSuite()</b>" <<FunctionLevel>> as m_1
    component "LvcIntegrationTestSuite.java::<b>runAll()</b>" <<FunctionLevel>> as m_2
  }
}

m_2 --> m_2
@enduml
```

PlantUML sources: [light theme](LvcIntegrationTestSuite_decomposition_light.puml) · [dark theme](LvcIntegrationTestSuite_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroupsIntegrationTest;
import fi.dy.masa.litematica.schematic.verifier.LvcVerifierHiddenMismatchIntegrationTest;
```

- `me.arnavpmr.lvc.diff.LvcSpatialDiffGroupsIntegrationTest`  -  the schematic spatial-diff grouping suite, which lives in the `diff` package rather than beside the model classes.
- `fi.dy.masa.litematica.schematic.verifier.LvcVerifierHiddenMismatchIntegrationTest`  -  the verifier sidecar suite, which is declared in Litematica's package because it exercises Litematica's verifier types; it also performs the process-wide Minecraft bootstrap.

The other seven suites (`LvcBlockInspectionIntegrationTest`, `LvcRepositoryIntegrationTest`, `LvcFriendlyErrorsIntegrationTest`, `LvcTaskRegistryIntegrationTest`, `LvcVerifierStartGuardIntegrationTest`, `LvcOperationRecoveryIntegrationTest`, `LvcSemanticStorageIntegrationTest`) are in this package and need no import.

---

## 3. Class Declaration

```java
final class LvcIntegrationTestSuite
{
```

A package-private `final` class with no superclass or interfaces. Its package-private visibility is deliberate: only `LvcRepositoryIntegrationTest`, a sibling class, calls it.

---

## 4. Constructor

```java
private LvcIntegrationTestSuite()
```

Empty private constructor that prevents instantiation; the class has no fields and no lifecycle, and the constructor documents that `runAll()` is the only way to use it.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Invokes the nine suites in a fixed sequence: `LvcSpatialDiffGroupsIntegrationTest.runAll()` first, then `LvcVerifierHiddenMismatchIntegrationTest.runAll()` (which bootstraps Minecraft), `LvcBlockInspectionIntegrationTest.runAll()` (which needs the block registry), `LvcRepositoryIntegrationTest.runAll()` (the repository, branch, merge and checkout/undo suites), `LvcFriendlyErrorsIntegrationTest.runAll()`, `LvcTaskRegistryIntegrationTest.runAll()`, `LvcVerifierStartGuardIntegrationTest.runAll()`, `LvcOperationRecoveryIntegrationTest.runAll()`, and finally `LvcSemanticStorageIntegrationTest.runAll()` (the chunk storage, manifest, capture/scan, lifecycle, overlay cache, schematic and remote sparse planner suites). There is no try/catch and no aggregation: the first exception escapes to the caller, which is what makes the `JavaExec` task fail at the first broken case. The method reads no state and returns nothing even on success, so the only observable result is the console transcript of `[PASS]`/`[FAIL]` lines.
