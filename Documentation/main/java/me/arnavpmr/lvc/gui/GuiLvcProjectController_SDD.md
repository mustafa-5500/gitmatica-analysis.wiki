# GuiLvcProjectController — Software Detailed Design

> **API Documentation:** [GuiLvcProjectController.md](./GuiLvcProjectController.md)  
> **Source File:** [GuiLvcProjectController.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcProjectController.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `buttonListener()`](#6-buttonlistener)
- [7. `prepareHotkeyAction()`](#7-preparehotkeyaction)
- [8. `refreshRepositoryState()`](#8-refreshrepositorystate)
- [9. `loadInitialTrackingOverlay()`](#9-loadinitialtrackingoverlay)
- [10. `setPendingInterruptedOperation()`](#10-setpendinginterruptedoperation)
- [11. `clearPendingInterruptedOperation()`](#11-clearpendinginterruptedoperation)
- [12. `promptCommitMessage()`](#12-promptcommitmessage)
- [13. `promptCheckoutSelectedCommit()`](#13-promptcheckoutselectedcommit)
- [14. `softLoadSelectedCommit()`](#14-softloadselectedcommit)
- [15. `promptDeleteLatestVersion()` (Commit)](#15-promptdeletelatestversion-commit)
- [16. `promptDeleteLatestVersion()` (No-arg)](#16-promptdeletelatestversion-no-arg)
- [17. `exportSelectedCommit()`](#17-exportselectedcommit)
- [18. `push()`](#18-push)
- [19. `promptPull()`](#19-promptpull)
- [20. `updateAreas()`](#20-updateareas)
- [21. `openChangeViewer()`](#21-openchangeviewer)
- [22. `promptClearArea()`](#22-promptcleararea)
- [23. `openBranchSelector()`](#23-openbranchselector)
- [24. `handleBranchDropdownSelection()`](#24-handlebranchdropdownselection)
- [25. `softLoadBranch()`](#25-softloadbranch)
- [26. `refreshAfterSoftLoadFailure()`](#26-refreshaftersoftloadfailure)
- [27. `handleBranchMenuAction()`](#27-handlebranchmenuaction)
- [28. `promptCreateBranch()`](#28-promptcreatebranch)
- [29. `promptDeleteBranch()`](#29-promptdeletebranch)
- [30. `promptRenameBranch()`](#30-promptrenamebranch)
- [31. `promptMergeBranch()`](#31-promptmergebranch)
- [32. `createBranch()`](#32-createbranch)
- [33. `validateCreateBranchName()`](#33-validatecreatebranchname)
- [34. `deleteBranch()`](#34-deletebranch)
- [35. `renameBranch()`](#35-renamebranch)
- [36. `validateRenameBranchInputs()`](#36-validaterenamebranchinputs)
- [37. `mergeBranch()`](#37-mergebranch)
- [38. `deletableBranchNames()`](#38-deletablebranchnames)
- [39. `renameableBranchNames()`](#39-renameablebranchnames)
- [40. `mergeableBranchNames()`](#40-mergeablebranchnames)
- [41. `attachedHeadBranchName()`](#41-attachedheadbranchname)
- [42. `showNotImplemented()`](#42-shownotimplemented)
- [43. `showFullReleaseFeature()`](#43-showfullreleasefeature)
- [44. `removeTrackingOverlay()`](#44-removetrackingoverlay)
- [45. `closeTrackingOverlay()`](#45-closetrackingoverlay)
- [46. `focusTrackingOverlay()`](#46-focustrackingoverlay)
- [47. `promptCheckoutBranch()`](#47-promptcheckoutbranch)
- [48. `openCommitMessageDialog()`](#48-opencommitmessagedialog)
- [49. `commitStoredSelectionWithCurrentSelectionFallback()`](#49-commitstoredselectionwithcurrentselectionfallback)
- [50. `promptRemoteEdit()`](#50-promptremoteedit)
- [51. `reportUnsupported()`](#51-reportunsupported)
- [52. `updateAreasFromCurrentSelection()`](#52-updateareasfromcurrentselection)
- [53. `loadTrackingOverlay()`](#53-loadtrackingoverlay)
- [54. `loadTrackingOverlayAfterSoftLoad()`](#54-loadtrackingoverlayaftersoftload)
- [55. `refreshTrackingOverlayAfterWorldMutation()`](#55-refreshtrackingoverlayafterworldmutation)
- [56. `scheduleSemanticTrackingOverlay()` (boolean, boolean)](#56-schedulesemantictrackingoverlay-boolean-boolean)
- [57. `scheduleSemanticTrackingOverlay()` (boolean, boolean, String)](#57-schedulesemantictrackingoverlay-boolean-boolean-string)
- [58. `isOverlayLoadActiveForThisRepo()`](#58-isoverlayloadactiveforthisrepo)
- [59. `clearRefreshMarkerAfterOverlay()`](#59-clearrefreshmarkerafteroverlay)
- [60. `discardChanges()`](#60-discardchanges)
- [61. `requireSelectedCommit()`](#61-requireselectedcommit)
- [62. `promptCheckoutCommit()`](#62-promptcheckoutcommit)
- [63. `checkoutCommit()`](#63-checkoutcommit)
- [64. `resetWorkingTreeThenCheckoutCommit()`](#64-resetworkingtreethencheckoutcommit)
- [65. `updateTrackingStatusAfterRestore()`](#65-updatetrackingstatusafterrestore)
- [66. `handleButton()`](#66-handlebutton)
- [67. `isLeftShiftDown()`](#67-isleftshiftdown)
- [68. `shortCommitId()`](#68-shortcommitid)
- [69. `isVersionAlreadyLoaded()`](#69-isversionalreadyloaded)
- [70. `isBranchAlreadyLoaded()`](#70-isbranchalreadyloaded)
- [71. `showAlreadyAtVersion()`](#71-showalreadyatversion)
- [72. `promptPendingInterruptedOperationIfNeeded()`](#72-promptpendinginterruptedoperationifneeded)


## Usage

The controller is instantiated once by `GuiLvcProjectManager` and lives for the lifetime of that screen. It is the only place where the project screen mixes JGit access, Litematica overlay management, task scheduling and user messaging, so every button, hotkey, dropdown choice and dialog callback flows through it. All methods run on the Minecraft client thread; repository inspection and the two soft-load checkouts are synchronous and can stall the frame, while heavy world work is scheduled through `LvcTaskScheduling`. It expects `gui.repositoryDirectory` to name an existing LVC repository and refuses world-mutating actions when no client level is loaded or when another LVC operation holds the registry slot.

---

## 1. Overview

`GuiLvcProjectController` splits into three responsibilities. First, it keeps the screen's derived state truthful: `refreshRepositoryState` re-reads detached HEAD, origin URL, checkout branch, HEAD pointer and local branch list into the `GuiLvcProjectManager` fields, and `updateTrackingStatusAfterRestore` recomputes the tracking label. Second, it is the action dispatcher: `handleButton`, `prepareHotkeyAction`, `handleBranchDropdownSelection`, `handleBranchMenuAction` and the various `prompt*` methods validate preconditions and either open a dialog or start a workflow class (`LvcCheckoutWorkflow`, `LvcVersionWorkflow`, `LvcVersionDeleteWorkflow`, `LvcAreaWorkflow`, `LvcMergeWorkflow`). Third, it owns the overlay lifecycle around commits and soft loads: removing the old overlay, scheduling an `LvcSemanticOverlayTask`, reusing a still-valid overlay, and clearing the `LvcRefreshMarker` once a load succeeds.

Two invariants shape most of the code. The interrupted-operation journal is consulted at most once per screen instance (`recoveryAttempted`) and any pending world-mutating entry blocks branch/button actions until the user answers the recovery dialog. And destructive or world-touching actions must pass the same gate order: active-operation check, pending-recovery prompt, world/selection preconditions, then scheduling. The controller never owns the task handles it creates: `LvcTaskRegistry` tracks them and the task callbacks mutate `gui.trackingOverlay`/`gui.trackingStatus` when the scheduler completes.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcProjectController.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcProjectController.java
skinparam packageStyle rectangle

rectangle "GuiLvcProjectController.java" <<FileLevel>> as file_GuiLvcProjectController {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcProjectController {
    component "GuiLvcProjectController.java::<b>attachedHeadBranchName()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcProjectController.java::<b>buttonListener()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcProjectController.java::<b>checkoutCommit()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcProjectController.java::<b>clearPendingInterruptedOperation()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcProjectController.java::<b>clearRefreshMarkerAfterOverlay()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcProjectController.java::<b>closeTrackingOverlay()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcProjectController.java::<b>commitStoredSelectionWithCurrentSelectionFallback()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcProjectController.java::<b>createBranch()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcProjectController.java::<b>deletableBranchNames()</b>" <<FunctionLevel>> as m_9
    component "GuiLvcProjectController.java::<b>deleteBranch()</b>" <<FunctionLevel>> as m_10
    component "GuiLvcProjectController.java::<b>discardChanges()</b>" <<FunctionLevel>> as m_11
    component "GuiLvcProjectController.java::<b>exportSelectedCommit()</b>" <<FunctionLevel>> as m_12
    component "GuiLvcProjectController.java::<b>focusTrackingOverlay()</b>" <<FunctionLevel>> as m_13
    component "GuiLvcProjectController.java::<b>handleBranchDropdownSelection()</b>" <<FunctionLevel>> as m_14
    component "GuiLvcProjectController.java::<b>handleBranchMenuAction()</b>" <<FunctionLevel>> as m_15
    component "GuiLvcProjectController.java::<b>handleButton()</b>" <<FunctionLevel>> as m_16
    component "GuiLvcProjectController.java::<b>isBranchAlreadyLoaded()</b>" <<FunctionLevel>> as m_17
    component "GuiLvcProjectController.java::<b>isLeftShiftDown()</b>" <<FunctionLevel>> as m_18
    component "GuiLvcProjectController.java::<b>isOverlayLoadActiveForThisRepo()</b>" <<FunctionLevel>> as m_19
    component "GuiLvcProjectController.java::<b>isVersionAlreadyLoaded()</b>" <<FunctionLevel>> as m_20
    component "GuiLvcProjectController.java::<b>loadInitialTrackingOverlay()</b>" <<FunctionLevel>> as m_21
    component "GuiLvcProjectController.java::<b>loadTrackingOverlay()</b>" <<FunctionLevel>> as m_22
    component "GuiLvcProjectController.java::<b>loadTrackingOverlayAfterSoftLoad()</b>" <<FunctionLevel>> as m_23
    component "GuiLvcProjectController.java::<b>mergeBranch()</b>" <<FunctionLevel>> as m_24
    component "GuiLvcProjectController.java::<b>mergeableBranchNames()</b>" <<FunctionLevel>> as m_25
    component "GuiLvcProjectController.java::<b>openBranchSelector()</b>" <<FunctionLevel>> as m_26
    component "GuiLvcProjectController.java::<b>openChangeViewer()</b>" <<FunctionLevel>> as m_27
    component "GuiLvcProjectController.java::<b>openCommitMessageDialog()</b>" <<FunctionLevel>> as m_28
    component "GuiLvcProjectController.java::<b>prepareHotkeyAction()</b>" <<FunctionLevel>> as m_29
    component "GuiLvcProjectController.java::<b>promptCheckoutBranch()</b>" <<FunctionLevel>> as m_30
    component "GuiLvcProjectController.java::<b>promptCheckoutCommit()</b>" <<FunctionLevel>> as m_31
    component "GuiLvcProjectController.java::<b>promptCheckoutSelectedCommit()</b>" <<FunctionLevel>> as m_32
    component "GuiLvcProjectController.java::<b>promptClearArea()</b>" <<FunctionLevel>> as m_33
    component "GuiLvcProjectController.java::<b>promptCommitMessage()</b>" <<FunctionLevel>> as m_34
    component "GuiLvcProjectController.java::<b>promptCreateBranch()</b>" <<FunctionLevel>> as m_35
    component "GuiLvcProjectController.java::<b>promptDeleteBranch()</b>" <<FunctionLevel>> as m_36
    component "GuiLvcProjectController.java::<b>promptDeleteLatestVersion()</b>" <<FunctionLevel>> as m_37
    component "GuiLvcProjectController.java::<b>promptMergeBranch()</b>" <<FunctionLevel>> as m_38
    component "GuiLvcProjectController.java::<b>promptPendingInterruptedOperationIfNeeded()</b>" <<FunctionLevel>> as m_39
    component "GuiLvcProjectController.java::<b>promptPull()</b>" <<FunctionLevel>> as m_40
    component "GuiLvcProjectController.java::<b>promptRemoteEdit()</b>" <<FunctionLevel>> as m_41
    component "GuiLvcProjectController.java::<b>promptRenameBranch()</b>" <<FunctionLevel>> as m_42
    component "GuiLvcProjectController.java::<b>push()</b>" <<FunctionLevel>> as m_43
    component "GuiLvcProjectController.java::<b>refreshAfterSoftLoadFailure()</b>" <<FunctionLevel>> as m_44
    component "GuiLvcProjectController.java::<b>refreshRepositoryState()</b>" <<FunctionLevel>> as m_45
    component "GuiLvcProjectController.java::<b>refreshTrackingOverlayAfterWorldMutation()</b>" <<FunctionLevel>> as m_46
    component "GuiLvcProjectController.java::<b>removeTrackingOverlay()</b>" <<FunctionLevel>> as m_47
    component "GuiLvcProjectController.java::<b>renameBranch()</b>" <<FunctionLevel>> as m_48
    component "GuiLvcProjectController.java::<b>renameableBranchNames()</b>" <<FunctionLevel>> as m_49
    component "GuiLvcProjectController.java::<b>reportUnsupported()</b>" <<FunctionLevel>> as m_50
    component "GuiLvcProjectController.java::<b>requireSelectedCommit()</b>" <<FunctionLevel>> as m_51
    component "GuiLvcProjectController.java::<b>resetWorkingTreeThenCheckoutCommit()</b>" <<FunctionLevel>> as m_52
    component "GuiLvcProjectController.java::<b>scheduleSemanticTrackingOverlay()</b>" <<FunctionLevel>> as m_53
    component "GuiLvcProjectController.java::<b>setPendingInterruptedOperation()</b>" <<FunctionLevel>> as m_54
    component "GuiLvcProjectController.java::<b>shortCommitId()</b>" <<FunctionLevel>> as m_55
    component "GuiLvcProjectController.java::<b>showAlreadyAtVersion()</b>" <<FunctionLevel>> as m_56
    component "GuiLvcProjectController.java::<b>showFullReleaseFeature()</b>" <<FunctionLevel>> as m_57
    component "GuiLvcProjectController.java::<b>showNotImplemented()</b>" <<FunctionLevel>> as m_58
    component "GuiLvcProjectController.java::<b>softLoadBranch()</b>" <<FunctionLevel>> as m_59
    component "GuiLvcProjectController.java::<b>softLoadSelectedCommit()</b>" <<FunctionLevel>> as m_60
    component "GuiLvcProjectController.java::<b>updateAreas()</b>" <<FunctionLevel>> as m_61
    component "GuiLvcProjectController.java::<b>updateAreasFromCurrentSelection()</b>" <<FunctionLevel>> as m_62
    component "GuiLvcProjectController.java::<b>updateTrackingStatusAfterRestore()</b>" <<FunctionLevel>> as m_63
    component "GuiLvcProjectController.java::<b>validateCreateBranchName()</b>" <<FunctionLevel>> as m_64
    component "GuiLvcProjectController.java::<b>validateRenameBranchInputs()</b>" <<FunctionLevel>> as m_65
  }
}

cloud "GuiLvcChangeViewer()" as ext_31
cloud "GuiLvcProjectBrowser()" as ext_20
cloud "GuiLvcProjectEditor()" as ext_19
cloud "LvcSemanticExportTask()" as ext_12
cloud "LvcSemanticOverlayTask()" as ext_49
cloud "activeOperationName()" as ext_10
cloud "blurBranchOverlayInputs()" as ext_34
cloud "checkoutBranchToWorkingTree()" as ext_52
cloud "checkoutCommitToWorkingTree()" as ext_54
cloud "closeBranchActionMenu()" as ext_18
cloud "confirmParent()" as ext_33
cloud "contains()" as ext_8
cloud "countValidSelectionRegions()" as ext_57
cloud "createAndCheckoutBranch()" as ext_3
cloud "currentBranchDropdownName()" as ext_17
cloud "debug()" as ext_7
cloud "delete()" as ext_1
cloud "describeRemoteFailure()" as ext_40
cloud "exists()" as ext_28
cloud "focusHistoryCommitAfterNextRefresh()" as ext_53
cloud "getInstance()" as ext_23
cloud "getReusableSemanticTrackingOverlay()" as ext_47
cloud "hasActiveBackgroundOperation()" as ext_24
cloud "hasActiveOperation()" as ext_9
cloud "hasHistory()" as ext_29
cloud "hasRemote()" as ext_39
cloud "headMatchesCommit()" as ext_25
cloud "headPointerName()" as ext_22
cloud "id()" as ext_13
cloud "initGui()" as ext_5
cloud "isCurrentTrackingOverlayLoaded()" as ext_26
cloud "isDetachedHead()" as ext_21
cloud "listLocalBranches()" as ext_43
cloud "localBranchTipCommitId()" as ext_51
cloud "of()" as ext_14
cloud "operation()" as ext_36
cloud "placement()" as ext_60
cloud "preferredCheckoutBranchName()" as ext_42
cloud "promptLatest()" as ext_35
cloud "promptPendingInterruptedOperation()" as ext_37
cloud "reattachHeadToBranchIfAtTip()" as ext_55
cloud "recoverInterruptedOperation()" as ext_27
cloud "refreshHistory()" as ext_4
cloud "refreshVerifierIfCurrent()" as ext_45
cloud "regionCountText()" as ext_58
cloud "remoteOriginUrl()" as ext_38
cloud "requireTrackingPlacement()" as ext_30
cloud "resetWorkingTreeToHead()" as ext_46
cloud "scheduleClient()" as ext_15
cloud "scheduleForWorld()" as ext_50
cloud "setBranchNames()" as ext_41
cloud "shortId()" as ext_56
cloud "show()" as ext_6
cloud "showTaskError()" as ext_32
cloud "syncBranchDropdownSelection()" as ext_16
cloud "tryAcquire()" as ext_11
cloud "tryAcquireBackground()" as ext_48
cloud "updateTitle()" as ext_44
cloud "validateNewBranchName()" as ext_61
cloud "verifier()" as ext_59
cloud "warn()" as ext_2

m_3 <--> m_39
m_3 --> m_3
m_5 --> ext_1
m_5 --> ext_2
m_6 --> m_6
m_7 <--> m_39
m_7 --> m_7
m_8 --> ext_3
m_8 --> m_45
m_8 --> ext_4
m_8 --> ext_5
m_8 --> ext_6
m_8 --> ext_7
m_9 --> ext_8
m_10 --> ext_9
m_10 --> ext_6
m_10 --> ext_10
m_10 <--> m_10
m_10 --> m_45
m_10 --> ext_4
m_10 --> ext_5
m_10 --> ext_7
m_11 <--> m_39
m_11 --> m_11
m_12 <--> m_51
m_12 --> ext_11
m_12 --> ext_6
m_12 --> ext_10
m_12 --> ext_12
m_12 --> ext_13
m_12 --> ext_14
m_12 --> ext_15
m_13 --> m_13
m_14 --> ext_16
m_14 <--> m_39
m_14 --> ext_7
m_14 --> ext_17
m_14 <--> m_18
m_14 --> ext_9
m_14 --> ext_6
m_14 --> ext_10
m_14 --> m_59
m_14 --> m_30
m_15 --> ext_18
m_15 <--> m_39
m_15 --> ext_7
m_15 --> m_35
m_15 --> m_36
m_15 --> m_42
m_15 --> m_38
m_16 --> ext_9
m_16 --> ext_6
m_16 --> ext_10
m_16 <--> m_39
m_16 --> m_34
m_16 --> m_11
m_16 --> m_33
m_16 --> m_12
m_16 --> m_43
m_16 --> m_40
m_16 --> m_26
m_16 <--> m_18
m_16 --> m_60
m_16 --> m_32
m_16 --> m_27
m_16 --> m_57
m_16 --> ext_19
m_16 --> m_6
m_16 --> ext_20
m_17 <--> m_20
m_17 --> ext_21
m_17 --> ext_22
m_18 --> ext_23
m_19 --> ext_24
m_20 --> ext_25
m_20 --> ext_26
m_21 --> ext_27
m_21 --> ext_28
m_21 <--> m_19
m_21 --> ext_7
m_21 --> m_53
m_21 --> ext_29
m_22 --> m_53
m_23 --> m_53
m_24 --> ext_6
m_24 <--> m_24
m_25 --> ext_8
m_26 --> m_30
m_26 --> m_58
m_27 --> ext_30
m_27 --> ext_31
m_27 --> ext_32
m_28 --> ext_33
m_29 --> m_45
m_29 --> ext_27
m_30 --> ext_23
m_30 --> ext_6
m_30 --> m_50
m_31 --> m_31
m_32 <--> m_51
m_32 --> m_31
m_33 --> m_33
m_34 --> ext_21
m_34 --> ext_6
m_34 --> ext_32
m_34 --> m_28
m_35 --> ext_9
m_35 --> ext_6
m_35 --> ext_10
m_35 --> ext_34
m_36 --> ext_9
m_36 --> ext_6
m_36 --> ext_10
m_36 <--> m_9
m_36 --> ext_7
m_36 --> ext_34
m_37 --> ext_35
m_38 --> ext_9
m_38 --> ext_6
m_38 --> ext_10
m_38 <--> m_25
m_38 --> ext_7
m_38 --> ext_34
m_39 --> ext_7
m_39 --> ext_36
m_39 --> ext_37
m_40 --> ext_23
m_40 --> ext_6
m_40 --> m_50
m_41 --> ext_38
m_41 --> ext_6
m_42 --> ext_9
m_42 --> ext_6
m_42 --> ext_10
m_42 <--> m_49
m_42 --> ext_7
m_42 --> ext_34
m_42 <--> m_1
m_43 --> ext_39
m_43 --> m_41
m_43 --> m_43
m_43 --> ext_6
m_43 --> ext_40
m_44 --> m_45
m_44 --> ext_4
m_44 --> ext_16
m_45 --> ext_41
m_45 --> ext_14
m_45 --> ext_21
m_45 --> ext_38
m_45 --> ext_42
m_45 --> ext_22
m_45 --> ext_43
m_45 --> ext_6
m_45 --> ext_44
m_46 --> ext_23
m_46 --> m_13
m_46 --> ext_45
m_46 --> m_63
m_46 --> m_5
m_46 --> ext_7
m_46 --> m_22
m_47 --> m_47
m_48 --> ext_9
m_48 --> ext_6
m_48 --> ext_10
m_48 <--> m_48
m_48 --> m_45
m_48 --> ext_4
m_48 --> ext_5
m_48 --> ext_7
m_49 --> ext_8
m_50 --> ext_6
m_51 --> ext_6
m_52 <--> m_39
m_52 --> ext_46
m_52 --> m_3
m_52 --> ext_32
m_53 --> ext_23
m_53 --> ext_6
m_53 --> ext_47
m_53 --> m_63
m_53 --> m_5
m_53 --> ext_32
m_53 --> ext_9
m_53 --> ext_7
m_53 --> ext_10
m_53 --> ext_48
m_53 <--> m_19
m_53 --> ext_49
m_53 --> ext_14
m_53 --> ext_50
m_54 --> ext_7
m_54 --> ext_36
m_56 --> ext_6
m_56 <--> m_55
m_57 --> ext_6
m_58 --> ext_6
m_59 --> ext_23
m_59 --> ext_16
m_59 --> ext_6
m_59 --> ext_51
m_59 <--> m_17
m_59 --> m_56
m_59 --> ext_52
m_59 --> m_47
m_59 --> ext_53
m_59 --> m_45
m_59 --> ext_4
m_59 --> m_23
m_59 <--> m_55
m_59 --> ext_7
m_59 --> m_44
m_59 --> ext_32
m_60 <--> m_51
m_60 --> ext_23
m_60 --> ext_6
m_60 <--> m_20
m_60 --> ext_13
m_60 --> m_56
m_60 --> ext_54
m_60 --> ext_55
m_60 --> m_47
m_60 --> ext_53
m_60 --> m_45
m_60 --> ext_4
m_60 --> ext_16
m_60 --> m_23
m_60 --> ext_56
m_60 --> ext_7
m_60 --> m_44
m_60 --> ext_32
m_61 --> ext_23
m_61 --> ext_6
m_61 --> ext_21
m_61 --> ext_57
m_61 --> ext_58
m_61 --> ext_32
m_62 <--> m_39
m_62 --> m_62
m_63 --> ext_59
m_63 --> ext_60
m_64 --> ext_7
m_64 --> ext_61
m_65 --> ext_7
m_65 --> ext_61
@enduml
```

PlantUML sources: [light theme](GuiLvcProjectController_decomposition_light.puml) · [dark theme](GuiLvcProjectController_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlay;
import me.arnavpmr.lvc.git.LvcGitRemoteOps;
import me.arnavpmr.lvc.git.LvcGitHistoryOps;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import me.arnavpmr.lvc.git.LvcCommitInfo;
import me.arnavpmr.lvc.project.LvcProjectSelectionStorage;
import java.io.IOException;
import java.util.List;
import java.util.Optional;
import javax.annotation.Nullable;
import com.mojang.blaze3d.platform.InputConstants;
import net.minecraft.client.Minecraft;
import net.minecraft.client.multiplayer.ClientLevel;
import net.minecraft.world.level.Level;
import org.lwjgl.glfw.GLFW;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcFriendlyErrors.Operation;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcBranchActionMenu;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcOperationJournal;
import me.arnavpmr.lvc.task.LvcRemoteServerApplyTask;
import me.arnavpmr.lvc.task.LvcSemanticCheckoutTask;
import me.arnavpmr.lvc.task.LvcRefreshMarker;
import me.arnavpmr.lvc.task.LvcSemanticExportTask;
import me.arnavpmr.lvc.task.LvcSemanticOverlayTask;
import me.arnavpmr.lvc.task.LvcTaskCallbacks;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
import me.arnavpmr.lvc.task.LvcTaskScheduling;
import me.arnavpmr.lvc.world.LvcWorldAccess;
import me.arnavpmr.lvc.world.LvcWorldBackend;
import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.gui.GuiMainMenu;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.litematica.selection.AreaSelection;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.gui.button.IButtonActionListener;
import fi.dy.masa.malilib.util.GuiUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- JGit and Gitmatica git layer (`LvcGitBranchOps`, `LvcGitRemoteOps`, `LvcCommitInfo`)  -  synchronous repository inspection and working-tree moves.
- Overlay layer (`LvcTrackingOverlayService`, `LvcTrackingOverlay`)  -  placement removal/focus, reusable-overlay lookup and verifier refresh.
- Task layer (`LvcOperationHandle`, `LvcOperationJournal`, `LvcSemanticExportTask`, `LvcSemanticOverlayTask`, `LvcTaskCallbacks`, `LvcTaskRegistry`, `LvcTaskScheduling`, `LvcRefreshMarker`)  -  operation gating, journal recovery state and async work.
- Litematica/Minecraft/malilib (`Minecraft`, `ClientLevel`, `DataManager`, `SchematicPlacement`, `AreaSelection`, `GuiBase`, `MessageType`, `IButtonActionListener`, `GuiUtils`, `StringUtils`) plus `InputConstants`/`GLFW`  -  screen I/O, selection lookup, shift-key detection and translated text.
- `javax.annotation.Nullable` and `LvcDiagnostics`  -  nullability contracts and debug/warn logging.

`LvcGitHistoryOps`, `Level`, `LvcRemoteServerApplyTask`, `LvcSemanticCheckoutTask`, `LvcWorldAccess` and `LvcWorldBackend` are imported but not referenced by the current method bodies; the imports are leftovers from earlier control-flow revisions and do not affect behavior.

---

## 3. Class Declaration

```java
final class GuiLvcProjectController
{
```

The class is package-private and `final`: it is an implementation detail of the `me.arnavpmr.lvc.gui` package, has no extension point, and exposes neither a public constructor nor public methods. Its fields are package-private or private so the sibling `GuiLvcProjectCommandListeners` and workflow classes can reach the controller through the dialog callbacks.

---

## 4. Instance Fields

```java
private static final int COMMIT_DESCRIPTION_DISPLAY_LINES;
private static final int COMMIT_DESCRIPTION_MAX_LINES;
private static final String LOAD_OVERLAY_OPERATION;
private static final String SEMANTIC_CHECKOUT_UNSUPPORTED_KEY;
private static final String SEMANTIC_PULL_UNSUPPORTED_KEY;
final GuiLvcProjectManager gui;
private boolean recoveryAttempted;
@Nullable private LvcOperationJournal.Entry pendingInterruptedOperation;
@Nullable private LvcOperationJournal.Operation pendingInterruptedOperationType;
```

| Field | Type | Description |
|-------|------|-------------|
| `COMMIT_DESCRIPTION_DISPLAY_LINES` | `int` | `4`; visible description lines in the commit-message dialog. |
| `COMMIT_DESCRIPTION_MAX_LINES` | `int` | `8`; hard cap on description lines. |
| `LOAD_OVERLAY_OPERATION` | `String` | `"LVC Load Overlay"`; key for the background registry slot and for `hasActiveBackgroundOperation`. |
| `SEMANTIC_CHECKOUT_UNSUPPORTED_KEY` | `String` | `"gitmatica.error.lvc_project.semantic_checkout_restore_unimplemented"`; detail for the unsupported branch checkout. |
| `SEMANTIC_PULL_UNSUPPORTED_KEY` | `String` | `"gitmatica.error.lvc_project.semantic_pull_restore_unimplemented"`; detail for the unsupported pull. |
| `gui` | `GuiLvcProjectManager` | Final back-reference assigned in the constructor; the controller mutates its package-private state fields but never replaces the screen. |
| `recoveryAttempted` | `boolean` | Set before the first recovery scan; never reset, so a second `initGui` does not re-open the dialog. |
| `pendingInterruptedOperation` | `LvcOperationJournal.Entry` | Nullable journal row; written by `setPendingInterruptedOperation`, read by `promptPendingInterruptedOperationIfNeeded`. |
| `pendingInterruptedOperationType` | `LvcOperationJournal.Operation` | Nullable parsed operation; cleared together with the entry and both must be non-null for the prompt to fire. |

---

## 5. Constructor

```java
GuiLvcProjectController(GuiLvcProjectManager gui)
```

The constructor only assigns `this.gui = gui`. It performs no repository access, starts no recovery scan and registers no listeners; the manager creates it as a field initializer and calls `buttonListener` per button during `initGui`. Because the reference is final and the controller is created after the manager's own fields, the controller can safely read `repositoryDirectory`, `projectName` and the branch state at any later point.

---

## 6. `buttonListener()`

```java
IButtonActionListener buttonListener(GuiLvcProjectButtonType type)
```

Creates a new `GuiLvcProjectCommandListeners.ButtonListener(type, this)` on every call. The manager passes each returned listener to `addButton`, so a button's identity is captured by its listener rather than looked up at click time. No listener is cached, which keeps the mapping stateless if the same button type is recreated during `initGui`.

---

## 7. `prepareHotkeyAction()`

```java
boolean prepareHotkeyAction()
```

The method first calls `refreshRepositoryState()` so the hotkey acts on current branch data. If recovery has not run yet, it sets `recoveryAttempted = true`, captures `GuiUtils.getCurrentScreen()`, and calls `LvcProjectRecoveryWorkflow.recoverInterruptedOperation(this)`. It returns `false` if recovery returned `true` (an unhandled recovery failure was already reported) or if the current screen changed because recovery opened a dialog; otherwise it returns `true` and the manager proceeds to `focusTrackingOverlay()` and `handleButton`.

---

## 8. `refreshRepositoryState()`

```java
void refreshRepositoryState()
```

All branch-related manager fields are reset to safe defaults before any repository access, and `gui.setBranchNames(List.of(LvcGitBranchOps.DEFAULT_BRANCH))` installs a one-element fallback list. The `try` block then performs five independent JGit opens through `LvcGitBranchOps`/`LvcGitRemoteOps`: detached-HEAD probe, origin URL, preferred checkout branch, HEAD pointer name and local branch list. Because they share one `catch`, a failure at any step leaves the fields it did not reach at their defaults and shows `gitmatica.error.lvc_project.history_failed` with the exception message. `gui.updateTitle()` always runs afterward, since the title embeds the checkout branch. The method is called from `initGui`, after branch mutations, after soft-load attempts and before hotkey actions.

---

## 9. `loadInitialTrackingOverlay()`

```java
void loadInitialTrackingOverlay()
```

Recovery is attempted once here as well, but this method returns immediately when it reports a failure, because the screen is about to be rebuilt. An existing `LvcRefreshMarker` means a previous overlay removal never got reloaded, so the method marks `gui.initialOverlayAttempted`, then schedules `scheduleSemanticTrackingOverlay(true, true)`. Without a marker it returns when an attempt already happened or `gui.hasHistory()` is false; otherwise it marks the attempt and schedules a non-forced load (`forceReload = false`, `startVerifier = false`). The `isOverlayLoadActiveForThisRepo` check inside the marker branch prevents `initGui` from stacking two background overlay tasks for the same repository.

---

## 10. `setPendingInterruptedOperation()`

```java
void setPendingInterruptedOperation(LvcOperationJournal.Entry entry, LvcOperationJournal.Operation operation)
```

Stores both values verbatim and logs `entry.operation()` and `entry.phase()` together with the repository path at debug level. It is called only by `LvcProjectRecoveryWorkflow` when the journal describes a world-mutating operation (`CHECKOUT`, `DISCARD`, `CLEAR`, `MERGE`, `DELETE_VERSION`). The entry is not validated here; recovery has already parsed it from `LvcOperationJournal.read`.

---

## 11. `clearPendingInterruptedOperation()`

```java
void clearPendingInterruptedOperation()
```

Assigns `null` to both pending fields. The recovery workflow calls it after a restart or abort has been accepted, so later branch actions no longer see a pending entry. There is no notification or widget refresh, because the dialog that triggered the call closes itself.

---

## 12. `promptCommitMessage()`

```java
void promptCommitMessage()
```

The detached-HEAD probe runs in its own `try`: a detached HEAD shows `detached_head_save_version` and returns without opening a dialog, while any exception is reported through `LvcGuiMessages.showTaskError(Operation.SAVE_VERSION, "commit_failed", e)`. On success it calls `openCommitMessageDialog`. This check duplicates the one performed by `LvcVersionWorkflow` so the user gets immediate feedback before typing a message.

---

## 13. `promptCheckoutSelectedCommit()`

```java
void promptCheckoutSelectedCommit()
```

Calls `requireSelectedCommit()` and returns when it yields `null`. Otherwise it calls `promptCheckoutCommit(commit)`, which delegates to `LvcCheckoutWorkflow.promptCheckoutCommit`; the workflow acquires the operation slot and runs the preflight scan before any world change.

---

## 14. `softLoadSelectedCommit()`

```java
private void softLoadSelectedCommit()
```

After `requireSelectedCommit`, the method requires `Minecraft.getInstance().level` and reports `no_world` otherwise. If `isVersionAlreadyLoaded(commit.id())` is true it shows the already-at-version notice and stops. Otherwise it performs, in order: `LvcGitBranchOps.checkoutCommitToWorkingTree`, `reattachHeadToBranchIfAtTip(gui.checkoutBranchName)` (re-attaches HEAD when the commit is that branch's tip), `removeTrackingOverlay()`, `focusHistoryCommitAfterNextRefresh(commit.id())`, `refreshRepositoryState()`, `gui.refreshHistory()`, `gui.syncBranchDropdownSelection()` and `loadTrackingOverlayAfterSoftLoad(commit.shortId())`. The `headChanged` flag is raised right after the checkout so the `catch` reports `LOAD_OVERLAY`/`tracking_failed` if the failure happened after HEAD moved, and `CHECKOUT`/`checkout_failed` if it happened before; both paths call `refreshAfterSoftLoadFailure()` first. This path intentionally does not restore blocks.

---

## 15. `promptDeleteLatestVersion()` (Commit)

```java
void promptDeleteLatestVersion(LvcCommitInfo commit)
```

A one-line delegation to `LvcVersionDeleteWorkflow.prompt(this, commit)`. That workflow re-checks the pending recovery entry, the operation slot and whether the commit is still the newest one before opening the keep-changes/delete-changes dialog, so the controller adds no guards of its own.

---

## 16. `promptDeleteLatestVersion()` (No-arg)

```java
void promptDeleteLatestVersion()
```

Delegates to `LvcVersionDeleteWorkflow.promptLatest(this)`, which re-reads history with `LvcGitHistoryOps.listCommits` and prompts for `history.get(0)`. Used by the undo-last-save hotkey and by the history list's undo affordance; errors while listing history are reported inside the workflow as `DELETE_VERSION` task errors.

---

## 17. `exportSelectedCommit()`

```java
void exportSelectedCommit()
```

Requires a selected commit, then acquires the foreground registry slot with `LvcTaskRegistry.tryAcquire("LVC Export", repositoryDirectory)`. An empty handle means another operation (foreground or background) is active, so it shows `operation_running` with `LvcTaskRegistry.activeOperationName()` and returns. Otherwise it builds an `LvcSemanticExportTask(handle, repo, commit.id(), DataManager.getSchematicsBaseDirectory(), callbacks)` whose callbacks report `exported` with `result.fileName()`, `export_failed` with the exception message, and `task_aborted`. The task is scheduled with `LvcTaskScheduling.scheduleClient` (not world-scoped) and an informational `task_started` message follows.

---

## 18. `push()`

```java
void push()
```

If `LvcGitRemoteOps.hasRemote` is false, the method opens the remote editor via `promptRemoteEdit(true)` and returns without pushing; this is the only configuration path for push. Otherwise `LvcGitRemoteOps.push` runs synchronously and success shows `gitmatica.message.lvc_project.pushed`. Exceptions are caught broadly and reported as `push_failed` with `LvcGitRemoteOps.describeRemoteFailure(e)`, which maps transport errors to a user-facing description.

---

## 19. `promptPull()`

```java
void promptPull()
```

Checks that a client level exists (`no_world` otherwise) and then calls `reportUnsupported("gitmatica.error.lvc_project.pull_failed", SEMANTIC_PULL_UNSUPPORTED_KEY)`. No remote is inspected and no task is created; the pull control is a stub in this build while branch checkout/merge use the synchronous JGit path.

---

## 20. `updateAreas()`

```java
void updateAreas()
```

The method fetches `DataManager.getSelectionManager().getCurrentSelection()` before validation, then rejects a null player (`no_player`), null level (`no_world`) and null selection (`update_areas_failed` with translated `no_selection`). Inside a `try` it checks for a detached HEAD (`update_areas_failed` with `detached_head_commit`) and computes `LvcProjectSelectionStorage.countValidSelectionRegions(selection)`; a count of zero or less is rejected with the same `no_selection` detail. It then opens a 420px `GuiLvcConfirmAction` with `GuiLvcProjectCommandListeners.UpdateAreasConfirmListener(this)` as the confirm callback, the manager as parent and `LvcOperationCoordinator.regionCountText(regionCount)` as the message argument. Exceptions during the probe or dialog construction are reported as `UPDATE_AREAS` task errors.

---

## 21. `openChangeViewer()`

```java
void openChangeViewer()
```

Calls `LvcTrackingOverlayService.requireTrackingPlacement(repositoryDirectory)`, which throws `LvcUserActionException` when no project placement is loaded, and passes the resulting `SchematicPlacement` to a new `GuiLvcChangeViewer`. Any exception is caught and shown as a `LOAD_OVERLAY` task error with `tracking_failed`, so a missing placement surfaces as a friendly message rather than a crash.

---

## 22. `promptClearArea()`

```java
void promptClearArea()
```

Delegates to `LvcAreaWorkflow.promptClearArea(this)`. That workflow acquires the `"LVC Clear Area"` handle, selects the local or remote backend, and opens the clear confirmation; the controller keeps no state for this action.

---

## 23. `openBranchSelector()`

```java
void openBranchSelector()
```

On a detached HEAD it calls `promptCheckoutBranch`, because choosing a branch is the only way forward. With an attached HEAD it calls `showNotImplemented("gitmatica.message.lvc_project.branch_selector_not_implemented")`; the functional selector is the dropdown widget created by `GuiLvcProjectManager`, so this button is a stub for a future dedicated screen.

---

## 24. `handleBranchDropdownSelection()`

```java
void handleBranchDropdownSelection(String branchName)
```

Blank input only re-syncs the dropdown through `gui.syncBranchDropdownSelection()`. A pending interrupted operation is offered first; if the recovery dialog opens, the dropdown is re-synced and the selection is abandoned. The method then logs the repository, selected, current and detached state, reads the left-shift state with `isLeftShiftDown()`, and rejects the selection with `operation_running` (plus a re-sync) while `LvcTaskRegistry.hasActiveOperation()` is true. A shifted selection calls `softLoadBranch`; otherwise `LvcCheckoutWorkflow.promptCheckoutBranch` performs the full checkout (preflight scan, world restore, journal entry).

---

## 25. `softLoadBranch()`

```java
private void softLoadBranch(String branchName)
```

The branch name is trimmed and the method requires a client level, re-syncing the dropdown and showing `no_world` otherwise. It resolves the tip with `LvcGitBranchOps.localBranchTipCommitId`; when `isBranchAlreadyLoaded(branchName, targetCommitId)` is true it re-syncs and shows the already-at-version notice. Otherwise it calls `checkoutBranchToWorkingTree`, sets `headChanged`, removes the overlay, focuses the commit in history after the next refresh, refreshes state/history, re-syncs and schedules the overlay load with `shortCommitId(targetCommitId)`. As in the commit soft load, failures after the checkout map to `LOAD_OVERLAY`/`tracking_failed` and earlier failures to `CHECKOUT_BRANCH`/`checkout_failed`, after `refreshAfterSoftLoadFailure`.

---

## 26. `refreshAfterSoftLoadFailure()`

```java
private void refreshAfterSoftLoadFailure()
```

Calls `refreshRepositoryState()`, `gui.refreshHistory()` and `gui.syncBranchDropdownSelection()` in that order. The state refresh makes the dropdown show the branch that is actually checked out after a partial failure, and the history refresh drops rows that no longer match.

---

## 27. `handleBranchMenuAction()`

```java
void handleBranchMenuAction(WidgetLvcBranchActionMenu.Action action)
```

The branch action menu is closed before anything else, so a click can never leave the popup open. A pending interrupted operation takes precedence and suppresses the chosen action. After a debug log the method switches over the four `WidgetLvcBranchActionMenu.Action` constants, calling `promptCreateBranch`, `promptDeleteBranch`, `promptRenameBranch` or `promptMergeBranch`; the enum is exhaustive, so no default branch is needed.

---

## 28. `promptCreateBranch()`

```java
private void promptCreateBranch()
```

Rejects the action with `operation_running` while any LVC operation is active, then calls `gui.blurBranchOverlayInputs()` to drop focus from the history search field. It opens a 256px `GuiLvcTextInputDialog` with the `create_branch` title, empty initial text, the manager as parent, `this::validateCreateBranchName` as the live validator and `this::createBranch` as the submit consumer; `-1` leaves the length limit to the dialog.

---

## 29. `promptDeleteBranch()`

```java
private void promptDeleteBranch()
```

The active-operation guard runs first. `deletableBranchNames()` supplies the candidates; an empty list shows `gitmatica.message.lvc_project.delete_branch_no_candidates` and stops. Otherwise it logs the candidate count, blurs the overlay inputs and opens `GuiLvcDeleteBranchDialog(this, branches)`, which calls back into `deleteBranch`.

---

## 30. `promptRenameBranch()`

```java
private void promptRenameBranch()
```

Same guard order as the delete path, using `renameableBranchNames()` (the current branch is not protected). An empty list shows `rename_branch_no_candidates`; otherwise `GuiLvcRenameBranchDialog(this, branches, attachedHeadBranchName())` is opened after blurring the overlay inputs, so the dialog can preselect the checked-out branch.

---

## 31. `promptMergeBranch()`

```java
private void promptMergeBranch()
```

Checks the active-operation slot, then rejects a detached HEAD with `merge_branch_detached` because a merge needs a current branch. `mergeableBranchNames()` excludes that branch; an empty result shows `merge_branch_no_candidates`, otherwise `GuiLvcMergeBranchDialog(this, branches)` is opened after blurring the overlay inputs.

---

## 32. `createBranch()`

```java
boolean createBranch(String branchName)
```

Calls `LvcGitBranchOps.createAndCheckoutBranch`, which normalizes and validates the name, refuses a repository without commits, creates the branch from `HEAD` and checks it out. The controller then refreshes state and history, calls `gui.initGui()` (which rebuilds the screen and refreshes state again), shows `branch_created` with the normalized name, and returns `true`. Any exception shows `create_branch_failed` with its message, logs the input and returns `false` so the dialog stays open.

---

## 33. `validateCreateBranchName()`

```java
@Nullable
String validateCreateBranchName(String branchName)
```

Null or blank input returns the translated `branch_name_required` text. Otherwise it calls `LvcGitBranchOps.validateNewBranchName`, which throws `IllegalArgumentException` for `HEAD`, a `refs/` prefix, whitespace, an invalid ref name or an existing branch (case-insensitive); the message is returned verbatim. Any other exception is treated as a transient repository problem: the method logs it as deferred-to-runtime and returns `null`, letting creation surface the real error in context.

---

## 34. `deleteBranch()`

```java
@Nullable
String deleteBranch(@Nullable String branchName)
```

Rejects an active operation and blank input (`delete_branch_required`) with a `null` result. It calls `LvcGitBranchOps.deleteBranch`, which normalizes the name, refuses a non-existent branch and refuses to delete the checked-out branch. On success it refreshes state/history, calls `gui.initGui()`, logs the deleted name and returns it; exceptions show `delete_branch_failed` and return `null`.

---

## 35. `renameBranch()`

```java
boolean renameBranch(@Nullable String oldBranchName, String newBranchName)
```

Three early exits mirror the validation contract: active operation, blank source (`rename_branch_required`), blank target (`rename_branch_name_required`), each returning `false`. It then calls `LvcGitBranchOps.renameBranch`, which also compares the normalized names and validates the target, refreshes state/history, rebuilds the screen and shows `branch_renamed` with both names. Failures show `rename_branch_failed` and return `false`. The method deliberately does not reject a detached HEAD.

---

## 36. `validateRenameBranchInputs()`

```java
@Nullable
String validateRenameBranchInputs(@Nullable String oldBranchName, String newBranchName)
```

Validates in order: missing source (`rename_branch_required`), missing target (`rename_branch_name_required`), equal trimmed names (`rename_branch_same_name`). It then defers to `LvcGitBranchOps.validateNewBranchName` for the target and returns that `IllegalArgumentException` message; other exceptions are logged as deferred and return `null`. The equality check runs before repository access so an unchanged name never reaches JGit.

---

## 37. `mergeBranch()`

```java
boolean mergeBranch(@Nullable String sourceBranchName)
```

Null or blank input shows `merge_branch_required` and returns `false`. Otherwise it calls `LvcMergeWorkflow.mergeBranch(this, sourceBranchName)` and returns `true` unconditionally. That return value means "the workflow was invoked", not "the merge succeeded": the workflow re-checks the operation slot, detached HEAD, player and world, then starts a semantic scan and reports its own success or failure later.

---

## 38. `deletableBranchNames()`

```java
private List<String> deletableBranchNames()
```

The protected branch is `gui.headPointerName` when HEAD is attached and `null` when detached, so no branch is protected in detached state. The loop keeps non-null, non-blank, non-duplicate names that differ from the protected branch and copies the result with `List.copyOf`. Returning an immutable list keeps the dialog from mutating screen state.

---

## 39. `renameableBranchNames()`

```java
private List<String> renameableBranchNames()
```

Filters `gui.branchNames` for non-null, non-blank, non-duplicate entries only; the attached branch is included because renaming the branch you are on is allowed. The result is an immutable copy.

---

## 40. `mergeableBranchNames()`

```java
private List<String> mergeableBranchNames()
```

Identical filtering to `deletableBranchNames`: the attached branch is protected and duplicates/blanks are dropped. The separate method exists so the two dialogs can diverge later without changing call sites.

---

## 41. `attachedHeadBranchName()`

```java
@Nullable
private String attachedHeadBranchName()
```

Returns `null` when `gui.detachedHead` is true or `gui.headPointerName` is null/blank, otherwise the name. `GuiLvcRenameBranchDialog` uses it to preselect the branch currently checked out; the dialog itself keeps the value nullable.

---

## 42. `showNotImplemented()`

```java
void showNotImplemented(String key)
```

A thin wrapper over `LvcGuiMessages.show(MessageType.INFO, key)`. It exists so stub buttons share one call site and can be swapped to real behavior without touching the dispatcher.

---

## 43. `showFullReleaseFeature()`

```java
void showFullReleaseFeature()
```

Shows `gitmatica.message.lvc_project.full_release_feature` as `INFO`. It is the handler for `VIEW_DIFFS`, `REVERT_CHANGES` and `PROJECT_SETTINGS`, which are present in the layout but reserved for a later release.

---

## 44. `removeTrackingOverlay()`

```java
void removeTrackingOverlay() throws IOException
```

Calls `LvcTrackingOverlayService.removeTrackingOverlay(repositoryDirectory)`, which writes the `overlay_reload` refresh marker and removes the Litematica placement plus its schematic while preserving the cached origin for reuse. It then clears `gui.trackingOverlay`; the marker write can throw `IOException`, which propagates to the caller (the soft-load paths catch it as a checkout/tracking failure). The manager does not refresh the status label here.

---

## 45. `closeTrackingOverlay()`

```java
void closeTrackingOverlay()
```

Calls the service's `closeTrackingOverlay`, the variant that removes the placement without a refresh marker and drops the cached origin, then nulls `gui.trackingOverlay`. Used when the project screen is closed (`CLOSE_PROJECT`) so the project does not reopen with a stale overlay; unlike `removeTrackingOverlay` it is not part of the commit/reload cycle.

---

## 46. `focusTrackingOverlay()`

```java
void focusTrackingOverlay()
```

Delegates to `LvcTrackingOverlayService.focusTrackingOverlay(repositoryDirectory)` and ignores the returned boolean. If the overlay is not registered, or its placement disappeared from Litematica's placement manager, the service returns `false` and nothing visible happens; callers use this for its side effect of selecting the placement in the Litematica UI.

---

## 47. `promptCheckoutBranch()`

```java
private void promptCheckoutBranch()
```

Requires a client level (`no_world` otherwise) and then calls `reportUnsupported("gitmatica.error.lvc_project.checkout_failed", SEMANTIC_CHECKOUT_UNSUPPORTED_KEY)`. It is only reached from `openBranchSelector` on a detached HEAD, and it is a stub for a checkout screen that is not implemented in this build.

---

## 48. `openCommitMessageDialog()`

```java
private void openCommitMessageDialog()
```

Constructs `GuiLvcCommitMessageDialog(256, COMMIT_DESCRIPTION_DISPLAY_LINES, COMMIT_DESCRIPTION_MAX_LINES, "gitmatica.gui.title.lvc_project.commit_message", "", "", LvcOperationCoordinator.confirmParent(this), new GuiLvcProjectCommandListeners.CommitMessageSetter(this))`. Both the title and description fields start empty; the setter rejects a blank title with `commit_failed` and otherwise composes `title + "\n\n" + description` (or just the title) before calling `commitStoredSelectionWithCurrentSelectionFallback`. `confirmParent` falls back to the current screen when the manager itself is not the active screen.

---

## 49. `commitStoredSelectionWithCurrentSelectionFallback()`

```java
void commitStoredSelectionWithCurrentSelectionFallback(String message)
```

Yields to a pending interrupted operation, then calls `LvcVersionWorkflow.commitStoredSelectionWithCurrentSelectionFallback(this, message)`. That workflow requires a player and world, acquires `"LVC Save Version"`, re-checks the detached HEAD, and schedules an `LvcSemanticCommitTask` that captures the stored selection with the current selection as fallback. The controller only regains control through the task callbacks, which reload the overlay and refresh history.

---

## 50. `promptRemoteEdit()`

```java
private void promptRemoteEdit(boolean pushAfterSave)
```

Reads the current origin URL through `LvcGitRemoteOps.remoteOriginUrl`, substitutes `""` when there is none, and opens a 512px `GuiLvcTextInputDialog` with the `remote_url` title, that value as initial text, the manager as parent, a validator that always returns `null` (the dialog accepts any text) and `new GuiLvcProjectCommandListeners.RemoteUrlSetter(this, pushAfterSave)`. A failure while reading the URL is caught and shown as `remote_failed` with the exception message.

---

## 51. `reportUnsupported()`

```java
private void reportUnsupported(String errorKey, String detailKey)
```

Shows `MessageType.ERROR` with `errorKey` and `StringUtils.translate(detailKey)` as the single format argument. Centralizing the two-key pattern keeps the pull and checkout stubs consistent and translatable.

---

## 52. `updateAreasFromCurrentSelection()`

```java
void updateAreasFromCurrentSelection()
```

Yields to a pending interrupted operation, then delegates to `LvcVersionWorkflow.updateAreasFromCurrentSelection(this)`. That workflow validates player/world/selection, acquires `"LVC Update Areas"`, re-checks the detached HEAD and schedules an `LvcSemanticCommitTask` in `UPDATE_AREAS` mode; on success the controller is asked to reload the overlay and rebuild the screen.

---

## 53. `loadTrackingOverlay()`

```java
void loadTrackingOverlay()
```

Calls `scheduleSemanticTrackingOverlay(true, true, null)`: the overlay is rebuilt rather than reused, the verifier is started, and no soft-load message is emitted. It is the standard path after commits, area updates and explicit overlay reloads.

---

## 54. `loadTrackingOverlayAfterSoftLoad()`

```java
private void loadTrackingOverlayAfterSoftLoad(String commitId)
```

Calls `scheduleSemanticTrackingOverlay(true, true, commitId)`. Passing the short commit id makes the task's success callback show `soft_loaded_version` with that id and the pre-scheduling info message `soft_load_started`; the overlay itself is rebuilt because the commit changed.

---

## 55. `refreshTrackingOverlayAfterWorldMutation()`

```java
void refreshTrackingOverlayAfterWorldMutation()
```

With no client level it simply calls `focusTrackingOverlay()` and returns. Otherwise it tries `LvcTrackingOverlayService.refreshVerifierIfCurrent(repositoryDirectory, clientLevel, this)`, which restarts the verifier on the currently tracked overlay instead of rebuilding it; a non-null overlay is stored in `gui.trackingOverlay`, the status label is recomputed and the refresh marker cleared. A null result or an exception (logged at debug) falls through to the full `loadTrackingOverlay()`.

---

## 56. `scheduleSemanticTrackingOverlay()` (boolean, boolean)

```java
private void scheduleSemanticTrackingOverlay(boolean forceReload, boolean startVerifier)
```

Forwards to the three-argument overload with `softLoadedCommitId = null`. It exists so the common two-flag call sites do not have to pass a typed null literal.

---

## 57. `scheduleSemanticTrackingOverlay()` (boolean, boolean, String)

```java
private void scheduleSemanticTrackingOverlay(boolean forceReload, boolean startVerifier,
                                             @Nullable String softLoadedCommitId)
```

Requires `Minecraft.getInstance().level`, showing `no_world` otherwise. When `forceReload` is false it first asks `LvcTrackingOverlayService.getReusableSemanticTrackingOverlay`; a reusable, cache-current overlay is installed, the status label is updated and the refresh marker cleared, and an exception from that lookup is reported as `LOAD_OVERLAY`/`tracking_failed` with an immediate return. If a foreground operation is active it logs and defers, relying on a later `initGui` to retry. It then acquires the background slot via `LvcTaskRegistry.tryAcquireBackground("LVC Load Overlay", repositoryDirectory)`; an empty handle with an existing overlay load for this repo is treated as a duplicate and returns quietly, while any other conflict shows `operation_running`. On success it sets `gui.trackingStatus` to `tracking_loading`, builds `LvcSemanticOverlayTask(handle, repo, gui.projectName, clientLevel, gui, startVerifier, forceReload, callbacks)`, schedules it with `LvcTaskScheduling.scheduleForWorld`, and emits `soft_load_started` before completion when a soft-loaded id was supplied. The success callback installs the overlay, updates the status, clears the marker and optionally shows `soft_loaded_version`; the failure callback reports `tracking_failed`; the aborted callback only logs.

---

## 58. `isOverlayLoadActiveForThisRepo()`

```java
private boolean isOverlayLoadActiveForThisRepo()
```

Returns `LvcTaskRegistry.hasActiveBackgroundOperation(LOAD_OVERLAY_OPERATION, repositoryDirectory)`. The registry compares normalized absolute paths and the exact operation name, so an overlay load for a different project is not mistaken for this one.

---

## 59. `clearRefreshMarkerAfterOverlay()`

```java
private void clearRefreshMarkerAfterOverlay()
```

Calls `LvcRefreshMarker.delete(repositoryDirectory)`. Any exception is swallowed after a warn-level log, because the marker is advisory: the overlay has already been installed and a leftover marker only causes one extra reload on the next screen open.

---

## 60. `discardChanges()`

```java
void discardChanges()
```

Yields to the pending recovery prompt, then calls `LvcAreaWorkflow.discardChanges(this)`. That workflow opens a confirmation dialog and schedules either the direct semantic discard task or the remote apply task depending on `LvcWorldBackend.resolve`.

---

## 61. `requireSelectedCommit()`

```java
@Nullable
private LvcCommitInfo requireSelectedCommit()
```

Returns `gui.selectedCommit` when non-null; otherwise shows `gitmatica.message.lvc_project.no_commit_selected` as `INFO` and returns `null`. Callers treat `null` as "stop", so the message is the only feedback needed.

---

## 62. `promptCheckoutCommit()`

```java
private void promptCheckoutCommit(LvcCommitInfo commit)
```

A direct delegation to `LvcCheckoutWorkflow.promptCheckoutCommit(this, commit)`. The workflow requires a world, acquires `"LVC Checkout"`, rejects an already-loaded version, chooses the direct or remote backend path, and schedules the preflight scan; this method adds no policy.

---

## 63. `checkoutCommit()`

```java
void checkoutCommit(LvcCommitInfo commit)
```

Yields to a pending interrupted operation before delegating to `LvcCheckoutWorkflow.checkoutCommit(this, commit)`, which currently forwards to `promptCheckoutCommit`. The separate entry point exists for dialog callbacks that must honour the recovery gate; `resetWorkingTreeThenCheckoutCommit` deliberately calls this overload after its reset.

---

## 64. `resetWorkingTreeThenCheckoutCommit()`

```java
void resetWorkingTreeThenCheckoutCommit(LvcCommitInfo commit)
```

Yields to the pending recovery prompt, then hard-resets the working tree with `LvcGitBranchOps.resetWorkingTreeToHead` and calls `checkoutCommit(commit)`. The reset discards uncommitted files, so it is used by the "discard local changes and load version" confirmation; a reset failure is reported as `CHECKOUT`/`checkout_failed` and the checkout is skipped.

---

## 65. `updateTrackingStatusAfterRestore()`

```java
void updateTrackingStatusAfterRestore()
```

With no overlay it sets `gui.trackingStatus` to the empty string. When `trackingOverlay.verifierStarted()` is true it distinguishes a finished verifier (zero errors gives `tracking_clean`, otherwise `tracking_dirty` with `getTotalErrors()`) from a running one (`tracking_checking` with `placement().getName()`). If no verifier was started it shows `tracking_loaded` with the placement name. The label is only presentation; no overlay state is mutated.

---

## 66. `handleButton()`

```java
void handleButton(GuiLvcProjectButtonType type)
```

The first gate rejects any type other than `LITEMATICA_MENU` while `LvcTaskRegistry.hasActiveOperation()`, showing `operation_running`. The second gate runs `promptPendingInterruptedOperationIfNeeded` for every type except `CLOSE_PROJECT` and `LITEMATICA_MENU`, so closing the screen or opening the Litematica menu cannot be blocked by a recovery dialog. The exhaustive switch then routes: `SAVE_VERSION` → `promptCommitMessage`; `DISCARD_CHANGES` → `discardChanges`; `CLEAR_AREA` → `promptClearArea`; `EXPORT` → `exportSelectedCommit`; `PUSH` → `push`; `PULL` → `promptPull`; `BRANCH_SELECTOR` → `openBranchSelector`; `CHECKOUT_VERSION` → `softLoadSelectedCommit` when left shift is down, else `promptCheckoutSelectedCommit`; `VIEW_CHANGES` → `openChangeViewer`; `VIEW_DIFFS`, `REVERT_CHANGES`, `PROJECT_SETTINGS` → `showFullReleaseFeature`; `PROJECT_EDITOR` → `GuiBase.openGui(new GuiLvcProjectEditor(gui.repositoryDirectory, gui.projectName))`; `CLOSE_PROJECT` → `closeTrackingOverlay` then `GuiLvcProjectBrowser`; `LITEMATICA_MENU` → `GuiMainMenu`. Note that `EXPORT` and `CHECKOUT_VERSION` re-check their own preconditions inside the delegated methods.

---

## 67. `isLeftShiftDown()`

```java
private static boolean isLeftShiftDown()
```

Reads the physical key state through `InputConstants.isKeyDown(Minecraft.getInstance().getWindow(), GLFW.GLFW_KEY_LEFT_SHIFT)`. It is called at the moment of a button click or dropdown selection rather than cached, so the modifier reflects the key state at activation. Only the left shift key is recognized; right shift does not trigger the soft-load paths.

---

## 68. `shortCommitId()`

```java
private static String shortCommitId(String commitId)
```

Returns `commitId.substring(0, Math.min(8, commitId.length()))`. The method assumes a non-null id (callers pass repository hashes) and is safe for ids shorter than eight characters. It is used for the soft-load and already-at-version messages only.

---

## 69. `isVersionAlreadyLoaded()`

```java
boolean isVersionAlreadyLoaded(String commitId) throws IOException
```

Returns the conjunction of `LvcGitBranchOps.headMatchesCommit(repositoryDirectory, commitId)` and `LvcTrackingOverlayService.isCurrentTrackingOverlayLoaded(repositoryDirectory)`. Both checks open repository state, so the method declares `IOException`; a failure propagates to the soft-load callers, which report it as a checkout/overlay error. Matching HEAD alone is not enough, because the overlay may have been removed without a reload.

---

## 70. `isBranchAlreadyLoaded()`

```java
boolean isBranchAlreadyLoaded(String branchName, String commitId) throws IOException
```

Requires `isVersionAlreadyLoaded(commitId)`, an attached HEAD (`!LvcGitBranchOps.isDetachedHead`) and `branchName` equal to `LvcGitBranchOps.headPointerName(repositoryDirectory)`. The commit check alone would treat a detached checkout at the branch tip as loaded, so the extra attached-HEAD comparison keeps `softLoadBranch` from re-running `checkoutBranchToWorkingTree` when the user is already on that branch.

---

## 71. `showAlreadyAtVersion()`

```java
void showAlreadyAtVersion(String commitId)
```

Shows `gitmatica.message.lvc_project.already_at_version` with `shortCommitId(commitId)` as `MessageType.ERROR`. The severity is inherited from the uniform message helper used by the soft-load guards; the text is informational. Both `softLoadSelectedCommit` and `softLoadBranch` call it before mutating anything.

---

## 72. `promptPendingInterruptedOperationIfNeeded()`

```java
boolean promptPendingInterruptedOperationIfNeeded()
```

Reads the two pending fields into locals and returns `false` if either is null, which is the normal case when no journal entry survived. Otherwise it logs the entry's operation and phase and opens `LvcProjectRecoveryWorkflow.promptPendingInterruptedOperation(this, entry, operation)`, which builds a `GuiLvcRecoveryDialog` with restart, abort and cancel callbacks. It returns `true` so the caller stops; it does not clear the fields, because the cancel path intentionally keeps the prompt armed for the next action.
