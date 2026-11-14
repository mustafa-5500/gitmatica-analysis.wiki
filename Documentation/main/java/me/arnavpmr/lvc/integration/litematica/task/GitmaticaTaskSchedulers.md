# GitmaticaTaskSchedulers

> **Software Detailed Documentation:** [GitmaticaTaskSchedulers_SDD.md](./GitmaticaTaskSchedulers_SDD.md)  
> **Source File:** [GitmaticaTaskSchedulers.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/task/GitmaticaTaskSchedulers.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [GitmaticaTaskSchedulers (Constructor)](#gitmaticataskschedulers-constructor)
- [removeTasksIf](#removetasksif)
- [See Also](#see-also)


## Usage

`GitmaticaTaskSchedulers` is the adapter through which Gitmatica removes Litematica tasks during a world unload. [`LvcTaskRegistry`](../../../task/LvcTaskRegistry.md)'s `abortActiveOperationForWorldUnload` calls `removeTasksIf` for the client and server `TaskScheduler` instances with a predicate that selects `LvcWorldTask`s, because it cannot depend on the mixin-only [`GitmaticaTaskScheduler`](./GitmaticaTaskScheduler.md) interface in environments without a Mixin bootstrap. When the scheduler implements that interface, the call delegates to `gitmatica$removeTasksIf`, which also removes queued tasks and stops each removed task; otherwise a public-API fallback iterates `getAllTasks()` and calls `removeTask`. The class holds no state and is never instantiated.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaTaskSchedulers.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## GitmaticaTaskSchedulers (Constructor)

### Signature
```java
private GitmaticaTaskSchedulers()
```

### Description
Private no-op constructor that keeps the adapter non-instantiable; all behavior is exposed through the single static method.

### Parameters
None.

### Returns
`GitmaticaTaskSchedulers` instance.

---

## removeTasksIf

### Signature
```java
public static void removeTasksIf(TaskScheduler scheduler, Predicate<ITask> predicate)
```

### Description
If `scheduler` implements [`GitmaticaTaskScheduler`](./GitmaticaTaskScheduler.md), delegates to `gitmatica$removeTasksIf(predicate)` and returns; the mixed implementation synchronizes on the scheduler, removes matching tasks from both the active task list and the add queue, and calls `ITask.stop()` on each removed task. Otherwise it iterates the collection returned by `scheduler.getAllTasks()` and calls `scheduler.removeTask(task)` for every task the predicate accepts, without calling `stop()` itself. Exceptions from the predicate or from Litematica propagate to the caller.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `scheduler` | `TaskScheduler` | Non-null scheduler to prune; either mixed at runtime or a plain Litematica instance. |
| `predicate` | `Predicate<ITask>` | Non-null task test; in the mixed path it is evaluated while the scheduler's monitor is held, so it must not start or await scheduler work. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GitmaticaTaskSchedulers_SDD.md](./GitmaticaTaskSchedulers_SDD.md)
