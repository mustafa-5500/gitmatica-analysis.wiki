# LvcOperationCoordinator

> **Software Detailed Documentation:** [LvcOperationCoordinator_SDD.md](./LvcOperationCoordinator_SDD.md)  
> **Source File:** [LvcOperationCoordinator.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcOperationCoordinator.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcOperationCoordinator (Constructor)](#lvcoperationcoordinator-constructor)
- [acquire](#acquire)
- [scheduleStarted](#schedulestarted)
- [regionCountText](#regioncounttext)
- [confirmParent](#confirmparent)
- [showUnsavedChangesNotice](#showunsavedchangesnotice)
- [screenName](#screenname)
- [ConfirmListener (record)](#confirmlistener-record)
- [onActionConfirmed](#onactionconfirmed)
- [onActionCancelled](#onactioncancelled)
- [See Also](#see-also)


## Usage

`LvcOperationCoordinator` is the package-private, all-static helper that the GUI workflow classes (`LvcAreaWorkflow`, `LvcCheckoutWorkflow`, `LvcMergeWorkflow`, `LvcVersionWorkflow`, `LvcVersionDeleteWorkflow` and `LvcProjectRecoveryWorkflow`) use around world-mutating operations. `acquire` takes the single foreground lease from [`LvcTaskRegistry`](../task/LvcTaskRegistry.md) and fails with a translated message when another operation is already running; `scheduleStarted` hands an LVC task to Litematica's scheduler and posts the "task started" message; the remaining helpers format region counts, resolve the parent screen for confirmation dialogs, and show the unsaved-changes notice.

The class is never instantiated. All methods read client-only state (`GuiUtils.getCurrentScreen`, `GuiBase.openGui`, GUI messages), so callers must invoke them on the client thread, and every `acquire` result must be checked with `isEmpty()` before the workflow continues.

---

## Decomposition Diagram

Function-level call decomposition for `LvcOperationCoordinator.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcOperationCoordinator.java
skinparam packageStyle rectangle

rectangle "LvcOperationCoordinator.java" <<FileLevel>> as file_LvcOperationCoordinator {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcOperationCoordinator {
    component "LvcOperationCoordinator.java::<b>LvcOperationCoordinator()</b>" <<FunctionLevel>> as m_1
    component "LvcOperationCoordinator.java::<b>acquire()</b>" <<FunctionLevel>> as m_2
    component "LvcOperationCoordinator.java::<b>confirmParent()</b>" <<FunctionLevel>> as m_3
    component "LvcOperationCoordinator.java::<b>onActionCancelled()</b>" <<FunctionLevel>> as m_4
    component "LvcOperationCoordinator.java::<b>onActionConfirmed()</b>" <<FunctionLevel>> as m_5
    component "LvcOperationCoordinator.java::<b>regionCountText()</b>" <<FunctionLevel>> as m_6
    component "LvcOperationCoordinator.java::<b>scheduleStarted()</b>" <<FunctionLevel>> as m_7
    component "LvcOperationCoordinator.java::<b>screenName()</b>" <<FunctionLevel>> as m_8
    component "LvcOperationCoordinator.java::<b>showUnsavedChangesNotice()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "activeOperationName()" as ext_3
cloud "debug()" as ext_5
cloud "focusTrackingOverlay()" as ext_4
cloud "run()" as ext_6
cloud "scheduleForWorld()" as ext_7
cloud "show()" as ext_2
cloud "tryAcquire()" as ext_1

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_3 --> ext_5
m_3 <--> m_8
m_5 --> ext_6
m_7 --> ext_7
m_7 --> ext_2
m_9 --> ext_5
m_9 <--> m_3
@enduml
```

PlantUML sources: [light theme](LvcOperationCoordinator_decomposition_light.puml) · [dark theme](LvcOperationCoordinator_decomposition_dark.puml)

---

## Fields

- `UNSAVED_CHANGES_TEXT_COLOR` (`int`)  -  `0xFFB0B0B0`; opaque light-grey text colour used for the body of the unsaved-changes notice.
- `UNSAVED_CHANGES_DIALOG_WIDTH` (`int`)  -  `250`; requested width of the unsaved-changes notice, passed to `GuiLvcNoticeDialog`.
- `UNSAVED_CHANGES_DIALOG_PADDING` (`int`)  -  `8`; requested inner padding of the unsaved-changes notice.

---

## LvcOperationCoordinator (Constructor)

### Signature
```java
private LvcOperationCoordinator()
```

### Description
Private no-op constructor that keeps this static helper non-instantiable; it holds no state, so no instance is ever needed.

### Parameters
None.

### Returns
`LvcOperationCoordinator` instance.

---

## acquire

### Signature
```java
static Optional<LvcOperationHandle> acquire(GuiLvcProjectController controller, String name)
```

### Description
Requests the single foreground operation lease from `LvcTaskRegistry.tryAcquire(name, controller.gui.repositoryDirectory)`. When the registry refuses, it shows `gitmatica.error.lvc_project.operation_running` with `LvcTaskRegistry.activeOperationName()` attached and returns the empty handle; on success it focuses the tracking overlay through `controller.focusTrackingOverlay()` and logs the acquisition with `LvcDiagnostics.debug`. The returned handle must be released by the caller (normally indirectly, when the scheduled task finishes).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller; must be non-null because its `gui.repositoryDirectory` keys the lease and `focusTrackingOverlay` is called on success. |
| `name` | `String` | Operation name recorded in the handle; non-null (the registry null-checks it) and conventionally prefixed with `"LVC "`, which the registry strips when displaying it. |

### Returns
`Optional<LvcOperationHandle>`  -  the acquired lease, or empty when another operation or a world unload blocked it (the error message has already been shown).

---

## scheduleStarted

### Signature
```java
static void scheduleStarted(Level world, ITask task, String taskName)
```

### Description
Schedules `task` for the given world via `LvcTaskScheduling.scheduleForWorld`  -  Litematica's server scheduler when `world` is a `ServerLevel`, otherwise its client scheduler, in both cases at interval `1`  -  and then posts the `INFO` message `gitmatica.message.lvc_project.task_started` with `taskName`. The task is queued before the message is shown, so the message can appear after the first task step.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | World the task belongs to; selects which Litematica `TaskScheduler` instance is used. |
| `task` | `ITask` | Litematica task to enqueue; the registry already holds a handle for it when this is called. |
| `taskName` | `String` | Name used in the started message and, by the workflows, also the name passed to `acquire`. |

### Returns
`void`

---

## regionCountText

### Signature
```java
static String regionCountText(int regionCount)
```

### Description
Returns `StringUtils.translate` of `gitmatica.gui.label.lvc_project.region_count_one` when `regionCount == 1`, otherwise of `gitmatica.gui.label.lvc_project.region_count_many`, passing the count as the sole format argument. It is used to build other messages (confirmations and success summaries) rather than being displayed on its own.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `regionCount` | `int` | Number of regions to name; the singular key is chosen only for exactly `1`, so `0` and negative values use the plural key. |

### Returns
`String`  -  the translated, count-formatted region label.

---

## confirmParent

### Signature
```java
static Screen confirmParent(GuiLvcProjectController controller)
```

### Description
Returns the screen a confirmation or notice dialog should use as its parent. It reads `GuiUtils.getCurrentScreen()` and substitutes `controller.gui` when the current screen is that exact project-manager instance (the usual case, since the workflow runs from the project screen); any other screen, including `null`, is returned unchanged. The choice is logged with `LvcDiagnostics.debug` together with the screen class names and whether the project screen is open.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller whose `gui` is compared by identity and returned when it is the current screen. |

### Returns
`Screen`  -  the dialog parent; `null` when no screen is currently open and the project manager is not the current screen.

---

## showUnsavedChangesNotice

### Signature
```java
static void showUnsavedChangesNotice(GuiLvcProjectController controller, String operationName)
```

### Description
Logs that a world mutation was blocked by unsaved changes and opens a `GuiLvcNoticeDialog` through `GuiBase.openGui` with the parent from `confirmParent(controller)`, the configured width and padding, the title `gitmatica.gui.title.lvc_project.unsaved_changes`, the message `gitmatica.gui.message.lvc_project.unsaved_changes` and `UNSAVED_CHANGES_TEXT_COLOR`. The dialog only offers OK, so it informs the user without offering a save shortcut.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Controller used to resolve the dialog parent and to read `gui.repositoryDirectory` for the log line. |
| `operationName` | `String` | Name of the blocked operation (for example `"LVC Merge Branch"`); diagnostics only, it is not shown in the dialog. |

### Returns
`void`

---

## screenName

### Signature
```java
private static String screenName(Screen screen)
```

### Description
Returns `"<none>"` for a null screen, otherwise `screen.getClass().getSimpleName()`. It only exists to keep the `confirmParent` debug line null-safe.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `screen` | `Screen` | Screen to name; may be null. |

### Returns
`String`  -  the simple class name, or `"<none>"`.

---

## ConfirmListener (record)

### Signature
```java
record ConfirmListener(Runnable confirmed) implements IConfirmationListener
```

### Description
Package-private adapter that turns a `Runnable` into the `IConfirmationListener` shape used by malilib confirmation dialogs. The canonical constructor is implicit and performs no null check, so a null `confirmed` only fails when the user confirms. The record is declared inside the coordinator but has no call site in the current source; the GUI command listeners still implement their own listeners.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `confirmed` | `Runnable` | Action to execute when the user confirms; expected non-null. |

### Returns
`ConfirmListener` record instance.

---

## onActionConfirmed

### Signature
```java
public boolean onActionConfirmed()
```

### Description
Runs the stored `confirmed` action and returns `true`, which closes the confirmation dialog. The action runs on the calling (client) thread, and any exception it throws propagates out of the listener rather than being handled here.

### Parameters
None.

### Returns
`boolean`  -  always `true`.

---

## onActionCancelled

### Signature
```java
public boolean onActionCancelled()
```

### Description
Does nothing and returns `true`, so cancelling closes the dialog without running the action. The stored `Runnable` is not consumed or cleared.

### Parameters
None.

### Returns
`boolean`  -  always `true`.

---

## See Also

- **Software Detailed Design:** [LvcOperationCoordinator_SDD.md](./LvcOperationCoordinator_SDD.md)
