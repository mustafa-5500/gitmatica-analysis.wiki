# LvcChunkedTaskBase — Software Detailed Design

> **API Documentation:** [LvcChunkedTaskBase.md](./LvcChunkedTaskBase.md)  
> **Source File:** [LvcChunkedTaskBase.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcChunkedTaskBase.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. Constructor (`budgetNanos`)](#6-constructor-budgetnanos)
- [7. `execute()`](#7-execute)
- [8. `shouldContinueWithinTick()`](#8-shouldcontinuewithintick)
- [9. `executionDeadlineNanos()`](#9-executiondeadlinenanos)
- [10. `serverTickAwareDeadlineNanos()`](#10-servertickawaredeadlinenanos)
- [11. `updateProgressHud()`](#11-updateprogresshud)
- [12. `step()`](#12-step)
- [13. `result()`](#13-result)


## Usage

This is the only direct subclass of `LvcTaskBase`, and every task built on it splits work across ticks: scan, commit, clear, discard, export, overlay, project init, checkout preflight/apply, client-server comparison, sync planning and remote server apply. Two Litematica-derived tasks do not extend it: `LvcAuthoritativeClientSyncTask` implements its own `execute`/`executionDeadlineNanos` loop, and `LvcSparseCommandPasteTask` relies on Litematica's per-chunk command paste task. Litematica's `TaskScheduler` calls `execute` once per tick on the client or server thread, so all subclass work runs on the tick thread; nothing here is asynchronous. Instances are created with an already-acquired `LvcOperationHandle`, run until `step()` reports completion, and are then removed from the scheduler.

---

## 1. Overview

The class turns Litematica's single-shot `execute(ProfilerFiller)` contract into a cooperative, budgeted loop. A monolithic task would either overshoot the tick budget or have to re-implement deadline bookkeeping, so `execute` is declared `final` and does the bookkeeping once, delegating only the unit of work (`step`), the yield decision (`shouldContinueWithinTick`), the time slice (`executionDeadlineNanos`) and the success value (`result`) to subclasses. Two invariants follow from that: no subclass can bypass the budget or the exception handling, and every incomplete tick calls `updateProgressHud()` exactly once and returns `false` so Litematica keeps the task scheduled.

Deadlines are absolute `Util.getNanos()` values rather than durations, which lets a subclass compute one deadline per tick and reuse it across the loop and any server-timing adjustment. Failure handling is inherited: `complete` and `fail` both return `true`, so from Litematica's perspective a failed task is finished, while `LvcTaskBase` keeps the exception and delivers it through the failure callback on the client thread.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChunkedTaskBase.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcChunkedTaskBase.java
skinparam packageStyle rectangle

rectangle "LvcChunkedTaskBase.java" <<FileLevel>> as file_LvcChunkedTaskBase {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcChunkedTaskBase {
    component "LvcChunkedTaskBase.java::<b>LvcChunkedTaskBase()</b>" <<FunctionLevel>> as m_1
    component "LvcChunkedTaskBase.java::<b>execute()</b>" <<FunctionLevel>> as m_2
    component "LvcChunkedTaskBase.java::<b>executionDeadlineNanos()</b>" <<FunctionLevel>> as m_3
    component "LvcChunkedTaskBase.java::<b>serverTickAwareDeadlineNanos()</b>" <<FunctionLevel>> as m_4
    component "LvcChunkedTaskBase.java::<b>shouldContinueWithinTick()</b>" <<FunctionLevel>> as m_5
    component "LvcChunkedTaskBase.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "complete()" as ext_2
cloud "fail()" as ext_4
cloud "result()" as ext_3
cloud "step()" as ext_1

m_2 <--> m_3
m_2 --> m_6
m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 <--> m_5
m_2 --> ext_4
@enduml
```

PlantUML sources: [light theme](LvcChunkedTaskBase_decomposition_light.puml) · [dark theme](LvcChunkedTaskBase_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import net.minecraft.server.level.ServerLevel;
import net.minecraft.util.Util;
import net.minecraft.util.profiling.ProfilerFiller;
```

- `ServerLevel`  -  parameter type of the server-tick-aware deadline helper.
- `Util`  -  `getNanos()`, the monotonic time base used for every deadline comparison.
- `ProfilerFiller`  -  the profiler argument of the overridden `execute`; accepted but unused.

The class has no JGit, file or GUI dependencies: it only schedules work that subclasses implement.

---

## 3. Class Declaration

```java
public abstract class LvcChunkedTaskBase<T> extends LvcTaskBase<T>
{
```

`public abstract` because `step()` and `result()` have no default; generic in `T`, the result type handed to the success callback. Extending `LvcTaskBase<T>` supplies the operation handle, callbacks, world-epoch capture and info-HUD lifecycle, so this class only adds the budget loop.

---

## 4. Instance Fields

```java
protected static final long LITEMATICA_VERIFIER_BUDGET_NANOS;
protected static final long LITEMATICA_DIRECT_PASTE_BUDGET_NANOS;
private static final long DEFAULT_BUDGET_NANOS;
private final long budgetNanos;
```

| Field | Type | Description |
|-------|------|-------------|
| `LITEMATICA_VERIFIER_BUDGET_NANOS` | `long` | `50_000_000L`; exposed to subclasses that match Litematica's verifier-sized tick window, used by read-only scans and preflight. |
| `LITEMATICA_DIRECT_PASTE_BUDGET_NANOS` | `long` | `60_000_000L`; exposed to subclasses that write blocks directly. |
| `DEFAULT_BUDGET_NANOS` | `long` | `25_000_000L`; private conservative default for world-writing tasks. |
| `budgetNanos` | `long` | Per-instance slice, assigned once in the explicit-budget constructor; never mutated afterwards, so deadline math is stable for the task's life. |

---

## 5. Constructor

```java
protected LvcChunkedTaskBase(LvcOperationHandle handle, String displayName, LvcTaskCallbacks<T> callbacks,
                             boolean releaseLockOnSuccess)
```

The four-argument constructor performs no initialization of its own: it delegates with `this(..., DEFAULT_BUDGET_NANOS)`, so a subclass that does not choose a budget automatically gets the conservative 25 ms slice intended for world-writing work. All null checking, epoch capture, info-HUD registration and creation logging happen in the superclass constructor that the delegated call reaches.

---

## 6. Constructor (`budgetNanos`)

```java
protected LvcChunkedTaskBase(LvcOperationHandle handle, String displayName, LvcTaskCallbacks<T> callbacks,
                             boolean releaseLockOnSuccess, long budgetNanos)
```

Calls `super(handle, displayName, callbacks, releaseLockOnSuccess)` first, then assigns `this.budgetNanos = budgetNanos`. The superclass rejects null `handle`, `displayName` and `callbacks` with `NullPointerException`, captures `LvcTaskEpoch.capture()`, registers the task as an info-HUD renderer and emits a task-created diagnostic. The budget itself is stored verbatim: there is no range check, and a non-positive value makes `execute` bail out before the first `step()`.

---

## 7. `execute()`

```java
@Override
public final boolean execute(ProfilerFiller profiler)
```

Ordered behavior: compute `deadline = executionDeadlineNanos()`; if `Util.getNanos() >= deadline`, call `updateProgressHud()` and return `false` without stepping. Otherwise enter a `do/while` that calls `step()`; a `true` result immediately returns `complete(result())`. The loop condition is `Util.getNanos() < deadline && shouldContinueWithinTick()`, so the yield hook is not consulted once the deadline has expired. Exhausting the loop calls `updateProgressHud()` and returns `false`. The whole body after the deadline check is wrapped in `try/catch (Exception e)` that returns `fail(e)`; because `result()` and `complete()` are inside the same block, a throw from `result()` becomes a task failure instead of a success. `profiler` is unused, and `final` guarantees no subclass can replace this loop.

---

## 8. `shouldContinueWithinTick()`

```java
protected boolean shouldContinueWithinTick()
```

Returns `true` by default, which turns the loop into "step until the deadline". Overrides act as a per-step yield signal: `LvcSemanticCheckoutTask.Apply` returns `false` while its restore engine reports `shouldYieldAfterStep()`, so a step that crossed a chunk boundary can end the tick early. The hook runs after a step completed, never before the first one, and is skipped entirely when the deadline is already gone.

---

## 9. `executionDeadlineNanos()`

```java
protected long executionDeadlineNanos()
```

Returns `Util.getNanos() + this.budgetNanos`. It is the single place the stored budget is interpreted, so an override completely replaces the tuning: `LvcSemanticClearTask`, `LvcSemanticDiscardTask` and `LvcSemanticCheckoutTask.Apply` override it to return `serverTickAwareDeadlineNanos(world, LITEMATICA_DIRECT_PASTE_BUDGET_NANOS)` when a server level is available and fall back to `super.executionDeadlineNanos()` otherwise.

---

## 10. `serverTickAwareDeadlineNanos()`

```java
protected static long serverTickAwareDeadlineNanos(ServerLevel world, long maxTotalTickNanos)
```

Helper for subclasses that want their slice to shrink as the vanilla tick grows. It captures `now = Util.getNanos()`, reads `world.getServer().getTickTimesNanos()` at index `world.getServer().getTickCount() % 100` (the rolling hundred-tick window Minecraft maintains), and returns `now + Math.max(0L, maxTotalTickNanos - vanillaTickTime)`. Subtracting the elapsed vanilla tick keeps the combined server tick near `maxTotalTickNanos`; the `Math.max` clamp prevents a negative budget from producing a future deadline when the vanilla tick already exceeded it, and the resulting "deadline equals now" makes the next `execute` exit after a single HUD update. The method dereferences `getServer()` twice without a null check, so client-side levels must not be passed here.

---

## 11. `updateProgressHud()`

```java
protected void updateProgressHud()
```

Empty hook invoked once per tick that does not finish the task, from the early-deadline exit and from the post-loop exit. Subclasses override it to update their info-HUD lines (counts, phase names); the base implementation exists so the loop can call it unconditionally. It is not called on the tick where `step()` returns `true`, because that path returns before reaching it.

---

## 12. `step()`

```java
protected abstract boolean step() throws Exception
```

Contract for the unit of work: it must be resumable, keeping cursor or index state in subclass fields, and must return `true` only when all work is done so `result()` can be collected in the same tick. The `throws Exception` clause lets subclasses surface JGit and I/O failures directly; `execute` catches them and routes them to `fail`, which records the exception and marks the task finished. There is no guarantee about how many times it is called per tick beyond "at least once when the budget allows".

---

## 13. `result()`

```java
protected abstract T result() throws Exception
```

Called only after `step()` returned `true`, inside the `execute` try block. It must return the fully built success value, not `null` unless the subclass's callback tolerates it; the value is stored by `LvcTaskBase.complete` and delivered to `LvcTaskCallbacks.success()` on the client thread. Throwing here is allowed and turns the tick into a failure, which is how tasks whose finalization needs I/O (for example writing a refresh marker) report problems.
