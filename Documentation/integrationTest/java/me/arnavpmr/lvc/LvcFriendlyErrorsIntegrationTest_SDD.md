# LvcFriendlyErrorsIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcFriendlyErrorsIntegrationTest.md](./LvcFriendlyErrorsIntegrationTest.md)  
> **Source File:** [LvcFriendlyErrorsIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcFriendlyErrorsIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `friendlyErrorsMapTypedUnloadedChunks()`](#6-friendlyerrorsmaptypedunloadedchunks)
- [7. `friendlyErrorsMapWrappedTypedCheckoutPreflightUnloadedChunks()`](#7-friendlyerrorsmapwrappedtypedcheckoutpreflightunloadedchunks)
- [8. `friendlyErrorsUseInterruptedMessageForRecoverySensitiveRestoreFailures()`](#8-friendlyerrorsuseinterruptedmessageforrecoverysensitiverestorefailures)
- [9. `friendlyErrorsMapTypedUnreadableCaptureChunks()`](#9-friendlyerrorsmaptypedunreadablecapturechunks)
- [10. `friendlyErrorsHideUnexpectedRawDetails()`](#10-friendlyerrorshideunexpectedrawdetails)


## Usage

User-facing error dialogs in Gitmatica show a translated sentence chosen by `LvcFriendlyErrors.message`, not the raw exception text, so the mapping from internal exception to translation key is a compatibility surface. This suite pins that mapping: which `LvcUserActionException.Reason` maps to which key, that wrapping the typed cause in one or two `IOException`s does not change the answer, that restore-phase failures take the recovery-sensitive wording, and that untyped exceptions fall back to a details-free message. It runs from `LvcIntegrationTestSuite.runAll()` in the plain `integrationTest` JVM and only constructs exceptions in memory, so it has no fixture, no repository and no threading requirements.

---

## 1. Overview

`LvcFriendlyErrors` is the single translation point between internal failures and what the player sees. The suite covers both of its behaviours: `findReason` walks the cause chain to find the first `LvcUserActionException` and reports its `Reason`, and the `switch` over that reason selects the translation key, the argument list and the `expected` flag. Two reasons  -  `TRACKED_CHUNK_UNLOADED` and `TRACKED_CHUNK_UNREADABLE`  -  intentionally share one key, and the `mayNeedRecovery` argument switches that key from `...friendly_chunks_unloaded` to `...friendly_chunks_interrupted`; every other typed reason has its own key, and an exception with no typed cause yields `...friendly_unexpected` with a null reason.

The invariants asserted here are what the UI relies on: a typed failure keeps its `Reason` so callers can branch on it, `expected()` is true exactly for the recoverable user-action cases, arguments contain the operation display name from `LvcFriendlyErrors.Operation.displayName()` rather than raw coordinates or hashes, and the unexpected fallback carries exactly one argument. The last point is the privacy guard  -  internal ids and chunk coordinates must never be interpolated into a translation string. Each case therefore asserts the key, the reason and the argument vector instead of message text, which keeps the suite independent of translation files.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcFriendlyErrorsIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcFriendlyErrorsIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcFriendlyErrorsIntegrationTest.java" <<FileLevel>> as file_LvcFriendlyErrorsIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcFriendlyErrorsIntegrationTest {
    component "LvcFriendlyErrorsIntegrationTest.java::<b>LvcFriendlyErrorsIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcFriendlyErrorsIntegrationTest.java::<b>friendlyErrorsHideUnexpectedRawDetails()</b>" <<FunctionLevel>> as m_2
    component "LvcFriendlyErrorsIntegrationTest.java::<b>friendlyErrorsMapTypedUnloadedChunks()</b>" <<FunctionLevel>> as m_3
    component "LvcFriendlyErrorsIntegrationTest.java::<b>friendlyErrorsMapTypedUnreadableCaptureChunks()</b>" <<FunctionLevel>> as m_4
    component "LvcFriendlyErrorsIntegrationTest.java::<b>friendlyErrorsMapWrappedTypedCheckoutPreflightUnloadedChunks()</b>" <<FunctionLevel>> as m_5
    component "LvcFriendlyErrorsIntegrationTest.java::<b>friendlyErrorsUseInterruptedMessageForRecoverySensitiveRestoreFailures()</b>" <<FunctionLevel>> as m_6
    component "LvcFriendlyErrorsIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "LvcUserActionException()" as ext_5
cloud "args()" as ext_4
cloud "assertEquals()" as ext_2
cloud "assertTrue()" as ext_6
cloud "expected()" as ext_7
cloud "message()" as ext_1
cloud "reason()" as ext_3
cloud "run()" as ext_8

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_3 --> ext_1
m_3 --> ext_5
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_6
m_3 --> ext_7
m_4 --> ext_5
m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_5 --> ext_5
m_5 --> ext_1
m_5 --> ext_2
m_5 --> ext_3
m_6 --> ext_5
m_6 --> ext_1
m_6 --> ext_2
m_6 --> ext_4
m_7 --> ext_8
@enduml
```

PlantUML sources: [light theme](LvcFriendlyErrorsIntegrationTest_decomposition_light.puml) · [dark theme](LvcFriendlyErrorsIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import java.io.IOException;
```

- `java.io.IOException`  -  the declared type of every variable the cases hand to `LvcFriendlyErrors.message(Operation, Exception)`; the typed `LvcUserActionException` also extends it.

---

## 3. Class Declaration

```java
final class LvcFriendlyErrorsIntegrationTest
{
```

A package-private `final` class with no superclass or interfaces, living beside `LvcFriendlyErrors` in `me.arnavpmr.lvc` so both the mapper and the exception type are visible without imports.

---

## 4. Constructor

```java
private LvcFriendlyErrorsIntegrationTest()
```

Empty private constructor that prevents instantiation; the class has no fields and exists only as a static namespace.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Registers five cases through `IntegrationTestSupport.run` in an order that isolates one mapping decision per case: direct typed reason, cause-chain unwrapping, recovery-sensitive wording, the second reason sharing the unloaded key, and the untyped fallback. `IntegrationTestSupport.run` prints `[PASS]`/`[FAIL]` and rethrows, so the first mismatched key, reason, or argument stops the remaining cases. The method has no setup or teardown and is safe to call more than once, because arguments and reasons are immutable per call.

---

## 6. `friendlyErrorsMapTypedUnloadedChunks()`

```java
private static void friendlyErrorsMapTypedUnloadedChunks()
```

Constructs an `LvcUserActionException` with `Reason.TRACKED_CHUNK_UNLOADED` and a message describing an unloaded restore target at `BlockPos{x=1,y=2,z=3}`, then calls `LvcFriendlyErrors.message(Operation.CHECKOUT, error)`. The assertions check the key `gitmatica.error.lvc_project.friendly_chunks_unloaded`, the preserved `TRACKED_CHUNK_UNLOADED` reason, `args()[0]` equal to `"Checkout"` (from `Operation.CHECKOUT.displayName()`), and `expected()` true. Because the message text is never asserted and no raw coordinate appears in the arguments, this case doubles as the baseline for "typed failures are translated, not echoed".

---

## 7. `friendlyErrorsMapWrappedTypedCheckoutPreflightUnloadedChunks()`

```java
private static void friendlyErrorsMapWrappedTypedCheckoutPreflightUnloadedChunks()
```

Builds the exact nesting the checkout preflight creates: the typed `TRACKED_CHUNK_UNLOADED` exception, an `IOException` naming the failing block and carrying the typed exception as cause, and an outer `IOException` naming chunk `0,0,0` and carrying the middle exception. `message(Operation.CHECKOUT, chunk)` must still report the unloaded key and reason, which exercises the loop in `LvcFriendlyErrors.findReason`  -  it follows `getCause()` and keeps a seen-set so a cyclic chain cannot loop forever. The case fails if the mapper inspects only the top-level type.

---

## 8. `friendlyErrorsUseInterruptedMessageForRecoverySensitiveRestoreFailures()`

```java
private static void friendlyErrorsUseInterruptedMessageForRecoverySensitiveRestoreFailures()
```

Reuses the typed unloaded cause but wraps it in an `IOException` that names the `scan/restore` phase, then calls the three-argument overload `message(Operation.CHECKOUT, chunk, true)`. The assertion expects `gitmatica.error.lvc_project.friendly_chunks_interrupted` instead of the unloaded key, with `args()[0]` still `"Checkout"`. This is the distinction the checkout task relies on: once block writes may have started, "chunks unloaded" would understate the situation, because the world needs recovery rather than a simple retry.

---

## 9. `friendlyErrorsMapTypedUnreadableCaptureChunks()`

```java
private static void friendlyErrorsMapTypedUnreadableCaptureChunks()
```

Creates a typed `TRACKED_CHUNK_UNREADABLE` failure from the world reader (message mentions `LvcIntPosition[x=1,y=2,z=3]`) and maps it with `Operation.SAVE_VERSION`. The two assertions on the key and the reason show the deliberate split: both chunk reasons render the same `friendly_chunks_unloaded` sentence, but `reason()` still returns `TRACKED_CHUNK_UNREADABLE`, so recovery and diagnostics code can tell a missing chunk from an unreadable one. `args()[0]` must be `"Save Version"`, confirming the operation name comes from the enum passed by the caller rather than from the exception.

---

## 10. `friendlyErrorsHideUnexpectedRawDetails()`

```java
private static void friendlyErrorsHideUnexpectedRawDetails()
```

Passes a plain `IOException` whose message embeds a content hash (`sha256:abc123`), chunk coordinates (`9,-2`) and a block position, and maps it with `Operation.MERGE_BRANCH`. The result must be the fallback key `gitmatica.error.lvc_project.friendly_unexpected`, a null `reason()`, `args()[0]` `"Merge Branch"`, and an `args()` array of length one  -  the length assertion is the guard that no internal detail was appended as an extra argument. This is the case that protects the default branch of the mapping from accidentally becoming a second, unvetted copy of the raw error text.
