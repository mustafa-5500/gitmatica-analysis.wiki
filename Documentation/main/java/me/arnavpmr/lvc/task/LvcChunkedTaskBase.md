# LvcChunkedTaskBase

> **Software Detailed Documentation:** [LvcChunkedTaskBase_SDD.md](./LvcChunkedTaskBase_SDD.md)  
> **Source File:** [LvcChunkedTaskBase.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcChunkedTaskBase.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcChunkedTaskBase (Constructor)](#lvcchunkedtaskbase-constructor)
- [LvcChunkedTaskBase (Constructor, budgetNanos)](#lvcchunkedtaskbase-constructor-budgetnanos)
- [execute](#execute)
- [shouldContinueWithinTick](#shouldcontinuewithintick)
- [executionDeadlineNanos](#executiondeadlinenanos)
- [serverTickAwareDeadlineNanos](#servertickawaredeadlinenanos)
- [updateProgressHud](#updateprogresshud)
- [step](#step)
- [result](#result)
- [See Also](#see-also)


## Usage

`LvcChunkedTaskBase` is the abstract base for Gitmatica tasks whose work is spread over several Litematica scheduler ticks. Subclasses implement `step()`, one resumable unit of work that reports completion, and `result()`, which produces the success value, and inherit a `final execute` that loops steps until the per-tick budget runs out. Constructors are `protected` and require an already-acquired `LvcOperationHandle`, a display name, callbacks and the release-on-success flag; subclasses that need a wider or narrower slice use the explicit-budget constructor with `LITEMATICA_VERIFIER_BUDGET_NANOS` or `LITEMATICA_DIRECT_PASTE_BUDGET_NANOS`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChunkedTaskBase.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `LITEMATICA_VERIFIER_BUDGET_NANOS` (`long`)  -  `50_000_000L` (50 ms) slice named after Litematica's verifier tick window; used by read-only scans and checkout preflight.
- `LITEMATICA_DIRECT_PASTE_BUDGET_NANOS` (`long`)  -  `60_000_000L` (60 ms) slice for tasks that write blocks directly into the world.
- `DEFAULT_BUDGET_NANOS` (`long`)  -  `25_000_000L` (25 ms) private default applied by the four-argument constructor, intentionally conservative for world-writing tasks that do not opt in.
- `budgetNanos` (`long`)  -  Per-instance slice captured at construction; returned through `executionDeadlineNanos()` and never mutated.

---

## LvcChunkedTaskBase (Constructor)

### Signature
```java
protected LvcChunkedTaskBase(LvcOperationHandle handle, String displayName, LvcTaskCallbacks<T> callbacks,
                             boolean releaseLockOnSuccess)
```

### Description
Convenience constructor that forwards to the explicit-budget overload with `DEFAULT_BUDGET_NANOS`, giving conservative tick behavior to subclasses that never choose a budget.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle acquired from `LvcTaskRegistry`; identifies the operation in diagnostics and releases the lock on completion. |
| `displayName` | `String` | Human-readable task name shown in the info HUD and diagnostics. |
| `callbacks` | `LvcTaskCallbacks<T>` | Success/failure/abort callbacks invoked once, on the client thread, when the task stops. |
| `releaseLockOnSuccess` | `boolean` | Whether the operation lock is released when the task succeeds rather than only when it fails or aborts. |

### Returns
`LvcChunkedTaskBase` instance.

---

## LvcChunkedTaskBase (Constructor, budgetNanos)

### Signature
```java
protected LvcChunkedTaskBase(LvcOperationHandle handle, String displayName, LvcTaskCallbacks<T> callbacks,
                             boolean releaseLockOnSuccess, long budgetNanos)
```

### Description
Initializes the superclass state (null checks, world-epoch capture, info-HUD registration, creation logging) and stores the supplied per-tick budget. The budget is not validated or clamped, so a value of zero or less makes `execute` return without doing any work.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle acquired from `LvcTaskRegistry`. |
| `displayName` | `String` | Task name used by the info HUD and diagnostics. |
| `callbacks` | `LvcTaskCallbacks<T>` | Callbacks delivered once when the task stops. |
| `releaseLockOnSuccess` | `boolean` | Whether the lock is released on success as well as on failure/abort. |
| `budgetNanos` | `long` | Maximum nanoseconds of work this task may consume per scheduler tick. |

### Returns
`LvcChunkedTaskBase` instance.

---

## execute

### Signature
```java
@Override
public final boolean execute(ProfilerFiller profiler)
```

### Description
Runs the tick's work. It computes `executionDeadlineNanos()` once, and if the deadline has already passed it only calls `updateProgressHud()` and returns `false`. Otherwise it repeatedly calls `step()` until a step returns `true` (then `complete(result())` ends the task), the deadline passes, or `shouldContinueWithinTick()` returns `false`; incomplete ticks finish with `updateProgressHud()` and `false`. Any `Exception` from `step()`, `result()` or `complete()` is handed to `fail(e)`, which also returns `true`. The `profiler` argument is accepted for the Litematica contract and not used.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `profiler` | `ProfilerFiller` | Per-tick profiler supplied by Litematica; ignored by this implementation. |

### Returns
`boolean`  -  `true` when the task finished, successfully or with failure, so Litematica removes it; `false` when it must run again next tick.

---

## shouldContinueWithinTick

### Signature
```java
protected boolean shouldContinueWithinTick()
```

### Description
Yield hook evaluated as the second half of the loop condition: after a step completes, and only once the deadline is known not to have expired, it decides whether another step may start in the same tick. The default returns `true`, meaning "keep stepping while time remains"; subclasses return `false` to end the tick early, for example when a restore engine signals that the next step should start in a fresh tick.

### Parameters
None.

### Returns
`boolean`  -  `true` to allow more steps in this tick, `false` to stop after the current one.

---

## executionDeadlineNanos

### Signature
```java
protected long executionDeadlineNanos()
```

### Description
Returns `Util.getNanos() + budgetNanos`, the absolute deadline used by `execute`. Subclasses override it to derive a server-tick-aware deadline from `serverTickAwareDeadlineNanos`, so the mod's work shrinks when the vanilla tick already consumed most of the frame.

### Parameters
None.

### Returns
`long`  -  deadline on the `Util.getNanos()` time base.

---

## serverTickAwareDeadlineNanos

### Signature
```java
protected static long serverTickAwareDeadlineNanos(ServerLevel world, long maxTotalTickNanos)
```

### Description
Computes a deadline that subtracts the current vanilla tick duration from the total slice. It reads `world.getServer().getTickTimesNanos()` at index `getTickCount() % 100` (Minecraft's rolling 100-tick window) and returns `Util.getNanos() + Math.max(0L, maxTotalTickNanos - vanillaTickTime)`. When the vanilla tick alone already met or exceeded the budget the deadline collapses to "now", so the next `execute` does no work at all.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `ServerLevel` | Server level whose tick timings are consulted; must have a non-null server. |
| `maxTotalTickNanos` | `long` | Total slice, vanilla plus mod work, in nanoseconds. |

### Returns
`long`  -  deadline on the `Util.getNanos()` time base, clamped to at most `maxTotalTickNanos` from now.

---

## updateProgressHud

### Signature
```java
protected void updateProgressHud()
```

### Description
No-op hook called exactly once per incomplete tick, on both the early-deadline and post-loop exits. Subclasses override it to push progress text into the Litematica info HUD; it is never called on the tick that completes the task.

### Parameters
None.

### Returns
`void`

---

## step

### Signature
```java
protected abstract boolean step() throws Exception
```

### Description
Performs one resumable unit of work and reports whether the task is finished. Implementations must be cheap enough to run several times per tick and must keep their own cursor/index state between calls. A `true` return causes `result()` to be collected immediately in the same tick; a thrown `Exception` is converted to a task failure by `execute`.

### Parameters
None.

### Returns
`boolean`  -  `true` when all work is done and `result()` may be called, `false` to continue on a later step.

---

## result

### Signature
```java
protected abstract T result() throws Exception
```

### Description
Produces the task's success value once `step()` reported completion. It is called inside the `execute` try block, so an exception here fails the task rather than reporting success; whatever it returns is stored by `LvcTaskBase.complete` and later passed to the success callback.

### Parameters
None.

### Returns
`T`  -  the task result delivered to `LvcTaskCallbacks.success()`.

---

## See Also

- **Software Detailed Design:** [LvcChunkedTaskBase_SDD.md](./LvcChunkedTaskBase_SDD.md)
