# LvcTaskBase — Software Detailed Design

> **API Documentation:** [LvcTaskBase.md](./LvcTaskBase.md)  
> **Source File:** [LvcTaskBase.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcTaskBase.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `handle()`](#6-handle)
- [7. `shouldRemove()`](#7-shouldremove)
- [8. `complete()`](#8-complete)
- [9. `fail()`](#9-fail)
- [10. `stop()`](#10-stop)
- [11. `deliverCallback()`](#11-delivercallback)


## Usage

Every Gitmatica operation that runs inside Litematica's scheduler is built on this class, and since the only direct subclass is `LvcChunkedTaskBase`, a concrete task reaches it through two levels of inheritance. Instances are created by GUI workflows or coordinator code that has just acquired an operation handle — for example `LvcAreaWorkflow.scheduleClear` or `LvcAuthoritativeScanSync` — and are scheduled on the client or server `TaskScheduler` immediately afterwards. The task then lives from that first tick until Litematica removes it and calls `stop()`, at which point exactly one callback is dispatched on the client thread. The class assumes it is constructed and stopped on the owning game thread and has no internal synchronization; all of its mutable state is confined to that lifecycle.

---

## 1. Overview

`LvcTaskBase` exists to keep three cross-cutting concerns out of the concrete task classes: world-epoch validity, one-shot callback delivery, and operation-lock release. Litematica's `TaskBase` already provides the scheduler contract (`shouldRemove`, `stop`, the `finished` and `name` fields, the `infoHudLines` list, and the `execute` tick hook) but knows nothing about Gitmatica's operation registry or about callbacks that must not fire after the world has changed. This class plugs those in.

The epoch guard is captured once at construction (`LvcTaskEpoch.capture()` reads `LvcTaskRegistry.currentWorldEpoch()`). It is consulted twice: by `shouldRemove()`, so a task belonging to an unloaded world is dropped by the scheduler, and inside `deliverCallback`, so even a stop that races with the unload cannot call back into code that believes the old world still exists. The registry increments the epoch and clears its slot in `abortActiveOperationForWorldUnload`, which is why a suppressed callback does not leak the lock.

Callback delivery is deliberately deferred: `complete()` and `fail()` only record the outcome and set `finished`, while `stop()` decides the release policy and posts the single callback runnable through `Minecraft.getInstance().execute`. The release happens inside that runnable and before the callback, so a success callback that schedules a follow-up task sees a free registry. Because the runnable itself is the only place a callback is chosen, the three outcomes are mutually exclusive by construction (`failure` first, then `succeeded`, otherwise aborted).

`stop()` also owns the `InfoHud` lifecycle: the constructor adds the task as an InfoHud renderer and `stop()` removes it in a `finally`, so a failing `super.stop()` cannot leave the HUD pointing at a dead task. The class logs task creation, completion, failure, and abort through `LvcDiagnostics`, giving one line per lifecycle transition in the diagnostics stream.

Nested types: none. The class does mutate inherited `TaskBase` state: it assigns `name` in the constructor, sets `finished` in `complete()`/`fail()`, and relies on subclasses filling the inherited `infoHudLines`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskBase.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcTaskBase.java
skinparam packageStyle rectangle

rectangle "LvcTaskBase.java" <<FileLevel>> as file_LvcTaskBase {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTaskBase {
    component "LvcTaskBase.java::<b>LvcTaskBase()</b>" <<FunctionLevel>> as m_1
    component "LvcTaskBase.java::<b>complete()</b>" <<FunctionLevel>> as m_2
    component "LvcTaskBase.java::<b>deliverCallback()</b>" <<FunctionLevel>> as m_3
    component "LvcTaskBase.java::<b>fail()</b>" <<FunctionLevel>> as m_4
    component "LvcTaskBase.java::<b>handle()</b>" <<FunctionLevel>> as m_5
    component "LvcTaskBase.java::<b>shouldRemove()</b>" <<FunctionLevel>> as m_6
    component "LvcTaskBase.java::<b>stop()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "accept()" as ext_9
cloud "capture()" as ext_1
cloud "debug()" as ext_7
cloud "execute()" as ext_5
cloud "getInstance()" as ext_2
cloud "isCurrent()" as ext_6
cloud "release()" as ext_8
cloud "run()" as ext_10
cloud "taskAborted()" as ext_11
cloud "taskCompleted()" as ext_4
cloud "taskCreated()" as ext_3
cloud "taskFailed()" as ext_12

m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
m_2 --> ext_4
m_3 --> ext_2
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_9
m_3 --> ext_10
m_3 --> ext_11
m_4 --> ext_12
m_6 --> ext_6
m_6 <--> m_6
m_7 --> m_3
m_7 --> m_7
m_7 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcTaskBase_decomposition_light.puml) · [dark theme](LvcTaskBase_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.util.Objects;
import javax.annotation.Nullable;
import net.minecraft.client.Minecraft;
import me.arnavpmr.lvc.LvcDiagnostics;
import fi.dy.masa.litematica.render.infohud.InfoHud;
import fi.dy.masa.litematica.scheduler.tasks.TaskBase;
```

- `Objects`, `Nullable`  -  constructor/failure null checks and the nullable `result`/`failure` fields.
- `Minecraft`  -  `Minecraft.getInstance().execute(...)`, the client-thread dispatch used for callback delivery.
- `LvcDiagnostics`  -  `taskCreated`, `taskCompleted`, `taskFailed`, `taskAborted`, and the stale-callback debug line.
- `InfoHud`  -  registers the task as a HUD renderer at construction and removes it in `stop()`.
- `TaskBase`  -  the Litematica scheduler base class supplying the `execute`/`stop`/`shouldRemove` contract and the inherited `name`, `finished`, and `infoHudLines` state.

---

## 3. Class Declaration

```java
public abstract class LvcTaskBase<T> extends TaskBase implements LvcWorldTask
{
```

`public abstract` because the class is a partial implementation: it defines the lifecycle but no unit of work, leaving `init()` and the tick work to subclasses. The type parameter `T` is the success payload, fixed by each concrete task (for example `LvcSemanticWorldClearResult`). `TaskBase` makes the instance schedulable by Litematica and supplies protected state the class writes to. `LvcWorldTask` is Gitmatica's marker interface; `LvcTaskRegistry.isLvcTask` tests `task instanceof LvcWorldTask`, and `LvcTaskRegistry.abortActiveOperationForWorldUnload` uses that predicate to remove Gitmatica tasks from both the client and server schedulers.

---

## 4. Instance Fields

```java
private final LvcOperationHandle handle;
private final LvcTaskCallbacks<T> callbacks;
private final boolean releaseLockOnSuccess;
private final LvcTaskEpoch taskEpoch;
private boolean callbackDelivered;
@Nullable private T result;
@Nullable private Exception failure;
private boolean succeeded;
```

| Field | Type | Description |
|-------|------|-------------|
| `handle` | `LvcOperationHandle` | The caller-acquired operation handle. Read by `handle()`, passed to diagnostics, and released in `deliverCallback` when the policy says so. Never reassigned. |
| `callbacks` | `LvcTaskCallbacks<T>` | The three sinks invoked once at stop. Never reassigned. |
| `releaseLockOnSuccess` | `boolean` | Policy flag read only by `stop()`; failures and aborts ignore it and always release. |
| `taskEpoch` | `LvcTaskEpoch` | Immutable epoch snapshot used by `shouldRemove()` and `deliverCallback()`. |
| `callbackDelivered` | `boolean` | Set to `true` before the dispatch runnable is posted, so a repeated `stop()` cannot deliver a second callback. The runnable does not reset it. |
| `result` | `@Nullable T` | Success payload written by `complete()` and read by the success branch of the dispatch. No null check is applied on either end. |
| `failure` | `@Nullable Exception` | Failure written by `fail()`; its presence selects the failure callback ahead of `succeeded`. |
| `succeeded` | `boolean` | Set only by `complete()`; combined with the policy in `stop()` and used to choose the success branch. |

---

## 5. Constructor

```java
protected LvcTaskBase(LvcOperationHandle handle, String displayName, LvcTaskCallbacks<T> callbacks,
                      boolean releaseLockOnSuccess)
```

The constructor runs in a fixed order. It null-checks and stores `handle`, null-checks `displayName` while assigning it to the inherited `TaskBase.name` field (so `getDisplayName()` and the scheduler both see it), null-checks and stores `callbacks`, then stores `releaseLockOnSuccess`. It captures `LvcTaskEpoch.capture()` into `taskEpoch`, which pins the task to the current world epoch, calls `InfoHud.getInstance().addInfoHudRenderer(this, true)` to make the task's `infoHudLines` visible, and finally logs `LvcDiagnostics.taskCreated(handle, displayName)`. It does not touch the registry: if the caller passed a handle it had not acquired, `stop()`'s release is a no-op and the lock state is unaffected. No work is started here; the scheduler calls `init()`/`execute` later.

---

## 6. `handle()`

```java
protected LvcOperationHandle handle()
```

A plain accessor used by subclasses for diagnostics and for reading the `repositoryDirectory()` component of the handle. Since the record is immutable and the field is final, the returned handle cannot change mid-task, and the method never returns `null` because the constructor rejected a null handle.

---

## 7. `shouldRemove()`

```java
public boolean shouldRemove()
```

Overrides `TaskBase.shouldRemove()` to add two Gitmatica-specific removal conditions ahead of the parent's. The expression is `!this.taskEpoch.isCurrent() || this.finished || super.shouldRemove()`, evaluated left to right: a stale epoch removes the task unconditionally (the world it was created for is gone), the inherited `finished` flag removes it after `complete()` or `fail()`, and otherwise Litematica's own logic decides. Because the epoch check comes first, a task can be removed without ever consulting the parent, which is what allows the scheduler to clean up during a world unload even if the parent still has queued work.

---

## 8. `complete()`

```java
protected boolean complete(T result)
```

Records success. It assigns `result` to the field without a null check, sets `succeeded = true`, logs `LvcDiagnostics.taskCompleted(handle, name)`, and sets the inherited `finished` flag so `shouldRemove()` becomes true. It intentionally does not release the lock or invoke any callback: both are the job of `stop()`, which the scheduler calls when it removes the task. The method always returns `true`, which is exactly what `LvcChunkedTaskBase.execute` returns after a terminal step, ending that tick immediately.

---

## 9. `fail()`

```java
protected boolean fail(Exception failure)
```

Records a failure. It stores the exception after `Objects.requireNonNull(failure, "failure")`, logs `LvcDiagnostics.taskFailed(handle, name, failure)`, and sets `finished`. It does not clear `succeeded`, so if a subclass completed and then failed, the failure branch still wins in `deliverCallback` because it is tested first. Like `complete()`, it defers the callback and the lock release to `stop()` and returns `true` so callers can use it as the return value of an `execute` catch block or of an `init()` failure handler.

---

## 10. `stop()`

```java
public void stop()
```

Invoked by Litematica's scheduler when the task is removed. It first computes `shouldRelease = !this.succeeded || this.releaseLockOnSuccess`: a failed or aborted task always releases the operation, while a successful one releases only if its constructor asked for it (tasks that chain into a follow-up phase pass `false` and release the handle themselves later). It then calls `deliverCallback(shouldRelease)` and `super.stop()` inside a `try` block, and removes the InfoHud renderer in the `finally` via `InfoHud.getInstance().removeInfoHudRenderer(this, false)`. If `deliverCallback` or `super.stop()` throws, the HUD is still cleaned up; the callback guard means a repeated `stop()` cannot deliver twice.

---

## 11. `deliverCallback()`

```java
private void deliverCallback(boolean shouldRelease)
```

The one place where success, failure, and abort callbacks are chosen and invoked. It first checks `callbackDelivered` and returns if a delivery was already posted; otherwise it sets the flag and calls `Minecraft.getInstance().execute(...)` with the dispatch runnable. Inside the runnable, `taskEpoch.isCurrent()` is re-tested: when false it logs `"suppressing stale task callback after world unload task={}"` and returns without releasing the handle or calling any sink, relying on the registry having already cleared the operation during the unload. When the epoch is current it releases the handle first (if `shouldRelease`) and then invokes exactly one sink: `callbacks.failure().accept(failure)` when `failure != null`, else `callbacks.success().accept(result)` when `succeeded`, else `callbacks.aborted().run()` plus `LvcDiagnostics.taskAborted(handle, name)`. Releasing before the callback means a success handler can immediately acquire a new operation for follow-up work.
