# GuiLvcProjectManager

> **Software Detailed Documentation:** [GuiLvcProjectManager_SDD.md](./GuiLvcProjectManager_SDD.md)  
> **Source File:** [GuiLvcProjectManager.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcProjectManager.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcProjectManager (Constructor)](#guilvcprojectmanager-constructor)
- [handleHotkeyAction](#handlehotkeyaction)
- [handleHotkeyUndoLastSave](#handlehotkeyundolastsave)
- [initGui](#initgui)
- [createListWidget](#createlistwidget)
- [getBrowserWidth](#getbrowserwidth)
- [getBrowserHeight](#getbrowserheight)
- [getSelectionListener](#getselectionlistener)
- [onSelectionChange](#onselectionchange)
- [onMouseClicked](#onmouseclicked)
- [drawButtons](#drawbuttons)
- [drawTextFields](#drawtextfields)
- [createButton](#createbutton)
- [openBranchActionMenuFromDropdown](#openbranchactionmenufromdropdown)
- [closeBranchActionMenu](#closebranchactionmenu)
- [closeBranchDropdown](#closebranchdropdown)
- [blurBranchOverlayInputs](#blurbranchoverlayinputs)
- [isMouseOverBranchDropdownButton](#ismouseoverbranchdropdownbutton)
- [createRightButton](#createrightbutton)
- [createButtonWidget](#createbuttonwidget)
- [calculateButtonRows](#calculatebuttonrows)
- [createWrappedButtonRow](#createwrappedbuttonrow)
- [getButtonWidth](#getbuttonwidth)
- [createBranchControls](#createbranchcontrols)
- [isDulledAction](#isdulledaction)
- [isRightAlignedAction](#isrightalignedaction)
- [getRightAlignedActionX](#getrightalignedactionx)
- [createSidebarButtons](#createsidebarbuttons)
- [getBottomButtonY](#getbottombuttony)
- [getContentBottomY](#getcontentbottomy)
- [getContentTopY](#getcontenttopy)
- [getButtonRowsHeight](#getbuttonrowsheight)
- [getHistoryPanelX](#gethistorypanelx)
- [getHistoryPanelVisibleLeftX](#gethistorypanelvisibleleftx)
- [getHistoryPanelWidth](#gethistorypanelwidth)
- [getSidebarWidth](#getsidebarwidth)
- [getSidebarX](#getsidebarx)
- [getSidebarActionsY](#getsidebaractionsy)
- [getInfoPanelHeight](#getinfopanelheight)
- [refreshRepositoryState](#refreshrepositorystate)
- [setBranchNames](#setbranchnames)
- [addFallbackBranchName](#addfallbackbranchname)
- [currentBranchDropdownName](#currentbranchdropdownname)
- [currentCheckedBranchName](#currentcheckedbranchname)
- [syncBranchDropdownSelection](#syncbranchdropdownselection)
- [updateTitle](#updatetitle)
- [ellipsizeTitleProjectName](#ellipsizetitleprojectname)
- [projectTitle](#projecttitle)
- [refreshHistory](#refreshhistory)
- [focusHistoryCommitAfterNextRefresh](#focushistorycommitafternextrefresh)
- [hasHistory](#hashistory)
- [onTaskCompleted](#ontaskcompleted)
- [onTaskAborted](#ontaskaborted)
- [canUndoCommit](#canundocommit)
- [See Also](#see-also)


## Usage

`GuiLvcProjectManager` is the in-game project screen for one LVC repository. It is constructed with the repository directory and the project's display name and opened through `GuiBase.openGui` from the project browser, the project editor, project creation, the schematic-placement row actions, and the project hotkey. The screen owns the layout and the mutable view state - commit history, selection, branch list, detached-HEAD flag, tracking status - while every action is dispatched to its `GuiLvcProjectController`. Callers must pass a directory that already contains a readable LVC Git repository; Git failures are reported as in-screen error messages rather than thrown.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcProjectManager.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcProjectManager.java
skinparam packageStyle rectangle

rectangle "GuiLvcProjectManager.java" <<FileLevel>> as file_GuiLvcProjectManager {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcProjectManager {
    component "GuiLvcProjectManager.java::<b>GuiLvcProjectManager()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcProjectManager.java::<b>addFallbackBranchName()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcProjectManager.java::<b>blurBranchOverlayInputs()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcProjectManager.java::<b>calculateButtonRows()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcProjectManager.java::<b>canUndoCommit()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcProjectManager.java::<b>closeBranchActionMenu()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcProjectManager.java::<b>closeBranchDropdown()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcProjectManager.java::<b>createBranchControls()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcProjectManager.java::<b>createButton()</b>" <<FunctionLevel>> as m_9
    component "GuiLvcProjectManager.java::<b>createButtonWidget()</b>" <<FunctionLevel>> as m_10
    component "GuiLvcProjectManager.java::<b>createListWidget()</b>" <<FunctionLevel>> as m_11
    component "GuiLvcProjectManager.java::<b>createRightButton()</b>" <<FunctionLevel>> as m_12
    component "GuiLvcProjectManager.java::<b>createSidebarButtons()</b>" <<FunctionLevel>> as m_13
    component "GuiLvcProjectManager.java::<b>createWrappedButtonRow()</b>" <<FunctionLevel>> as m_14
    component "GuiLvcProjectManager.java::<b>currentBranchDropdownName()</b>" <<FunctionLevel>> as m_15
    component "GuiLvcProjectManager.java::<b>currentCheckedBranchName()</b>" <<FunctionLevel>> as m_16
    component "GuiLvcProjectManager.java::<b>drawButtons()</b>" <<FunctionLevel>> as m_17
    component "GuiLvcProjectManager.java::<b>drawTextFields()</b>" <<FunctionLevel>> as m_18
    component "GuiLvcProjectManager.java::<b>ellipsizeTitleProjectName()</b>" <<FunctionLevel>> as m_19
    component "GuiLvcProjectManager.java::<b>focusHistoryCommitAfterNextRefresh()</b>" <<FunctionLevel>> as m_20
    component "GuiLvcProjectManager.java::<b>getBottomButtonY()</b>" <<FunctionLevel>> as m_21
    component "GuiLvcProjectManager.java::<b>getBrowserHeight()</b>" <<FunctionLevel>> as m_22
    component "GuiLvcProjectManager.java::<b>getBrowserWidth()</b>" <<FunctionLevel>> as m_23
    component "GuiLvcProjectManager.java::<b>getButtonRowsHeight()</b>" <<FunctionLevel>> as m_24
    component "GuiLvcProjectManager.java::<b>getButtonWidth()</b>" <<FunctionLevel>> as m_25
    component "GuiLvcProjectManager.java::<b>getContentBottomY()</b>" <<FunctionLevel>> as m_26
    component "GuiLvcProjectManager.java::<b>getContentTopY()</b>" <<FunctionLevel>> as m_27
    component "GuiLvcProjectManager.java::<b>getHistoryPanelVisibleLeftX()</b>" <<FunctionLevel>> as m_28
    component "GuiLvcProjectManager.java::<b>getHistoryPanelWidth()</b>" <<FunctionLevel>> as m_29
    component "GuiLvcProjectManager.java::<b>getHistoryPanelX()</b>" <<FunctionLevel>> as m_30
    component "GuiLvcProjectManager.java::<b>getInfoPanelHeight()</b>" <<FunctionLevel>> as m_31
    component "GuiLvcProjectManager.java::<b>getRightAlignedActionX()</b>" <<FunctionLevel>> as m_32
    component "GuiLvcProjectManager.java::<b>getSelectionListener()</b>" <<FunctionLevel>> as m_33
    component "GuiLvcProjectManager.java::<b>getSidebarActionsY()</b>" <<FunctionLevel>> as m_34
    component "GuiLvcProjectManager.java::<b>getSidebarWidth()</b>" <<FunctionLevel>> as m_35
    component "GuiLvcProjectManager.java::<b>getSidebarX()</b>" <<FunctionLevel>> as m_36
    component "GuiLvcProjectManager.java::<b>handleHotkeyAction()</b>" <<FunctionLevel>> as m_37
    component "GuiLvcProjectManager.java::<b>handleHotkeyUndoLastSave()</b>" <<FunctionLevel>> as m_38
    component "GuiLvcProjectManager.java::<b>hasHistory()</b>" <<FunctionLevel>> as m_39
    component "GuiLvcProjectManager.java::<b>initGui()</b>" <<FunctionLevel>> as m_40
    component "GuiLvcProjectManager.java::<b>isDulledAction()</b>" <<FunctionLevel>> as m_41
    component "GuiLvcProjectManager.java::<b>isMouseOverBranchDropdownButton()</b>" <<FunctionLevel>> as m_42
    component "GuiLvcProjectManager.java::<b>isRightAlignedAction()</b>" <<FunctionLevel>> as m_43
    component "GuiLvcProjectManager.java::<b>onMouseClicked()</b>" <<FunctionLevel>> as m_44
    component "GuiLvcProjectManager.java::<b>onSelectionChange()</b>" <<FunctionLevel>> as m_45
    component "GuiLvcProjectManager.java::<b>onTaskAborted()</b>" <<FunctionLevel>> as m_46
    component "GuiLvcProjectManager.java::<b>onTaskCompleted()</b>" <<FunctionLevel>> as m_47
    component "GuiLvcProjectManager.java::<b>openBranchActionMenuFromDropdown()</b>" <<FunctionLevel>> as m_48
    component "GuiLvcProjectManager.java::<b>projectTitle()</b>" <<FunctionLevel>> as m_49
    component "GuiLvcProjectManager.java::<b>refreshHistory()</b>" <<FunctionLevel>> as m_50
    component "GuiLvcProjectManager.java::<b>refreshRepositoryState()</b>" <<FunctionLevel>> as m_51
    component "GuiLvcProjectManager.java::<b>setBranchNames()</b>" <<FunctionLevel>> as m_52
    component "GuiLvcProjectManager.java::<b>syncBranchDropdownSelection()</b>" <<FunctionLevel>> as m_53
    component "GuiLvcProjectManager.java::<b>updateTitle()</b>" <<FunctionLevel>> as m_54
  }
}

cloud "WidgetLvcBranchActionMenu()" as ext_31
cloud "WidgetLvcBranchControls()" as ext_6
cloud "WidgetLvcCommitHistoryList()" as ext_14
cloud "WidgetLvcCommitMetadataPanel()" as ext_24
cloud "addButton()" as ext_12
cloud "blurSearch()" as ext_2
cloud "buttonListener()" as ext_8
cloud "clamp()" as ext_19
cloud "closePopup()" as ext_5
cloud "contains()" as ext_1
cloud "debug()" as ext_46
cloud "focusCommitAfterNextRefresh()" as ext_18
cloud "focusTrackingOverlay()" as ext_21
cloud "getDropdownHeight()" as ext_35
cloud "getDropdownWidth()" as ext_34
cloud "getDropdownX()" as ext_32
cloud "getDropdownY()" as ext_33
cloud "getLabel()" as ext_7
cloud "getWidth()" as ext_3
cloud "handleButton()" as ext_22
cloud "handleModalClick()" as ext_28
cloud "headPointerName()" as ext_41
cloud "icon()" as ext_13
cloud "id()" as ext_4
cloud "isDetachedHead()" as ext_38
cloud "isMouseOver()" as ext_27
cloud "isMouseOverDropdownButton()" as ext_26
cloud "listCommits()" as ext_36
cloud "listLocalBranches()" as ext_42
cloud "loadInitialTrackingOverlay()" as ext_25
cloud "of()" as ext_37
cloud "preferredCheckoutBranchName()" as ext_40
cloud "prepareHotkeyAction()" as ext_20
cloud "promptDeleteLatestVersion()" as ext_23
cloud "remoteOriginUrl()" as ext_39
cloud "render()" as ext_17
cloud "renderPopup()" as ext_16
cloud "resetScroll()" as ext_29
cloud "setBranches()" as ext_43
cloud "setDetachedHead()" as ext_11
cloud "setHeadBranch()" as ext_45
cloud "setPosition()" as ext_15
cloud "setPullEnabled()" as ext_10
cloud "setPushEnabled()" as ext_9
cloud "setSelectedBranch()" as ext_44
cloud "verifier()" as ext_30

m_1 --> m_54
m_2 --> ext_1
m_3 --> ext_2
m_4 <--> m_28
m_4 <--> m_25
m_4 <--> m_43
m_4 <--> m_32
m_4 --> ext_3
m_5 --> ext_4
m_7 --> ext_5
m_8 --> ext_6
m_8 --> ext_7
m_8 <--> m_15
m_8 <--> m_16
m_8 --> ext_8
m_8 --> ext_9
m_8 --> ext_10
m_8 --> ext_11
m_9 <--> m_10
m_9 --> ext_12
m_9 --> ext_8
m_9 --> ext_3
m_10 --> ext_7
m_10 --> ext_13
m_10 <--> m_41
m_11 --> ext_14
m_11 <--> m_23
m_11 <--> m_22
m_12 <--> m_10
m_12 --> ext_3
m_12 --> ext_12
m_12 --> ext_8
m_13 <--> m_34
m_13 <--> m_10
m_13 --> ext_3
m_13 <--> m_36
m_13 --> ext_12
m_13 --> ext_8
m_14 <--> m_28
m_14 <--> m_25
m_14 <--> m_43
m_14 <--> m_32
m_14 <--> m_12
m_14 <--> m_9
m_14 --> ext_3
m_14 --> ext_15
m_15 --> ext_1
m_16 --> ext_1
m_16 <--> m_15
m_17 --> m_17
m_18 --> m_18
m_18 --> ext_16
m_18 --> ext_17
m_19 <--> m_49
m_20 --> ext_18
m_21 <--> m_24
m_22 <--> m_26
m_22 <--> m_27
m_23 <--> m_29
m_25 <--> m_10
m_25 --> ext_3
m_26 <--> m_21
m_27 <--> m_24
m_28 <--> m_30
m_29 <--> m_36
m_29 <--> m_30
m_31 <--> m_34
m_31 <--> m_27
m_32 <--> m_36
m_32 <--> m_35
m_32 <--> m_28
m_34 <--> m_26
m_34 <--> m_27
m_35 --> ext_19
m_36 <--> m_35
m_37 --> ext_20
m_37 --> ext_21
m_37 --> ext_22
m_38 --> ext_20
m_38 --> ext_21
m_38 --> ext_23
m_40 --> m_51
m_40 <--> m_8
m_40 <--> m_4
m_40 <--> m_30
m_40 <--> m_27
m_40 --> m_40
m_40 --> m_50
m_40 --> ext_24
m_40 <--> m_36
m_40 <--> m_35
m_40 <--> m_31
m_40 --> m_14
m_40 <--> m_21
m_40 --> m_13
m_40 --> ext_25
m_42 --> ext_26
m_44 --> ext_27
m_44 <--> m_44
m_44 <--> m_42
m_44 --> m_6
m_44 --> ext_28
m_45 --> ext_4
m_45 --> ext_29
m_47 --> ext_30
m_48 --> m_6
m_48 --> m_3
m_48 --> ext_31
m_48 --> ext_32
m_48 --> ext_33
m_48 --> ext_34
m_48 --> ext_35
m_48 --> m_7
m_50 --> ext_36
m_50 --> m_50
m_50 --> ext_37
m_50 --> ext_29
m_51 --> ext_37
m_51 --> ext_38
m_51 --> ext_39
m_51 --> ext_40
m_51 --> ext_41
m_51 --> m_52
m_51 --> ext_42
m_51 --> m_54
m_52 --> ext_1
m_52 --> m_2
m_52 --> m_53
m_53 --> ext_43
m_53 --> ext_44
m_53 <--> m_15
m_53 --> ext_45
m_53 <--> m_16
m_53 --> ext_11
m_54 <--> m_19
m_54 --> ext_46
@enduml
```

PlantUML sources: [light theme](GuiLvcProjectManager_decomposition_light.puml) · [dark theme](GuiLvcProjectManager_decomposition_dark.puml)

---

## Fields

- `TOP_ACTIONS` (`GuiLvcProjectButtonType[]`)  -  Left-to-right buttons of the upper action row: `SAVE_VERSION`, `DISCARD_CHANGES`, `VIEW_CHANGES`, `CLEAR_AREA`. The branch push/pull/dropdown controls are appended at the right end of this row.
- `BOTTOM_ACTIONS` (`GuiLvcProjectButtonType[]`)  -  Left-to-right buttons of the lower action row: `CHECKOUT_VERSION`, `VIEW_DIFFS`, `REVERT_CHANGES`, `EXPORT`, `LITEMATICA_MENU`. Only `LITEMATICA_MENU` is right-aligned.
- `PANEL_MARGIN` (`int`)  -  Outer screen margin (`10` px) used by the panels, the list anchor, the title width budget and the right edge of the action area.
- `TOP_BUTTON_Y` (`int`)  -  Y coordinate (`28`) of the top action row; also the default list anchor passed to `GuiListBase`.
- `BUTTON_ROW_GAP` (`int`)  -  Gap (`4` px) between adjacent buttons and between wrapped button rows; also passed to the branch controls as their internal gap.
- `CONTENT_BUTTON_GAP` (`int`)  -  Vertical gap (`8` px) between the top action block and the content area; halved when computing the bottom row position.
- `SIDEBAR_METADATA_BUTTON_GAP` (`int`)  -  Gap (`8` px) reserved between the commit metadata panel and the sidebar action buttons.
- `SIDEBAR_BUTTON_HEIGHT` (`int`)  -  Height (`20` px) of action, sidebar and branch buttons.
- `SIDEBAR_BUTTON_STEP` (`int`)  -  Vertical distance (`24` px) between stacked sidebar buttons.
- `BRANCH_DROPDOWN_LEFT_GAP` (`int`)  -  Minimum horizontal distance (`8` px) required before a right-aligned action when deciding whether a button row must wrap.
- `BRANCH_DROPDOWN_WIDTH` (`int`)  -  Width (`92` px) of the branch dropdown inside the branch controls.
- `BRANCH_DROPDOWN_VISIBLE_ROWS` (`int`)  -  Maximum number (`8`) of branch entries the dropdown shows before scrolling.
- `repositoryDirectory` (`Path`)  -  Repository opened by this screen; final and read by the controller for all Git work. Expected to be an existing LVC repository.
- `projectName` (`String`)  -  Display name used in the title and passed to overlay tasks; final.
- `history` (`List<LvcCommitInfo>`)  -  Current commit history, newest first, as returned by `LvcGitHistoryOps.listCommits`. Never null; replaced by `refreshHistory` and reset to `List.of()` on failure.
- `selectedCommit` (`LvcCommitInfo`)  -  Commit selected in the history list, or null when nothing is selected or the last refresh failed. Read by the metadata panel supplier and by the controller's selection-dependent actions.
- `trackingOverlay` (`LvcTrackingOverlay`)  -  Currently loaded tracking overlay for this repository, or null. Assigned by the controller's overlay tasks; `onTaskCompleted` reads its verifier.
- `remoteUrl` (`String`)  -  Origin URL captured during repository refresh, or null when no remote is configured or the read failed. Stored for screen state; the controller re-reads the URL from Git when it opens the remote dialog.
- `branchNames` (`List<String>`)  -  Normalized, immutable list of local branch names shown by the dropdown and used by the branch dialogs. Initialized to `List.of(LvcGitBranchOps.DEFAULT_BRANCH)` and always non-empty.
- `branchActionMenu` (`WidgetLvcBranchActionMenu`)  -  The open branch action menu, or null when it is closed.
- `branchControls` (`WidgetLvcBranchControls`)  -  Composite push/pull/dropdown widget created by `createBranchControls` during `initGui`; null before the first `initGui`.
- `commitMetadataPanel` (`WidgetLvcCommitMetadataPanel`)  -  Sidebar panel that renders the selected commit's metadata; null before the first `initGui`, replaced on every `initGui`.
- `trackingStatus` (`String`)  -  Translated tracking-status string (empty, loading, loaded, checking, clean, dirty or aborted). Written by the controller and by `onTaskCompleted`/`onTaskAborted`; it has no reader in the current source.
- `detachedHead` (`boolean`)  -  Whether HEAD currently points at a commit instead of a local branch; false until the first repository refresh.
- `initialOverlayAttempted` (`boolean`)  -  One-shot guard that makes the controller attempt the initial tracking-overlay load only once per screen; set by `GuiLvcProjectController`, not by this class.
- `checkoutBranchName` (`String`)  -  Branch reported by `LvcGitBranchOps.preferredCheckoutBranchName`; used to label branch-aware buttons. Defaults to `LvcGitBranchOps.DEFAULT_BRANCH`.
- `headPointerName` (`String`)  -  Value from `LvcGitBranchOps.headPointerName`: the short branch name when attached, otherwise the abbreviated HEAD commit id or `"unknown"`. Defaults to `LvcGitBranchOps.DEFAULT_BRANCH`.
- `topActionRows` (`int`)  -  Number of wrapped rows needed by `TOP_ACTIONS` (plus branch controls), computed in `initGui`; drives the content top edge.
- `bottomActionRows` (`int`)  -  Number of wrapped rows needed by `BOTTOM_ACTIONS`, computed in `initGui`; drives the bottom button position.
- `controller` (`GuiLvcProjectController`)  -  Action delegate created eagerly with `this`; owns button listeners, dialogs, task scheduling and repository refresh.

---

## GuiLvcProjectManager (Constructor)

### Signature
```java
public GuiLvcProjectManager(Path repositoryDirectory, String projectName)
```

### Description
Stores the repository path and project name, anchors the inherited list at (`PANEL_MARGIN`, `TOP_BUTTON_Y`) through the `GuiListBase` constructor, and calls `updateTitle()` to build the initial window title. No repository access or widget construction happens here; the first `initGui` loads Git state through the controller.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Existing LVC repository to display; stored as-is and never validated in the constructor. |
| `projectName` | `String` | Display name for the title and overlay tasks; may be longer than the title fits and will be ellipsized. |

### Returns
`GuiLvcProjectManager` instance.

---

## handleHotkeyAction

### Signature
```java
void handleHotkeyAction(GuiLvcProjectButtonType action)
```

### Description
Hotkey entry point for a toolbar action. It first calls `controller.prepareHotkeyAction()`, which refreshes repository state and runs the one-shot interrupted-operation recovery prompt; only when that returns true does it focus the tracking overlay and pass the action to `controller.handleButton(action)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `GuiLvcProjectButtonType` | Action to execute, as chosen by the hotkey mapping. |

### Returns
`void`

---

## handleHotkeyUndoLastSave

### Signature
```java
void handleHotkeyUndoLastSave()
```

### Description
Hotkey entry point for undoing the most recent saved version. It uses the same `controller.prepareHotkeyAction()` guard as `handleHotkeyAction`, then focuses the overlay and calls the no-arg `controller.promptDeleteLatestVersion()`, which resolves the newest history entry itself.

### Parameters
None.

### Returns
`void`

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Rebuilds the screen. In order it refreshes repository/branch state through `controller.refreshRepositoryState()`, creates the branch controls, computes `topActionRows` and `bottomActionRows`, moves the history list to (`getHistoryPanelX()`, `getContentTopY()`), calls `super.initGui()` to rebuild the base widgets, reloads the history, clears any branch action menu, adds the commit metadata panel, creates the two wrapped button rows, creates the sidebar buttons, and finally lets the controller load the initial tracking overlay.

### Parameters
None.

### Returns
`void`

---

## createListWidget

### Signature
```java
protected WidgetLvcCommitHistoryList createListWidget(int listX, int listY)
```

### Description
Creates the commit-history browser used by the base list. The widget receives live suppliers for `history` and `selectedCommit`, `this::onSelectionChange`, `this::canUndoCommit`, and `this.controller::promptDeleteLatestVersion` as the delete-latest callback, so the list never caches screen state.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `listX` | `int` | Left edge supplied by the base class. |
| `listY` | `int` | Top edge supplied by the base class. |

### Returns
`WidgetLvcCommitHistoryList` - the newly constructed list widget, sized with `getBrowserWidth()` and `getBrowserHeight()`.

---

## getBrowserWidth

### Signature
```java
protected int getBrowserWidth()
```

### Description
Returns the history list width, delegating to `getHistoryPanelWidth()` so the list leaves room for the sidebar and its margin.

### Parameters
None.

### Returns
`int` - list width in pixels, at least 40.

---

## getBrowserHeight

### Signature
```java
protected int getBrowserHeight()
```

### Description
Returns the vertical space between `getContentTopY()` and `getContentBottomY()`, clamped with `Math.max(0, ...)` so a very short window cannot produce a negative list height.

### Parameters
None.

### Returns
`int` - list height in pixels, never negative.

---

## getSelectionListener

### Signature
```java
protected ISelectionListener<LvcCommitInfo> getSelectionListener()
```

### Description
Returns this screen as the list's selection listener, routing row selection back into `onSelectionChange`.

### Parameters
None.

### Returns
`ISelectionListener<LvcCommitInfo>` - always `this`.

---

## onSelectionChange

### Signature
```java
public void onSelectionChange(@Nullable LvcCommitInfo commit)
```

### Description
Stores the newly selected commit, or null when the selection is cleared. It considers the selection changed when either side is null or the two `LvcCommitInfo.id()` values differ, and only then resets the metadata panel's scroll so re-selecting the same row keeps the panel position.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `LvcCommitInfo` | Newly selected commit, or null to clear the selection. |

### Returns
`void`

---

## onMouseClicked

### Signature
```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

### Description
Modal-first click routing. While `branchActionMenu` is open, a click inside the menu is delegated to the menu; a click elsewhere closes the menu and consumes the event unless it landed on the branch dropdown button, in which case the handler continues so the button can reopen it. Afterwards the branch controls get a chance to consume the click through `handleModalClick`, and anything left goes to `super.onMouseClicked`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Mouse event with screen coordinates and button. |
| `doubleClick` | `boolean` | Whether the platform classified the click as a double click. |

### Returns
`boolean` - true when the click was consumed by the menu, the branch controls or the base class.

---

## drawButtons

### Signature
```java
protected void drawButtons(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Draws the button rows through the base implementation. While the branch action menu is open it passes `Integer.MIN_VALUE` as the mouse position so no button under the menu renders hover or pressed feedback.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `mouseX` | `int` | Current mouse x. |
| `mouseY` | `int` | Current mouse y. |
| `partialTicks` | `float` | Frame interpolation factor. |

### Returns
`void`

---

## drawTextFields

### Signature
```java
protected void drawTextFields(GuiContext ctx, int mouseX, int mouseY)
```

### Description
Runs the base text-field pass, then paints the branch dropdown popup and, when open, the branch action menu on top of the regular widgets so both overlays remain visible and correctly hit-tested.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `mouseX` | `int` | Current mouse x, forwarded to both overlays for hover states. |
| `mouseY` | `int` | Current mouse y, forwarded to both overlays for hover states. |

### Returns
`void`

---

## createButton

### Signature
```java
private int createButton(int x, int y, GuiLvcProjectButtonType type)
```

### Description
Creates a button through `createButtonWidget`, registers it with `addButton` using `controller.buttonListener(type)`, and returns `width + BUTTON_ROW_GAP` so the caller can advance its layout cursor.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge of the button. |
| `y` | `int` | Top edge of the button. |
| `type` | `GuiLvcProjectButtonType` | Button type controlling label, icon and enabled state. |

### Returns
`int` - the button's width plus `BUTTON_ROW_GAP`.

---

## openBranchActionMenuFromDropdown

### Signature
```java
private void openBranchActionMenuFromDropdown()
```

### Description
Opens the branch action menu anchored to the branch dropdown. It closes any existing menu, returns early when the branch controls are missing, blurs the history search, constructs `WidgetLvcBranchActionMenu` from the dropdown bounds and screen size with `controller::handleBranchMenuAction`, and closes the dropdown popup.

### Parameters
None.

### Returns
`void`

---

## closeBranchActionMenu

### Signature
```java
void closeBranchActionMenu()
```

### Description
Clears `branchActionMenu`, after which the menu is no longer drawn or consulted for clicks. The controller calls this when a branch menu action has been handled.

### Parameters
None.

### Returns
`void`

---

## closeBranchDropdown

### Signature
```java
private void closeBranchDropdown()
```

### Description
Closes the branch dropdown popup through `branchControls.closePopup()` when the controls have already been created.

### Parameters
None.

### Returns
`void`

---

## blurBranchOverlayInputs

### Signature
```java
void blurBranchOverlayInputs()
```

### Description
Blurs the history list's search bar so subsequent keystrokes go to the dialog that is about to open rather than the search field. The controller calls it before opening the create/delete/rename/merge branch dialogs.

### Parameters
None.

### Returns
`void`

---

## isMouseOverBranchDropdownButton

### Signature
```java
private boolean isMouseOverBranchDropdownButton(int mouseX, int mouseY)
```

### Description
Hit test used by `onMouseClicked` to decide whether a click outside the action menu belongs to the branch dropdown button. Returns false when the branch controls do not exist.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Mouse x in screen coordinates. |
| `mouseY` | `int` | Mouse y in screen coordinates. |

### Returns
`boolean` - true when the mouse is over the dropdown button.

---

## createRightButton

### Signature
```java
private int createRightButton(int rightX, int y, GuiLvcProjectButtonType type)
```

### Description
Creates a right-aligned button by measuring it at x = 0, shifting it so its right edge sits at `rightX`, and registering it with `controller.buttonListener(type)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `rightX` | `int` | Desired x coordinate of the button's right edge. |
| `y` | `int` | Top edge of the button. |
| `type` | `GuiLvcProjectButtonType` | Button type controlling label, icon and enabled state. |

### Returns
`int` - the button's width (without the row gap).

---

## createButtonWidget

### Signature
```java
private ButtonGeneric createButtonWidget(int x, int y, int width, GuiLvcProjectButtonType type)
```

### Description
Builds the malilib `ButtonGeneric` for a type. The label comes from `type.getLabel(checkoutBranchName)`, an icon is added when the type declares one, and the height is always `SIDEBAR_BUTTON_HEIGHT`. `CLOSE_PROJECT` gets left-aligned text, `CHECKOUT_VERSION` gets the `gitmatica.gui.button.hover.lvc_project.load_version_soft` hover string, and actions matching `isDulledAction` are created disabled.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Initial left edge; may be corrected later by the caller. |
| `y` | `int` | Top edge. |
| `width` | `int` | Requested width; `-1` asks malilib to size the button from its label/icon. |
| `type` | `GuiLvcProjectButtonType` | Button type supplying label, icon, hover text and enabled state. |

### Returns
`ButtonGeneric` - the constructed, not yet registered button.

---

## calculateButtonRows

### Signature
```java
private int calculateButtonRows(GuiLvcProjectButtonType[] types, boolean includeBranchControls)
```

### Description
Simulates `createWrappedButtonRow` to count the rows a button set needs at the current screen width. It advances a cursor from `getHistoryPanelVisibleLeftX()`, wraps a normal button when `x + width` passes `screenWidth - PANEL_MARGIN`, positions a right-aligned action through `getRightAlignedActionX` and wraps it when it would come within `BRANCH_DROPDOWN_LEFT_GAP` of the current cursor, and finally adds a row for the branch controls when they are included and do not fit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `types` | `GuiLvcProjectButtonType[]` | Ordered button set to measure (`TOP_ACTIONS` or `BOTTOM_ACTIONS`). |
| `includeBranchControls` | `boolean` | Whether the branch controls occupy space at the end of the row. |

### Returns
`int` - number of rows, at least 1.

---

## createWrappedButtonRow

### Signature
```java
private void createWrappedButtonRow(int startY, GuiLvcProjectButtonType[] types,
                                        boolean includeBranchControls)
```

### Description
Lays out and registers the given buttons starting at `startY`. Normal buttons flow left to right and wrap by one button height plus `BUTTON_ROW_GAP` when they would pass the right margin; right-aligned actions are placed against the sidebar's right edge; and when requested, the branch controls are positioned at that same edge on the last row and added as a widget.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `startY` | `int` | Top edge of the first row. |
| `types` | `GuiLvcProjectButtonType[]` | Ordered button set to create. |
| `includeBranchControls` | `boolean` | Whether to append the branch controls at the end of the last row. |

### Returns
`void`

---

## getButtonWidth

### Signature
```java
private int getButtonWidth(GuiLvcProjectButtonType type)
```

### Description
Measures a button type by constructing an unregistered `ButtonGeneric` through `createButtonWidget` and reading its width, leaving the widget list untouched.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `GuiLvcProjectButtonType` | Button type to measure. |

### Returns
`int` - the width malilib would give that button.

---

## createBranchControls

### Signature
```java
private WidgetLvcBranchControls createBranchControls()
```

### Description
Builds the composite push/pull/branch-dropdown widget. It passes `SIDEBAR_BUTTON_HEIGHT`, `BUTTON_ROW_GAP`, `BRANCH_DROPDOWN_WIDTH`, `BRANCH_DROPDOWN_VISIBLE_ROWS`, translated PUSH/PULL labels, `branchNames`, `currentBranchDropdownName()`, `currentCheckedBranchName()`, the controller's button listeners and dropdown-selection handler, and `this::openBranchActionMenuFromDropdown` as the right-click callback. The returned widget starts with push and pull disabled and receives the current detached-HEAD state.

### Parameters
None.

### Returns
`WidgetLvcBranchControls` - the constructed branch controls.

---

## isDulledAction

### Signature
```java
private boolean isDulledAction(GuiLvcProjectButtonType type)
```

### Description
Returns true for the actions that must render disabled in this screen: `PUSH`, `PULL`, `VIEW_DIFFS` and `REVERT_CHANGES`. Push and pull live on the branch controls, while the diff viewer and revert flows are not enabled here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `GuiLvcProjectButtonType` | Button type to test. |

### Returns
`boolean` - true when the action should be disabled.

---

## isRightAlignedAction

### Signature
```java
private boolean isRightAlignedAction(GuiLvcProjectButtonType type)
```

### Description
Returns true only for `LITEMATICA_MENU`, the single action anchored to the sidebar's right edge instead of flowing left to right.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `GuiLvcProjectButtonType` | Button type to test. |

### Returns
`boolean` - true for `LITEMATICA_MENU`, false otherwise.

---

## getRightAlignedActionX

### Signature
```java
private int getRightAlignedActionX(int width)
```

### Description
Computes the left x for a right-aligned element so its right edge matches the sidebar's right edge, clamped to never start left of `getHistoryPanelVisibleLeftX()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `width` | `int` | Element width in pixels. |

### Returns
`int` - left x for the element.

---

## createSidebarButtons

### Signature
```java
private void createSidebarButtons()
```

### Description
Creates the three stacked sidebar buttons `PROJECT_EDITOR`, `PROJECT_SETTINGS` and `CLOSE_PROJECT` one pixel left of `getSidebarX()`. All three use the measured width of `PROJECT_SETTINGS` and are spaced vertically by `SIDEBAR_BUTTON_STEP`, starting at `getSidebarActionsY()`.

### Parameters
None.

### Returns
`void`

---

## getBottomButtonY

### Signature
```java
private int getBottomButtonY()
```

### Description
Returns the y where the bottom action rows begin: screen height minus half of `CONTENT_BUTTON_GAP` minus the measured height of `bottomActionRows`.

### Parameters
None.

### Returns
`int` - top edge of the bottom action block.

---

## getContentBottomY

### Signature
```java
int getContentBottomY()
```

### Description
Returns the bottom edge available to the history list and the metadata panel, eight pixels above the bottom action block. The controller uses it for the sidebar geometry.

### Parameters
None.

### Returns
`int` - content bottom y.

---

## getContentTopY

### Signature
```java
int getContentTopY()
```

### Description
Returns the top edge of the content area: `TOP_BUTTON_Y` plus the measured height of `topActionRows` plus `CONTENT_BUTTON_GAP`.

### Parameters
None.

### Returns
`int` - content top y.

---

## getButtonRowsHeight

### Signature
```java
private int getButtonRowsHeight(int rows)
```

### Description
Computes the pixel height of a stack of button rows: `rows * SIDEBAR_BUTTON_HEIGHT` plus `(rows - 1) * BUTTON_ROW_GAP`, with the gap term clamped at zero.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `rows` | `int` | Number of rows; expected to be at least 1. |

### Returns
`int` - combined height in pixels.

---

## getHistoryPanelX

### Signature
```java
int getHistoryPanelX()
```

### Description
Returns the history panel's left edge, which is `PANEL_MARGIN`.

### Parameters
None.

### Returns
`int` - panel x.

---

## getHistoryPanelVisibleLeftX

### Signature
```java
private int getHistoryPanelVisibleLeftX()
```

### Description
Returns `getHistoryPanelX() - 1`, the x used for button rows so their border visually overlaps the panel edge.

### Parameters
None.

### Returns
`int` - the visible left edge used by button layout.

---

## getHistoryPanelWidth

### Signature
```java
int getHistoryPanelWidth()
```

### Description
Returns the history panel width: the horizontal space between the panel x and the sidebar x minus eight pixels, with a floor of 40 so the list stays usable on narrow windows.

### Parameters
None.

### Returns
`int` - panel width in pixels.

---

## getSidebarWidth

### Signature
```java
int getSidebarWidth()
```

### Description
Responsive sidebar width. With less than 380 px of usable width (`screenWidth - 2 * PANEL_MARGIN`) it returns half of that width with a floor of 96; otherwise it returns `screenWidth / 3` clamped to the range 190..260.

### Parameters
None.

### Returns
`int` - sidebar width in pixels.

---

## getSidebarX

### Signature
```java
int getSidebarX()
```

### Description
Returns the sidebar's left edge: screen width minus `getSidebarWidth()` minus `PANEL_MARGIN`.

### Parameters
None.

### Returns
`int` - sidebar x.

---

## getSidebarActionsY

### Signature
```java
private int getSidebarActionsY()
```

### Description
Returns the y of the first sidebar action button: content bottom minus one button height and two `SIDEBAR_BUTTON_STEP`s, but never above `getContentTopY()`.

### Parameters
None.

### Returns
`int` - first sidebar button y.

---

## getInfoPanelHeight

### Signature
```java
int getInfoPanelHeight()
```

### Description
Returns the height available to the commit metadata panel: the distance from `getContentTopY()` to `getSidebarActionsY()` minus `SIDEBAR_METADATA_BUTTON_GAP`, floored at zero.

### Parameters
None.

### Returns
`int` - metadata panel height in pixels, never negative.

---

## refreshRepositoryState

### Signature
```java
private void refreshRepositoryState()
```

### Description
Reset-then-read helper that mirrors the controller's refresh logic: it restores defaults (`detachedHead = false`, `checkoutBranchName` and `headPointerName` to `LvcGitBranchOps.DEFAULT_BRANCH`, `remoteUrl = null`, `branchNames` to the default-branch singleton), then reads detached-HEAD, origin URL, preferred checkout branch, HEAD pointer and local branches into the screen. Any exception is reported as a `gitmatica.error.lvc_project.history_failed` message, and the title is refreshed afterwards. This private copy has no caller in this class - `initGui` delegates to `controller.refreshRepositoryState()` - so it is retained parity code rather than part of the active flow.

### Parameters
None.

### Returns
`void`

---

## setBranchNames

### Signature
```java
void setBranchNames(List<String> branchNames)
```

### Description
Normalizes a branch list by dropping null and blank names and de-duplicating while preserving order. It then adds `headPointerName` as a fallback when HEAD is attached and `checkoutBranchName` as a fallback, inserts `LvcGitBranchOps.DEFAULT_BRANCH` if the result is still empty, publishes an immutable copy to `branchNames`, and calls `syncBranchDropdownSelection()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branchNames` | `List<String>` | Raw branch names, typically from `LvcGitBranchOps.listLocalBranches`; may be empty but must not be null. |

### Returns
`void`

---

## addFallbackBranchName

### Signature
```java
private void addFallbackBranchName(List<String> branchNames, String branchName)
```

### Description
Appends `branchName` to the working list unless it is null, blank, the literal placeholder `"unknown"`, or already present. The `"unknown"` exclusion keeps `LvcGitBranchOps.headPointerName`'s no-HEAD placeholder out of the dropdown.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branchNames` | `List<String>` | Mutable normalized list being built. |
| `branchName` | `String` | Candidate branch name to add. |

### Returns
`void`

---

## currentBranchDropdownName

### Signature
```java
String currentBranchDropdownName()
```

### Description
Chooses the branch the dropdown displays: the HEAD pointer branch when HEAD is attached and the branch is listed, otherwise `checkoutBranchName` if listed, otherwise the first listed branch, otherwise `LvcGitBranchOps.DEFAULT_BRANCH`.

### Parameters
None.

### Returns
`String` - branch name to show as selected, never null.

---

## currentCheckedBranchName

### Signature
```java
private String currentCheckedBranchName()
```

### Description
Returns the branch the dropdown should mark as checked out: `headPointerName` when HEAD is attached and that name is listed, otherwise the result of `currentBranchDropdownName()`.

### Parameters
None.

### Returns
`String` - checked branch name, never null.

---

## syncBranchDropdownSelection

### Signature
```java
void syncBranchDropdownSelection()
```

### Description
Pushes `branchNames`, `currentBranchDropdownName()`, `currentCheckedBranchName()` and the detached-HEAD state into the branch controls. It is a no-op until `initGui` has created the controls.

### Parameters
None.

### Returns
`void`

---

## updateTitle

### Signature
```java
void updateTitle()
```

### Description
Sets `title` from the translation key `gitmatica.gui.title.lvc_project` with `LvcReference.MOD_VERSION` and the ellipsized project name. When the name had to be shortened it logs the original and displayed values through `LvcDiagnostics.debug`.

### Parameters
None.

### Returns
`void`

---

## ellipsizeTitleProjectName

### Signature
```java
private String ellipsizeTitleProjectName(String projectName)
```

### Description
Shortens the project name so the fully translated title fits within `screenWidth - 2 * PANEL_MARGIN`. It returns the input unchanged when there is no positive width budget or the full title already fits, returns `""` when even the `"..."` suffix is too wide, and otherwise scans prefixes from full length down to one character plus `"..."` until one fits. If no prefix fits it returns `"..."`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | Original project name to shorten; must not be null. |

### Returns
`String` - the name unchanged, a shortened prefix plus `"..."`, `"..."`, or `""`.

---

## projectTitle

### Signature
```java
private String projectTitle(String projectName)
```

### Description
Renders the full, untruncated title for a name with the same translation key and mod version that `updateTitle` uses; it exists only for width measurement in `ellipsizeTitleProjectName`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | Name to insert into the translated title. |

### Returns
`String` - translated title text.

---

## refreshHistory

### Signature
```java
void refreshHistory()
```

### Description
Reloads `history` from `LvcGitHistoryOps.listCommits(this.repositoryDirectory)` and asks the list widget to refresh its rows. On an exception it clears the history and selection, refreshes the widget, resets the metadata panel scroll and reports `gitmatica.error.lvc_project.history_failed` with the exception message. It requires the list widget to exist, so it is called only after `super.initGui()`.

### Parameters
None.

### Returns
`void`

---

## focusHistoryCommitAfterNextRefresh

### Signature
```java
void focusHistoryCommitAfterNextRefresh(String commitId)
```

### Description
Asks the list widget to focus the given commit on its next refresh, so a checkout can move the selection to the new HEAD row. The id is passed through unchanged; the widget also clears an active search filter when the commit is not visible.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Full commit id to focus after the next refresh. |

### Returns
`void`

---

## hasHistory

### Signature
```java
boolean hasHistory()
```

### Description
Returns whether the current history is non-empty. The controller uses it to avoid scheduling an initial tracking-overlay load for an empty repository.

### Parameters
None.

### Returns
`boolean` - true when at least one commit is loaded.

---

## onTaskCompleted

### Signature
```java
public void onTaskCompleted()
```

### Description
`ICompletionListener` callback invoked when an overlay task finishes. If a tracking overlay exists it reads `trackingOverlay.verifier().getTotalErrors()` and sets `trackingStatus` to `gitmatica.gui.label.lvc_project.tracking_clean` for zero errors or `tracking_dirty` with the count otherwise; without an overlay it leaves the status untouched.

### Parameters
None.

### Returns
`void`

---

## onTaskAborted

### Signature
```java
public void onTaskAborted()
```

### Description
`ICompletionListener` callback invoked when a task is aborted: it sets `trackingStatus` to `gitmatica.gui.label.lvc_project.tracking_aborted`. It does not clear `trackingOverlay`.

### Parameters
None.

### Returns
`void`

---

## canUndoCommit

### Signature
```java
private boolean canUndoCommit(LvcCommitInfo commit)
```

### Description
Predicate supplied to the history list for its per-row delete action. It returns true only when HEAD is attached, the history has more than one entry, and the candidate commit is the newest entry (`history.get(0)`), so only the top row of a multi-commit repository can be deleted.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `LvcCommitInfo` | Row candidate; `commit.id()` is compared with `history.get(0).id()`. |

### Returns
`boolean` - true when the commit can be removed as the latest version.

---

## See Also

- **Software Detailed Design:** [GuiLvcProjectManager_SDD.md](./GuiLvcProjectManager_SDD.md)
