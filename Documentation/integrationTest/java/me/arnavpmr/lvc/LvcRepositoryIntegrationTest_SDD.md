# LvcRepositoryIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcRepositoryIntegrationTest.md](./LvcRepositoryIntegrationTest.md)  
> **Source File:** [LvcRepositoryIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcRepositoryIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `main()`](#4-main)
- [5. `runAll()`](#5-runall)


## Usage

`LvcRepositoryIntegrationTest` is the top-level launcher of the integration-test source set: the Gradle `integrationTest` task is configured with `mainClass = "me.arnavpmr.lvc.LvcRepositoryIntegrationTest"`, so `main` is the first Gitmatica test code to run. From there the whole suite executes synchronously on the calling thread, starting with the spatial-diff and verifier suites before reaching the repository suites. The class is stateless and public only because the JVM launcher must reach `main`.

---

## 1. Overview

The class provides the two entry points of the verification run and nothing else. `main` hands control to `LvcIntegrationTestSuite.runAll()`, which owns the complete, ordered list of test suites; `runAll` exposes the repository-focused subset — project/repository, branch, merge, and checkout/undo — to that same top-level suite. The split keeps the JVM entry point stable while the grand suite grows, and it avoids recursion: `main` calls the suite, and the suite calls `runAll`, never the other way round.

There is no fixture ownership, cleanup, or threading policy here; the delegated suites create their own temporary repositories through `LvcRepositoryTestSupport` and rethrow the first failure via `IntegrationTestSupport.run`. Consequently a failure in `runAll` aborts the remaining repository suites, and a failure in `main` aborts the whole run and fails the Gradle task.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRepositoryIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcRepositoryIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcRepositoryIntegrationTest.java" <<FileLevel>> as file_LvcRepositoryIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRepositoryIntegrationTest {
    component "LvcRepositoryIntegrationTest.java::<b>main()</b>" <<FunctionLevel>> as m_1
    component "LvcRepositoryIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_2
  }
}

m_1 --> m_2
m_2 --> m_2
@enduml
```

PlantUML sources: [light theme](LvcRepositoryIntegrationTest_decomposition_light.puml) · [dark theme](LvcRepositoryIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

No imports are declared: `LvcIntegrationTestSuite` and the four delegated suites are sibling package-private classes in `me.arnavpmr.lvc`.

---

## 3. Class Declaration

```java
public class LvcRepositoryIntegrationTest
{
```

The class is public (the JVM launcher requires a public `main`) and non-final, but it has no instance state and no declared constructor; both methods are static and `main` must remain accessible from outside the package.

---

## 4. `main()`

```java
public static void main(String[] args) throws Exception
```

Ignores its arguments and delegates immediately to `LvcIntegrationTestSuite.runAll()`, which runs every suite in the fixed order declared there. Because `main` declares `throws Exception`, a failing case is reported by `IntegrationTestSupport.run` (which prints `[FAIL]` and a stack trace) and then escapes the JVM entry point, making the Gradle `integrationTest` task fail. The method performs no setup, no logging of its own, and holds no state between calls.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Calls `LvcProjectRepositoryIntegrationTest.runAll()`, then `LvcBranchIntegrationTest.runAll()`, `LvcMergeIntegrationTest.runAll()`, and finally `LvcCheckoutUndoIntegrationTest.runAll()`, matching the order used by `LvcIntegrationTestSuite`. The method has no try/catch, so the first exception raised by a case aborts the remaining suites and is rethrown to the caller; it neither records failures nor returns a summary.
