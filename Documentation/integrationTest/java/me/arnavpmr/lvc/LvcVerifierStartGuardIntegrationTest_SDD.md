# LvcVerifierStartGuardIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcVerifierStartGuardIntegrationTest.md](./LvcVerifierStartGuardIntegrationTest.md)  
> **Source File:** [LvcVerifierStartGuardIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcVerifierStartGuardIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `internalVerifierStartsAreGuarded()`](#6-internalverifierstartsareguarded)
- [7. `verifierStartGuardRestoresStateAfterFailure()`](#7-verifierstartguardrestoresstateafterfailure)


## Usage

`GitmaticaVerifierStartGuard` exists because two code paths reach the same Litematica entry point: the player pressing "start verification" and Gitmatica starting one internally after a checkout or save. The interception mixin must distinguish them, and it does so by reading a per-thread flag that Gitmatica sets around its own start. This suite is the regression test for that flag, called from `LvcIntegrationTestSuite.runAll()` in the plain `integrationTest` JVM, and it runs on whichever thread invokes the suite  -  the flag is a `ThreadLocal`. It always leaves the flag cleared, so later suites in the same thread are unaffected.

---

## 1. Overview

The guard is small by design: a `ThreadLocal<Boolean>` initialized to false, an `isDirectStart()` read, and `runDirectly(Runnable)` that saves the previous value, sets true, runs the action inside `try`, and restores in `finally`  -  re-setting true when the previous value was true and calling `remove()` when it was false. That asymmetry is what the two cases pin down: nesting must restore the outer guarded state rather than clearing it, and failures must still restore, because a leaked `true` would disable the user-start interceptor for the rest of the thread's life.

The suite therefore covers the two properties the mixin depends on: (1) while a Gitmatica-owned start is in progress, `isDirectStart()` reports true, including inside nested Gitmatica starts, and (2) outside any guarded block  -  after normal completion or after an exception  -  it reports false. The expected literal strings in the assertions are the user-visible failure descriptions: "verifier start guard should initially be inactive", "internal verifier start should bypass the user-start interceptor", "nested internal verifier start should remain guarded", "nested guard should restore the outer guarded state", "verifier start guard should clear after the internal start", and "verifier start guard should clear when an internal start fails".

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcVerifierStartGuardIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcVerifierStartGuardIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcVerifierStartGuardIntegrationTest.java" <<FileLevel>> as file_LvcVerifierStartGuardIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcVerifierStartGuardIntegrationTest {
    component "LvcVerifierStartGuardIntegrationTest.java::<b>LvcVerifierStartGuardIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcVerifierStartGuardIntegrationTest.java::<b>internalVerifierStartsAreGuarded()</b>" <<FunctionLevel>> as m_2
    component "LvcVerifierStartGuardIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_3
    component "LvcVerifierStartGuardIntegrationTest.java::<b>verifierStartGuardRestoresStateAfterFailure()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "assertTrue()" as ext_1
cloud "isDirectStart()" as ext_2
cloud "run()" as ext_4
cloud "runDirectly()" as ext_3

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_3 --> ext_4
m_4 --> ext_3
m_4 --> ext_1
m_4 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcVerifierStartGuardIntegrationTest_decomposition_light.puml) · [dark theme](LvcVerifierStartGuardIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifierStartGuard;
```

- `me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifierStartGuard`  -  the guard under test; the only import, because the assertions otherwise use only literals and `IntegrationTestSupport` from the same package.

---

## 3. Class Declaration

```java
final class LvcVerifierStartGuardIntegrationTest
{
```

A package-private `final` class with no superclass or interfaces; all members are static and the class is never instantiated.

---

## 4. Constructor

```java
private LvcVerifierStartGuardIntegrationTest()
```

Empty private constructor that prevents instantiation; the class declares no fields, so it exists solely as a namespace for the two cases and `runAll()`.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Registers the two cases through `IntegrationTestSupport.run("internal verifier starts are guarded", ...)` and `IntegrationTestSupport.run("verifier start guard restores state after failure", ...)`. The pass/fail markers go to stdout/stderr and the first failure is rethrown, so the exception case is skipped if the nesting case breaks. Both cases are self-contained: each leaves the thread's flag cleared, which is itself part of the assertion set.

---

## 6. `internalVerifierStartsAreGuarded()`

```java
private static void internalVerifierStartsAreGuarded()
```

Starts by asserting `!GitmaticaVerifierStartGuard.isDirectStart()` before entering any guarded block, then calls `GitmaticaVerifierStartGuard.runDirectly` with a lambda that asserts `isDirectStart()` is true  -  the property the interception mixin reads to decide that this start is Gitmatica-owned. Inside that lambda it calls `runDirectly` again and asserts the flag is still true, then asserts it is still true after the inner call returns, which checks the `previous == true` restore branch. After the outer call it asserts the flag is false, checking the `remove()` branch.

---

## 7. `verifierStartGuardRestoresStateAfterFailure()`

```java
private static void verifierStartGuardRestoresStateAfterFailure()
```

Calls `runDirectly` with a lambda that throws `IllegalStateException("expected")` and catches that exception outside the guard, ignoring it. The single assertion afterwards requires `!GitmaticaVerifierStartGuard.isDirectStart()`, which can only hold if the `finally` block ran after the throw. The case would fail if a future refactor moved the restore out of `finally` or made it conditional on normal completion, and it is the reason a failed internal verifier start cannot permanently suppress user-start interception on that thread.
