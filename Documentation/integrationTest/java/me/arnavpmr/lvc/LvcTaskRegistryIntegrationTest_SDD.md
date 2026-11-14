# LvcTaskRegistryIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcTaskRegistryIntegrationTest.md](./LvcTaskRegistryIntegrationTest.md)  
> **Source File:** [LvcTaskRegistryIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcTaskRegistryIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `runAll()`](#6-runall)
- [7. `overlayLoadingBlocksForegroundOperations()`](#7-overlayloadingblocksforegroundoperations)
- [8. `foregroundOperationsBlockOverlayLoading()`](#8-foregroundoperationsblockoverlayloading)
- [9. `worldUnloadClearsOperationOwnership()`](#9-worldunloadclearsoperationownership)


## Usage

The suite guards `LvcTaskRegistry`'s single-owner contract: Git work (checkout, save, merge) runs as a foreground operation while overlay loading runs as a background operation, and neither may overlap the other. It is invoked from `LvcIntegrationTestSuite.runAll()` inside the plain-JVM `integrationTest` task, so no client, tick thread, or repository exists; the cases only exercise static registry state. The cases therefore mutate process-global state and must not interleave with any other suite that acquires a handle.

---

## 1. Overview

`LvcTaskRegistry` serializes two kinds of work that cannot safely run at the same time: foreground Gitmatica operations, which rewrite the world or the repository, and background operations such as loading a tracking overlay. This suite is the executable specification of that lock. It asserts the shapes callers depend on: acquisition returns an `Optional` that is empty rather than blocking, a refused acquisition leaves the existing owner intact, `hasActiveOperation()` covers background owners too, the user-facing `activeOperationName()` strips the internal `LVC ` prefix, and `abortActiveOperationForWorldUnload()` is authoritative  -  after it runs, neither a foreground handle nor a background handle is still owned, even though nobody called `release`.

The collaborators under test are `LvcTaskRegistry` (acquisition, release, world-unload abort) and its `LvcOperationHandle` results; the two epoch cases are delegated to `LvcTaskEpochAssertions`, which captures an `LvcTaskEpoch` and asserts that its guarded `ICompletionListener` goes silent after the abort. The invariant behind every case is that exactly one operation is owned at a time: a second acquisition of either kind must return `Optional.empty()` while the first is held.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskRegistryIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcTaskRegistryIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcTaskRegistryIntegrationTest.java" <<FileLevel>> as file_LvcTaskRegistryIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTaskRegistryIntegrationTest {
    component "LvcTaskRegistryIntegrationTest.java::<b>LvcTaskRegistryIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcTaskRegistryIntegrationTest.java::<b>foregroundOperationsBlockOverlayLoading()</b>" <<FunctionLevel>> as m_2
    component "LvcTaskRegistryIntegrationTest.java::<b>overlayLoadingBlocksForegroundOperations()</b>" <<FunctionLevel>> as m_3
    component "LvcTaskRegistryIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_4
    component "LvcTaskRegistryIntegrationTest.java::<b>worldUnloadClearsOperationOwnership()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "abortActiveOperationForWorldUnload()" as ext_10
cloud "activeOperationName()" as ext_8
cloud "assertEquals()" as ext_7
cloud "assertTrue()" as ext_3
cloud "hasActiveOperation()" as ext_6
cloud "of()" as ext_1
cloud "release()" as ext_5
cloud "run()" as ext_9
cloud "tryAcquire()" as ext_2
cloud "tryAcquireBackground()" as ext_4

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_3 --> ext_1
m_3 --> ext_4
m_3 --> ext_3
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_2
m_3 --> ext_5
m_4 --> ext_9
m_5 --> ext_1
m_5 --> ext_2
m_5 --> ext_10
m_5 --> ext_3
m_5 --> ext_6
m_5 --> ext_4
m_5 --> ext_5
@enduml
```

PlantUML sources: [light theme](LvcTaskRegistryIntegrationTest_decomposition_light.puml) · [dark theme](LvcTaskRegistryIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import java.nio.file.Path;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcTaskEpochAssertions;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
```

- `java.nio.file.Path`  -  builds the `build/integration-test/...` repository keys passed to the registry.
- `me.arnavpmr.lvc.task.LvcOperationHandle`  -  the handle type returned by both acquisition methods and consumed by `release`.
- `me.arnavpmr.lvc.task.LvcTaskRegistry`  -  the registry under test.
- `me.arnavpmr.lvc.task.LvcTaskEpochAssertions`  -  the two world-unload epoch cases registered by `runAll()`.

---

## 3. Class Declaration

```java
final class LvcTaskRegistryIntegrationTest
{
```

A package-private `final` class with no superclass and no interfaces; it is a static namespace of test cases plus the private constructor below.

---

## 4. Instance Fields

```java
private static final String LOAD_OVERLAY;
```

| Field | Type | Description |
|-------|------|-------------|
| `LOAD_OVERLAY` | `String` | Constant `"LVC Load Overlay"`, the background operation name used by every case. The literal is deliberately in the production format (with the internal `LVC ` tag) so the cases exercise prefix stripping in `activeOperationName()`. |

---

## 5. Constructor

```java
private LvcTaskRegistryIntegrationTest()
```

Empty private constructor that prevents instantiation; there is no instance state, and the constructor exists only to document the static-only design.

---

## 6. `runAll()`

```java
static void runAll() throws Exception
```

Registers five cases in a fixed order: overlay-loading blocking, foreground blocking, world-unload release of both ownership kinds, then the two delegated epoch assertions. Each case is wrapped by `IntegrationTestSupport.run`, which prints `[PASS] <name>` on success and, on failure, prints `[FAIL] <name>` plus a stack trace before rethrowing, so execution stops at the first broken case. The method itself holds no state and performs no setup between cases; cleanup is the responsibility of each case's `finally` block.

---

## 7. `overlayLoadingBlocksForegroundOperations()`

```java
private static void overlayLoadingBlocksForegroundOperations()
```

Acquires `LvcTaskRegistry.tryAcquireBackground(LOAD_OVERLAY, Path.of("build", "integration-test", "overlay-operation-lock"))` and unwraps it with `orElseThrow()`, so a refused acquisition fails as `NoSuchElementException`. While the handle is held it asserts `hasActiveOperation()` is true, `activeOperationName()` equals `Load Overlay` (the `LVC ` prefix removed by the registry), and `tryAcquire("LVC Checkout", repository)` is empty because background ownership blocks foreground work. The `finally` releases the handle, after which the method re-acquires the same foreground name and asserts `activeOperationName()` is now `Checkout`, proving the lock is released rather than merely hidden.

---

## 8. `foregroundOperationsBlockOverlayLoading()`

```java
private static void foregroundOperationsBlockOverlayLoading()
```

The mirror case: it acquires the foreground handle `LVC Checkout` on `build/integration-test/foreground-operation-lock`, asserts inside the `try` that `tryAcquireBackground(LOAD_OVERLAY, repository)` is empty, and releases the handle in the `finally`. After the release it acquires the background handle to prove the gate opens again, then releases it immediately. Together with the previous case this establishes that the mutual exclusion is symmetric and that `release` is the only way to clear ownership outside a world unload.

---

## 9. `worldUnloadClearsOperationOwnership()`

```java
private static void worldUnloadClearsOperationOwnership()
```

Takes a foreground `LVC Checkout` handle with `orElseThrow()` and intentionally keeps no reference to it, because `LvcTaskRegistry.abortActiveOperationForWorldUnload()` is expected to be the release. After the abort the case asserts `!hasActiveOperation()`, which would fail if the registry left foreground ownership behind. It then takes a background `LOAD_OVERLAY` handle, aborts again, and asserts the same emptiness for background ownership; the method closes by acquiring a fresh foreground handle and releasing it, which shows the registry is usable after a world unload rather than stuck in a fencing state.
