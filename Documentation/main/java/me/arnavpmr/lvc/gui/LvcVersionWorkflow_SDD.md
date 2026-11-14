# LvcVersionWorkflow — Software Detailed Design

> **API Documentation:** [LvcVersionWorkflow.md](./LvcVersionWorkflow.md)  
> **Source File:** [LvcVersionWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcVersionWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `commitStoredSelectionWithCurrentSelectionFallback()`](#5-commitstoredselectionwithcurrentselectionfallback)
- [6. `updateAreasFromCurrentSelection()`](#6-updateareasfromcurrentselection)
- [7. `handleCommitResult()`](#7-handlecommitresult)
- [8. `shortCommitId()`](#8-shortcommitid)


## Usage

The two package-private entry points are called from `GuiLvcProjectController.commitStoredSelectionWithCurrentSelectionFallback` and `GuiLvcProjectController.updateAreasFromCurrentSelection`, which are reached from the project manager's commit and "update areas" commands after the controller has already prompted about interrupted operations. Everything runs on the client thread: the methods validate the client player/world, acquire the operation lock, and schedule `LvcSemanticCommitTask` on the capture world. The task performs the capture, staging and commit asynchronously and delivers its callbacks back on the client thread, so all GUI refreshes here happen from callbacks rather than from the entry methods.

---

## 1. Overview

The class concentrates the shared shape of the two commit-like operations so the controller does not repeat the lock/detached-HEAD/task/callback sequence for each command. "Save Version" commits the project's stored regions as they are; "Update Areas" first rewrites the manifest's region list from the current Litematica selection and then commits that capture. Both end in the same `LvcSemanticCommitTask`, differing only in `Mode` and in the supplied region list, and both refuse to run when `LvcGitBranchOps.isDetachedHead` reports a detached HEAD, because the commit would not advance any branch.

Ownership rules: `LvcOperationCoordinator.acquire` either returns a handle or reports `operation_running` and returns empty, so the methods return without a second message; once acquired, the handle is released explicitly on every synchronous failure path (detached HEAD, exception while building or scheduling) and by `LvcTaskBase` on every callback path. The no-commit case is not an error: `LvcSemanticCommitTask` detects that a Save Version capture matches the committed content and returns a `null` commit, which the callbacks render as an informational `nothing_to_commit`.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcVersionWorkflow.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcVersionWorkflow.java
skinparam packageStyle rectangle

rectangle "LvcVersionWorkflow.java" <<FileLevel>> as file_LvcVersionWorkflow {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcVersionWorkflow {
    component "LvcVersionWorkflow.java::<b>LvcVersionWorkflow()</b>" <<FunctionLevel>> as m_1
    component "LvcVersionWorkflow.java::<b>commitStoredSelectionWithCurrentSelectionFallback()</b>" <<FunctionLevel>> as m_2
    component "LvcVersionWorkflow.java::<b>handleCommitResult()</b>" <<FunctionLevel>> as m_3
    component "LvcVersionWorkflow.java::<b>shortCommitId()</b>" <<FunctionLevel>> as m_4
    component "LvcVersionWorkflow.java::<b>updateAreasFromCurrentSelection()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "LvcPlayerIdentity()" as ext_7
cloud "LvcSemanticCommitTask()" as ext_8
cloud "acquire()" as ext_3
cloud "commit()" as ext_12
cloud "createRegionsFromSelection()" as ext_23
cloud "debug()" as ext_18
cloud "focusHistoryCommitAfterNextRefresh()" as ext_20
cloud "focusTrackingOverlay()" as ext_13
cloud "getInstance()" as ext_1
cloud "initGui()" as ext_21
cloud "isDetachedHead()" as ext_4
cloud "loadTrackingOverlay()" as ext_19
cloud "of()" as ext_9
cloud "readState()" as ext_22
cloud "refreshHistory()" as ext_15
cloud "refreshRepositoryState()" as ext_14
cloud "regionCount()" as ext_25
cloud "regionCountText()" as ext_24
cloud "release()" as ext_5
cloud "resolveSemanticCaptureWorld()" as ext_6
cloud "scheduleStarted()" as ext_11
cloud "show()" as ext_2
cloud "showTaskError()" as ext_10
cloud "syncBranchDropdownSelection()" as ext_16
cloud "updateTitle()" as ext_17

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_2 --> ext_9
m_2 --> m_3
m_2 --> ext_10
m_2 --> ext_11
m_3 --> ext_12
m_3 --> ext_13
m_3 --> ext_14
m_3 --> ext_15
m_3 --> ext_16
m_3 --> ext_17
m_3 --> ext_18
m_3 --> ext_2
m_3 --> ext_19
m_3 --> ext_20
m_3 --> ext_21
m_3 <--> m_4
m_5 --> ext_1
m_5 --> ext_2
m_5 --> ext_3
m_5 --> ext_4
m_5 --> ext_5
m_5 --> ext_6
m_5 --> ext_7
m_5 --> ext_22
m_5 --> ext_23
m_5 --> ext_8
m_5 --> ext_9
m_5 --> ext_12
m_5 --> ext_13
m_5 --> ext_21
m_5 --> ext_19
m_5 --> ext_24
m_5 --> ext_25
m_5 --> ext_10
m_5 --> ext_11
@enduml
```

PlantUML sources: [light theme](LvcVersionWorkflow_decomposition_light.puml) · [dark theme](LvcVersionWorkflow_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import me.arnavpmr.lvc.semantic.LvcSemanticProjectEditor;
import me.arnavpmr.lvc.project.LvcProjectSelectionStorage;
import java.util.List;
import java.util.Optional;
import net.minecraft.client.Minecraft;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.level.Level;
import org.eclipse.jgit.revwalk.RevCommit;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcFriendlyErrors.Operation;
import me.arnavpmr.lvc.LvcPlayerIdentity;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcSemanticCommitTask;
import me.arnavpmr.lvc.task.LvcTaskCallbacks;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
import me.arnavpmr.lvc.world.LvcWorldAccess;
import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.selection.AreaSelection;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.util.StringUtils;
```

- `LvcGitBranchOps`  -  `isDetachedHead` guard in both entry methods.
- `LvcSemanticProjectEditor`, `LvcProjectSelectionStorage`  -  read the current origin/regions and convert the live selection into manifest regions for Update Areas.
- `List`, `Optional`  -  the empty or rebuilt region list and the optional lock handle.
- `Minecraft`, `Player`, `Level`  -  client singleton, the player used for identity, and the world whose capture world is resolved.
- `RevCommit`  -  the JGit commit returned by the task result.
- `LvcDiagnostics`, `LvcFriendlyErrors.Operation`, `LvcPlayerIdentity`  -  debug lines, the `SAVE_VERSION`/`UPDATE_AREAS` error categories and the commit author.
- `LvcManifest`, `LvcTaskCallbacks`, `LvcOperationHandle`, `LvcSemanticCommitTask`, `LvcTaskRegistry`  -  region type, callback triple, lock handle, the commit task and its explicit release.
- `LvcWorldAccess`  -  `resolveSemanticCaptureWorld`, which prefers the integrated server level in singleplayer.
- `DataManager`, `AreaSelection`  -  the Litematica selection manager and selection passed to Update Areas.
- `MessageType`, `StringUtils`  -  message severities and the translated detail passed to `update_areas_failed`.

`GuiLvcProjectController`, `LvcOperationCoordinator` and `LvcGuiMessages` are in the same package.

---

## 3. Class Declaration

```java
final class LvcVersionWorkflow
{
```

Package-private final class with a private constructor. It is an implementation detail of the `me.arnavpmr.lvc.gui` package: the controller is the only caller, and nothing outside the package can obtain an instance or subclass it.

---

## 4. Constructor

```java
private LvcVersionWorkflow()
```

Empty private constructor; the class has no instance fields and all methods are static.

---

## 5. `commitStoredSelectionWithCurrentSelectionFallback()`

```java
static void commitStoredSelectionWithCurrentSelectionFallback(GuiLvcProjectController controller, String message)
```

Reads `Minecraft.getInstance()` once and validates `player` and `level`, reporting `no_player` / `no_world` and returning. It then calls `LvcOperationCoordinator.acquire(controller, "LVC Save Version")`: that helper reports `operation_running` with the active operation name when the registry is busy and otherwise focuses the tracking overlay, and this method simply returns on an empty result. Inside the `try`, the detached-HEAD check releases the handle and reports `detached_head_save_version` before any capture work begins. The task is constructed with `Mode.SAVE_VERSION`, `List.of()` as the region list and the caller's `message`; a `null` message fails in the task's `Objects.requireNonNull` and is caught by the surrounding `catch (Exception)`, which releases the handle and reports `commit_failed`. `LvcOperationCoordinator.scheduleStarted` submits the task with `LvcTaskScheduling.scheduleForWorld` and shows `task_started`. The success callback is `handleCommitResult`, failure is `showTaskError(Operation.SAVE_VERSION, ...)`, and abort is `task_aborted`.

---

## 6. `updateAreasFromCurrentSelection()`

```java
static void updateAreasFromCurrentSelection(GuiLvcProjectController controller)
```

Validates player, world and `DataManager.getSelectionManager().getCurrentSelection()`; a `null` selection is reported as `update_areas_failed` with `StringUtils.translate("gitmatica.error.lvc_project.no_selection")` as the detail argument, so the user sees both the operation and the reason. After acquiring `LVC Update Areas`, it rejects a detached HEAD with the translated `detached_head_commit` detail and then reads the current project with `LvcSemanticProjectEditor.readState`, which supplies the placement origin and the existing regions. `LvcProjectSelectionStorage.createRegionsFromSelection` rebuilds the region list, reusing existing ids where names or bounds match, and the task runs in `Mode.UPDATE_AREAS` with the fixed message `"update areas"`. The success callback checks `result.commit()`: on `null` it refocuses the overlay, calls `controller.gui.initGui()` and shows `nothing_to_commit` without touching repository state or history; otherwise it reloads the tracking overlay, reinitializes the screen and shows `update_areas_updated` with `LvcOperationCoordinator.regionCountText(result.regionCount())`, followed by the `lossy_command_commit` warning when `result.lossyCapture()` is true. Failure and abort are reported like the Save Version path but under `Operation.UPDATE_AREAS`.

---

## 7. `handleCommitResult()`

```java
private static void handleCommitResult(GuiLvcProjectController controller, LvcSemanticCommitTask.Result result)
```

Save Version's success callback. For a `null` commit it treats the operation as an unchanged-content no-op: `controller.focusTrackingOverlay()`, `controller.refreshRepositoryState()`, `controller.gui.refreshHistory()`, `controller.gui.syncBranchDropdownSelection()`, `controller.gui.updateTitle()`, then `nothing_to_commit`. For a real commit it calls `controller.loadTrackingOverlay()` (asynchronous overlay rebuild), records `controller.gui.focusHistoryCommitAfterNextRefresh(commit.getName())` so the new row is selected when history reloads, rebuilds the screen with `controller.gui.initGui()`, and shows `committed` with `shortCommitId(commit)`. In both branches `LvcDiagnostics.debug` records the outcome, and `result.lossyCapture()` adds the shared `lossy_command_commit` warning after the success message.

---

## 8. `shortCommitId()`

```java
private static String shortCommitId(RevCommit commit)
```

Returns `commitId.substring(0, Math.min(8, commitId.length()))` where `commitId` is `commit.getName()`. The `Math.min` guard keeps the substring safe for the (currently impossible) short SHA-1 case. This abbreviation is display-only; the full id is what `focusHistoryCommitAfterNextRefresh` receives.
