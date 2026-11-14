# GuiLvcProjectEditor — Software Detailed Design

> **API Documentation:** [GuiLvcProjectEditor.md](./GuiLvcProjectEditor.md)  
> **Source File:** [GuiLvcProjectEditor.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcProjectEditor.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `initGui()`](#6-initgui)
- [7. `createListWidget()`](#7-createlistwidget)
- [8. `getBrowserWidth()`](#8-getbrowserwidth)
- [9. `getBrowserHeight()`](#9-getbrowserheight)
- [10. `drawContents()`](#10-drawcontents)
- [11. `onMouseClicked()`](#11-onmouseclicked)
- [12. `drawTitle()`](#12-drawtitle)
- [13. `drawHoveredWidget()`](#13-drawhoveredwidget)
- [14. `getRenderedScreenTitle()`](#14-getrenderedscreentitle)
- [15. `getScreenTitleMaxWidth()`](#15-getscreentitlemaxwidth)
- [16. `refreshState()`](#16-refreshstate)
- [17. `ensureSelectedRegionExists()`](#17-ensureselectedregionexists)
- [18. `createTopButtons()`](#18-createtopbuttons)
- [19. `createWrappedButton()`](#19-createwrappedbutton)
- [20. `createManualOriginButton()`](#20-createmanualoriginbutton)
- [21. `createOriginEditor()`](#21-createorigineditor)
- [22. `createBottomButtons()`](#22-createbottombuttons)
- [23. `createRightAlignedBottomButton()`](#23-createrightalignedbottombutton)
- [24. `createButton()` (default width)](#24-createbutton-default-width)
- [25. `createButton()` (explicit width)](#25-createbutton-explicit-width)
- [26. `drawProjectInfo()`](#26-drawprojectinfo)
- [27. `drawSubRegionLabel()`](#27-drawsubregionlabel)
- [28. `drawEmptySubRegionMessage()`](#28-drawemptysubregionmessage)
- [29. `drawStatus()`](#29-drawstatus)
- [30. `openProjectManager()`](#30-openprojectmanager)
- [31. `openLitematicaMenu()`](#31-openlitematicamenu)
- [32. `updatePlacementOrigin()`](#32-updateplacementorigin)
- [33. `setOriginToPlayer()`](#33-setorigintoplayer)
- [34. `setSavedStatus()`](#34-setsavedstatus)
- [35. `clearStatus()`](#35-clearstatus)
- [36. `setErrorStatus()`](#36-seterrorstatus)
- [37. `getBottomButtonY()`](#37-getbottombuttony)
- [38. `getTopControlsMaxX()`](#38-gettopcontrolsmaxx)
- [39. `worldOriginFitsProjectRow()`](#39-worldoriginfitsprojectrow)
- [40. `getCoordinateGroupY()`](#40-getcoordinategroupy)
- [41. `getOriginGroupX()`](#41-getorigingroupx)
- [42. `getCoordinateGroupsBottomY()`](#42-getcoordinategroupsbottomy)
- [43. `getSubRegionLabelY()`](#43-getsubregionlabely)
- [44. `getSubRegionListY()`](#44-getsubregionlisty)
- [45. `getBottomNavigationButtonWidth()`](#45-getbottomnavigationbuttonwidth)
- [46. `getBottomNavigationWidth()`](#46-getbottomnavigationwidth)
- [47. `getProjectNameFieldWidth()`](#47-getprojectnamefieldwidth)
- [48. `getProjectNameFieldBaseWidth()`](#48-getprojectnamefieldbasewidth)
- [49. `getProjectNameTargetRightX()`](#49-getprojectnametargetrightx)
- [50. `getLeftControlsRightForOrigin()`](#50-getleftcontrolsrightfororigin)
- [51. `getActionButtonGroupWidth()`](#51-getactionbuttongroupwidth)
- [52. `getSelectionButtonGroupWidth()`](#52-getselectionbuttongroupwidth)
- [53. `getButtonWidth()`](#53-getbuttonwidth)
- [54. `getProjectNameLabelY()`](#54-getprojectnamelabely)
- [55. `getProjectNameFieldY()`](#55-getprojectnamefieldy)
- [56. `getActionButtonY()`](#56-getactionbuttony)
- [57. `getSelectedRegionId()`](#57-getselectedregionid)
- [58. `onSelectionChange()`](#58-onselectionchange)


## Usage

`GuiLvcProjectEditor` is the per-project screen of the Gitmatica GUI stack: `GuiLvcProjectController` (on its `PROJECT_EDITOR` action) and `LvcSchematicPlacementRowActions` construct it with a repository directory and project name and open it through `GuiBase.openGui`. Its lifecycle is entirely client-render-thread bound: `initGui()` reloads the project state from disk synchronously through `LvcSemanticProjectEditor.readState`, and the only write path it owns is the placement origin, which mutates the Litematica tracking overlay inline when the user edits the coordinate widget or presses move-to-player. There is no task scheduler or async JGit work here, so a slow repository read blocks the frame that opens the screen, and any failure is reduced to a status line instead of an exception.

---

## 1. Overview

The screen presents one Gitmatica project in a read-only posture: project name, region count, the region list, and the placement origin. Everything on screen derives from a single `LvcProjectEditorState` snapshot loaded by `refreshState()`; when that snapshot is `null` the whole project body is replaced by one ellipsized error line, which makes "repository unreadable" a distinct visual state rather than a half-populated form.

Two layout modes are implemented by `worldOriginFitsProjectRow()`: when the window is wide enough, the `WidgetLvcBlockPosEditor` for the origin sits on the project-name row to the right of the left controls; otherwise it drops below the action button row and the sub-region list label is pushed down with it. The left column is measured from `getProjectNameTargetRightX()` (name box, action buttons, and half of the manual-origin toggle), and every button width used in that arithmetic comes from the same `getStringWidth(label) + 10` formula that `createWrappedButton` applies, so forward references in the layout helpers agree with the buttons later created.

Collaborators: `LvcSemanticProjectEditor` (state read and origin write), `LvcTrackingOverlayService` indirectly through that call, `WidgetLvcProjectSubRegionList` and `WidgetLvcProjectSubRegion` (list), `WidgetLvcBlockPosEditor` (origin editor), `GuiLvcProjectManager` and Litematica's `GuiMainMenu` (navigation), `LvcGuiText` (ellipsize/wrap), `LvcDiagnostics` (debug/warn logging), and `LvcReference.MOD_VERSION` inside the title format. Invariants: `state == null` means no project chrome is drawn; `selectedRegionId` is either the id of an existing region or `null`; `originEditor` is only created after a successful load, inside the `state != null` branch of `initGui()`; every control that is created but not implemented is created disabled rather than omitted.

Nested types:

- `ButtonType` (private enum)  -  the control table. Constants: `CHANGE_SELECTION_MODE` (`litematica.gui.button.area_editor.change_selection_mode`), `CHANGE_CORNER_MODE` (`litematica.gui.button.area_editor.change_corner_mode`), `NEW_SUB_REGION` (`gitmatica.gui.button.lvc_project_editor.new_sub_region`), `SAVE_VERSION` (`gitmatica.gui.button.lvc_project.save_version`), `MANUAL_ORIGIN` (`gitmatica.gui.button.lvc_project_editor.manual_origin`), `SET_ORIGIN_TO_PLAYER` (`litematica.gui.button.move_to_player`), `ANALYZE_AREA` (`litematica.gui.button.area_editor.analyze_area`), `PROJECT_MANAGER` (`gitmatica.gui.button.lvc_project.back_to_manager`), `LITEMATICA_MENU` (`gitmatica.gui.button.lvc_project.litematica_menu`). Each constant holds a `translationKey`; `getDisplayName()` adds the current `SelectionMode.NORMAL` name, the current `Configs.Generic.SELECTION_CORNERS_MODE` option name, or `malilib.gui.label_colored.off` as the format argument where relevant; `isEnabled()` returns `false` for the selection, new-sub-region, save-version and analyze-area types and `true` for the rest.
- `ButtonListener` (private record implementing `IButtonActionListener`)  -  dispatches a clicked `ButtonBase` by `type`: `SET_ORIGIN_TO_PLAYER` calls `setOriginToPlayer()`, `MANUAL_ORIGIN` calls `setSavedStatus("gitmatica.message.lvc_project_editor.metadata_locked")`, `PROJECT_MANAGER` calls `openProjectManager()`, `LITEMATICA_MENU` calls `openLitematicaMenu()`; all other cases do nothing.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcProjectEditor.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcProjectEditor.java
skinparam packageStyle rectangle

rectangle "GuiLvcProjectEditor.java" <<FileLevel>> as file_GuiLvcProjectEditor {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcProjectEditor {
    component "GuiLvcProjectEditor.java::<b>GuiLvcProjectEditor()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcProjectEditor.java::<b>actionPerformedWithButton()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcProjectEditor.java::<b>clearStatus()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcProjectEditor.java::<b>createBottomButtons()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcProjectEditor.java::<b>createButton()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcProjectEditor.java::<b>createListWidget()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcProjectEditor.java::<b>createManualOriginButton()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcProjectEditor.java::<b>createOriginEditor()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcProjectEditor.java::<b>createRightAlignedBottomButton()</b>" <<FunctionLevel>> as m_9
    component "GuiLvcProjectEditor.java::<b>createTopButtons()</b>" <<FunctionLevel>> as m_10
    component "GuiLvcProjectEditor.java::<b>createWrappedButton()</b>" <<FunctionLevel>> as m_11
    component "GuiLvcProjectEditor.java::<b>drawContents()</b>" <<FunctionLevel>> as m_12
    component "GuiLvcProjectEditor.java::<b>drawEmptySubRegionMessage()</b>" <<FunctionLevel>> as m_13
    component "GuiLvcProjectEditor.java::<b>drawHoveredWidget()</b>" <<FunctionLevel>> as m_14
    component "GuiLvcProjectEditor.java::<b>drawProjectInfo()</b>" <<FunctionLevel>> as m_15
    component "GuiLvcProjectEditor.java::<b>drawStatus()</b>" <<FunctionLevel>> as m_16
    component "GuiLvcProjectEditor.java::<b>drawSubRegionLabel()</b>" <<FunctionLevel>> as m_17
    component "GuiLvcProjectEditor.java::<b>drawTitle()</b>" <<FunctionLevel>> as m_18
    component "GuiLvcProjectEditor.java::<b>ensureSelectedRegionExists()</b>" <<FunctionLevel>> as m_19
    component "GuiLvcProjectEditor.java::<b>getActionButtonGroupWidth()</b>" <<FunctionLevel>> as m_20
    component "GuiLvcProjectEditor.java::<b>getActionButtonY()</b>" <<FunctionLevel>> as m_21
    component "GuiLvcProjectEditor.java::<b>getBottomButtonY()</b>" <<FunctionLevel>> as m_22
    component "GuiLvcProjectEditor.java::<b>getBottomNavigationButtonWidth()</b>" <<FunctionLevel>> as m_23
    component "GuiLvcProjectEditor.java::<b>getBottomNavigationWidth()</b>" <<FunctionLevel>> as m_24
    component "GuiLvcProjectEditor.java::<b>getBrowserHeight()</b>" <<FunctionLevel>> as m_25
    component "GuiLvcProjectEditor.java::<b>getBrowserWidth()</b>" <<FunctionLevel>> as m_26
    component "GuiLvcProjectEditor.java::<b>getButtonWidth()</b>" <<FunctionLevel>> as m_27
    component "GuiLvcProjectEditor.java::<b>getCoordinateGroupY()</b>" <<FunctionLevel>> as m_28
    component "GuiLvcProjectEditor.java::<b>getCoordinateGroupsBottomY()</b>" <<FunctionLevel>> as m_29
    component "GuiLvcProjectEditor.java::<b>getDisplayName()</b>" <<FunctionLevel>> as m_30
    component "GuiLvcProjectEditor.java::<b>getLeftControlsRightForOrigin()</b>" <<FunctionLevel>> as m_31
    component "GuiLvcProjectEditor.java::<b>getOriginGroupX()</b>" <<FunctionLevel>> as m_32
    component "GuiLvcProjectEditor.java::<b>getProjectNameFieldBaseWidth()</b>" <<FunctionLevel>> as m_33
    component "GuiLvcProjectEditor.java::<b>getProjectNameFieldWidth()</b>" <<FunctionLevel>> as m_34
    component "GuiLvcProjectEditor.java::<b>getProjectNameFieldY()</b>" <<FunctionLevel>> as m_35
    component "GuiLvcProjectEditor.java::<b>getProjectNameLabelY()</b>" <<FunctionLevel>> as m_36
    component "GuiLvcProjectEditor.java::<b>getProjectNameTargetRightX()</b>" <<FunctionLevel>> as m_37
    component "GuiLvcProjectEditor.java::<b>getRenderedScreenTitle()</b>" <<FunctionLevel>> as m_38
    component "GuiLvcProjectEditor.java::<b>getScreenTitleMaxWidth()</b>" <<FunctionLevel>> as m_39
    component "GuiLvcProjectEditor.java::<b>getSelectedRegionId()</b>" <<FunctionLevel>> as m_40
    component "GuiLvcProjectEditor.java::<b>getSelectionButtonGroupWidth()</b>" <<FunctionLevel>> as m_41
    component "GuiLvcProjectEditor.java::<b>getSubRegionLabelY()</b>" <<FunctionLevel>> as m_42
    component "GuiLvcProjectEditor.java::<b>getSubRegionListY()</b>" <<FunctionLevel>> as m_43
    component "GuiLvcProjectEditor.java::<b>getTopControlsMaxX()</b>" <<FunctionLevel>> as m_44
    component "GuiLvcProjectEditor.java::<b>initGui()</b>" <<FunctionLevel>> as m_45
    component "GuiLvcProjectEditor.java::<b>isEnabled()</b>" <<FunctionLevel>> as m_46
    component "GuiLvcProjectEditor.java::<b>onMouseClicked()</b>" <<FunctionLevel>> as m_47
    component "GuiLvcProjectEditor.java::<b>onSelectionChange()</b>" <<FunctionLevel>> as m_48
    component "GuiLvcProjectEditor.java::<b>openLitematicaMenu()</b>" <<FunctionLevel>> as m_49
    component "GuiLvcProjectEditor.java::<b>openProjectManager()</b>" <<FunctionLevel>> as m_50
    component "GuiLvcProjectEditor.java::<b>refreshState()</b>" <<FunctionLevel>> as m_51
    component "GuiLvcProjectEditor.java::<b>setErrorStatus()</b>" <<FunctionLevel>> as m_52
    component "GuiLvcProjectEditor.java::<b>setOriginToPlayer()</b>" <<FunctionLevel>> as m_53
    component "GuiLvcProjectEditor.java::<b>setSavedStatus()</b>" <<FunctionLevel>> as m_54
    component "GuiLvcProjectEditor.java::<b>updatePlacementOrigin()</b>" <<FunctionLevel>> as m_55
    component "GuiLvcProjectEditor.java::<b>worldOriginFitsProjectRow()</b>" <<FunctionLevel>> as m_56
  }
}

cloud "GuiLvcProjectManager()" as ext_11
cloud "WidgetLvcBlockPosEditor()" as ext_5
cloud "WidgetLvcProjectSubRegionList()" as ext_4
cloud "addButton()" as ext_1
cloud "blurIfOutside()" as ext_10
cloud "debug()" as ext_13
cloud "ellipsizeToWidth()" as ext_6
cloud "getInstance()" as ext_15
cloud "getWidth()" as ext_2
cloud "id()" as ext_9
cloud "isMouseOver()" as ext_7
cloud "of()" as ext_3
cloud "readState()" as ext_12
cloud "warn()" as ext_14
cloud "wrapTextToWidth()" as ext_8

m_2 --> m_53
m_2 --> m_54
m_2 --> m_50
m_2 --> m_49
m_4 <--> m_5
m_4 <--> m_22
m_4 <--> m_9
m_5 <--> m_30
m_5 <--> m_46
m_5 --> ext_1
m_5 --> ext_2
m_6 --> ext_3
m_6 --> ext_4
m_6 <--> m_26
m_6 <--> m_25
m_7 --> ext_1
m_8 --> ext_5
m_8 <--> m_32
m_8 <--> m_28
m_8 <--> m_30
m_8 --> m_52
m_9 <--> m_23
m_9 <--> m_5
m_9 <--> m_22
m_10 <--> m_44
m_10 <--> m_11
m_10 <--> m_21
m_10 --> m_7
m_11 <--> m_30
m_11 <--> m_5
m_12 --> ext_6
m_12 --> m_15
m_12 --> m_17
m_12 --> m_13
m_12 --> m_12
m_12 --> m_16
m_13 <--> m_43
m_14 --> m_14
m_14 <--> m_38
m_14 --> ext_7
m_14 --> ext_8
m_15 <--> m_36
m_15 <--> m_35
m_15 <--> m_34
m_15 --> ext_6
m_16 <--> m_24
m_16 --> ext_6
m_16 <--> m_22
m_17 <--> m_42
m_18 <--> m_38
m_19 --> ext_9
m_20 <--> m_27
m_21 <--> m_35
m_23 <--> m_30
m_24 <--> m_23
m_25 <--> m_22
m_25 <--> m_43
m_27 <--> m_30
m_28 <--> m_56
m_28 <--> m_21
m_29 <--> m_28
m_30 <--> m_30
m_31 <--> m_20
m_31 <--> m_41
m_32 <--> m_56
m_32 <--> m_31
m_32 <--> m_34
m_33 <--> m_37
m_34 <--> m_33
m_34 <--> m_56
m_35 <--> m_36
m_37 <--> m_27
m_38 --> ext_6
m_38 <--> m_39
m_39 <--> m_56
m_39 <--> m_32
m_41 <--> m_27
m_42 <--> m_21
m_42 <--> m_29
m_43 <--> m_42
m_45 --> m_51
m_45 <--> m_43
m_45 --> m_45
m_45 --> m_10
m_45 --> m_8
m_45 --> m_4
m_47 --> ext_10
m_47 <--> m_47
m_48 --> ext_9
m_50 --> ext_11
m_51 --> ext_12
m_51 --> m_19
m_51 --> ext_13
m_51 --> m_52
m_51 --> ext_14
m_53 --> ext_15
m_53 <--> m_55
m_53 --> m_3
m_53 --> m_45
m_53 --> ext_13
m_55 <--> m_55
m_55 --> m_51
m_55 --> m_3
m_55 --> ext_13
m_55 --> m_52
m_56 <--> m_31
m_56 <--> m_33
@enduml
```

PlantUML sources: [light theme](GuiLvcProjectEditor_decomposition_light.puml) · [dark theme](GuiLvcProjectEditor_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.semantic.LvcSemanticProjectEditor;
import me.arnavpmr.lvc.semantic.LvcProjectEditorState;
import java.nio.file.Path;
import java.util.List;
import javax.annotation.Nullable;
import net.minecraft.client.Minecraft;
import net.minecraft.client.input.MouseButtonEvent;
import net.minecraft.core.BlockPos;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcBlockPosEditor;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcProjectSubRegion;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcProjectSubRegionList;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.LvcReference;
import fi.dy.masa.litematica.config.Configs;
import fi.dy.masa.litematica.gui.GuiMainMenu;
import fi.dy.masa.litematica.selection.SelectionMode;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.GuiListBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.gui.button.ButtonBase;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.button.ButtonOnOff;
import fi.dy.masa.malilib.gui.button.IButtonActionListener;
import fi.dy.masa.malilib.gui.interfaces.ISelectionListener;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.GuiUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- Semantic project layer (`LvcSemanticProjectEditor`, `LvcProjectEditorState`)  -  state loading and the origin write.
- Gitmatica support (`LvcDiagnostics`, `LvcReference`, `LvcManifest`)  -  logging, the mod version in the title, and `LvcManifest.Region` as the list entry type.
- Gitmatica widgets (`WidgetLvcBlockPosEditor`, `WidgetLvcProjectSubRegion`, `WidgetLvcProjectSubRegionList`)  -  origin editor and list generics.
- Malilib GUI (`GuiBase`, `GuiListBase`, `ButtonGeneric`, `ButtonOnOff`, `ButtonBase`, `IButtonActionListener`, `ISelectionListener`, `MessageType`, `GuiContext`, `RenderUtils`, `GuiUtils`, `StringUtils`)  -  base screen, buttons, selection plumbing, rendering primitives and translations.
- Litematica (`Configs`, `GuiMainMenu`, `SelectionMode`)  -  corner-mode display name, the fallback main menu, and the selection-mode display name.
- Minecraft (`Minecraft`, `Player`, `Level`, `BlockPos`, `MouseButtonEvent`)  -  player/world lookup for move-to-player and coordinate math.

`fi.dy.masa.malilib.util.position.PositionUtils` is used fully qualified inside `setOriginToPlayer()` and is not imported.

---

## 3. Class Declaration

```java
public class GuiLvcProjectEditor extends GuiListBase<LvcManifest.Region, WidgetLvcProjectSubRegion, WidgetLvcProjectSubRegionList>
        implements ISelectionListener<LvcManifest.Region>
{
```

A concrete malilib list screen parameterized over `LvcManifest.Region`, its list-row widget `WidgetLvcProjectSubRegion` and the concrete list widget `WidgetLvcProjectSubRegionList`. Implementing `ISelectionListener` on the same object lets the screen act as its own selection target, so the list can be built with a single `this` argument in both the owner and listener positions.

---

## 4. Instance Fields

```java
private static final int MARGIN;
private static final int SUB_REGION_LIST_X;
private static final int TOP_BUTTON_X;
private static final int FORM_X;
private static final int TOP_Y;
private static final int BUTTON_HEIGHT;
private static final int BUTTON_GROUP_GAP;
private static final int TEXT_FIELD_HEIGHT;
private static final int COORDINATE_TOP_Y;
private static final int COORDINATE_GROUP_WIDTH;
private static final int COORDINATE_GROUP_LEFT_GAP;
private static final int TITLE_COLUMN_GAP;
private static final int TITLE_TOOLTIP_MAX_WIDTH;
private static final int TITLE_TOOLTIP_SCREEN_PADDING;
private static final int PROJECT_NAME_FIELD_WIDTH;
private static final int PROJECT_NAME_TOP_GAP;
private static final int ACTION_BUTTON_TOP_GAP;
private static final int STATUS_COLOR;
private static final int ERROR_COLOR;
private static final int SUCCESS_COLOR;
private static final int INPUT_FILL_COLOR;
private static final int INPUT_OUTLINE_COLOR;
private static final int READ_ONLY_TEXT_COLOR;
private final Path repositoryDirectory;
private String projectName;
@Nullable private LvcProjectEditorState state;
@Nullable private WidgetLvcBlockPosEditor originEditor;
@Nullable private String selectedRegionId;
private String statusText;
private int statusColor;
```

| Field | Type | Description |
|-------|------|-------------|
| `MARGIN` | `int` | `10`; outer margin for list offset, title, status and bottom row. |
| `SUB_REGION_LIST_X` | `int` | `MARGIN - 2` (`8`); list left edge. |
| `TOP_BUTTON_X` | `int` | `LEFT - 9`; top control column left edge. |
| `FORM_X` | `int` | `TOP_BUTTON_X + 3`; project-name column left edge. |
| `TOP_Y` | `int` | `24`; first button row and title y. |
| `BUTTON_HEIGHT` | `int` | `20`; height of created buttons. |
| `BUTTON_GROUP_GAP` | `int` | `4`; gap between buttons. |
| `TEXT_FIELD_HEIGHT` | `int` | `16`; name box height. |
| `COORDINATE_TOP_Y` | `int` | `TOP - 5`; origin editor y on the shared row. |
| `COORDINATE_GROUP_WIDTH` | `int` | `168`; origin editor width. |
| `COORDINATE_GROUP_LEFT_GAP` | `int` | `16`; gap before the origin group. |
| `TITLE_COLUMN_GAP` | `int` | `8`; minimum title-to-origin gap. |
| `TITLE_TOOLTIP_MAX_WIDTH` | `int` | `220`; tooltip width cap. |
| `TITLE_TOOLTIP_SCREEN_PADDING` | `int` | `32`; window padding for the tooltip. |
| `PROJECT_NAME_FIELD_WIDTH` | `int` | `286`; preferred name box width. |
| `PROJECT_NAME_TOP_GAP` | `int` | `4`; gap above the name label. |
| `ACTION_BUTTON_TOP_GAP` | `int` | `4`; gap above the action row. |
| `STATUS_COLOR` | `int` | `0xFFAAAAAA`; neutral status colour. |
| `ERROR_COLOR` | `int` | `0xFFFF5555`; error status colour. |
| `SUCCESS_COLOR` | `int` | `0xFF55FF55`; success status colour. |
| `INPUT_FILL_COLOR` | `int` | `0xE0000000`; name box fill. |
| `INPUT_OUTLINE_COLOR` | `int` | `0xFF808080`; name box outline. |
| `READ_ONLY_TEXT_COLOR` | `int` | `0xFFFFFFFF`; name text colour. |
| `repositoryDirectory` | `Path` | Final repository root, the only path this screen reads or writes. |
| `projectName` | `String` | Mutable display name; reassigned from the loaded state, so a rename on disk appears after the next refresh. |
| `state` | `@Nullable LvcProjectEditorState` | Loaded snapshot or `null` after a failure; gates all project rendering. |
| `originEditor` | `@Nullable WidgetLvcBlockPosEditor` | Origin widget, re-created on each `initGui()`. |
| `selectedRegionId` | `@Nullable String` | Selection carried across refreshes. |
| `statusText` | `String` | Status line content, `""` when clear. |
| `statusColor` | `int` | Current ARGB status colour. |

---

## 5. Constructor

```java
public GuiLvcProjectEditor(Path repositoryDirectory, String projectName)
```

Runs `super(MARGIN, TOP_Y + 128)` to give `GuiListBase` a provisional list origin (`10, 152`) that `initGui()` overwrites with `setListPosition(SUB_REGION_LIST_X, getSubRegionListY())` once the real layout is known. It then stores the directory and project name, and builds `this.title` from `gitmatica.gui.title.lvc_project_editor` with `LvcReference.MOD_VERSION` and `projectName`. Nothing is validated and nothing is read from disk: an unreadable directory only surfaces later, when `initGui()` calls `refreshState()` and sets the error status.

---

## 6. `initGui()`

```java
public void initGui()
```

Drops the previous origin widget, reloads the project state, repositions the list to `SUB_REGION_LIST_X`/`getSubRegionListY()`, and only then calls `super.initGui()`, which clears the widget/button lists and asks `createListWidget` for the list widget. When the load succeeded it adds the top button rows and the origin editor; the bottom navigation buttons are added unconditionally so the user can always leave the screen, including from the error state. `setOriginToPlayer()` calls this method again to rebuild the coordinate fields around the new origin.

---

## 7. `createListWidget()`

```java
protected WidgetLvcProjectSubRegionList createListWidget(int listX, int listY)
```

Chooses the entry source: `state.regions()` when a state is loaded, `List.of()` otherwise (so the list widget is still created and positioned, but empty and never drawn because `drawContents` returns early without calling the superclass). Width and height come from `getBrowserWidth()`/`getBrowserHeight()`, and `this` is passed as both the owning editor and the `ISelectionListener`.

---

## 8. `getBrowserWidth()`

```java
protected int getBrowserWidth()
```

Returns `Math.max(120, getScreenWidth() - SUB_REGION_LIST_X - MARGIN)`, which makes the list stretch to the right margin while guaranteeing a usable width on very narrow windows.

---

## 9. `getBrowserHeight()`

```java
protected int getBrowserHeight()
```

Returns `Math.max(44, getBottomButtonY() - getSubRegionListY() - 8)`. The bottom row is reserved first, then an 8-pixel gap; the 44-pixel floor covers the case where the stacked layout (origin editor below the action row) pushes the list down so far that no space remains.

---

## 10. `drawContents()`

```java
public void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

When `state` is `null` it draws only `statusText`, ellipsized to `getScreenWidth() - MARGIN * 2` with `LvcGuiText.ellipsizeToWidth`, at `MARGIN, TOP_Y` in `statusColor`, and returns without touching the superclass — this is the failed-load body. Otherwise it draws in order: the project info block, the bold sub-region label, the empty-list hint, the list itself via `super.drawContents`, and finally the status line, so the status line always sits above any list content.

---

## 11. `onMouseClicked()`

```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

Calls `originEditor.blurIfOutside(click)` first (when the widget exists), which defocuses all three coordinate text fields unless the click landed inside the widget. The click is then forwarded to `super.onMouseClicked`, whose result is returned; the blur is a side effect only and never changes the handled flag.

---

## 12. `drawTitle()`

```java
protected void drawTitle(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Draws `getRenderedScreenTitle()` at `LEFT, TOP` in `COLOR_WHITE` and intentionally skips `super.drawTitle`, because the inherited implementation would draw the untruncated title straight through the origin group. Truncation keeps the title inside `getScreenTitleMaxWidth()`; the full text remains reachable through `drawHoveredWidget`.

---

## 13. `drawHoveredWidget()`

```java
protected void drawHoveredWidget(GuiContext ctx, int mouseX, int mouseY)
```

Runs the superclass hover pass first so buttons and the coordinate widget still render their own tooltips, then compares `getTitleString()` with `getRenderedScreenTitle()`. If they differ and the cursor is inside the title rectangle (`LEFT, TOP`, title width by `fontHeight`), it draws the full title as hover text: `LvcGuiText.wrapTextToWidth` with `max(80, min(TITLE_TOOLTIP_MAX_WIDTH, GuiUtils.getScaledWindowWidth() - TITLE_TOOLTIP_SCREEN_PADDING))`, rendered by `RenderUtils.drawHoverText`.

---

## 14. `getRenderedScreenTitle()`

```java
private String getRenderedScreenTitle()
```

Passes the title through `LvcGuiText.ellipsizeToWidth` with `getScreenTitleMaxWidth()` and `this::getStringWidth`. `LvcGuiText` returns `""` for a non-positive width, so a squeezed window yields no title rather than an overflow.

---

## 15. `getScreenTitleMaxWidth()`

```java
private int getScreenTitleMaxWidth()
```

Starts at `getScreenWidth() - LEFT - MARGIN` and, in the shared-row layout only, additionally clamps to `getOriginGroupX() - LEFT - TITLE_COLUMN_GAP` so the title column and the origin group cannot overlap. The result is floored at 0 to keep the ellipsize helper out of a negative-width path.

---

## 16. `refreshState()`

```java
private void refreshState()
```

The single load path. It calls `LvcSemanticProjectEditor.readState(repositoryDirectory)` (which opens the repository, reads the manifest and the active site/placement, and may throw `IOException` or `LvcUserActionException`), stores the result, adopts `state.projectName()` into `projectName`, rebuilds the translated title with the current version, and revalidates the selection through `ensureSelectedRegionExists()`. Success is logged at debug level with the region count and `placementOrigin`. Any `Exception` is caught: `state` becomes `null`, `setErrorStatus(e.getMessage())` paints the failure, and a warning is logged, so a broken repository degrades the screen to one error line instead of propagating to the render loop.

---

## 17. `ensureSelectedRegionExists()`

```java
private void ensureSelectedRegionExists()
```

Guards `selectedRegionId` against the freshly loaded region list. With no state it clears the selection. Otherwise it keeps the current id only if some region still matches it, and otherwise falls back to the first region's id, or `null` when the project has no regions — preventing a stale selection from surviving a region deletion.

---

## 18. `createTopButtons()`

```java
private void createTopButtons()
```

Creates row one at `TOP_Y` with `CHANGE_SELECTION_MODE` and `CHANGE_CORNER_MODE` (right limit `getTopControlsMaxX()`), then row two at `getActionButtonY()` starting again from `TOP_BUTTON_X` with `NEW_SUB_REGION`, `SAVE_VERSION` and `createManualOriginButton` (right limit `getScreenWidth() - MARGIN`). Since `ButtonType.isEnabled()` excludes the selection, new-sub-region and save-version types, those four buttons are created disabled: the screen documents the intended workflow without wiring it, and only the origin controls and bottom navigation are interactive.

---

## 19. `createWrappedButton()`

```java
private int createWrappedButton(int x, int y, int minX, int maxX, ButtonType type)
```

Implements the row-wrapping layout: it measures `getStringWidth(type.getDisplayName()) + 10`, and if `x` has already advanced past `minX` and the button would cross `maxX`, it resets `x` to `minX` and increments `y` by `BUTTON_HEIGHT + 2`. It returns the new x after creating the button (the chosen x plus the created width, which equals the measured width because the width is passed explicitly), so consecutive calls chain without accumulating error.

---

## 20. `createManualOriginButton()`

```java
private void createManualOriginButton(int x, int y)
```

Adds a `ButtonOnOff` for `gitmatica.gui.button.lvc_project_editor.manual_origin` in the off state and immediately calls `setEnabled(false)`, then registers a `ButtonListener` for `MANUAL_ORIGIN`. The control is deliberately inert: the origin is owned by the Litematica tracking overlay, so manual entry stays locked and the listener's only effect would be the `metadata_locked` status message if the button ever became clickable.

---

## 21. `createOriginEditor()`

```java
private void createOriginEditor()
```

Registers the `WidgetLvcBlockPosEditor` returned by `addWidget` and keeps it in `originEditor` so clicks can blur it. Position and width come from `getOriginGroupX()` and `getCoordinateGroupY()` (`COORDINATE_GROUP_WIDTH` wide), with labels `gitmatica.gui.label.lvc_project_editor.placement_origin` and `ButtonType.SET_ORIGIN_TO_PLAYER.getDisplayName()`. Callbacks are: `updatePlacementOrigin` for accepted values (its `boolean` return decides whether the widget writes the value back), an inline `Runnable` that reports `gitmatica.error.lvc_project_editor.invalid_integer` on unparsable coordinates, and `setOriginToPlayer` for the move-to-player button. `state.placementOrigin()` is dereferenced directly, so the method requires a loaded state — `initGui()` only calls it inside the `state != null` branch.

---

## 22. `createBottomButtons()`

```java
private void createBottomButtons()
```

Adds the disabled `ANALYZE_AREA` button at the left margin, then lays the two navigation buttons out from the right edge: `LITEMATICA_MENU` is placed with its right edge at `getScreenWidth() - MARGIN`, and `PROJECT_MANAGER` one `BUTTON_GROUP_GAP` to its left using the width returned by the previous call. Both are always created, even in the failed-load state, so the user can leave the screen after an error.

---

## 23. `createRightAlignedBottomButton()`

```java
private int createRightAlignedBottomButton(int rightX, ButtonType type)
```

Measures the button with `getBottomNavigationButtonWidth` (label width plus 20 pixels of padding), creates it at `rightX - width` on `getBottomButtonY()`, and returns the width so the caller can position the next button leftwards. The right edge is authoritative here, which keeps the two navigation buttons flush against the screen margin regardless of label length.

---

## 24. `createButton()` (default width)

```java
private int createButton(int x, int y, ButtonType type)
```

Delegates to `createButton(x, y, -1, type)`. The `-1` width is passed to `ButtonGeneric`, which sizes the button from its label; the returned width is whatever the button reports after construction.

---

## 25. `createButton()` (explicit width)

```java
private int createButton(int x, int y, int width, ButtonType type)
```

The single construction point for `ButtonGeneric` controls: it uses `BUTTON_HEIGHT` for the height, `type.getDisplayName()` for the label, applies `type.isEnabled()` so unimplemented actions are visibly disabled, and attaches a fresh `ButtonListener(this, type)` to route the click back into this screen. It returns `button.getWidth()`, letting callers chain x positions without duplicating the measurement formula.

---

## 26. `drawProjectInfo()`

```java
private void drawProjectInfo(GuiContext ctx)
```

Draws the `gitmatica.gui.label.lvc_project_editor.project_name` label at `FORM_X`/`getProjectNameLabelY()`, then a `RenderUtils.drawOutlinedBox` filled with `INPUT_FILL_COLOR` and outlined with `INPUT_OUTLINE_COLOR` at `getProjectNameFieldY()` with `getProjectNameFieldWidth()` by `TEXT_FIELD_HEIGHT`, and finally `projectName` ellipsized to `fieldWidth - 6` at `FORM_X + 3`, `fieldY + 4` in `READ_ONLY_TEXT_COLOR`. The box only imitates an input field: there is no text field widget, so the name cannot be edited from this screen.

---

## 27. `drawSubRegionLabel()`

```java
private void drawSubRegionLabel(GuiContext ctx)
```

Draws `GuiBase.TXT_BOLD` plus `gitmatica.gui.label.lvc_project_editor.sub_regions` formatted with the region count at `MARGIN`/`getSubRegionLabelY()` in white. The count is read from `state.regions().size()`, with `"0"` as the defensive fallback for a null state.

---

## 28. `drawEmptySubRegionMessage()`

```java
private void drawEmptySubRegionMessage(GuiContext ctx)
```

When a state is loaded and it has no regions, draws `gitmatica.gui.label.lvc_project_editor.no_sub_regions` at `MARGIN + 6`, `getSubRegionListY() + 24` in `STATUS_COLOR`, i.e. inside the empty list area below its search bar. In every other case it draws nothing.

---

## 29. `drawStatus()`

```java
private void drawStatus(GuiContext ctx)
```

Skips drawing when `statusText` is blank. Otherwise it reserves space for the right-hand navigation (`getBottomNavigationWidth()`), three margins and the `litematica.gui.button.area_editor.analyze_area` label width, floors the result at 40 pixels, ellipsizes `statusText` to that width and draws it at `MARGIN`, `getBottomButtonY() + 6` in `statusColor` — so a long exception message can never overlap the bottom buttons.

---

## 30. `openProjectManager()`

```java
private void openProjectManager()
```

Opens a new `GuiLvcProjectManager(repositoryDirectory, projectName)` via `GuiBase.openGui`, handing over the directory and the currently displayed name so the manager opens on the same project.

---

## 31. `openLitematicaMenu()`

```java
private void openLitematicaMenu()
```

Opens `new GuiMainMenu()` through `GuiBase.openGui`, leaving the Gitmatica screen stack for Litematica's own menu.

---

## 32. `updatePlacementOrigin()`

```java
private boolean updatePlacementOrigin(BlockPos origin)
```

The accepted-value callback of the origin editor. It returns `false` immediately when `state` is `null` (so the widget never writes back against a failed load). Otherwise it delegates to `LvcSemanticProjectEditor.updatePlacementOrigin(repositoryDirectory, origin)`, which requires an active Gitmatica placement and throws `LvcUserActionException` when there is none; on success it reloads the state via `refreshState()`, clears the status line, logs the accepted origin and the overlay-update flag, and returns `true`. Any exception is caught, shown with `setErrorStatus(e.getMessage())`, and reported as `false`, which makes `WidgetLvcBlockPosEditor` keep the rejected value in its fields so the user can correct it. Note the origin editor widget itself is not rebuilt here — only the next `initGui()` re-creates it from the reloaded state.

---

## 33. `setOriginToPlayer()`

```java
private void setOriginToPlayer()
```

Reads `Minecraft.getInstance()` and checks the client player and level, posting `gitmatica.error.lvc_project.no_player` or `gitmatica.error.lvc_project.no_world` through `addMessage(MessageType.ERROR, ...)` when either is missing. On success it computes the player's block position with the fully qualified `fi.dy.masa.malilib.util.position.PositionUtils.getEntityBlockPos(player)`, writes it through `LvcSemanticProjectEditor.updatePlacementOrigin`, clears the status and calls `initGui()` so the coordinate widget is rebuilt around the new origin instead of being patched field by field. Failures during the write are posted as `gitmatica.error.lvc_project_editor.save_failed` with the exception message.

---

## 34. `setSavedStatus()`

```java
private void setSavedStatus(String key)
```

Sets `statusText` to `StringUtils.translate(key)` — no format arguments — and switches `statusColor` to `SUCCESS_COLOR`. It exists so the inert manual-origin control can still report a user-facing explanation (`gitmatica.message.lvc_project_editor.metadata_locked`) instead of doing nothing.

---

## 35. `clearStatus()`

```java
private void clearStatus()
```

Resets the status line to empty text and the neutral `STATUS_COLOR`, hiding it on the next frame. It is called after successful origin writes so a previous error does not linger.

---

## 36. `setErrorStatus()`

```java
private void setErrorStatus(@Nullable String message)
```

Stores the message and paints the status line red via `ERROR_COLOR`. A `null` or blank message is replaced by the translation of `gitmatica.error.lvc_project_editor.unknown_error`, which matters because several call sites pass `Throwable.getMessage()` and some exceptions (notably `NullPointerException`) carry no message.

---

## 37. `getBottomButtonY()`

```java
private int getBottomButtonY()
```

Returns `getScreenHeight() - 24`, the y of the bottom navigation row. It also bounds the list height (`getBrowserHeight`) and is offset by 6 for the status line.

---

## 38. `getTopControlsMaxX()`

```java
private int getTopControlsMaxX()
```

Returns `getScreenWidth() - MARGIN`, the right limit handed to `createWrappedButton` for the selection-mode row.

---

## 39. `worldOriginFitsProjectRow()`

```java
private boolean worldOriginFitsProjectRow()
```

The layout mode switch: `getLeftControlsRightForOrigin(getProjectNameFieldBaseWidth()) + COORDINATE_GROUP_LEFT_GAP + COORDINATE_GROUP_WIDTH + MARGIN <= getScreenWidth()`. Using the base (not the effective) field width prevents the two width computations from feeding each other; the result decides the origin editor's position (`getCoordinateGroupY`, `getOriginGroupX`), the field width clamp, and the title clamp.

---

## 40. `getCoordinateGroupY()`

```java
private int getCoordinateGroupY()
```

Returns `COORDINATE_TOP_Y` (`TOP - 5`) in the shared-row layout, otherwise `getActionButtonY() + BUTTON_HEIGHT + 8`, which stacks the origin editor directly under the action row and leaves an 8-pixel gap.

---

## 41. `getOriginGroupX()`

```java
private int getOriginGroupX()
```

Returns `FORM_X` when the origin group is stacked (it then aligns with the project-name column), otherwise `getLeftControlsRightForOrigin(getProjectNameFieldWidth()) + COORDINATE_GROUP_LEFT_GAP`. The effective field width is used here because the box width has already been clamped to leave room for this group.

---

## 42. `getCoordinateGroupsBottomY()`

```java
private int getCoordinateGroupsBottomY()
```

Returns `getCoordinateGroupY() + WidgetLvcBlockPosEditor.DEFAULT_HEIGHT` (`96`), the true bottom of the origin widget, used to keep the sub-region label below it in the stacked layout.

---

## 43. `getSubRegionLabelY()`

```java
private int getSubRegionLabelY()
```

Returns `Math.max(getActionButtonY() + BUTTON_HEIGHT + 8, getCoordinateGroupsBottomY() + 12)`: below the action row in the shared-row layout, and below the stacked origin editor otherwise, with a 12-pixel separation from the widget.

---

## 44. `getSubRegionListY()`

```java
private int getSubRegionListY()
```

Returns `getSubRegionLabelY() + 9`, the y used both for `setListPosition` and the list widget, and as the origin of the empty-project hint. It is evaluated repeatedly during `initGui()` before the widget exists, which is safe because it depends only on the layout helpers.

---

## 45. `getBottomNavigationButtonWidth()`

```java
private int getBottomNavigationButtonWidth(ButtonType type)
```

Returns `getStringWidth(type.getDisplayName()) + 20`, i.e. the label plus 10 pixels of padding on each side. Used for the two right-aligned navigation buttons and their reservation in `getBottomNavigationWidth`.

---

## 46. `getBottomNavigationWidth()`

```java
private int getBottomNavigationWidth()
```

Returns `getBottomNavigationButtonWidth(PROJECT_MANAGER) + BUTTON_GROUP_GAP + getBottomNavigationButtonWidth(LITEMATICA_MENU)` — the horizontal space the bottom-right group occupies, which `drawStatus` subtracts before ellipsizing the status text.

---

## 47. `getProjectNameFieldWidth()`

```java
private int getProjectNameFieldWidth()
```

Returns `getProjectNameFieldBaseWidth()` unchanged in the stacked layout. In the shared-row layout it clamps to `availableRight - FORM_X`, where `availableRight = getScreenWidth() - MARGIN - COORDINATE_GROUP_LEFT_GAP - COORDINATE_GROUP_WIDTH`, with a floor of 140 pixels — so the name box always ends before the origin group starts.

---

## 48. `getProjectNameFieldBaseWidth()`

```java
private int getProjectNameFieldBaseWidth()
```

Computes `min(min(PROJECT_NAME_FIELD_WIDTH, max(80, getProjectNameTargetRightX() - FORM_X)), max(80, getScreenWidth() - FORM_X - MARGIN))`: the preferred 286-pixel width shrunk to the action-row target right edge, floored at 80, then capped by what the screen can hold. It is deliberately independent of `getOriginGroupX()`, which keeps `worldOriginFitsProjectRow()` recursion-free.

---

## 49. `getProjectNameTargetRightX()`

```java
private int getProjectNameTargetRightX()
```

Returns `TOP_BUTTON_X + width(NEW_SUB_REGION) + BUTTON_GROUP_GAP + width(SAVE_VERSION) + BUTTON_GROUP_GAP + width(MANUAL_ORIGIN) / 2`, where each width comes from `getButtonWidth`. Ending under the middle of the manual-origin toggle keeps the read-only name box visually flush with the action row above it.

---

## 50. `getLeftControlsRightForOrigin()`

```java
private int getLeftControlsRightForOrigin(int projectNameFieldWidth)
```

Returns the rightmost of three candidates: the name field (`FORM_X + projectNameFieldWidth`), the action button row (`TOP_BUTTON_X + getActionButtonGroupWidth()`) and the selection button row (`TOP_BUTTON_X + getSelectionButtonGroupWidth()`). This single value is used both to test whether the origin group fits and to place it, so the two decisions cannot disagree.

---

## 51. `getActionButtonGroupWidth()`

```java
private int getActionButtonGroupWidth()
```

Returns `width(NEW_SUB_REGION) + BUTTON_GROUP_GAP + width(SAVE_VERSION) + BUTTON_GROUP_GAP + width(MANUAL_ORIGIN)`, matching the widths `createTopButtons` will actually create for that row.

---

## 52. `getSelectionButtonGroupWidth()`

```java
private int getSelectionButtonGroupWidth()
```

Returns `width(CHANGE_SELECTION_MODE) + BUTTON_GROUP_GAP + width(CHANGE_CORNER_MODE)`, the horizontal extent of the first top row.

---

## 53. `getButtonWidth()`

```java
private int getButtonWidth(ButtonType type)
```

Returns `getStringWidth(type.getDisplayName()) + 10`, the same formula `createWrappedButton` uses. Keeping one formula is what makes the forward-referenced layout arithmetic match the buttons the user sees even when translated labels change length.

---

## 54. `getProjectNameLabelY()`

```java
private int getProjectNameLabelY()
```

Returns `TOP_Y + BUTTON_HEIGHT + PROJECT_NAME_TOP_GAP`, i.e. one button row plus a 4-pixel gap below `TOP_Y`.

---

## 55. `getProjectNameFieldY()`

```java
private int getProjectNameFieldY()
```

Returns `getProjectNameLabelY() + 13`, leaving a text line for the label above the outlined box.

---

## 56. `getActionButtonY()`

```java
private int getActionButtonY()
```

Returns `getProjectNameFieldY() + TEXT_FIELD_HEIGHT + ACTION_BUTTON_TOP_GAP`, the y of the action button row. Besides placing that row, it is the anchor for the stacked origin layout and the minimum sub-region label position.

---

## 57. `getSelectedRegionId()`

```java
@Nullable
public String getSelectedRegionId()
```

Public read accessor for `selectedRegionId`, used by the list-row widgets/controller to know which region the user highlighted. Returns `null` when the project has no regions or when the state failed to load.

---

## 58. `onSelectionChange()`

```java
public void onSelectionChange(LvcManifest.Region entry)
```

The `ISelectionListener` callback invoked by `WidgetLvcProjectSubRegionList` when a row is selected; it stores `entry.id()` in `selectedRegionId` and does nothing else, so no disk access or re-layout happens on selection. It assumes a non-null entry, which holds because the superclass only reports actual selections.
