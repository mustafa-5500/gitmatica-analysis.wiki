# LvcVersionDeleteWorkflow

> **Software Detailed Documentation:** [LvcVersionDeleteWorkflow_SDD.md](./LvcVersionDeleteWorkflow_SDD.md)  
> **Source File:** [LvcVersionDeleteWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcVersionDeleteWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcVersionDeleteWorkflow (Constructor)](#lvcversiondeleteworkflow-constructor)
- [prompt](#prompt)
- [promptLatest](#promptlatest)
- [keepChanges](#keepchanges)
- [deleteChanges](#deletechanges)
- [scheduleRemoteDelete](#scheduleremotedelete)
- [isLatestDeletableCommit](#islatestdeletablecommit)
- [refreshAfterDelete](#refreshafterdelete)
- [showLossyRemoteApplyWarning](#showlossyremoteapplywarning)
- [See Also](#see-also)


## Usage

`LvcVersionDeleteWorkflow` implements "delete the latest version": it drops the newest commit from the current branch and either keeps the working tree (a mixed reset) or restores the world to the parent commit as well (a hard reset plus semantic restore). [`GuiLvcProjectController`](./GuiLvcProjectController.md) forwards `promptDeleteLatestVersion(commit)` and `promptDeleteLatestVersion()` to `prompt` and `promptLatest`; only a commit that is the current branch tip and has at least one parent is deletable. The class is a package-private static utility, never instantiated, and every method runs on the client thread because it opens screens, reads `Minecraft.getInstance().level` and schedules Litematica tasks.

Callers must satisfy two preconditions: the repository must not be on a detached HEAD (checked through `controller.gui.detachedHead` and `gui.history`), and no other LVC operation may be active. `deleteChanges` additionally requires a client world, because a world restore is involved.

---

## Decomposition Diagram

Function-level call decomposition for `LvcVersionDeleteWorkflow.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `OPERATION_NAME` (`String`)  -  Constant `"LVC Delete Version"`; used as the task display name, the `LvcTaskRegistry` slot name and the argument of the `gitmatica.message.lvc_project.task_aborted` message. Private, `static`, `final`.

---

## LvcVersionDeleteWorkflow (Constructor)

### Signature
```java
private LvcVersionDeleteWorkflow()
```

### Description
Private no-op constructor that prevents instantiation of this static workflow holder.

### Parameters
None.

### Returns
`LvcVersionDeleteWorkflow` instance.

---

## prompt

### Signature
```java
static void prompt(GuiLvcProjectController controller, LvcCommitInfo commit)
```

### Description
Validates and then opens `GuiLvcDeleteVersionDialog`. It returns immediately when `controller.promptPendingInterruptedOperationIfNeeded()` reports a pending interrupted operation, when another operation is active (`gitmatica.error.lvc_project.operation_running`), or when `isLatestDeletableCommit` rejects the commit (`gitmatica.error.lvc_project.delete_version_not_latest`). On success it blurs the branch overlay inputs and opens the dialog with the keep-changes, delete-changes and cancel callbacks.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller supplying the repository directory, GUI state and dialog parent. |
| `commit` | `LvcCommitInfo` | Candidate commit; must be the tip of the current branch and not `null`. |

### Returns
`void`

---

## promptLatest

### Signature
```java
static void promptLatest(GuiLvcProjectController controller)
```

### Description
Resolves the latest commit before prompting: it re-reads `controller.gui.history` from `LvcGitHistoryOps.listCommits`, reports `gitmatica.error.lvc_project.delete_version_not_latest` when the history is empty, and otherwise calls `prompt` with `history.get(0)`. Any exception from the history read is reported as `gitmatica.error.lvc_project.delete_version_failed` for `Operation.DELETE_VERSION`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller; its `gui.history` list is overwritten with the freshly read commits. |

### Returns
`void`

---

## keepChanges

### Signature
```java
private static void keepChanges(GuiLvcProjectController controller, LvcCommitInfo commit)
```

### Description
"Keep changes" branch of the delete dialog. It re-checks `LvcTaskRegistry.hasActiveOperation()` (reporting `operation_running`), calls `LvcGitUndoOps.undoLatestCommitKeepChanges` — a mixed reset to the parent commit that leaves the working tree untouched — then refreshes the GUI and shows `gitmatica.message.lvc_project.deleted_version_keep_changes` with `result.shortCommitId()`. Failures are reported as `gitmatica.error.lvc_project.delete_version_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Controller used for the post-reset refresh and messages. |
| `commit` | `LvcCommitInfo` | Commit being deleted; only its id is logged, the reset targets the repository HEAD. |

### Returns
`void`

---

## deleteChanges

### Signature
```java
private static void deleteChanges(GuiLvcProjectController controller, LvcCommitInfo commit)
```

### Description
"Delete changes" branch of the delete dialog, which also restores the world to the parent commit. It requires a client world (`gitmatica.error.lvc_project.no_world`) and acquires the `"LVC Delete Version"` handle; non-`DIRECT` worlds are delegated to `scheduleRemoteDelete`. For a `DIRECT` world it resolves the semantic restore world, calls `LvcSemanticCheckoutTask.prepareLatestCommitDelete`, rejects a missing local branch with `IllegalStateException("LVC repository is not on a local branch")`, removes the tracking overlay and schedules a `LvcSemanticCheckoutTask.Apply` configured with `resetTargetBranchToCommit = true` and `LvcOperationJournal.Operation.DELETE_VERSION`. On any exception the prepared checkout is closed, the handle is released and `gitmatica.error.lvc_project.delete_version_failed` is shown.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller supplying the repository directory and overlay/GUI hooks. |
| `commit` | `LvcCommitInfo` | Commit being deleted; its `shortId()` is reported in the success message. |

### Returns
`void`

---

## scheduleRemoteDelete

### Signature
```java
private static void scheduleRemoteDelete(GuiLvcProjectController controller, LvcOperationHandle handle,
                                         Level restoreWorld, LvcCommitInfo commit) throws Exception
```

### Description
Remote-backend variant of the delete. It reads `LvcGitUndoOps.latestCommitUndoTarget` to obtain the branch name and the parent commit id, throws `IllegalStateException("LVC repository is not on a local branch")` when the branch name is null or blank, removes the tracking overlay and schedules `LvcRemoteServerApplyTask.deleteVersion` with the parent commit as the reset target. Success refreshes the GUI, shows `gitmatica.message.lvc_project.deleted_version_delete_changes` with the short commit id and region count, then warns through `showLossyRemoteApplyWarning`; the abort callback shows `gitmatica.message.lvc_project.task_aborted`. The method is invoked directly (not through a dialog callback), so a thrown exception propagates to `deleteChanges` for cleanup.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Controller used for refresh, overlay removal and messages. |
| `handle` | `LvcOperationHandle` | Handle acquired by `deleteChanges`; ownership passes to the scheduled task. |
| `restoreWorld` | `Level` | Client world handed to the remote apply task. |
| `commit` | `LvcCommitInfo` | Commit being deleted, used for the success message and the debug log. |

### Returns
`void`

---

## isLatestDeletableCommit

### Signature
```java
private static boolean isLatestDeletableCommit(GuiLvcProjectController controller, LvcCommitInfo commit)
```

### Description
The gate that limits deletion to the newest version of the current branch. It returns `true` only when `commit` is non-null, the repository is not on a detached HEAD, `controller.gui.history` holds more than one entry, and the first history entry's id equals the commit id — so a single-commit repository, a detached checkout and any commit that is not the branch tip are all rejected.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Controller whose `gui.detachedHead` and `gui.history` are inspected. |
| `commit` | `LvcCommitInfo` | Candidate commit; may be `null`, in which case the result is `false`. |

### Returns
`true` when the commit is the tip of an attached branch that has a parent; `false` otherwise.

---

## refreshAfterDelete

### Signature
```java
private static void refreshAfterDelete(GuiLvcProjectController controller)
```

### Description
Re-synchronises the project GUI after Git state changed: it calls `refreshRepositoryState`, `gui.refreshHistory`, `gui.syncBranchDropdownSelection` and `gui.updateTitle`. It then reloads the tracking overlay when a client level is available (`controller.loadTrackingOverlay()`) or, in the main menu with no world, only focuses the overlay (`controller.focusTrackingOverlay()`) so the tracking marker is not forced through the task scheduler without a world.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Controller whose repository state, history, branch dropdown and overlay are refreshed. |

### Returns
`void`

---

## showLossyRemoteApplyWarning

### Signature
```java
private static void showLossyRemoteApplyWarning(LvcRemoteServerApplyTask.Result result)
```

### Description
Shows `gitmatica.message.lvc_project.lossy_command_apply` as a `WARNING` when `result.lossy()` is `true`, signalling that the remote backend could not apply the change exactly. It is a no-op otherwise.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `result` | `LvcRemoteServerApplyTask.Result` | Completed remote apply result; `lossy()` reflects `LvcWorldBackend.lossy()`. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcVersionDeleteWorkflow_SDD.md](./LvcVersionDeleteWorkflow_SDD.md)
