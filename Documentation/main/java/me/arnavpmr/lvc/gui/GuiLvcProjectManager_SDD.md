# GuiLvcProjectManager — Software Detailed Design

> **API Documentation:** [GuiLvcProjectManager.md](./GuiLvcProjectManager.md)  
> **Source File:** [GuiLvcProjectManager.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcProjectManager.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `handleHotkeyAction()`](#6-handlehotkeyaction)
- [7. `handleHotkeyUndoLastSave()`](#7-handlehotkeyundolastsave)
- [8. `initGui()`](#8-initgui)
- [9. `createListWidget()`](#9-createlistwidget)
- [10. `getBrowserWidth()`](#10-getbrowserwidth)
- [11. `getBrowserHeight()`](#11-getbrowserheight)
- [12. `getSelectionListener()`](#12-getselectionlistener)
- [13. `onSelectionChange()`](#13-onselectionchange)
- [14. `onMouseClicked()`](#14-onmouseclicked)
- [15. `drawButtons()`](#15-drawbuttons)
- [16. `drawTextFields()`](#16-drawtextfields)
- [17. `createButton()`](#17-createbutton)
- [18. `openBranchActionMenuFromDropdown()`](#18-openbranchactionmenufromdropdown)
- [19. `closeBranchActionMenu()`](#19-closebranchactionmenu)
- [20. `closeBranchDropdown()`](#20-closebranchdropdown)
- [21. `blurBranchOverlayInputs()`](#21-blurbranchoverlayinputs)
- [22. `isMouseOverBranchDropdownButton()`](#22-ismouseoverbranchdropdownbutton)
- [23. `createRightButton()`](#23-createrightbutton)
- [24. `createButtonWidget()`](#24-createbuttonwidget)
- [25. `calculateButtonRows()`](#25-calculatebuttonrows)
- [26. `createWrappedButtonRow()`](#26-createwrappedbuttonrow)
- [27. `getButtonWidth()`](#27-getbuttonwidth)
- [28. `createBranchControls()`](#28-createbranchcontrols)
- [29. `isDulledAction()`](#29-isdulledaction)
- [30. `isRightAlignedAction()`](#30-isrightalignedaction)
- [31. `getRightAlignedActionX()`](#31-getrightalignedactionx)
- [32. `createSidebarButtons()`](#32-createsidebarbuttons)
- [33. `getBottomButtonY()`](#33-getbottombuttony)
- [34. `getContentBottomY()`](#34-getcontentbottomy)
- [35. `getContentTopY()`](#35-getcontenttopy)
- [36. `getButtonRowsHeight()`](#36-getbuttonrowsheight)
- [37. `getHistoryPanelX()`](#37-gethistorypanelx)
- [38. `getHistoryPanelVisibleLeftX()`](#38-gethistorypanelvisibleleftx)
- [39. `getHistoryPanelWidth()`](#39-gethistorypanelwidth)
- [40. `getSidebarWidth()`](#40-getsidebarwidth)
- [41. `getSidebarX()`](#41-getsidebarx)
- [42. `getSidebarActionsY()`](#42-getsidebaractionsy)
- [43. `getInfoPanelHeight()`](#43-getinfopanelheight)
- [44. `refreshRepositoryState()`](#44-refreshrepositorystate)
- [45. `setBranchNames()`](#45-setbranchnames)
- [46. `addFallbackBranchName()`](#46-addfallbackbranchname)
- [47. `currentBranchDropdownName()`](#47-currentbranchdropdownname)
- [48. `currentCheckedBranchName()`](#48-currentcheckedbranchname)
- [49. `syncBranchDropdownSelection()`](#49-syncbranchdropdownselection)
- [50. `updateTitle()`](#50-updatetitle)
- [51. `ellipsizeTitleProjectName()`](#51-ellipsizetitleprojectname)
- [52. `projectTitle()`](#52-projecttitle)
- [53. `refreshHistory()`](#53-refreshhistory)
- [54. `focusHistoryCommitAfterNextRefresh()`](#54-focushistorycommitafternextrefresh)
- [55. `hasHistory()`](#55-hashistory)
- [56. `onTaskCompleted()`](#56-ontaskcompleted)
- [57. `onTaskAborted()`](#57-ontaskaborted)
- [58. `canUndoCommit()`](#58-canundocommit)


## Usage

`GuiLvcProjectManager` is the project screen, opened with `GuiBase.openGui(new GuiLvcProjectManager(repositoryDirectory, name))` by the project browser, the project editor, the create-project action, the schematic-placement row actions and the project hotkey. It lives only while the screen is open: every `initGui` rebuilds its widgets, and the fields carry the screen's derived state between renders. All work runs on the Minecraft client thread; `initGui` and `refreshHistory` perform synchronous JGit reads (`LvcGitBranchOps`, `LvcGitRemoteOps`, `LvcGitHistoryOps`), while heavier world work is scheduled by the controller and reports back through `ICompletionListener`, which the overlay tasks guard with `LvcTaskEpoch` so callbacks from a previous world are dropped.

---

## 1. Overview

The screen is the view layer of the project manager/controller pair. `GuiLvcProjectManager` owns geometry, widgets and view state: the commit history list, the two wrapped action rows, the branch push/pull/dropdown controls, the commit metadata panel, the three sidebar buttons and the branch action menu overlay. It never talks to Git directly for actions - button, dropdown and hotkey callbacks are routed to the single `GuiLvcProjectController`, which performs prompts, workflows and task scheduling and writes results back into the manager's package-private fields (`detachedHead`, `checkoutBranchName`, `headPointerName`, `remoteUrl`, `branchNames`, `history`, `selectedCommit`, `trackingOverlay`, `trackingStatus`, `initialOverlayAttempted`).

The persistent invariants are: `history` and `branchNames` are never null and `branchNames` always contains at least `LvcGitBranchOps.DEFAULT_BRANCH`; `selectedCommit` is either null or a commit taken from `List<LvcCommitInfo> history`; all layout is recomputed on demand from the current screen size, with only the two row counts cached (`topActionRows`, `bottomActionRows`); and overlays (`branchActionMenu`, the branch dropdown popup) are painted after the regular widgets so clicks and rendering stay consistent. Error paths surface as in-screen `MessageType.ERROR` messages instead of exceptions, so a corrupt repository degrades the screen rather than crashing it.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcProjectManager.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.overlay.LvcTrackingOverlay;
import me.arnavpmr.lvc.git.LvcGitRemoteOps;
import me.arnavpmr.lvc.git.LvcGitHistoryOps;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import me.arnavpmr.lvc.git.LvcCommitInfo;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import javax.annotation.Nullable;
import net.minecraft.client.Minecraft;
import net.minecraft.client.input.MouseButtonEvent;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcBranchActionMenu;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcBranchControls;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcCommitHistoryEntry;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcCommitHistoryList;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcCommitMetadataPanel;
import me.arnavpmr.lvc.LvcReference;
import fi.dy.masa.malilib.gui.GuiListBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.interfaces.IGuiIcon;
import fi.dy.masa.malilib.gui.interfaces.ISelectionListener;
import fi.dy.masa.malilib.interfaces.ICompletionListener;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.StringUtils;
```

- Gitmatica Git layer (`LvcGitBranchOps`, `LvcGitRemoteOps`, `LvcGitHistoryOps`, `LvcCommitInfo`)  -  repository reads for branch state, remote URL and commit history.
- Gitmatica overlay/model (`LvcTrackingOverlay`)  -  the tracking overlay whose verifier supplies the dirty/clean count.
- Gitmatica infrastructure (`LvcDiagnostics`, `LvcReference`)  -  debug logging for a clipped title and the mod version embedded in the title.
- Gitmatica widgets (`WidgetLvcBranchActionMenu`, `WidgetLvcBranchControls`, `WidgetLvcCommitHistoryEntry`, `WidgetLvcCommitHistoryList`, `WidgetLvcCommitMetadataPanel`)  -  the list element types and the three composite widgets the screen hosts.
- Java (`Path`, `ArrayList`, `List`)  -  repository path, mutable branch-name normalization, immutable published lists.
- `javax.annotation.Nullable`  -  marks optional screen state (selection, overlay, remote URL, widget references).
- Minecraft (`MouseButtonEvent`)  -  click coordinates/button for modal routing. `net.minecraft.client.Minecraft` is imported but not referenced in this file.
- malilib (`GuiListBase`, `MessageType`, `ButtonGeneric`, `IGuiIcon`, `ISelectionListener`, `ICompletionListener`, `GuiContext`, `StringUtils`)  -  screen base class, button widgets, listener interfaces, render context and translated strings. `IGuiIcon` appears only through the `icon()` result stored in `ButtonGeneric`.

---

## 3. Class Declaration

```java
public class GuiLvcProjectManager
        extends GuiListBase<LvcCommitInfo, WidgetLvcCommitHistoryEntry, WidgetLvcCommitHistoryList>
        implements ICompletionListener, ISelectionListener<LvcCommitInfo>
{
```

`GuiListBase` supplies the scrollable-list skeleton (browser width/height/selection hooks, list widget creation, scrollbar) and fixes the element type as `LvcCommitInfo` with `WidgetLvcCommitHistoryEntry` rows rendered by `WidgetLvcCommitHistoryList`. `ICompletionListener` makes the screen usable as the completion callback of the semantic overlay task so it can refresh `trackingStatus`. `ISelectionListener<LvcCommitInfo>` is the screen's own row-selection hook, returned from `getSelectionListener`. The class is not final; no subclass exists in the source tree.

---

## 4. Instance Fields

```java
private static final GuiLvcProjectButtonType[] TOP_ACTIONS;
private static final GuiLvcProjectButtonType[] BOTTOM_ACTIONS;
private static final int PANEL_MARGIN;
private static final int TOP_BUTTON_Y;
private static final int BUTTON_ROW_GAP;
private static final int CONTENT_BUTTON_GAP;
private static final int SIDEBAR_METADATA_BUTTON_GAP;
private static final int SIDEBAR_BUTTON_HEIGHT;
private static final int SIDEBAR_BUTTON_STEP;
private static final int BRANCH_DROPDOWN_LEFT_GAP;
private static final int BRANCH_DROPDOWN_WIDTH;
private static final int BRANCH_DROPDOWN_VISIBLE_ROWS;
final Path repositoryDirectory;
final String projectName;
List<LvcCommitInfo> history;
@Nullable LvcCommitInfo selectedCommit;
@Nullable LvcTrackingOverlay trackingOverlay;
@Nullable String remoteUrl;
List<String> branchNames;
@Nullable private WidgetLvcBranchActionMenu branchActionMenu;
@Nullable private WidgetLvcBranchControls branchControls;
@Nullable private WidgetLvcCommitMetadataPanel commitMetadataPanel;
String trackingStatus;
boolean detachedHead;
boolean initialOverlayAttempted;
String checkoutBranchName;
String headPointerName;
private int topActionRows;
private int bottomActionRows;
private final GuiLvcProjectController controller;
```

| Field | Type | Description |
|-------|------|-------------|
| `TOP_ACTIONS` | `GuiLvcProjectButtonType[]` | Fixed upper-row button order (`SAVE_VERSION`, `DISCARD_CHANGES`, `VIEW_CHANGES`, `CLEAR_AREA`); branch controls are appended after it. |
| `BOTTOM_ACTIONS` | `GuiLvcProjectButtonType[]` | Fixed lower-row button order (`CHECKOUT_VERSION`, `VIEW_DIFFS`, `REVERT_CHANGES`, `EXPORT`, `LITEMATICA_MENU`). |
| `PANEL_MARGIN` | `int` | 10 px outer margin used by panels, action area and title budget. |
| `TOP_BUTTON_Y` | `int` | 28; y of the top action row and the base list anchor. |
| `BUTTON_ROW_GAP` | `int` | 4 px gap between buttons/rows; also the branch-controls internal gap. |
| `CONTENT_BUTTON_GAP` | `int` | 8 px vertical gap between the top toolbar and the content area. |
| `SIDEBAR_METADATA_BUTTON_GAP` | `int` | 8 px gap between metadata panel and sidebar buttons. |
| `SIDEBAR_BUTTON_HEIGHT` | `int` | 20 px height of every action/sidebar/branch button. |
| `SIDEBAR_BUTTON_STEP` | `int` | 24 px vertical step between stacked sidebar buttons. |
| `BRANCH_DROPDOWN_LEFT_GAP` | `int` | 8 px clearance used when deciding whether a right-aligned element needs a new row. |
| `BRANCH_DROPDOWN_WIDTH` | `int` | 92 px width of the branch dropdown. |
| `BRANCH_DROPDOWN_VISIBLE_ROWS` | `int` | 8 visible branch rows in the dropdown before it scrolls. |
| `repositoryDirectory` | `Path` | Repository path; package-private and final so the controller can read it. Never validated here. |
| `projectName` | `String` | Display name; package-private and final; sent to overlay tasks and the title. |
| `history` | `List<LvcCommitInfo>` | Newest-first commit list; replaced by `refreshHistory`, set to `List.of()` on failure, never null. |
| `selectedCommit` | `LvcCommitInfo` | Selected row or null; written by `onSelectionChange`, cleared on refresh failure, read by the metadata panel and controller. |
| `trackingOverlay` | `LvcTrackingOverlay` | Loaded overlay or null; assigned by controller tasks and consumed by `onTaskCompleted`. |
| `remoteUrl` | `String` | Origin URL or null; refreshed with branch state and stored for screen state (the remote dialog re-reads the URL from Git). |
| `branchNames` | `List<String>` | Immutable normalized branch list; at least `LvcGitBranchOps.DEFAULT_BRANCH`; replaced only by `setBranchNames`. |
| `branchActionMenu` | `WidgetLvcBranchActionMenu` | Open branch action menu or null; set by `openBranchActionMenuFromDropdown`, cleared by `closeBranchActionMenu`. |
| `branchControls` | `WidgetLvcBranchControls` | Push/pull/dropdown composite; null until the first `initGui`, rebuilt on every `initGui`. |
| `commitMetadataPanel` | `WidgetLvcCommitMetadataPanel` | Sidebar metadata panel; added as a widget during `initGui` and replaced on re-entry. |
| `trackingStatus` | `String` | Translated tracking-status text; written here by the two completion callbacks and by the controller, with no reader in the current source. |
| `detachedHead` | `boolean` | HEAD-detached flag; reset to false and re-read by the repository refresh. |
| `initialOverlayAttempted` | `boolean` | One-shot guard owned by the controller (`loadInitialTrackingOverlay`); this class never writes it. |
| `checkoutBranchName` | `String` | Preferred checkout branch from Git; used for branch-aware button labels. |
| `headPointerName` | `String` | HEAD branch name, abbreviated commit id when detached, or `"unknown"` when HEAD is missing. |
| `topActionRows` | `int` | Measured row count for `TOP_ACTIONS` including branch controls; computed in `initGui`. |
| `bottomActionRows` | `int` | Measured row count for `BOTTOM_ACTIONS`; computed in `initGui`. |
| `controller` | `GuiLvcProjectController` | Final action delegate initialized with `this`; owns listeners, dialogs, Git writes and task scheduling. |

---

## 5. Constructor

```java
public GuiLvcProjectManager(Path repositoryDirectory, String projectName)
```

The constructor first forwards `(PANEL_MARGIN, TOP_BUTTON_Y)` to `GuiListBase`, which only records the list origin; the real position is set by `initGui` via `setListPosition`. It then stores the two arguments and calls `updateTitle()`, so the window has a title before the first frame. Note that the `controller` field initializer runs before the constructor body: the controller is created with `this` while `repositoryDirectory` is still null, which is safe because `GuiLvcProjectController` only stores the back-reference and performs no work in its constructor. No Git access and no widget creation happen here.

---

## 6. `handleHotkeyAction()`

```java
void handleHotkeyAction(GuiLvcProjectButtonType action)
```

Hotkey entry point. It calls `controller.prepareHotkeyAction()`, which refreshes repository state and, once per screen, may open the interrupted-operation recovery dialog (returning false when it does). Only when preparation succeeds does the method call `controller.focusTrackingOverlay()` and `controller.handleButton(action)`; otherwise the action is silently dropped, matching the behaviour of a disabled hotkey. This keeps hotkeys behind the same recovery gate as the buttons.

---

## 7. `handleHotkeyUndoLastSave()`

```java
void handleHotkeyUndoLastSave()
```

Uses the same `controller.prepareHotkeyAction()` gate as `handleHotkeyAction`. On success it focuses the tracking overlay and calls the no-arg `controller.promptDeleteLatestVersion()`, which resolves the newest history entry itself, so no selection is required. On failure (recovery dialog opened) nothing else happens.

---

## 8. `initGui()`

```java
public void initGui()
```

Rebuilds the entire screen in a fixed order. First `controller.refreshRepositoryState()` repopulates detached-HEAD state, branches, remote URL and title; then `createBranchControls()` builds the push/pull/dropdown composite and the two `calculateButtonRows` calls size the toolbars with the current screen width. The list position is moved to (`getHistoryPanelX()`, `getContentTopY()`) before `super.initGui()`, which clears the old widgets/buttons and calls `createListWidget`. After that the method calls `refreshHistory()`, clears `branchActionMenu`, adds the metadata panel with a supplier for `selectedCommit`, creates the top and bottom button rows, and creates the sidebar buttons. It ends by calling `controller.loadInitialTrackingOverlay()`, which may schedule an overlay task. The controller re-invokes this method after branch create/delete/rename so the rebuilt state is consistent.

---

## 9. `createListWidget()`

```java
protected WidgetLvcCommitHistoryList createListWidget(int listX, int listY)
```

Constructs the history browser with the supplied position, `getBrowserWidth()` and `getBrowserHeight()`. It wires the widget to live screen state instead of snapshot data: suppliers for `history` and `selectedCommit`, `this::onSelectionChange`, `this::canUndoCommit`, and `this.controller::promptDeleteLatestVersion` as the delete-latest callback. Because every read goes through a supplier, `refreshHistory()` only has to update the fields and call the widget's refresh, and the widget always reflects the current selection.

---

## 10. `getBrowserWidth()`

```java
protected int getBrowserWidth()
```

Returns `getHistoryPanelWidth()`, so the list spans from the panel's left edge to eight pixels before the sidebar. The base class uses it both for the initial widget construction and on resize.

---

## 11. `getBrowserHeight()`

```java
protected int getBrowserHeight()
```

Returns `Math.max(0, getContentBottomY() - getContentTopY())`. Both edges derive from measured toolbar row counts, so a narrow window where toolbars wrap automatically shrinks the list instead of overlapping the buttons, and an extremely short window yields zero rather than a negative height.

---

## 12. `getSelectionListener()`

```java
protected ISelectionListener<LvcCommitInfo> getSelectionListener()
```

Returns `this`; the base list invokes `onSelectionChange` through the `ISelectionListener` contract whenever a row is selected.

---

## 13. `onSelectionChange()`

```java
public void onSelectionChange(@Nullable LvcCommitInfo commit)
```

Detects a real selection change by comparing `LvcCommitInfo.id()` values, treating a null on either side as a change. It then stores `commit` in `selectedCommit` and, when the change is real and `commitMetadataPanel` exists, calls `resetScroll()` so a newly selected commit's metadata starts at the top. Comparing by id rather than reference avoids treating a re-delivered selection of the same commit (for example after the list re-selects a row during refresh) as a change, which would reset the panel scroll unnecessarily.

---

## 14. `onMouseClicked()`

```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

Routes clicks with overlays first. When `branchActionMenu` is non-null, a click inside its bounds is forwarded to the menu; a click outside closes the menu and returns true, consuming the event so it does not also select a history row - unless the click was on the branch dropdown button, in which case the menu is closed and handling continues so the controls can reopen it. After the menu branch, `branchControls.handleModalClick` gets a chance to consume the click (this is what turns a right-click on the dropdown into `openBranchActionMenuFromDropdown` and lets an open dropdown popup handle its own clicks). Anything still unhandled goes to `super.onMouseClicked`, i.e. the base list and button widgets.

---

## 15. `drawButtons()`

```java
protected void drawButtons(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Delegates to the base drawing routine. While the branch action menu is open it calls the base with `Integer.MIN_VALUE` for both mouse coordinates, which cannot hit any button, so no toolbar button underneath the menu shows a hover or pressed state. When no menu is open the real mouse position is passed through.

---

## 16. `drawTextFields()`

```java
protected void drawTextFields(GuiContext ctx, int mouseX, int mouseY)
```

After the base text-field pass it paints the two overlays in order: the branch dropdown popup through `branchControls.renderPopup`, then the branch action menu. Rendering them here, after normal widgets, keeps both above the history list and metadata panel and mirrors the order used by the click routing in `onMouseClicked`.

---

## 17. `createButton()`

```java
private int createButton(int x, int y, GuiLvcProjectButtonType type)
```

Creates the widget with `createButtonWidget(x, y, -1, type)`, registers it through `addButton` with `controller.buttonListener(type)`, and returns `button.getWidth() + BUTTON_ROW_GAP`. The returned value is the layout cursor advance used by `createWrappedButtonRow`, so callers must not add the gap a second time. Measured width is resolved by malilib from the label and optional icon.

---

## 18. `openBranchActionMenuFromDropdown()`

```java
private void openBranchActionMenuFromDropdown()
```

Opens the branch action menu anchored to the branch dropdown. It first closes an already-open menu, returns if `branchControls` is null (before `initGui`), and blurs the history search so keystrokes do not go to the hidden search field. It then constructs `WidgetLvcBranchActionMenu` from the dropdown's x/y/width/height plus the screen size, with `controller::handleBranchMenuAction` as the action consumer, and closes the dropdown popup. The menu itself clamps its position to the screen; the callback is invoked only when an action row is clicked.

---

## 19. `closeBranchActionMenu()`

```java
void closeBranchActionMenu()
```

Sets `branchActionMenu` to null, which stops both its rendering and its click handling. The controller calls it after `controller::handleBranchMenuAction` dispatches a menu action, so the menu never stays open across a dialog. Calling it when no menu is open is a no-op.

---

## 20. `closeBranchDropdown()`

```java
private void closeBranchDropdown()
```

Null-safe helper that calls `branchControls.closePopup()` to dismiss the dropdown popup. It is invoked when the action menu opens so the two overlays never stack.

---

## 21. `blurBranchOverlayInputs()`

```java
void blurBranchOverlayInputs()
```

Retrieves `getListWidget()` and calls `blurSearch()` so the history search field stops receiving characters. The controller calls this before every branch dialog (create/delete/rename/merge) and before opening the action menu. It tolerates a null list widget, which can happen only before the list is built.

---

## 22. `isMouseOverBranchDropdownButton()`

```java
private boolean isMouseOverBranchDropdownButton(int mouseX, int mouseY)
```

Hit test used by `onMouseClicked` to distinguish a click that should reopen the branch menu from one that should just dismiss it. It delegates to `branchControls.isMouseOverDropdownButton` and returns false when the controls have not been created.

---

## 23. `createRightButton()`

```java
private int createRightButton(int rightX, int y, GuiLvcProjectButtonType type)
```

Creates the button at x = 0 to measure it, then shifts it with `setX(rightX - button.getWidth())` so its right edge lands exactly on `rightX`, and registers it with `controller.buttonListener(type)`. It returns only the width (without `BUTTON_ROW_GAP`), because the caller places the element against the sidebar edge and does not use the cursor value afterwards.

---

## 24. `createButtonWidget()`

```java
private ButtonGeneric createButtonWidget(int x, int y, int width, GuiLvcProjectButtonType type)
```

Builds an unregistered `ButtonGeneric` from `type.getLabel(checkoutBranchName)`, adding an `IGuiIcon` variant only when `type.icon()` is non-null. The height is always `SIDEBAR_BUTTON_HEIGHT`; `CLOSE_PROJECT` gets `setTextCentered(false)`, `CHECKOUT_VERSION` gets the `gitmatica.gui.button.hover.lvc_project.load_version_soft` hover strings, and any type accepted by `isDulledAction` is created disabled. The same helper is used for measuring, so it is intentionally cheap and side-effect-free on the screen state.

---

## 25. `calculateButtonRows()`

```java
private int calculateButtonRows(GuiLvcProjectButtonType[] types, boolean includeBranchControls)
```

Pure layout simulation mirroring `createWrappedButtonRow`. It starts the cursor at `getHistoryPanelVisibleLeftX()`, uses `getScreenWidth() - PANEL_MARGIN` as the right limit, and for each type either wraps a normal button when `x > startX && x + width > maxRightX` or, for a right-aligned action, wraps when the cursor would come within `BRANCH_DROPDOWN_LEFT_GAP` of `getRightAlignedActionX(width)` and then sets the cursor past that action. When `includeBranchControls` is set and `branchControls` exists, a final check adds one row if the branch controls would not fit, which accounts for the controls being appended after the last action. The result is used by `getContentTopY`/`getBottomButtonY`, so it must match the real layout exactly.

---

## 26. `createWrappedButtonRow()`

```java
private void createWrappedButtonRow(int startY, GuiLvcProjectButtonType[] types,
                                        boolean includeBranchControls)
```

Performs the real layout for one action set. Normal buttons are created with `createButton` (advancing the cursor by width plus gap) and wrap to `startY + SIDEBAR_BUTTON_HEIGHT + BUTTON_ROW_GAP` when they would pass `screenWidth - PANEL_MARGIN`. A right-aligned action is placed at `getRightAlignedActionX(width) + width` as its right edge and the cursor is moved past it; a wrap is inserted first when the cursor would come within `BRANCH_DROPDOWN_LEFT_GAP`. If requested and available, the branch controls are positioned at `getRightAlignedActionX(branchControls.getWidth())` on the current row (wrapping first if needed) and registered with `addWidget`, which is what makes them receive clicks and render with the other widgets.

---

## 27. `getButtonWidth()`

```java
private int getButtonWidth(GuiLvcProjectButtonType type)
```

Measures a button by constructing a disposable `ButtonGeneric` through `createButtonWidget(0, 0, -1, type)` and reading its width. The widget is never registered and gets no listener, so this is safe to call repeatedly from `calculateButtonRows`. It also implicitly records that label width, not a fixed constant, drives the layout.

---

## 28. `createBranchControls()`

```java
private WidgetLvcBranchControls createBranchControls()
```

Constructs the composite branch widget with position (0,0), `SIDEBAR_BUTTON_HEIGHT`, `BUTTON_ROW_GAP`, `BRANCH_DROPDOWN_WIDTH` and `BRANCH_DROPDOWN_VISIBLE_ROWS`, translated PUSH/PULL labels, the current `branchNames`, `currentBranchDropdownName()`, `currentCheckedBranchName()`, the controller's PUSH/PULL listeners, `controller::handleBranchDropdownSelection` for dropdown choices, and `this::openBranchActionMenuFromDropdown` for the right-click callback. It then disables push and pull (they are enabled only when a remote workflow is available) and forwards the current detached-HEAD state and `headPointerName`. Positioning and widget registration happen later in `createWrappedButtonRow`; until then the widget only has its measured width.

---

## 29. `isDulledAction()`

```java
private boolean isDulledAction(GuiLvcProjectButtonType type)
```

Returns true for `PUSH`, `PULL`, `VIEW_DIFFS` and `REVERT_CHANGES`. Push and pull are owned by `WidgetLvcBranchControls`, so the toolbar variants are never enabled here; the diff viewer and revert workflows are likewise not exposed through this screen's buttons. `createButtonWidget` uses the result to call `setEnabled(false)`.

---

## 30. `isRightAlignedAction()`

```java
private boolean isRightAlignedAction(GuiLvcProjectButtonType type)
```

Returns true only for `LITEMATICA_MENU`, which must sit against the sidebar's right edge rather than flow with the other bottom actions. Both the simulation and the real layout branch on this predicate.

---

## 31. `getRightAlignedActionX()`

```java
private int getRightAlignedActionX(int width)
```

Computes `rightX = getSidebarX() + getSidebarWidth()` and returns `Math.max(getHistoryPanelVisibleLeftX(), rightX - width)`. The clamp keeps a right-aligned element from starting left of the history panel on very narrow screens, where it simply overlaps the panel's left edge instead of disappearing.

---

## 32. `createSidebarButtons()`

```java
private void createSidebarButtons()
```

Creates the three stacked sidebar buttons starting at `getSidebarActionsY()` and at `x = getSidebarX() - 1`. It measures the common width once from `PROJECT_SETTINGS` and uses it for all three entries, then registers `PROJECT_EDITOR`, `PROJECT_SETTINGS` and `CLOSE_PROJECT` with their controller listeners, advancing y by `SIDEBAR_BUTTON_STEP` between buttons. The one-pixel left shift mirrors the border overlap used by the history panel.

---

## 33. `getBottomButtonY()`

```java
private int getBottomButtonY()
```

Returns `screenHeight - CONTENT_BUTTON_GAP / 2 - getButtonRowsHeight(bottomActionRows)`. The bottom action block therefore ends four pixels above the screen edge (integer division of `8 / 2`), and using the measured row height means a wrapped bottom row pushes the whole block upward instead of clipping at the bottom.

---

## 34. `getContentBottomY()`

```java
int getContentBottomY()
```

Returns `getBottomButtonY() - 8`, the bottom edge for the history list and the metadata panel. The literal 8 is a fixed separation from the bottom action block, independent of `CONTENT_BUTTON_GAP`; the controller also uses this value when laying out the sidebar.

---

## 35. `getContentTopY()`

```java
int getContentTopY()
```

Returns `TOP_BUTTON_Y + getButtonRowsHeight(topActionRows) + CONTENT_BUTTON_GAP`, i.e. the first y below the wrapped top toolbar. It is the top edge of both the history list and the metadata panel, and it is passed to `setListPosition` during `initGui`.

---

## 36. `getButtonRowsHeight()`

```java
private int getButtonRowsHeight(int rows)
```

Returns `rows * SIDEBAR_BUTTON_HEIGHT + Math.max(0, rows - 1) * BUTTON_ROW_GAP`. The `max(0, ...)` guard means a zero-row count still yields zero height rather than a negative gap term; both row counts are at least one in practice.

---

## 37. `getHistoryPanelX()`

```java
int getHistoryPanelX()
```

Returns `PANEL_MARGIN` (10). The history panel is always flush with the screen's left margin, while the sidebar is positioned from the right edge.

---

## 38. `getHistoryPanelVisibleLeftX()`

```java
private int getHistoryPanelVisibleLeftX()
```

Returns `getHistoryPanelX() - 1`, the x at which button rows start. The one-pixel offset lets the action row's border overlap the list panel border instead of leaving a one-pixel gap, and it is also the lower clamp for right-aligned actions.

---

## 39. `getHistoryPanelWidth()`

```java
int getHistoryPanelWidth()
```

Returns `Math.max(40, getSidebarX() - getHistoryPanelX() - 8)`, the horizontal space between the panel's left edge and the sidebar, minus an eight-pixel gutter. The 40 px floor guarantees a positive width even when the computed space is smaller, in which case the list extends under the sidebar area.

---

## 40. `getSidebarWidth()`

```java
int getSidebarWidth()
```

Implements the responsive sidebar. It computes `availableWidth = Math.max(0, screenWidth - PANEL_MARGIN * 2)`; below 380 px it returns `Math.max(96, availableWidth / 2)`, otherwise `Math.clamp(screenWidth / 3, 190, 260)`. The narrow-window branch halves the available width instead of applying the 190 px minimum, and the regular branch clamps the one-third width into 190..260 px.

---

## 41. `getSidebarX()`

```java
int getSidebarX()
```

Returns `getScreenWidth() - getSidebarWidth() - PANEL_MARGIN`. The sidebar is anchored to the right edge, so all right-aligned actions and the metadata panel line up with it as the window resizes.

---

## 42. `getSidebarActionsY()`

```java
private int getSidebarActionsY()
```

Computes `actionY = getContentBottomY() - SIDEBAR_BUTTON_HEIGHT - SIDEBAR_BUTTON_STEP * 2 + 1` and returns `Math.max(getContentTopY(), actionY)`. The subtraction reserves the space of the three stacked sidebar buttons plus their two gaps, the `+1` shifts the stack one pixel down, and the clamp prevents the buttons from rising above the content area on a very short screen.

---

## 43. `getInfoPanelHeight()`

```java
int getInfoPanelHeight()
```

Returns `Math.max(0, getSidebarActionsY() - getContentTopY() - SIDEBAR_METADATA_BUTTON_GAP)`, the space left for the commit metadata panel above the sidebar buttons. It is floored at zero so the panel is never constructed with a negative height when the sidebar buttons are clamped to the content top.

---

## 44. `refreshRepositoryState()`

```java
private void refreshRepositoryState()
```

Resets all Git-derived state to safe defaults (`detachedHead = false`, `checkoutBranchName` and `headPointerName` to `LvcGitBranchOps.DEFAULT_BRANCH`, `remoteUrl = null`, `branchNames` to the default-branch singleton), then reads `LvcGitBranchOps.isDetachedHead`, `LvcGitRemoteOps.remoteOriginUrl`, `LvcGitBranchOps.preferredCheckoutBranchName`, `LvcGitBranchOps.headPointerName` and `LvcGitBranchOps.listLocalBranches` in that order, publishing the branches through `setBranchNames` and the title through `updateTitle`. A thrown exception aborts the block and is reported with `addMessage(MessageType.ERROR, "gitmatica.error.lvc_project.history_failed", e.getMessage())`, leaving the defaults in place. This private method has no caller in this class: `initGui` uses `controller.refreshRepositoryState()`, which contains the same logic but routes errors through `LvcGuiMessages`; this copy is currently unreachable and is not part of the active flow.

---

## 45. `setBranchNames()`

```java
void setBranchNames(List<String> branchNames)
```

Normalization pipeline for a raw branch list. It builds a new `ArrayList`, skipping null/blank names and duplicates while preserving input order; while HEAD is attached it appends `headPointerName` through `addFallbackBranchName`, then always appends `checkoutBranchName`, and finally inserts `LvcGitBranchOps.DEFAULT_BRANCH` if nothing was collected. The result is published as an immutable `List.copyOf` so widgets and the controller cannot mutate it, and `syncBranchDropdownSelection()` refreshes the dropdown immediately. The controller calls this during refresh and after branch operations.

---

## 46. `addFallbackBranchName()`

```java
private void addFallbackBranchName(List<String> branchNames, String branchName)
```

Appends `branchName` only when it is non-null, non-blank, not the literal `"unknown"` and not already in the list. Excluding `"unknown"` matters because `LvcGitBranchOps.headPointerName` returns that placeholder when the repository has no resolvable HEAD, and it must never become a selectable branch. The method is private and works on the mutable list passed in.

---

## 47. `currentBranchDropdownName()`

```java
String currentBranchDropdownName()
```

Selects the branch shown as selected in the dropdown with a three-step fallback: `headPointerName` when HEAD is attached and the name is in `branchNames`; otherwise `checkoutBranchName` if listed; otherwise `branchNames.get(0)`; and `LvcGitBranchOps.DEFAULT_BRANCH` only if the list is somehow empty. Because `setBranchNames` guarantees the list is non-empty and contains both fallbacks when possible, the final empty-list branch is defensive.

---

## 48. `currentCheckedBranchName()`

```java
private String currentCheckedBranchName()
```

Returns the branch the dropdown marks as checked out: `headPointerName` when HEAD is attached and the name is listed, otherwise `currentBranchDropdownName()`. The distinction matters in detached-HEAD mode, where the dropdown selection is the preferred checkout branch but no branch is actually checked out; `WidgetLvcBranchControls.setDetachedHead` forwards that state to the dropdown for rendering.

---

## 49. `syncBranchDropdownSelection()`

```java
void syncBranchDropdownSelection()
```

Pushes the current state into the branch controls: `setBranches(branchNames)`, `setSelectedBranch(currentBranchDropdownName())`, `setHeadBranch(currentCheckedBranchName())` and `setDetachedHead(detachedHead, headPointerName)`. The method returns silently when `branchControls` is null, which is the case before the first `initGui` and during the early part of `initGui`; every later caller (refresh, branch checkout/create/delete) runs with controls present.

---

## 50. `updateTitle()`

```java
void updateTitle()
```

Computes `displayedProjectName = ellipsizeTitleProjectName(projectName)` and assigns `title = StringUtils.translate("gitmatica.gui.title.lvc_project", LvcReference.MOD_VERSION, displayedProjectName)`. When the displayed name differs from the original it logs repository, original and displayed name through `LvcDiagnostics.debug`. It is called from the constructor, from the controller's refresh, and from this class's unused private refresh.

---

## 51. `ellipsizeTitleProjectName()`

```java
private String ellipsizeTitleProjectName(String projectName)
```

Fits the project name into the title budget `screenWidth - PANEL_MARGIN * 2`. If the budget is non-positive or the full translated title already fits, the input is returned unchanged; if even the `"..."` suffix is wider than the budget it returns `""`; otherwise it iterates prefix lengths from `projectName.length()` down to 1 and returns the first `prefix + "..."` whose translated title fits, falling back to `"..."` when no prefix does. Widths are measured with `getStringWidth` on the translated title, not on the raw name, so localization changes are accounted for.

---

## 52. `projectTitle()`

```java
private String projectTitle(String projectName)
```

Renders the full translated title for a name using `gitmatica.gui.title.lvc_project` and `LvcReference.MOD_VERSION`. It exists so `ellipsizeTitleProjectName` can measure exactly the string that `updateTitle` will assign, rather than approximating with the bare name; it has no other callers.

---

## 53. `refreshHistory()`

```java
void refreshHistory()
```

Fetches the list widget and reads `this.history = LvcGitHistoryOps.listCommits(this.repositoryDirectory)`, then calls `historyList.refreshHistory()` so rows, selection and scroll position are recomputed. On any exception it clears `history` to `List.of()` and `selectedCommit` to null, still refreshes the widget, resets the metadata panel scroll (if present), and reports `gitmatica.error.lvc_project.history_failed` with the exception message. This method requires an existing list widget, which is why `initGui` calls it only after `super.initGui()`; the controller calls it after checkouts, branch switches and branch mutations.

---

## 54. `focusHistoryCommitAfterNextRefresh()`

```java
void focusHistoryCommitAfterNextRefresh(String commitId)
```

Delegates to `getListWidget().focusCommitAfterNextRefresh(commitId)`, asking the list to scroll to and select that commit on its next `refreshHistory()` call. The controller uses it after a soft load or branch checkout so the row matching the new HEAD is visible even though the commit order may not have changed. Passing an id that does not exist is handled by the widget, which falls back to the current selection or the first row.

---

## 55. `hasHistory()`

```java
boolean hasHistory()
```

Returns `!this.history.isEmpty()`. The controller consults it in `loadInitialTrackingOverlay` to avoid scheduling an overlay load for a repository with no commits, and the result reflects only the last successful refresh, since failures reset the list to empty.

---

## 56. `onTaskCompleted()`

```java
public void onTaskCompleted()
```

`ICompletionListener` callback invoked when the semantic overlay task completes (the manager is passed as the listener by the controller). It returns immediately if `trackingOverlay` is null; otherwise it reads `trackingOverlay.verifier().getTotalErrors()` and sets `trackingStatus` to `gitmatica.gui.label.lvc_project.tracking_clean` when zero or `gitmatica.gui.label.lvc_project.tracking_dirty` with the count otherwise. It does not touch the overlay itself or clear the refresh marker; those are done by the controller's task callbacks. The callback is delivered through `LvcTaskEpoch`'s world-epoch guard, so it is dropped if the client world changed.

---

## 57. `onTaskAborted()`

```java
public void onTaskAborted()
```

`ICompletionListener` callback for an aborted task: it sets `trackingStatus` to `gitmatica.gui.label.lvc_project.tracking_aborted` and nothing else. Because `trackingOverlay` is left untouched, the next `updateTrackingStatusAfterRestore` or completion can overwrite the aborted label with the overlay's real state. Like `onTaskCompleted`, it is world-epoch guarded by the task infrastructure.

---

## 58. `canUndoCommit()`

```java
private boolean canUndoCommit(LvcCommitInfo commit)
```

Predicate handed to the history list for its row-level delete action. It requires that HEAD is attached (`!detachedHead`), that `history` holds more than one commit, and that `commit.id()` equals `history.get(0).id()`, i.e. the newest entry, because the list is newest-first and only the latest version can be undone. The `history.size() > 1` test also rules out deleting the root commit; the explicit `!history.isEmpty()` check is redundant after the size test but keeps the `get(0)` read obviously safe.
