# LvcCheckoutWorkflow

> **Software Detailed Documentation:** [LvcCheckoutWorkflow_SDD.md](./LvcCheckoutWorkflow_SDD.md)  
> **Source File:** [LvcCheckoutWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcCheckoutWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcCheckoutWorkflow (Constructor)](#lvccheckoutworkflow-constructor)
- [promptCheckoutCommit](#promptcheckoutcommit)
- [checkoutCommit](#checkoutcommit)
- [promptCheckoutBranch](#promptcheckoutbranch)
- [checkoutBranchWithoutRestore](#checkoutbranchwithoutrestore)
- [scheduleCheckoutPreflight](#schedulecheckoutpreflight)
- [scheduleRemoteCheckoutPreflight](#scheduleremotecheckoutpreflight)
- [handleRemoteCheckoutPreflight](#handleremotecheckoutpreflight)
- [handleCheckoutPreflight](#handlecheckoutpreflight)
- [rejectAlreadyLoaded](#rejectalreadyloaded)
- [openCheckoutConfirm](#opencheckoutconfirm)
- [openRemoteCheckoutConfirm](#openremotecheckoutconfirm)
- [schedulePreparedCheckout](#schedulepreparedcheckout)
- [scheduleRemoteCheckout](#scheduleremotecheckout)
- [showLossyRemoteWarning](#showlossyremotewarning)
- [CheckoutTarget (Nested Record)](#checkouttarget-nested-record)
- [See Also](#see-also)


## Usage

`LvcCheckoutWorkflow` is the package-private static workflow that turns a commit or branch chosen in the project screen into a semantic block restore. [`GuiLvcProjectController`](./GuiLvcProjectController.md) calls `promptCheckoutCommit` for a history row, `checkoutCommit` from the pre-guarded checkout actions, and `promptCheckoutBranch` for the branch dropdown; the workflow acquires the single LVC operation handle, runs a world preflight, optionally opens the checkout warning dialog, and schedules the actual Litematica task. Callers must run on the client thread and, for the commit path, hold a non-null `Minecraft.getInstance().level`; the branch path trims `branchName` and silently ignores a null or blank value. The type is never instantiated and holds no state, so a refused or aborted flow never needs unwinding beyond releasing the operation handle.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCheckoutWorkflow.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcCheckoutWorkflow (Constructor)

### Signature
```java
private LvcCheckoutWorkflow()
```

### Description
Private no-op constructor that makes the static utility non-instantiable.

### Parameters
None.

### Returns
`LvcCheckoutWorkflow` instance.

---

## promptCheckoutCommit

### Signature
```java
static void promptCheckoutCommit(GuiLvcProjectController controller, LvcCommitInfo commit)
```

### Description
Entry point for a version checkout. It reports `gitmatica.error.lvc_project.no_world` when `Minecraft.getInstance().level` is null, acquires the `LVC Checkout` operation handle, builds a commit `CheckoutTarget`, and returns early through `rejectAlreadyLoaded` when that commit and its overlay are already loaded. A non-`DIRECT` [`LvcWorldBackend`](../world/LvcWorldBackend.md) runs the remote scan preflight, otherwise the semantic restore world is resolved and the semantic checkout preflight is scheduled. Any exception releases the handle and reports `gitmatica.error.lvc_project.checkout_failed` for `Operation.CHECKOUT`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller; supplies `gui.repositoryDirectory`, the overlay/GUI refresh hooks and the already-loaded checks. |
| `commit` | [`LvcCommitInfo`](../git/LvcCommitInfo.md) | Selected history row; its `id()` is the checkout target and its `shortId()` the display name. |

### Returns
`void`

---

## checkoutCommit

### Signature
```java
static void checkoutCommit(GuiLvcProjectController controller, LvcCommitInfo commit)
```

### Description
Alias used by controller actions that have already offered a pending interrupted operation; it forwards to `promptCheckoutCommit` and adds no behavior of its own.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller forwarded unchanged. |
| `commit` | [`LvcCommitInfo`](../git/LvcCommitInfo.md) | Selected history row forwarded unchanged. |

### Returns
`void`

---

## promptCheckoutBranch

### Signature
```java
static void promptCheckoutBranch(GuiLvcProjectController controller, String branchName)
```

### Description
Entry point for the branch dropdown. While `LvcTaskRegistry.hasActiveOperation()` is true it restores the dropdown selection and reports `gitmatica.error.lvc_project.operation_running` with the active operation name; a null or blank `branchName` only restores the dropdown. Otherwise it resolves the branch tip with `LvcGitBranchOps.localBranchTipCommitId`, refuses an already-loaded branch with `showAlreadyAtVersion`, and switches without restoring blocks when repository HEAD already equals that tip. A branch that needs a restore requires a client level, the `LVC Checkout Branch` handle, and then either the remote scan preflight or the direct semantic preflight. Every failure restores the dropdown, reports `gitmatica.error.lvc_project.checkout_failed` for `Operation.CHECKOUT_BRANCH`, and logs the error.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller whose repository, branch state and GUI are read and refreshed. |
| `branchName` | `String` | Branch selected in the dropdown; the value is trimmed, and null or blank is ignored. Must name an existing local branch when non-blank. |

### Returns
`void`

---

## checkoutBranchWithoutRestore

### Signature
```java
private static void checkoutBranchWithoutRestore(GuiLvcProjectController controller, String branchName)
```

### Description
Metadata-only branch switch used when HEAD already points at the branch tip. It checks the branch out to the working tree with `LvcGitBranchOps.checkoutBranchToWorkingTree`, focuses the current tracking overlay if `LvcTrackingOverlayService.isCurrentTrackingOverlayLoaded` is true and reloads it otherwise, then refreshes the repository state, history and GUI before showing `gitmatica.message.lvc_project.switched_branch`. Exceptions restore the dropdown selection, report `Operation.CHECKOUT_BRANCH` with `gitmatica.error.lvc_project.checkout_failed`, and are debug-logged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller whose overlay, repository state and GUI are refreshed. |
| `branchName` | `String` | Non-blank, trimmed local branch name already known to exist. |

### Returns
`void`

---

## scheduleCheckoutPreflight

### Signature
```java
private static void scheduleCheckoutPreflight(GuiLvcProjectController controller, LvcOperationHandle handle,
                                              Level restoreWorld, CheckoutTarget target)
```

### Description
Builds the direct-world `LvcSemanticCheckoutTask.Preflight` for `target.commitId()` against `restoreWorld`. On success it continues in `handleCheckoutPreflight`; on failure it restores the branch dropdown when needed and reports `target.operation()` with `gitmatica.error.lvc_project.checkout_failed`; on abort it restores the dropdown and shows `gitmatica.message.lvc_project.task_aborted` with `target.taskName()`. The task is started through `LvcOperationCoordinator.scheduleStarted`, which schedules it for the world and posts `gitmatica.message.lvc_project.task_started`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller refreshed by the callbacks. |
| `handle` | [`LvcOperationHandle`](../task/LvcOperationHandle.md) | Acquired operation handle, handed to the preflight task. |
| `restoreWorld` | `Level` | Server-authoritative level returned by `LvcWorldAccess.resolveSemanticRestoreWorld`. |
| `target` | `CheckoutTarget` | Immutable checkout description used for commit id, display name and operation naming. |

### Returns
`void`

---

## scheduleRemoteCheckoutPreflight

### Signature
```java
private static void scheduleRemoteCheckoutPreflight(GuiLvcProjectController controller, LvcOperationHandle handle,
                                                    Level world, CheckoutTarget target)
```

### Description
Runs the preflight for SERVUX and COMMANDS backends, where the world must be read through a scan rather than a semantic checkout. It constructs an `LvcSemanticScanTask` with `releaseLockOnSuccess` false and `collectFurnaceXpCleanupCandidates` true, stores it in a one-element array so the success callback can read `furnaceXpCleanupCandidates()`, and schedules it on the client task scheduler with `LvcTaskScheduling.scheduleClient` (no task-started message is posted). Failure and abort callbacks mirror the direct path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller refreshed by the callbacks. |
| `handle` | [`LvcOperationHandle`](../task/LvcOperationHandle.md) | Acquired operation handle, handed to the scan task. |
| `world` | `Level` | Client level the scan reads from. |
| `target` | `CheckoutTarget` | Immutable checkout description used for abort/error naming. |

### Returns
`void`

---

## handleRemoteCheckoutPreflight

### Signature
```java
private static void handleRemoteCheckoutPreflight(GuiLvcProjectController controller, LvcOperationHandle handle,
                                                  Level world, CheckoutTarget target,
                                                  LvcSemanticScanResult scan,
                                                  List<BlockPos> furnaceXpCleanupCandidates)
```

### Description
Decides whether the remote checkout may proceed. It first rejects a scan with unloaded tracked chunks through `LvcGuiMessages.showUnloadedTrackedChunks`; then, when the scan is not clean or `LvcGitBranchOps.hasUncommittedChanges` reports a dirty repository, it releases the handle, logs the chunk counts, and opens the unsaved-changes notice. Only a clean scan and clean working tree reach `openRemoteCheckoutConfirm`. An exception releases the handle, restores the dropdown and reports `gitmatica.error.lvc_project.checkout_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller refreshed by the callbacks. |
| `handle` | [`LvcOperationHandle`](../task/LvcOperationHandle.md) | Handle released on every early return and on failure. |
| `world` | `Level` | Client level the scan read from; forwarded to the confirmation. |
| `target` | `CheckoutTarget` | Immutable checkout description used for abort/error naming. |
| `scan` | [`LvcSemanticScanResult`](../semantic/LvcSemanticScanResult.md) | Completed scan of the tracked site against the current world. |
| `furnaceXpCleanupCandidates` | `List<BlockPos>` | Furnace positions whose stored XP should be cleared by the remote apply. |

### Returns
`void`

---

## handleCheckoutPreflight

### Signature
```java
private static void handleCheckoutPreflight(GuiLvcProjectController controller, LvcOperationHandle handle,
                                            CheckoutTarget target,
                                            LvcSemanticCheckoutTask.PreflightResult result)
```

### Description
Processes the direct-world preflight result after logging the commit, branch, dirty flag and both diff summaries. When `result.hasUncommittedChanges()` is true (a dirty repository or differences between the current world and the current commit), it closes the prepared checkout, releases the handle, restores the dropdown and shows the unsaved-changes notice. Otherwise it hands `result.prepared()` to `openCheckoutConfirm`; differences between the world and the target commit are expected and do not block.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller notified about unsaved changes. |
| `handle` | [`LvcOperationHandle`](../task/LvcOperationHandle.md) | Handle released on the unsaved-changes path. |
| `target` | `CheckoutTarget` | Immutable checkout description used for abort/error naming. |
| `result` | `LvcSemanticCheckoutTask.PreflightResult` | Preflight outcome owning the prepared checkout and diff summaries. |

### Returns
`void`

---

## rejectAlreadyLoaded

### Signature
```java
private static boolean rejectAlreadyLoaded(GuiLvcProjectController controller, LvcOperationHandle handle,
                                           CheckoutTarget target) throws IOException
```

### Description
Returns `false` when the target commit (or, for a branch switch, the same commit on that branch) is not already loaded. Otherwise it releases the handle, restores the dropdown when needed, calls `controller.showAlreadyAtVersion(target.commitId())` and returns `true` so the caller stops.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller queried through `isVersionAlreadyLoaded` / `isBranchAlreadyLoaded`. |
| `handle` | [`LvcOperationHandle`](../task/LvcOperationHandle.md) | Handle released when the checkout is refused. |
| `target` | `CheckoutTarget` | Immutable checkout description whose `isAlreadyLoaded` decides the result. |

### Returns
`boolean` - `true` when the checkout was refused as already loaded, `false` when it may proceed.

---

## openCheckoutConfirm

### Signature
```java
private static void openCheckoutConfirm(GuiLvcProjectController controller, LvcOperationHandle handle,
                                        LvcSemanticCheckoutTask.PreparedCheckout prepared, CheckoutTarget target)
```

### Description
Shows the checkout warning dialog, or skips it entirely when `LvcConfigs.Generic.SHOW_CHECKOUT_WARNING` is off, in which case `schedulePreparedCheckout` runs immediately. The dialog is parented to `LvcOperationCoordinator.confirmParent`, uses the `confirm_checkout` title and message keys and receives `target.taskName()` for logging; confirming schedules the prepared checkout, while cancelling closes the prepared checkout, releases the handle and restores the dropdown.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller supplying the parent screen and GUI state. |
| `handle` | [`LvcOperationHandle`](../task/LvcOperationHandle.md) | Handle carried into the apply task or released on cancel. |
| `prepared` | `LvcSemanticCheckoutTask.PreparedCheckout` | Open preflight result with the JGit handles and manifest data. |
| `target` | `CheckoutTarget` | Immutable checkout description used for display and journal naming. |

### Returns
`void`

---

## openRemoteCheckoutConfirm

### Signature
```java
private static void openRemoteCheckoutConfirm(GuiLvcProjectController controller, LvcOperationHandle handle,
                                              Level world, CheckoutTarget target,
                                              List<BlockPos> furnaceXpCleanupCandidates)
```

### Description
Remote counterpart of `openCheckoutConfirm`: with the warning disabled it schedules the remote apply immediately, otherwise it opens the same confirmation dialog. Confirming calls `scheduleRemoteCheckout`; cancelling releases the handle and restores the dropdown.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller supplying the parent screen and GUI state. |
| `handle` | [`LvcOperationHandle`](../task/LvcOperationHandle.md) | Handle carried into the remote task or released on cancel. |
| `world` | `Level` | Client level the remote apply task will run against. |
| `target` | `CheckoutTarget` | Immutable checkout description used for display and task naming. |
| `furnaceXpCleanupCandidates` | `List<BlockPos>` | Furnace positions passed through to the remote apply request. |

### Returns
`void`

---

## schedulePreparedCheckout

### Signature
```java
private static void schedulePreparedCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                             LvcSemanticCheckoutTask.PreparedCheckout prepared,
                                             CheckoutTarget target)
```

### Description
Removes the tracking overlay and wraps `prepared` in an `LvcSemanticCheckoutTask.Apply` carrying `target.branchName()` through the four-argument `Apply` constructor. On success the callbacks reload the overlay, call `target.reattachIfNeeded`, reinitialize the GUI and show the success message with the restored region count; failure restores the dropdown and reports the error as possibly needing recovery; abort restores the dropdown and shows `gitmatica.message.lvc_project.task_aborted`. The task is scheduled for `prepared.world()`, so an integrated-server world goes to the server scheduler; if construction throws, the prepared checkout is closed, the handle released and the error reported.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller whose overlay and GUI are refreshed. |
| `handle` | [`LvcOperationHandle`](../task/LvcOperationHandle.md) | Handle owned by the apply task until it completes. |
| `prepared` | `LvcSemanticCheckoutTask.PreparedCheckout` | Preflight result whose JGit objects are consumed by the apply task. |
| `target` | `CheckoutTarget` | Immutable checkout description supplying branch name, naming and success text. |

### Returns
`void`

---

## scheduleRemoteCheckout

### Signature
```java
private static void scheduleRemoteCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                           Level world, CheckoutTarget target,
                                           List<BlockPos> furnaceXpCleanupCandidates)
```

### Description
Removes the tracking overlay and builds an `LvcRemoteServerApplyTask.checkout` for the target commit, optional branch and furnace XP cleanup candidates, then schedules it on the client scheduler. Its callbacks match `schedulePreparedCheckout` and additionally show `gitmatica.message.lvc_project.lossy_command_apply` when the result is lossy. Construction or scheduling failures release the handle, restore the dropdown and report `gitmatica.error.lvc_project.checkout_failed`; the overlay is not reloaded on that failure path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Project screen controller whose overlay and GUI are refreshed. |
| `handle` | [`LvcOperationHandle`](../task/LvcOperationHandle.md) | Handle owned by the remote apply task until it completes. |
| `world` | `Level` | Client level the remote apply task runs against. |
| `target` | `CheckoutTarget` | Immutable checkout description supplying commit id, branch name and success text. |
| `furnaceXpCleanupCandidates` | `List<BlockPos>` | Furnace positions whose stored XP the remote apply should clear. |

### Returns
`void`

---

## showLossyRemoteWarning

### Signature
```java
private static void showLossyRemoteWarning(LvcRemoteServerApplyTask.Result result)
```

### Description
Shows `gitmatica.message.lvc_project.lossy_command_apply` as a `WARNING` when `result.lossy()` is true, telling the user that a command-based backend could not reproduce the stored state exactly.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `result` | `LvcRemoteServerApplyTask.Result` | Completed remote apply result; never null on the success callback. |

### Returns
`void`

---

## CheckoutTarget (Nested Record)

### Signature
```java
private record CheckoutTarget(String commitId, String displayName, @Nullable String branchName, boolean branchSwitch)
```

### Description
Private immutable carrier that lets one workflow serve both a version checkout and a branch checkout; `branchSwitch` selects the operation name, friendly-error operation, success message and whether the dropdown must be re-synchronized. `commit(LvcCommitInfo)` builds the version form from `commit.id()` and `commit.shortId()` with a null branch, while `branch(String, String)` uses the branch name for both the display name and the branch component. The helper methods are `taskName()` (returns `"LVC Checkout Branch"` or `"LVC Checkout"`), `operation()` (`Operation.CHECKOUT_BRANCH` or `Operation.CHECKOUT`), `isAlreadyLoaded(GuiLvcProjectController)` (delegates to `controller.isBranchAlreadyLoaded` or `controller.isVersionAlreadyLoaded`), `reattachIfNeeded` (a no-op returning `true` for branch switches, otherwise `LvcGitBranchOps.reattachHeadToBranchIfAtTip` on `controller.gui.checkoutBranchName`), `showSuccess(int)` (the `checked_out_branch` or `checked_out` message with the display name and region count text), and `syncBranchDropdownIfNeeded` (calls `controller.gui.syncBranchDropdownSelection()` only for branch switches).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Full commit id to restore; also the already-loaded comparison key. |
| `displayName` | `String` | Short commit id or branch name shown in success messages. |
| `branchName` | `String` | Branch to check out, or null for a detached commit checkout; annotated `@Nullable`. |
| `branchSwitch` | `boolean` | `true` for a branch checkout, `false` for a version checkout. |

### Returns
`CheckoutTarget` instance.

---

## See Also

- **Software Detailed Design:** [LvcCheckoutWorkflow_SDD.md](./LvcCheckoutWorkflow_SDD.md)
