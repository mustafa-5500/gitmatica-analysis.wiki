# LvcOperationCoordinator — Software Detailed Design

> **API Documentation:** [LvcOperationCoordinator.md](./LvcOperationCoordinator.md)  
> **Source File:** [LvcOperationCoordinator.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcOperationCoordinator.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `acquire()`](#6-acquire)
- [7. `scheduleStarted()`](#7-schedulestarted)
- [8. `regionCountText()`](#8-regioncounttext)
- [9. `confirmParent()`](#9-confirmparent)
- [10. `showUnsavedChangesNotice()`](#10-showunsavedchangesnotice)
- [11. `screenName()`](#11-screenname)
- [12. `ConfirmListener`](#12-confirmlistener)
- [13. `onActionConfirmed()`](#13-onactionconfirmed)
- [14. `onActionCancelled()`](#14-onactioncancelled)


## Usage

Every GUI workflow in `me.arnavpmr.lvc.gui` funnels its operation start, scheduler hand-off, region-count wording, dialog parenting and unsaved-changes notice through this class. The calls happen on the client thread while the project screen is open: a button or confirm listener runs a workflow method, which calls `acquire` before doing anything that mutates the world, then `scheduleStarted` once the task object exists. Nothing here is retained after the call; the only state it touches is the process-wide lease inside `LvcTaskRegistry` and the currently open screen.

---

## 1. Overview

`LvcOperationCoordinator` exists so that six workflow classes do not each re-implement the same four concerns: operation admission, task scheduling plus its user message, human-readable region counts, and dialog parent selection. Admission is delegated to `LvcTaskRegistry.tryAcquire`, which is the single source of truth for "is an LVC operation already running"; this class only translates an empty result into the `gitmatica.error.lvc_project.operation_running` message and, on success, focuses the tracking overlay so the overlay is visible while the operation runs.

The class is a pure static helper: a `final` class with only a private constructor, three layout constants and no mutable state. Its one nested type adapts a `Runnable` to malilib's `IConfirmationListener`, matching the listeners declared in `GuiLvcProjectCommandListeners`.

Nested types:

- `ConfirmListener`  -  package-private record `(Runnable confirmed) implements IConfirmationListener`; runs the runnable when the user confirms and returns `true` from both callbacks so the dialog always closes. It has no call site in the current source.

---

## Decomposition Diagram

Function-level call decomposition for `LvcOperationCoordinator.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.nio.file.Path;
import java.util.Optional;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
import me.arnavpmr.lvc.task.LvcTaskScheduling;
import fi.dy.masa.litematica.scheduler.ITask;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.interfaces.IConfirmationListener;
import fi.dy.masa.malilib.util.GuiUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- LVC task layer (`LvcOperationHandle`, `LvcTaskRegistry`, `LvcTaskScheduling`)  -  lease acquisition, the active-operation name and the Litematica scheduler dispatch.
- Minecraft (`Screen`, `Level`)  -  the dialog parent type and the world that selects the scheduler instance.
- `LvcDiagnostics`  -  the debug lines emitted on acquisition and on the unsaved-changes block.
- malilib (`GuiBase`, `MessageType`, `IConfirmationListener`, `GuiUtils`, `StringUtils`)  -  opening the notice dialog, message levels, the callback contract, the current screen and translation.
- `Path`, `Optional`  -  the repository path read from the controller and the handle result.

---

## 3. Class Declaration

```java
final class LvcOperationCoordinator
{
```

Package-private and `final`, with a private constructor: a static utility that is not an extension point and is invisible outside `me.arnavpmr.lvc.gui`. Being in the same package is what lets it read `controller.gui` (the package-private `GuiLvcProjectManager` field) without an accessor.

---

## 4. Instance Fields

```java
private static final int UNSAVED_CHANGES_TEXT_COLOR;
private static final int UNSAVED_CHANGES_DIALOG_WIDTH;
private static final int UNSAVED_CHANGES_DIALOG_PADDING;
```

| Field | Type | Description |
|-------|------|-------------|
| `UNSAVED_CHANGES_TEXT_COLOR` | `int` | `0xFFB0B0B0`, the opaque light grey passed as the notice's text colour so the message reads as secondary text. |
| `UNSAVED_CHANGES_DIALOG_WIDTH` | `int` | `250`, the requested notice width; `GuiLvcNoticeDialog` clamps it to at least 180 and wraps the translated message to the remaining width. |
| `UNSAVED_CHANGES_DIALOG_PADDING` | `int` | `8`, the requested notice padding; the dialog clamps it to at least 4. |

---

## 5. Constructor

```java
private LvcOperationCoordinator()
```

Empty private constructor whose only purpose is to prevent instantiation of the static helper. It assigns nothing and has no side effects; all state used by the class is either constant or owned by `LvcTaskRegistry`.

---

## 6. `acquire()`

```java
static Optional<LvcOperationHandle> acquire(GuiLvcProjectController controller, String name)
```

Reads `controller.gui.repositoryDirectory` and passes it with `name` to `LvcTaskRegistry.tryAcquire`, which null-checks both arguments and refuses the lease while a world unload is in progress, a foreground operation is active or a background operation is registered. An empty result is turned into `LvcGuiMessages.show(MessageType.ERROR, "gitmatica.error.lvc_project.operation_running", LvcTaskRegistry.activeOperationName())`; the name is displayed with the `"LVC "` prefix stripped. A successful result triggers `controller.focusTrackingOverlay()`  -  which delegates to `LvcTrackingOverlayService.focusTrackingOverlay(repositoryDirectory)`  -  and a `LvcDiagnostics.debug` line containing the name and repository. The method does not register abort cleanup (`LvcTaskRegistry.setAbortCleanup` is a separate call made by the task itself) and returns the same optional it received, so callers must test `isEmpty()` and stop when empty.

---

## 7. `scheduleStarted()`

```java
static void scheduleStarted(Level world, ITask task, String taskName)
```

Delegates to `LvcTaskScheduling.scheduleForWorld(world, task)`, which picks `TaskScheduler.getInstanceServer()` for a `ServerLevel` and `TaskScheduler.getInstanceClient()` otherwise, then calls `scheduleTask(task, 1)` so the task starts on the next scheduler tick. Immediately afterwards it posts `gitmatica.message.lvc_project.task_started` at `INFO` level with `taskName`. Because the message is posted after the enqueue, the scheduler may already have run the first step; the call itself does not wait for or inspect the task.

---

## 8. `regionCountText()`

```java
static String regionCountText(int regionCount)
```

Chooses the singular key `gitmatica.gui.label.lvc_project.region_count_one` only for exactly `1` and the plural key `gitmatica.gui.label.lvc_project.region_count_many` for every other value, then returns `StringUtils.translate(key, regionCount)`. The result is embedded as a format argument of confirmation and success messages  -  for example the update-areas confirmation and the clear-area result  -  so this method never displays anything itself.

---

## 9. `confirmParent()`

```java
static Screen confirmParent(GuiLvcProjectController controller)
```

Reads `GuiUtils.getCurrentScreen()` and returns `controller.gui` when the current screen is that exact object; otherwise it returns the current screen unchanged, which can be `null`. Identity comparison (`==`) is deliberate: a different `GuiLvcProjectManager` instance would be returned as-is rather than replaced. The decision, both class simple names and the `currentScreen == controller.gui` flag are logged through `LvcDiagnostics.debug` (using `screenName`). Callers pass the result to dialog constructors that accept a nullable parent; `GuiLvcPanelDialog` skips rendering the background parent when it is null.

---

## 10. `showUnsavedChangesNotice()`

```java
static void showUnsavedChangesNotice(GuiLvcProjectController controller, String operationName)
```

Records a debug line naming the blocked operation and the repository, then opens a `GuiLvcNoticeDialog` with `GuiBase.openGui`: parent `confirmParent(controller)`, `UNSAVED_CHANGES_DIALOG_WIDTH`, `UNSAVED_CHANGES_DIALOG_PADDING`, title key `gitmatica.gui.title.lvc_project.unsaved_changes`, message key `gitmatica.gui.message.lvc_project.unsaved_changes` and `UNSAVED_CHANGES_TEXT_COLOR`. The dialog translates the message when it is constructed and offers only an OK button, so the user is told why checkout or merge stopped without any option to save from that dialog. Both checkout and merge workflows call it from their unsaved-changes guards.

---

## 11. `screenName()`

```java
private static String screenName(Screen screen)
```

Returns the literal `"<none>"` when `screen` is null and `screen.getClass().getSimpleName()` otherwise. It exists so the `confirmParent` debug line can print a screen without a null branch at the call site; it has no other caller.

---

## 12. `ConfirmListener`

```java
record ConfirmListener(Runnable confirmed) implements IConfirmationListener
```

Package-private record that adapts a `Runnable` to malilib's confirmation callback pair. The canonical constructor is implicit: it stores `confirmed` without a null check, so passing `null` is only detected when `onActionConfirmed` tries to run it. The record is the coordinator's only nested type and has no construction site in the current source  -  `GuiLvcProjectCommandListeners` still declares its own `UpdateAreasConfirmListener` and `ResetAndCheckoutCommitConfirmListener`  -  so it is a reusable convenience rather than part of an active flow.

---

## 13. `onActionConfirmed()`

```java
public boolean onActionConfirmed()
```

Invokes `this.confirmed.run()` and returns `true`. The action therefore executes inside malilib's confirmation callback on the client thread, and any exception it throws escapes this method instead of being logged or converted into a message. The `true` return tells the dialog the action completed so it can close.

---

## 14. `onActionCancelled()`

```java
public boolean onActionCancelled()
```

Returns `true` without invoking the stored runnable and without touching any state. Cancellation therefore closes the dialog and leaves the pending action unexecuted; the runnable stays referenced by the record but is never called.
