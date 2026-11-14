# IntegrationTestSupport — Software Detailed Design

> **API Documentation:** [IntegrationTestSupport.md](./IntegrationTestSupport.md)  
> **Source File:** [IntegrationTestSupport.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/IntegrationTestSupport.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `run()`](#5-run)
- [6. `assertFileContains()`](#6-assertfilecontains)
- [7. `assertEquals()`](#7-assertequals)
- [8. `assertNotNull()`](#8-assertnotnull)
- [9. `assertTrue()`](#9-asserttrue)


## Usage

Nearly every suite in `src/integrationTest` funnels its cases through this class: `LvcBlockInspectionIntegrationTest`, `LvcFriendlyErrorsIntegrationTest`, `LvcTaskRegistryIntegrationTest`, `LvcOperationRecoveryIntegrationTest`, the repository suites and the semantic suites call `run(name, methodReference)` per case and use the `assert*` helpers inside. The two suites declared outside `me.arnavpmr.lvc`  -  `LvcSpatialDiffGroupsIntegrationTest` and `LvcVerifierHiddenMismatchIntegrationTest`  -  keep their own private `run`/`assertEquals`/`assertTrue` helpers instead. The Gradle `integrationTest` task is a `JavaExec` whose `mainClass` is `me.arnavpmr.lvc.LvcRepositoryIntegrationTest`, so there is no JUnit runner, no test discovery and no framework-managed lifecycle  -  this class supplies the naming, the pass/fail output and the failure propagation that a runner would otherwise provide. All methods are synchronous and are called on the single main thread of that JVM.

---

## 1. Overview

The integration suites are ordinary `main`-style programs: they build a real repository or a real world fixture, run production code, and need to fail loudly on the first wrong value. `IntegrationTestSupport` keeps that style but adds two things the raw JVM lacks. First, named cases: `run` brackets a case with `[PASS] <name>` on stdout or `[FAIL] <name>` plus a stack trace on stderr, so the console output of the `JavaExec` task identifies which scenario broke. Second, uniform assertion errors: `assertEquals`, `assertNotNull` and `assertTrue` throw `AssertionError` with the caller's message, and `assertEquals` appends the expected and actual values so a failure is diagnosable without a debugger.

`run` deliberately catches `Throwable` and converts it: an `Exception` is rethrown unchanged (preserving its type for callers that assert on it, such as the friendly-error cases), while an `Error`  -  which includes `AssertionError`  -  cannot be rethrown under the `throws Exception` signature, so it is wrapped in a `RuntimeException`. That means an assertion failure surfaces as `RuntimeException(Caused by: java.lang.AssertionError: ...)`, and it always escapes `runAll`, so the remaining cases in the file are skipped. The class holds no state, allocates no JUnit types, and depends only on `java.nio.file` and `Objects`.

Nested types:

- `ThrowingRunnable`  -  package-private functional interface with a single `void run() throws Exception` method, used as the case parameter of `run` so that test method references which declare `throws Exception` are assignable.

---

## Decomposition Diagram

Function-level call decomposition for `IntegrationTestSupport.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/IntegrationTestSupport.java
skinparam packageStyle rectangle

rectangle "IntegrationTestSupport.java" <<FileLevel>> as file_IntegrationTestSupport {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_IntegrationTestSupport {
    component "IntegrationTestSupport.java::<b>IntegrationTestSupport()</b>" <<FunctionLevel>> as m_1
    component "IntegrationTestSupport.java::<b>assertEquals()</b>" <<FunctionLevel>> as m_2
    component "IntegrationTestSupport.java::<b>assertFileContains()</b>" <<FunctionLevel>> as m_3
    component "IntegrationTestSupport.java::<b>assertNotNull()</b>" <<FunctionLevel>> as m_4
    component "IntegrationTestSupport.java::<b>assertTrue()</b>" <<FunctionLevel>> as m_5
    component "IntegrationTestSupport.java::<b>run()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "contains()" as ext_3
cloud "exists()" as ext_1
cloud "readString()" as ext_2

m_3 --> m_5
m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_6 --> m_6
@enduml
```

PlantUML sources: [light theme](IntegrationTestSupport_decomposition_light.puml) · [dark theme](IntegrationTestSupport_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Objects;
```

- `java.nio.file.Files`, `java.nio.file.Path`  -  existence check and full-text read in `assertFileContains`.
- `java.util.Objects`  -  `Objects.equals` in `assertEquals`, which makes the helper null-safe.

No JUnit, AssertJ or other test library is imported; the class is self-contained so the `integrationTest` source set needs no test-framework runtime dependency.

---

## 3. Class Declaration

```java
final class IntegrationTestSupport
{
```

A package-private `final` class with no superclass or interfaces, plus one nested package-private interface. It is not instantiable and has no fields, so it acts purely as a static namespace for the harness.

---

## 4. Constructor

```java
private IntegrationTestSupport()
```

Empty private constructor that prevents instantiation; there is no instance state to initialize, and the private visibility documents that only the static methods are public API to the suites.

---

## 5. `run()`

```java
static void run(String name, ThrowingRunnable test) throws Exception
```

Calls `test.run()` inside a `try`; on success it prints `"[PASS] " + name` to `System.out`. The `catch (Throwable throwable)` branch prints `"[FAIL] " + name` and `throwable.printStackTrace(System.err)` so the console keeps both the marker and the full trace, then rethrows `throwable` directly when it is an `Exception` and throws `new RuntimeException(throwable)` otherwise. The method is the only place that decides process failure for the suites that use it: because it rethrows, the caller's `runAll` aborts and the `JavaExec` task exits non-zero. It adds no timeout, retry, or isolation  -  a case that leaves static state dirty affects the cases that follow.

---

## 6. `assertFileContains()`

```java
static void assertFileContains(Path file, String expected) throws Exception
```

Guards the existence check first via `assertTrue(Files.exists(file), "expected file to exist: " + file)`, so a missing file produces a path-bearing `AssertionError` instead of a `NoSuchFileException`. It then reads the whole file with `Files.readString(file)` and asserts `content.contains(expected)` with a message naming the file and the expected substring. The read uses the default charset, which is acceptable because the one caller today inspects the ASCII `lvc.json` manifest (checking for `"format": "lvc-manifest-v1"` and `"hash_index"`); a decoding problem would surface as `IOException` from the read rather than as an assertion failure.

---

## 7. `assertEquals()`

```java
static void assertEquals(Object expected, Object actual, String message)
```

Compares with `Objects.equals(expected, actual)`, so `null` on either side is handled and array arguments are compared by identity, not content. On mismatch it throws `new AssertionError(message + " expected <" + expected + "> but was <" + actual + ">")`, which puts the caller's context first and the two values in angle brackets afterwards. Primitive values reach it boxed through autoboxing, and the helper never mutates its arguments.

---

## 8. `assertNotNull()`

```java
static void assertNotNull(Object actual, String message)
```

Throws `new AssertionError(message)` when `actual` is `null` and does nothing otherwise. It is the value-level counterpart of `assertTrue`: suites use it for lookups that must have produced a handle, entry or object id, where the message explains what should have existed.

---

## 9. `assertTrue()`

```java
static void assertTrue(boolean condition, String message)
```

Throws `new AssertionError(message)` when `condition` is false and returns silently when it holds. It is the most-used helper and the one the file assertions build on; it accepts the caller's message verbatim, so suites phrase messages as the invariant they expect rather than as the operation they performed.
