# LvcTaskScheduling — Software Detailed Design

> **API Documentation:** [LvcTaskScheduling.md](./LvcTaskScheduling.md)  
> **Source File:** [LvcTaskScheduling.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcTaskScheduling.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `scheduleForWorld()`](#5-scheduleforworld)
- [6. `scheduleClient()`](#6-scheduleclient)


## Usage

Every Gitmatica task is created on the client thread by a GUI workflow or by task-chaining code such as `LvcAuthoritativeScanSync`, and is then passed to one of the two methods here to enter Litematica's scheduler. From that point the scheduler owns the task: it calls `init()` once at the end of its next `runTasks` pass and then `execute(...)` from the thread that ticks the selected instance, either the integrated-server thread or the client thread. The class has no fields, no lifecycle, and no synchronization of its own; correctness depends on callers holding the `LvcOperationHandle` before scheduling so that no two operations race on the same repository.

---

## 1. Overview

Gitmatica runs long operations through Litematica's `TaskScheduler`, which keeps two independent scheduler singletons: `getInstanceClient()` and `getInstanceServer()`. A task that reads or writes an integrated-server world must be ticked on the server thread, while a task that manipulates client state or drives a remote paste must stay on the client thread. `LvcTaskScheduling` centralizes that decision. `scheduleForWorld` derives the side from the actual `Level` instance rather than from a global "is singleplayer" flag, and `scheduleClient` forces the client queue for flows that deliberately stay client-side.

Both methods pass an interval of `1`, so the scheduler creates a one-tick timer and offers each task a slice of every tick; the task engines are responsible for budgeting that slice and for reporting completion. The class protects no invariant of its own beyond the scheduler contract: it does not validate the task, does not create operation handles, and does not know whether an operation is still active. A task remains scheduled even if its handle was released, so call sites schedule before returning control and release the handle from the task's terminal callbacks.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskScheduling.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcTaskScheduling.java
skinparam packageStyle rectangle

rectangle "LvcTaskScheduling.java" <<FileLevel>> as file_LvcTaskScheduling {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTaskScheduling {
    component "LvcTaskScheduling.java::<b>LvcTaskScheduling()</b>" <<FunctionLevel>> as m_1
    component "LvcTaskScheduling.java::<b>scheduleClient()</b>" <<FunctionLevel>> as m_2
    component "LvcTaskScheduling.java::<b>scheduleForWorld()</b>" <<FunctionLevel>> as m_3
  }
}

@enduml
```

PlantUML sources: [light theme](LvcTaskScheduling_decomposition_light.puml) · [dark theme](LvcTaskScheduling_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.level.Level;
import fi.dy.masa.litematica.scheduler.ITask;
import fi.dy.masa.litematica.scheduler.TaskScheduler;
```

- Minecraft (`ServerLevel`, `Level`)  -  the world type and the `instanceof` test that chooses between the client and integrated-server schedulers.
- Litematica (`ITask`, `TaskScheduler`)  -  the task contract and the two scheduler singletons the task is handed to.

The class imports nothing from JGit or Gitmatica itself, which keeps the scheduling helper usable from every task and GUI package without a dependency cycle.

---

## 3. Class Declaration

```java
public final class LvcTaskScheduling
{
```

`final` plus a private constructor makes this a non-extensible, non-instantiable static utility class; all behavior lives in the two static methods.

---

## 4. Constructor

```java
private LvcTaskScheduling()
```

Empty private constructor that prevents instantiation. There is no state to initialize, so the constructor body is empty and exists only to suppress the implicit public default constructor.

---

## 5. `scheduleForWorld()`

```java
public static void scheduleForWorld(Level world, ITask task)
```

Evaluates the ternary `world instanceof ServerLevel ? TaskScheduler.getInstanceServer() : TaskScheduler.getInstanceClient()` and then calls `scheduler.scheduleTask(task, 1)`. Litematica's `scheduleTask` creates the task timer with the supplied interval, sets its next delay to zero, and appends the task to that scheduler's pending list, so the task is initialized at the end of the next scheduler pass and becomes eligible to execute immediately afterwards. The world is used only for the type test: the method does not resolve a server-side world, check that the dimension is loaded, or move the call to another thread. A null world is not rejected and selects the client scheduler; a null task fails with `NullPointerException` inside the scheduler when it creates the timer.

---

## 6. `scheduleClient()`

```java
public static void scheduleClient(ITask task)
```

Unconditionally selects `TaskScheduler.getInstanceClient()` and calls `scheduleTask(task, 1)`. It exists so call sites that have no meaningful `Level` or that must not touch the server thread do not repeat the singleton lookup; typical users are export, remote apply/paste, and remote preflight tasks. The interval, the absence of validation, and the ownership transfer are identical to `scheduleForWorld`.
