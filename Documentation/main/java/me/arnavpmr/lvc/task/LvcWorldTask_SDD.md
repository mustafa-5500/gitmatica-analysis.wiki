# LvcWorldTask — Software Detailed Design

> **API Documentation:** [LvcWorldTask.md](./LvcWorldTask.md)  
> **Source File:** [LvcWorldTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcWorldTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)


## Usage

`LvcWorldTask` has no methods and is never invoked through its own type. Its only role appears during a world unload, when `LvcTaskRegistry.abortActiveOperationForWorldUnload` clears the active operation, runs its abort cleanup, and then calls `GitmaticaTaskSchedulers.removeTasksIf` for the client scheduler and, in a `finally` block, for the server scheduler, using `LvcTaskRegistry::isLvcTask` as the predicate. That predicate is the `instanceof LvcWorldTask` test, so implementing the interface is what makes a task eligible for removal and for `stop()` before it can touch a world that is going away. All Gitmatica task engines inherit the marker through `LvcTaskBase`; the two specialized tasks that cannot extend it implement the interface directly.

---

## 1. Overview

The interface exists so the task registry can recognize "a Gitmatica task" without knowing any concrete task class or its generic result type. Litematica's scheduler holds `ITask` instances, and the world-unload path must remove Gitmatica tasks from both `TaskScheduler` instances; a dedicated marker gives that cleanup one stable type test. `LvcTaskBase` implements it once for the whole task hierarchy, while `LvcSparseCommandPasteTask` (which extends Litematica's `TaskPasteSchematicPerChunkCommand`) and `LvcAuthoritativeClientSyncTask` (which extends Litematica's `TaskBase` directly) declare it themselves because they sit outside that hierarchy.

The marker intentionally carries no state and no epoch logic. World-epoch fencing lives in `LvcTaskEpoch` and in each task's `shouldRemove()`/`stop()`; this interface only answers the question "should the registry stop and remove this task during a world unload?". The removal itself is implemented by `GitmaticaTaskSchedulers`, which uses the `GitmaticaTaskScheduler` mixin extension when present and otherwise iterates `getAllTasks()` and calls `removeTask`. The mixin's `gitmatica$removeTasksIf` walks both the live list and the pending list, calling `stop()` before removing each match, which prevents a queued-but-not-yet-initialized task from starting after the unload. The integration suite asserts `LvcSparseCommandPasteTask` and `LvcAuthoritativeClientSyncTask` are assignable to this interface, so a future task that bypasses `LvcTaskBase` cannot silently drop out of the fencing.

Because the interface is package-private, only classes in `me.arnavpmr.lvc.task` can implement it. That is deliberate: the predicate is an internal cleanup hook, not a public extension point, and an unrelated mod's `ITask` cannot opt into being stopped by `LvcTaskRegistry`.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcWorldTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcWorldTask.java
skinparam packageStyle rectangle

rectangle "LvcWorldTask.java" <<FileLevel>> as file_LvcWorldTask {
}

@enduml
```

PlantUML sources: [light theme](LvcWorldTask_decomposition_light.puml) · [dark theme](LvcWorldTask_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

The file declares no imports. The interface has no members, so it references no types beyond its own name, and its behavior is consumed entirely by `LvcTaskRegistry` and the task classes in the same package.

---

## 3. Class Declaration

```java
interface LvcWorldTask
{
```

The declaration has no access modifier, so the interface is package-private; it declares no methods, no constants, and no type parameters, and it extends no other interface. It is a pure marker type whose only use is the `instanceof` test in `LvcTaskRegistry.isLvcTask`. The empty body and the placement of the opening brace on its own line match the surrounding task-package style.
