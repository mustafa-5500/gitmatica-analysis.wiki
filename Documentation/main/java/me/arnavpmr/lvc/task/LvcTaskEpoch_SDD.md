# LvcTaskEpoch — Software Detailed Design

> **API Documentation:** [LvcTaskEpoch.md](./LvcTaskEpoch.md)  
> **Source File:** [LvcTaskEpoch.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcTaskEpoch.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `capture()`](#5-capture)
- [6. `isCurrent()`](#6-iscurrent)
- [7. `guard()`](#7-guard)


## Usage

Epochs are captured at task construction: `LvcTaskBase` does it for every `LvcTaskBase` subclass, while `LvcAuthoritativeClientSyncTask` and `LvcSparseCommandPasteTask` hold their own field because they extend Litematica tasks instead. The captured token is then checked at three points: `shouldRemove()` (to drop the task after an unload), deferred client-thread work in `LvcAuthoritativeClientSyncTask.execute` (to skip refreshing render sections of a dead world), and inside `guard`-wrapped completion listeners. All of this runs on the tick thread or the client thread; the comparison itself is synchronized in `LvcTaskRegistry`, so no additional locking is needed here.

---

## 1. Overview

When Minecraft unloads a world, Litematica's task schedulers may still hold tasks whose callbacks close over the old `Level`, `SchematicPlacement` or render sections. `LvcTaskRegistry.abortActiveOperationForWorldUnload()` increments a monotonically increasing `worldEpoch` while it clears active operations and removes LVC tasks from both schedulers, so a task created before the unload holds a value that no longer matches. `LvcTaskEpoch` packages that comparison into an immutable value object with three operations: capture, compare and guard.

The invariant is that a captured epoch never changes after construction, so a task can store it in a `final` field and re-check it at any later point. The guard deliberately drops callbacks rather than throwing, which keeps `TaskScheduler` unwinding cleanly during a world unload; in `LvcTaskBase` the stale branch returns before `LvcTaskRegistry.release`, relying on the unload path having already cleared the registry.

Collaborators are `LvcTaskRegistry` (the only source of epoch values, also the only place the counter changes) and malilib's `ICompletionListener` (the callback contract being guarded).

Nested types: none. The `guard` wrapper is an anonymous class, not a declared nested type.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskEpoch.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcTaskEpoch.java
skinparam packageStyle rectangle

rectangle "LvcTaskEpoch.java" <<FileLevel>> as file_LvcTaskEpoch {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTaskEpoch {
    component "LvcTaskEpoch.java::<b>LvcTaskEpoch()</b>" <<FunctionLevel>> as m_1
    component "LvcTaskEpoch.java::<b>capture()</b>" <<FunctionLevel>> as m_2
    component "LvcTaskEpoch.java::<b>guard()</b>" <<FunctionLevel>> as m_3
    component "LvcTaskEpoch.java::<b>isCurrent()</b>" <<FunctionLevel>> as m_4
    component "LvcTaskEpoch.java::<b>onTaskAborted()</b>" <<FunctionLevel>> as m_5
    component "LvcTaskEpoch.java::<b>onTaskCompleted()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "ICompletionListener()" as ext_3
cloud "currentWorldEpoch()" as ext_1
cloud "isCurrentWorldEpoch()" as ext_2

m_1 <--> m_2
m_1 <--> m_1
m_1 --> ext_1
m_1 <--> m_4
m_1 --> ext_2
m_1 <--> m_3
m_1 --> ext_3
m_1 --> m_6
m_1 --> m_5
m_2 <--> m_1
m_2 --> ext_1
m_3 --> ext_3
m_3 --> m_6
m_3 <--> m_4
m_3 --> m_5
m_4 --> ext_2
m_5 <--> m_4
m_5 --> m_5
m_6 <--> m_4
m_6 --> m_6
@enduml
```

PlantUML sources: [light theme](LvcTaskEpoch_decomposition_light.puml) · [dark theme](LvcTaskEpoch_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import javax.annotation.Nullable;
import fi.dy.masa.malilib.interfaces.ICompletionListener;
```

- `javax.annotation.Nullable`  -  marks the null-in/null-out behavior of `guard` and of its parameter.
- `ICompletionListener`  -  the malilib interface whose `onTaskCompleted`/`onTaskAborted` callbacks are wrapped.

The record has no Minecraft, file or JGit dependencies; it only talks to `LvcTaskRegistry` inside the same package.

---

## 3. Class Declaration

```java
record LvcTaskEpoch(long value)
{
```

A package-private record with a single component: immutable, value-comparable by the generated `equals`/`hashCode`, and cheap to copy. The canonical constructor and the `value()` accessor are implicit, and equality is plain record equality over `value`, so two epochs captured in the same world generation are equal. Visibility is package-private because the token is an internal coordination detail of the task package.

---

## 4. Instance Fields

```java
private final long value;
```

| Field | Type | Description |
|-------|------|-------------|
| `value` | `long` | Snapshot of `LvcTaskRegistry`'s world epoch, declared as the record component; `final` by record semantics and never reassigned. |

The component is declared in the record header, so the compiler generates the field, the canonical constructor and the `value()` accessor; there is no explicit constructor to document.

---

## 5. `capture()`

```java
static LvcTaskEpoch capture()
```

Reads the registry's current epoch through `LvcTaskRegistry.currentWorldEpoch()` and returns `new LvcTaskEpoch(value)`. The registry method is `static synchronized`, so the read observes a consistent counter even if a world unload is aborting operations on another thread. Capturing at construction time is what makes the token describe "the world this task belongs to".

---

## 6. `isCurrent()`

```java
boolean isCurrent()
```

Compares the captured `value` with the registry's live counter via `LvcTaskRegistry.isCurrentWorldEpoch(this.value)`, which returns `epoch == worldEpoch` under the registry lock. It has no side effects and is safe to call repeatedly; `LvcTaskBase.shouldRemove()` calls it on every scheduler poll, and the deferred callback calls it once more immediately before delivering results.

---

## 7. `guard()`

```java
@Nullable
ICompletionListener guard(@Nullable ICompletionListener listener)
```

Null-in, null-out: a `null` listener returns `null` so callers can forward `setCompletionListener(null)` without installing a useless wrapper. Otherwise it returns an anonymous `ICompletionListener` whose `onTaskCompleted` and `onTaskAborted` each re-check `isCurrent()` and only then forward to the delegate. Because the wrapper is an inner class of the record, it captures the immutable epoch instance, so the comparison always uses the value captured by this epoch rather than a later one. Callbacks for a stale epoch are dropped silently, which prevents a completed task from mutating placements or render state that belonged to an unloaded world.
