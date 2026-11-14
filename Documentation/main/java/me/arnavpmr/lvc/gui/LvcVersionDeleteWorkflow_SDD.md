# LvcVersionDeleteWorkflow — Software Detailed Design

> **API Documentation:** [LvcVersionDeleteWorkflow.md](./LvcVersionDeleteWorkflow.md)  
> **Source File:** [LvcVersionDeleteWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcVersionDeleteWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `prompt()`](#6-prompt)
- [7. `promptLatest()`](#7-promptlatest)
- [8. `keepChanges()`](#8-keepchanges)
- [9. `deleteChanges()`](#9-deletechanges)
- [10. `scheduleRemoteDelete()`](#10-scheduleremotedelete)
- [11. `isLatestDeletableCommit()`](#11-islatestdeletablecommit)
- [12. `refreshAfterDelete()`](#12-refreshafterdelete)
- [13. `showLossyRemoteApplyWarning()`](#13-showlossyremoteapplywarning)


## Usage

`LvcVersionDeleteWorkflow` is the GUI-side orchestrator of the "delete latest version" action, reached from [`GuiLvcProjectController`](./GuiLvcProjectController.md) through `promptDeleteLatestVersion(LvcCommitInfo)` and `promptDeleteLatestVersion()`. It runs on the client thread: it opens `GuiLvcDeleteVersionDialog`, performs the synchronous Git reset for the keep-changes path, and schedules either `LvcSemanticCheckoutTask.Apply` or `LvcRemoteServerApplyTask.deleteVersion` for the world-restoring path. The workflow owns no state beyond one constant, so a screen rebuild never loses anything; the only long-lived objects it creates are the prepared checkout and the scheduled task, and both are handed off or cleaned up on failure.

---

## 1. Overview

Deleting a version has two very different meanings to the user, so the workflow exposes one dialog with two actions. *Keep changes* only rewrites Git: `LvcGitUndoOps.undoLatestCommitKeepChanges` performs a mixed reset to the parent commit and leaves the working tree alone. *Delete changes* also rewinds the world: a `DIRECT` world goes through `LvcSemanticCheckoutTask.prepareLatestCommitDelete` plus an `Apply` task configured to reset the branch to the parent commit, while a command/Servux world goes through `LvcRemoteServerApplyTask.deleteVersion`.

Key collaborators: `LvcGitHistoryOps` (history refresh), `LvcGitUndoOps` and its `LvcLatestCommitUndoResult` / `LvcLatestCommitUndoTarget` records (Git reset targets), `LvcSemanticCheckoutTask` (prepared checkout and apply task), `LvcOperationCoordinator` (handle acquisition, confirm parent, region-count text, `scheduleStarted`), `LvcTaskRegistry` (active-operation gate and handle release) and [`LvcGuiMessages`](./LvcGuiMessages.md) (feedback). The invariants are: only the tip of an attached branch with a parent commit may be deleted; exactly one operation handle exists at a time; and a prepared checkout is either transferred to a task or closed before the handle is released.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcVersionDeleteWorkflow.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcVersionDeleteWorkflow.java
skinparam packageStyle rectangle

rectangle "LvcVersionDeleteWorkflow.java" <<FileLevel>> as file_LvcVersionDeleteWorkflow {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcVersionDeleteWorkflow {
    component "LvcVersionDeleteWorkflow.java::<b>LvcVersionDeleteWorkflow()</b>" <<FunctionLevel>> as m_1
    component "LvcVersionDeleteWorkflow.java::<b>deleteChanges()</b>" <<FunctionLevel>> as m_2
    component "LvcVersionDeleteWorkflow.java::<b>isLatestDeletableCommit()</b>" <<FunctionLevel>> as m_3
    component "LvcVersionDeleteWorkflow.java::<b>keepChanges()</b>" <<FunctionLevel>> as m_4
    component "LvcVersionDeleteWorkflow.java::<b>prompt()</b>" <<FunctionLevel>> as m_5
    component "LvcVersionDeleteWorkflow.java::<b>promptLatest()</b>" <<FunctionLevel>> as m_6
    component "LvcVersionDeleteWorkflow.java::<b>refreshAfterDelete()</b>" <<FunctionLevel>> as m_7
    component "LvcVersionDeleteWorkflow.java::<b>scheduleRemoteDelete()</b>" <<FunctionLevel>> as m_8
    component "LvcVersionDeleteWorkflow.java::<b>showLossyRemoteApplyWarning()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "Apply()" as ext_11
cloud "acquire()" as ext_3
cloud "activeOperationName()" as ext_22
cloud "blurBranchOverlayInputs()" as ext_26
cloud "close()" as ext_19
cloud "confirmParent()" as ext_27
cloud "currentBranchName()" as ext_9
cloud "currentCommitId()" as ext_12
cloud "debug()" as ext_4
cloud "deleteVersion()" as ext_36
cloud "focusTrackingOverlay()" as ext_34
cloud "getInstance()" as ext_1
cloud "hasActiveOperation()" as ext_21
cloud "id()" as ext_5
cloud "latestCommitUndoTarget()" as ext_35
cloud "listCommits()" as ext_28
cloud "loadTrackingOverlay()" as ext_33
cloud "lossy()" as ext_37
cloud "of()" as ext_13
cloud "prepareLatestCommitDelete()" as ext_8
cloud "promptPendingInterruptedOperationIfNeeded()" as ext_25
cloud "refreshHistory()" as ext_30
cloud "refreshRepositoryState()" as ext_29
cloud "regionCount()" as ext_16
cloud "regionCountText()" as ext_15
cloud "release()" as ext_20
cloud "removeTrackingOverlay()" as ext_10
cloud "resolve()" as ext_6
cloud "resolveSemanticRestoreWorld()" as ext_7
cloud "scheduleStarted()" as ext_18
cloud "shortCommitId()" as ext_24
cloud "shortId()" as ext_14
cloud "show()" as ext_2
cloud "showTaskError()" as ext_17
cloud "syncBranchDropdownSelection()" as ext_31
cloud "undoLatestCommitKeepChanges()" as ext_23
cloud "updateTitle()" as ext_32

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_2 --> m_8
m_2 --> ext_7
m_2 --> ext_8
m_2 --> ext_9
m_2 --> ext_10
m_2 --> ext_11
m_2 --> ext_12
m_2 --> ext_13
m_2 --> m_7
m_2 --> ext_14
m_2 --> ext_15
m_2 --> ext_16
m_2 --> ext_17
m_2 --> ext_18
m_2 --> ext_19
m_2 --> ext_20
m_3 --> ext_5
m_4 --> ext_21
m_4 --> ext_2
m_4 --> ext_22
m_4 --> ext_4
m_4 --> ext_5
m_4 --> ext_23
m_4 --> m_7
m_4 --> ext_24
m_4 --> ext_17
m_5 --> ext_25
m_5 --> ext_21
m_5 --> ext_2
m_5 --> ext_22
m_5 <--> m_3
m_5 --> ext_4
m_5 --> ext_5
m_5 --> ext_26
m_5 --> ext_27
m_5 --> m_4
m_5 --> m_2
m_6 --> ext_28
m_6 --> ext_2
m_6 --> m_5
m_6 --> ext_17
m_7 --> ext_29
m_7 --> ext_30
m_7 --> ext_31
m_7 --> ext_32
m_7 --> ext_1
m_7 --> ext_33
m_7 --> ext_34
m_8 --> ext_35
m_8 --> ext_10
m_8 --> ext_36
m_8 --> ext_13
m_8 --> m_7
m_8 --> ext_2
m_8 --> ext_14
m_8 --> ext_15
m_8 --> ext_16
m_8 --> m_9
m_8 --> ext_17
m_8 --> ext_18
m_8 --> ext_4
m_9 --> ext_37
m_9 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcVersionDeleteWorkflow_decomposition_light.puml) · [dark theme](LvcVersionDeleteWorkflow_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.Optional;
import net.minecraft.client.Minecraft;
import net.minecraft.world.level.Level;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcFriendlyErrors.Operation;
import me.arnavpmr.lvc.git.LvcCommitInfo;
import me.arnavpmr.lvc.git.LvcGitHistoryOps;
import me.arnavpmr.lvc.git.LvcGitUndoOps;
import me.arnavpmr.lvc.git.LvcLatestCommitUndoResult;
import me.arnavpmr.lvc.git.LvcLatestCommitUndoTarget;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcOperationJournal;
import me.arnavpmr.lvc.task.LvcRemoteServerApplyTask;
import me.arnavpmr.lvc.task.LvcSemanticCheckoutTask;
import me.arnavpmr.lvc.task.LvcTaskCallbacks;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
import me.arnavpmr.lvc.world.LvcWorldAccess;
import me.arnavpmr.lvc.world.LvcWorldBackend;
```

- Git layer (`LvcCommitInfo`, `LvcGitHistoryOps`, `LvcGitUndoOps`, `LvcLatestCommitUndoResult`, `LvcLatestCommitUndoTarget`)  -  reading history and resetting the branch to the parent commit.
- Task layer (`LvcOperationHandle`, `LvcOperationJournal`, `LvcRemoteServerApplyTask`, `LvcSemanticCheckoutTask`, `LvcTaskCallbacks`, `LvcTaskRegistry`)  -  handle acquisition/release, journal operation tagging and the two apply task variants.
- World layer (`LvcWorldAccess`, `LvcWorldBackend`)  -  backend detection and semantic restore-world resolution.
- Minecraft/malilib GUI (`Minecraft`, `Level`, `GuiBase`, `MessageType`) and `LvcDiagnostics` / `LvcFriendlyErrors.Operation`  -  screen opening, world presence checks, message types, debug logging and friendly error mapping.
- `java.util.Optional`  -  handling the optional operation handle.

---

## 3. Class Declaration

```java
final class LvcVersionDeleteWorkflow
{
```

Package-private and `final` with a single private static constant: a static workflow helper for the `me.arnavpmr.lvc.gui` package with no instance state and no extension point.

---

## 4. Instance Fields

```java
private static final String OPERATION_NAME;
```

| Field | Type | Description |
|-------|------|-------------|
| `OPERATION_NAME` | `String` | `"LVC Delete Version"`; the task display name, the registry slot name passed to `LvcOperationCoordinator.acquire`, the `LvcOperationJournal.Operation.DELETE_VERSION` task name and the argument of the `gitmatica.message.lvc_project.task_aborted` message. Never mutated. |

---

## 5. Constructor

```java
private LvcVersionDeleteWorkflow()
```

Empty private constructor that makes the static utility class non-instantiable.

---

## 6. `prompt()`

```java
static void prompt(GuiLvcProjectController controller, LvcCommitInfo commit)
```

Performs the three global gates in order and returns without opening anything if one fails: `controller.promptPendingInterruptedOperationIfNeeded()` (a pending interrupted operation takes priority and already opened its own dialog), `LvcTaskRegistry.hasActiveOperation()` (error `gitmatica.error.lvc_project.operation_running` with the active name), and `isLatestDeletableCommit(controller, commit)` (error `gitmatica.error.lvc_project.delete_version_not_latest`). It then logs the repository directory and commit id, calls `controller.gui.blurBranchOverlayInputs()` so the branch overlay does not keep keyboard focus behind the dialog, and opens `GuiLvcDeleteVersionDialog` parented to `LvcOperationCoordinator.confirmParent(controller)` with three runnables: `keepChanges`, `deleteChanges` and a cancel callback that only writes a debug line.

---

## 7. `promptLatest()`

```java
static void promptLatest(GuiLvcProjectController controller)
```

Refreshes `controller.gui.history` from `LvcGitHistoryOps.listCommits`, so the dialog always operates on the current tip rather than a stale list. An empty history produces `gitmatica.error.lvc_project.delete_version_not_latest` (the same key used when a commit is not deletable); otherwise it delegates to `prompt` with index `0`. Read failures are caught and reported as `gitmatica.error.lvc_project.delete_version_failed` for `Operation.DELETE_VERSION`.

---

## 8. `keepChanges()`

```java
private static void keepChanges(GuiLvcProjectController controller, LvcCommitInfo commit)
```

Runs synchronously on the client thread. It first re-checks `LvcTaskRegistry.hasActiveOperation()` because the dialog could have been open while another operation started. It then calls `LvcGitUndoOps.undoLatestCommitKeepChanges(controller.gui.repositoryDirectory)`, which performs a JGit `MIXED` reset to the parent commit and calls `LvcGitBranchMetadata.rememberCurrentBranch`; on success it calls `refreshAfterDelete` and shows `gitmatica.message.lvc_project.deleted_version_keep_changes` with `result.shortCommitId()`. Exceptions are reported through `LvcGuiMessages.showTaskError(Operation.DELETE_VERSION, "gitmatica.error.lvc_project.delete_version_failed", e)`.

---

## 9. `deleteChanges()`

```java
private static void deleteChanges(GuiLvcProjectController controller, LvcCommitInfo commit)
```

The complex branch. It requires `Minecraft.getInstance().level` (`gitmatica.error.lvc_project.no_world`), acquires the `OPERATION_NAME` handle, and keeps a `prepared` local variable initially `null` for cleanup. It resolves the backend: a non-`DIRECT` backend calls `scheduleRemoteDelete` and returns. For `DIRECT` it resolves `LvcWorldAccess.resolveSemanticRestoreWorld`, prepares the checkout with `LvcSemanticCheckoutTask.prepareLatestCommitDelete`, and throws `IllegalStateException("LVC repository is not on a local branch")` when `prepared.currentBranchName()` is null or blank. It then removes the tracking overlay, builds `LvcSemanticCheckoutTask.Apply` with `targetBranch`, `prepared.currentCommitId()` as the previous-head override, `targetBranch` as the previous-branch override, `resetTargetBranchToCommit = true`, `LvcOperationJournal.Operation.DELETE_VERSION` and `OPERATION_NAME`, nulls `prepared` so the task owns it, and schedules it with `LvcOperationCoordinator.scheduleStarted`. In the `catch` block it closes the still-owned `prepared` checkout, releases the handle and reports `gitmatica.error.lvc_project.delete_version_failed` without the recovery flag.

---

## 10. `scheduleRemoteDelete()`

```java
private static void scheduleRemoteDelete(GuiLvcProjectController controller, LvcOperationHandle handle,
                                         Level restoreWorld, LvcCommitInfo commit) throws Exception
```

Reads `LvcGitUndoOps.latestCommitUndoTarget(repositoryDirectory)` to learn the current branch and parent commit, validating the branch name with the same `IllegalStateException` used by the local path. It removes the tracking overlay and schedules `LvcRemoteServerApplyTask.deleteVersion(handle, repositoryDirectory, restoreWorld, target.parentCommitId(), targetBranch, callbacks)` through `LvcOperationCoordinator.scheduleStarted`, then logs branch, commit and parent ids. The success callback calls `refreshAfterDelete`, shows `gitmatica.message.lvc_project.deleted_version_delete_changes` with `commit.shortId()` and the region-count text, and finally `showLossyRemoteApplyWarning`. The declared `throws Exception` matters: the method is called inline from `deleteChanges`, so a throw reaches that method's cleanup block before any task was scheduled.

---

## 11. `isLatestDeletableCommit()`

```java
private static boolean isLatestDeletableCommit(GuiLvcProjectController controller, LvcCommitInfo commit)
```

A single boolean expression combining five conditions: `commit != null`, `!controller.gui.detachedHead`, `controller.gui.history.size() > 1`, and `!controller.gui.history.isEmpty()` before indexing, and finally `controller.gui.history.get(0).id().equals(commit.id())`. The non-empty and size checks avoid an index error while still rejecting a one-commit repository, and the id comparison is what makes "delete version" mean "delete the tip" rather than "delete any selected commit".

---

## 12. `refreshAfterDelete()`

```java
private static void refreshAfterDelete(GuiLvcProjectController controller)
```

Re-synchronises the screen with the new Git state in a fixed order: `controller.refreshRepositoryState()` (branch names, detached flag, remote url, title), `controller.gui.refreshHistory()`, `controller.gui.syncBranchDropdownSelection()` and `controller.gui.updateTitle()`. It then reloads the tracking overlay when `Minecraft.getInstance().level` is non-null; in the main menu (no level) it only calls `controller.focusTrackingOverlay()`, because scheduling an overlay task requires a client world.

---

## 13. `showLossyRemoteApplyWarning()`

```java
private static void showLossyRemoteApplyWarning(LvcRemoteServerApplyTask.Result result)
```

Appends the `gitmatica.message.lvc_project.lossy_command_apply` warning when the remote apply reported `result.lossy()`, which mirrors `LvcWorldBackend.lossy()` for the backend that performed the restore. The method is safe to call unconditionally after a successful remote apply and does nothing for an exact backend.
