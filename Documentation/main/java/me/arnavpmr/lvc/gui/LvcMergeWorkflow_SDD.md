# LvcMergeWorkflow — Software Detailed Design

> **API Documentation:** [LvcMergeWorkflow.md](./LvcMergeWorkflow.md)  
> **Source File:** [LvcMergeWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcMergeWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `mergeBranch()`](#5-mergebranch)
- [6. `handleMergePreflight()`](#6-handlemergepreflight)
- [7. `openMergeConflictDialog()`](#7-openmergeconflictdialog)
- [8. `resolveMergeConflict()`](#8-resolvemergeconflict)
- [9. `scheduleMergeRestore()`](#9-schedulemergerestore)
- [10. `scheduleRemoteMergeRestore()`](#10-scheduleremotemergerestore)
- [11. `validateRemoteMergeApplyReady()`](#11-validateremotemergeapplyready)
- [12. `showLossyRemoteWarning()`](#12-showlossyremotewarning)


## Usage

`LvcMergeWorkflow` is the controller-side orchestration for merging a local branch into the checked-out branch of an open LVC project. It is invoked from `GuiLvcProjectController.mergeBranch`, which the branch-merge dialog calls after the user picks a source branch, and from `LvcProjectRecoveryWorkflow.restartInterruptedMergeGitIfNeeded` when a merge was interrupted before `LvcBranchMergeOps` finished its git phase. The workflow runs entirely on the client thread: it reads `Minecraft.getInstance()` for the player and world, opens the conflict dialog directly, and schedules Litematica tick tasks through `LvcTaskScheduling`; the synchronous JGit merge itself also executes on the client thread inside the scan task's success callback. Its lifecycle spans one operation handle held from the preflight scan until the restore task finishes or fails.

---

## 1. Overview

The workflow implements a three-stage merge: a semantic scan that proves the world and repository are clean, a JGit merge that updates refs and writes the merge journal, and a world restore that applies the merged commit back to the blocks. Each stage exists to prevent a specific failure: the scan catches unloaded tracked chunks and unsaved block changes before refs move; `validateRemoteMergeApplyReady` catches an unavailable Servux/command backend before a merge commit is created; and the restore task runs as a chunked tick task so a large world is not written in one frame. The merge itself is delegated to `LvcBranchMergeOps`, which also writes the `merge_git` and `restore` journal phases so `LvcProjectRecoveryWorkflow` can finish or roll back a crash.

The class owns one invariant absolutely: the single `LvcOperationHandle` acquired at entry must be released exactly once. The preflight scan is scheduled with `releaseLockOnSuccess = false` precisely so the handle survives into the restore task; every terminal path (up-to-date, dirty, unloaded chunks, conflict cancellation, any exception) calls `LvcTaskRegistry.release`, and the restore tasks take ownership of the handle. A missed release would wedge `LvcTaskRegistry` and block every later Gitmatica operation, so new branches must be added with that rule in mind.

Backend selection is the second structural split: a `DIRECT` restore world (integrated server or `ServerLevel`) is written by `LvcSemanticDiscardTask` with the merge commit, while `SERVUX`/`COMMANDS` worlds are written by `LvcRemoteServerApplyTask.merge`. The preflight validates the remote backend for non-`DIRECT` worlds, so the merge never commits work a remote transport cannot consume.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcMergeWorkflow.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcMergeWorkflow.java
skinparam packageStyle rectangle

rectangle "LvcMergeWorkflow.java" <<FileLevel>> as file_LvcMergeWorkflow {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcMergeWorkflow {
    component "LvcMergeWorkflow.java::<b>LvcMergeWorkflow()</b>" <<FunctionLevel>> as m_1
    component "LvcMergeWorkflow.java::<b>handleMergePreflight()</b>" <<FunctionLevel>> as m_2
    component "LvcMergeWorkflow.java::<b>mergeBranch()</b>" <<FunctionLevel>> as m_3
    component "LvcMergeWorkflow.java::<b>openMergeConflictDialog()</b>" <<FunctionLevel>> as m_4
    component "LvcMergeWorkflow.java::<b>resolveMergeConflict()</b>" <<FunctionLevel>> as m_5
    component "LvcMergeWorkflow.java::<b>scheduleMergeRestore()</b>" <<FunctionLevel>> as m_6
    component "LvcMergeWorkflow.java::<b>scheduleRemoteMergeRestore()</b>" <<FunctionLevel>> as m_7
    component "LvcMergeWorkflow.java::<b>showLossyRemoteWarning()</b>" <<FunctionLevel>> as m_8
    component "LvcMergeWorkflow.java::<b>validateRemoteMergeApplyReady()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "LvcPlayerIdentity()" as ext_8
cloud "LvcSemanticDiscardTask()" as ext_27
cloud "LvcSemanticScanTask()" as ext_22
cloud "acquire()" as ext_18
cloud "activeOperationName()" as ext_16
cloud "changedChunks()" as ext_6
cloud "clean()" as ext_4
cloud "confirmParent()" as ext_25
cloud "debug()" as ext_5
cloud "focusHistoryCommitAfterNextRefresh()" as ext_29
cloud "focusTrackingOverlay()" as ext_9
cloud "getInstance()" as ext_17
cloud "hasActiveOperation()" as ext_15
cloud "hasUncommittedChanges()" as ext_3
cloud "initGui()" as ext_12
cloud "loadTrackingOverlay()" as ext_28
cloud "lossy()" as ext_35
cloud "merge()" as ext_32
cloud "of()" as ext_23
cloud "refreshHistory()" as ext_11
cloud "refreshRepositoryState()" as ext_10
cloud "regionCount()" as ext_33
cloud "regionCountText()" as ext_30
cloud "release()" as ext_1
cloud "removeTrackingOverlay()" as ext_26
cloud "resolve()" as ext_20
cloud "resolveSemanticCaptureWorld()" as ext_19
cloud "resolveSemanticRestoreWorld()" as ext_21
cloud "scheduleClient()" as ext_34
cloud "scheduleForWorld()" as ext_31
cloud "scheduleStarted()" as ext_24
cloud "show()" as ext_13
cloud "showTaskError()" as ext_14
cloud "showUnloadedTrackedChunks()" as ext_2
cloud "showUnsavedChangesNotice()" as ext_7
cloud "validateRemoteApplyReady()" as ext_36

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_2 --> m_9
m_2 --> m_3
m_2 --> ext_9
m_2 --> ext_10
m_2 --> ext_11
m_2 --> ext_12
m_2 --> ext_13
m_2 --> m_6
m_2 --> m_4
m_2 --> ext_14
m_3 --> ext_15
m_3 --> ext_13
m_3 --> ext_16
m_3 --> ext_17
m_3 --> ext_18
m_3 --> ext_19
m_3 --> ext_20
m_3 --> ext_21
m_3 --> ext_22
m_3 --> ext_23
m_3 --> m_2
m_3 --> ext_14
m_3 --> ext_24
m_3 --> ext_1
m_4 --> ext_5
m_4 --> ext_25
m_4 --> m_5
m_4 --> ext_1
m_4 --> ext_13
m_5 --> ext_3
m_5 --> ext_1
m_5 --> ext_7
m_5 --> ext_8
m_5 --> m_9
m_5 --> m_3
m_5 --> ext_9
m_5 --> ext_10
m_5 --> ext_11
m_5 --> ext_12
m_5 --> ext_13
m_5 --> ext_5
m_5 --> m_6
m_5 --> ext_14
m_6 --> ext_20
m_6 --> m_7
m_6 --> ext_26
m_6 --> ext_27
m_6 --> ext_23
m_6 --> ext_28
m_6 --> ext_10
m_6 --> ext_29
m_6 --> ext_11
m_6 --> ext_12
m_6 --> ext_13
m_6 --> ext_30
m_6 --> ext_14
m_6 --> ext_31
m_7 --> ext_26
m_7 --> ext_32
m_7 --> ext_23
m_7 --> ext_28
m_7 --> ext_10
m_7 --> ext_29
m_7 --> ext_11
m_7 --> ext_12
m_7 --> ext_13
m_7 --> ext_30
m_7 --> ext_33
m_7 --> m_8
m_7 --> ext_14
m_7 --> ext_34
m_7 --> ext_5
m_7 --> ext_1
m_8 --> ext_35
m_8 --> ext_13
m_9 --> ext_20
m_9 --> ext_36
@enduml
```

PlantUML sources: [light theme](LvcMergeWorkflow_decomposition_light.puml) · [dark theme](LvcMergeWorkflow_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.git.LvcBranchMergeOps;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import me.arnavpmr.lvc.git.LvcBranchMergeResult;
import me.arnavpmr.lvc.git.LvcBranchMergeConflictResolution;
import me.arnavpmr.lvc.git.LvcBranchMergeStatus;
import me.arnavpmr.lvc.semantic.LvcSemanticScanResult;
import java.io.IOException;
import java.util.Optional;
import net.minecraft.client.Minecraft;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcFriendlyErrors.Operation;
import me.arnavpmr.lvc.LvcPlayerIdentity;
import me.arnavpmr.lvc.git.LvcMergeConflictException;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcOperationJournal;
import me.arnavpmr.lvc.task.LvcRemoteServerApplyTask;
import me.arnavpmr.lvc.task.LvcSemanticDiscardTask;
import me.arnavpmr.lvc.task.LvcSemanticScanTask;
import me.arnavpmr.lvc.task.LvcTaskCallbacks;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
import me.arnavpmr.lvc.task.LvcTaskScheduling;
import me.arnavpmr.lvc.world.LvcWorldAccess;
import me.arnavpmr.lvc.world.LvcWorldBackend;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
```

- Gitmatica git layer (`LvcBranchMergeOps`, `LvcGitBranchOps`, `LvcBranchMergeResult`, `LvcBranchMergeConflictResolution`, `LvcBranchMergeStatus`, `LvcMergeConflictException`)  -  merge execution, dirty-tree check, result/status, conflict choice and the conflict exception type.
- Gitmatica semantics (`LvcSemanticScanResult`)  -  preflight counters (`unknownChunks`, `clean`, changed/added/removed chunks).
- Gitmatica task layer (`LvcOperationHandle`, `LvcOperationJournal`, `LvcRemoteServerApplyTask`, `LvcSemanticDiscardTask`, `LvcSemanticScanTask`, `LvcTaskCallbacks`, `LvcTaskRegistry`, `LvcTaskScheduling`)  -  handle ownership, journal operation, scan/restore tasks, callbacks, registry checks and task submission.
- Gitmatica world layer (`LvcWorldAccess`, `LvcWorldBackend`)  -  capture/restore world resolution and backend classification.
- Minecraft (`Minecraft`, `Player`, `Level`)  -  the client player, level and world passed to tasks.
- Gitmatica core (`LvcDiagnostics`, `LvcFriendlyErrors.Operation`, `LvcPlayerIdentity`)  -  debug traces, the `MERGE_BRANCH` friendly-error operation and the commit author identity.
- Malilib (`GuiBase`, `MessageType`)  -  opening the conflict dialog and the message severities.
- Java (`IOException`, `Optional`)  -  the overlay-removal exception and the optional handle returned by `LvcOperationCoordinator.acquire`.

---

## 3. Class Declaration

```java
final class LvcMergeWorkflow
{
```

Package-private and `final`: the workflow is an internal helper of the `me.arnavpmr.lvc.gui` package, reached only through `GuiLvcProjectController` and `LvcProjectRecoveryWorkflow`, and it has no extension point. All methods are static because the class holds no per-operation state; everything that must survive between stages travels in the handle, the scan result or the merge result.

---

## 4. Constructor

```java
private LvcMergeWorkflow()
```

Empty private constructor that makes the static-only class non-instantiable. It has no side effects and is never called.

---

## 5. `mergeBranch()`

```java
static void mergeBranch(GuiLvcProjectController controller, String sourceBranch)
```

The entry point performs its guards in a fixed order so the user gets the most specific message first: active operation, blank branch, detached HEAD, missing player, missing world. The `LvcTaskRegistry.hasActiveOperation` check runs before every other validation, so an operation-running refusal is reported even when the branch argument is also invalid; `LvcOperationCoordinator.acquire` performs the same check again later, but only after the other guards have passed. The detached-HEAD guard is a courtesy check — `LvcBranchMergeOps` would itself throw `IOException("Cannot merge while HEAD is detached")` — and it depends on `controller.gui.detachedHead` having been refreshed by `refreshRepositoryState`. After the guards, `acquire` focuses the tracking overlay and the method resolves the scan world through `LvcWorldAccess.resolveSemanticCaptureWorld` (integrated-server level when available) and the restore world through `resolveSemanticRestoreWorld` only for `DIRECT`, keeping the client world for remote backends. The scan task is created with `releaseLockOnSuccess = false` so the handle remains held across preflight, and the whole construction is wrapped so a failure releases the handle instead of leaking it.

---

## 6. `handleMergePreflight()`

```java
private static void handleMergePreflight(GuiLvcProjectController controller, LvcOperationHandle handle,
                                         Level restoreWorld, String sourceBranch, Player player,
                                         LvcSemanticScanResult scan)
```

Runs inside the scan task's success callback. The unloaded-chunk branch comes first because an unreadable chunk makes the dirty check meaningless; it delegates the user-facing explanation to `LvcGuiMessages.showUnloadedTrackedChunks` with `Operation.MERGE_BRANCH`. The dirty branch combines two independent checks — the semantic scan (`!scan.clean()`) and JGit's working-tree status — and deliberately opens `LvcOperationCoordinator.showUnsavedChangesNotice` rather than a raw error, because the remedy is to save or discard changes. Only after both checks pass does it build `LvcPlayerIdentity` (name string plus UUID) and call `LvcBranchMergeOps.mergeBranch`; that call is synchronous and can throw `LvcMergeConflictException`, which is routed to the dialog with the handle still held, or any other exception, which is reported after releasing the handle. `LvcBranchMergeOps` also writes the merge journal itself, so a crash after this point is recoverable even though the workflow does not write a journal entry of its own.

---

## 7. `openMergeConflictDialog()`

```java
private static void openMergeConflictDialog(GuiLvcProjectController controller, LvcOperationHandle handle,
                                            Level restoreWorld, String sourceBranch, Player player,
                                            LvcMergeConflictException conflict)
```

Opens `GuiLvcMergeConflictDialog` with three collaborators: the parent screen from `LvcOperationCoordinator.confirmParent` (which keeps the project manager as the parent when it is the current screen), the resolution consumer that calls `resolveMergeConflict`, and a cancel runnable that releases the handle and shows `gitmatica.error.lvc_project.merge_branch_conflicts`. The handle is intentionally not released before opening: the dialog represents an operation still in progress, and holding the registry slot prevents another Gitmatica action from starting while the user decides. The conflict itself is only logged; its message is not shown to the user, because the dialog explains the choice.

---

## 8. `resolveMergeConflict()`

```java
private static void resolveMergeConflict(GuiLvcProjectController controller, LvcOperationHandle handle,
                                         Level restoreWorld, String sourceBranch, Player player,
                                         LvcBranchMergeConflictResolution resolution)
```

Re-runs the operation with an explicit resolution instead of asking `LvcSemanticMergeEngine` to fail again. The dirty re-check is defensive: state may have changed between the first merge attempt and the user's choice, and the second merge must not run on top of uncommitted work. The second merge call uses the four-argument `LvcBranchMergeOps.mergeBranch` overload, which forwards the resolution to the semantic merge engine. A conflict raised during this second attempt is treated as terminal — releasing the handle and reporting `merge_branch_conflicts` — because the user has already made the only choice the dialog offers. The `UP_TO_DATE` case can occur here as well (for example if the source branch was merged by another path), and it follows the same refresh-and-report path as the preflight case.

---

## 9. `scheduleMergeRestore()`

```java
private static void scheduleMergeRestore(GuiLvcProjectController controller, LvcOperationHandle handle,
                                         Level restoreWorld, LvcBranchMergeResult merge) throws IOException
```

Dispatches on the restore world's backend. For `DIRECT` it removes the tracking overlay before scheduling and lets the success callback load it again from the restored commit; `removeTrackingOverlay` declares `IOException`, which is why this method propagates it to the caller's catch. The restore is an `LvcSemanticDiscardTask` with a seven-argument construction: default display name replaced by `"LVC Merge Branch"` and journal operation `MERGE`, so the recovery journal can distinguish a merge restore from a discard of uncommitted changes. The success callback reuses the same refresh sequence as the up-to-date path (`loadTrackingOverlay`, `refreshRepositoryState`, `focusHistoryCommitAfterNextRefresh`, `refreshHistory`, `initGui`) and selects the fast-forward or merged message by `merge.status()`. Failure is marked `mayNeedRecovery = true` so `LvcFriendlyErrors` appends recovery guidance.

---

## 10. `scheduleRemoteMergeRestore()`

```java
private static void scheduleRemoteMergeRestore(GuiLvcProjectController controller, LvcOperationHandle handle,
                                               Level restoreWorld, LvcBranchMergeResult merge)
```

The remote counterpart builds a `LvcRemoteServerApplyTask.merge` request from the result's commit, target branch, source branch and `previousHead`. The previous head matters because the remote apply journal uses it to undo a partially applied merge. The task is scheduled with `LvcTaskScheduling.scheduleClient` rather than `scheduleForWorld`, since the remote backend has no authoritative server level to attach to. On success the callback additionally calls `showLossyRemoteWarning(result)` and reports `result.regionCount()`; on failure it uses the same `merge_branch_failed` key with recovery guidance. The whole construction is wrapped because a task factory rejection must still release the handle, and the debug line records repository, source, target, commit and previous head for post-mortem analysis.

---

## 11. `validateRemoteMergeApplyReady()`

```java
private static void validateRemoteMergeApplyReady(Level restoreWorld) throws Exception
```

A thin guard rather than a policy owner: it exists so the preflight calls one workflow method for both backends, and the actual readiness rules stay in `LvcRemoteServerApplyTask.validateRemoteApplyReady`. `DIRECT` worlds skip the call entirely, because the integrated server needs no remote transport. The method declares `Exception` to match the task API and lets the caller translate the failure into the merge failure message; running it before the JGit merge is what keeps a merge commit from being created when no backend can apply it.

---

## 12. `showLossyRemoteWarning()`

```java
private static void showLossyRemoteWarning(LvcRemoteServerApplyTask.Result result)
```

Maps the remote result's `lossy()` flag to the `WARNING`-level message `gitmatica.message.lvc_project.lossy_command_apply`. The flag is set by the command backend, which cannot carry block-entity or entity data; the warning is advisory and does not change the success message or the state of the merged commit.
