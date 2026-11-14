# GitmaticaVerifierStartGuard — Software Detailed Design

> **API Documentation:** [GitmaticaVerifierStartGuard.md](./GitmaticaVerifierStartGuard.md)  
> **Source File:** [GitmaticaVerifierStartGuard.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifierStartGuard.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `isDirectStart()`](#6-isdirectstart)
- [7. `runDirectly()`](#7-rundirectly)


## Usage

The guard is entered by the two callers that start a verifier on Gitmatica's behalf: `LvcVerifierStartWorkflow`, immediately after its authoritative or remote scan sync succeeds, and `LvcTrackingOverlayService` when it creates or restarts a tracking overlay. It is read by the `startVerification` HEAD injection in `MixinSchematicVerifier`, which runs inside the same synchronous call stack on the client thread. The guard carries no lifecycle beyond a `ThreadLocal` frame set and removed within one start call, so async JGit work, task-scheduler ticks, and background scans never observe it. Because the flag is thread-local rather than static, starts issued from another thread cannot make the mixin treat unrelated user starts as internal.

---

## 1. Overview

Gitmatica replaces Litematica's verifier start sequence with its own scan-then-verify workflow, but that workflow must eventually call Litematica's original `startVerification`. For non-direct starts the mixin routes the call through `LvcVerifierStartWorkflow` and cancels it when Gitmatica takes over; without the guard, the workflow's own `startVerification` call would be intercepted and cancelled the same way, causing recursion or a duplicate scan. `GitmaticaVerifierStartGuard` marks exactly those calls that must reach Litematica unchanged; every other start keeps the interception path.

Nested scopes are deliberately supported: `runDirectly` records the previous value and only clears the thread-local when the outermost frame exits, so a Gitmatica routine that starts a verifier inside another guarded routine still sees `true`. Restoration uses `ThreadLocal.remove()` rather than writing `false` so the thread does not retain a stale entry. The invariant is that the flag is `true` if and only if at least one `runDirectly` frame of the current thread is on the stack, including when the guarded action throws.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaVerifierStartGuard.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifierStartGuard.java
skinparam packageStyle rectangle

rectangle "GitmaticaVerifierStartGuard.java" <<FileLevel>> as file_GitmaticaVerifierStartGuard {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaVerifierStartGuard {
    component "GitmaticaVerifierStartGuard.java::<b>GitmaticaVerifierStartGuard()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaVerifierStartGuard.java::<b>isDirectStart()</b>" <<FunctionLevel>> as m_2
    component "GitmaticaVerifierStartGuard.java::<b>runDirectly()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "remove()" as ext_2
cloud "run()" as ext_1

m_3 --> ext_1
m_3 --> ext_2
@enduml
```

PlantUML sources: [light theme](GitmaticaVerifierStartGuard_decomposition_light.puml) · [dark theme](GitmaticaVerifierStartGuard_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.verifier;
```

The file declares no imports; it uses only `java.lang` types (`ThreadLocal`, `Runnable`, `Boolean`) and the primitive `boolean`.

---

## 3. Class Declaration

```java
public final class GitmaticaVerifierStartGuard
{
```

`final` with a private constructor: a static-only helper that cannot be subclassed or instantiated, keeping the thread-local as the sole piece of state.

---

## 4. Instance Fields

```java
private static final ThreadLocal<Boolean> DIRECT_START;
```

| Field | Type | Description |
|-------|------|-------------|
| `DIRECT_START` | `ThreadLocal<Boolean>` | Per-thread guard value created with `ThreadLocal.withInitial(() -> false)`; read by `isDirectStart`, written by `runDirectly`, and never exposed outside the class. |

---

## 5. Constructor

```java
private GitmaticaVerifierStartGuard()
```

Empty private constructor that enforces the non-instantiable design. It performs no initialization because the only field is a static thread-local initialized at class-initialization time.

---

## 6. `isDirectStart()`

```java
public static boolean isDirectStart()
```

Returns `DIRECT_START.get()`. The `ThreadLocal` supplier initializes a calling thread's slot to `false` on first access, so a thread that never entered `runDirectly` reports `false` without null handling. `MixinSchematicVerifier` calls this at the head of its `startVerification` injection and returns immediately when it is `true`, leaving the vanilla/Litematica call uncancelled; no state is modified by the query.

---

## 7. `runDirectly()`

```java
public static void runDirectly(Runnable action)
```

Captures the current thread's previous value, sets the flag to `true`, and runs `action` inside a `try` whose `finally` restores the prior state: if `previous` was `true` the flag is set to `true` again (the redundant write keeps the restore symmetric), otherwise `ThreadLocal.remove()` discards the entry. This makes nested guarded starts safe, because the inner frame restores the outer frame's `true` rather than clearing it, and the outermost frame restores the thread's initial `false`. Exceptions thrown by `action` are not caught: the `finally` restores the guard and the exception propagates to the caller, so a failed internal start cannot leave the thread permanently marked as direct.
