# LvcMergeWorkflow

> **Software Detailed Documentation:** [LvcMergeWorkflow_SDD.md](./LvcMergeWorkflow_SDD.md)  
> **Source File:** [LvcMergeWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcMergeWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcMergeWorkflow (Constructor)](#lvcmergeworkflow-constructor)
- [mergeBranch](#mergebranch)
- [handleMergePreflight](#handlemergepreflight)
- [openMergeConflictDialog](#openmergeconflictdialog)
- [resolveMergeConflict](#resolvemergeconflict)
- [scheduleMergeRestore](#schedulemergerestore)
- [scheduleRemoteMergeRestore](#scheduleremotemergerestore)
- [validateRemoteMergeApplyReady](#validateremotemergeapplyready)
- [showLossyRemoteWarning](#showlossyremotewarning)
- [See Also](#see-also)


## Usage

`LvcMergeWorkflow` drives the merge of one local branch into the branch that `GuiLvcProjectManager` currently has checked out. `GuiLvcProjectController.mergeBranch` calls it after `GuiLvcMergeBranchDialog` returns a branch, and `LvcProjectRecoveryWorkflow.restartInterruptedMergeGitIfNeeded` calls it when restarting a merge that was interrupted before its git phase completed. The entry point runs on the client thread: it reads `Minecraft.getInstance().player` and `.level`, opens the conflict dialog, and schedules Litematica tasks, so callers must already be on the render thread and must hold no other Gitmatica operation. All state that crosses between the scan, the git merge and the world restore is carried by the `LvcOperationHandle`, so callers must let the workflow release it on every path.

---

## Decomposition Diagram

Function-level call decomposition for `LvcMergeWorkflow.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcMergeWorkflow (Constructor)

### Signature
```java
private LvcMergeWorkflow()
```

### Description
Private no-op constructor that prevents instantiation; the class is a package-private static workflow holder with no fields or instance state.

### Parameters
None.

### Returns
`LvcMergeWorkflow` instance.

---

## mergeBranch

### Signature
```java
static void mergeBranch(GuiLvcProjectController controller, String sourceBranch)
```

### Description
Validates and starts the merge. It refuses when `LvcTaskRegistry.hasActiveOperation()` is true, showing `gitmatica.error.lvc_project.operation_running` with the active operation name; rejects a null or blank `sourceBranch` with `gitmatica.error.lvc_project.merge_branch_required`; rejects a detached HEAD (`controller.gui.detachedHead`) with `gitmatica.error.lvc_project.merge_branch_detached`; and rejects a missing player or client level with the `no_player` / `no_world` errors. It then acquires the `"LVC Merge Branch"` handle through `LvcOperationCoordinator.acquire`, resolves the scan world with `LvcWorldAccess.resolveSemanticCaptureWorld` and the restore world (the integrated-server level for `DIRECT`, the client level otherwise), and schedules an `LvcSemanticScanTask` with `releaseLockOnSuccess = false`. The scan's success callback runs `handleMergePreflight`, its failure reports `gitmatica.error.lvc_project.merge_branch_failed`, and its abort message is `gitmatica.message.lvc_project.task_aborted`; the task is launched through `LvcOperationCoordinator.scheduleStarted`. Any exception while building or scheduling the task releases the handle and reports the merge failure.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller supplying `gui.repositoryDirectory`, the detached-HEAD flag and the GUI refresh methods. |
| `sourceBranch` | `String` | Branch to merge; null or blank is rejected before any state changes, and the trimmed name is used for the git merge. |

### Returns
`void`

---

## handleMergePreflight

### Signature
```java
private static void handleMergePreflight(GuiLvcProjectController controller, LvcOperationHandle handle,
                                         Level restoreWorld, String sourceBranch, Player player,
                                         LvcSemanticScanResult scan)
```

### Description
Preflight executed on the completed scan result. Unloaded or unreadable tracked chunks (`scan.unknownChunks() > 0`) release the handle and report through `LvcGuiMessages.showUnloadedTrackedChunks`; a scan that is not clean (changed, added or removed chunks) or a repository with uncommitted changes (`LvcGitBranchOps.hasUncommittedChanges`) releases the handle, logs the scan counters and opens the unsaved-changes notice instead of merging. It then builds `LvcPlayerIdentity` from `player.getName().getString()` and `player.getUUID()`, validates the remote backend when the restore world is not `DIRECT`, and calls `LvcBranchMergeOps.mergeBranch(repositoryDirectory, sourceBranch, identity)`. A `UP_TO_DATE` result releases the handle, focuses the tracking overlay, refreshes the repository state, history and screen, and shows `gitmatica.message.lvc_project.merge_branch_up_to_date`; every other result goes to `scheduleMergeRestore`. A `LvcMergeConflictException` opens the conflict dialog without releasing the handle, while any other exception releases it and reports `gitmatica.error.lvc_project.merge_branch_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `handle` | `LvcOperationHandle` | Handle of the scan task; every terminal path must release it, and it is transferred to the restore task on success. |
| `restoreWorld` | `Level` | World that should receive the merged blocks; an integrated-server level for `DIRECT`, the client level for remote backends. |
| `sourceBranch` | `String` | Trimmed source branch name. |
| `player` | `Player` | Local player used to attribute the merge commit. |
| `scan` | `LvcSemanticScanResult` | Completed semantic scan used as the dirty/unloaded preflight. |

### Returns
`void`

---

## openMergeConflictDialog

### Signature
```java
private static void openMergeConflictDialog(GuiLvcProjectController controller, LvcOperationHandle handle,
                                            Level restoreWorld, String sourceBranch, Player player,
                                            LvcMergeConflictException conflict)
```

### Description
Logs the conflict and opens `GuiLvcMergeConflictDialog` parented to `LvcOperationCoordinator.confirmParent(controller)`. The resolution consumer continues with `resolveMergeConflict`, reusing the same handle, world, branch and player; the cancel action releases the handle and shows `gitmatica.error.lvc_project.merge_branch_conflicts`, because the merge was already attempted and the user declined to choose a side. The dialog owns the handle while it is open, so nothing else may release it on this path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller used for the parent screen and the later restore. |
| `handle` | `LvcOperationHandle` | Still-held operation handle passed through to the resolution path or released on cancel. |
| `restoreWorld` | `Level` | World that would receive the merged blocks if the merge completes. |
| `sourceBranch` | `String` | Trimmed source branch name passed back into the second merge attempt. |
| `player` | `Player` | Local player used to attribute the merge commit. |
| `conflict` | `LvcMergeConflictException` | Exception that triggered the prompt; only its message is logged. |

### Returns
`void`

---

## resolveMergeConflict

### Signature
```java
private static void resolveMergeConflict(GuiLvcProjectController controller, LvcOperationHandle handle,
                                         Level restoreWorld, String sourceBranch, Player player,
                                         LvcBranchMergeConflictResolution resolution)
```

### Description
Retries the merge with the user's choice. It first re-checks `LvcGitBranchOps.hasUncommittedChanges` because time passed while the dialog was open; a dirty tree releases the handle and shows the unsaved-changes notice. It rebuilds the identity, revalidates the remote backend, and calls the four-argument `LvcBranchMergeOps.mergeBranch` with `resolution`. A `UP_TO_DATE` result releases the handle and refreshes the GUI with the up-to-date message; otherwise the method logs the resolution and commit id and calls `scheduleMergeRestore`. A second `LvcMergeConflictException` is terminal: the handle is released and `gitmatica.error.lvc_project.merge_branch_conflicts` is shown without reopening the dialog. Any other exception reports `gitmatica.error.lvc_project.merge_branch_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `handle` | `LvcOperationHandle` | Handle carried over from the preflight scan. |
| `restoreWorld` | `Level` | World that should receive the merged blocks. |
| `sourceBranch` | `String` | Trimmed source branch name. |
| `player` | `Player` | Local player used to attribute the merge commit. |
| `resolution` | `LvcBranchMergeConflictResolution` | Chosen side (`BASE`, `INCOMING` or `YOURS`) forwarded to the semantic merge engine. |

### Returns
`void`

---

## scheduleMergeRestore

### Signature
```java
private static void scheduleMergeRestore(GuiLvcProjectController controller, LvcOperationHandle handle,
                                         Level restoreWorld, LvcBranchMergeResult merge) throws IOException
```

### Description
Restores the merged commit into the world. For a non-`DIRECT` backend it delegates to `scheduleRemoteMergeRestore`; otherwise it removes the tracking overlay (`controller.removeTrackingOverlay()`, which is where the declared `IOException` can come from) and schedules an `LvcSemanticDiscardTask` for `merge.commitId()` with display name `"LVC Merge Branch"` and journal operation `MERGE`, so recovery can tell the restore apart from an ordinary discard. On success the callback reloads the overlay, refreshes the repository state, queues `focusHistoryCommitAfterNextRefresh(merge.commitId())`, refreshes history, reinitializes the screen and shows `gitmatica.message.lvc_project.merge_branch_fast_forward` or `...merge_branch_merged` with both branch names and `LvcOperationCoordinator.regionCountText(result.restoredRegionCount())`. Failure is reported with `mayNeedRecovery = true`, and abort shows the task-aborted message.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `handle` | `LvcOperationHandle` | Handle of the completed scan; ownership passes to the restore task. |
| `restoreWorld` | `Level` | World that should receive the merged blocks. |
| `merge` | `LvcBranchMergeResult` | Git result carrying status, target/source branches, merge commit and region count. |

### Returns
`void`

---

## scheduleRemoteMergeRestore

### Signature
```java
private static void scheduleRemoteMergeRestore(GuiLvcProjectController controller, LvcOperationHandle handle,
                                               Level restoreWorld, LvcBranchMergeResult merge)
```

### Description
Remote branch of the restore. It removes the tracking overlay and builds `LvcRemoteServerApplyTask.merge(handle, repositoryDirectory, restoreWorld, merge.commitId(), merge.targetBranch(), merge.sourceBranch(), merge.previousHead(), callbacks)`; the previous head is included so the remote apply journal can roll the merge back. The success callback mirrors the local path but reports `result.regionCount()` and additionally calls `showLossyRemoteWarning(result)` because command-driven backends may not reproduce block entities or entities exactly; failure uses the same keys with `mayNeedRecovery = true`, abort shows the aborted message. The task is submitted with `LvcTaskScheduling.scheduleClient`. Construction failure releases the handle and reports `gitmatica.error.lvc_project.merge_branch_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `handle` | `LvcOperationHandle` | Handle of the completed scan; ownership passes to the remote apply task. |
| `restoreWorld` | `Level` | Client world the remote apply task will drive. |
| `merge` | `LvcBranchMergeResult` | Git result whose commit, branches and previous head configure the remote request. |

### Returns
`void`

---

## validateRemoteMergeApplyReady

### Signature
```java
private static void validateRemoteMergeApplyReady(Level restoreWorld) throws Exception
```

### Description
Checks that a remote backend can accept an apply before the merge moves refs. For a `DIRECT` world it does nothing; otherwise it calls `LvcRemoteServerApplyTask.validateRemoteApplyReady(world)`, which throws `IOException` when the Servux or command path is not ready. Running this before `LvcBranchMergeOps.mergeBranch` is what prevents a merge commit from being created for a world that cannot be restored.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `restoreWorld` | `Level` | World the restore task will target; must not be null. |

### Returns
`void`

---

## showLossyRemoteWarning

### Signature
```java
private static void showLossyRemoteWarning(LvcRemoteServerApplyTask.Result result)
```

### Description
Shows `gitmatica.message.lvc_project.lossy_command_apply` as a `WARNING` when `result.lossy()` is true. A lossy result means the command backend applied block states without full block-entity or entity detail, so the user is told the restored world is approximate.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `result` | `LvcRemoteServerApplyTask.Result` | Completed remote apply result. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcMergeWorkflow_SDD.md](./LvcMergeWorkflow_SDD.md)
