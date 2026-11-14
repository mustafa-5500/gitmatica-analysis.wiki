# LvcProjectRecoveryWorkflow — Software Detailed Design

> **API Documentation:** [LvcProjectRecoveryWorkflow.md](./LvcProjectRecoveryWorkflow.md)  
> **Source File:** [LvcProjectRecoveryWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcProjectRecoveryWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `recoverInterruptedOperation()`](#5-recoverinterruptedoperation)
- [6. `promptPendingInterruptedOperation()`](#6-promptpendinginterruptedoperation)
- [7. `isWorldMutatingRecoveryOperation()`](#7-isworldmutatingrecoveryoperation)
- [8. `restartInterruptedOperation()`](#8-restartinterruptedoperation)
- [9. `abortInterruptedOperation()`](#9-abortinterruptedoperation)
- [10. `abortInterruptedCheckout()`](#10-abortinterruptedcheckout)
- [11. `abortInterruptedDeleteVersion()`](#11-abortinterrupteddeleteversion)
- [12. `abortInterruptedMerge()`](#12-abortinterruptedmerge)
- [13. `cancelInterruptedOperationPrompt()`](#13-cancelinterruptedoperationprompt)
- [14. `cleanupInterruptedOperationData()`](#14-cleanupinterruptedoperationdata)
- [15. `restartInterruptedMergeGitIfNeeded()`](#15-restartinterruptedmergegitifneeded)
- [16. `mergeRecoveryRestoreCommit()`](#16-mergerecoveryrestorecommit)
- [17. `recoveryRestoreWorld()`](#17-recoveryrestoreworld)
- [18. `recoveryBranchForCommit()`](#18-recoverybranchforcommit)
- [19. `isMergeRollbackJournal()`](#19-ismergerollbackjournal)
- [20. `resetMergeTargetBranchForRollback()`](#20-resetmergetargetbranchforrollback)
- [21. `commitIdsMatch()`](#21-commitidsmatch)
- [22. `cleanupInterruptedMergeGitState()`](#22-cleanupinterruptedmergegitstate)
- [23. `mergeHeadStillAtPreviousHead()`](#23-mergeheadstillatprevioushead)
- [24. `openInterruptedOperationCancelledDialog()`](#24-openinterruptedoperationcancelleddialog)
- [25. `openInterruptedRestorelessOperationAbortedDialog()`](#25-openinterruptedrestorelessoperationaborteddialog)
- [26. `shortOperationName()`](#26-shortoperationname)
- [27. `openRecoveryDataUnreadableDialog()`](#27-openrecoverydataunreadabledialog)
- [28. `scheduleRecoveryCheckout()` (default message)](#28-schedulerecoverycheckout-default-message)
- [29. `scheduleRecoveryCheckout()` (previous state)](#29-schedulerecoverycheckout-previous-state)
- [30. `scheduleRecoveryCheckout()` (journal restore)](#30-schedulerecoverycheckout-journal-restore)
- [31. `scheduleRemoteRecoveryCheckout()`](#31-scheduleremoterecoverycheckout)
- [32. `requireRecoveryTargetBranch()`](#32-requirerecoverytargetbranch)
- [33. `remoteRecoveryCallbacks()`](#33-remoterecoverycallbacks)
- [34. `schedulePreparedRecoveryCheckout()`](#34-schedulepreparedrecoverycheckout)
- [35. `scheduleRecoveryDiscard()` (default message)](#35-schedulerecoverydiscard-default-message)
- [36. `scheduleRecoveryDiscard()` (custom message)](#36-schedulerecoverydiscard-custom-message)
- [37. `showLossyRemoteWarning()`](#37-showlossyremotewarning)
- [38. `scheduleRecoveryMergeRestore()`](#38-schedulerecoverymergerestore)
- [39. `scheduleRemoteRecoveryMergeRestore()`](#39-scheduleremoterecoverymergerestore)


## Usage

`LvcProjectRecoveryWorkflow` sits between the project screen and the task layer: `GuiLvcProjectController` invokes it when a project opens, and the recovery dialog it opens calls back into it. It runs on the client thread, performs only short synchronous JGit metadata calls (`LvcRepository.resolveHead`, the `LvcGitBranchOps` branch and status helpers) and hands the long block work to Litematica tasks through `LvcTaskScheduling.scheduleForWorld`, which selects the client or server scheduler from the world type. The journal is the only record of what was interrupted; HEAD and working-tree checks are used to decide how to finish a merge, never to guess the journal's contents.

---

## 1. Overview

The class implements the recovery half of the LVC operation-journal protocol. Before a world-mutating operation starts, the task layer writes `lvc-operation.json` through `LvcOperationJournal`; if the game stops mid-operation the journal survives, and this workflow decides on the next project open whether to resume or roll back. `recoverInterruptedOperation` reads the journal, quarantines corrupt files, cancels bookkeeping-only operations (INIT, SAVE, UPDATE_AREAS), and parks the five world-mutating operations on `GuiLvcProjectController` until the user chooses restart or abort in `GuiLvcRecoveryDialog`.

Restart rewrites the journal with phase `restore` (or `clear`/`discard` for those operations) before scheduling the same kind of task the original operation used: `LvcSemanticCheckoutTask` for direct checkouts, `LvcSemanticDiscardTask` for discards and direct merge restores, `LvcAreaWorkflow.scheduleClear` for clears, and `LvcRemoteServerApplyTask` factories when `LvcWorldBackend` is SERVUX or COMMANDS. Abort either restores the world to `previousHead`/`previousBranch` (checkout, delete-version) or only rewrites the git state and journal (merge). Invariants: staging data and the journal are deleted only as part of cancelling or superseding them; a branch label is reused only when its tip still matches the journal commit through `recoveryBranchForCommit`; a merge interrupted in `merge_git` is completed by replaying the merge instead of restoring blocks; and unexpected failures are reported with `Operation.RECOVERY` and a `true` return so the screen-open flow stops rather than continuing on inconsistent state.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectRecoveryWorkflow.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import java.io.IOException;
import java.util.Optional;
import java.nio.file.Path;
import javax.annotation.Nullable;
import net.minecraft.client.Minecraft;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcFriendlyErrors.Operation;
import org.eclipse.jgit.lib.ObjectId;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcOperationJournal;
import me.arnavpmr.lvc.task.LvcRemoteServerApplyTask;
import me.arnavpmr.lvc.task.LvcSemanticCheckoutTask;
import me.arnavpmr.lvc.task.LvcSemanticDiscardTask;
import me.arnavpmr.lvc.task.LvcTaskCallbacks;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
import me.arnavpmr.lvc.task.LvcTaskScheduling;
import me.arnavpmr.lvc.world.LvcWorldAccess;
import me.arnavpmr.lvc.world.LvcWorldBackend;
import me.arnavpmr.lvc.storage.LvcChunkStagingStore;
import me.arnavpmr.lvc.storage.LvcRepository;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.util.StringUtils;
```

- `me.arnavpmr.lvc.git.LvcGitBranchOps`  -  branch-tip lookup for safe branch reuse, dirty-tree checks, working-tree reset and branch reset during merge abort.
- `java.io.IOException`, `java.nio.file.Path`, `java.util.Optional`  -  declared I/O failures, repository paths and operation-handle acquisition.
- `javax.annotation.Nullable`  -  nullable journal fields, overrides and the `recoveryBranchForCommit` result.
- `net.minecraft.client.Minecraft`, `net.minecraft.world.level.Level`  -  the client instance, its current world and the resolved restore world.
- `me.arnavpmr.lvc.LvcDiagnostics`, `me.arnavpmr.lvc.LvcFriendlyErrors.Operation`  -  `debug`/`warn` traces and the `RECOVERY` operation used for friendly error mapping.
- `org.eclipse.jgit.lib.ObjectId`  -  the HEAD object returned by `LvcRepository.resolveHead`.
- `me.arnavpmr.lvc.task.*`  -  journal read/write, operation handles, semantic and remote task construction, callbacks, handle registry and scheduling.
- `me.arnavpmr.lvc.world.*`, `me.arnavpmr.lvc.storage.*`  -  backend detection, authoritative-world resolution, staging cleanup and HEAD lookup.
- `fi.dy.masa.malilib.*`  -  opening dialogs, message types and the translated short operation labels.

---

## 3. Class Declaration

```java
final class LvcProjectRecoveryWorkflow
{
```

`final` and package-private: only the `gui` package can drive recovery, and the private constructor makes it a static utility. It implements no interface and declares no state, so every method is defined by its parameters and the repository on disk.

---

## 4. Constructor

```java
private LvcProjectRecoveryWorkflow()
```

Empty private constructor that suppresses the implicit public one. It performs no work and exists only to make the static utility non-instantiable.

---

## 5. `recoverInterruptedOperation()`

```java
static boolean recoverInterruptedOperation(GuiLvcProjectController controller)
```

Calls `LvcOperationJournal.read` and returns `false` when there is no journal, so the caller can continue opening the project. A journal operation is parsed with `Operation.valueOf` and, for the five world-mutating constants reported by `isWorldMutatingRecoveryOperation`, stored through `controller.setPendingInterruptedOperation` without touching the journal. Bookkeeping operations are cancelled by deleting staging data and the journal and then opening the red cancelled dialog. A `CorruptJournalException` is handled by `LvcOperationJournal.quarantineCorruptJournals` (whose own failure is only logged), the unreadable-data notice and `LvcDiagnostics.warn`; any other exception is mapped to `gitmatica.error.lvc_project.recovery_failed` with `Operation.RECOVERY` and returns `true` so the controller aborts the current flow.

---

## 6. `promptPendingInterruptedOperation()`

```java
static void promptPendingInterruptedOperation(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                              LvcOperationJournal.Operation operation)
```

Builds a `GuiLvcRecoveryDialog` parented to `LvcOperationCoordinator.confirmParent(controller)` and passes three runnables: restart, abort and cancel. The dialog itself enforces a single choice, closes before invoking the selected action and treats Escape as cancel, so this method only assembles the dependency wiring. It is called from `GuiLvcProjectController.promptPendingInterruptedOperationIfNeeded` and leaves the pending entry untouched; the chosen action is responsible for clearing it.

---

## 7. `isWorldMutatingRecoveryOperation()`

```java
private static boolean isWorldMutatingRecoveryOperation(LvcOperationJournal.Operation operation)
```

Returns `true` only for CHECKOUT, DISCARD, CLEAR, MERGE and DELETE_VERSION. These are exactly the operations whose tasks write blocks or move refs after their journal is written, so they can leave the world half-restored. INIT, SAVE and UPDATE_AREAS are metadata-only and can be cancelled safely; keeping the classification in one predicate stops recovery and cancellation from drifting apart.

---

## 8. `restartInterruptedOperation()`

```java
private static void restartInterruptedOperation(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                                LvcOperationJournal.Operation operation)
```

First gives `restartInterruptedMergeGitIfNeeded` a chance to replay a merge that stopped in `merge_git`; if that returns `true` the method stops. CHECKOUT and DELETE_VERSION are then rejected when `targetCommit` is blank, a missing `Minecraft.level` is reported as `recovery_requires_world`, and the `LVC Recovery` handle is acquired through `LvcOperationCoordinator.acquire`. The method resolves `restoreWorld` with `recoveryRestoreWorld` (and the merge restore commit before any journal cleanup), deletes staging data and the journal with `cleanupInterruptedOperationData`, clears the pending entry and writes a fresh journal: CLEAR with phase `clear`, CHECKOUT and DELETE_VERSION through `writeCheckout`/`writeDeleteVersion` with phase `restore`, DISCARD with phase `discard`, and MERGE with the restore commit, branches and previous head. It then schedules the matching task helper, shows `gitmatica.message.lvc_project.recovery_started` with the operation display name, and releases the handle with a recovery error on any exception.

---

## 9. `abortInterruptedOperation()`

```java
private static void abortInterruptedOperation(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                             LvcOperationJournal.Operation operation)
```

Routes CHECKOUT, MERGE and DELETE_VERSION to their dedicated abort methods and handles everything else inline. The shared path logs the selected entry, runs `cleanupInterruptedMergeGitState` (a no-op outside `merge_git`), deletes staging data and the journal, clears the pending entry, focuses the tracking overlay and opens the restoreless aborted notice. No task is scheduled and no world blocks are touched for CLEAR, DISCARD or the bookkeeping operations; exceptions are reported as recovery failures.

---

## 10. `abortInterruptedCheckout()`

```java
private static void abortInterruptedCheckout(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                             LvcOperationJournal.Operation operation)
```

Requires `previousHead`, otherwise it refuses with a message telling the user to restart recovery to finish the checkout. After checking for a client world and acquiring the handle, it resolves the restore world, resolves a rollback branch through `recoveryBranchForCommit` and replaces the journal with `writeCheckout` phase `restore` whose target and previous values are both the rollback point. The scheduled recovery checkout uses the rollback commit/branch for both target and previous overrides and the `recovery_aborted` message, then `gitmatica.message.lvc_project.task_started` announces `LVC Recovery`. Errors release the handle and report `recovery_failed`.

---

## 11. `abortInterruptedDeleteVersion()`

```java
private static void abortInterruptedDeleteVersion(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                                  LvcOperationJournal.Operation operation)
```

Requires both `previousHead` and `previousBranch` because a delete-version abort restores a branch and a commit. It trims both values, writes them into a `restore`-phase DELETE_VERSION journal, and schedules a recovery checkout with `resetTargetBranchToCommit` set, display name `LVC Delete Version` and the `recovery_aborted` message. Missing fields, a missing world or an unavailable handle stop the action with a specific error message; any later failure releases the handle and reports `recovery_failed`.

---

## 12. `abortInterruptedMerge()`

```java
private static void abortInterruptedMerge(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                          LvcOperationJournal.Operation operation)
```

For a journal in `merge_git` with HEAD still at `previousHead`, the merge never reached world restore: the method discards the git state, cleans the journal and staging data, clears the pending entry, focuses the overlay and reports `recovery_aborted` as a success without scheduling a task. Otherwise it requires `previousHead` and `targetBranch`, normalizes a blank `sourceBranch` to null, writes a MERGE journal whose target and previous head are both the rollback commit, and calls `resetMergeTargetBranchForRollback` so the ref no longer contains the merge. The subsequent `scheduleRecoveryMergeRestore` uses the `recovery_aborted` message, and failures release the handle with `recovery_failed`.

---

## 13. `cancelInterruptedOperationPrompt()`

```java
private static void cancelInterruptedOperationPrompt(GuiLvcProjectController controller, LvcOperationJournal.Entry entry,
                                                    LvcOperationJournal.Operation operation)
```

Only writes a debug line with the repository, operation, phase, target commit and target branch. Nothing is deleted or cleared, so the journal remains on disk and the controller's pending entry remains set, which is what makes the prompt reappear on the next guarded action.

---

## 14. `cleanupInterruptedOperationData()`

```java
private static void cleanupInterruptedOperationData(Path repositoryDirectory) throws Exception
```

Resolves the operation staging root with `LvcOperationJournal.gitLocalDirectory(repositoryDirectory).resolve(LvcOperationJournal.STAGING_DIRECTORY)` and removes it through `LvcChunkStagingStore.deleteRecursivelyIfExists`, which tolerates a missing directory. It then calls `LvcOperationJournal.delete` to remove the journal, all three backup generations and the temp files. The method is called only when recovery is about to supersede or finish the operation, and any I/O failure propagates to the caller's error handler.

---

## 15. `restartInterruptedMergeGitIfNeeded()`

```java
private static boolean restartInterruptedMergeGitIfNeeded(GuiLvcProjectController controller,
                                                          LvcOperationJournal.Entry entry)
```

Returns `false` immediately when the phase is not `merge_git`, and again when `mergeHeadStillAtPreviousHead` is false, because in that case the merge's git step already succeeded and the normal restore restart can run. When the merge is still pending it requires a non-blank `sourceBranch`, discards the partial merge git state, deletes journal and staging data, clears the pending entry and calls `LvcMergeWorkflow.mergeBranch`, which acquires its own `LVC Merge Branch` handle and re-runs the merge from the pre-merge state. It returns `true` after restarting, after reporting a missing source branch and after catching any exception, so the caller never continues with a stale merge journal.

---

## 16. `mergeRecoveryRestoreCommit()`

```java
private static String mergeRecoveryRestoreCommit(GuiLvcProjectController controller, LvcOperationJournal.Entry entry) throws Exception
```

Prefers the journal's `targetCommit`, which the interrupted merge task writes with phase `restore` before its first world mutation. When the journal lacks one, it resolves HEAD and uses that commit only if HEAD has moved away from `previousHead`; otherwise it throws `IllegalStateException` with a message directing the user to restart the interrupted merge. A repository without HEAD throws `IllegalStateException("Missing merge recovery target commit")`. Both exceptions reach `restartInterruptedOperation`'s catch block and become a recovery error.

---

## 17. `recoveryRestoreWorld()`

```java
private static Level recoveryRestoreWorld(Level currentWorld, LvcOperationJournal.Operation operation) throws Exception
```

Checks the backend with `LvcWorldBackend.resolve`. CHECKOUT, DELETE_VERSION and MERGE keep the current client world on SERVUX or COMMANDS because those recoveries are driven by `LvcRemoteServerApplyTask`, which issues commands instead of writing blocks directly. All other cases call `LvcWorldAccess.resolveSemanticRestoreWorld`, returning the current world when it is already a `ServerLevel` and throwing `LvcUserActionException` when the game has no authoritative integrated-server world; CLEAR and DISCARD therefore cannot be recovered on a client without an integrated server.

---

## 18. `recoveryBranchForCommit()`

```java
@Nullable
private static String recoveryBranchForCommit(Path repositoryDirectory, @Nullable String commitId, @Nullable String branchName)
```

Returns null unless both the commit and branch are present, then looks up the branch tip with `LvcGitBranchOps.localBranchTipCommitId`. The branch name is returned only when `commitIdsMatch(branchTip, commitId.trim())`, so an unrelated branch is never moved by a stale journal. A tip mismatch is logged with `LvcDiagnostics.warn` and an exception is logged with the error message; both fall through to null, which makes the recovery proceed with a detached or already-correct branch.

---

## 19. `isMergeRollbackJournal()`

```java
private static boolean isMergeRollbackJournal(LvcOperationJournal.Entry entry, String restoreCommit)
```

Returns false when `previousHead` is null or blank, since there is no rollback point to compare against. Otherwise it compares the trimmed `previousHead` with the restore commit through `commitIdsMatch`, so abbreviated journal ids still classify correctly. A true result tells `restartInterruptedOperation` to hard-reset the merge target branch instead of only restoring blocks.

---

## 20. `resetMergeTargetBranchForRollback()`

```java
private static void resetMergeTargetBranchForRollback(Path repositoryDirectory, @Nullable String targetBranch,
                                                      String rollbackCommit) throws Exception
```

Rejects a null or blank branch with `IllegalStateException("Missing merge target branch; restart recovery to finish merge")`, which avoids resetting whatever branch happens to be checked out. It then delegates to `LvcGitBranchOps.checkoutBranchAndResetToCommit`, which checks out the trimmed branch and force-moves it to the rollback commit. The exception type is deliberately unchecked so both abort and restart paths funnel it into their existing catch-all recovery error handling.

---

## 21. `commitIdsMatch()`

```java
private static boolean commitIdsMatch(String left, String right)
```

Accepts equal ids and ids where either value is a prefix of the other, because one side may come from a journal field written as a short id and the other from `ObjectId.name()`. The prefix check is intentionally symmetric so argument order does not matter. Both arguments must be non-null; the callers always pass a resolved tip, a trimmed journal value or a commit name.

---

## 22. `cleanupInterruptedMergeGitState()`

```java
private static void cleanupInterruptedMergeGitState(Path repositoryDirectory, LvcOperationJournal.Entry entry) throws Exception
```

Does nothing unless the phase is `merge_git` and HEAD is still at `previousHead`, which guarantees the working tree can only contain leftovers of that failed merge. If `LvcGitBranchOps.hasUncommittedChanges` is true it calls `LvcGitBranchOps.resetWorkingTreeToHead` and logs the discarded previous head; otherwise the tree is already clean and the method returns. It is used both when cancelling a merge and before replaying one.

---

## 23. `mergeHeadStillAtPreviousHead()`

```java
private static boolean mergeHeadStillAtPreviousHead(Path repositoryDirectory, LvcOperationJournal.Entry entry) throws Exception
```

Returns false when `previousHead` is null or blank, and otherwise compares the exact `ObjectId.name()` from `LvcRepository.resolveHead` with `previousHead`. Exact comparison is correct here because `previousHead` is written by the merge task from the resolved HEAD, not from user input. A repository without HEAD also returns false, so the caller treats the merge as progressed and does not attempt to reset it.

---

## 24. `openInterruptedOperationCancelledDialog()`

```java
private static void openInterruptedOperationCancelledDialog(GuiLvcProjectController controller,
                                                            LvcOperationJournal.Operation operation)
```

Opens a `GuiLvcNoticeDialog` with title `gitmatica.gui.title.lvc_project.operation_cancelled`, message `gitmatica.gui.message.lvc_project.interrupted_operation_cancelled` and text color `0xFFFF5555`. The operation display name from `GuiLvcRecoveryDialog.displayOperation` is passed as the single message argument. The dialog is parented through `LvcOperationCoordinator.confirmParent`, so it returns to the project manager even if another screen was current.

---

## 25. `openInterruptedRestorelessOperationAbortedDialog()`

```java
private static void openInterruptedRestorelessOperationAbortedDialog(GuiLvcProjectController controller,
                                                                     LvcOperationJournal.Operation operation)
```

Opens an amber (`0xFFFFAA00`) `GuiLvcNoticeDialog` with message `gitmatica.gui.message.lvc_project.recovery_aborted_no_world_changes`, passing the operation display name twice and the result of `shortOperationName` as its three message arguments. The compact short name supplies a secondary label for CLEAR and DISCARD. This variant is used when the aborted operation deleted recovery data but had no world restoration to perform.

---

## 26. `shortOperationName()`

```java
private static String shortOperationName(LvcOperationJournal.Operation operation)
```

A switch expression returns the translated labels `gitmatica.gui.label.lvc_project.operation_short_clear` for CLEAR and `gitmatica.gui.label.lvc_project.operation_short_discard` for DISCARD. The default arm delegates to `GuiLvcRecoveryDialog.displayOperation`, which already has a full label for every operation constant, so no branch is unhandled.

---

## 27. `openRecoveryDataUnreadableDialog()`

```java
private static void openRecoveryDataUnreadableDialog(GuiLvcProjectController controller)
```

Shows a red (`0xFFFF5555`) `GuiLvcNoticeDialog` with the same operation-cancelled title and the message key `gitmatica.gui.message.lvc_project.recovery_data_unreadable`. It takes no message arguments and has only an OK button. Callers reach it after `LvcOperationJournal.quarantineCorruptJournals` has renamed the unreadable files, so the dialog explains why the interrupted operation was not offered.

---

## 28. `scheduleRecoveryCheckout()` (default message)

```java
private static void scheduleRecoveryCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                             Level restoreWorld, String targetCommit, @Nullable String targetBranch)
```

A thin forwarding overload that supplies null previous head and branch plus `gitmatica.message.lvc_project.recovery_completed` to the previous-state overload, which in turn selects `resetTargetBranchToCommit = false`, `Operation.CHECKOUT` and display name `LVC Checkout`. The current restart and abort call sites use the longer overloads directly, so this form exists as the shortest schedule entry point rather than as an active path.

---

## 29. `scheduleRecoveryCheckout()` (previous state)

```java
private static void scheduleRecoveryCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                             Level restoreWorld, String targetCommit, @Nullable String targetBranch,
                                             @Nullable String previousHead, @Nullable String previousBranch,
                                             String successMessageKey, Object... successMessageArgs)
```

Another forwarding overload that adds the rollback overrides and a caller-chosen success message. It delegates to the full overload with `resetTargetBranchToCommit = false`, journal operation CHECKOUT and display name `LVC Checkout`, so abort and restart share the same default behavior when only the message differs.

---

## 30. `scheduleRecoveryCheckout()` (journal restore)

```java
private static void scheduleRecoveryCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                             Level restoreWorld, String targetCommit, @Nullable String targetBranch,
                                             @Nullable String previousHead, @Nullable String previousBranch,
                                             boolean resetTargetBranchToCommit,
                                             LvcOperationJournal.Operation journalOperation,
                                             String displayName, String successMessageKey,
                                             Object... successMessageArgs)
```

Rejects a blank target commit by releasing the handle and showing `gitmatica.error.lvc_project.recovery_failed` with the detail `Missing checkout target commit`. Non-`DIRECT` backend worlds go to `scheduleRemoteRecoveryCheckout`; direct worlds build a `LvcSemanticCheckoutTask.Preflight` whose success callback forwards the resulting `PreparedCheckout` to `schedulePreparedRecoveryCheckout`, whose failure callback reports the recovery error and whose abort callback shows `gitmatica.message.lvc_project.task_aborted` for `LVC Recovery`. The task is scheduled through `LvcTaskScheduling.scheduleForWorld`, which uses the server scheduler when the restore world is a `ServerLevel`.

---

## 31. `scheduleRemoteRecoveryCheckout()`

```java
private static void scheduleRemoteRecoveryCheckout(GuiLvcProjectController controller, LvcOperationHandle handle,
                                                   Level restoreWorld, String targetCommit,
                                                   @Nullable String targetBranch,
                                                   LvcOperationJournal.Operation journalOperation,
                                                   String displayName, String successMessageKey,
                                                   Object... successMessageArgs)
```

Removes the tracking overlay first so the GUI does not keep a stale schematic placement while the server is mutated. For DELETE_VERSION it calls `LvcRemoteServerApplyTask.deleteVersion` with a branch validated by `requireRecoveryTargetBranch`; every other operation calls `LvcRemoteServerApplyTask.checkout` with the optional branch. Both paths use `remoteRecoveryCallbacks` and are scheduled for the restore world; any construction or scheduling exception releases the handle and reports `recovery_failed`.

---

## 32. `requireRecoveryTargetBranch()`

```java
private static String requireRecoveryTargetBranch(@Nullable String targetBranch)
```

Used only by the delete-version remote path, where a branch name is mandatory for the generated commands. Null or blank input throws `IllegalStateException("Missing delete-version target branch")`; otherwise the original value is returned unchanged. The caller's catch block turns the exception into the standard recovery error message.

---

## 33. `remoteRecoveryCallbacks()`

```java
private static LvcTaskCallbacks<LvcRemoteServerApplyTask.Result> remoteRecoveryCallbacks(GuiLvcProjectController controller,
                                                                                        String displayName,
                                                                                        String successMessageKey,
                                                                                        Object... successMessageArgs)
```

Builds a `LvcTaskCallbacks.of` triple for every remote recovery task. Success calls `controller.loadTrackingOverlay()`, reinitializes the project GUI, shows the caller's success message and then `showLossyRemoteWarning(result)`; failure uses `showTaskError(Operation.RECOVERY, ..., true)` to flag that a recovery may still be needed; abort shows `gitmatica.message.lvc_project.task_aborted` with the supplied display name. The `displayName` parameter is only used by the abort message because the success text comes from the translation key.

---

## 34. `schedulePreparedRecoveryCheckout()`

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

Continues a direct checkout after preflight: it removes the tracking overlay and constructs `LvcSemanticCheckoutTask.Apply` with the prepared checkout, the target branch, the previous head/branch overrides, the reset flag, the journal operation and the display name. Success reloads the overlay, reinitializes the GUI and shows the caller's message; failure uses the recovery error with `mayNeedRecovery = true`; abort reports `task_aborted` for `LVC Recovery`. The apply is scheduled for `prepared.world()` so the server scheduler is chosen when preflight resolved an authoritative world; if construction throws, the method closes the prepared checkout, releases the handle and reports the error.

---

## 35. `scheduleRecoveryDiscard()` (default message)

```java
private static void scheduleRecoveryDiscard(GuiLvcProjectController controller, LvcOperationHandle handle,
                                            Level restoreWorld, String targetCommit) throws IOException
```

Forwards to the custom-message overload with `gitmatica.message.lvc_project.recovery_completed`. It is used by the DISCARD restart path, where the default message is the same one shown for a completed checkout recovery.

---

## 36. `scheduleRecoveryDiscard()` (custom message)

```java
private static void scheduleRecoveryDiscard(GuiLvcProjectController controller, LvcOperationHandle handle,
                                            Level restoreWorld, String targetCommit,
                                            String successMessageKey, Object... successMessageArgs) throws IOException
```

Removes the tracking overlay and builds `LvcSemanticDiscardTask`, whose single-commit constructor records the DISCARD journal operation and the `LVC Discard Changes` display name. Success reloads the overlay, reinitializes the GUI and shows the caller's success message; failure is mapped with `mayNeedRecovery = true`, and abort shows `task_aborted`. Removing the overlay can throw `IOException`, which the caller handles as a recovery failure.

---

## 37. `showLossyRemoteWarning()`

```java
private static void showLossyRemoteWarning(LvcRemoteServerApplyTask.Result result)
```

Reads `result.lossy()` and, when true, shows `gitmatica.message.lvc_project.lossy_command_apply` as a `WARNING`. The flag is set by command-based backends that cannot reproduce block entities or entities exactly, so the user knows the restore was approximate. Direct-backend results are never passed here.

---

## 38. `scheduleRecoveryMergeRestore()`

```java
private static void scheduleRecoveryMergeRestore(GuiLvcProjectController controller, LvcOperationHandle handle,
                                                 Level restoreWorld, String targetCommit,
                                                 @Nullable String targetBranch, @Nullable String sourceBranch,
                                                 @Nullable String previousHead, String successMessageKey,
                                                 Object... successMessageArgs) throws IOException
```

Non-`DIRECT` worlds are delegated to `scheduleRemoteRecoveryMergeRestore`; direct worlds use the same block-restore engine as discard. It removes the tracking overlay and builds `LvcSemanticDiscardTask` with display name `LVC Recovery` and journal operation MERGE, passing the target branch, source branch and previous head so the task writes a journal that can still be completed or rolled back. Success reloads the overlay, reinitializes the GUI and shows the caller's message, while failure is flagged as possibly needing recovery.

---

## 39. `scheduleRemoteRecoveryMergeRestore()`

```java
private static void scheduleRemoteRecoveryMergeRestore(GuiLvcProjectController controller, LvcOperationHandle handle,
                                                       Level restoreWorld, String targetCommit,
                                                       @Nullable String targetBranch, @Nullable String sourceBranch,
                                                       @Nullable String previousHead, String successMessageKey,
                                                       Object... successMessageArgs)
```

Removes the tracking overlay and constructs `LvcRemoteServerApplyTask.merge` from the merge commit, target branch, source branch and previous head, using `remoteRecoveryCallbacks(controller, "LVC Recovery", ...)`. The task is scheduled for the restore world; task construction failures release the handle and report `recovery_failed`. As with all remote paths, the world is the client world and the actual mutation is performed through server commands.
