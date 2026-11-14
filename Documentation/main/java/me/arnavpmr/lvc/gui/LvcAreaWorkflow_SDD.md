# LvcAreaWorkflow — Software Detailed Design

> **API Documentation:** [LvcAreaWorkflow.md](./LvcAreaWorkflow.md)  
> **Source File:** [LvcAreaWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcAreaWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `promptClearArea()`](#5-promptcleararea)
- [6. `discardChanges()`](#6-discardchanges)
- [7. `scheduleRemoteClear()`](#7-scheduleremoteclear)
- [8. `scheduleClear()`](#8-scheduleclear)
- [9. `scheduleDiscard()` (Level)](#9-schedulediscard-level)
- [10. `scheduleDiscard()` (LvcOperationHandle)](#10-schedulediscard-lvcoperationhandle)
- [11. `scheduleRemoteDiscard()`](#11-scheduleremotediscard)
- [12. `openDiscardConfirm()`](#12-opendiscardconfirm)
- [13. `openClearAreaConfirm()`](#13-openclearareaconfirm)
- [14. `openRemoteClearAreaConfirm()`](#14-openremoteclearareaconfirm)
- [15. `showLossyRemoteWarning()`](#15-showlossyremotewarning)


## Usage

`LvcAreaWorkflow` sits between the `CLEAR_AREA` / `DISCARD_CHANGES` buttons of the LVC project screen and the Litematica task scheduler. [`GuiLvcProjectController`](./GuiLvcProjectController.md) calls the two `prompt*` methods on the client thread; those methods validate the world and active-operation state, open a `GuiLvcWarningConfirmDialog`, and schedule the real work as a Litematica task that then runs on the client or server task scheduler depending on the world type. The class has no state, no lifecycle and no thread affinity of its own; the only object it owns transiently is the `LvcOperationHandle`, which is either transferred to a scheduled task or released.

---

## 1. Overview

The workflow exists so that the two world-mutating LVC actions share one place for the three things that must never be skipped: gating on a client world, gating on the global operation registry, and asking for confirmation before blocks are destroyed. It also hides the `DIRECT` versus remote-backend split: a singleplayer-integrated server can be mutated through the semantic restore engine, while command/Servux backends require `LvcRemoteServerApplyTask` and may be lossy.

Key collaborators are `LvcWorldBackend` (backend resolution), `LvcWorldAccess` (semantic restore world), `LvcTaskRegistry` and `LvcOperationCoordinator` (operation gating, region-count text, confirm parent, `scheduleStarted`), `LvcSemanticClearTask` / `LvcSemanticDiscardTask` (local mutation), `LvcRemoteServerApplyTask` (remote mutation) and [`LvcGuiMessages`](./LvcGuiMessages.md) (user feedback). The invariant it protects is handle ownership: `promptClearArea` acquires the handle *before* the confirmation dialog and guarantees that it is released when the dialog is cancelled or an exception is thrown, and transferred to the task when the user confirms.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcAreaWorkflow.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.Optional;
import net.minecraft.client.Minecraft;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcFriendlyErrors.Operation;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcRemoteServerApplyTask;
import me.arnavpmr.lvc.task.LvcSemanticClearTask;
import me.arnavpmr.lvc.task.LvcSemanticDiscardTask;
import me.arnavpmr.lvc.task.LvcTaskCallbacks;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
import me.arnavpmr.lvc.task.LvcTaskScheduling;
import me.arnavpmr.lvc.world.LvcWorldAccess;
import me.arnavpmr.lvc.world.LvcWorldBackend;
import me.arnavpmr.lvc.config.LvcConfigs;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
```

- Minecraft world access (`Minecraft`, `Level`)  -  resolving the client world before any handle is taken.
- Task layer (`LvcOperationHandle`, `LvcRemoteServerApplyTask`, `LvcSemanticClearTask`, `LvcSemanticDiscardTask`, `LvcTaskCallbacks`, `LvcTaskRegistry`, `LvcTaskScheduling`)  -  building, scheduling and releasing the actual mutation tasks.
- World layer (`LvcWorldBackend`, `LvcWorldAccess`)  -  deciding between the semantic and remote apply paths.
- Configuration and messaging (`LvcConfigs`, `GuiBase`, `MessageType`, `LvcDiagnostics`, `LvcFriendlyErrors.Operation`)  -  warning toggles, dialog opening, message types, debug logging and friendly error mapping.
- `java.util.Optional`  -  handling the optional operation handle returned by the coordinator.

---

## 3. Class Declaration

```java
final class LvcAreaWorkflow
{
```

Package-private and `final` with a private constructor: it is a static helper for the `me.arnavpmr.lvc.gui` package with no instance state and no extension point. Three of its methods are package-private (`promptClearArea`, `discardChanges`, `scheduleClear`) so sibling classes in the same package can call them; the rest are private.

---

## 4. Constructor

```java
private LvcAreaWorkflow()
```

Empty private constructor that makes the utility class non-instantiable.

---

## 5. `promptClearArea()`

```java
static void promptClearArea(GuiLvcProjectController controller)
```

Reads `Minecraft.getInstance().level` and returns early with `gitmatica.error.lvc_project.no_world` when it is `null`. It then acquires the `"LVC Clear Area"` handle with `LvcOperationCoordinator.acquire` and returns when the handle is empty (the coordinator has already reported the running operation). Inside a `try` it resolves `LvcWorldBackend.resolve(world)`: for a non-`DIRECT` backend it logs the backend id and repository and calls `openRemoteClearAreaConfirm` with the client world; for `DIRECT` it resolves the restore world via `LvcWorldAccess.resolveSemanticRestoreWorld` and calls `openClearAreaConfirm`. Any exception releases the handle through `LvcTaskRegistry.release` and reports `gitmatica.error.lvc_project.clear_area_failed` for `Operation.CLEAR_AREA`.

---

## 6. `discardChanges()`

```java
static void discardChanges(GuiLvcProjectController controller)
```

Validates in two steps: a missing client world produces `gitmatica.error.lvc_project.no_world`, and `LvcTaskRegistry.hasActiveOperation()` produces `gitmatica.error.lvc_project.operation_running` with the active operation name. It then resolves the backend inside a `try`: non-`DIRECT` opens the confirmation with a lambda that runs `scheduleRemoteDiscard(controller, world)`, `DIRECT` opens it with a lambda that runs `scheduleDiscard(controller, restoreWorld)` where `restoreWorld` was resolved before the dialog. Unlike Clear Area it does not acquire a handle before confirming; acquisition happens inside the callbacks. Exceptions are reported as `gitmatica.error.lvc_project.discard_failed` for `Operation.DISCARD_CHANGES`.

---

## 7. `scheduleRemoteClear()`

```java
private static void scheduleRemoteClear(GuiLvcProjectController controller, LvcOperationHandle handle, Level world)
```

Creates `LvcRemoteServerApplyTask.clear(handle, repositoryDirectory, world, callbacks)` and queues it with `LvcTaskScheduling.scheduleClient`, which always uses the client task scheduler. The success callback refreshes the tracking overlay through `controller.refreshTrackingOverlayAfterWorldMutation()`, shows `gitmatica.message.lvc_project.remote_clear_sent` with `LvcOperationCoordinator.regionCountText(result.regionCount())`, and then calls `showLossyRemoteWarning`. The failure callback passes `mayNeedRecovery = true` to `LvcGuiMessages.showTaskError`; the abort callback shows `gitmatica.message.lvc_project.task_aborted` with `"LVC Clear Area"`.

---

## 8. `scheduleClear()`

```java
static void scheduleClear(GuiLvcProjectController controller, LvcOperationHandle handle, Level restoreWorld)
```

Creates `LvcSemanticClearTask(handle, repositoryDirectory, restoreWorld, callbacks)` and queues it with `LvcTaskScheduling.scheduleForWorld`, so a server world uses the server task scheduler and a client world the client one. The success callback refreshes the tracking overlay and shows `gitmatica.message.lvc_project.clear_area_cleared` with two arguments, `result.clearedBlocks()` and the region-count text; failure and abort mirror the remote variant. Unlike the discard path it does not call `LvcOperationCoordinator.scheduleStarted`, so no `task_started` message is emitted.

---

## 9. `scheduleDiscard()` (Level)

```java
private static void scheduleDiscard(GuiLvcProjectController controller, Level restoreWorld)
```

Confirmation callback for `DIRECT` worlds. It acquires the `"LVC Discard Changes"` handle and returns silently when acquisition fails, because the coordinator already emitted the running-operation error. On success it delegates to the four-argument overload with `targetCommit = null`, which the discard task interprets as "restore the working tree to HEAD".

---

## 10. `scheduleDiscard()` (LvcOperationHandle)

```java
private static void scheduleDiscard(GuiLvcProjectController controller, LvcOperationHandle handle,
                                    Level restoreWorld, String targetCommit)
```

Builds `LvcSemanticDiscardTask(handle, repositoryDirectory, restoreWorld, targetCommit, callbacks)` and schedules it through `LvcOperationCoordinator.scheduleStarted(restoreWorld, task, "LVC Discard Changes")`, which both queues the task and shows the `task_started` info message. The success callback refreshes the tracking overlay first, then returns early with `gitmatica.error.lvc_project.no_changes_to_discard` when `result.discarded()` is `false`; otherwise it re-runs `controller.gui.initGui()` and reports `gitmatica.message.lvc_project.discarded_changes` with `LvcOperationCoordinator.regionCountText(result.restoredRegionCount())`, or `gitmatica.message.lvc_project.discarded_changes_no_regions` when the restored region count is zero.

---

## 11. `scheduleRemoteDiscard()`

```java
private static void scheduleRemoteDiscard(GuiLvcProjectController controller, Level world)
```

Confirmation callback for non-`DIRECT` worlds. It acquires the discard handle, then builds `LvcRemoteServerApplyTask.discard(handle, repositoryDirectory, world, null, callbacks)` and queues it with `LvcTaskScheduling.scheduleClient`. Success refreshes the tracking overlay, re-initialises the project GUI, shows `gitmatica.message.lvc_project.discarded_changes` with the result region count, and finishes with `showLossyRemoteWarning`. The abort callback reports `gitmatica.message.lvc_project.task_aborted` with `"LVC Discard Changes"`.

---

## 12. `openDiscardConfirm()`

```java
private static void openDiscardConfirm(GuiLvcProjectController controller, Runnable confirmed)
```

Reads `LvcConfigs.Generic.SHOW_DISCARD_CHANGES_WARNING`; when it is `false` the method logs a debug line and runs `confirmed` inline, so the operation starts without any screen change. Otherwise it opens a `GuiLvcWarningConfirmDialog` parented to `LvcOperationCoordinator.confirmParent(controller)` with title `gitmatica.gui.title.lvc_project.confirm_discard_changes`, message `gitmatica.gui.message.lvc_project.confirm_discard_changes`, operation name `"LVC Discard Changes"`, `confirmed` as the confirm action and an empty lambda as the cancel action (discard has not acquired a handle yet, so there is nothing to release).

---

## 13. `openClearAreaConfirm()`

```java
private static void openClearAreaConfirm(GuiLvcProjectController controller, LvcOperationHandle handle, Level restoreWorld)
```

Mirrors `openDiscardConfirm` for the clear-area warning toggle `LvcConfigs.Generic.SHOW_CLEAR_AREA_WARNING`, but it owns a handle that was acquired earlier. When the warning is disabled it logs and calls `scheduleClear(controller, handle, restoreWorld)`; otherwise it opens the warning dialog with the `confirm_clear_area` title/message keys, the confirm action `() -> scheduleClear(controller, handle, restoreWorld)` and the cancel action `() -> LvcTaskRegistry.release(handle)`.

---

## 14. `openRemoteClearAreaConfirm()`

```java
private static void openRemoteClearAreaConfirm(GuiLvcProjectController controller, LvcOperationHandle handle, Level world)
```

The remote-backend twin of `openClearAreaConfirm`: same `SHOW_CLEAR_AREA_WARNING` toggle, same `confirm_clear_area` keys, same release-on-cancel rule, but the confirmed action calls `scheduleRemoteClear(controller, handle, world)` with the original client world instead of a resolved restore world. The debug lines differ only in wording ("LVC remote Clear Area ..."), which keeps the two paths distinguishable in the log.

---

## 15. `showLossyRemoteWarning()`

```java
private static void showLossyRemoteWarning(LvcRemoteServerApplyTask.Result result)
```

Shows `gitmatica.message.lvc_project.lossy_command_apply` as a `WARNING` when `result.lossy()` is `true`; the flag comes from `LvcWorldBackend.lossy()` and signals that the remote apply could not preserve block entities or block state exactly. The method is a no-op otherwise, so callers can invoke it unconditionally after a successful remote apply.
