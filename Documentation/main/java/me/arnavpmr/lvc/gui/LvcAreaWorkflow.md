# LvcAreaWorkflow

> **Software Detailed Documentation:** [LvcAreaWorkflow_SDD.md](./LvcAreaWorkflow_SDD.md)  
> **Source File:** [LvcAreaWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcAreaWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcAreaWorkflow (Constructor)](#lvcareaworkflow-constructor)
- [promptClearArea](#promptcleararea)
- [discardChanges](#discardchanges)
- [scheduleRemoteClear](#scheduleremoteclear)
- [scheduleClear](#scheduleclear)
- [scheduleDiscard (Level)](#schedulediscard-level)
- [scheduleDiscard (LvcOperationHandle)](#schedulediscard-lvcoperationhandle)
- [scheduleRemoteDiscard](#scheduleremotediscard)
- [openDiscardConfirm](#opendiscardconfirm)
- [openClearAreaConfirm](#openclearareaconfirm)
- [openRemoteClearAreaConfirm](#openremoteclearareaconfirm)
- [showLossyRemoteWarning](#showlossyremotewarning)
- [See Also](#see-also)


## Usage

`LvcAreaWorkflow` implements the two destructive world operations of the LVC project screen: **Clear Area** (replace every tracked block with air) and **Discard Changes** (restore the tracked area to the committed state). [`GuiLvcProjectController`](./GuiLvcProjectController.md) calls `promptClearArea` for the `CLEAR_AREA` button and `discardChanges` for the `DISCARD_CHANGES` button; both ask the user for confirmation and then hand the work to a Litematica task. The class is a package-private static utility: it is never instantiated and every method runs on the client thread, so callers must already be on that thread and must have an open project (`controller.gui.repositoryDirectory`).

Two invariants govern the callers. First, a world-mutating task needs an `LvcOperationHandle`; for Clear Area the handle is acquired *before* the confirmation dialog and is either released on cancel or transferred to the scheduled task. Second, a non-`DIRECT` world backend (command or Servux) is routed to `LvcRemoteServerApplyTask` instead of the local semantic tasks.

---

## Decomposition Diagram

Function-level call decomposition for `LvcAreaWorkflow.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcAreaWorkflow.java
skinparam packageStyle rectangle

rectangle "LvcAreaWorkflow.java" <<FileLevel>> as file_LvcAreaWorkflow {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcAreaWorkflow {
    component "LvcAreaWorkflow.java::<b>LvcAreaWorkflow()</b>" <<FunctionLevel>> as m_1
    component "LvcAreaWorkflow.java::<b>discardChanges()</b>" <<FunctionLevel>> as m_2
    component "LvcAreaWorkflow.java::<b>openClearAreaConfirm()</b>" <<FunctionLevel>> as m_3
    component "LvcAreaWorkflow.java::<b>openDiscardConfirm()</b>" <<FunctionLevel>> as m_4
    component "LvcAreaWorkflow.java::<b>openRemoteClearAreaConfirm()</b>" <<FunctionLevel>> as m_5
    component "LvcAreaWorkflow.java::<b>promptClearArea()</b>" <<FunctionLevel>> as m_6
    component "LvcAreaWorkflow.java::<b>scheduleClear()</b>" <<FunctionLevel>> as m_7
    component "LvcAreaWorkflow.java::<b>scheduleDiscard()</b>" <<FunctionLevel>> as m_8
    component "LvcAreaWorkflow.java::<b>scheduleRemoteClear()</b>" <<FunctionLevel>> as m_9
    component "LvcAreaWorkflow.java::<b>scheduleRemoteDiscard()</b>" <<FunctionLevel>> as m_10
    component "LvcAreaWorkflow.java::<b>showLossyRemoteWarning()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "LvcSemanticClearTask()" as ext_14
cloud "LvcSemanticDiscardTask()" as ext_20
cloud "acquire()" as ext_12
cloud "activeOperationName()" as ext_4
cloud "clear()" as ext_23
cloud "confirmParent()" as ext_9
cloud "debug()" as ext_8
cloud "discard()" as ext_25
cloud "getInstance()" as ext_1
cloud "hasActiveOperation()" as ext_3
cloud "id()" as ext_13
cloud "initGui()" as ext_21
cloud "lossy()" as ext_26
cloud "of()" as ext_15
cloud "refreshTrackingOverlayAfterWorldMutation()" as ext_16
cloud "regionCount()" as ext_18
cloud "regionCountText()" as ext_17
cloud "release()" as ext_10
cloud "resolve()" as ext_5
cloud "resolveSemanticRestoreWorld()" as ext_6
cloud "run()" as ext_11
cloud "scheduleClient()" as ext_24
cloud "scheduleForWorld()" as ext_19
cloud "scheduleStarted()" as ext_22
cloud "show()" as ext_2
cloud "showTaskError()" as ext_7

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> m_4
m_2 --> m_10
m_2 --> ext_6
m_2 --> m_8
m_2 --> ext_7
m_3 --> ext_8
m_3 --> m_7
m_3 --> ext_9
m_3 --> ext_10
m_4 --> ext_8
m_4 --> ext_11
m_4 --> ext_9
m_5 --> ext_8
m_5 --> m_9
m_5 --> ext_9
m_5 --> ext_10
m_6 --> ext_1
m_6 --> ext_2
m_6 --> ext_12
m_6 --> ext_5
m_6 --> ext_8
m_6 --> ext_13
m_6 --> m_5
m_6 --> ext_6
m_6 --> m_3
m_6 --> ext_10
m_6 --> ext_7
m_7 --> ext_14
m_7 --> ext_15
m_7 --> ext_16
m_7 --> ext_2
m_7 --> ext_17
m_7 --> ext_18
m_7 --> ext_7
m_7 --> ext_19
m_8 --> ext_20
m_8 --> ext_15
m_8 --> ext_16
m_8 --> ext_2
m_8 --> ext_21
m_8 --> ext_17
m_8 --> ext_7
m_8 --> ext_22
m_9 --> ext_23
m_9 --> ext_15
m_9 --> ext_16
m_9 --> ext_2
m_9 --> ext_17
m_9 --> ext_18
m_9 --> m_11
m_9 --> ext_7
m_9 --> ext_24
m_10 --> ext_12
m_10 --> ext_25
m_10 --> ext_15
m_10 --> ext_16
m_10 --> ext_21
m_10 --> ext_2
m_10 --> ext_17
m_10 --> ext_18
m_10 --> m_11
m_10 --> ext_7
m_10 --> ext_24
m_11 --> ext_26
m_11 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcAreaWorkflow_decomposition_light.puml) · [dark theme](LvcAreaWorkflow_decomposition_dark.puml)

---

## LvcAreaWorkflow (Constructor)

### Signature
```java
private LvcAreaWorkflow()
```

### Description
Private no-op constructor that prevents instantiation of this static workflow holder.

### Parameters
None.

### Returns
`LvcAreaWorkflow` instance.

---

## promptClearArea

### Signature
```java
static void promptClearArea(GuiLvcProjectController controller)
```

### Description
Entry point for the **Clear Area** button. It rejects a missing client world with `gitmatica.error.lvc_project.no_world`, acquires the `"LVC Clear Area"` operation handle through `LvcOperationCoordinator.acquire` (which reports `gitmatica.error.lvc_project.operation_running` on failure), and then branches on `LvcWorldBackend.resolve`: non-`DIRECT` worlds go to the remote clear confirmation, `DIRECT` worlds resolve the semantic restore world via `LvcWorldAccess.resolveSemanticRestoreWorld` and go to the local clear confirmation. Any exception before the task takes ownership releases the handle and reports `gitmatica.error.lvc_project.clear_area_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller; its `gui.repositoryDirectory` names the repository and `gui` becomes the confirmation-dialog parent. |

### Returns
`void`

---

## discardChanges

### Signature
```java
static void discardChanges(GuiLvcProjectController controller)
```

### Description
Entry point for the **Discard Changes** button. It refuses to run without a client world (`no_world`) or while another operation is active (`operation_running`, argument `LvcTaskRegistry.activeOperationName()`), then opens a confirmation dialog whose confirm action acquires the handle and schedules either `LvcSemanticDiscardTask` (`DIRECT` world) or `LvcRemoteServerApplyTask.discard` (any other backend). Exceptions raised while resolving the backend or restore world are reported as `gitmatica.error.lvc_project.discard_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller supplying the repository directory and screen. |

### Returns
`void`

---

## scheduleRemoteClear

### Signature
```java
private static void scheduleRemoteClear(GuiLvcProjectController controller, LvcOperationHandle handle, Level world)
```

### Description
Builds and schedules `LvcRemoteServerApplyTask.clear` for a command/Servux backend. On success it refreshes the tracking overlay, shows `gitmatica.message.lvc_project.remote_clear_sent` with `LvcOperationCoordinator.regionCountText(result.regionCount())`, and then warns via `showLossyRemoteWarning`; failures are reported with recovery marking (`showTaskError(..., true)`) and an abort shows `task_aborted` with `"LVC Clear Area"`. The task is queued with `LvcTaskScheduling.scheduleClient`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Controller used for the post-run overlay refresh and messages. |
| `handle` | `LvcOperationHandle` | Already-acquired registry handle; ownership passes to the task. |
| `world` | `Level` | Client world handed to the remote apply task. |

### Returns
`void`

---

## scheduleClear

### Signature
```java
static void scheduleClear(GuiLvcProjectController controller, LvcOperationHandle handle, Level restoreWorld)
```

### Description
Builds a `LvcSemanticClearTask` for a `DIRECT` world and queues it with `LvcTaskScheduling.scheduleForWorld(restoreWorld, task)`; unlike the discard paths it does not emit a `task_started` message. Success refreshes the overlay and reports `gitmatica.message.lvc_project.clear_area_cleared` with `result.clearedBlocks()` and the translated region count; failure and abort use the same keys as the remote variant.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Controller used for the post-run overlay refresh and messages. |
| `handle` | `LvcOperationHandle` | Acquired registry handle; ownership passes to the task. |
| `restoreWorld` | `Level` | World resolved by `LvcWorldAccess.resolveSemanticRestoreWorld`; the task requires server-authoritative access. |

### Returns
`void`

---

## scheduleDiscard (Level)

### Signature
```java
private static void scheduleDiscard(GuiLvcProjectController controller, Level restoreWorld)
```

### Description
Confirmation callback for a `DIRECT` world. It acquires the `"LVC Discard Changes"` handle and, when acquisition succeeds, delegates to the four-argument overload with `targetCommit` `null` (meaning "discard to HEAD"). A failed acquisition is silent here because `LvcOperationCoordinator.acquire` already reported the running operation.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller. |
| `restoreWorld` | `Level` | Semantic restore world captured before the dialog was opened. |

### Returns
`void`

---

## scheduleDiscard (LvcOperationHandle)

### Signature
```java
private static void scheduleDiscard(GuiLvcProjectController controller, LvcOperationHandle handle,
                                    Level restoreWorld, String targetCommit)
```

### Description
Builds a `LvcSemanticDiscardTask` and schedules it through `LvcOperationCoordinator.scheduleStarted`. Success first refreshes the tracking overlay, then stops with `gitmatica.error.lvc_project.no_changes_to_discard` when `result.discarded()` is `false`; otherwise it re-initialises the project GUI and shows `discarded_changes` with `result.restoredRegionCount()` or `discarded_changes_no_regions` when the count is zero.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Controller used for refresh, GUI re-init and messages. |
| `handle` | `LvcOperationHandle` | Acquired registry handle; ownership passes to the task. |
| `restoreWorld` | `Level` | Semantic restore world for the task. |
| `targetCommit` | `String` | Commit to restore, or `null` to discard to the current HEAD. |

### Returns
`void`

---

## scheduleRemoteDiscard

### Signature
```java
private static void scheduleRemoteDiscard(GuiLvcProjectController controller, Level world)
```

### Description
Confirmation callback for a non-`DIRECT` world. It acquires the discard handle and schedules `LvcRemoteServerApplyTask.discard` with a `null` target commit; success refreshes the overlay, re-initialises the GUI, shows `gitmatica.message.lvc_project.discarded_changes` with the region count, and then calls `showLossyRemoteWarning`. The task is queued with `LvcTaskScheduling.scheduleClient`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Controller used for the post-run overlay refresh, GUI re-init and messages. |
| `world` | `Level` | Client world handed to the remote apply task. |

### Returns
`void`

---

## openDiscardConfirm

### Signature
```java
private static void openDiscardConfirm(GuiLvcProjectController controller, Runnable confirmed)
```

### Description
Shows the discard confirmation unless `LvcConfigs.Generic.SHOW_DISCARD_CHANGES_WARNING` is disabled, in which case it logs a debug line and runs `confirmed` immediately. The dialog is a `GuiLvcWarningConfirmDialog` opened for `LvcOperationCoordinator.confirmParent(controller)` with the `confirm_discard_changes` title/message keys, the same config option as the "don't show again" target, operation name `"LVC Discard Changes"`, and a no-op cancel action.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller providing the dialog parent. |
| `confirmed` | `Runnable` | Action to run when the user confirms (or when the warning is disabled). |

### Returns
`void`

---

## openClearAreaConfirm

### Signature
```java
private static void openClearAreaConfirm(GuiLvcProjectController controller, LvcOperationHandle handle, Level restoreWorld)
```

### Description
Shows the clear-area confirmation unless `LvcConfigs.Generic.SHOW_CLEAR_AREA_WARNING` is disabled, in which case it logs a debug line and calls `scheduleClear` directly. On confirm the dialog calls `scheduleClear(controller, handle, restoreWorld)`; on cancel it calls `LvcTaskRegistry.release(handle)` so the pre-acquired handle is not leaked.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller providing the dialog parent. |
| `handle` | `LvcOperationHandle` | Handle acquired by `promptClearArea`; released on cancel. |
| `restoreWorld` | `Level` | Semantic restore world passed to the confirmed action. |

### Returns
`void`

---

## openRemoteClearAreaConfirm

### Signature
```java
private static void openRemoteClearAreaConfirm(GuiLvcProjectController controller, LvcOperationHandle handle, Level world)
```

### Description
Remote-backend twin of `openClearAreaConfirm`: it shares the `SHOW_CLEAR_AREA_WARNING` option and the `confirm_clear_area` title/message keys, but its confirmed action calls `scheduleRemoteClear` with the original client world. As with the local variant, cancelling releases the handle.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller providing the dialog parent. |
| `handle` | `LvcOperationHandle` | Handle acquired by `promptClearArea`; released on cancel. |
| `world` | `Level` | Client world handed to `scheduleRemoteClear` on confirm. |

### Returns
`void`

---

## showLossyRemoteWarning

### Signature
```java
private static void showLossyRemoteWarning(LvcRemoteServerApplyTask.Result result)
```

### Description
Appends a warning message when the backend reported a lossy apply. It shows `gitmatica.message.lvc_project.lossy_command_apply` only when `result.lossy()` is `true` and stays silent otherwise.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `result` | `LvcRemoteServerApplyTask.Result` | Completed remote apply result whose `lossy()` flag reflects `LvcWorldBackend.lossy()`. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcAreaWorkflow_SDD.md](./LvcAreaWorkflow_SDD.md)
