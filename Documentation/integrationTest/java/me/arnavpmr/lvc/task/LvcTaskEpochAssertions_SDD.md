# LvcTaskEpochAssertions — Software Detailed Design

> **API Documentation:** [LvcTaskEpochAssertions.md](./LvcTaskEpochAssertions.md)  
> **Source File:** [LvcTaskEpochAssertions.java](../../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/task/LvcTaskEpochAssertions.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `assertWorldUnloadInvalidatesPreviousEpoch()`](#5-assertworldunloadinvalidatespreviousepoch)
- [6. `assertSpecializedTasksAreWorldBound()`](#6-assertspecializedtasksareworldbound)
- [7. `assertWorldBound()`](#7-assertworldbound)


## Usage

When a world unloads, Litematica tasks from the old world may still finish and call their completion listeners; Gitmatica must not let those stale callbacks touch the new world's repository state. `LvcTaskEpoch` captures the registry's world epoch and guards an `ICompletionListener` so it only forwards while that epoch is current, and these assertions prove the guard works. They are called from `LvcTaskRegistryIntegrationTest.runAll()` in the plain `integrationTest` JVM, inside the same process that bootstraps Minecraft, but they touch only static registry state  -  no world, no scheduler and no repository. Because `abortActiveOperationForWorldUnload()` increments the process-wide epoch, the assertions must not run concurrently with any other registry-sensitive case.

---

## 1. Overview

`LvcTaskRegistry` maintains a monotonically increasing `worldEpoch` that is bumped exactly once per `abortActiveOperationForWorldUnload()` call. `LvcTaskEpoch.capture()` snapshots it, `isCurrent()` compares the snapshot against the live value, and `guard(ICompletionListener)` returns a wrapper that forwards `onTaskCompleted`/`onTaskAborted` only when `isCurrent()` still holds (a null listener stays null). The first assertion exercises that whole chain: capture, guard, unload, then verify suppression. It is the executable proof that a task from a previous world cannot deliver completion into the new one.

The second assertion covers the other half of the fencing mechanism. `abortActiveOperationForWorldUnload()` removes LVC tasks from both the client and server Litematica schedulers using the predicate `task instanceof LvcWorldTask`, so any task that manages world state must implement that interface. `LvcSparseCommandPasteTask` and `LvcAuthoritativeClientSyncTask` are the specialized tasks that do so, and the check is a class-literal assignability test rather than an instantiation, so it needs no world and cannot fail for environmental reasons  -  only a source change can break it.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskEpochAssertions.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/task/LvcTaskEpochAssertions.java
skinparam packageStyle rectangle

rectangle "LvcTaskEpochAssertions.java" <<FileLevel>> as file_LvcTaskEpochAssertions {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTaskEpochAssertions {
    component "LvcTaskEpochAssertions.java::<b>ICompletionListener()</b>" <<FunctionLevel>> as m_1
    component "LvcTaskEpochAssertions.java::<b>LvcTaskEpochAssertions()</b>" <<FunctionLevel>> as m_2
    component "LvcTaskEpochAssertions.java::<b>assertSpecializedTasksAreWorldBound()</b>" <<FunctionLevel>> as m_3
    component "LvcTaskEpochAssertions.java::<b>assertWorldBound()</b>" <<FunctionLevel>> as m_4
    component "LvcTaskEpochAssertions.java::<b>assertWorldUnloadInvalidatesPreviousEpoch()</b>" <<FunctionLevel>> as m_5
    component "LvcTaskEpochAssertions.java::<b>onTaskAborted()</b>" <<FunctionLevel>> as m_6
    component "LvcTaskEpochAssertions.java::<b>onTaskCompleted()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "abortActiveOperationForWorldUnload()" as ext_3
cloud "capture()" as ext_1
cloud "guard()" as ext_2
cloud "isCurrent()" as ext_4

m_1 --> m_7
m_1 --> m_6
m_3 --> m_4
m_5 --> ext_1
m_5 --> ext_2
m_5 --> m_1
m_5 --> m_7
m_5 --> m_6
m_5 --> ext_3
m_5 --> ext_4
@enduml
```

PlantUML sources: [light theme](LvcTaskEpochAssertions_decomposition_light.puml) · [dark theme](LvcTaskEpochAssertions_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import fi.dy.masa.malilib.interfaces.ICompletionListener;
```

- `fi.dy.masa.malilib.interfaces.ICompletionListener`  -  the two-callback interface that `LvcTaskEpoch.guard` wraps and that the anonymous counting listener implements.

`LvcTaskEpoch`, `LvcTaskRegistry`, `LvcWorldTask`, `LvcSparseCommandPasteTask` and `LvcAuthoritativeClientSyncTask` are in the same package, so they are referenced without imports.

---

## 3. Class Declaration

```java
public final class LvcTaskEpochAssertions
{
```

A `public final` class with no superclass or interfaces. The visibility is wider than the other integration helpers on purpose: the calling suite (`LvcTaskRegistryIntegrationTest`) is in `me.arnavpmr.lvc`, a different package, so the class and its two assertion methods must be public. The remaining helper is private.

---

## 4. Constructor

```java
private LvcTaskEpochAssertions()
```

Empty private constructor that prevents instantiation; the class declares no fields, so there is nothing to initialize and the static assertion methods are the only entry points.

---

## 5. `assertWorldUnloadInvalidatesPreviousEpoch()`

```java
public static void assertWorldUnloadInvalidatesPreviousEpoch()
```

Captures `LvcTaskEpoch previousEpoch = LvcTaskEpoch.capture()`, then counts callbacks through `int[] callbackCount = { 0 }` because an anonymous class cannot mutate a local. The counted `ICompletionListener` increments the array from both `onTaskCompleted()` and `onTaskAborted()`, and `previousEpoch.guard(...)` returns the wrapper that consults `isCurrent()`. The method then calls `LvcTaskRegistry.abortActiveOperationForWorldUnload()` (which bumps the epoch and clears ownership) and throws `AssertionError("world unload must invalidate callbacks captured in the previous task epoch")` if `previousEpoch.isCurrent()` is still true. Finally it invokes both callbacks on the guarded listener and throws `AssertionError("callbacks from the previous task epoch must be suppressed")` if `callbackCount[0] != 0`. Note that it aborts even when no operation is owned, because the abort is also the epoch bump.

---

## 6. `assertSpecializedTasksAreWorldBound()`

```java
public static void assertSpecializedTasksAreWorldBound()
```

Delegates to `assertWorldBound` for the two class literals `LvcSparseCommandPasteTask.class` and `LvcAuthoritativeClientSyncTask.class`. The method exists so the registry suite can assert the invariant for every specialized task in one place instead of repeating class literals; a new world-touching task should be added here. It does not instantiate the tasks, so it cannot detect a broken constructor  -  only a broken type relationship.

---

## 7. `assertWorldBound()`

```java
private static void assertWorldBound(Class<?> taskClass)
```

Evaluates `LvcWorldTask.class.isAssignableFrom(taskClass)` and, when false, throws `AssertionError(taskClass.getSimpleName() + " must participate in world unload fencing")`. That string is the contract: implementing `LvcWorldTask` is what makes `LvcTaskRegistry.isLvcTask` recognise the task and remove it from both `TaskScheduler` instances during a world unload, so a task that stops implementing the interface silently survives an unload.
