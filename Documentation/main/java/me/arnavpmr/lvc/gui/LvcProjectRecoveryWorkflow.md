# LvcProjectRecoveryWorkflow

> **Software Detailed Documentation:** [LvcProjectRecoveryWorkflow_SDD.md](./LvcProjectRecoveryWorkflow_SDD.md)  
> **Source File:** [LvcProjectRecoveryWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcProjectRecoveryWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcProjectRecoveryWorkflow (Constructor)](#lvcprojectrecoveryworkflow-constructor)
- [recoverInterruptedOperation](#recoverinterruptedoperation)
- [promptPendingInterruptedOperation](#promptpendinginterruptedoperation)
- [isWorldMutatingRecoveryOperation](#isworldmutatingrecoveryoperation)
- [restartInterruptedOperation](#restartinterruptedoperation)
- [abortInterruptedOperation](#abortinterruptedoperation)
- [abortInterruptedCheckout](#abortinterruptedcheckout)
- [abortInterruptedDeleteVersion](#abortinterrupteddeleteversion)
- [abortInterruptedMerge](#abortinterruptedmerge)
- [cancelInterruptedOperationPrompt](#cancelinterruptedoperationprompt)
- [cleanupInterruptedOperationData](#cleanupinterruptedoperationdata)
- [restartInterruptedMergeGitIfNeeded](#restartinterruptedmergegitifneeded)
- [mergeRecoveryRestoreCommit](#mergerecoveryrestorecommit)
- [recoveryRestoreWorld](#recoveryrestoreworld)
- [recoveryBranchForCommit](#recoverybranchforcommit)
- [isMergeRollbackJournal](#ismergerollbackjournal)
- [resetMergeTargetBranchForRollback](#resetmergetargetbranchforrollback)
- [commitIdsMatch](#commitidsmatch)
- [cleanupInterruptedMergeGitState](#cleanupinterruptedmergegitstate)
- [mergeHeadStillAtPreviousHead](#mergeheadstillatprevioushead)
- [openInterruptedOperationCancelledDialog](#openinterruptedoperationcancelleddialog)
- [openInterruptedRestorelessOperationAbortedDialog](#openinterruptedrestorelessoperationaborteddialog)
- [shortOperationName](#shortoperationname)
- [openRecoveryDataUnreadableDialog](#openrecoverydataunreadabledialog)
- [scheduleRecoveryCheckout (default message)](#schedulerecoverycheckout-default-message)
- [scheduleRecoveryCheckout (previous state)](#schedulerecoverycheckout-previous-state)
- [scheduleRecoveryCheckout (journal restore)](#schedulerecoverycheckout-journal-restore)
- [scheduleRemoteRecoveryCheckout](#scheduleremoterecoverycheckout)
- [requireRecoveryTargetBranch](#requirerecoverytargetbranch)
- [remoteRecoveryCallbacks](#remoterecoverycallbacks)
- [schedulePreparedRecoveryCheckout](#schedulepreparedrecoverycheckout)
- [scheduleRecoveryDiscard (default message)](#schedulerecoverydiscard-default-message)
- [scheduleRecoveryDiscard (custom message)](#schedulerecoverydiscard-custom-message)
- [showLossyRemoteWarning](#showlossyremotewarning)
- [scheduleRecoveryMergeRestore](#schedulerecoverymergerestore)
- [scheduleRemoteRecoveryMergeRestore](#scheduleremoterecoverymergerestore)
- [See Also](#see-also)


## Usage

`LvcProjectRecoveryWorkflow` drives recovery of an operation that was interrupted while a project repository was open. `GuiLvcProjectController` calls `recoverInterruptedOperation` when a project screen is first opened (`loadInitialTrackingOverlay`) or before a hotkey action (`prepareHotkeyAction`); when the journal names a world-mutating operation the entry is kept pending and `promptPendingInterruptedOperation` later opens `GuiLvcRecoveryDialog` with restart, abort and cancel callbacks. Every method is static and the class is never instantiated; calls happen on the client thread because the workflow opens screens and reads `Minecraft.getInstance().level`. Callers must honor the boolean result of `recoverInterruptedOperation`: `true` means the current screen-opening flow should stop.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectRecoveryWorkflow.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcProjectRecoveryWorkflow.java
skinparam packageStyle rectangle

rectangle "LvcProjectRecoveryWorkflow.java" <<FileLevel>> as file_LvcProjectRecoveryWorkflow {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectRecoveryWorkflow {
    component "LvcProjectRecoveryWorkflow.java::<b>LvcProjectRecoveryWorkflow()</b>" <<FunctionLevel>> as m_1
    component "LvcProjectRecoveryWorkflow.java::<b>abortInterruptedCheckout()</b>" <<FunctionLevel>> as m_2
    component "LvcProjectRecoveryWorkflow.java::<b>abortInterruptedDeleteVersion()</b>" <<FunctionLevel>> as m_3
    component "LvcProjectRecoveryWorkflow.java::<b>abortInterruptedMerge()</b>" <<FunctionLevel>> as m_4
    component "LvcProjectRecoveryWorkflow.java::<b>abortInterruptedOperation()</b>" <<FunctionLevel>> as m_5
    component "LvcProjectRecoveryWorkflow.java::<b>cancelInterruptedOperationPrompt()</b>" <<FunctionLevel>> as m_6
    component "LvcProjectRecoveryWorkflow.java::<b>cleanupInterruptedMergeGitState()</b>" <<FunctionLevel>> as m_7
    component "LvcProjectRecoveryWorkflow.java::<b>cleanupInterruptedOperationData()</b>" <<FunctionLevel>> as m_8
    component "LvcProjectRecoveryWorkflow.java::<b>commitIdsMatch()</b>" <<FunctionLevel>> as m_9
    component "LvcProjectRecoveryWorkflow.java::<b>isMergeRollbackJournal()</b>" <<FunctionLevel>> as m_10
    component "LvcProjectRecoveryWorkflow.java::<b>isWorldMutatingRecoveryOperation()</b>" <<FunctionLevel>> as m_11
    component "LvcProjectRecoveryWorkflow.java::<b>mergeHeadStillAtPreviousHead()</b>" <<FunctionLevel>> as m_12
    component "LvcProjectRecoveryWorkflow.java::<b>mergeRecoveryRestoreCommit()</b>" <<FunctionLevel>> as m_13
    component "LvcProjectRecoveryWorkflow.java::<b>openInterruptedOperationCancelledDialog()</b>" <<FunctionLevel>> as m_14
    component "LvcProjectRecoveryWorkflow.java::<b>openInterruptedRestorelessOperationAbortedDialog()</b>" <<FunctionLevel>> as m_15
    component "LvcProjectRecoveryWorkflow.java::<b>openRecoveryDataUnreadableDialog()</b>" <<FunctionLevel>> as m_16
    component "LvcProjectRecoveryWorkflow.java::<b>promptPendingInterruptedOperation()</b>" <<FunctionLevel>> as m_17
    component "LvcProjectRecoveryWorkflow.java::<b>recoverInterruptedOperation()</b>" <<FunctionLevel>> as m_18
    component "LvcProjectRecoveryWorkflow.java::<b>recoveryBranchForCommit()</b>" <<FunctionLevel>> as m_19
    component "LvcProjectRecoveryWorkflow.java::<b>recoveryRestoreWorld()</b>" <<FunctionLevel>> as m_20
    component "LvcProjectRecoveryWorkflow.java::<b>remoteRecoveryCallbacks()</b>" <<FunctionLevel>> as m_21
    component "LvcProjectRecoveryWorkflow.java::<b>requireRecoveryTargetBranch()</b>" <<FunctionLevel>> as m_22
    component "LvcProjectRecoveryWorkflow.java::<b>resetMergeTargetBranchForRollback()</b>" <<FunctionLevel>> as m_23
    component "LvcProjectRecoveryWorkflow.java::<b>restartInterruptedMergeGitIfNeeded()</b>" <<FunctionLevel>> as m_24
    component "LvcProjectRecoveryWorkflow.java::<b>restartInterruptedOperation()</b>" <<FunctionLevel>> as m_25
    component "LvcProjectRecoveryWorkflow.java::<b>schedulePreparedRecoveryCheckout()</b>" <<FunctionLevel>> as m_26
    component "LvcProjectRecoveryWorkflow.java::<b>scheduleRecoveryCheckout()</b>" <<FunctionLevel>> as m_27
    component "LvcProjectRecoveryWorkflow.java::<b>scheduleRecoveryDiscard()</b>" <<FunctionLevel>> as m_28
    component "LvcProjectRecoveryWorkflow.java::<b>scheduleRecoveryMergeRestore()</b>" <<FunctionLevel>> as m_29
    component "LvcProjectRecoveryWorkflow.java::<b>scheduleRemoteRecoveryCheckout()</b>" <<FunctionLevel>> as m_30
    component "LvcProjectRecoveryWorkflow.java::<b>scheduleRemoteRecoveryMergeRestore()</b>" <<FunctionLevel>> as m_31
    component "LvcProjectRecoveryWorkflow.java::<b>shortOperationName()</b>" <<FunctionLevel>> as m_32
    component "LvcProjectRecoveryWorkflow.java::<b>showLossyRemoteWarning()</b>" <<FunctionLevel>> as m_33
  }
}

cloud "Apply()" as ext_36
cloud "LvcSemanticDiscardTask()" as ext_41
cloud "Preflight()" as ext_40
cloud "acquire()" as ext_4
cloud "checkout()" as ext_43
cloud "checkoutBranchAndResetToCommit()" as ext_32
cloud "clearPendingInterruptedOperation()" as ext_5
cloud "close()" as ext_39
cloud "confirmParent()" as ext_21
cloud "corruptPaths()" as ext_25
cloud "debug()" as ext_1
cloud "delete()" as ext_19
cloud "deleteRecursivelyIfExists()" as ext_16
cloud "deleteVersion()" as ext_42
cloud "displayOperation()" as ext_7
cloud "focusTrackingOverlay()" as ext_11
cloud "getInstance()" as ext_3
cloud "gitLocalDirectory()" as ext_17
cloud "hasUncommittedChanges()" as ext_14
cloud "initGui()" as ext_31
cloud "loadTrackingOverlay()" as ext_30
cloud "localBranchTipCommitId()" as ext_27
cloud "lossy()" as ext_45
cloud "merge()" as ext_44
cloud "mergeBranch()" as ext_33
cloud "of()" as ext_29
cloud "operation()" as ext_13
cloud "quarantineCorruptJournals()" as ext_24
cloud "read()" as ext_22
cloud "release()" as ext_8
cloud "removeTrackingOverlay()" as ext_35
cloud "resetWorkingTreeToHead()" as ext_15
cloud "resolve()" as ext_18
cloud "resolveHead()" as ext_20
cloud "resolveSemanticRestoreWorld()" as ext_28
cloud "scheduleClear()" as ext_34
cloud "scheduleForWorld()" as ext_37
cloud "setPendingInterruptedOperation()" as ext_23
cloud "show()" as ext_2
cloud "showTaskError()" as ext_9
cloud "warn()" as ext_26
cloud "world()" as ext_38
cloud "write()" as ext_12
cloud "writeCheckout()" as ext_6
cloud "writeDeleteVersion()" as ext_10

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 <--> m_20
m_2 <--> m_19
m_2 --> m_8
m_2 --> ext_5
m_2 --> ext_6
m_2 --> m_27
m_2 --> ext_7
m_2 --> ext_8
m_2 --> ext_9
m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 <--> m_20
m_3 --> m_8
m_3 --> ext_5
m_3 --> ext_10
m_3 --> m_27
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_9
m_4 --> ext_1
m_4 <--> m_12
m_4 --> m_7
m_4 --> m_8
m_4 --> ext_5
m_4 --> ext_11
m_4 --> ext_2
m_4 --> ext_7
m_4 --> ext_9
m_4 --> ext_3
m_4 --> ext_4
m_4 <--> m_20
m_4 --> ext_12
m_4 --> m_23
m_4 --> m_29
m_4 --> ext_8
m_5 --> m_2
m_5 --> m_4
m_5 --> m_3
m_5 --> ext_1
m_5 --> ext_13
m_5 --> m_7
m_5 --> m_8
m_5 --> ext_5
m_5 --> ext_11
m_5 --> m_15
m_5 --> ext_9
m_6 --> ext_1
m_6 --> ext_13
m_7 <--> m_12
m_7 --> ext_14
m_7 --> ext_15
m_7 --> ext_1
m_8 --> ext_16
m_8 --> ext_17
m_8 --> ext_18
m_8 --> ext_19
m_10 <--> m_9
m_12 --> ext_20
m_13 --> ext_20
m_13 <--> m_12
m_14 --> ext_21
m_14 --> ext_7
m_15 --> ext_21
m_15 --> ext_7
m_15 <--> m_32
m_16 --> ext_21
m_17 --> ext_21
m_17 --> m_25
m_17 --> m_5
m_17 --> m_6
m_18 --> ext_22
m_18 --> ext_13
m_18 --> ext_1
m_18 <--> m_11
m_18 --> ext_23
m_18 --> m_8
m_18 --> m_14
m_18 --> ext_24
m_18 --> ext_25
m_18 --> ext_26
m_18 --> m_16
m_18 --> ext_9
m_19 --> ext_27
m_19 <--> m_9
m_19 --> ext_26
m_20 --> ext_18
m_20 --> ext_28
m_21 --> ext_29
m_21 --> ext_30
m_21 --> ext_31
m_21 --> ext_2
m_21 --> m_33
m_21 --> ext_9
m_23 --> ext_32
m_24 <--> m_12
m_24 --> ext_2
m_24 --> m_7
m_24 --> m_8
m_24 --> ext_5
m_24 --> ext_33
m_24 --> ext_7
m_24 --> ext_9
m_25 --> ext_1
m_25 --> ext_13
m_25 --> ext_3
m_25 <--> m_24
m_25 --> ext_2
m_25 --> ext_4
m_25 <--> m_20
m_25 <--> m_13
m_25 --> m_8
m_25 --> ext_5
m_25 --> ext_12
m_25 --> ext_34
m_25 <--> m_19
m_25 --> ext_6
m_25 --> m_27
m_25 --> ext_10
m_25 --> m_28
m_25 <--> m_10
m_25 --> m_23
m_25 --> m_29
m_25 --> ext_8
m_25 --> ext_7
m_25 --> ext_9
m_26 --> ext_35
m_26 --> ext_36
m_26 --> ext_29
m_26 --> ext_30
m_26 --> ext_31
m_26 --> ext_2
m_26 --> ext_9
m_26 --> ext_37
m_26 --> ext_38
m_26 --> ext_39
m_26 --> ext_8
m_27 --> ext_8
m_27 --> ext_2
m_27 --> ext_18
m_27 --> m_30
m_27 --> ext_40
m_27 --> ext_29
m_27 --> m_26
m_27 --> ext_9
m_27 --> ext_37
m_28 --> ext_35
m_28 --> ext_41
m_28 --> ext_29
m_28 --> ext_30
m_28 --> ext_31
m_28 --> ext_2
m_28 --> ext_9
m_28 --> ext_37
m_29 --> ext_18
m_29 --> m_31
m_29 --> ext_35
m_29 --> ext_41
m_29 --> ext_29
m_29 --> ext_30
m_29 --> ext_31
m_29 --> ext_2
m_29 --> ext_9
m_29 --> ext_37
m_30 --> ext_35
m_30 --> ext_42
m_30 <--> m_22
m_30 <--> m_21
m_30 --> ext_43
m_30 --> ext_37
m_30 --> ext_8
m_30 --> ext_9
m_31 --> ext_35
m_31 --> ext_44
m_31 <--> m_21
m_31 --> ext_37
m_31 --> ext_8
m_31 --> ext_9
m_32 --> ext_7
m_33 --> ext_45
m_33 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcProjectRecoveryWorkflow_decomposition_light.puml) · [dark theme](LvcProjectRecoveryWorkflow_decomposition_dark.puml)

---

## LvcProjectRecoveryWorkflow (Constructor)

### Signature
```java
private LvcProjectRecoveryWorkflow()
```

### Description
Private no-op constructor that prevents instantiation; the type is a static workflow holder with no fields or instance state.

### Parameters
None.

### Returns
`LvcProjectRecoveryWorkflow` instance.

---

## recoverInterruptedOperation

### Signature
```java
static boolean recoverInterruptedOperation(GuiLvcProjectController controller)
```

### Description
Reads the operation journal for the controller's repository and decides what the project screen should show. A missing journal returns `false` immediately; world-mutating operations (CHECKOUT, DISCARD, CLEAR, MERGE, DELETE_VERSION) are stored on the controller with `setPendingInterruptedOperation` so a later user action can prompt for them, while INIT, SAVE and UPDATE_AREAS are cancelled by deleting staging data and the journal and opening `GuiLvcNoticeDialog`. A `LvcOperationJournal.CorruptJournalException` quarantines the unreadable files and shows the unreadable-data notice, and any other exception is reported through `LvcGuiMessages.showTaskError(Operation.RECOVERY, ...)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller; its `gui.repositoryDirectory` selects the repository whose journal is read. |

### Returns
`boolean` - `true` only when an unexpected exception escaped and the caller must abort the current flow; `false` when there was no journal, recovery data was quarantined or cancelled, a notice was opened, or a world-mutating operation was left pending.

---

## promptPendingInterruptedOperation

### Signature
```java
static void promptPendingInterruptedOperation(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                              LvcOperationJournal.Operation operation)
```

### Description
Opens `GuiLvcRecoveryDialog` for a pending journal entry, wiring its three buttons to restart (`restartInterruptedOperation`), abort (`abortInterruptedOperation`) and cancel (`cancelInterruptedOperationPrompt`). The dialog is parented to `LvcOperationCoordinator.confirmParent(controller)` and displays the operation name, short target commit, target branch and start time from the entry.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Used to resolve the parent screen and to pass back into the restart/abort actions. |
| `entry` | `LvcOperationJournal.Entry` | Journal record captured earlier by `recoverInterruptedOperation`; must not be null. |
| `operation` | `LvcOperationJournal.Operation` | Parsed operation type from the entry. |

### Returns
`void`

---

## isWorldMutatingRecoveryOperation

### Signature
```java
private static boolean isWorldMutatingRecoveryOperation(LvcOperationJournal.Operation operation)
```

### Description
Classifies an operation as one that may have changed blocks or refs before the process stopped. Exactly CHECKOUT, DISCARD, CLEAR, MERGE and DELETE_VERSION return `true`; INIT, SAVE and UPDATE_AREAS return `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `operation` | `LvcOperationJournal.Operation` | Operation parsed from the journal entry. |

### Returns
`boolean` - `true` for the five world-mutating constants, otherwise `false`.

---

## restartInterruptedOperation

### Signature
```java
private static void restartInterruptedOperation(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                                LvcOperationJournal.Operation operation)
```

### Description
Resumes an interrupted operation from its journal entry. A merge still in the `merge_git` phase with unchanged HEAD is restarted through `LvcMergeWorkflow.mergeBranch`; otherwise the method validates the required journal fields, acquires the `LVC Recovery` handle, resolves the restore world and rewrites the journal with phase `restore` before scheduling the matching task. CHECKOUT and DELETE_VERSION go to `scheduleRecoveryCheckout`, DISCARD to `scheduleRecoveryDiscard`, MERGE to `scheduleRecoveryMergeRestore` (with a branch reset when the restore target is the pre-merge HEAD) and CLEAR to `LvcAreaWorkflow.scheduleClear`; INIT, SAVE and UPDATE_AREAS only release the handle. Failures release the handle and report `gitmatica.error.lvc_project.recovery_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `entry` | `LvcOperationJournal.Entry` | Journal record with target commit/branch and previous state. |
| `operation` | `LvcOperationJournal.Operation` | Parsed operation type from the entry. |

### Returns
`void`

---

## abortInterruptedOperation

### Signature
```java
private static void abortInterruptedOperation(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                              LvcOperationJournal.Operation operation)
```

### Description
Dispatches the user's abort choice to the operation-specific path for CHECKOUT, DELETE_VERSION and MERGE. For CLEAR, DISCARD and every other operation it clears merge git state, deletes staging data and the journal, clears the pending entry, focuses the tracking overlay and shows an amber `GuiLvcNoticeDialog` with `gitmatica.gui.message.lvc_project.recovery_aborted_no_world_changes`. Exceptions surface as recovery failures.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `entry` | `LvcOperationJournal.Entry` | Journal record being aborted. |
| `operation` | `LvcOperationJournal.Operation` | Parsed operation type from the entry. |

### Returns
`void`

---

## abortInterruptedCheckout

### Signature
```java
private static void abortInterruptedCheckout(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                             LvcOperationJournal.Operation operation)
```

### Description
Rolls an interrupted checkout back to `previousHead` and, when its tip still matches that commit, to `previousBranch`. It requires `previousHead`, a non-null client world and a free operation handle, then clears staging data, writes a `restore`-phase CHECKOUT journal for the rollback commit and schedules a recovery checkout with `gitmatica.message.lvc_project.recovery_aborted`. A missing rollback version refuses with a message telling the user to restart recovery instead.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `entry` | `LvcOperationJournal.Entry` | Checkout journal record whose `previousHead`/`previousBranch` define the rollback target. |
| `operation` | `LvcOperationJournal.Operation` | Operation being aborted, used for display text. |

### Returns
`void`

---

## abortInterruptedDeleteVersion

### Signature
```java
private static void abortInterruptedDeleteVersion(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                                  LvcOperationJournal.Operation operation)
```

### Description
Rolls an interrupted delete-version back to the trimmed `previousHead` and `previousBranch`, both of which are required. It clears staging data, rewrites a `restore`-phase DELETE_VERSION journal, then schedules a recovery checkout with the target-branch reset enabled, display name `LVC Delete Version` and the `recovery_aborted` message. Missing rollback fields, a missing world or a busy handle abort with an error message.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `entry` | `LvcOperationJournal.Entry` | Delete-version journal record supplying the rollback commit and branch. |
| `operation` | `LvcOperationJournal.Operation` | Operation being aborted, used for display text. |

### Returns
`void`

---

## abortInterruptedMerge

### Signature
```java
private static void abortInterruptedMerge(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                          LvcOperationJournal.Operation operation)
```

### Description
Rolls an interrupted merge back. When the journal is still in `merge_git` and HEAD equals `previousHead`, it only discards the merge's git state, cleans the journal and reports `recovery_aborted` without touching the world; otherwise it requires `previousHead` and `targetBranch`, writes a `restore`-phase MERGE journal, resets the target branch to the rollback commit with `LvcGitBranchOps.checkoutBranchAndResetToCommit` and schedules the semantic or remote merge restore. `sourceBranch` is optional and normalized to null when blank.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `entry` | `LvcOperationJournal.Entry` | Merge journal record supplying target/source branches and the previous head. |
| `operation` | `LvcOperationJournal.Operation` | Operation being aborted, used for display text. |

### Returns
`void`

---

## cancelInterruptedOperationPrompt

### Signature
```java
private static void cancelInterruptedOperationPrompt(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                                    LvcOperationJournal.Operation operation)
```

### Description
Records the cancelled prompt in the debug log only. No journal, world or GUI state is changed, so the pending entry stays on the controller and the prompt reappears the next time an action checks for it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller, read for its repository directory in the log line. |
| `entry` | `LvcOperationJournal.Entry` | Journal record whose operation and phase are logged. |
| `operation` | `LvcOperationJournal.Operation` | Parsed operation type from the entry. |

### Returns
`void`

---

## cleanupInterruptedOperationData

### Signature
```java
private static void cleanupInterruptedOperationData(Path repositoryDirectory) throws Exception
```

### Description
Deletes the recovery leftovers for a repository. It removes the staging directory at `LvcOperationJournal.gitLocalDirectory(repositoryDirectory)/lvc-staging` through `LvcChunkStagingStore.deleteRecursivelyIfExists`, then calls `LvcOperationJournal.delete` to remove the journal, its backups and temporary files.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; the `.git` child is used when it exists, otherwise the root itself. |

### Returns
`void`

---

## restartInterruptedMergeGitIfNeeded

### Signature
```java
private static boolean restartInterruptedMergeGitIfNeeded(GuiLvcProjectController controller,
                                                          LvcOperationJournal.Entry entry)
```

### Description
Handles a merge interrupted between its git commit and the world restore. It acts only when the journal phase is `merge_git` and HEAD still equals `previousHead`; it then requires a non-blank `sourceBranch`, discards the merge git state, cleans journal and staging data, clears the pending entry and starts a fresh `LvcMergeWorkflow.mergeBranch`. Missing branch input or an exception is reported as a recovery error.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `entry` | `LvcOperationJournal.Entry` | Merge journal record being restarted. |

### Returns
`boolean` - `true` when the merge was restarted or an error was reported (the caller must stop); `false` when the journal is not in the merge-git phase or HEAD already moved.

---

## mergeRecoveryRestoreCommit

### Signature
```java
private static String mergeRecoveryRestoreCommit(GuiLvcProjectController controller, LvcOperationJournal.Entry entry) throws Exception
```

### Description
Chooses the commit a merge recovery should restore. It returns the journal's `targetCommit` when present; otherwise it resolves repository HEAD with `LvcRepository.resolveHead` and refuses with `IllegalStateException` when HEAD is missing or has not moved past `previousHead`, which means the merge never finished moving refs.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller whose repository is queried. |
| `entry` | `LvcOperationJournal.Entry` | Merge journal record with the optional target commit. |

### Returns
`String` - full commit id to restore; never null when the method returns normally.

---

## recoveryRestoreWorld

### Signature
```java
private static Level recoveryRestoreWorld(Level currentWorld, LvcOperationJournal.Operation operation) throws Exception
```

### Description
Resolves the world recovery tasks should write to. CHECKOUT, DELETE_VERSION and MERGE on a non-`DIRECT` backend keep the current client world because remote apply tasks drive the server via commands; every other combination goes through `LvcWorldAccess.resolveSemanticRestoreWorld`, which throws when no integrated-server world exists.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentWorld` | `Level` | The client world from `Minecraft.getInstance().level`; non-null. |
| `operation` | `LvcOperationJournal.Operation` | Operation being recovered. |

### Returns
`Level` - the world to schedule the recovery task for.

---

## recoveryBranchForCommit

### Signature
```java
@Nullable
private static String recoveryBranchForCommit(Path repositoryDirectory, @Nullable String commitId, @Nullable String branchName)
```

### Description
Reuses the journal branch name only when it still points at the journal commit. Null or blank input yields `null`; otherwise `LvcGitBranchOps.localBranchTipCommitId` is compared with the trimmed commit through `commitIdsMatch`. A tip mismatch or a lookup failure is logged with `LvcDiagnostics.warn` and also yields `null`, so recovery proceeds detached instead of moving an unrelated branch.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root used for the branch-tip lookup. |
| `commitId` | `String` | Journal target commit; null or blank disables branch reuse. |
| `branchName` | `String` | Journal target branch; null or blank disables branch reuse. |

### Returns
`@Nullable String` - the trimmed branch name when its tip matches the commit, otherwise `null`.

---

## isMergeRollbackJournal

### Signature
```java
private static boolean isMergeRollbackJournal(LvcOperationJournal.Entry entry, String restoreCommit)
```

### Description
Reports whether a merge restore target is the pre-merge HEAD, i.e. whether restarting would roll the merge back rather than forward. A null or blank `previousHead` returns `false`; otherwise the comparison tolerates abbreviated ids through `commitIdsMatch`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `LvcOperationJournal.Entry` | Merge journal record carrying `previousHead`. |
| `restoreCommit` | `String` | Commit the recovery intends to restore. |

### Returns
`boolean` - `true` when the restore commit matches `previousHead`.

---

## resetMergeTargetBranchForRollback

### Signature
```java
private static void resetMergeTargetBranchForRollback(Path repositoryDirectory, @Nullable String targetBranch,
                                                      String rollbackCommit) throws Exception
```

### Description
Force-moves a local branch to the rollback commit with `LvcGitBranchOps.checkoutBranchAndResetToCommit`, which checks out the branch and resets it. A null or blank branch name throws `IllegalStateException` so a journal without a target branch cannot silently reset the current branch.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root. |
| `targetBranch` | `String` | Branch to move; null or blank is rejected. |
| `rollbackCommit` | `String` | Commit id the branch should end at. |

### Returns
`void`

---

## commitIdsMatch

### Signature
```java
private static boolean commitIdsMatch(String left, String right)
```

### Description
Compares two commit ids tolerantly: equal strings match, and so do prefix relations in either direction, so a full id and a short id from the journal compare equal. Both arguments must be non-null.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `left` | `String` | First commit id. |
| `right` | `String` | Second commit id. |

### Returns
`boolean` - `true` on equality or when either value is a prefix of the other.

---

## cleanupInterruptedMergeGitState

### Signature
```java
private static void cleanupInterruptedMergeGitState(Path repositoryDirectory, LvcOperationJournal.Entry entry) throws Exception
```

### Description
Resets uncommitted merge results only when the journal is in `merge_git` and HEAD still equals `previousHead`. If `LvcGitBranchOps.hasUncommittedChanges` reports a dirty tree, it calls `resetWorkingTreeToHead` and logs the discarded previous head; otherwise it does nothing.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root. |
| `entry` | `LvcOperationJournal.Entry` | Merge journal record checked for phase and previous head. |

### Returns
`void`

---

## mergeHeadStillAtPreviousHead

### Signature
```java
private static boolean mergeHeadStillAtPreviousHead(Path repositoryDirectory, LvcOperationJournal.Entry entry) throws Exception
```

### Description
Returns whether repository HEAD is still exactly the journal's `previousHead`. A null or blank `previousHead`, or a repository without a resolvable HEAD, returns `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root queried through `LvcRepository.resolveHead`. |
| `entry` | `LvcOperationJournal.Entry` | Journal record carrying `previousHead`. |

### Returns
`boolean` - `true` when the resolved HEAD name equals `previousHead`.

---

## openInterruptedOperationCancelledDialog

### Signature
```java
private static void openInterruptedOperationCancelledDialog(GuiLvcProjectController controller,
                                                            LvcOperationJournal.Operation operation)
```

### Description
Shows a red `GuiLvcNoticeDialog` stating that the interrupted operation was cancelled (`gitmatica.gui.message.lvc_project.interrupted_operation_cancelled`). The dialog is titled `gitmatica.gui.title.lvc_project.operation_cancelled`, uses color `0xFFFF5555` and receives the localized operation name as its only argument.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Used to resolve the parent screen. |
| `operation` | `LvcOperationJournal.Operation` | Operation rendered through `GuiLvcRecoveryDialog.displayOperation`. |

### Returns
`void`

---

## openInterruptedRestorelessOperationAbortedDialog

### Signature
```java
private static void openInterruptedRestorelessOperationAbortedDialog(GuiLvcProjectController controller,
                                                                     LvcOperationJournal.Operation operation)
```

### Description
Shows an amber `GuiLvcNoticeDialog` for an aborted operation that needed no world restore. The message key is `gitmatica.gui.message.lvc_project.recovery_aborted_no_world_changes` with color `0xFFFFAA00`, and it receives three arguments: the localized operation name twice and the short name from `shortOperationName`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Used to resolve the parent screen. |
| `operation` | `LvcOperationJournal.Operation` | Operation rendered through `GuiLvcRecoveryDialog.displayOperation` and `shortOperationName`. |

### Returns
`void`

---

## shortOperationName

### Signature
```java
private static String shortOperationName(LvcOperationJournal.Operation operation)
```

### Description
Maps CLEAR and DISCARD to their short labels `gitmatica.gui.label.lvc_project.operation_short_clear` and `gitmatica.gui.label.lvc_project.operation_short_discard`. Every other operation falls back to the full `GuiLvcRecoveryDialog.displayOperation` name.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `operation` | `LvcOperationJournal.Operation` | Operation to label. |

### Returns
`String` - localized short or full operation name.

---

## openRecoveryDataUnreadableDialog

### Signature
```java
private static void openRecoveryDataUnreadableDialog(GuiLvcProjectController controller)
```

### Description
Shows a red `GuiLvcNoticeDialog` with `gitmatica.gui.message.lvc_project.recovery_data_unreadable` after a corrupt journal was quarantined, so the user learns that the recovery record was unreadable rather than acted on. The title is `gitmatica.gui.title.lvc_project.operation_cancelled` and the color is `0xFFFF5555`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Used to resolve the parent screen. |

### Returns
`void`

---

## scheduleRecoveryCheckout (default message)

### Signature
```java
private static void scheduleRecoveryCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                             Level restoreWorld, String targetCommit, @Nullable String targetBranch)
```

### Description
Convenience overload that schedules a checkout with no rollback state and the `gitmatica.message.lvc_project.recovery_completed` success message. It forwards to the previous-state overload; the current restart and abort paths call the longer overloads directly instead of this one.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `handle` | `LvcOperationHandle` | Acquired `LVC Recovery` operation handle. |
| `restoreWorld` | `Level` | World that should receive the restored blocks. |
| `targetCommit` | `String` | Commit to restore. |
| `targetBranch` | `String` | Branch to reuse when its tip matches the commit; may be null. |

### Returns
`void`

---

## scheduleRecoveryCheckout (previous state)

### Signature
```java
private static void scheduleRecoveryCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                             Level restoreWorld, String targetCommit, @Nullable String targetBranch,
                                             @Nullable String previousHead, @Nullable String previousBranch,
                                             String successMessageKey, Object... successMessageArgs)
```

### Description
Second overload that adds explicit rollback state and a success message to the checkout schedule. It forwards to the full overload with `resetTargetBranchToCommit = false`, journal operation CHECKOUT and display name `LVC Checkout`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `handle` | `LvcOperationHandle` | Acquired operation handle. |
| `restoreWorld` | `Level` | World that should receive the restored blocks. |
| `targetCommit` | `String` | Commit to restore. |
| `targetBranch` | `String` | Branch to reuse when its tip matches the commit; may be null. |
| `previousHead` | `String` | Pre-recovery HEAD to record in the journal; may be null. |
| `previousBranch` | `String` | Pre-recovery branch to record in the journal; may be null. |
| `successMessageKey` | `String` | Translation key shown on task success. |
| `successMessageArgs` | `Object...` | Arguments for `successMessageKey`. |

### Returns
`void`

---

## scheduleRecoveryCheckout (journal restore)

### Signature
```java
private static void scheduleRecoveryCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                             Level restoreWorld, String targetCommit, @Nullable String targetBranch,
                                             @Nullable String previousHead, @Nullable String previousBranch,
                                             boolean resetTargetBranchToCommit,
                                             LvcOperationJournal.Operation journalOperation,
                                             String displayName, String successMessageKey,
                                             Object... successMessageArgs)
```

### Description
Full checkout scheduling method. It rejects a blank target commit after releasing the handle, then picks the remote path when the restore world's backend is not `DIRECT` (`scheduleRemoteRecoveryCheckout`) or builds an `LvcSemanticCheckoutTask.Preflight` for the direct path. Preflight success continues in `schedulePreparedRecoveryCheckout`, which schedules the `LvcSemanticCheckoutTask.Apply` task; preflight failure and abort report through `gitmatica.error.lvc_project.recovery_failed` and `gitmatica.message.lvc_project.task_aborted`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `handle` | `LvcOperationHandle` | Acquired operation handle. |
| `restoreWorld` | `Level` | World that should receive the restored blocks. |
| `targetCommit` | `String` | Commit to restore; blank is rejected. |
| `targetBranch` | `String` | Branch to reuse or move; may be null. |
| `previousHead` | `String` | Pre-recovery HEAD for the journal; may be null. |
| `previousBranch` | `String` | Pre-recovery branch for the journal; may be null. |
| `resetTargetBranchToCommit` | `boolean` | Whether the apply task should hard-reset the target branch to the restored commit. |
| `journalOperation` | `LvcOperationJournal.Operation` | Operation recorded by the apply task's journal. |
| `displayName` | `String` | Task display name used by the apply task and the remote abort message. |
| `successMessageKey` | `String` | Translation key shown on success. |
| `successMessageArgs` | `Object...` | Arguments for `successMessageKey`. |

### Returns
`void`

---

## scheduleRemoteRecoveryCheckout

### Signature
```java
private static void scheduleRemoteRecoveryCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                                   Level restoreWorld, String targetCommit,
                                                   @Nullable String targetBranch,
                                                   LvcOperationJournal.Operation journalOperation,
                                                   String displayName, String successMessageKey,
                                                   Object... successMessageArgs)
```

### Description
Builds a `LvcRemoteServerApplyTask` for a recovery checkout, or a delete-version apply when `journalOperation` is DELETE_VERSION. It removes the tracking overlay, requires a target branch for delete-version through `requireRecoveryTargetBranch`, and schedules the task for the restore world. Construction or scheduling failures release the handle and report `gitmatica.error.lvc_project.recovery_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `handle` | `LvcOperationHandle` | Acquired operation handle. |
| `restoreWorld` | `Level` | Client world the remote apply task will run against. |
| `targetCommit` | `String` | Commit to apply remotely. |
| `targetBranch` | `String` | Target branch; required for delete-version. |
| `journalOperation` | `LvcOperationJournal.Operation` | CHECKOUT or DELETE_VERSION selects the task factory. |
| `displayName` | `String` | Task name used for the abort message. |
| `successMessageKey` | `String` | Translation key shown on success. |
| `successMessageArgs` | `Object...` | Arguments for `successMessageKey`. |

### Returns
`void`

---

## requireRecoveryTargetBranch

### Signature
```java
private static String requireRecoveryTargetBranch(@Nullable String targetBranch)
```

### Description
Validates the target branch needed by a remote delete-version recovery. Blank or null input throws `IllegalStateException("Missing delete-version target branch")`, which the caller converts into a recovery error.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `targetBranch` | `String` | Branch from the journal; null or blank is rejected. |

### Returns
`String` - the original branch name when non-blank.

---

## remoteRecoveryCallbacks

### Signature
```java
private static LvcTaskCallbacks<LvcRemoteServerApplyTask.Result> remoteRecoveryCallbacks(GuiLvcProjectController controller,
                                                                                        String displayName,
                                                                                        String successMessageKey,
                                                                                        Object... successMessageArgs)
```

### Description
Builds the callbacks shared by all remote recovery tasks. Success reloads the tracking overlay, reinitializes the project GUI, shows the supplied success message and warns when the apply was lossy; failure maps to `gitmatica.error.lvc_project.recovery_failed` marked as possibly needing recovery; abort shows `gitmatica.message.lvc_project.task_aborted` with the display name.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller refreshed on success. |
| `displayName` | `String` | Task name used in the abort message. |
| `successMessageKey` | `String` | Translation key shown on success. |
| `successMessageArgs` | `Object...` | Arguments for `successMessageKey`. |

### Returns
`LvcTaskCallbacks<LvcRemoteServerApplyTask.Result>` - success, failure and abort callbacks for a remote apply task.

---

## schedulePreparedRecoveryCheckout

### Signature
```java
private static void schedulePreparedRecoveryCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                                     LvcSemanticCheckoutTask.PreparedCheckout prepared,
                                                     @Nullable String targetBranch,
                                                     @Nullable String previousHead, @Nullable String previousBranch,
                                                     boolean resetTargetBranchToCommit,
                                                     LvcOperationJournal.Operation journalOperation,
                                                     String displayName,
                                                     String successMessageKey, Object... successMessageArgs)
```

### Description
Wraps a prepared `LvcSemanticCheckoutTask.Preflight` result in an `LvcSemanticCheckoutTask.Apply` task carrying the journal operation, display name and rollback overrides, then schedules it for `prepared.world()`. Success reloads the overlay and reinitializes the GUI; failure and abort use the recovery keys. If task construction fails, the method closes the prepared checkout, releases the handle and reports the error.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller refreshed on success. |
| `handle` | `LvcOperationHandle` | Acquired operation handle. |
| `prepared` | `LvcSemanticCheckoutTask.PreparedCheckout` | Preflight result holding opened git objects and the target site. |
| `targetBranch` | `String` | Branch to reuse or move; may be null. |
| `previousHead` | `String` | Pre-recovery HEAD for the journal; may be null. |
| `previousBranch` | `String` | Pre-recovery branch for the journal; may be null. |
| `resetTargetBranchToCommit` | `boolean` | Whether the apply task should hard-reset the target branch. |
| `journalOperation` | `LvcOperationJournal.Operation` | Operation recorded by the apply task's journal. |
| `displayName` | `String` | Task display name. |
| `successMessageKey` | `String` | Translation key shown on success. |
| `successMessageArgs` | `Object...` | Arguments for `successMessageKey`. |

### Returns
`void`

---

## scheduleRecoveryDiscard (default message)

### Signature
```java
private static void scheduleRecoveryDiscard(GuiLvcProjectController controller, LvcOperationHandle handle,
                                            Level restoreWorld, String targetCommit) throws IOException
```

### Description
Convenience overload that schedules an interrupted DISCARD restore with the `gitmatica.message.lvc_project.recovery_completed` success message.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `handle` | `LvcOperationHandle` | Acquired operation handle. |
| `restoreWorld` | `Level` | World to restore the committed state into. |
| `targetCommit` | `String` | Commit whose state replaces the working tree. |

### Returns
`void`

---

## scheduleRecoveryDiscard (custom message)

### Signature
```java
private static void scheduleRecoveryDiscard(GuiLvcProjectController controller, LvcOperationHandle handle,
                                            Level restoreWorld, String targetCommit,
                                            String successMessageKey, Object... successMessageArgs) throws IOException
```

### Description
Removes the tracking overlay, builds an `LvcSemanticDiscardTask` for the target commit with the default display name and DISCARD journal operation, and schedules it for the restore world. Success reloads the overlay, reinitializes the GUI and shows the supplied message; failure and abort use the recovery keys. `IOException` from removing the overlay propagates to the caller.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `handle` | `LvcOperationHandle` | Acquired operation handle. |
| `restoreWorld` | `Level` | World to restore the committed state into. |
| `targetCommit` | `String` | Commit whose state replaces the working tree. |
| `successMessageKey` | `String` | Translation key shown on success. |
| `successMessageArgs` | `Object...` | Arguments for `successMessageKey`. |

### Returns
`void`

---

## showLossyRemoteWarning

### Signature
```java
private static void showLossyRemoteWarning(LvcRemoteServerApplyTask.Result result)
```

### Description
Shows `gitmatica.message.lvc_project.lossy_command_apply` as a warning when a `LvcRemoteServerApplyTask.Result` reports `lossy()`. Command-based remote backends can drop block-entity or entity detail, so the user is told the apply was approximate.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `result` | `LvcRemoteServerApplyTask.Result` | Completed remote apply result. |

### Returns
`void`

---

## scheduleRecoveryMergeRestore

### Signature
```java
private static void scheduleRecoveryMergeRestore(GuiLvcProjectController controller, LvcOperationHandle handle,
                                                 Level restoreWorld, String targetCommit,
                                                 @Nullable String targetBranch, @Nullable String sourceBranch,
                                                 @Nullable String previousHead, String successMessageKey,
                                                 Object... successMessageArgs) throws IOException
```

### Description
Restores the world to a merge's resulting commit. A non-`DIRECT` backend is delegated to `scheduleRemoteRecoveryMergeRestore`; otherwise the method removes the tracking overlay and schedules an `LvcSemanticDiscardTask` configured with display name `LVC Recovery`, journal operation MERGE and the merge's target branch, source branch and previous head, so the journal can still be completed or rolled back. Success reloads the overlay, reinitializes the GUI and shows the supplied message.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `handle` | `LvcOperationHandle` | Acquired operation handle. |
| `restoreWorld` | `Level` | World to restore the merge result into. |
| `targetCommit` | `String` | Commit produced by the merge (or the rollback commit). |
| `targetBranch` | `String` | Merge target branch; may be null. |
| `sourceBranch` | `String` | Merged source branch; may be null. |
| `previousHead` | `String` | Pre-merge HEAD recorded in the journal; may be null. |
| `successMessageKey` | `String` | Translation key shown on success. |
| `successMessageArgs` | `Object...` | Arguments for `successMessageKey`. |

### Returns
`void`

---

## scheduleRemoteRecoveryMergeRestore

### Signature
```java
private static void scheduleRemoteRecoveryMergeRestore(GuiLvcProjectController controller, LvcOperationHandle handle,
                                                       Level restoreWorld, String targetCommit,
                                                       @Nullable String targetBranch, @Nullable String sourceBranch,
                                                       @Nullable String previousHead, String successMessageKey,
                                                       Object... successMessageArgs)
```

### Description
Builds a `LvcRemoteServerApplyTask.merge` for the restore world from the merge's commit, branches and previous head, using `remoteRecoveryCallbacks(controller, "LVC Recovery", ...)`. It removes the tracking overlay first and releases the handle with a recovery error if task construction fails.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and GUI state. |
| `handle` | `LvcOperationHandle` | Acquired operation handle. |
| `restoreWorld` | `Level` | Client world the remote apply task will run against. |
| `targetCommit` | `String` | Commit to apply remotely. |
| `targetBranch` | `String` | Merge target branch; may be null. |
| `sourceBranch` | `String` | Merged source branch; may be null. |
| `previousHead` | `String` | Pre-merge HEAD recorded for rollback; may be null. |
| `successMessageKey` | `String` | Translation key shown on success. |
| `successMessageArgs` | `Object...` | Arguments for `successMessageKey`. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcProjectRecoveryWorkflow_SDD.md](./LvcProjectRecoveryWorkflow_SDD.md)
