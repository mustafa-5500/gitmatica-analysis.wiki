# GitmaticaTaskScheduler

> **Software Detailed Documentation:** [GitmaticaTaskScheduler_SDD.md](./GitmaticaTaskScheduler_SDD.md)  
> **Source File:** [GitmaticaTaskScheduler.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/task/GitmaticaTaskScheduler.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$removeTasksIf](#gitmaticaremovetasksif)
- [See Also](#see-also)


## Usage

`GitmaticaTaskScheduler` is the capability contract that lets Gitmatica remove a subset of Litematica's queued scheduler tasks in one call. It is not instantiated: `MixinTaskScheduler` adds the interface to Litematica's `TaskScheduler`, and [`GitmaticaTaskSchedulers`](./GitmaticaTaskSchedulers.md) reaches it with an `instanceof` cast before falling back to the public `TaskScheduler` API. The caller supplies a non-null `Predicate<ITask>`; [`LvcTaskRegistry.abortActiveOperationForWorldUnload()`](../../../task/LvcTaskRegistry.md) passes `LvcTaskRegistry::isLvcTask` so only tasks of type `LvcWorldTask` are stopped when the world unloads. Because the implementation calls `ITask.stop()` on every match, the predicate must select only tasks whose cancellation is safe at that moment.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaTaskScheduler.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## gitmatica$removeTasksIf

### Signature
```java
void gitmatica$removeTasksIf(Predicate<ITask> predicate);
```

### Description
Removes every queued task for which `predicate` returns `true`, from both the scheduler's active task list and its pending-add list. The implementation in `MixinTaskScheduler` runs under `synchronized (this)`, walks stable snapshots of both lists, re-checks membership before acting, and calls `task.stop()` before unlinking the entry so a removed task cannot run again.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `predicate` | `Predicate<ITask>` | Non-null filter evaluated for each queued task; `true` means stop and remove. It runs while the scheduler's monitor is held, so it must be cheap and must not call back into the scheduler. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GitmaticaTaskScheduler_SDD.md](./GitmaticaTaskScheduler_SDD.md)
