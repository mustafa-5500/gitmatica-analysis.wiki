# GuiLvcChangeViewer

> **Software Detailed Documentation:** [GuiLvcChangeViewer_SDD.md](./GuiLvcChangeViewer_SDD.md)  
> **Source File:** [GuiLvcChangeViewer.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcChangeViewer.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcChangeViewer (Constructor)](#guilvcchangeviewer-constructor)
- [getBrowserWidth](#getbrowserwidth)
- [getBrowserHeight](#getbrowserheight)
- [initGui](#initgui)
- [addNavigationButtons](#addnavigationbuttons)
- [addStatusLabels](#addstatuslabels)
- [createButton](#createbutton)
- [getPlacement](#getplacement)
- [updateTitle](#updatetitle)
- [switchOverlayRevision](#switchoverlayrevision)
- [finishOverlaySwitch](#finishoverlayswitch)
- [failOverlaySwitch](#failoverlayswitch)
- [abortOverlaySwitch](#abortoverlayswitch)
- [clearRefreshMarkerAfterOverlaySwitch](#clearrefreshmarkerafteroverlayswitch)
- [reinitializeIfOpen](#reinitializeifopen)
- [isGroupExpanded](#isgroupexpanded)
- [isKindExpanded](#iskindexpanded)
- [isKindVisible](#iskindvisible)
- [isGroupVisible](#isgroupvisible)
- [setFilter](#setfilter)
- [spatialGroups](#spatialgroups)
- [refreshSpatialGroups](#refreshspatialgroups)
- [allChangeEntries](#allchangeentries)
- [changeCounts](#changecounts)
- [count](#count)
- [onTaskCompleted](#ontaskcompleted)
- [lockedInventoryPreview](#lockedinventorypreview)
- [verifier](#verifier)
- [hideMismatch](#hidemismatch)
- [onSelectionChange](#onselectionchange)
- [updateInventoryPreviewSelection](#updateinventorypreviewselection)
- [pruneInventoryPreviewSelections](#pruneinventorypreviewselections)
- [normalizeSelectionHierarchy](#normalizeselectionhierarchy)
- [updateGroupDescendantSelections](#updategroupdescendantselections)
- [updateKindDescendantSelections](#updatekinddescendantselections)
- [removeSelectedGroupAncestor](#removeselectedgroupancestor)
- [removeSelectedKindAncestor](#removeselectedkindancestor)
- [updateSelection](#updateselection)
- [saveSelections](#saveselections)
- [restoreSelections](#restoreselections)
- [selectionStillExists](#selectionstillexists)
- [toggleExpanded](#toggleexpanded)
- [restoreExpansionState](#restoreexpansionstate)
- [saveExpansionState](#saveexpansionstate)
- [syncSelectedMismatchPositions](#syncselectedmismatchpositions)
- [syncRenderThroughMismatchFilter](#syncrenderthroughmismatchfilter)
- [entriesSelectedBy](#entriesselectedby)
- [groupFor](#groupfor)
- [getSelectionListener](#getselectionlistener)
- [createListWidget](#createlistwidget)
- [GroupKindKey (record)](#groupkindkey-record)
- [SelectedPosition (record)](#selectedposition-record)
- [ChangeCounts (record)](#changecounts-record)
- [ChangeFilter (enum)](#changefilter-enum)
- [includes](#includes)
- [ButtonListener (record)](#buttonlistener-record)
- [actionPerformedWithButton](#actionperformedwithbutton)
- [ButtonListener.Type (enum)](#buttonlistenertype-enum)
- [See Also](#see-also)


## Usage

`GuiLvcChangeViewer` is the Gitmatica change-viewer screen: it lists the differences between a tracking-overlay schematic and the world as expandable spatial groups, lets the player filter, select, expand and hide them, and can reload the overlay from the parent commit to compare revisions. It is opened by `GuiLvcProjectController.openChangeViewer()` and by the Litematica "open schematic verifier" hotkey handler when the selected placement is a semantic tracking placement. The constructor takes the `SchematicPlacement` whose `SchematicVerifier` should be shown; the placement must be backed by an LVC tracking cache, because the repository directory is resolved from `placement.getSchematicFile()` and a null result fails the constructor. The screen never builds a verifier of its own and does not run verification itself — it borrows the placement's verifier (which must carry the Gitmatica verifier mixin) and delegates all diff computation to `LvcVerifierDiffGroups`.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcChangeViewer.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcChangeViewer.java
skinparam packageStyle rectangle

rectangle "GuiLvcChangeViewer.java" <<FileLevel>> as file_GuiLvcChangeViewer {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcChangeViewer {
    component "GuiLvcChangeViewer.java::<b>ChangeCounts()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcChangeViewer.java::<b>GroupKindKey()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcChangeViewer.java::<b>GuiLvcChangeViewer()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcChangeViewer.java::<b>SelectedPosition()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcChangeViewer.java::<b>abortOverlaySwitch()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcChangeViewer.java::<b>actionPerformedWithButton()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcChangeViewer.java::<b>addNavigationButtons()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcChangeViewer.java::<b>addStatusLabels()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcChangeViewer.java::<b>allChangeEntries()</b>" <<FunctionLevel>> as m_9
    component "GuiLvcChangeViewer.java::<b>changeCounts()</b>" <<FunctionLevel>> as m_10
    component "GuiLvcChangeViewer.java::<b>clearRefreshMarkerAfterOverlaySwitch()</b>" <<FunctionLevel>> as m_11
    component "GuiLvcChangeViewer.java::<b>count()</b>" <<FunctionLevel>> as m_12
    component "GuiLvcChangeViewer.java::<b>createButton()</b>" <<FunctionLevel>> as m_13
    component "GuiLvcChangeViewer.java::<b>createListWidget()</b>" <<FunctionLevel>> as m_14
    component "GuiLvcChangeViewer.java::<b>entriesSelectedBy()</b>" <<FunctionLevel>> as m_15
    component "GuiLvcChangeViewer.java::<b>failOverlaySwitch()</b>" <<FunctionLevel>> as m_16
    component "GuiLvcChangeViewer.java::<b>finishOverlaySwitch()</b>" <<FunctionLevel>> as m_17
    component "GuiLvcChangeViewer.java::<b>getBrowserHeight()</b>" <<FunctionLevel>> as m_18
    component "GuiLvcChangeViewer.java::<b>getBrowserWidth()</b>" <<FunctionLevel>> as m_19
    component "GuiLvcChangeViewer.java::<b>getPlacement()</b>" <<FunctionLevel>> as m_20
    component "GuiLvcChangeViewer.java::<b>getSelectionListener()</b>" <<FunctionLevel>> as m_21
    component "GuiLvcChangeViewer.java::<b>groupFor()</b>" <<FunctionLevel>> as m_22
    component "GuiLvcChangeViewer.java::<b>hideMismatch()</b>" <<FunctionLevel>> as m_23
    component "GuiLvcChangeViewer.java::<b>includes()</b>" <<FunctionLevel>> as m_24
    component "GuiLvcChangeViewer.java::<b>initGui()</b>" <<FunctionLevel>> as m_25
    component "GuiLvcChangeViewer.java::<b>isGroupExpanded()</b>" <<FunctionLevel>> as m_26
    component "GuiLvcChangeViewer.java::<b>isGroupVisible()</b>" <<FunctionLevel>> as m_27
    component "GuiLvcChangeViewer.java::<b>isKindExpanded()</b>" <<FunctionLevel>> as m_28
    component "GuiLvcChangeViewer.java::<b>isKindVisible()</b>" <<FunctionLevel>> as m_29
    component "GuiLvcChangeViewer.java::<b>lockedInventoryPreview()</b>" <<FunctionLevel>> as m_30
    component "GuiLvcChangeViewer.java::<b>normalizeSelectionHierarchy()</b>" <<FunctionLevel>> as m_31
    component "GuiLvcChangeViewer.java::<b>onSelectionChange()</b>" <<FunctionLevel>> as m_32
    component "GuiLvcChangeViewer.java::<b>onTaskCompleted()</b>" <<FunctionLevel>> as m_33
    component "GuiLvcChangeViewer.java::<b>pruneInventoryPreviewSelections()</b>" <<FunctionLevel>> as m_34
    component "GuiLvcChangeViewer.java::<b>refreshSpatialGroups()</b>" <<FunctionLevel>> as m_35
    component "GuiLvcChangeViewer.java::<b>reinitializeIfOpen()</b>" <<FunctionLevel>> as m_36
    component "GuiLvcChangeViewer.java::<b>removeSelectedGroupAncestor()</b>" <<FunctionLevel>> as m_37
    component "GuiLvcChangeViewer.java::<b>removeSelectedKindAncestor()</b>" <<FunctionLevel>> as m_38
    component "GuiLvcChangeViewer.java::<b>restoreExpansionState()</b>" <<FunctionLevel>> as m_39
    component "GuiLvcChangeViewer.java::<b>restoreSelections()</b>" <<FunctionLevel>> as m_40
    component "GuiLvcChangeViewer.java::<b>saveExpansionState()</b>" <<FunctionLevel>> as m_41
    component "GuiLvcChangeViewer.java::<b>saveSelections()</b>" <<FunctionLevel>> as m_42
    component "GuiLvcChangeViewer.java::<b>selectionStillExists()</b>" <<FunctionLevel>> as m_43
    component "GuiLvcChangeViewer.java::<b>setFilter()</b>" <<FunctionLevel>> as m_44
    component "GuiLvcChangeViewer.java::<b>spatialGroups()</b>" <<FunctionLevel>> as m_45
    component "GuiLvcChangeViewer.java::<b>switchOverlayRevision()</b>" <<FunctionLevel>> as m_46
    component "GuiLvcChangeViewer.java::<b>syncRenderThroughMismatchFilter()</b>" <<FunctionLevel>> as m_47
    component "GuiLvcChangeViewer.java::<b>syncSelectedMismatchPositions()</b>" <<FunctionLevel>> as m_48
    component "GuiLvcChangeViewer.java::<b>toggleExpanded()</b>" <<FunctionLevel>> as m_49
    component "GuiLvcChangeViewer.java::<b>updateGroupDescendantSelections()</b>" <<FunctionLevel>> as m_50
    component "GuiLvcChangeViewer.java::<b>updateInventoryPreviewSelection()</b>" <<FunctionLevel>> as m_51
    component "GuiLvcChangeViewer.java::<b>updateKindDescendantSelections()</b>" <<FunctionLevel>> as m_52
    component "GuiLvcChangeViewer.java::<b>updateSelection()</b>" <<FunctionLevel>> as m_53
    component "GuiLvcChangeViewer.java::<b>updateTitle()</b>" <<FunctionLevel>> as m_54
    component "GuiLvcChangeViewer.java::<b>verifier()</b>" <<FunctionLevel>> as m_55
  }
}

cloud "LvcSemanticOverlayTask()" as ext_48
cloud "WidgetListLvcChangeViewerEntries()" as ext_24
cloud "activeOperationName()" as ext_47
cloud "addButton()" as ext_12
cloud "allEntries()" as ext_17
cloud "build()" as ext_38
cloud "changedBlocks()" as ext_15
cloud "clear()" as ext_33
cloud "clearInventoryPreviewSelections()" as ext_31
cloud "clearRenderThroughMismatchFilter()" as ext_51
cloud "contains()" as ext_36
cloud "data()" as ext_26
cloud "debug()" as ext_7
cloud "delete()" as ext_18
cloud "entries()" as ext_29
cloud "expansion()" as ext_40
cloud "extension()" as ext_5
cloud "filter()" as ext_3
cloud "getDisplayName()" as ext_21
cloud "getInstance()" as ext_11
cloud "getValue()" as ext_42
cloud "hasIgnoredMismatches()" as ext_22
cloud "inventoryPreview()" as ext_35
cloud "inventoryPreviewSelections()" as ext_4
cloud "isActive()" as ext_14
cloud "isEnabled()" as ext_23
cloud "kind()" as ext_27
cloud "kindTextColor()" as ext_16
cloud "mismatch()" as ext_53
cloud "mismatchCount()" as ext_20
cloud "of()" as ext_28
cloud "openProjectManager()" as ext_13
cloud "placement()" as ext_32
cloud "positions()" as ext_52
cloud "put()" as ext_41
cloud "release()" as ext_50
cloud "remove()" as ext_56
cloud "reset()" as ext_9
cloud "resetHiddenMismatches()" as ext_10
cloud "saveExpansion()" as ext_44
cloud "saveFilter()" as ext_34
cloud "saveInventoryPreviewSelections()" as ext_37
cloud "scheduleForWorld()" as ext_49
cloud "selections()" as ext_43
cloud "semanticTrackingRepositoryDirectory()" as ext_1
cloud "setChangeInfoHud()" as ext_6
cloud "setMaxNameLengths()" as ext_39
cloud "setMismatchPositionsSelected()" as ext_55
cloud "setRenderThroughMismatchFilter()" as ext_54
cloud "show()" as ext_45
cloud "showTaskError()" as ext_30
cloud "startIfGitmatica()" as ext_8
cloud "trackingOverlayRevision()" as ext_2
cloud "tryAcquireBackground()" as ext_46
cloud "type()" as ext_25
cloud "warn()" as ext_19

m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> m_54
m_3 --> ext_5
m_3 --> ext_6
m_3 --> m_39
m_5 --> ext_7
m_5 --> m_36
m_6 --> ext_8
m_6 --> ext_9
m_6 --> ext_5
m_6 --> ext_10
m_6 --> ext_11
m_6 --> m_44
m_6 --> m_46
m_6 --> m_25
m_7 --> ext_12
m_7 --> ext_13
m_8 --> ext_14
m_8 <--> m_10
m_8 --> ext_15
m_8 --> ext_16
m_9 --> ext_17
m_10 --> m_1
m_10 <--> m_12
m_11 --> ext_18
m_11 --> ext_19
m_12 --> ext_20
m_13 --> ext_14
m_13 --> ext_21
m_13 --> ext_5
m_13 --> ext_22
m_13 --> ext_11
m_13 --> ext_23
m_13 --> ext_12
m_14 --> ext_24
m_14 <--> m_19
m_14 <--> m_18
m_15 --> ext_25
m_15 --> ext_26
m_15 --> ext_27
m_15 <--> m_29
m_15 --> ext_28
m_15 <--> m_22
m_15 --> ext_29
m_15 --> ext_17
m_16 --> ext_30
m_16 --> m_36
m_17 --> ext_31
m_17 --> ext_32
m_17 <--> m_55
m_17 --> ext_33
m_17 --> ext_28
m_17 --> ext_34
m_17 --> m_41
m_17 --> ext_5
m_17 --> ext_6
m_17 --> m_54
m_17 --> m_11
m_17 --> m_36
m_22 --> ext_3
m_23 --> ext_5
m_23 --> m_23
m_23 --> m_25
m_25 --> m_35
m_25 --> m_47
m_25 --> m_25
m_25 --> m_40
m_25 <--> m_13
m_25 --> m_8
m_25 --> m_7
m_27 <--> m_29
m_27 --> ext_29
m_28 --> m_2
m_29 <--> m_24
m_30 --> ext_35
m_31 --> ext_36
m_31 --> ext_25
m_31 --> m_50
m_31 --> m_37
m_31 --> m_52
m_31 --> m_38
m_32 --> ext_25
m_32 --> m_31
m_32 --> m_51
m_32 --> m_42
m_32 --> m_48
m_33 --> m_25
m_33 --> ext_7
m_33 <--> m_9
m_34 --> ext_36
m_34 <--> m_43
m_34 --> ext_35
m_34 --> ext_37
m_35 --> ext_38
m_35 --> m_2
m_35 --> ext_20
m_35 --> ext_39
m_35 <--> m_9
m_36 --> m_25
m_37 --> ext_25
m_38 --> ext_25
m_38 --> ext_27
m_39 --> ext_40
m_39 --> ext_41
m_39 --> ext_42
m_40 --> ext_43
m_40 <--> m_43
m_40 --> ext_33
m_40 --> m_34
m_40 --> m_42
m_40 --> m_48
m_41 --> ext_44
m_42 --> m_42
m_43 <--> m_22
m_43 --> ext_25
m_43 --> ext_27
m_43 --> ext_29
m_43 --> ext_26
m_43 --> ext_36
m_44 --> ext_34
m_44 --> m_48
m_44 --> m_47
m_46 --> ext_11
m_46 --> ext_45
m_46 --> ext_46
m_46 --> ext_47
m_46 --> ext_48
m_46 --> ext_28
m_46 --> m_17
m_46 --> ext_49
m_46 --> ext_50
m_46 --> m_16
m_47 --> ext_5
m_47 --> ext_51
m_47 --> ext_17
m_47 --> ext_52
m_47 --> ext_53
m_47 --> m_4
m_47 --> ext_54
m_48 <--> m_15
m_48 --> ext_52
m_48 --> ext_53
m_48 --> m_4
m_48 --> ext_5
m_48 --> ext_55
m_49 --> ext_25
m_49 --> ext_41
m_49 <--> m_26
m_49 --> m_41
m_49 --> ext_27
m_49 --> m_2
m_49 <--> m_28
m_50 <--> m_22
m_50 --> ext_29
m_50 --> ext_27
m_50 --> m_53
m_50 --> ext_26
m_51 --> ext_35
m_51 --> ext_56
m_51 --> ext_36
m_51 --> m_34
m_52 <--> m_22
m_52 --> ext_27
m_52 --> ext_29
m_52 --> m_53
m_52 --> ext_26
m_53 --> ext_56
@enduml
```

PlantUML sources: [light theme](GuiLvcChangeViewer_decomposition_light.puml) · [dark theme](GuiLvcChangeViewer_decomposition_dark.puml)

---

## Fields

- `SWITCH_OVERLAY_OPERATION` (`String`)  -  Name `"LVC Switch Change Overlay"` of the background task-registry operation held while the overlay is rebuilt for the other revision; while it is held the registry refuses other Gitmatica operations.
- `SAVED_STATE` (`LvcChangeViewerStateStore<SchematicVerifier, LvcChangeEntry, GroupKindKey, ChangeFilter>`)  -  Process-wide store with weak verifier keys that keeps selections, expansion state, filter and inventory-preview selections across screen closes; its class is package-private in `me.arnavpmr.lvc.gui`.
- `repositoryDirectory` (`Path`)  -  Absolute, normalized repository root resolved through `LvcTrackingOverlayService.semanticTrackingRepositoryDirectory` from the placement's schematic file; non-null (enforced in the constructor) and final. Used as the task-registry key and for refresh-marker deletion.
- `placement` (`SchematicPlacement`)  -  Placement currently displayed; replaced with the overlay's placement after a revision switch.
- `verifier` (`SchematicVerifier`)  -  Litematica verifier borrowed from the placement; replaced after a revision switch and assumed to implement `GitmaticaVerifier`.
- `groupExpanded` (`Map<BlockPos, Boolean>`)  -  Expansion flag per spatial-group anchor; missing keys read as `true`.
- `kindExpanded` (`Map<GroupKindKey, Boolean>`)  -  Expansion flag per (group anchor, kind) pair; missing keys read as `false`, and `refreshSpatialGroups` seeds kinds that have mismatches to `true`.
- `filter` (`ChangeFilter`)  -  Active kind filter; initialized from saved state or `ChangeFilter.ALL` and persisted on every change.
- `overlayRevision` (`LvcTrackingOverlayRevision`)  -  Which revision the displayed overlay was loaded from (`CURRENT` or `PARENT`), read at construction from the overlay descriptor and used for the toggle button label.
- `overlaySwitchInProgress` (`boolean`)  -  Re-entry latch; while `true` every screen button is disabled and a second switch request returns immediately.
- `spatialGroups` (`List<Group<Entry>>`)  -  Current immutable row model produced by `LvcVerifierDiffGroups.build`; `List.of()` until the first `refreshSpatialGroups()`.
- `inventoryPreviewSelections` (`List<LvcChangeEntry>`)  -  Selected entries that expose an inventory preview, in selection order; `lockedInventoryPreview` returns the last one.

---

## GuiLvcChangeViewer (Constructor)

### Signature
```java
public GuiLvcChangeViewer(SchematicPlacement placement)
```

### Description
Creates the screen for `placement`, borrowing its verifier and resolving the tracking repository from the placement's schematic file. Initializes the filter and inventory-preview selections from `SAVED_STATE`, sets the title, enables the Gitmatica change InfoHUD on the verifier, and restores saved expansion flags. Throws `NullPointerException` with message `"Gitmatica tracking overlay repository"` when the placement is not a semantic tracking overlay.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `SchematicPlacement` | Placement to show; must expose a non-null verifier and a schematic file inside an LVC tracking cache. |

### Returns
`GuiLvcChangeViewer` instance.

---

## getBrowserWidth

### Signature
```java
protected int getBrowserWidth()
```

### Description
Returns `getScreenWidth() - 20`, the width given to the entry list.

### Parameters
None.

### Returns
`int`  -  browser width in GUI pixels.

---

## getBrowserHeight

### Signature
```java
public int getBrowserHeight()
```

### Description
Returns `getScreenHeight() - 94`, leaving room for the two button rows, the status labels and the bottom navigation bar.

### Parameters
None.

### Returns
`int`  -  browser height in GUI pixels.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Rebuilds the row model, pushes the current filter to the verifier's render-through filter, lets `GuiListBase` create the list widget, then restores selections. Adds the verifier-action row (`START`, `STOP`, `RESET_VERIFIER`, `SET_LIST_TYPE`, `RESET_IGNORED`, `TOGGLE_INFO_HUD`), the filter row (`FILTER_ALL`, `FILTER_ADDED`, `FILTER_CHANGED`, `FILTER_REMOVED`, `FILTER_INVENTORY`, `TOGGLE_OVERLAY_REVISION`), the status labels and the navigation buttons.

### Parameters
None.

### Returns
`void`

---

## addNavigationButtons

### Signature
```java
private void addNavigationButtons(int y)
```

### Description
Adds Litematica's main-menu button via `ButtonListenerChangeMenu` with `ButtonType.MAIN_MENU`, and to its left a `gitmatica.gui.title.lvc_project_manager` button that calls `LvcSchematicPlacementRowActions.openProjectManager(this.placement)`. Both are bottom-right aligned and sized from their translated labels.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `y` | `int` | GUI y coordinate for the button row. |

### Returns
`void`

---

## addStatusLabels

### Signature
```java
private void addStatusLabels(int y)
```

### Description
Adds status text below the buttons. While the verifier is active it shows `litematica.gui.label.schematic_verifier.status.verifying` with unseen/total chunk counts; once finished it shows the block counts (added, removed, changed blocks, changed states) and an inventory-changed count colored with `LvcChangeEntry.kindTextColor(Kind.INVENTORIES_CHANGED)`. Nothing is added while the verifier is neither active nor finished.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `y` | `int` | GUI y coordinate of the first label. |

### Returns
`void`

---

## createButton

### Signature
```java
private int createButton(int x, int y, int width, ButtonListener.Type type)
```

### Description
Builds and registers one `ButtonGeneric` for `type`, translating its label, choosing whether it starts enabled, forcing it disabled while `overlaySwitchInProgress`, and computing the width from the label when `width == -1`. Filter buttons are disabled when that filter is already active; `START` is disabled while the verifier runs, `STOP` only while it runs, and `RESET_IGNORED` only when hidden mismatches exist.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | GUI x coordinate. |
| `y` | `int` | GUI y coordinate. |
| `width` | `int` | Fixed width, or `-1` to size from the label. |
| `type` | `ButtonListener.Type` | Button identity used for the label and the click action. |

### Returns
`int`  -  the final button width, so callers can advance `x`.

---

## getPlacement

### Signature
```java
public SchematicPlacement getPlacement()
```

### Description
Returns the placement currently displayed; after a successful revision switch this is the placement owned by the newly loaded overlay.

### Parameters
None.

### Returns
`SchematicPlacement`  -  current placement, never null.

---

## updateTitle

### Signature
```java
private void updateTitle()
```

### Description
Sets the screen title from `gitmatica.gui.title.lvc_change_viewer` with the placement name as argument.

### Parameters
None.

### Returns
`void`

---

## switchOverlayRevision

### Signature
```java
private void switchOverlayRevision()
```

### Description
Starts an asynchronous rebuild of the tracking overlay from the other revision (`CURRENT` ↔ `PARENT`). Returns early when a switch is already in progress, when no client world is loaded (error `gitmatica.error.lvc_project.no_world`), or when `LvcTaskRegistry.tryAcquireBackground` refuses the `SWITCH_OVERLAY_OPERATION` (error `gitmatica.error.lvc_project.operation_running` with the active operation name). On success it sets the latch, constructs an `LvcSemanticOverlayTask` with `startVerifier = true` and the target revision, and schedules it with `LvcTaskScheduling.scheduleForWorld`; a synchronous exception releases the handle and routes to `failOverlaySwitch`.

### Parameters
None.

### Returns
`void`

---

## finishOverlaySwitch

### Signature
```java
private void finishOverlaySwitch(LvcTrackingOverlay overlay,
                                     LvcTrackingOverlayRevision targetRevision)
```

### Description
Success callback of the overlay task. Replaces `placement` and `verifier` from the overlay, records `targetRevision`, clears the latch and the inventory-preview selections, drops the old rows, saves the filter and expansion state for the new verifier, re-enables the change InfoHUD, updates the title, deletes the refresh marker and reinitializes the GUI if it is still open.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `overlay` | `LvcTrackingOverlay` | Newly loaded overlay supplying the placement and verifier. |
| `targetRevision` | `LvcTrackingOverlayRevision` | Revision the overlay was built from. |

### Returns
`void`

---

## failOverlaySwitch

### Signature
```java
private void failOverlaySwitch(Exception exception)
```

### Description
Failure callback of the overlay task: clears the latch, reports the error through `LvcGuiMessages.showTaskError(Operation.LOAD_OVERLAY, "gitmatica.error.lvc_project.tracking_failed", exception)`, and reinitializes the GUI if it is still open. The operation handle has already been released by the task base at this point.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `exception` | `Exception` | Failure reported by the task, or the exception thrown while scheduling it. |

### Returns
`void`

---

## abortOverlaySwitch

### Signature
```java
private void abortOverlaySwitch()
```

### Description
Abort callback of the overlay task: clears the latch, writes a debug line containing the repository directory, and reinitializes the GUI if it is still open.

### Parameters
None.

### Returns
`void`

---

## clearRefreshMarkerAfterOverlaySwitch

### Signature
```java
private void clearRefreshMarkerAfterOverlaySwitch()
```

### Description
Calls `LvcRefreshMarker.delete(repositoryDirectory)` so the freshly loaded overlay is not flagged as needing a refresh. Any exception is logged as a warning and suppressed.

### Parameters
None.

### Returns
`void`

---

## reinitializeIfOpen

### Signature
```java
private void reinitializeIfOpen()
```

### Description
Calls `initGui()` only when `GuiUtils.getCurrentScreen()` is still this screen, so late task callbacks do not rebuild a screen the player already closed.

### Parameters
None.

### Returns
`void`

---

## isGroupExpanded

### Signature
```java
public boolean isGroupExpanded(BlockPos groupAnchor)
```

### Description
Returns the stored expansion flag for a group anchor, defaulting to `true` so new groups start expanded. The list widget and the row widget query it while building and drawing group rows.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `groupAnchor` | `BlockPos` | Anchor position identifying the spatial group. |

### Returns
`boolean`  -  `true` when the group's kinds and rows are visible.

---

## isKindExpanded

### Signature
```java
public boolean isKindExpanded(BlockPos groupAnchor, Kind kind)
```

### Description
Returns the stored expansion flag for one (group anchor, kind) pair, defaulting to `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `groupAnchor` | `BlockPos` | Anchor of the owning group. |
| `kind` | `Kind` | Change kind of the kind row. |

### Returns
`boolean`  -  `true` when the kind's data rows are visible.

---

## isKindVisible

### Signature
```java
public boolean isKindVisible(Kind kind)
```

### Description
Returns `this.filter.includes(kind)`; the row widget and `entriesSelectedBy` use it to hide filtered-out kinds.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `kind` | `Kind` | Change kind to test. |

### Returns
`boolean`  -  `true` when the active filter admits `kind`.

---

## isGroupVisible

### Signature
```java
public boolean isGroupVisible(Group<Entry> group)
```

### Description
Returns `true` when at least one kind visible under the active filter has entries in `group`, so groups emptied by the filter are not rendered.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `group` | `Group<Entry>` | Spatial group to test. |

### Returns
`boolean`  -  `true` when the group has at least one visible entry.

---

## setFilter

### Signature
```java
private void setFilter(ChangeFilter filter)
```

### Description
Stores `filter`, saves it in `SAVED_STATE` under the current verifier, then re-syncs the selected mismatch positions and the verifier's render-through filter so the world overlay matches the new filter. The list is not rebuilt here; the button listener's trailing `initGui()` recreates it with the new visibility.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `filter` | `ChangeFilter` | Filter selected by one of the `FILTER_*` buttons. |

### Returns
`void`

---

## spatialGroups

### Signature
```java
public List<Group<Entry>> spatialGroups()
```

### Description
Returns the current grouped row model; the list is immutable and replaced wholesale by `refreshSpatialGroups()`.

### Parameters
None.

### Returns
`List<Group<Entry>>`  -  spatial groups in build order (empty before the first refresh).

---

## refreshSpatialGroups

### Signature
```java
private void refreshSpatialGroups()
```

### Description
Rebuilds `spatialGroups` with `LvcVerifierDiffGroups.build(this.verifier)` and seeds missing expansion defaults: every group is expanded, and every (group, kind) with a non-zero `LvcChangeEntry.mismatchCount` is expanded. Finishes by recomputing the widget column widths through `WidgetLvcChangeViewerEntry.setMaxNameLengths(this.allChangeEntries())`.

### Parameters
None.

### Returns
`void`

---

## allChangeEntries

### Signature
```java
private List<BlockMismatch> allChangeEntries()
```

### Description
Flattens every entry of every kind of every group into a single list of `BlockMismatch` objects. Used for column-width measurement and for the debug row-count log in `onTaskCompleted`.

### Parameters
None.

### Returns
`List<BlockMismatch>`  -  one element per diff entry, duplicates included.

---

## changeCounts

### Signature
```java
private ChangeCounts changeCounts()
```

### Description
Counts the five change kinds across all groups with `count(Kind)` and packs them into a `ChangeCounts` in the declaration order added, removed, changed states, changed blocks, changed inventories.

### Parameters
None.

### Returns
`ChangeCounts`  -  aggregate counts for the status labels.

---

## count

### Signature
```java
private int count(Kind kind)
```

### Description
Sums `LvcChangeEntry.mismatchCount(group, kind)` over all spatial groups.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `kind` | `Kind` | Change kind to total. |

### Returns
`int`  -  number of mismatched blocks or inventories of that kind.

---

## onTaskCompleted

### Signature
```java
public void onTaskCompleted()
```

### Description
`ICompletionListener` callback invoked by Litematica's task scheduler when the verifier finishes. When this screen is still current it rebuilds the GUI and logs the placement name, group count and row count at debug level.

### Parameters
None.

### Returns
`void`

---

## lockedInventoryPreview

### Signature
```java
@Nullable
public VerifierInventoryPreview lockedInventoryPreview()
```

### Description
Walks `inventoryPreviewSelections` from last to first and returns the first non-null inventory preview. The list widget shows this locked preview instead of the hovered one, which is how multi-selected inventory rows stay comparable.

### Parameters
None.

### Returns
`VerifierInventoryPreview`  -  preview of the most recently selected inventory entry, or `null` when none is selected.

---

## verifier

### Signature
```java
public SchematicVerifier verifier()
```

### Description
Returns the verifier currently displayed; it changes after a successful revision switch.

### Parameters
None.

### Returns
`SchematicVerifier`  -  current verifier, never null.

---

## hideMismatch

### Signature
```java
public void hideMismatch(BlockMismatch mismatch)
```

### Description
Forwards the mismatch to `gitmatica$hideMismatch` on the verifier extension and rebuilds the GUI so the row disappears.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatch` | `BlockMismatch` | Mismatch to add to the verifier's ignored set. |

### Returns
`void`

---

## onSelectionChange

### Signature
```java
public void onSelectionChange(@Nullable LvcChangeEntry entry)
```

### Description
Handles a list selection change. Null, `HEADER` and `EMPTY` rows are ignored; for group, kind and data rows it normalizes the parent/child selection, updates the inventory-preview selection, saves the selection set and pushes selected positions to the verifier. If the Litematica verifier overlay config is disabled it shows the `litematica.message.warn.schematic_verifier.overlay_disabled` warning.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `LvcChangeEntry` | Newly selected row, or `null` when the selection was cleared. |

### Returns
`void`

---

## updateInventoryPreviewSelection

### Signature
```java
private void updateInventoryPreviewSelection(LvcChangeEntry selectedEntry)
```

### Description
If the selected entry exposes an inventory preview, removes it from the preview list and re-adds it when it is still selected, which moves it to the end (the locked position). Always prunes the list afterwards.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `selectedEntry` | `LvcChangeEntry` | Row that just changed selection. |

### Returns
`void`

---

## pruneInventoryPreviewSelections

### Signature
```java
private void pruneInventoryPreviewSelections()
```

### Description
Removes preview selections that are no longer selected, no longer exist in the model, or no longer expose a preview, then stores the pruned list in `SAVED_STATE`.

### Parameters
None.

### Returns
`void`

---

## normalizeSelectionHierarchy

### Signature
```java
private void normalizeSelectionHierarchy(LvcChangeEntry selectedEntry)
```

### Description
Enforces the group → kind → data selection rule: selecting a group adds or removes all of its kind and data rows, selecting a kind deselects the group ancestor and applies to its data rows, and selecting a data row deselects both ancestors. Ancestors are never selected automatically; other row types fall through unchanged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `selectedEntry` | `LvcChangeEntry` | Group, kind or data row that changed selection. |

### Returns
`void`

---

## updateGroupDescendantSelections

### Signature
```java
private void updateGroupDescendantSelections(LvcChangeEntry groupEntry,
                                                  Set<LvcChangeEntry> selections, boolean selected)
```

### Description
For a group row, iterates every kind that has entries in the group and sets each kind row and each of its data rows to `selected`. Does nothing when the group anchor is no longer in the model.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `groupEntry` | `LvcChangeEntry` | Group row whose descendants are updated. |
| `selections` | `Set<LvcChangeEntry>` | Live selection set of the list widget. |
| `selected` | `boolean` | Target state taken from the group row's own selection. |

### Returns
`void`

---

## updateKindDescendantSelections

### Signature
```java
private void updateKindDescendantSelections(LvcChangeEntry kindEntry,
                                                 Set<LvcChangeEntry> selections, boolean selected)
```

### Description
Sets every data row of `kindEntry.kind()` in the owning group to `selected`; returns without changes when the group or the kind is null.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `kindEntry` | `LvcChangeEntry` | Kind row whose data rows are updated. |
| `selections` | `Set<LvcChangeEntry>` | Live selection set of the list widget. |
| `selected` | `boolean` | Target state taken from the kind row's own selection. |

### Returns
`void`

---

## removeSelectedGroupAncestor

### Signature
```java
private void removeSelectedGroupAncestor(LvcChangeEntry entry, Set<LvcChangeEntry> selections)
```

### Description
Removes every selected `GROUP` entry whose `groupAnchor` equals the entry's anchor.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `LvcChangeEntry` | Kind or data row being selected. |
| `selections` | `Set<LvcChangeEntry>` | Live selection set of the list widget. |

### Returns
`void`

---

## removeSelectedKindAncestor

### Signature
```java
private void removeSelectedKindAncestor(LvcChangeEntry entry, Set<LvcChangeEntry> selections)
```

### Description
Removes every selected `KIND` entry with the same anchor and the same `kind`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `LvcChangeEntry` | Data row being selected. |
| `selections` | `Set<LvcChangeEntry>` | Live selection set of the list widget. |

### Returns
`void`

---

## updateSelection

### Signature
```java
private void updateSelection(Set<LvcChangeEntry> selections, LvcChangeEntry entry, boolean selected)
```

### Description
Adds `entry` to `selections` when `selected` is `true`, otherwise removes it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `selections` | `Set<LvcChangeEntry>` | Live selection set of the list widget. |
| `entry` | `LvcChangeEntry` | Row to add or remove. |
| `selected` | `boolean` | Desired membership. |

### Returns
`void`

---

## saveSelections

### Signature
```java
private void saveSelections()
```

### Description
Stores an immutable copy of the list widget's selection set under the current verifier in `SAVED_STATE`.

### Parameters
None.

### Returns
`void`

---

## restoreSelections

### Signature
```java
private void restoreSelections()
```

### Description
Restores saved selections that still exist in the rebuilt model, replaces the widget selection with the survivors, prunes inventory previews, saves the result again and syncs selected mismatch positions. Returns immediately when nothing was saved.

### Parameters
None.

### Returns
`void`

---

## selectionStillExists

### Signature
```java
private boolean selectionStillExists(LvcChangeEntry selection)
```

### Description
Checks a saved row against the current model: a `GROUP` exists whenever its anchor does, a `KIND` needs a non-empty entry list for its kind, and a `DATA` row needs its `Entry` to be contained in that list. `HEADER` and `EMPTY` rows never exist.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `selection` | `LvcChangeEntry` | Saved row to validate. |

### Returns
`boolean`  -  `true` when the row can still be selected in the current model.

---

## toggleExpanded

### Signature
```java
public void toggleExpanded(LvcChangeEntry entry)
```

### Description
Flips the expansion flag of a `GROUP` or `KIND` row, persists both expansion maps and refreshes the list entries. Other row types are ignored.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `LvcChangeEntry` | Row whose expand/collapse arrow was clicked. |

### Returns
`void`

---

## restoreExpansionState

### Signature
```java
private void restoreExpansionState()
```

### Description
Copies saved group flags (only entries whose key is a `BlockPos`) and all saved kind flags into the live maps; anything not saved keeps its default. Called once from the constructor.

### Parameters
None.

### Returns
`void`

---

## saveExpansionState

### Signature
```java
private void saveExpansionState()
```

### Description
Persists both `groupExpanded` and `kindExpanded` for the current verifier in `SAVED_STATE`.

### Parameters
None.

### Returns
`void`

---

## syncSelectedMismatchPositions

### Signature
```java
private void syncSelectedMismatchPositions()
```

### Description
Collects the block positions of every entry covered by the current selection, de-duplicates them by (position, mismatch type), and passes the `MismatchRenderPos` values to `gitmatica$setMismatchPositionsSelected` so selected changes are highlighted in the world.

### Parameters
None.

### Returns
`void`

---

## syncRenderThroughMismatchFilter

### Signature
```java
private void syncRenderThroughMismatchFilter()
```

### Description
Pushes the filter to the verifier's render-through filter. For `ChangeFilter.ALL` it clears the filter; otherwise it collects the positions of all entries of visible kinds and calls `gitmatica$setRenderThroughMismatchFilter`, so only filtered-in changes are drawn in the world.

### Parameters
None.

### Returns
`void`

---

## entriesSelectedBy

### Signature
```java
private List<Entry> entriesSelectedBy(LvcChangeEntry selected)
```

### Description
Resolves which diff entries a selected row covers: the row's own `Entry` for a `DATA` row whose kind is visible, all entries of the kind for a `KIND` row, and all entries of visible kinds for a `GROUP` row. Returns an empty list for unknown groups, hidden kinds and header/empty rows.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `selected` | `LvcChangeEntry` | Selected row. |

### Returns
`List<Entry>`  -  diff entries covered by the row.

---

## groupFor

### Signature
```java
@Nullable
private Group<Entry> groupFor(@Nullable BlockPos anchor)
```

### Description
Finds the spatial group whose anchor equals `anchor` by linear scan of `spatialGroups`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `anchor` | `BlockPos` | Group anchor to look up; may be null. |

### Returns
`Group<Entry>`  -  matching group, or `null` when the anchor is null or no longer present.

---

## getSelectionListener

### Signature
```java
protected ISelectionListener<LvcChangeEntry> getSelectionListener()
```

### Description
Returns `this`, so the list widget reports selection changes to `onSelectionChange`.

### Parameters
None.

### Returns
`ISelectionListener<LvcChangeEntry>`  -  this screen.

---

## createListWidget

### Signature
```java
protected WidgetListLvcChangeViewerEntries createListWidget(int listX, int listY)
```

### Description
Creates the multi-select list widget spanning `getBrowserWidth()` by `getBrowserHeight()` at the given position, with this screen as both the view model and the selection listener.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `listX` | `int` | GUI x coordinate of the list. |
| `listY` | `int` | GUI y coordinate of the list. |

### Returns
`WidgetListLvcChangeViewerEntries`  -  new list widget.

---

## GroupKindKey (record)

### Signature
```java
private record GroupKindKey(BlockPos groupAnchor, Kind kind)
```

### Description
Composite key for `kindExpanded`: one entry per (group anchor, change kind). Record equality keeps expansion flags attached to the same kind row when the model is rebuilt.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `groupAnchor` | `BlockPos` | Anchor of the owning group. |
| `kind` | `Kind` | Change kind of the row. |

### Returns
`GroupKindKey` instance.

---

## SelectedPosition (record)

### Signature
```java
private record SelectedPosition(BlockPos position, MismatchType type)
```

### Description
De-duplication key for rendered mismatch positions: two entries with the same block position and the same mismatch type collapse into one `MismatchRenderPos`. The compact constructor replaces `position` with `position.immutable()` so later mutations of the caller's `BlockPos` cannot corrupt the key.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Block position of the mismatch. |
| `type` | `MismatchType` | Litematica mismatch type used for coloring. |

### Returns
`SelectedPosition` instance.

---

## ChangeCounts (record)

### Signature
```java
private record ChangeCounts(int added, int removed, int changedStates, int changedBlocks, int changedInventories)
```

### Description
Immutable aggregate returned by `changeCounts()`. Component order is the declaration order; it differs from the argument order of the status translation, which takes added, removed, changed blocks, changed states.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `added` | `int` | Count of `Kind.BLOCKS_ADDED` mismatches. |
| `removed` | `int` | Count of `Kind.BLOCKS_REMOVED` mismatches. |
| `changedStates` | `int` | Count of `Kind.BLOCKSTATE_CHANGED` mismatches. |
| `changedBlocks` | `int` | Count of `Kind.BLOCKS_CHANGED` mismatches. |
| `changedInventories` | `int` | Count of `Kind.INVENTORIES_CHANGED` mismatches. |

### Returns
`ChangeCounts` instance.

---

## ChangeFilter (enum)

### Signature
```java
private enum ChangeFilter
```

### Description
The row filter behind the `FILTER_*` buttons, persisted via `SAVED_STATE`. Constants: `ALL` (every kind), `ADDED` (`Kind.BLOCKS_ADDED` only), `CHANGED` (`Kind.BLOCKS_CHANGED` and `Kind.BLOCKSTATE_CHANGED`), `REMOVED` (`Kind.BLOCKS_REMOVED` only) and `INVENTORY` (`Kind.INVENTORIES_CHANGED` only).

### Parameters
None.

### Returns
`ChangeFilter`  -  the constant currently stored in `filter`.

---

## includes

### Signature
```java
private boolean includes(Kind kind)
```

### Description
Maps a filter constant to the kinds it admits. `ALL` admits everything; the other constants match exactly the kinds listed for them in `ChangeFilter`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `kind` | `Kind` | Change kind to test. |

### Returns
`boolean`  -  `true` when the filter shows `kind`.

---

## ButtonListener (record)

### Signature
```java
private record ButtonListener(Type type, GuiLvcChangeViewer parent) implements IButtonActionListener
```

### Description
Action listener created per button by `createButton`. It binds the button identity to the owning screen and implements `IButtonActionListener`, so the screen's `initGui` only has to supply the type.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `ButtonListener.Type` | Which button was created. |
| `parent` | `GuiLvcChangeViewer` | Screen that owns the verifier, placement and filter. |

### Returns
`ButtonListener` instance.

---

## actionPerformedWithButton

### Signature
```java
public void actionPerformedWithButton(ButtonBase button, int mouseButton)
```

### Description
Dispatches a press. `START` resumes a paused verifier or delegates to `LvcVerifierStartWorkflow.startIfGitmatica`, returning without a GUI rebuild when that workflow handled the start; `STOP` stops verification; `RESET_VERIFIER` resets; `SET_LIST_TYPE` resets and cycles the placement's `BlockInfoListType`, passing `mouseButton == 0` as the cycle argument; `RESET_IGNORED` restores hidden mismatches; `TOGGLE_INFO_HUD` toggles the verifier's InfoHUD renderer; the `FILTER_*` buttons call `setFilter`; `TOGGLE_OVERLAY_REVISION` calls `switchOverlayRevision`. Unless `START` returned early, the screen is reinitialized at the end so labels and enabled states refresh.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `button` | `ButtonBase` | Button that was pressed (unused). |
| `mouseButton` | `int` | Mouse button index; `0` means left click for `SET_LIST_TYPE`. |

### Returns
`void`

---

## ButtonListener.Type (enum)

### Signature
```java
enum Type
```

### Description
Button identities: `START`, `STOP`, `RESET_VERIFIER`, `SET_LIST_TYPE`, `RESET_IGNORED`, `TOGGLE_INFO_HUD`, `FILTER_ALL`, `FILTER_ADDED`, `FILTER_CHANGED`, `FILTER_REMOVED`, `FILTER_INVENTORY` and `TOGGLE_OVERLAY_REVISION`. `createButton` uses the constant to choose the label and enabled state; `actionPerformedWithButton` uses it to choose the action.

### Parameters
None.

### Returns
`ButtonListener.Type`  -  constant identifying the button.

---

## See Also

- **Software Detailed Design:** [GuiLvcChangeViewer_SDD.md](./GuiLvcChangeViewer_SDD.md)
