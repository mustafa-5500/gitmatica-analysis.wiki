# GuiLvcChangeViewer — Software Detailed Design

> **API Documentation:** [GuiLvcChangeViewer.md](./GuiLvcChangeViewer.md)  
> **Source File:** [GuiLvcChangeViewer.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcChangeViewer.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `getBrowserWidth()`](#6-getbrowserwidth)
- [7. `getBrowserHeight()`](#7-getbrowserheight)
- [8. `initGui()`](#8-initgui)
- [9. `addNavigationButtons()`](#9-addnavigationbuttons)
- [10. `addStatusLabels()`](#10-addstatuslabels)
- [11. `createButton()`](#11-createbutton)
- [12. `getPlacement()`](#12-getplacement)
- [13. `updateTitle()`](#13-updatetitle)
- [14. `switchOverlayRevision()`](#14-switchoverlayrevision)
- [15. `finishOverlaySwitch()`](#15-finishoverlayswitch)
- [16. `failOverlaySwitch()`](#16-failoverlayswitch)
- [17. `abortOverlaySwitch()`](#17-abortoverlayswitch)
- [18. `clearRefreshMarkerAfterOverlaySwitch()`](#18-clearrefreshmarkerafteroverlayswitch)
- [19. `reinitializeIfOpen()`](#19-reinitializeifopen)
- [20. `isGroupExpanded()`](#20-isgroupexpanded)
- [21. `isKindExpanded()`](#21-iskindexpanded)
- [22. `isKindVisible()`](#22-iskindvisible)
- [23. `isGroupVisible()`](#23-isgroupvisible)
- [24. `setFilter()`](#24-setfilter)
- [25. `spatialGroups()`](#25-spatialgroups)
- [26. `refreshSpatialGroups()`](#26-refreshspatialgroups)
- [27. `allChangeEntries()`](#27-allchangeentries)
- [28. `changeCounts()`](#28-changecounts)
- [29. `count()`](#29-count)
- [30. `onTaskCompleted()`](#30-ontaskcompleted)
- [31. `lockedInventoryPreview()`](#31-lockedinventorypreview)
- [32. `verifier()`](#32-verifier)
- [33. `hideMismatch()`](#33-hidemismatch)
- [34. `onSelectionChange()`](#34-onselectionchange)
- [35. `updateInventoryPreviewSelection()`](#35-updateinventorypreviewselection)
- [36. `pruneInventoryPreviewSelections()`](#36-pruneinventorypreviewselections)
- [37. `normalizeSelectionHierarchy()`](#37-normalizeselectionhierarchy)
- [38. `updateGroupDescendantSelections()`](#38-updategroupdescendantselections)
- [39. `updateKindDescendantSelections()`](#39-updatekinddescendantselections)
- [40. `removeSelectedGroupAncestor()`](#40-removeselectedgroupancestor)
- [41. `removeSelectedKindAncestor()`](#41-removeselectedkindancestor)
- [42. `updateSelection()`](#42-updateselection)
- [43. `saveSelections()`](#43-saveselections)
- [44. `restoreSelections()`](#44-restoreselections)
- [45. `selectionStillExists()`](#45-selectionstillexists)
- [46. `toggleExpanded()`](#46-toggleexpanded)
- [47. `restoreExpansionState()`](#47-restoreexpansionstate)
- [48. `saveExpansionState()`](#48-saveexpansionstate)
- [49. `syncSelectedMismatchPositions()`](#49-syncselectedmismatchpositions)
- [50. `syncRenderThroughMismatchFilter()`](#50-syncrenderthroughmismatchfilter)
- [51. `entriesSelectedBy()`](#51-entriesselectedby)
- [52. `groupFor()`](#52-groupfor)
- [53. `getSelectionListener()`](#53-getselectionlistener)
- [54. `createListWidget()`](#54-createlistwidget)
- [55. `GroupKindKey`](#55-groupkindkey)
- [56. `SelectedPosition`](#56-selectedposition)
- [57. `ChangeCounts`](#57-changecounts)
- [58. `ChangeFilter`](#58-changefilter)
- [59. `includes()`](#59-includes)
- [60. `ButtonListener`](#60-buttonlistener)
- [61. `actionPerformedWithButton()`](#61-actionperformedwithbutton)
- [62. `ButtonListener.Type`](#62-buttonlistenertype)


## Usage

`GuiLvcChangeViewer` is the client-side change-viewer screen for one LVC tracking-overlay placement. It is constructed on the render thread by `GuiLvcProjectController.openChangeViewer()` (after `requireTrackingPlacement`) or by the `MixinKeyCallbackHotkeys` handler for Litematica's "open schematic verifier" hotkey, and it is opened through `GuiBase.openGui`. Its lifecycle follows the screen: fields survive screen re-inits, while long-lived UI state is parked in the static `SAVED_STATE` store keyed by the verifier instance. All methods are expected to run on the client thread; the only asynchronous work is the chunk-budgeted `LvcSemanticOverlayTask` scheduled through `LvcTaskScheduling`, whose callbacks are re-dispatched onto the client thread by `LvcTaskBase` after checking the task epoch.

---

## 1. Overview

The screen turns the verifier's flat mismatch maps into a navigable tree: `LvcVerifierDiffGroups.build` groups mismatches into spatial components, and every component becomes a group row with one kind row per `Kind` and one data row per aggregated `Entry`. The viewer owns nothing but presentation state — expansion flags, the active filter, the selected rows, and which selected rows lock an inventory preview. It pushes three things back into the verifier extension: hidden mismatches (`gitmatica$hideMismatch`), the selected-position highlight (`gitmatica$setMismatchPositionsSelected`) and the render-through filter (`gitmatica$setRenderThroughMismatchFilter` / `gitmatica$clearRenderThroughMismatchFilter`), so the in-world overlay always matches what the list shows.

The second responsibility is revision comparison. `switchOverlayRevision` toggles the overlay between the current commit and its parent by acquiring the single background-operation slot, parsing/scheduling an `LvcSemanticOverlayTask`, and swapping the screen's `placement` and `verifier` when the task succeeds. Invariants: `repositoryDirectory` never changes; `placement` and `verifier` always belong to the same overlay; `overlaySwitchInProgress` is the only re-entrancy guard and disables all buttons while set; `spatialGroups` is always an immutable snapshot rebuilt wholesale so saved selections can be validated against it.

Nested types:

- `GroupKindKey` (record)  -  value key `(groupAnchor, kind)` for the per-kind expansion map.
- `SelectedPosition` (record)  -  value key `(position, mismatchType)` that de-duplicates rendered mismatch positions; the compact constructor stores an immutable position.
- `ChangeCounts` (record)  -  aggregate of the five kind counts shown in the status labels.
- `ChangeFilter` (enum)  -  `ALL`, `ADDED`, `CHANGED`, `REMOVED`, `INVENTORY`; `includes(Kind)` decides which kinds are visible.
- `ButtonListener` (record)  -  `(Type type, GuiLvcChangeViewer parent)` action listener implementing `IButtonActionListener`.
- `ButtonListener.Type` (enum)  -  `START`, `STOP`, `RESET_VERIFIER`, `SET_LIST_TYPE`, `RESET_IGNORED`, `TOGGLE_INFO_HUD`, `FILTER_ALL`, `FILTER_ADDED`, `FILTER_CHANGED`, `FILTER_REMOVED`, `FILTER_INVENTORY`, `TOGGLE_OVERLAY_REVISION`.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcChangeViewer.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlay;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Optional;
import java.util.Set;
import javax.annotation.Nullable;
import net.minecraft.client.Minecraft;
import net.minecraft.client.input.MouseButtonEvent;
import net.minecraft.client.multiplayer.ClientLevel;
import net.minecraft.core.BlockPos;
import fi.dy.masa.litematica.config.Configs;
import fi.dy.masa.litematica.config.Hotkeys;
import fi.dy.masa.litematica.gui.GuiMainMenu.ButtonListenerChangeMenu;
import fi.dy.masa.litematica.render.infohud.InfoHud;
import fi.dy.masa.litematica.render.infohud.RenderPhase;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.BlockMismatch;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchType;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchRenderPos;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryPreview;
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifiers;
import fi.dy.masa.litematica.util.BlockInfoListType;
import fi.dy.masa.malilib.gui.GuiListBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.gui.button.ButtonBase;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.button.IButtonActionListener;
import fi.dy.masa.malilib.gui.interfaces.ISelectionListener;
import fi.dy.masa.malilib.interfaces.ICompletionListener;
import fi.dy.masa.malilib.util.GuiUtils;
import fi.dy.masa.malilib.util.InfoUtils;
import fi.dy.masa.malilib.util.StringUtils;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcFriendlyErrors.Operation;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Group;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Kind;
import me.arnavpmr.lvc.diff.LvcVerifierDiffGroups;
import me.arnavpmr.lvc.diff.LvcVerifierDiffGroups.Entry;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayRevision;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcRefreshMarker;
import me.arnavpmr.lvc.task.LvcSemanticOverlayTask;
import me.arnavpmr.lvc.task.LvcTaskCallbacks;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
import me.arnavpmr.lvc.task.LvcTaskScheduling;
import me.arnavpmr.lvc.gui.widgets.LvcChangeEntry;
import me.arnavpmr.lvc.gui.widgets.LvcChangeViewerView;
import me.arnavpmr.lvc.gui.widgets.WidgetListLvcChangeViewerEntries;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcChangeViewerEntry;
```

- Litematica screen/verifier types (`GuiListBase`, `SchematicPlacement`, `SchematicVerifier`, `BlockMismatch`, `MismatchType`, `MismatchRenderPos`, `InfoHud`, `RenderPhase`, `Configs`, `Hotkeys`, `ButtonListenerChangeMenu`, `BlockInfoListType`)  -  base screen, the borrowed verifier, its mismatch/render types and the InfoHUD/overlay settings the buttons read.
- Malilib GUI utilities (`MessageType`, `ButtonBase`, `ButtonGeneric`, `IButtonActionListener`, `ISelectionListener`, `ICompletionListener`, `GuiUtils`, `InfoUtils`, `StringUtils`)  -  buttons, selection/completion contracts, translated labels and current-screen checks.
- Gitmatica diff model (`LvcVerifierDiffGroups`, `Group`, `Kind`, `Entry`)  -  turns the verifier into the row model consumed by the list widget.
- Gitmatica overlay layer (`LvcTrackingOverlayService`, `LvcTrackingOverlay`, `LvcTrackingOverlayRevision`)  -  repository-directory resolution, overlay revision detection and the overlay returned by the switch task.
- Gitmatica task layer (`LvcOperationHandle`, `LvcTaskRegistry`, `LvcSemanticOverlayTask`, `LvcTaskCallbacks`, `LvcTaskScheduling`, `LvcRefreshMarker`)  -  single-operation acquisition, chunked overlay rebuild and refresh-marker cleanup.
- Gitmatica GUI helpers (`LvcDiagnostics`, `Operation`, `LvcGuiMessages` in the same package, `LvcVerifierStartWorkflow`, `LvcSchematicPlacementRowActions`, `GitmaticaVerifiers`, `VerifierInventoryPreview`)  -  diagnostics, friendly error routing, verifier start workflow, navigation actions and the verifier extension entry point.
- Java collections and nullability (`Path`, `ArrayList`, `HashMap`, `HashSet`, `LinkedHashMap`, `List`, `Map`, `Objects`, `Optional`, `Set`, `Nullable`)  -  state containers, required-null checks, the optional task handle and annotation.
- `Minecraft`/`ClientLevel`/`BlockPos`  -  client world for scheduling and block keys. `MouseButtonEvent` is imported but not referenced by the current body.

---

## 3. Class Declaration

```java
public class GuiLvcChangeViewer extends GuiListBase<LvcChangeEntry, WidgetLvcChangeViewerEntry, WidgetListLvcChangeViewerEntries>
        implements ISelectionListener<LvcChangeEntry>, ICompletionListener, LvcChangeViewerView
{
```

`GuiListBase` supplies the list-screen skeleton (title, buttons, `getListWidget()`, `initGui`); the three type parameters bind it to `LvcChangeEntry` rows, their widget and the custom list widget. The interfaces make the screen the list's selection listener (`onSelectionChange`), an `ICompletionListener` for the verifier/overlay tasks (`onTaskCompleted`), and the `LvcChangeViewerView` that the list widget and entry widgets render against.

---

## 4. Instance Fields

```java
private static final String SWITCH_OVERLAY_OPERATION;
private static final LvcChangeViewerStateStore<SchematicVerifier, LvcChangeEntry, GroupKindKey, ChangeFilter> SAVED_STATE;
private final Path repositoryDirectory;
private SchematicPlacement placement;
private SchematicVerifier verifier;
private final Map<BlockPos, Boolean> groupExpanded;
private final Map<GroupKindKey, Boolean> kindExpanded;
private ChangeFilter filter;
private LvcTrackingOverlayRevision overlayRevision;
private boolean overlaySwitchInProgress;
private List<Group<Entry>> spatialGroups;
private final List<LvcChangeEntry> inventoryPreviewSelections;
```

| Field | Type | Description |
|-------|------|-------------|
| `SWITCH_OVERLAY_OPERATION` | `String` | Constant `"LVC Switch Change Overlay"`; the name passed to `LvcTaskRegistry.tryAcquireBackground`, so a concurrent Gitmatica operation blocks the switch. |
| `SAVED_STATE` | `LvcChangeViewerStateStore<SchematicVerifier, LvcChangeEntry, GroupKindKey, ChangeFilter>` | Static, process-wide store with weak verifier keys for selections, expansion, filter and inventory-preview selections; nothing calls `clear` on close, the weak keys drop state with the verifier. |
| `repositoryDirectory` | `Path` | Final repository root resolved in the constructor; used as the task-registry key and refresh-marker location. |
| `placement` | `SchematicPlacement` | Mutable current placement; replaced only by `finishOverlaySwitch`. |
| `verifier` | `SchematicVerifier` | Mutable current verifier; replaced together with `placement`. |
| `groupExpanded` | `Map<BlockPos, Boolean>` | Group anchor → expanded; seeded `true` in `refreshSpatialGroups`, mutated by `toggleExpanded`. |
| `kindExpanded` | `Map<GroupKindKey, Boolean>` | (anchor, kind) → expanded; seeded from mismatch counts, mutated by `toggleExpanded`. |
| `filter` | `ChangeFilter` | Active filter; defaults to `SAVED_STATE.filter(verifier, ALL)`. |
| `overlayRevision` | `LvcTrackingOverlayRevision` | Revision the current overlay was loaded from; read once in the constructor and updated on a successful switch. |
| `overlaySwitchInProgress` | `boolean` | Re-entrancy latch checked at the top of `switchOverlayRevision` and in `createButton`. |
| `spatialGroups` | `List<Group<Entry>>` | Current row model snapshot; initialized to `List.of()` and replaced by `refreshSpatialGroups`. |
| `inventoryPreviewSelections` | `List<LvcChangeEntry>` | Ordered preview-capable selections; last element wins in `lockedInventoryPreview`. |

---

## 5. Constructor

```java
public GuiLvcChangeViewer(SchematicPlacement placement)
```

Initialization order: `super(10, 60)` positions the list at x=10/y=60; `placement` and `verifier = placement.getSchematicVerifier()` are stored; `repositoryDirectory` is resolved from `placement.getSchematicFile()` through `LvcTrackingOverlayService.semanticTrackingRepositoryDirectory` and rejected with `Objects.requireNonNull(..., "Gitmatica tracking overlay repository")` when absent; `overlayRevision` is read with `LvcTrackingOverlayService.trackingOverlayRevision`. The filter and inventory-preview selections are then copied out of `SAVED_STATE`, the title is set, `gitmatica$setChangeInfoHud(true)` is applied to the verifier, and `restoreExpansionState()` copies saved expansion flags. The constructor builds no rows and touches no list widget — the first `initGui()` does that.

---

## 6. `getBrowserWidth()`

```java
protected int getBrowserWidth()
```

Returns the screen width minus a fixed 20-pixel margin, the width handed to `createListWidget`. The value is recomputed on every call, so it follows GUI rescaling; it is protected because it is a base-class hook.

---

## 7. `getBrowserHeight()`

```java
public int getBrowserHeight()
```

Returns the screen height minus 94 pixels. The subtraction reserves the two 20-pixel button rows at the top, the status labels and the 20-pixel navigation row plus margins at the bottom, so the list never overlaps the controls. It is public because the widget list also queries it.

---

## 8. `initGui()`

```java
public void initGui()
```

Re-initialization is the single rebuild path: it first calls `refreshSpatialGroups()` so the model matches the verifier, then `syncRenderThroughMismatchFilter()` so the world overlay honors the persisted filter. It calls `super.initGui()` to create the list widget and title, then `restoreSelections()` to re-apply saved rows against the new model. Buttons are laid out in two rows starting at (12, 20): the verifier actions (`START`, `STOP`, `RESET_VERIFIER`, `SET_LIST_TYPE`, `RESET_IGNORED`, `TOGGLE_INFO_HUD`) and, 22 pixels lower, the filters plus `TOGGLE_OVERLAY_REVISION`. Finally `addStatusLabels(navigationY - 6)` and `addNavigationButtons(navigationY)` are placed at `getScreenHeight() - 24`.

---

## 9. `addNavigationButtons()`

```java
private void addNavigationButtons(int y)
```

Builds two right-aligned buttons. The rightmost is Litematica's own change-menu button: its label key comes from `ButtonListenerChangeMenu.ButtonType.MAIN_MENU`, its width is the label width plus 20, and its listener is `new ButtonListenerChangeMenu(type, this.getParent())`, which lets Litematica perform the menu switch with this screen's parent as the target parent. Four pixels to its left is a `gitmatica.gui.title.lvc_project_manager` button whose listener calls `LvcSchematicPlacementRowActions.openProjectManager(this.placement)`; that helper re-resolves the repository and opens the project manager, so no state is mutated here.

---

## 10. `addStatusLabels()`

```java
private void addStatusLabels(int y)
```

While `verifier.isActive()` the method adds one label with `litematica.gui.label.schematic_verifier.status.verifying` and the verifier's unseen/total chunk counts, then returns. When `verifier.isFinished()` it computes `changeCounts()` once and adds the block summary `gitmatica.gui.label.lvc_change_viewer.status.blocks` (added, removed, changed blocks, changed states) at `y`, and a second line at `y + 14`: the static `...status.inventories` label plus the numeric `...status.inventories_changed` count, positioned after the first label and colored with `LvcChangeEntry.kindTextColor(Kind.INVENTORIES_CHANGED)`. If the verifier is neither active nor finished nothing is added, which is the state before a verification starts.

---

## 11. `createButton()`

```java
private int createButton(int x, int y, int width, ButtonListener.Type type)
```

The method computes the label and default enabled state per type: `START` uses the resume label when paused and the start label (disabled while active) otherwise; `STOP` is enabled only while active; `RESET_VERIFIER` is enabled when active, paused or finished; `SET_LIST_TYPE` embeds `placement.getSchematicVerifierType().getDisplayName()`; `RESET_IGNORED` is enabled only when `gitmatica$hasIgnoredMismatches()`; `TOGGLE_INFO_HUD` embeds a green/red `on`/`off` value derived from both `InfoHud.getInstance().isEnabled()` and the verifier's `getShouldRenderText(RenderPhase.POST)`. Each filter button is disabled when its filter is already active, and `TOGGLE_OVERLAY_REVISION` embeds the current/parent revision label. The latch `overlaySwitchInProgress` forces `enabled = false` for every button, `width == -1` is replaced by the label width plus 10, the `ButtonGeneric` is registered with a `ButtonListener`, and the effective width is returned so callers can advance `x`.

---

## 12. `getPlacement()`

```java
public SchematicPlacement getPlacement()
```

Returns the placement currently bound to the screen. The same instance is used by `updateTitle`, `createButton` (`SET_LIST_TYPE`) and `addNavigationButtons`, and it is swapped by `finishOverlaySwitch`, so callers must not cache it across an overlay switch.

---

## 13. `updateTitle()`

```java
private void updateTitle()
```

Sets the inherited `title` field to `gitmatica.gui.title.lvc_change_viewer` translated with `placement.getName()`. Called from the constructor and again after an overlay switch, because the placement instance (and therefore its name) can change.

---

## 14. `switchOverlayRevision()`

```java
private void switchOverlayRevision()
```

The method refuses to start when `overlaySwitchInProgress` is already set. It reads `Minecraft.getInstance().level`; a null level shows `gitmatica.error.lvc_project.no_world` and stops. It then calls `LvcTaskRegistry.tryAcquireBackground(SWITCH_OVERLAY_OPERATION, repositoryDirectory)`; an empty result shows `gitmatica.error.lvc_project.operation_running` with `LvcTaskRegistry.activeOperationName()` and stops. The target is `PARENT` when the current revision is `CURRENT` and vice versa; the latch is set before constructing `LvcSemanticOverlayTask(handle, repositoryDirectory, placement.getName(), clientLevel, this, true, targetRevision, LvcTaskCallbacks.of(...))`. The revision overload passes `forceRebuild = true` and the screen passes `startVerifier = true`, so the overlay is rebuilt even if a cache exists and verification starts once it loads; the task is scheduled with `LvcTaskScheduling.scheduleForWorld`. Any synchronous exception releases the handle via `LvcTaskRegistry.release` and hands the exception to `failOverlaySwitch`.

---

## 15. `finishOverlaySwitch()`

```java
private void finishOverlaySwitch(LvcTrackingOverlay overlay,
                                     LvcTrackingOverlayRevision targetRevision)
```

Success path of the overlay task, invoked on the client thread. It clears the saved inventory-preview selections for the old verifier, adopts `overlay.placement()` and `overlay.verifier()`, records `targetRevision`, clears the latch and the in-memory preview list, and resets `spatialGroups` to `List.of()` so nothing stale is rendered before the next rebuild. It then saves the current filter and expansion state under the new verifier, re-enables the change InfoHUD, updates the title, deletes the refresh marker and calls `reinitializeIfOpen()`, which rebuilds the rows and re-pushes the render filter.

---

## 16. `failOverlaySwitch()`

```java
private void failOverlaySwitch(Exception exception)
```

Error path used both by the task's failure callback and by the synchronous catch in `switchOverlayRevision`. It clears the latch and routes the error through `LvcGuiMessages.showTaskError(Operation.LOAD_OVERLAY, "gitmatica.error.lvc_project.tracking_failed", exception)`, which maps known exception types to friendly translation keys. It then calls `reinitializeIfOpen()` so buttons re-enable. When the task itself failed, `LvcTaskBase` has already released the operation handle; in the synchronous case the caller released it first, so the method never touches the registry.

---

## 17. `abortOverlaySwitch()`

```java
private void abortOverlaySwitch()
```

Abort path delivered when the task is stopped without succeeding or failing (world unload, scheduler cancellation). It clears the latch, logs `change viewer overlay switch aborted repo='{}'` at debug level and calls `reinitializeIfOpen()`. Stale callbacks after a world reload are filtered earlier by the task epoch check in `LvcTaskBase`, so this method normally runs only for an abort in the current world.

---

## 18. `clearRefreshMarkerAfterOverlaySwitch()`

```java
private void clearRefreshMarkerAfterOverlaySwitch()
```

Calls `LvcRefreshMarker.delete(repositoryDirectory)`, which removes `lvc-refresh-needed.json` (and its temp sibling) from the repository's git-local directory. A failure is not fatal for the newly loaded overlay, so any exception is caught, logged through `LvcDiagnostics.warn` with the repository path and message, and suppressed.

---

## 19. `reinitializeIfOpen()`

```java
private void reinitializeIfOpen()
```

Compares `GuiUtils.getCurrentScreen()` with `this` and calls `initGui()` only on equality. Task callbacks can arrive after the player pressed Escape or switched screens; rebuilding then would allocate widgets for a closed screen and re-run selection restoration against a discarded list widget.

---

## 20. `isGroupExpanded()`

```java
public boolean isGroupExpanded(BlockPos groupAnchor)
```

Reads `groupExpanded.getOrDefault(groupAnchor, true)`; the `true` default means groups open by default and only explicit collapses are stored. `WidgetListLvcChangeViewerEntries` queries it while building visible rows and `WidgetLvcChangeViewerEntry` queries it to draw the arrow state.

---

## 21. `isKindExpanded()`

```java
public boolean isKindExpanded(BlockPos groupAnchor, Kind kind)
```

Reads `kindExpanded.getOrDefault(new GroupKindKey(groupAnchor, kind), false)`; the `false` default collapses kinds unless `refreshSpatialGroups` seeded them open because they contain mismatches. `GroupKindKey` record equality provides the map lookup semantics.

---

## 22. `isKindVisible()`

```java
public boolean isKindVisible(Kind kind)
```

Delegates to `filter.includes(kind)`. It is the single visibility predicate used by `isGroupVisible`, `entriesSelectedBy`, `syncRenderThroughMismatchFilter` and the row widget, so changing the filter automatically changes both the list and the world overlay.

---

## 23. `isGroupVisible()`

```java
public boolean isGroupVisible(Group<Entry> group)
```

Loops over `Kind.values()` and returns `true` as soon as a visible kind has a non-empty `group.entries(kind)` list. This keeps groups that only contain filtered-out kinds out of the list instead of rendering empty headers.

---

## 24. `setFilter()`

```java
private void setFilter(ChangeFilter filter)
```

Stores the new filter, writes it to `SAVED_STATE.saveFilter(verifier, filter)`, then calls `syncSelectedMismatchPositions()` and `syncRenderThroughMismatchFilter()` so the in-world highlight and render-through set are recomputed for the new visibility. The list widget is not touched here; the button listener's trailing `initGui()` recreates it, and selection state is re-applied from the store.

---

## 25. `spatialGroups()`

```java
public List<Group<Entry>> spatialGroups()
```

Returns the current model snapshot. The list is immutable (`LvcVerifierDiffGroups.build` returns `List.copyOf`), so the widget can hold it for a draw pass while a later rebuild swaps the field. The widget uses it for row generation and the viewer uses it for lookups in `groupFor`.

---

## 26. `refreshSpatialGroups()`

```java
private void refreshSpatialGroups()
```

Rebuilds the model with `LvcVerifierDiffGroups.build(verifier)` and then seeds defaults with `putIfAbsent`: each group anchor maps to `true`, each `(anchor, kind)` maps to `LvcChangeEntry.mismatchCount(group, kind) > 0`. Because it uses `putIfAbsent`, explicit user collapses survive rebuilds. Finally it calls `WidgetLvcChangeViewerEntry.setMaxNameLengths(allChangeEntries())` so the static column widths of the row widget fit the widest state names in this verifier.

---

## 27. `allChangeEntries()`

```java
private List<BlockMismatch> allChangeEntries()
```

Iterates every group, streams `group.allEntries()`, maps `Entry::mismatch` and collects the results. The returned list is a fresh mutable `ArrayList` with one element per aggregated diff entry; it is used only for column-width measurement and the row-count debug log, never for rendering.

---

## 28. `changeCounts()`

```java
private ChangeCounts changeCounts()
```

Builds the record directly from five `count(kind)` calls in the order `BLOCKS_ADDED`, `BLOCKS_REMOVED`, `BLOCKSTATE_CHANGED`, `BLOCKS_CHANGED`, `INVENTORIES_CHANGED`, matching the record component order. `addStatusLabels` then reorders the values for its translation call (added, removed, changed blocks, changed states), so the two orders must be kept in sync when either is edited.

---

## 29. `count()`

```java
private int count(Kind kind)
```

Accumulates `LvcChangeEntry.mismatchCount(group, kind)` over `spatialGroups`. `mismatchCount` sums `BlockMismatch.count()` per entry, so the result is a block count rather than an entry count — aggregated entries can represent several positions.

---

## 30. `onTaskCompleted()`

```java
public void onTaskCompleted()
```

`ICompletionListener` callback used for the verifier itself (the screen is passed as completion listener to `LvcVerifierStartWorkflow` and to the overlay task). It acts only when `GuiUtils.getCurrentScreen() == this`: it calls `initGui()` and logs `change viewer verifier completed placement={} spatialGroups={} rows={}` with the current group and total row counts. The callback runs on the client thread through `LvcTaskBase.deliverCallback`.

---

## 31. `lockedInventoryPreview()`

```java
@Nullable
public VerifierInventoryPreview lockedInventoryPreview()
```

Iterates `inventoryPreviewSelections` backwards and returns the first `inventoryPreview()` that is non-null, i.e. the most recently selected inventory row that still exists. The list widget prefers this preview over the hovered one, which lets the player compare "before/after" inventories while moving the mouse. Returns `null` when the list is empty or no entry yields a preview.

---

## 32. `verifier()`

```java
public SchematicVerifier verifier()
```

Returns the current verifier for the row widget, which reads sort criteria and mismatch data from it. The reference changes after an overlay switch; callers must not hold it beyond a single rebuild.

---

## 33. `hideMismatch()`

```java
public void hideMismatch(BlockMismatch mismatch)
```

Calls `GitmaticaVerifiers.extension(verifier).gitmatica$hideMismatch(mismatch)` and then `initGui()`. The rebuild is required because hiding changes the verifier's mismatch maps, so the group list and all counts must be recomputed; the selection restoration then drops any saved row that no longer exists.

---

## 34. `onSelectionChange()`

```java
public void onSelectionChange(@Nullable LvcChangeEntry entry)
```

The list widget calls this on every selection change. A null entry (selection cleared) returns immediately; `HEADER` and `EMPTY` rows also do nothing, so only `GROUP`, `KIND` and `DATA` rows mutate state. For those the method normalizes the hierarchy, updates the inventory-preview selection, saves the selection set and pushes the selected positions to the verifier. Finally, if `Configs.InfoOverlays.VERIFIER_OVERLAY_ENABLED` is off, it emits the Litematica warning `litematica.message.warn.schematic_verifier.overlay_disabled` with the config name, hotkey name and hotkey display string, because the selection highlight would otherwise be invisible.

---

## 35. `updateInventoryPreviewSelection()`

```java
private void updateInventoryPreviewSelection(LvcChangeEntry selectedEntry)
```

If the entry exposes a preview, it is removed from the list and appended again only when `getListWidget().getSelectedEntries()` still contains it; re-appending moves it to the tail, which makes it the locked preview. The method then calls `pruneInventoryPreviewSelections()` to drop entries that were deselected, hidden or removed and to persist the result.

---

## 36. `pruneInventoryPreviewSelections()`

```java
private void pruneInventoryPreviewSelections()
```

Removes every element that is no longer in the widget selection, fails `selectionStillExists`, or no longer returns an `inventoryPreview()`. The surviving list is written back to `SAVED_STATE` under the current verifier, so closing and reopening the screen restores the same locked preview target.

---

## 37. `normalizeSelectionHierarchy()`

```java
private void normalizeSelectionHierarchy(LvcChangeEntry selectedEntry)
```

Implements the top-down selection rule with a switch on `selectedEntry.type()`. `GROUP` delegates to `updateGroupDescendantSelections`. `KIND` first removes a selected group ancestor, then calls `updateKindDescendantSelections`. `DATA` removes both ancestors and does not propagate. The default arm ignores all other types. The descendant state is derived from whether the clicked row is currently in the selection set, so the same method handles select and deselect.

---

## 38. `updateGroupDescendantSelections()`

```java
private void updateGroupDescendantSelections(LvcChangeEntry groupEntry,
                                                  Set<LvcChangeEntry> selections, boolean selected)
```

Resolves the group with `groupFor(groupEntry.groupAnchor())` and returns when it is gone. For each `Kind` with entries it constructs the kind row (`LvcChangeEntry.kind(group, groupEntry.groupNumber(), kind)`) and every data row (`LvcChangeEntry.data(...)`) and applies `updateSelection` with the group's state. Empty kinds are skipped so no phantom rows enter the selection set.

---

## 39. `updateKindDescendantSelections()`

```java
private void updateKindDescendantSelections(LvcChangeEntry kindEntry,
                                                 Set<LvcChangeEntry> selections, boolean selected)
```

Resolves the group and requires a non-null `kindEntry.kind()`; otherwise it returns. It then walks `group.entries(kind)` and applies the kind's selected state to each corresponding data row. Unlike the group variant it never touches kind rows, so the clicked kind keeps its own state.

---

## 40. `removeSelectedGroupAncestor()`

```java
private void removeSelectedGroupAncestor(LvcChangeEntry entry, Set<LvcChangeEntry> selections)
```

Removes all `GROUP` entries whose `groupAnchor` equals the entry's anchor. Selection identity is the anchor, not the `groupNumber`, so this also clears a stale group row left over from a previous model build.

---

## 41. `removeSelectedKindAncestor()`

```java
private void removeSelectedKindAncestor(LvcChangeEntry entry, Set<LvcChangeEntry> selections)
```

Removes all `KIND` entries with the same `groupAnchor` and the same `kind` as the data row being selected. The check is ordered anchor-then-kind and uses `==` for the enum kind and `Objects.equals` for the position.

---

## 42. `updateSelection()`

```java
private void updateSelection(Set<LvcChangeEntry> selections, LvcChangeEntry entry, boolean selected)
```

Adds `entry` to the live selection set when `selected`, removes it otherwise. `LvcChangeEntry` is a record with value equality, so a row rebuilt from the same group number/kind/entry compares equal to its saved counterpart.

---

## 43. `saveSelections()`

```java
private void saveSelections()
```

Passes `getListWidget().getSelectedEntries()` to `SAVED_STATE.saveSelections(verifier, ...)`, which stores an immutable `Set.copyOf` copy. Saving is keyed by the verifier instance, so a revision switch starts with an empty saved selection for the new verifier.

---

## 44. `restoreSelections()`

```java
private void restoreSelections()
```

Reads the saved set for the verifier and returns if there is none. It filters the set through `selectionStillExists`, clears the widget's live selection set and adds the survivors back in one step, then prunes inventory previews, saves the pruned selection again (so stale rows do not accumulate) and calls `syncSelectedMismatchPositions()`.

---

## 45. `selectionStillExists()`

```java
private boolean selectionStillExists(LvcChangeEntry selection)
```

Looks up the owning group by anchor first; a missing group invalidates every row type. It then switches on the row type: `GROUP` is valid, `KIND` requires a non-null kind with a non-empty entry list, `DATA` requires non-null kind and data with the data contained in that kind's list, and the default (`HEADER`, `EMPTY`) is always invalid. `List.contains` uses `Entry` record equality, so a saved data row matches only when its `BlockMismatch` and position list compare equal to a current entry.

---

## 46. `toggleExpanded()`

```java
public void toggleExpanded(LvcChangeEntry entry)
```

For a `GROUP` row with a non-null anchor it flips `groupExpanded`, saves and calls `getListWidget().refreshEntries()`. For a `KIND` row with non-null anchor and kind it flips the `GroupKindKey` entry the same way. Other row types (data, header, empty) have no expansion state and are ignored. `refreshEntries` rebuilds the visible row widgets without re-running the screen's `initGui`.

---

## 47. `restoreExpansionState()`

```java
private void restoreExpansionState()
```

Requests `SAVED_STATE.expansion(verifier)` and returns if nothing is stored. It copies group flags only for keys that are `BlockPos` (the store is typed with `Map<?, Boolean>` there, so the instanceof check is the type gate) and then bulk-copies the kind map with `putAll`. Values absent from the saved expansion keep the defaults seeded by `refreshSpatialGroups`.

---

## 48. `saveExpansionState()`

```java
private void saveExpansionState()
```

Passes both live maps to `SAVED_STATE.saveExpansion(verifier, groupExpanded, kindExpanded)`; the store copies them so later toggles do not mutate the saved snapshot. Called from `toggleExpanded` and once from `finishOverlaySwitch`, where the maps are saved under the newly loaded verifier so the expansion carries over.

---

## 49. `syncSelectedMismatchPositions()`

```java
private void syncSelectedMismatchPositions()
```

Builds a `LinkedHashMap<SelectedPosition, MismatchRenderPos>` over every selected row. For each row, `entriesSelectedBy` resolves the covered diff entries; each entry contributes one render position per position in `entry.positions()`, keyed by `(position, entry.mismatch().mismatchType())`, with `putIfAbsent` keeping the first insertion order. The map values are then handed to `gitmatica$setMismatchPositionsSelected`, which replaces the verifier's highlight set. Running it with an empty selection clears the highlight.

---

## 50. `syncRenderThroughMismatchFilter()`

```java
private void syncRenderThroughMismatchFilter()
```

For `ChangeFilter.ALL` it calls `gitmatica$clearRenderThroughMismatchFilter()` and returns, restoring full rendering. Otherwise it walks every group and `group.allEntries(this::isKindVisible)`, de-duplicates `(position, mismatchType)` into a `LinkedHashMap`, and passes the values to `gitmatica$setRenderThroughMismatchFilter`. The filter is applied to the whole verifier overlay, so the world shows exactly the kinds admitted by the active filter.

---

## 51. `entriesSelectedBy()`

```java
private List<Entry> entriesSelectedBy(LvcChangeEntry selected)
```

Fast path: a `DATA` row with a non-null entry, non-null kind and a visible kind returns `List.of(selected.data())`. Otherwise it resolves the group; a missing group yields an empty list. A `KIND` row with a visible kind returns `group.entries(kind)`, and a `GROUP` row returns `group.allEntries(this::isKindVisible)`; everything else returns an empty list. The visibility checks are what keep filtered-out rows from contributing highlight positions.

---

## 52. `groupFor()`

```java
@Nullable
private Group<Entry> groupFor(@Nullable BlockPos anchor)
```

Streams `spatialGroups`, compares anchors with `Objects.equals` (so a null anchor never matches a real group) and returns the first match or `null`. Linear scan is acceptable because group counts are small and the method is only called during selection handling and rebuilds.

---

## 53. `getSelectionListener()`

```java
protected ISelectionListener<LvcChangeEntry> getSelectionListener()
```

Returns `this`. `GuiListBase` registers the returned listener with the list widget it creates, which is how `onSelectionChange` receives updates.

---

## 54. `createListWidget()`

```java
protected WidgetListLvcChangeViewerEntries createListWidget(int listX, int listY)
```

Constructs `WidgetListLvcChangeViewerEntries` with the given position, `getBrowserWidth()`, `getBrowserHeight()`, this screen as the `LvcChangeViewerView` model and this screen as the `ISelectionListener`. The widget configures multi-selection and uses the view for visibility, expansion, the locked inventory preview and mismatch hiding.

---

## 55. `GroupKindKey`

```java
private record GroupKindKey(BlockPos groupAnchor, Kind kind)
```

Value key for `kindExpanded`. Record equality compares the `BlockPos` by value and the enum by identity, which is exactly the identity of a kind row within a group. The anchor is not defensively copied, but group anchors come from `LvcSpatialDiffGroups.Group`, whose compact constructor already stores an immutable position.

---

## 56. `SelectedPosition`

```java
private record SelectedPosition(BlockPos position, MismatchType type)
```

De-duplication key used while collecting selection render positions. Its compact constructor assigns `position = position.immutable()`; this guards the key's `hashCode` for the lifetime of the map even though `LvcVerifierDiffGroups.Entry` already stores immutable copies. No null checks are performed; callers pass positions obtained from `Entry.positions()`.

---

## 57. `ChangeCounts`

```java
private record ChangeCounts(int added, int removed, int changedStates, int changedBlocks, int changedInventories)
```

Carrier between `changeCounts()` and `addStatusLabels()`. Component order is fixed by declaration and is deliberately not the argument order of the status translation (which wants added, removed, changed blocks, changed states); the caller reorders explicitly, so neither order may be changed independently.

---

## 58. `ChangeFilter`

```java
private enum ChangeFilter
```

Row filter persisted in `SAVED_STATE`. `ALL` admits every kind, `ADDED` only `Kind.BLOCKS_ADDED`, `CHANGED` `Kind.BLOCKS_CHANGED` and `Kind.BLOCKSTATE_CHANGED`, `REMOVED` only `Kind.BLOCKS_REMOVED`, and `INVENTORY` only `Kind.INVENTORIES_CHANGED`. One constant is active at a time; `setFilter` stores it and re-syncs rendering.

---

## 59. `includes()`

```java
private boolean includes(Kind kind)
```

Exhaustive switch over the enum returning true only for the kinds mapped to the current constant. It is the definition of visibility for both the list (`isKindVisible`) and the world overlay (`syncRenderThroughMismatchFilter`), so adding a new `Kind` forces a compile-time update here.

---

## 60. `ButtonListener`

```java
private record ButtonListener(Type type, GuiLvcChangeViewer parent) implements IButtonActionListener
```

Per-button listener record created by `createButton` and registered with `addButton`. It carries the button identity and the owning screen, which lets the record dispatch without a second constructor argument per call site. The canonical constructor is implicit and performs no validation.

---

## 61. `actionPerformedWithButton()`

```java
public void actionPerformedWithButton(ButtonBase button, int mouseButton)
```

Dispatches on `type`. `START` either calls `verifier.resume()` or `LvcVerifierStartWorkflow.startIfGitmatica(placement, parent, parent::initGui)`; when that workflow returns `true` it took over the start (it scheduled a task or already reported an error) and the method returns before the trailing rebuild. `STOP` calls `stopVerification`, `RESET_VERIFIER` calls `reset`, `SET_LIST_TYPE` resets and cycles the placement's `BlockInfoListType` with `type.cycle(mouseButton == 0)`, `RESET_IGNORED` calls `gitmatica$resetHiddenMismatches`, and `TOGGLE_INFO_HUD` toggles the verifier's HUD and adds/removes it from `InfoHud.getInstance()` based on `getShouldRenderText(RenderPhase.POST)`. The five filter cases call `parent.setFilter(...)`, `TOGGLE_OVERLAY_REVISION` calls `parent.switchOverlayRevision()`, and the method finishes with `parent.initGui()` to refresh labels, enabled states and rows.

---

## 62. `ButtonListener.Type`

```java
enum Type
```

Enum of the twelve button identities. It is declared inside the `ButtonListener` record (package-private, not private) and only used as a constant selector: `createButton` switches on it to build labels/enabled states, and `actionPerformedWithButton` switches on it a second time to run the action. The two switches are parallel, so adding a constant requires updating both.
