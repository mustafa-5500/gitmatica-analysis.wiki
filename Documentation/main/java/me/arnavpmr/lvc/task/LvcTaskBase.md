# LvcTaskBase

> **Software Detailed Documentation:** [LvcTaskBase_SDD.md](./LvcTaskBase_SDD.md)  
> **Source File:** [LvcTaskBase.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcTaskBase.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcTaskBase (Constructor)](#lvctaskbase-constructor)
- [handle](#handle)
- [shouldRemove](#shouldremove)
- [complete](#complete)
- [fail](#fail)
- [stop](#stop)
- [deliverCallback](#delivercallback)
- [See Also](#see-also)


## Usage

`LvcTaskBase` is the lifecycle superclass for every Gitmatica scheduler task: it carries the operation handle, captures the world epoch at construction, and guarantees that exactly one of the success, failure, or aborted callbacks is delivered on the client thread after the task stops. It is abstract with a `protected` constructor, so it is only obtained by subclassing; the single direct subclass is `LvcChunkedTaskBase`, which adds the per-tick `execute` loop and the `step()`/`result()` contract that all concrete tasks implement. Subclasses must pass the handle that the calling workflow already acquired from `LvcTaskRegistry` — the base class never acquires it — and decide `releaseLockOnSuccess`, which controls whether the registry lock is released on success or only on failure/abort. Constructing an instance immediately registers it with the Litematica `InfoHud`, so a task that is created but never scheduled still has to be stopped to unregister.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskBase.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `handle` (`LvcOperationHandle`)  -  Operation identity (`id`, `name`, `repositoryDirectory`) acquired by the caller through `LvcTaskRegistry`; used for diagnostics and for the release in [`deliverCallback`](#delivercallback). Final and null-checked.
- `callbacks` (`LvcTaskCallbacks<T>`)  -  Success, failure, and aborted sinks delivered once at `stop()`. Final and null-checked; each component was null-checked when the record was built.
- `releaseLockOnSuccess` (`boolean`)  -  When `true`, the registry lock is released on a successful stop; when `false`, the caller keeps the lock (for example to continue a multi-task pipeline). Failures and aborts always release. Final.
- `taskEpoch` (`LvcTaskEpoch`)  -  World epoch captured in the constructor. Compared in [`shouldRemove`](#shouldremove) and in the callback dispatch to detect a world unload. Final.
- `callbackDelivered` (`boolean`)  -  One-shot guard that makes [`deliverCallback`](#delivercallback) idempotent even if `stop()` is called more than once.
- `result` (`@Nullable T`)  -  Success payload recorded by [`complete`](#complete); `null` until then and left `null` for failed or aborted tasks.
- `failure` (`@Nullable Exception`)  -  Failure recorded by [`fail`](#fail); `null` unless the task failed. Takes precedence over `result` when the callback is chosen.
- `succeeded` (`boolean`)  -  Set by [`complete`](#complete). Combines with `releaseLockOnSuccess` to decide the release policy in [`stop`](#stop).

---

## LvcTaskBase (Constructor)

### Signature
```java
protected LvcTaskBase(LvcOperationHandle handle, String displayName, LvcTaskCallbacks<T> callbacks,
                      boolean releaseLockOnSuccess)
```

### Description
Stores the handle, callbacks, and release policy after `Objects.requireNonNull` checks, assigns `displayName` to the inherited `TaskBase.name` field (also null-checked), captures `LvcTaskEpoch.capture()`, registers the instance with `InfoHud.getInstance().addInfoHudRenderer(this, true)` so its `infoHudLines` render while it runs, and logs the creation through `LvcDiagnostics.taskCreated`. It does not acquire, create, or validate the operation lock — the caller must already hold the handle — and it does not start any work.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Handle acquired by the calling workflow; must be non-null and is released according to the policy below. |
| `displayName` | `String` | Task name shown in the InfoHud and used in diagnostics; stored in the inherited `name` field. |
| `callbacks` | `LvcTaskCallbacks<T>` | Sinks invoked once from `stop()`; the success consumer receives the `complete` payload. |
| `releaseLockOnSuccess` | `boolean` | `true` releases the registry lock when the task stops successfully; `false` leaves it held for the caller. |

### Returns
`LvcTaskBase` instance.

---

## handle

### Signature
```java
protected LvcOperationHandle handle()
```

### Description
Returns the operation handle supplied to the constructor so subclasses can log against it and access `repositoryDirectory()`. The returned record is immutable; the base class never replaces or nulls the field, so the value is stable for the whole task lifetime.

### Parameters
None.

### Returns
`LvcOperationHandle` — the handle passed at construction, never `null`.

---

## shouldRemove

### Signature
```java
public boolean shouldRemove()
```

### Description
Tells the Litematica scheduler when to drop the task: it returns `true` when the captured epoch is no longer current (the world unloaded), when the inherited `finished` flag is set by [`complete`](#complete) or [`fail`](#fail), or when `super.shouldRemove()` is true. The epoch term is checked first so a task whose world is gone is removed even if the parent still has pending work.

### Parameters
None.

### Returns
`boolean` — `true` when the task should be removed from the scheduler.

---

## complete

### Signature
```java
protected boolean complete(T result)
```

### Description
Records a successful outcome: stores `result` (verbatim, without a null check), sets `succeeded`, logs `LvcDiagnostics.taskCompleted`, and sets the inherited `finished` flag. It never releases the lock or invokes a callback — both happen later in [`stop`](#stop) — and always returns `true`, which is the value `LvcChunkedTaskBase.execute` returns to end the current tick with the task finished.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `result` | `T` | Payload for the success callback; may be `null` and is passed through unchanged. |

### Returns
`boolean` — always `true`.

---

## fail

### Signature
```java
protected boolean fail(Exception failure)
```

### Description
Records a failure: stores the exception after a null check, logs `LvcDiagnostics.taskFailed`, and sets the inherited `finished` flag. `succeeded` is left as it was, so a task that called `complete` and then `fail` still reports failure because the failure branch is tested first in [`deliverCallback`](#delivercallback). Returns `true` for the same reason as [`complete`](#complete) — it is the return value of the `execute` catch path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `failure` | `Exception` | The failure to report to the failure callback; must be non-null. |

### Returns
`boolean` — always `true`.

---

## stop

### Signature
```java
public void stop()
```

### Description
Called by the Litematica scheduler when the task is removed. It computes `shouldRelease = !succeeded || releaseLockOnSuccess` — failed and aborted tasks always release, successful ones only when the caller opted in — then calls [`deliverCallback`](#delivercallback) and `super.stop()` inside a `try`, and unconditionally removes the InfoHud renderer in the `finally`. The callback runnable is posted before `super.stop()` runs, so Gitmatica's callback delivery and `TaskBase`'s own stop handling are both triggered by the same stop.

### Parameters
None.

### Returns
`void`

---

## deliverCallback

### Signature
```java
private void deliverCallback(boolean shouldRelease)
```

### Description
The single delivery point for all three callbacks. It returns immediately if `callbackDelivered` is already `true`, otherwise sets the flag and posts a runnable through `Minecraft.getInstance().execute`, so the callbacks always run on the client thread. Inside the runnable the epoch is re-checked: a stale epoch logs `"suppressing stale task callback after world unload task={}"` at debug level and returns without releasing or invoking anything, because `LvcTaskRegistry.abortActiveOperationForWorldUnload` has already cleared the registry state. Otherwise it releases the handle through `LvcTaskRegistry.release` *before* invoking the callback, then dispatches to `callbacks.failure()` when `failure != null`, to `callbacks.success()` with `result` when `succeeded`, and to `callbacks.aborted()` (plus `LvcDiagnostics.taskAborted`) otherwise.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `shouldRelease` | `boolean` | Whether to release the operation handle; computed once by `stop()` as `!succeeded || releaseLockOnSuccess`. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcTaskBase_SDD.md](./LvcTaskBase_SDD.md)
