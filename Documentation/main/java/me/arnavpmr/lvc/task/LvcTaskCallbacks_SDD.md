# LvcTaskCallbacks — Software Detailed Design

> **API Documentation:** [LvcTaskCallbacks.md](./LvcTaskCallbacks.md)  
> **Source File:** [LvcTaskCallbacks.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcTaskCallbacks.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `of()`](#6-of)


## Usage

The record is the hand-off point between a GUI action and a task engine. GUI workflow methods such as `LvcCheckoutWorkflow` and `LvcOperationCoordinator` build a callback set immediately before constructing a task; the lambdas close over the controller, the `LvcOperationHandle`, and the target commit or branch, and then run when the task stops. `LvcTaskBase` stores the record in a final field for the task's lifetime and delivers exactly one of the three handlers on the client thread, after checking that the task's world epoch is still current. Code that drives Litematica tasks directly, such as `LvcAuthoritativeScanSync`, invokes the same consumers itself and therefore decides the thread on which they run.

---

## 1. Overview

A Gitmatica operation can end in three ways that the GUI must distinguish: the task produced a result, it failed with an exception, or it was aborted before either happened (typically because the world unloaded or the user cancelled). `LvcTaskCallbacks` groups one handler for each outcome so a task constructor takes a single parameter instead of three unrelated functional objects, and so every engine and every call site uses the same shape. The result type is a type parameter, which lets a task declare `LvcTaskCallbacks<LvcSemanticCheckoutTask.Result>` and have the success lambda receive the exact result type.

The record enforces only that the three handlers are non-null; it does not enforce delivery order, at-most-once semantics, or threading. Those are properties of the caller: `LvcTaskBase` has a `callbackDelivered` flag and a `taskEpoch` check, posts to the client thread through `Minecraft.getInstance().execute`, releases the operation handle before dispatching, and then calls one of the three handlers. `LvcAuthoritativeScanSync` reuses the supplied `failure()` and `aborted()` handlers in nested tasks and calls `success()`/`aborted()` directly from task callbacks and completion listeners, so a handler that touches client-only state cannot assume every path has already marshalled to the client thread. The record is immutable and its handler references are never null, which is what lets the task framework call them without further checks.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskCallbacks.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcTaskCallbacks.java
skinparam packageStyle rectangle

rectangle "LvcTaskCallbacks.java" <<FileLevel>> as file_LvcTaskCallbacks {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTaskCallbacks {
    component "LvcTaskCallbacks.java::<b>of()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcTaskCallbacks_decomposition_light.puml) · [dark theme](LvcTaskCallbacks_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.util.Objects;
import java.util.function.Consumer;
```

- `java.util.Objects`  -  `requireNonNull` guards in the compact constructor.
- `java.util.function.Consumer`  -  the success and failure handler types.

`Runnable` is used for the abort handler but comes from `java.lang` and needs no import.

---

## 3. Class Declaration

```java
public record LvcTaskCallbacks<T>(Consumer<T> success, Consumer<Exception> failure, Runnable aborted)
{
```

A public generic record: it is implicitly final, and the record machinery generates private final fields, the `success()`, `failure()`, and `aborted()` accessors, and value-based `equals`, `hashCode`, and `toString`. An explicit compact constructor is declared below, which is the only place validation happens. The record implements no interfaces and has no base class, so it is a pure value carrier.

---

## 4. Instance Fields

```java
private final Consumer<T> success;
private final Consumer<Exception> failure;
private final Runnable aborted;
```

| Field | Type | Description |
|-------|------|-------------|
| `success` | `Consumer<T>` | Handler invoked with the task's result on successful completion; assigned by the compact constructor after the null check, never mutated. |
| `failure` | `Consumer<Exception>` | Handler invoked with the exception recorded by `LvcTaskBase.fail`; assigned after the null check. |
| `aborted` | `Runnable` | Handler invoked when a task stops without a result or failure; assigned after the null check. |

The three fields are the record components; there is no extra state, no cached wrapping, and no defensive copy.

---

## 5. Constructor

```java
public LvcTaskCallbacks(Consumer<T> success, Consumer<Exception> failure, Runnable aborted)
```

The compact constructor runs three `Objects.requireNonNull` checks in component order: `success` with message `"success"`, `failure` with `"failure"`, and `aborted` with `"aborted"`. Any null therefore throws `NullPointerException` before the implicit field assignments, so a half-populated callback set cannot exist. Nothing else is validated or normalized: a handler that does nothing, logs, or captures a closed screen is accepted, and the same handler instance may be shared with other tasks.

---

## 6. `of()`

```java
public static <T> LvcTaskCallbacks<T> of(Consumer<T> success, Consumer<Exception> failure, Runnable aborted)
```

Returns `new LvcTaskCallbacks<>(success, failure, aborted)`. The factory exists purely for call-site readability and type inference: GUI code writes `LvcTaskCallbacks.of(result -> ..., e -> ..., () -> ...)` and the compiler derives `T` from the task constructor it is passed to. All validation is delegated to the compact constructor, so the factory behaves identically to the constructor for null arguments.
