# MixinTaskScheduler

> **Software Detailed Documentation:** [MixinTaskScheduler_SDD.md](./MixinTaskScheduler_SDD.md)  
> **Source File:** [MixinTaskScheduler.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/task/MixinTaskScheduler.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [runTasks](#runtasks)
- [gitmatica$removeTasksIf](#gitmaticaremovetasksif)
- [gitmatica$removeMatching](#gitmaticaremovematching)
- [See Also](#see-also)


## Usage

`MixinTaskScheduler` replaces Litematica's `TaskScheduler.runTasks()` with a version that iterates a snapshot of the task list, and adds `gitmatica$removeTasksIf` so Gitmatica can cancel its own tasks by predicate. Mixin applies it to `fi.dy.masa.litematica.scheduler.TaskScheduler` at class load; Litematica's client tick calls `runTasks()` every tick from the task scheduler, and `gitmatica$removeTasksIf` is reached through the `GitmaticaTaskScheduler` extension interface, which this mixin implements.

---

## Decomposition Diagram

Function-level call decomposition for `MixinTaskScheduler.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/task/MixinTaskScheduler.java
skinparam packageStyle rectangle

rectangle "MixinTaskScheduler.java" <<FileLevel>> as file_MixinTaskScheduler {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinTaskScheduler {
    component "MixinTaskScheduler.java::<b>removeMatching()</b>" <<FunctionLevel>> as m_1
    component "MixinTaskScheduler.java::<b>removeTasksIf()</b>" <<FunctionLevel>> as m_2
    component "MixinTaskScheduler.java::<b>runTasks()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "clear()" as ext_9
cloud "contains()" as ext_1
cloud "execute()" as ext_7
cloud "getInstance()" as ext_4
cloud "init()" as ext_8
cloud "push()" as ext_5
cloud "remove()" as ext_3
cloud "shouldRemove()" as ext_6
cloud "stop()" as ext_2

m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
m_2 --> m_1
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_1
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_8
m_3 --> ext_9
@enduml
```

PlantUML sources: [light theme](MixinTaskScheduler_decomposition_light.puml) · [dark theme](MixinTaskScheduler_decomposition_dark.puml)

---

## Fields

- `tasks` (`List<ITask>`)  -  `@Shadow @Final` accessor to the scheduler's live task list. Iterating it directly would break when a task removes tasks reentrantly, which is why the overwrite copies it first and every removal re-checks containment.
- `tasksToAdd` (`List<ITask>`)  -  `@Shadow @Final` accessor to the scheduler's pending queue. Drained at the end of every `runTasks()` call, after the running list has been processed, so a task added by a running task starts on the next tick.

---

## runTasks

### Signature
```java
@Overwrite
public void runTasks()
```

### Description
Returns immediately when `Minecraft.getInstance().player` is `null`; otherwise pushes the profiler section `Reference.MOD_ID + "_run_tasks"` and, inside `synchronized (this)`, iterates a copy of `tasks`: it skips entries removed reentrantly (`!tasks.contains(task)`), asks `task.shouldRemove()`, executes the task when it is not finished, `canExecute()` and `task.getTimer().tick()` allow it, and on `finished` calls `task.stop()` and removes it from `tasks`. It then `init()`s and adds every entry of `tasksToAdd` and clears that queue, and finally pops the profiler.

### Parameters
None.

### Returns
`void`

---

## gitmatica$removeTasksIf

### Signature
```java
public void gitmatica$removeTasksIf(Predicate<ITask> predicate)
```

### Description
The `GitmaticaTaskScheduler` implementation: inside `synchronized (this)`, removes matching tasks from both `tasks` and `tasksToAdd` through `gitmatica$removeMatching`. Gitmatica calls it (via `GitmaticaTaskSchedulers.removeTasksIf`) when a project, capture, or placement operation is cancelled, so cancellation does not have to wait for a task to reach its own `shouldRemove()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `predicate` | `Predicate<ITask>` | Test selecting the tasks to cancel; must tolerate any `ITask` in either list and must not be `null`. |

### Returns
`void`

---

## gitmatica$removeMatching

### Signature
```java
@Unique
private void gitmatica$removeMatching(
        List<ITask> source, Predicate<ITask> predicate)
```

### Description
Iterates a copy of `source`, and for each task that is still contained and matches the predicate, calls `task.stop()` and removes it from `source`. The containment re-check makes repeated removal safe when the predicate removes other tasks as a side effect, and the copy avoids `ConcurrentModificationException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `source` | `List<ITask>` | Live list to prune; must be one of the scheduler's own lists, mutated while its monitor is held. |
| `predicate` | `Predicate<ITask>` | Selection test, evaluated once per contained task. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinTaskScheduler_SDD.md](./MixinTaskScheduler_SDD.md)
