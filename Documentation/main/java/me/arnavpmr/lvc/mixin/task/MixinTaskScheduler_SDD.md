# MixinTaskScheduler — Software Detailed Design

> **API Documentation:** [MixinTaskScheduler.md](./MixinTaskScheduler.md)  
> **Source File:** [MixinTaskScheduler.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/task/MixinTaskScheduler.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `runTasks()`](#5-runtasks)
- [6. `gitmatica$removeTasksIf()`](#6-gitmaticaremovetasksif)
- [7. `gitmatica$removeMatching()`](#7-gitmaticaremovematching)


## Usage

The mixin is applied to `fi.dy.masa.litematica.scheduler.TaskScheduler` at class load. Litematica's client tick drives `runTasks()` on the client thread every tick; Gitmatica never calls it. The added `gitmatica$removeTasksIf` is reached through [`GitmaticaTaskSchedulers`](../../integration/litematica/task/GitmaticaTaskSchedulers.md)`.removeTasksIf(scheduler, predicate)`, which calls the extension method when the mixin is present and otherwise falls back to `getAllTasks()`/`removeTask()`  -  that fallback is what keeps headless integration tests working without a Mixin bootstrap. All state lives in the target's two lists; the mixin holds none.

---

## 1. Overview

Litematica's stock `runTasks()` iterates its `tasks` list directly. Gitmatica tasks can cancel themselves or other tasks from inside `execute()`  -  an LVC operation that fails or is superseded removes its own tasks through the registry  -  so a direct iteration can skip elements or throw `ConcurrentModificationException`. The overwrite exists to make iteration safe with a stable snapshot and to document the reentrancy assumption explicitly by re-checking `tasks.contains(task)` before running each entry.

Collaborators: the target's `tasks` and `tasksToAdd` lists, `ITask` (`shouldRemove`, `canExecute`, `getTimer().tick()`, `execute(profiler)`, `stop`, `init`), `Profiler`/`ProfilerFiller` for the section named `Reference.MOD_ID + "_run_tasks"`, and `Minecraft.getInstance().player` as the "is a world loaded" gate.

Invariants: both lists are only touched while holding the scheduler's monitor; a task is never executed after it was removed during the same pass; `tasksToAdd` is drained exactly once per pass; the profiler stack is balanced (one `push`, one `pop`) on the non-early-return path.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinTaskScheduler.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.task;
```

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Predicate;
import org.spongepowered.asm.mixin.Final;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.Overwrite;
import org.spongepowered.asm.mixin.Shadow;
import org.spongepowered.asm.mixin.Unique;

import net.minecraft.client.Minecraft;
import net.minecraft.util.profiling.Profiler;
import net.minecraft.util.profiling.ProfilerFiller;

import fi.dy.masa.litematica.Reference;
import fi.dy.masa.litematica.scheduler.ITask;
import fi.dy.masa.litematica.scheduler.TaskScheduler;
import me.arnavpmr.lvc.integration.litematica.task.GitmaticaTaskScheduler;
```

- `java.util`  -  `ArrayList` for the iteration snapshots and per-task removal loops, plus `Predicate` for the cancellation contract.
- Mixin annotations (`Final`, `Mixin`, `Overwrite`, `Shadow`, `Unique`)  -  the two shadowed `@Final` lists, the `runTasks` replacement, and the private helper.
- `net.minecraft.client.Minecraft`  -  the player-null guard.
- `net.minecraft.util.profiling.*`  -  the profiler section that brackets the tick.
- `fi.dy.masa.litematica.*`  -  the target scheduler, its `ITask` contract, and `Reference.MOD_ID` for the profiler label.
- `GitmaticaTaskScheduler`  -  the extension interface implemented by the mixin.

---

## 3. Class Declaration

```java
@Mixin(TaskScheduler.class)
abstract class MixinTaskScheduler implements GitmaticaTaskScheduler
{
```

`@Mixin` targets Litematica's singleton task scheduler; `implements GitmaticaTaskScheduler` gives the merged class the public `gitmatica$removeTasksIf` entry point so callers never need a cast to the mixin type. `runTasks()` is an `@Overwrite` rather than an `@Inject` because the iteration itself has to change  -  wrapping the stock loop with head/tail injections could not make the inner iteration snapshot-based. The class is package-private and abstract and declares no constructor.

---

## 4. Instance Fields

```java
@Shadow @Final private List<ITask> tasks;
@Shadow @Final private List<ITask> tasksToAdd;
```

| Field | Type | Description |
|-------|------|-------------|
| `tasks` | `List<ITask>` | The scheduler's live task list; iterated only through a copy and mutated only under the monitor. |
| `tasksToAdd` | `List<ITask>` | Pending tasks; every entry is `init()`-ed, moved into `tasks`, and removed from this list in the same pass. |

---

## 5. `runTasks()`

```java
@Overwrite
public void runTasks()
```

Ordered behaviour:

1. Return when `Minecraft.getInstance().player` is `null`  -  no world, no scheduling, and no profiler section.
2. `Profiler.get()` and `push(Reference.MOD_ID + "_run_tasks")`.
3. Enter `synchronized (this)` and iterate `new ArrayList<>(this.tasks)`. For each snapshot entry:
   - skip it if `this.tasks.contains(task)` is now false, i.e. it was removed reentrantly by an earlier task in the same pass;
   - `finished = task.shouldRemove()`;
   - if not finished and `task.canExecute()` and `task.getTimer().tick()`, set `finished = task.execute(profiler)`;
   - if finished, call `task.stop()` and `this.tasks.remove(task)`.
4. Iterate `tasksToAdd`, call `task.init()` and add it to `tasks`, then `tasksToAdd.clear()`.
5. Leave the monitor and `profiler.pop()`.

Tasks added by an executing task are therefore not run until the next tick, and a task that removes another task prevents it from executing in the current pass.

---

## 6. `gitmatica$removeTasksIf()`

```java
public void gitmatica$removeTasksIf(Predicate<ITask> predicate)
```

Acquires the same monitor as `runTasks()` and prunes both lists with `gitmatica$removeMatching`, so cancellation from any thread (or from inside a running task) cannot interleave with a tick. Because it clears from `tasksToAdd` too, a task cancelled before its first tick never gets `init()`-ed. The callers go through [`GitmaticaTaskSchedulers`](../../integration/litematica/task/GitmaticaTaskSchedulers.md), which falls back to `getAllTasks()`/`removeTask()` when the mixin is not applied.

---

## 7. `gitmatica$removeMatching()`

```java
@Unique
private void gitmatica$removeMatching(
        List<ITask> source, Predicate<ITask> predicate)
```

Copies `source` into a fresh `ArrayList` and, for each element still present in `source` and accepted by `predicate`, calls `task.stop()` and removes it from `source`. Stopping before removal mirrors `runTasks()`, so a cancelled task releases its resources through the same `stop()` call the scheduler would have made on a finished task. The `source.contains(task)` guard makes the method idempotent for predicates that remove other tasks as a side effect, and the snapshot means the removal cannot disturb the iteration.
