# GitmaticaTaskScheduler — Software Detailed Design

> **API Documentation:** [GitmaticaTaskScheduler.md](./GitmaticaTaskScheduler.md)  
> **Source File:** [GitmaticaTaskScheduler.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/task/GitmaticaTaskScheduler.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$removeTasksIf()`](#4-gitmaticaremovetasksif)


## Usage

`GitmaticaTaskScheduler` is a runtime capability, not a constructed object: `MixinTaskScheduler` makes Litematica's `TaskScheduler` implement it when the required client mixin set is applied at startup. It is reached through [`GitmaticaTaskSchedulers`](./GitmaticaTaskSchedulers.md); the only production caller is [`LvcTaskRegistry.abortActiveOperationForWorldUnload()`](../../../task/LvcTaskRegistry.md), which clears LVC tasks from the client and server scheduler singletons while unload is in progress. Removal runs on the client thread that drains the scheduler and synchronizes on the scheduler instance, so it can run between, or during, `runTasks()` passes without corrupting the task lists.

---

## 1. Overview

Litematica's `TaskScheduler` keeps its work in two private lists: `tasks` for initialized tasks and `tasksToAdd` for tasks queued during the current pass. It offers no public way to drop a subset of those tasks by predicate, and Gitmatica needs one at world unload, when LVC tasks that reference the old world must be stopped before the registry accepts work for a new world. Declaring the capability as an interface keeps `me.arnavpmr.lvc.task` free of Litematica-internal casts: `MixinTaskScheduler` implements the interface on the scheduler and performs the list surgery, so every access to the scheduler's private `tasks` and `tasksToAdd` fields stays inside one mixin.

The contract's useful invariant is coverage: a matching task is stopped and removed from both lists, so a task that was queued for the next pass cannot survive cancellation and later be promoted into `tasks`. `MixinTaskScheduler` also `@Overwrite`s `runTasks()` to iterate `new ArrayList<>(this.tasks)` for the same reason — LVC cancellation can remove tasks reentrantly during execution. The `gitmatica$` prefix keeps the added method distinct from Litematica's own `TaskScheduler` members.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaTaskScheduler.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/task/GitmaticaTaskScheduler.java
skinparam packageStyle rectangle

rectangle "GitmaticaTaskScheduler.java" <<FileLevel>> as file_GitmaticaTaskScheduler {
}

@enduml
```

PlantUML sources: [light theme](GitmaticaTaskScheduler_decomposition_light.puml) · [dark theme](GitmaticaTaskScheduler_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.task;
```

```java
import java.util.function.Predicate;

import fi.dy.masa.litematica.scheduler.ITask;
```

- `java.util.function.Predicate` — the removal filter accepted by the single method.
- `fi.dy.masa.litematica.scheduler.ITask` — the task type the scheduler queues; the predicate receives these instances.

The interface does not name `TaskScheduler` in its own source, so the adapter class can take a plain `TaskScheduler` and test it for the capability.

---

## 3. Class Declaration

```java
public interface GitmaticaTaskScheduler
{
```

A plain `public` interface with no supertypes, fields, or constructors and a single abstract method, implemented only by `MixinTaskScheduler` (a package-private `@Mixin(TaskScheduler.class) abstract class`). The mixin is listed in the `client` array of the required `gitmatica.mixins.json`, so the cast used by callers succeeds in the normal client runtime; the capability is absent wherever that mixin has not been applied.

---

## 4. `gitmatica$removeTasksIf()`

```java
void gitmatica$removeTasksIf(Predicate<ITask> predicate);
```

The method removes matching tasks from both scheduler lists. `MixinTaskScheduler` implements it by entering `synchronized (this)` and delegating to its `gitmatica$removeMatching` helper once per list; that helper walks `new ArrayList<>(source)`, skips an element that a reentrant removal already unlinked, tests the predicate, and on a match calls `task.stop()` and then `source.remove(task)`. The snapshot is what makes the sweep safe while `runTasks()` is iterating, and the membership re-check prevents stopping an already-removed task twice.

`LvcTaskRegistry.abortActiveOperationForWorldUnload()` is the only production caller: it removes tasks matching `LvcTaskRegistry::isLvcTask` from the client scheduler and, in a `finally` block, from the server scheduler, so a failure on the first does not leave the second populated. When a scheduler is not an instance of this interface, [`GitmaticaTaskSchedulers.removeTasksIf(...)`](./GitmaticaTaskSchedulers.md) falls back to `getAllTasks()`/`removeTask()`, which covers headless contexts where Mixin has not run but does not see `tasksToAdd`; a predicate used with both paths must therefore be null-safe and side-effect-free.
