# GitmaticaTaskSchedulers — Software Detailed Design

> **API Documentation:** [GitmaticaTaskSchedulers.md](./GitmaticaTaskSchedulers.md)  
> **Source File:** [GitmaticaTaskSchedulers.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/task/GitmaticaTaskSchedulers.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `removeTasksIf()`](#5-removetasksif)


## Usage

`GitmaticaTaskSchedulers` is called only from [`LvcTaskRegistry`](../../../task/LvcTaskRegistry.md)'s `abortActiveOperationForWorldUnload`, from the pre world-load hook, once for `TaskScheduler.getInstanceClient()` and once for `getInstanceServer()` (the server call sits in a `finally` block, so it still runs if the client prune throws). The adapter exists because [`GitmaticaTaskScheduler`](./GitmaticaTaskScheduler.md) is implemented by `MixinTaskScheduler`; headless integration tests run without applying mixins, so a direct cast to that interface would fail there. There is no lifecycle and no mutable state, and the calls happen on the client thread as part of world unload.

---

## 1. Overview

Gitmatica has to cancel its own tasks when a world unloads, but Litematica's public `TaskScheduler` API exposes only `getAllTasks()` and `removeTask()`, which cannot see tasks queued for the next tick and do not stop a task as part of removal. `MixinTaskScheduler` closes that gap by implementing `GitmaticaTaskScheduler` with `gitmatica$removeTasksIf`, which synchronizes on the scheduler, snapshots both `tasks` and `tasksToAdd`, and removes matching entries from both lists after calling `ITask.stop()`. This class hides that mixin dependency behind a single `instanceof` check and keeps a public-API fallback so the same cancellation path can run in tests and in any runtime where the mixin was not applied.

The branch is the only logic: there is no state, cache, or retry. In the mixed path the predicate runs while the scheduler monitor is held, which is what allows removal to be reentrant with `MixinTaskScheduler`'s overwritten `runTasks`; a predicate that tries to acquire other locks or start scheduler work would extend that critical section and must therefore stay trivial. The fallback path cannot reach the add queue and does not call `stop()` explicitly, so on a non-mixed scheduler it removes only tasks already present in the active list; that is acceptable because the fallback exists for headless tests, where the queue and task lifecycle are not exercised.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaTaskSchedulers.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/task/GitmaticaTaskSchedulers.java
skinparam packageStyle rectangle

rectangle "GitmaticaTaskSchedulers.java" <<FileLevel>> as file_GitmaticaTaskSchedulers {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaTaskSchedulers {
    component "GitmaticaTaskSchedulers.java::<b>GitmaticaTaskSchedulers()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaTaskSchedulers.java::<b>removeTasksIf()</b>" <<FunctionLevel>> as m_2
  }
}

m_2 --> m_2
@enduml
```

PlantUML sources: [light theme](GitmaticaTaskSchedulers_decomposition_light.puml) · [dark theme](GitmaticaTaskSchedulers_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.task;
```

```java
import java.util.function.Predicate;

import fi.dy.masa.litematica.scheduler.ITask;
import fi.dy.masa.litematica.scheduler.TaskScheduler;
```

- `java.util.function.Predicate`  -  the caller-supplied task test used by both removal paths.
- Litematica `ITask` and `TaskScheduler`  -  the task type passed to the predicate and the scheduler being pruned; the mixin capability interface is in the same package and needs no import.

---

## 3. Class Declaration

```java
public final class GitmaticaTaskSchedulers
{
```

`final` with a private constructor: a static-only adapter with no state and no extension point.

---

## 4. Constructor

```java
private GitmaticaTaskSchedulers()
```

Empty private constructor that documents and enforces the non-instantiable design; it has no initialization work because the class declares no fields.

---

## 5. `removeTasksIf()`

```java
public static void removeTasksIf(
        TaskScheduler scheduler, Predicate<ITask> predicate)
```

First checks `scheduler instanceof GitmaticaTaskScheduler`; when true it calls `extension.gitmatica$removeTasksIf(predicate)` and returns, so the mixin decides how to walk the scheduler's internal lists and stop tasks. When false, it iterates `scheduler.getAllTasks()`, evaluates `predicate.test(task)` for each entry, and calls `scheduler.removeTask(task)` on a match, then finishes. The method returns nothing and has no null checks: a null scheduler fails in the fallback branch when `getAllTasks` is invoked, and a null predicate fails when the first task is tested. Any exception from the predicate or from Litematica is allowed to propagate, which in the world-unload caller aborts the remaining cleanup for that phase.
