# LvcUserActionException — Software Detailed Design

> **API Documentation:** [LvcUserActionException.md](./LvcUserActionException.md)  
> **Source File:** [LvcUserActionException.java](../../../../../../../src/main/java/me/arnavpmr/lvc/LvcUserActionException.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. Constructor (Throwable)](#6-constructor-throwable)
- [7. `reason()`](#7-reason)
- [8. `Reason()`](#8-reason)


## Usage

Semantic tasks, world-access helpers, capture, and branch merge throw this exception when they detect a condition the player can fix, instead of propagating a raw JGit or Minecraft failure. Task error handling catches the exception and calls [`LvcFriendlyErrors`](./LvcFriendlyErrors.md) to translate its reason, and the message is logged with the rest of the failure context; several synchronous GUI paths also display `getMessage()` directly. It is a checked `IOException`, so it flows through the same `throws IOException` paths as ordinary storage errors and needs no changes to the task-scheduler interfaces. Instances are immutable and may cross from an async task thread back to the client thread that reports the error.

---

## 1. Overview

The type gives LVC failures a machine-readable category without inventing a parallel exception hierarchy. Each throw site chooses a `Reason` constant that describes what the player did wrong or what world state is missing, and writes a message that names the concrete position, world, or project involved; code that only needs to distinguish "user-fixable" from "unexpected" inspects `reason()` rather than parsing text. `LvcFriendlyErrors.findReason` relies on that: it walks a cause chain, returns the first `Reason` it finds, and maps it to a translation key.

Extending `IOException` is what makes the category cheap to adopt. Repository, capture, and semantic methods already declare `throws IOException`, so a throw site can raise a user-action condition without widening any signature, and task code that treats an `IOException` as a normal failure keeps working. Ordinary I/O problems therefore do not need to be converted: they stay as plain `IOException` and end up in the generic "unexpected" message, while this class marks the subset the GUI knows how to explain.

The invariant the class protects is that a user-action failure always has a reason. The reason is final and null-checked in both constructors, so neither `findReason` nor the GUI switch has to handle a missing category, and an exception of this type found anywhere on a cause chain is a reliable signal that the failure is actionable.

Nested types:

- `Reason`  -  closed set of recognized conditions: `TRACKED_CHUNK_UNLOADED`, `TRACKED_CHUNK_UNREADABLE`, `OUT_OF_WORLD_BOUNDS`, `WRONG_DIMENSION`, `NO_AUTHORITATIVE_WORLD`, `MISSING_PLACEMENT`, `MISSING_HEAD`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcUserActionException.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/LvcUserActionException.java
skinparam packageStyle rectangle

rectangle "LvcUserActionException.java" <<FileLevel>> as file_LvcUserActionException {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcUserActionException {
    component "LvcUserActionException.java::<b>LvcUserActionException()</b>" <<FunctionLevel>> as m_1
    component "LvcUserActionException.java::<b>reason()</b>" <<FunctionLevel>> as m_2
  }
}

@enduml
```

PlantUML sources: [light theme](LvcUserActionException_decomposition_light.puml) · [dark theme](LvcUserActionException_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import java.io.IOException;
import java.util.Objects;
```

- `java.io.IOException`  -  the superclass, chosen so the exception fits methods that already declare `throws IOException`.
- `java.util.Objects`  -  `requireNonNull` guard for the reason in both constructors.

---

## 3. Class Declaration

```java
public class LvcUserActionException extends IOException
{
```

A public, non-final checked exception. It is not final so a future throw site can specialize the type, and it adds only one field to the JDK superclass rather than duplicating message and cause handling.

---

## 4. Instance Fields

```java
private final Reason reason;
```

| Field | Type | Description |
|-------|------|-------------|
| `reason` | `Reason` | Failure category assigned by the constructor after a null check; final and never exposed for mutation. |

---

## 5. Constructor

```java
public LvcUserActionException(Reason reason, String message)
```

Calls `super(message)` first, then evaluates `Objects.requireNonNull(reason, "reason")` and assigns the result to the field. A null reason therefore throws `NullPointerException("reason")` even though the message has already been stored in the superclass; the object is not published in that case. The message is not validated and may be null, which produces an exception with no message text but a valid reason.

---

## 6. Constructor (Throwable)

```java
public LvcUserActionException(Reason reason, String message, Throwable cause)
```

Identical to the two-argument constructor plus `super(message, cause)`, so the originating `IOException`, JGit failure, or other throwable remains reachable through `getCause()` and appears in logged stack traces. The same post-`super` null check applies to the reason. It exists for throw sites where a lower-level failure explains the condition and should not be lost.

---

## 7. `reason()`

```java
public Reason reason()
```

Returns the final `reason` field. It is a plain accessor with no lazy computation or null handling, and it is the only public state the class exposes; `LvcFriendlyErrors.findReason` calls it on the first instance of this type found on a cause chain.

---

## 8. `Reason()`

```java
public enum Reason
```

Declares the nested enum with seven constants and no explicit constructor, fields, or methods. The set is intentionally closed: `LvcFriendlyErrors.message` switches over every constant without a `default` branch, so adding a reason breaks compilation of the mapping until a key and lang entry are supplied. The constants describe world and project state rather than code paths, which keeps the explanation attached to the condition instead of to the throw site.
