# LvcCheckoutWorkflow — Software Detailed Design

> **API Documentation:** [LvcCheckoutWorkflow.md](./LvcCheckoutWorkflow.md)  
> **Source File:** [LvcCheckoutWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcCheckoutWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `promptCheckoutCommit()`](#5-promptcheckoutcommit)
- [6. `checkoutCommit()`](#6-checkoutcommit)
- [7. `promptCheckoutBranch()`](#7-promptcheckoutbranch)
- [8. `checkoutBranchWithoutRestore()`](#8-checkoutbranchwithoutrestore)
- [9. `scheduleCheckoutPreflight()`](#9-schedulecheckoutpreflight)
- [10. `scheduleRemoteCheckoutPreflight()`](#10-scheduleremotecheckoutpreflight)
- [11. `handleRemoteCheckoutPreflight()`](#11-handleremotecheckoutpreflight)
- [12. `handleCheckoutPreflight()`](#12-handlecheckoutpreflight)
- [13. `rejectAlreadyLoaded()`](#13-rejectalreadyloaded)
- [14. `openCheckoutConfirm()`](#14-opencheckoutconfirm)
- [15. `openRemoteCheckoutConfirm()`](#15-openremotecheckoutconfirm)
- [16. `schedulePreparedCheckout()`](#16-schedulepreparedcheckout)
- [17. `scheduleRemoteCheckout()`](#17-scheduleremotecheckout)
- [18. `showLossyRemoteWarning()`](#18-showlossyremotewarning)
- [19. `CheckoutTarget` (Nested Record)](#19-checkouttarget-nested-record)


## Usage

`LvcCheckoutWorkflow` sits between the project screen and the Litematica task layer: `GuiLvcProjectController` invokes it for a selected history commit or branch, and the warning dialog's callbacks return into it. It runs entirely on the client thread - the short JGit metadata calls (branch-tip lookup, HEAD comparison, status, checkout) happen inline, while the long block work is handed to `LvcSemanticCheckoutTask` or `LvcRemoteServerApplyTask` through `LvcTaskScheduling`, which picks the server scheduler when the world is a `ServerLevel`. The workflow never owns the operation handle; it acquires it through `LvcOperationCoordinator` and relies on one of three paths to release it exactly once: early refusal, a preflight/apply task that owns the handle, or an error handler. Project screens are transient, so every callback captures the controller rather than a screen instance.

---

## 1. Overview

The class centralizes the checkout flow that would otherwise be duplicated between the history list and the branch dropdown. Both entry points normalize their input into a `CheckoutTarget`, verify that the requested state is not already loaded, choose between the semantic (direct) and remote (scan plus remote apply) paths by asking [`LvcWorldBackend`](../world/LvcWorldBackend.md) about the world, and gate the destructive restore behind a preflight that finds uncommitted changes or unloaded tracked chunks. The confirmation dialog is optional and driven by `LvcConfigs.Generic.SHOW_CHECKOUT_WARNING`; the flow then removes the tracking overlay before the task mutates the world and reloads it on success.

Key collaborators are [`LvcGitBranchOps`](../git/LvcGitBranchOps.md) (branch tip, HEAD equality, checkout and status), `LvcOperationCoordinator` (handle acquisition, confirmation parent, started/blocked messages), [`LvcSemanticCheckoutTask`](../task/LvcSemanticCheckoutTask.md) (preflight and apply), [`LvcSemanticScanTask`](../task/LvcSemanticScanTask.md) (remote preflight), [`LvcRemoteServerApplyTask`](../task/LvcRemoteServerApplyTask.md) (command-based apply), and [`LvcGuiMessages`](./LvcGuiMessages.md) (all user-visible errors). Invariants: the operation handle is acquired only after cheap validation; a `PreparedCheckout` is closed when the flow stops before the apply task takes ownership; the branch dropdown is re-synchronized on every branch-path refusal or failure; a branch switch is performed without a block restore only when HEAD already equals the branch tip; and a checkout that reaches the apply task always removes the overlay first so the overlay cannot point at a placement that no longer matches the world.

Nested types: `CheckoutTarget` - a private record `(String commitId, String displayName, @Nullable String branchName, boolean branchSwitch)` with static factories `commit(LvcCommitInfo)` and `branch(String, String)` plus the helpers `taskName()`, `operation()`, `isAlreadyLoaded(GuiLvcProjectController)`, `reattachIfNeeded`, `showSuccess(int)` and `syncBranchDropdownIfNeeded`; it carries the per-checkout naming and branch-vs-version decisions so the workflow methods can stay generic.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCheckoutWorkflow.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcCheckoutWorkflow.java
skinparam packageStyle rectangle

rectangle "LvcCheckoutWorkflow.java" <<FileLevel>> as file_LvcCheckoutWorkflow {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCheckoutWorkflow {
    component "LvcCheckoutWorkflow.java::<b>CheckoutTarget()</b>" <<FunctionLevel>> as m_1
    component "LvcCheckoutWorkflow.java::<b>LvcCheckoutWorkflow()</b>" <<FunctionLevel>> as m_2
    component "LvcCheckoutWorkflow.java::<b>branch()</b>" <<FunctionLevel>> as m_3
    component "LvcCheckoutWorkflow.java::<b>checkoutBranchWithoutRestore()</b>" <<FunctionLevel>> as m_4
    component "LvcCheckoutWorkflow.java::<b>checkoutCommit()</b>" <<FunctionLevel>> as m_5
    component "LvcCheckoutWorkflow.java::<b>commit()</b>" <<FunctionLevel>> as m_6
    component "LvcCheckoutWorkflow.java::<b>handleCheckoutPreflight()</b>" <<FunctionLevel>> as m_7
    component "LvcCheckoutWorkflow.java::<b>handleRemoteCheckoutPreflight()</b>" <<FunctionLevel>> as m_8
    component "LvcCheckoutWorkflow.java::<b>isAlreadyLoaded()</b>" <<FunctionLevel>> as m_9
    component "LvcCheckoutWorkflow.java::<b>openCheckoutConfirm()</b>" <<FunctionLevel>> as m_10
    component "LvcCheckoutWorkflow.java::<b>openRemoteCheckoutConfirm()</b>" <<FunctionLevel>> as m_11
    component "LvcCheckoutWorkflow.java::<b>operation()</b>" <<FunctionLevel>> as m_12
    component "LvcCheckoutWorkflow.java::<b>promptCheckoutBranch()</b>" <<FunctionLevel>> as m_13
    component "LvcCheckoutWorkflow.java::<b>promptCheckoutCommit()</b>" <<FunctionLevel>> as m_14
    component "LvcCheckoutWorkflow.java::<b>reattachIfNeeded()</b>" <<FunctionLevel>> as m_15
    component "LvcCheckoutWorkflow.java::<b>rejectAlreadyLoaded()</b>" <<FunctionLevel>> as m_16
    component "LvcCheckoutWorkflow.java::<b>scheduleCheckoutPreflight()</b>" <<FunctionLevel>> as m_17
    component "LvcCheckoutWorkflow.java::<b>schedulePreparedCheckout()</b>" <<FunctionLevel>> as m_18
    component "LvcCheckoutWorkflow.java::<b>scheduleRemoteCheckout()</b>" <<FunctionLevel>> as m_19
    component "LvcCheckoutWorkflow.java::<b>scheduleRemoteCheckoutPreflight()</b>" <<FunctionLevel>> as m_20
    component "LvcCheckoutWorkflow.java::<b>showLossyRemoteWarning()</b>" <<FunctionLevel>> as m_21
    component "LvcCheckoutWorkflow.java::<b>showSuccess()</b>" <<FunctionLevel>> as m_22
    component "LvcCheckoutWorkflow.java::<b>syncBranchDropdownIfNeeded()</b>" <<FunctionLevel>> as m_23
    component "LvcCheckoutWorkflow.java::<b>taskName()</b>" <<FunctionLevel>> as m_24
  }
}

cloud "Apply()" as ext_41
cloud "LvcSemanticScanTask()" as ext_47
cloud "Preflight()" as ext_37
cloud "acquire()" as ext_34
cloud "activeOperationName()" as ext_29
cloud "changedBlocks()" as ext_18
cloud "changedChunks()" as ext_19
cloud "checkout()" as ext_45
cloud "checkoutBranchToWorkingTree()" as ext_10
cloud "clean()" as ext_25
cloud "close()" as ext_21
cloud "confirmParent()" as ext_27
cloud "debug()" as ext_17
cloud "displayName()" as ext_26
cloud "focusTrackingOverlay()" as ext_12
cloud "furnaceXpCleanupCandidates()" as ext_48
cloud "getInstance()" as ext_33
cloud "hasActiveOperation()" as ext_28
cloud "hasUncommittedChanges()" as ext_20
cloud "headMatchesCommit()" as ext_32
cloud "id()" as ext_1
cloud "initGui()" as ext_16
cloud "isBranchAlreadyLoaded()" as ext_3
cloud "isCurrentTrackingOverlayLoaded()" as ext_11
cloud "isVersionAlreadyLoaded()" as ext_4
cloud "loadTrackingOverlay()" as ext_13
cloud "localBranchTipCommitId()" as ext_30
cloud "lossy()" as ext_49
cloud "of()" as ext_38
cloud "reattachHeadToBranchIfAtTip()" as ext_5
cloud "refreshHistory()" as ext_15
cloud "refreshRepositoryState()" as ext_14
cloud "regionCount()" as ext_42
cloud "regionCountText()" as ext_8
cloud "release()" as ext_22
cloud "removeTrackingOverlay()" as ext_40
cloud "resolve()" as ext_35
cloud "resolveSemanticRestoreWorld()" as ext_36
cloud "scheduleClient()" as ext_46
cloud "scheduleForWorld()" as ext_43
cloud "scheduleStarted()" as ext_39
cloud "shortId()" as ext_2
cloud "show()" as ext_7
cloud "showAlreadyAtVersion()" as ext_31
cloud "showTaskError()" as ext_6
cloud "showUnloadedTrackedChunks()" as ext_24
cloud "showUnsavedChangesNotice()" as ext_23
cloud "syncBranchDropdownSelection()" as ext_9
cloud "world()" as ext_44

m_1 <--> m_6
m_1 <--> m_1
m_1 --> ext_1
m_1 --> ext_2
m_1 <--> m_3
m_1 <--> m_24
m_1 <--> m_12
m_1 <--> m_9
m_1 --> ext_3
m_1 --> ext_4
m_1 <--> m_15
m_1 --> ext_5
m_1 --> ext_6
m_1 --> m_22
m_1 --> ext_7
m_1 --> ext_8
m_1 --> m_23
m_1 --> ext_9
m_3 <--> m_1
m_4 --> ext_10
m_4 --> ext_11
m_4 --> ext_12
m_4 --> ext_13
m_4 --> ext_14
m_4 --> ext_15
m_4 --> ext_16
m_4 --> ext_7
m_4 --> ext_17
m_4 --> ext_9
m_4 --> ext_6
m_5 --> m_14
m_6 <--> m_1
m_6 --> ext_1
m_6 --> ext_2
m_7 --> ext_17
m_7 --> ext_18
m_7 --> ext_19
m_7 --> ext_20
m_7 --> ext_21
m_7 --> ext_22
m_7 --> m_23
m_7 --> ext_23
m_7 <--> m_24
m_7 --> m_10
m_8 --> ext_22
m_8 --> m_23
m_8 --> ext_24
m_8 <--> m_12
m_8 --> ext_20
m_8 --> ext_25
m_8 --> ext_17
m_8 --> ext_19
m_8 --> ext_23
m_8 <--> m_24
m_8 --> m_11
m_8 --> ext_6
m_9 --> ext_3
m_9 --> ext_4
m_10 --> ext_17
m_10 --> ext_26
m_10 --> m_18
m_10 --> ext_27
m_10 <--> m_24
m_10 --> ext_21
m_10 --> ext_22
m_10 --> m_23
m_11 --> ext_17
m_11 --> ext_26
m_11 --> m_19
m_11 --> ext_27
m_11 <--> m_24
m_11 --> ext_22
m_11 --> m_23
m_13 --> ext_28
m_13 --> ext_9
m_13 --> ext_7
m_13 --> ext_29
m_13 --> ext_30
m_13 <--> m_3
m_13 <--> m_9
m_13 --> ext_31
m_13 --> ext_32
m_13 --> m_4
m_13 --> ext_33
m_13 --> ext_34
m_13 --> ext_35
m_13 --> m_20
m_13 --> ext_36
m_13 --> m_17
m_13 --> ext_6
m_13 --> ext_17
m_14 --> ext_33
m_14 --> ext_7
m_14 --> ext_34
m_14 <--> m_6
m_14 <--> m_16
m_14 --> ext_35
m_14 --> m_20
m_14 --> ext_36
m_14 --> m_17
m_14 --> ext_22
m_14 --> ext_6
m_15 --> ext_5
m_15 --> ext_6
m_15 <--> m_12
m_16 <--> m_9
m_16 --> ext_22
m_16 --> m_23
m_16 --> ext_31
m_17 --> ext_37
m_17 --> ext_38
m_17 --> m_7
m_17 --> m_23
m_17 --> ext_6
m_17 <--> m_12
m_17 --> ext_7
m_17 <--> m_24
m_17 --> ext_39
m_18 --> ext_40
m_18 --> ext_41
m_18 --> ext_38
m_18 --> ext_13
m_18 <--> m_15
m_18 --> ext_16
m_18 --> m_22
m_18 --> ext_42
m_18 --> m_23
m_18 --> ext_6
m_18 <--> m_12
m_18 --> ext_7
m_18 <--> m_24
m_18 --> ext_43
m_18 --> ext_44
m_18 --> ext_21
m_18 --> ext_22
m_19 --> ext_40
m_19 --> ext_45
m_19 --> ext_38
m_19 --> ext_13
m_19 <--> m_15
m_19 --> ext_16
m_19 --> m_22
m_19 --> ext_42
m_19 --> m_21
m_19 --> m_23
m_19 --> ext_6
m_19 <--> m_12
m_19 --> ext_7
m_19 <--> m_24
m_19 --> ext_46
m_19 --> ext_22
m_20 --> ext_47
m_20 --> ext_38
m_20 --> m_8
m_20 --> ext_48
m_20 --> m_23
m_20 --> ext_6
m_20 <--> m_12
m_20 --> ext_7
m_20 <--> m_24
m_20 --> ext_46
m_21 --> ext_49
m_21 --> ext_7
m_22 --> ext_7
m_22 --> ext_8
m_23 --> ext_9
@enduml
```

PlantUML sources: [light theme](LvcCheckoutWorkflow_decomposition_light.puml) · [dark theme](LvcCheckoutWorkflow_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import me.arnavpmr.lvc.git.LvcCommitInfo;
import me.arnavpmr.lvc.semantic.LvcSemanticScanResult;
import java.io.IOException;
import java.util.List;
import java.util.Optional;
import javax.annotation.Nullable;
import net.minecraft.client.Minecraft;
import net.minecraft.core.BlockPos;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcFriendlyErrors.Operation;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcRemoteServerApplyTask;
import me.arnavpmr.lvc.task.LvcSemanticCheckoutTask;
import me.arnavpmr.lvc.task.LvcSemanticScanTask;
import me.arnavpmr.lvc.task.LvcTaskCallbacks;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
import me.arnavpmr.lvc.task.LvcTaskScheduling;
import me.arnavpmr.lvc.world.LvcWorldAccess;
import me.arnavpmr.lvc.world.LvcWorldBackend;
import me.arnavpmr.lvc.config.LvcConfigs;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
```

- `LvcTrackingOverlayService`, `LvcGitBranchOps`, `LvcCommitInfo` - overlay liveness, branch/HEAD metadata and the selected history row.
- `LvcSemanticScanResult`, `LvcSemanticCheckoutTask`, `LvcSemanticScanTask`, `LvcRemoteServerApplyTask` - the preflight/apply tasks and their result types for both world backends.
- `LvcOperationHandle`, `LvcTaskCallbacks`, `LvcTaskRegistry`, `LvcTaskScheduling` - handle ownership, callback triples, busy-state queries and task scheduling.
- `LvcWorldAccess`, `LvcWorldBackend` - authoritative-world resolution and backend detection.
- `LvcDiagnostics`, `Operation`, `LvcConfigs`, `Minecraft`, `Level`, `BlockPos`, `GuiBase`, `MessageType` - tracing, friendly-error operation ids, the warning toggle, the client/level entry points, the furnace-position list, and dialog/message plumbing.
- `java.io.IOException`, `java.util.List`, `java.util.Optional`, `javax.annotation.Nullable` - declared JGit failures, candidate lists, handle acquisition and nullable branch names.

---

## 3. Class Declaration

```java
final class LvcCheckoutWorkflow
{
```

`final` and package-private: only the `gui` package drives checkouts, and the private constructor makes the class a static utility. It implements no interface, declares no fields, and keeps all state in the `CheckoutTarget` passed between its private methods.

---

## 4. Constructor

```java
private LvcCheckoutWorkflow()
```

Empty private constructor that suppresses the implicit public one. It performs no work and exists only to make the static workflow non-instantiable.

---

## 5. `promptCheckoutCommit()`

```java
static void promptCheckoutCommit(GuiLvcProjectController controller, LvcCommitInfo commit)
```

Validates that a client level exists (`gitmatica.error.lvc_project.no_world` otherwise), then calls `LvcOperationCoordinator.acquire(controller, "LVC Checkout")`, which shows `operation_running` and returns empty when another operation is active. It builds `CheckoutTarget.commit(commit)` and asks `rejectAlreadyLoaded` whether HEAD already matches the commit with its overlay loaded. Otherwise it resolves the backend: a non-`DIRECT` world is preflighted with `scheduleRemoteCheckoutPreflight` against `minecraft.level`, while a direct world resolves `LvcWorldAccess.resolveSemanticRestoreWorld` and calls `scheduleCheckoutPreflight`. The catch block releases the handle and reports `gitmatica.error.lvc_project.checkout_failed` for `Operation.CHECKOUT`; the dropdown is not touched because this path has no branch selection.

---

## 6. `checkoutCommit()`

```java
static void checkoutCommit(GuiLvcProjectController controller, LvcCommitInfo commit)
```

A one-line alias that forwards to `promptCheckoutCommit`. It exists because the controller calls this form from actions that already ran `promptPendingInterruptedOperationIfNeeded`, while the dedicated "prompt" method is kept for direct selection handlers; behavior is otherwise identical.

---

## 7. `promptCheckoutBranch()`

```java
static void promptCheckoutBranch(GuiLvcProjectController controller, String branchName)
```

Rejects a busy registry by restoring the dropdown with `controller.gui.syncBranchDropdownSelection()` and reporting `operation_running` with `LvcTaskRegistry.activeOperationName()`, and ignores a null or blank branch with the same dropdown restore. For a real branch it trims the name, resolves `targetCommitId` through `LvcGitBranchOps.localBranchTipCommitId`, and builds `CheckoutTarget.branch`. An already-loaded branch restores the dropdown and calls `controller.showAlreadyAtVersion`. When `LvcGitBranchOps.headMatchesCommit` says HEAD already equals the tip, it switches via `checkoutBranchWithoutRestore` and stops; otherwise it requires a client level, acquires `"LVC Checkout Branch"` (restoring the dropdown when acquisition fails), and selects the remote or direct preflight exactly as the commit path does. The catch restores the dropdown, reports `checkout_failed` for `Operation.CHECKOUT_BRANCH` and debug-logs the branch and error message.

---

## 8. `checkoutBranchWithoutRestore()`

```java
private static void checkoutBranchWithoutRestore(GuiLvcProjectController controller, String branchName)
```

Handles the case where the target commit is already checked out but a different branch label should now be active, so no blocks need restoring. It calls `LvcGitBranchOps.checkoutBranchToWorkingTree`, then checks `LvcTrackingOverlayService.isCurrentTrackingOverlayLoaded`: a loaded overlay is focused through `controller.focusTrackingOverlay()`, otherwise `controller.loadTrackingOverlay()` starts an asynchronous overlay load. It refreshes the repository state (`controller.refreshRepositoryState`), history (`controller.gui.refreshHistory`) and screen (`controller.gui.initGui`) before showing `gitmatica.message.lvc_project.switched_branch` with the branch name. Exceptions restore the dropdown, report the branch checkout error and are debug-logged; no task is scheduled on this path.

---

## 9. `scheduleCheckoutPreflight()`

```java
private static void scheduleCheckoutPreflight(GuiLvcProjectController controller, LvcOperationHandle handle,
                                              Level restoreWorld, CheckoutTarget target)
```

Constructs an `LvcSemanticCheckoutTask.Preflight` from the repository directory, the restore world, `target.commitId()` and an `LvcTaskCallbacks.of` triple. Success forwards the `PreflightResult` to `handleCheckoutPreflight`; failure restores the dropdown when the target is a branch switch and reports `checkout_failed` under `target.operation()`; abort does the same restore and shows `gitmatica.message.lvc_project.task_aborted` with `target.taskName()`. Starting through `LvcOperationCoordinator.scheduleStarted` schedules the task for the world through `LvcTaskScheduling.scheduleForWorld` and posts `gitmatica.message.lvc_project.task_started`. The preflight task is constructed with `releaseLockOnSuccess = false`, so the handle remains held while the user decides on the confirmation dialog.

---

## 10. `scheduleRemoteCheckoutPreflight()`

```java
private static void scheduleRemoteCheckoutPreflight(GuiLvcProjectController controller, LvcOperationHandle handle,
                                                    Level world, CheckoutTarget target)
```

The remote backend cannot run a semantic preflight because block data must be read through the server, so this method runs `LvcSemanticScanTask` instead. It declares a one-element `LvcSemanticScanTask[]` before construction because the success lambda needs the task instance to call `furnaceXpCleanupCandidates()`; the array is populated immediately after the constructor returns and is read only when the callback fires later. The task is built with `releaseLockOnSuccess = false` and `collectFurnaceXpCleanupCandidates = true`, so it gathers the furnace positions the remote apply will clean up and keeps the handle. It is scheduled with `LvcTaskScheduling.scheduleClient` and therefore produces no `task_started` message. Failure and abort callbacks match the direct path.

---

## 11. `handleRemoteCheckoutPreflight()`

```java
private static void handleRemoteCheckoutPreflight(GuiLvcProjectController controller, LvcOperationHandle handle,
                                                  Level world, CheckoutTarget target,
                                                  LvcSemanticScanResult scan,
                                                  List<BlockPos> furnaceXpCleanupCandidates)
```

Applies the remote preflight rules in order. A scan with `unknownChunks() > 0` means tracked chunks were unloaded or unreadable, so it releases the handle, restores the dropdown, and reports `gitmatica.error.lvc_project.checkout_failed` through `LvcGuiMessages.showUnloadedTrackedChunks` (whose underlying reason is `TRACKED_CHUNK_UNLOADED`). Next it calls `LvcGitBranchOps.hasUncommittedChanges`; when the scan is not clean or the repository is dirty it releases the handle, restores the dropdown, debug-logs the changed/added/removed counts and the dirty flag, and opens `LvcOperationCoordinator.showUnsavedChangesNotice`. A clean result opens `openRemoteCheckoutConfirm` with the world and furnace candidates. Any exception releases the handle, restores the dropdown and reports the standard checkout error.

---

## 12. `handleCheckoutPreflight()`

```java
private static void handleCheckoutPreflight(GuiLvcProjectController controller, LvcOperationHandle handle,
                                            CheckoutTarget target,
                                            LvcSemanticCheckoutTask.PreflightResult result)
```

Debug-logs the target commit, branch, `gitChanges` and the current/target changed-block and changed-chunk counts, then consults `result.hasUncommittedChanges()`. That predicate is `gitChanges || !currentDiff.clean()`, i.e. it blocks on a dirty working tree or on differences between the world and the current commit, but deliberately ignores `targetDiff`, since replacing the current state with the target is the point of the checkout. On a block it closes `result.prepared()` (closing the `RevWalk` and `Git` handles), releases the handle, restores the dropdown and shows the unsaved-changes notice. Otherwise it passes the prepared checkout to `openCheckoutConfirm`. This method has no catch block; the close and message calls do not throw checked exceptions.

---

## 13. `rejectAlreadyLoaded()`

```java
private static boolean rejectAlreadyLoaded(GuiLvcProjectController controller, LvcOperationHandle handle,
                                           CheckoutTarget target) throws IOException
```

Delegates the decision to `target.isAlreadyLoaded(controller)`, which uses `controller.isBranchAlreadyLoaded(branchName, commitId)` for a branch switch and `controller.isVersionAlreadyLoaded(commitId)` otherwise. A `false` result returns `false` without releasing anything. A `true` result releases the handle, restores the dropdown if needed, calls `controller.showAlreadyAtVersion` (which renders the short commit id in `gitmatica.message.lvc_project.already_at_version`) and returns `true`. `IOException` from the HEAD/overlay checks is declared and propagates to the entry point's catch block.

---

## 14. `openCheckoutConfirm()`

```java
private static void openCheckoutConfirm(GuiLvcProjectController controller, LvcOperationHandle handle,
                                        LvcSemanticCheckoutTask.PreparedCheckout prepared, CheckoutTarget target)
```

Reads `LvcConfigs.Generic.SHOW_CHECKOUT_WARNING` (the `showCheckoutWarning` boolean, default `true`). When disabled it debug-logs and calls `schedulePreparedCheckout` directly. When enabled it opens a `GuiLvcWarningConfirmDialog` parented to `LvcOperationCoordinator.confirmParent`, with title `gitmatica.gui.title.lvc_project.confirm_checkout`, message `gitmatica.gui.message.lvc_project.confirm_checkout` and the same config as its "don't show again" target. Confirming runs `schedulePreparedCheckout`; cancelling (button or Escape) closes the prepared checkout, releases the handle and restores the dropdown. If the user ticks "don't show again" before confirming, the dialog itself writes the config and saves `Configs` before invoking the confirmed action.

---

## 15. `openRemoteCheckoutConfirm()`

```java
private static void openRemoteCheckoutConfirm(GuiLvcProjectController controller, LvcOperationHandle handle,
                                              Level world, CheckoutTarget target,
                                              List<BlockPos> furnaceXpCleanupCandidates)
```

The remote twin of `openCheckoutConfirm`. With `SHOW_CHECKOUT_WARNING` disabled it debug-logs and calls `scheduleRemoteCheckout` immediately; with it enabled it opens the same `GuiLvcWarningConfirmDialog` with the same title, message and config. Confirming schedules the remote apply with the world and furnace candidate list; cancelling releases the handle and restores the dropdown. There is no prepared checkout to close on this path because the remote preflight result is a plain scan.

---

## 16. `schedulePreparedCheckout()`

```java
private static void schedulePreparedCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                             LvcSemanticCheckoutTask.PreparedCheckout prepared,
                                             CheckoutTarget target)
```

Removes the tracking overlay through `controller.removeTrackingOverlay()` (which also clears `gui.trackingOverlay`) and constructs `LvcSemanticCheckoutTask.Apply` with the four-argument constructor, passing `prepared` and `target.branchName()`; that overload normalizes a blank branch to null, leaves the previous-head/branch overrides unset, does not reset the target branch, records journal operation `CHECKOUT` and uses the display name `"LVC Checkout"`. The success callback reloads the overlay, calls `target.reattachIfNeeded` and stops when it returns false, reinitializes the GUI and shows the target's success message with `result.regionCount()`. Failure restores the dropdown and reports the error with `mayNeedRecovery = true`; abort restores the dropdown and shows `task_aborted`. The task is scheduled with `LvcTaskScheduling.scheduleForWorld(prepared.world(), task)`, and its `stop()` closes the prepared checkout. If construction throws, this method closes `prepared`, releases the handle, restores the dropdown and reports the error without the recovery flag.

---

## 17. `scheduleRemoteCheckout()`

```java
private static void scheduleRemoteCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                           Level world, CheckoutTarget target,
                                           List<BlockPos> furnaceXpCleanupCandidates)
```

Removes the tracking overlay and builds `LvcRemoteServerApplyTask.checkout(handle, repositoryDirectory, world, target.commitId(), target.branchName(), furnaceXpCleanupCandidates, callbacks)`; the factory selects a `CheckoutCommit` request when the branch is null or blank and a `CheckoutBranch` request otherwise. The callbacks mirror the direct apply: success reloads the overlay, reattaches if needed, reinitializes the GUI, shows the target success message and then `showLossyRemoteWarning(result)`; failure restores the dropdown and reports with `mayNeedRecovery = true`; abort restores the dropdown and shows `task_aborted`. The task is scheduled with `LvcTaskScheduling.scheduleClient` because remote apply runs on the client scheduler. A construction or scheduling exception releases the handle, restores the dropdown and reports the standard error; since the overlay was already removed, that failure path leaves it removed until the next overlay load.

---

## 18. `showLossyRemoteWarning()`

```java
private static void showLossyRemoteWarning(LvcRemoteServerApplyTask.Result result)
```

Reads `result.lossy()` and, when true, shows `gitmatica.message.lvc_project.lossy_command_apply` as a `WARNING`. The flag is set by command-based backends that cannot reproduce block entities or entities exactly; direct-backend and non-lossy results pass through silently.

---

## 19. `CheckoutTarget` (Nested Record)

```java
private record CheckoutTarget(String commitId, String displayName, @Nullable String branchName, boolean branchSwitch)
```

Immutable four-component carrier created only by its private factories. `commit(LvcCommitInfo commit)` returns `new CheckoutTarget(commit.id(), commit.shortId(), null, false)`, so a version checkout is detached and shown by short id; `branch(String branchName, String commitId)` returns `new CheckoutTarget(commitId, branchName, branchName, true)`, so a branch checkout is labelled by branch name and flagged as a switch. The record declares no compact constructor or validation; its accessors are implicit.

The helpers encode the version/branch differences: `taskName()` returns `"LVC Checkout Branch"` or `"LVC Checkout"`; `operation()` returns `Operation.CHECKOUT_BRANCH` or `Operation.CHECKOUT`; `isAlreadyLoaded` calls `controller.isBranchAlreadyLoaded(this.branchName, this.commitId)` or `controller.isVersionAlreadyLoaded(this.commitId)` and declares `IOException`; `reattachIfNeeded` returns `true` immediately for a branch switch, otherwise calls `LvcGitBranchOps.reattachHeadToBranchIfAtTip(controller.gui.repositoryDirectory, controller.gui.checkoutBranchName)` and returns `true` unless that call throws - the boolean returned by the branch op is deliberately ignored, so a HEAD that no longer sits at the branch tip simply stays detached. `showSuccess(int regionCount)` picks `gitmatica.message.lvc_project.checked_out_branch` or `gitmatica.message.lvc_project.checked_out` and passes the display name plus `LvcOperationCoordinator.regionCountText(regionCount)`. `syncBranchDropdownIfNeeded` calls `controller.gui.syncBranchDropdownSelection()` only for a branch switch. On a reattach failure, `reattachIfNeeded` reports `gitmatica.error.lvc_project.checkout_failed` under the target's operation and returns `false`, which stops the success callback before the GUI is reinitialized.
