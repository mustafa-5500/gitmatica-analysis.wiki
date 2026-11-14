# GuiLvcProjectController

> **Software Detailed Documentation:** [GuiLvcProjectController_SDD.md](./GuiLvcProjectController_SDD.md)  
> **Source File:** [GuiLvcProjectController.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcProjectController.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcProjectController (Constructor)](#guilvcprojectcontroller-constructor)
- [buttonListener](#buttonlistener)
- [prepareHotkeyAction](#preparehotkeyaction)
- [refreshRepositoryState](#refreshrepositorystate)
- [loadInitialTrackingOverlay](#loadinitialtrackingoverlay)
- [setPendingInterruptedOperation](#setpendinginterruptedoperation)
- [clearPendingInterruptedOperation](#clearpendinginterruptedoperation)
- [promptCommitMessage](#promptcommitmessage)
- [promptCheckoutSelectedCommit](#promptcheckoutselectedcommit)
- [softLoadSelectedCommit](#softloadselectedcommit)
- [promptDeleteLatestVersion (Commit)](#promptdeletelatestversion-commit)
- [promptDeleteLatestVersion (No-arg)](#promptdeletelatestversion-no-arg)
- [exportSelectedCommit](#exportselectedcommit)
- [push](#push)
- [promptPull](#promptpull)
- [updateAreas](#updateareas)
- [openChangeViewer](#openchangeviewer)
- [promptClearArea](#promptcleararea)
- [openBranchSelector](#openbranchselector)
- [handleBranchDropdownSelection](#handlebranchdropdownselection)
- [softLoadBranch](#softloadbranch)
- [refreshAfterSoftLoadFailure](#refreshaftersoftloadfailure)
- [handleBranchMenuAction](#handlebranchmenuaction)
- [promptCreateBranch](#promptcreatebranch)
- [promptDeleteBranch](#promptdeletebranch)
- [promptRenameBranch](#promptrenamebranch)
- [promptMergeBranch](#promptmergebranch)
- [createBranch](#createbranch)
- [validateCreateBranchName](#validatecreatebranchname)
- [deleteBranch](#deletebranch)
- [renameBranch](#renamebranch)
- [validateRenameBranchInputs](#validaterenamebranchinputs)
- [mergeBranch](#mergebranch)
- [deletableBranchNames](#deletablebranchnames)
- [renameableBranchNames](#renameablebranchnames)
- [mergeableBranchNames](#mergeablebranchnames)
- [attachedHeadBranchName](#attachedheadbranchname)
- [showNotImplemented](#shownotimplemented)
- [showFullReleaseFeature](#showfullreleasefeature)
- [removeTrackingOverlay](#removetrackingoverlay)
- [closeTrackingOverlay](#closetrackingoverlay)
- [focusTrackingOverlay](#focustrackingoverlay)
- [promptCheckoutBranch](#promptcheckoutbranch)
- [openCommitMessageDialog](#opencommitmessagedialog)
- [commitStoredSelectionWithCurrentSelectionFallback](#commitstoredselectionwithcurrentselectionfallback)
- [promptRemoteEdit](#promptremoteedit)
- [reportUnsupported](#reportunsupported)
- [updateAreasFromCurrentSelection](#updateareasfromcurrentselection)
- [loadTrackingOverlay](#loadtrackingoverlay)
- [loadTrackingOverlayAfterSoftLoad](#loadtrackingoverlayaftersoftload)
- [refreshTrackingOverlayAfterWorldMutation](#refreshtrackingoverlayafterworldmutation)
- [scheduleSemanticTrackingOverlay (boolean, boolean)](#schedulesemantictrackingoverlay-boolean-boolean)
- [scheduleSemanticTrackingOverlay (boolean, boolean, String)](#schedulesemantictrackingoverlay-boolean-boolean-string)
- [isOverlayLoadActiveForThisRepo](#isoverlayloadactiveforthisrepo)
- [clearRefreshMarkerAfterOverlay](#clearrefreshmarkerafteroverlay)
- [discardChanges](#discardchanges)
- [requireSelectedCommit](#requireselectedcommit)
- [promptCheckoutCommit](#promptcheckoutcommit)
- [checkoutCommit](#checkoutcommit)
- [resetWorkingTreeThenCheckoutCommit](#resetworkingtreethencheckoutcommit)
- [updateTrackingStatusAfterRestore](#updatetrackingstatusafterrestore)
- [handleButton](#handlebutton)
- [isLeftShiftDown](#isleftshiftdown)
- [shortCommitId](#shortcommitid)
- [isVersionAlreadyLoaded](#isversionalreadyloaded)
- [isBranchAlreadyLoaded](#isbranchalreadyloaded)
- [showAlreadyAtVersion](#showalreadyatversion)
- [promptPendingInterruptedOperationIfNeeded](#promptpendinginterruptedoperationifneeded)
- [See Also](#see-also)


## Usage

`GuiLvcProjectController` is the action layer behind the Gitmatica project screen: it turns button presses, hotkeys, branch-dropdown choices and dialog callbacks into JGit reads, task scheduling, overlay reloads and user messages. `GuiLvcProjectManager` owns one instance (constructed with `this`) and delegates every click, hotkey and initial overlay load to it, while the controller writes the shared UI state held by the manager (`detachedHead`, `branchNames`, `trackingOverlay`, `trackingStatus`, ...). All methods run on the client thread, so repository inspection and the working-tree checkouts performed directly here are synchronous; long-running work is handed to `LvcTaskScheduling`. Callers must have an open project repository and, for world-mutating actions, a loaded client level; most entry points additionally refuse to start when `LvcTaskRegistry.hasActiveOperation()` is true.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcProjectController.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `COMMIT_DESCRIPTION_DISPLAY_LINES` (`int`)  -  `4`; number of visible description lines requested from `GuiLvcCommitMessageDialog`.
- `COMMIT_DESCRIPTION_MAX_LINES` (`int`)  -  `8`; maximum description lines the commit-message dialog accepts.
- `LOAD_OVERLAY_OPERATION` (`String`)  -  `"LVC Load Overlay"`; name used to acquire and probe the background `LvcTaskRegistry` slot for overlay loads.
- `SEMANTIC_CHECKOUT_UNSUPPORTED_KEY` (`String`)  -  `"gitmatica.error.lvc_project.semantic_checkout_restore_unimplemented"`; detail shown when a branch checkout cannot be performed in the current build.
- `SEMANTIC_PULL_UNSUPPORTED_KEY` (`String`)  -  `"gitmatica.error.lvc_project.semantic_pull_restore_unimplemented"`; detail shown when pull is requested.
- `gui` (`GuiLvcProjectManager`)  -  Package-private final back-reference to the owning screen; every repository path, branch list and overlay field read by the controller comes from it.
- `recoveryAttempted` (`boolean`)  -  One-shot guard ensuring the interrupted-operation journal is inspected at most once per screen instance.
- `pendingInterruptedOperation` (`LvcOperationJournal.Entry`)  -  `@Nullable` journal entry kept after recovery found a world-mutating operation, until the recovery dialog resolves.
- `pendingInterruptedOperationType` (`LvcOperationJournal.Operation`)  -  `@Nullable` parsed operation that matches the pending entry; both fields are set and cleared together.

---

## GuiLvcProjectController (Constructor)

### Signature
```java
GuiLvcProjectController(GuiLvcProjectManager gui)
```

### Description
Stores the owning screen reference and performs no repository access, validation or listener registration. The manager constructs it once as a field initializer, so the controller has the same lifetime as the screen.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gui` | `GuiLvcProjectManager` | Owning project screen; all shared state and the repository path are read through it. |

### Returns
`GuiLvcProjectController` instance.

---

## buttonListener

### Signature
```java
IButtonActionListener buttonListener(GuiLvcProjectButtonType type)
```

### Description
Creates a `GuiLvcProjectCommandListeners.ButtonListener` bound to the button type and this controller. A fresh listener is returned on every call, so each button widget owns its own instance.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `GuiLvcProjectButtonType` | Button identity that the listener passes back to `handleButton`. |

### Returns
`IButtonActionListener` that routes activation to `handleButton(type)`.

---

## prepareHotkeyAction

### Signature
```java
boolean prepareHotkeyAction()
```

### Description
Refreshes the repository state, then runs the one-shot interrupted-operation recovery if it has not run yet. Returns `false` when recovery reported an error or opened a dialog (detected by `GuiUtils.getCurrentScreen()` changing), which tells the manager to drop the hotkey action; otherwise returns `true`.

### Parameters
None.

### Returns
`true` when the hotkey action may proceed.

---

## refreshRepositoryState

### Signature
```java
void refreshRepositoryState()
```

### Description
Resets the manager's branch fields to defaults (`detachedHead = false`, branch and checkout names `"main"`, `remoteUrl = null`, `branchNames = ["main"]`), then re-reads them from the repository through `LvcGitBranchOps` and `LvcGitRemoteOps`. The five reads share one `try` block, so an exception leaves the remaining fields at their defaults and shows `gitmatica.error.lvc_project.history_failed`; `gui.updateTitle()` runs in all cases.

### Parameters
None.

### Returns
`void`

---

## loadInitialTrackingOverlay

### Signature
```java
void loadInitialTrackingOverlay()
```

### Description
Runs interrupted-operation recovery once, then either honours an existing `LvcRefreshMarker` by scheduling a forced overlay reload, or schedules a non-forced load once per screen instance when the project has history. If an overlay load for this repository is already active, it returns without scheduling so `initGui` cannot duplicate the task.

### Parameters
None.

### Returns
`void`

---

## setPendingInterruptedOperation

### Signature
```java
void setPendingInterruptedOperation(LvcOperationJournal.Entry entry, LvcOperationJournal.Operation operation)
```

### Description
Records the journal entry and parsed operation that later drive the recovery prompt, and logs their operation/phase at debug level. Called by `LvcProjectRecoveryWorkflow.recoverInterruptedOperation` for world-mutating operations only.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `LvcOperationJournal.Entry` | Journal row read from the repository; must not be null. |
| `operation` | `LvcOperationJournal.Operation` | Parsed `entry.operation()` value used to choose the recovery path. |

### Returns
`void`

---

## clearPendingInterruptedOperation

### Signature
```java
void clearPendingInterruptedOperation()
```

### Description
Clears both pending recovery fields, re-arming the branch/button gate so the next action is not blocked. Called after the recovery dialog's restart or abort path has committed to a decision.

### Parameters
None.

### Returns
`void`

---

## promptCommitMessage

### Signature
```java
void promptCommitMessage()
```

### Description
Refuses to open the commit dialog when `LvcGitBranchOps.isDetachedHead` reports a detached HEAD (`gitmatica.error.lvc_project.detached_head_save_version`). A failure of that check is reported as a `SAVE_VERSION` task error; otherwise the commit-message dialog is opened.

### Parameters
None.

### Returns
`void`

---

## promptCheckoutSelectedCommit

### Signature
```java
void promptCheckoutSelectedCommit()
```

### Description
Requires a selected commit (showing `gitmatica.message.lvc_project.no_commit_selected` when there is none) and delegates to `LvcCheckoutWorkflow.promptCheckoutCommit`, which runs the preflight scan before restoring the world.

### Parameters
None.

### Returns
`void`

---

## softLoadSelectedCommit

### Signature
```java
private void softLoadSelectedCommit()
```

### Description
Checks out the selected commit into the working tree without restoring blocks, re-attaches HEAD to the checkout branch when the commit is a branch tip, removes the tracking overlay, and schedules a fresh overlay load. It skips the work when `isVersionAlreadyLoaded` already matches. On failure it refreshes the screen and reports either `LOAD_OVERLAY`/`tracking_failed` (if the working tree already moved) or `CHECKOUT`/`checkout_failed`.

### Parameters
None.

### Returns
`void`

---

## promptDeleteLatestVersion (Commit)

### Signature
```java
void promptDeleteLatestVersion(LvcCommitInfo commit)
```

### Description
Delegates to `LvcVersionDeleteWorkflow.prompt`, which validates that the commit is the latest one and opens the keep-changes / delete-changes dialog.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `LvcCommitInfo` | Commit row the user asked to undo; must not be null. |

### Returns
`void`

---

## promptDeleteLatestVersion (No-arg)

### Signature
```java
void promptDeleteLatestVersion()
```

### Description
Delegates to `LvcVersionDeleteWorkflow.promptLatest`, which re-reads history and prompts for the newest commit. Used by the undo-last-save hotkey and the history-list undo action.

### Parameters
None.

### Returns
`void`

---

## exportSelectedCommit

### Signature
```java
void exportSelectedCommit()
```

### Description
Acquires the foreground operation slot as `"LVC Export"` and schedules an `LvcSemanticExportTask` that writes a `.litematic` into `DataManager.getSchematicsBaseDirectory()`. Reports `operation_running` when the slot is busy, `exported` with `result.fileName()` on success, `export_failed` on failure, and `task_aborted` when cancelled.

### Parameters
None.

### Returns
`void`

---

## push

### Signature
```java
void push()
```

### Description
Pushes the current branch with `LvcGitRemoteOps.push` and shows `gitmatica.message.lvc_project.pushed`. When no origin remote exists it opens the remote-URL editor with `pushAfterSave = true` instead of failing; any exception is shown as `push_failed` with `LvcGitRemoteOps.describeRemoteFailure(e)`.

### Parameters
None.

### Returns
`void`

---

## promptPull

### Signature
```java
void promptPull()
```

### Description
Requires a client level, then reports the pull action as unsupported in this build using `SEMANTIC_PULL_UNSUPPORTED_KEY`. No remote is contacted.

### Parameters
None.

### Returns
`void`

---

## updateAreas

### Signature
```java
void updateAreas()
```

### Description
Validates player, world, current `AreaSelection`, attached HEAD and a positive `LvcProjectSelectionStorage.countValidSelectionRegions` result, then opens a 420px `GuiLvcConfirmAction` whose confirmation listener performs the update. Each rejection shows a specific `gitmatica.error.lvc_project.*` message; unexpected failures surface as an `UPDATE_AREAS` task error.

### Parameters
None.

### Returns
`void`

---

## openChangeViewer

### Signature
```java
void openChangeViewer()
```

### Description
Opens `GuiLvcChangeViewer` for the tracking placement returned by `LvcTrackingOverlayService.requireTrackingPlacement`. A missing or unreadable placement is reported as a `LOAD_OVERLAY` task error with `tracking_failed`.

### Parameters
None.

### Returns
`void`

---

## promptClearArea

### Signature
```java
void promptClearArea()
```

### Description
Delegates to `LvcAreaWorkflow.promptClearArea`, which chooses the local or remote clear path and opens the confirmation dialog.

### Parameters
None.

### Returns
`void`

---

## openBranchSelector

### Signature
```java
void openBranchSelector()
```

### Description
On a detached HEAD it instead prompts for a branch checkout, because the selector is meaningless there. With an attached HEAD it only shows the `branch_selector_not_implemented` info message; the branch dropdown in the manager is the working selector.

### Parameters
None.

### Returns
`void`

---

## handleBranchDropdownSelection

### Signature
```java
void handleBranchDropdownSelection(String branchName)
```

### Description
Handles a pick from the branch dropdown: blank input re-syncs the widget, a pending interrupted operation opens the recovery dialog and re-syncs, and an active LVC operation is rejected with `operation_running`. Holding left shift selects a soft load of the branch tip (`softLoadBranch`); otherwise `LvcCheckoutWorkflow.promptCheckoutBranch` starts a full checkout.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branchName` | `String` | Branch picked in the dropdown; trimmed before use and may be blank. |

### Returns
`void`

---

## softLoadBranch

### Signature
```java
private void softLoadBranch(String branchName)
```

### Description
Checks out the branch tip into the working tree (`checkoutBranchToWorkingTree`) without restoring blocks, removes the overlay, refreshes history/state and schedules an overlay load. It short-circuits with `showAlreadyAtVersion` when `isBranchAlreadyLoaded` is true. Failures refresh the screen and report `LOAD_OVERLAY`/`tracking_failed` once HEAD moved, otherwise `CHECKOUT_BRANCH`/`checkout_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branchName` | `String` | Local branch to soft-load; trimmed and resolved to its tip commit. |

### Returns
`void`

---

## refreshAfterSoftLoadFailure

### Signature
```java
private void refreshAfterSoftLoadFailure()
```

### Description
Re-reads repository state, reloads history and re-syncs the branch dropdown after a failed soft load, so the widgets stop showing the branch that was never checked out.

### Parameters
None.

### Returns
`void`

---

## handleBranchMenuAction

### Signature
```java
void handleBranchMenuAction(WidgetLvcBranchActionMenu.Action action)
```

### Description
Closes the branch action menu, yields to a pending interrupted operation, and dispatches `CREATE`, `DELETE`, `RENAME` or `MERGE` to the matching prompt method. The switch is exhaustive over `WidgetLvcBranchActionMenu.Action`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `WidgetLvcBranchActionMenu.Action` | Menu row that was clicked. |

### Returns
`void`

---

## promptCreateBranch

### Signature
```java
private void promptCreateBranch()
```

### Description
Refuses to run while an LVC operation is active, blurs the history search field, and opens a 256px `GuiLvcTextInputDialog` wired to `validateCreateBranchName` and `createBranch`.

### Parameters
None.

### Returns
`void`

---

## promptDeleteBranch

### Signature
```java
private void promptDeleteBranch()
```

### Description
Refuses to run while an LVC operation is active. Computes `deletableBranchNames`, shows `delete_branch_no_candidates` when empty, and otherwise opens `GuiLvcDeleteBranchDialog` with the candidate list after blurring the overlay inputs.

### Parameters
None.

### Returns
`void`

---

## promptRenameBranch

### Signature
```java
private void promptRenameBranch()
```

### Description
Refuses to run while an LVC operation is active. Computes `renameableBranchNames`, shows `rename_branch_no_candidates` when empty, and otherwise opens `GuiLvcRenameBranchDialog` with the candidates and `attachedHeadBranchName()` as the current branch.

### Parameters
None.

### Returns
`void`

---

## promptMergeBranch

### Signature
```java
private void promptMergeBranch()
```

### Description
Refuses to run while an LVC operation is active or when HEAD is detached (`merge_branch_detached`). Computes `mergeableBranchNames`, shows `merge_branch_no_candidates` when empty, and otherwise opens `GuiLvcMergeBranchDialog`.

### Parameters
None.

### Returns
`void`

---

## createBranch

### Signature
```java
boolean createBranch(String branchName)
```

### Description
Calls `LvcGitBranchOps.createAndCheckoutBranch`, then refreshes state/history, rebuilds the screen with `gui.initGui()` and shows `branch_created` with the normalized name. Returns `false` after showing `create_branch_failed` and logging the input and error.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branchName` | `String` | Raw dialog input; normalized and validated by `LvcGitBranchOps`. |

### Returns
`true` when the branch was created and checked out.

---

## validateCreateBranchName

### Signature
```java
@Nullable
String validateCreateBranchName(String branchName)
```

### Description
Returns the translated `branch_name_required` message for null/blank input, the `IllegalArgumentException` message when `LvcGitBranchOps.validateNewBranchName` rejects the name, and `null` (valid) for any other failure because that validation is deferred to creation time.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branchName` | `String` | Text currently in the create-branch dialog. |

### Returns
`String` error text to display, or `null` when the name is acceptable.

---

## deleteBranch

### Signature
```java
@Nullable
String deleteBranch(@Nullable String branchName)
```

### Description
Guards against an active operation and blank input, calls `LvcGitBranchOps.deleteBranch`, then refreshes state/history and rebuilds the screen. Returns the normalized deleted name, or `null` after showing `delete_branch_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branchName` | `String` | Selected branch; `@Nullable` because the dialog can submit before a row is picked. |

### Returns
`String` deleted branch name, or `null` when nothing was deleted.

---

## renameBranch

### Signature
```java
boolean renameBranch(@Nullable String oldBranchName, String newBranchName)
```

### Description
Validates both names, calls `LvcGitBranchOps.renameBranch`, then refreshes state/history and rebuilds the screen. Success shows `branch_renamed` with the old and normalized new names; failure shows `rename_branch_failed` and returns `false`. Detached HEAD is not rejected, so the current branch may be renamed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `oldBranchName` | `String` | Branch being renamed; null or blank is rejected with `rename_branch_required`. |
| `newBranchName` | `String` | Target name; null or blank is rejected with `rename_branch_name_required`. |

### Returns
`true` when the rename succeeded.

---

## validateRenameBranchInputs

### Signature
```java
@Nullable
String validateRenameBranchInputs(@Nullable String oldBranchName, String newBranchName)
```

### Description
Checks the source name, the target name and that the trimmed names differ, returning the matching translated message. It then runs `LvcGitBranchOps.validateNewBranchName` on the target, returning its message for `IllegalArgumentException` and `null` for other exceptions.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `oldBranchName` | `String` | Current branch name from the dialog selection. |
| `newBranchName` | `String` | Requested new name. |

### Returns
`String` error text, or `null` when the pair is acceptable.

---

## mergeBranch

### Signature
```java
boolean mergeBranch(@Nullable String sourceBranchName)
```

### Description
Rejects null/blank input with `merge_branch_required` and returns `false`. Otherwise it hands the branch to `LvcMergeWorkflow.mergeBranch` and returns `true` immediately; the merge itself starts with a semantic scan and completes asynchronously, reporting its own errors.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sourceBranchName` | `String` | Branch to merge into the current branch. |

### Returns
`true` when the merge workflow was started.

---

## deletableBranchNames

### Signature
```java
private List<String> deletableBranchNames()
```

### Description
Builds a de-duplicated, immutable list of the manager's branch names, excluding blanks and the current head branch (only when HEAD is attached). Returns an empty list when every branch is protected.

### Parameters
None.

### Returns
`List<String>` of branches that may be deleted.

---

## renameableBranchNames

### Signature
```java
private List<String> renameableBranchNames()
```

### Description
Builds a de-duplicated, immutable list of all non-blank branch names without protecting the current branch, because renaming the checked-out branch is allowed.

### Parameters
None.

### Returns
`List<String>` of branches offered to the rename dialog.

---

## mergeableBranchNames

### Signature
```java
private List<String> mergeableBranchNames()
```

### Description
Builds the same protected list as `deletableBranchNames`: blanks, duplicates and, for an attached HEAD, the current branch are excluded.

### Parameters
None.

### Returns
`List<String>` of branches that may be merged.

---

## attachedHeadBranchName

### Signature
```java
@Nullable
private String attachedHeadBranchName()
```

### Description
Returns `gui.headPointerName` when HEAD is attached and the name is non-blank; returns `null` for a detached HEAD or a missing name.

### Parameters
None.

### Returns
`String` current branch name, or `null` when no branch is checked out.

---

## showNotImplemented

### Signature
```java
void showNotImplemented(String key)
```

### Description
Shows the given translation key as an `INFO` message through `LvcGuiMessages.show`. Used for controls that exist in the layout but have no implementation yet.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `key` | `String` | Translation key to display. |

### Returns
`void`

---

## showFullReleaseFeature

### Signature
```java
void showFullReleaseFeature()
```

### Description
Shows `gitmatica.message.lvc_project.full_release_feature` as an `INFO` message. Used by the diff, revert and project-settings buttons.

### Parameters
None.

### Returns
`void`

---

## removeTrackingOverlay

### Signature
```java
void removeTrackingOverlay() throws IOException
```

### Description
Removes the tracking overlay through `LvcTrackingOverlayService.removeTrackingOverlay`, which writes a refresh marker and preserves the cached origin so the placement can be rebuilt. Clears `gui.trackingOverlay`; an `IOException` from the marker write propagates to the caller.

### Parameters
None.

### Returns
`void`

---

## closeTrackingOverlay

### Signature
```java
void closeTrackingOverlay()
```

### Description
Closes the overlay with `LvcTrackingOverlayService.closeTrackingOverlay`, which removes the placement without writing a refresh marker and drops the cached origin. Clears `gui.trackingOverlay`.

### Parameters
None.

### Returns
`void`

---

## focusTrackingOverlay

### Signature
```java
void focusTrackingOverlay()
```

### Description
Asks `LvcTrackingOverlayService.focusTrackingOverlay` to select the project placement in Litematica. The boolean result is ignored; nothing happens if no overlay is registered.

### Parameters
None.

### Returns
`void`

---

## promptCheckoutBranch

### Signature
```java
private void promptCheckoutBranch()
```

### Description
Requires a client level and then reports the branch checkout path as unsupported through `reportUnsupported` with `checkout_failed` and `SEMANTIC_CHECKOUT_UNSUPPORTED_KEY`. Reached from `openBranchSelector` on a detached HEAD.

### Parameters
None.

### Returns
`void`

---

## openCommitMessageDialog

### Signature
```java
private void openCommitMessageDialog()
```

### Description
Opens `GuiLvcCommitMessageDialog` with width `256`, the `COMMIT_DESCRIPTION_*` line limits, empty title and description, `LvcOperationCoordinator.confirmParent(this)` as parent and a `CommitMessageSetter` callback. That setter rejects a blank title with `commit_failed` and otherwise joins the stripped title and optional description with a blank line before calling `commitStoredSelectionWithCurrentSelectionFallback`.

### Parameters
None.

### Returns
`void`

---

## commitStoredSelectionWithCurrentSelectionFallback

### Signature
```java
void commitStoredSelectionWithCurrentSelectionFallback(String message)
```

### Description
Yields to a pending interrupted operation, then delegates to `LvcVersionWorkflow.commitStoredSelectionWithCurrentSelectionFallback`, which captures and commits the stored selection (or the current one) as a save version.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `message` | `String` | Commit message entered in the dialog. |

### Returns
`void`

---

## promptRemoteEdit

### Signature
```java
private void promptRemoteEdit(boolean pushAfterSave)
```

### Description
Reads the current origin URL and opens a 512px `GuiLvcTextInputDialog` with it pre-filled; the dialog always validates as valid and saves through `RemoteUrlSetter(this, pushAfterSave)`. Failures to read the URL show `remote_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pushAfterSave` | `boolean` | Whether the push that triggered the editor should run after the URL is saved. |

### Returns
`void`

---

## reportUnsupported

### Signature
```java
private void reportUnsupported(String errorKey, String detailKey)
```

### Description
Shows an `ERROR` message with `errorKey`, passing the translated `detailKey` as its argument. Used by the pull and detached-HEAD checkout stubs.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `errorKey` | `String` | Error translation key describing the failed user action. |
| `detailKey` | `String` | Translation key explaining why the action is unavailable. |

### Returns
`void`

---

## updateAreasFromCurrentSelection

### Signature
```java
void updateAreasFromCurrentSelection()
```

### Description
Yields to a pending interrupted operation, then delegates to `LvcVersionWorkflow.updateAreasFromCurrentSelection`, which scans the current Litematica selection and commits updated regions.

### Parameters
None.

### Returns
`void`

---

## loadTrackingOverlay

### Signature
```java
void loadTrackingOverlay()
```

### Description
Schedules a forced overlay rebuild with the verifier enabled by calling `scheduleSemanticTrackingOverlay(true, true, null)`.

### Parameters
None.

### Returns
`void`

---

## loadTrackingOverlayAfterSoftLoad

### Signature
```java
private void loadTrackingOverlayAfterSoftLoad(String commitId)
```

### Description
Schedules a forced overlay rebuild for a commit that was just soft-loaded, passing the short commit id so the success callback can report `soft_loaded_version`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Short commit id displayed in the success message. |

### Returns
`void`

---

## refreshTrackingOverlayAfterWorldMutation

### Signature
```java
void refreshTrackingOverlayAfterWorldMutation()
```

### Description
Tries to restart the verifier on the existing overlay via `LvcTrackingOverlayService.refreshVerifierIfCurrent` instead of rebuilding it. A successful refresh stores the overlay, updates the status label and clears the refresh marker; with no level, no reusable overlay or an exception it falls back to `loadTrackingOverlay`.

### Parameters
None.

### Returns
`void`

---

## scheduleSemanticTrackingOverlay (boolean, boolean)

### Signature
```java
private void scheduleSemanticTrackingOverlay(boolean forceReload, boolean startVerifier)
```

### Description
Convenience overload that forwards to the three-argument version with no soft-loaded commit id.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `forceReload` | `boolean` | When `true`, skips the reusable-overlay lookup and rebuilds. |
| `startVerifier` | `boolean` | Whether the new overlay should run its verifier. |

### Returns
`void`

---

## scheduleSemanticTrackingOverlay (boolean, boolean, String)

### Signature
```java
private void scheduleSemanticTrackingOverlay(boolean forceReload, boolean startVerifier,
                                             @Nullable String softLoadedCommitId)
```

### Description
Requires a client level, optionally reuses a current semantic overlay (setting `trackingOverlay`, updating the status and deleting the refresh marker), and defers when a foreground operation is active. Otherwise it acquires the `"LVC Load Overlay"` background slot, sets the `tracking_loading` status and schedules an `LvcSemanticOverlayTask`; the success callback installs the overlay, clears the marker and, for a soft load, reports `soft_loaded_version`. Failures map to `LOAD_OVERLAY`/`tracking_failed`, and a busy slot shows `operation_running` unless this repository already has an overlay load running.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `forceReload` | `boolean` | When `true`, ignores `getReusableSemanticTrackingOverlay`. |
| `startVerifier` | `boolean` | Whether the overlay task starts the verifier. |
| `softLoadedCommitId` | `String` | Short id of a just soft-loaded commit, or `null`; enables the soft-load messages. |

### Returns
`void`

---

## isOverlayLoadActiveForThisRepo

### Signature
```java
private boolean isOverlayLoadActiveForThisRepo()
```

### Description
Returns `LvcTaskRegistry.hasActiveBackgroundOperation("LVC Load Overlay", repositoryDirectory)`, distinguishing "an overlay load for this repo is already running" from "some other operation is busy".

### Parameters
None.

### Returns
`true` when this repository has a background overlay load in flight.

---

## clearRefreshMarkerAfterOverlay

### Signature
```java
private void clearRefreshMarkerAfterOverlay()
```

### Description
Deletes the repository's `LvcRefreshMarker` from a successful overlay callback. Deletion failure is only logged at warn level, because the overlay is already usable.

### Parameters
None.

### Returns
`void`

---

## discardChanges

### Signature
```java
void discardChanges()
```

### Description
Yields to a pending interrupted operation, then delegates to `LvcAreaWorkflow.discardChanges`, which opens the confirmation dialog and schedules the discard task.

### Parameters
None.

### Returns
`void`

---

## requireSelectedCommit

### Signature
```java
@Nullable
private LvcCommitInfo requireSelectedCommit()
```

### Description
Returns `gui.selectedCommit` or shows `gitmatica.message.lvc_project.no_commit_selected` and returns `null`. Used by the checkout and export actions.

### Parameters
None.

### Returns
`LvcCommitInfo` selected commit, or `null` when nothing is selected.

---

## promptCheckoutCommit

### Signature
```java
private void promptCheckoutCommit(LvcCommitInfo commit)
```

### Description
Delegates to `LvcCheckoutWorkflow.promptCheckoutCommit`, which performs the world-backend preflight and then schedules the semantic checkout.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `LvcCommitInfo` | Commit to check out; must not be null. |

### Returns
`void`

---

## checkoutCommit

### Signature
```java
void checkoutCommit(LvcCommitInfo commit)
```

### Description
Yields to a pending interrupted operation, then calls `LvcCheckoutWorkflow.checkoutCommit`, which forwards to `promptCheckoutCommit`. Kept as a separate entry point for dialog callbacks that must not bypass the recovery gate.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `LvcCommitInfo` | Commit to check out. |

### Returns
`void`

---

## resetWorkingTreeThenCheckoutCommit

### Signature
```java
void resetWorkingTreeThenCheckoutCommit(LvcCommitInfo commit)
```

### Description
Yields to a pending interrupted operation, hard-resets the working tree to HEAD with `LvcGitBranchOps.resetWorkingTreeToHead`, then calls `checkoutCommit`. Reset failures are reported as a `CHECKOUT` task error with `checkout_failed`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `LvcCommitInfo` | Commit to check out after the reset. |

### Returns
`void`

---

## updateTrackingStatusAfterRestore

### Signature
```java
void updateTrackingStatusAfterRestore()
```

### Description
Recomputes `gui.trackingStatus` from the current overlay: empty when there is none, `tracking_clean` or `tracking_dirty` with the verifier error count when the verifier finished, `tracking_checking` with the placement name while it runs, and `tracking_loaded` when no verifier was started.

### Parameters
None.

### Returns
`void`

---

## handleButton

### Signature
```java
void handleButton(GuiLvcProjectButtonType type)
```

### Description
Central button dispatcher. It rejects every non-`LITEMATICA_MENU` action while an LVC operation is active, and runs the pending-interrupted-operation prompt for every action except `CLOSE_PROJECT` and `LITEMATICA_MENU`. The switch maps `SAVE_VERSION`, `DISCARD_CHANGES`, `CLEAR_AREA`, `EXPORT`, `PUSH`, `PULL`, `BRANCH_SELECTOR`, `CHECKOUT_VERSION` (soft load when left shift is held), `VIEW_CHANGES`, `VIEW_DIFFS`, `REVERT_CHANGES`, `PROJECT_EDITOR`, `PROJECT_SETTINGS`, `CLOSE_PROJECT` and `LITEMATICA_MENU` to their handlers.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `GuiLvcProjectButtonType` | Button that was activated; the switch covers every constant. |

### Returns
`void`

---

## isLeftShiftDown

### Signature
```java
private static boolean isLeftShiftDown()
```

### Description
Queries GLFW through `InputConstants.isKeyDown` with the client window and `GLFW.GLFW_KEY_LEFT_SHIFT`. Read directly when a button or branch selection happens, so the shift state is not cached.

### Parameters
None.

### Returns
`true` while the left shift key is held.

---

## shortCommitId

### Signature
```java
private static String shortCommitId(String commitId)
```

### Description
Returns the first eight characters of the id, or the whole id when it is shorter. Used for the soft-load and already-at-version messages.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Full commit hash; must not be null. |

### Returns
`String` abbreviated commit id.

---

## isVersionAlreadyLoaded

### Signature
```java
boolean isVersionAlreadyLoaded(String commitId) throws IOException
```

### Description
Returns `true` only when HEAD already resolves to the given commit and `LvcTrackingOverlayService.isCurrentTrackingOverlayLoaded` finds a current overlay cache. A repository failure propagates as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Commit to compare against HEAD. |

### Returns
`true` when the commit is checked out and its overlay is loaded.

---

## isBranchAlreadyLoaded

### Signature
```java
boolean isBranchAlreadyLoaded(String branchName, String commitId) throws IOException
```

### Description
Extends `isVersionAlreadyLoaded` with an attached-HEAD check and a comparison between the branch name and `LvcGitBranchOps.headPointerName`. Used to avoid redundant soft loads.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branchName` | `String` | Local branch the user selected. |
| `commitId` | `String` | Tip commit of that branch. |

### Returns
`true` when that branch is checked out at that commit with its overlay loaded.

---

## showAlreadyAtVersion

### Signature
```java
void showAlreadyAtVersion(String commitId)
```

### Description
Shows the already-at-version notice (typed as `ERROR`) with the abbreviated commit id. Called by both soft-load paths before they touch the working tree.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Full commit id; only its first eight characters are displayed. |

### Returns
`void`

---

## promptPendingInterruptedOperationIfNeeded

### Signature
```java
boolean promptPendingInterruptedOperationIfNeeded()
```

### Description
Returns `false` when no interrupted operation is pending. Otherwise it logs the entry and operation, opens `LvcProjectRecoveryWorkflow.promptPendingInterruptedOperation` (restart / abort / cancel dialog) and returns `true` so the caller abandons its action. It does not clear the pending fields itself; the dialog callbacks do.

### Parameters
None.

### Returns
`true` when a recovery prompt was opened and the caller must stop.

---

## See Also

- **Software Detailed Design:** [GuiLvcProjectController_SDD.md](./GuiLvcProjectController_SDD.md)
