# GuiLvcProjectEditor

> **Software Detailed Documentation:** [GuiLvcProjectEditor_SDD.md](./GuiLvcProjectEditor_SDD.md)  
> **Source File:** [GuiLvcProjectEditor.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcProjectEditor.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcProjectEditor (Constructor)](#guilvcprojecteditor-constructor)
- [initGui](#initgui)
- [createListWidget](#createlistwidget)
- [getBrowserWidth](#getbrowserwidth)
- [getBrowserHeight](#getbrowserheight)
- [drawContents](#drawcontents)
- [onMouseClicked](#onmouseclicked)
- [drawTitle](#drawtitle)
- [drawHoveredWidget](#drawhoveredwidget)
- [getRenderedScreenTitle](#getrenderedscreentitle)
- [getScreenTitleMaxWidth](#getscreentitlemaxwidth)
- [refreshState](#refreshstate)
- [ensureSelectedRegionExists](#ensureselectedregionexists)
- [createTopButtons](#createtopbuttons)
- [createWrappedButton](#createwrappedbutton)
- [createManualOriginButton](#createmanualoriginbutton)
- [createOriginEditor](#createorigineditor)
- [createBottomButtons](#createbottombuttons)
- [createRightAlignedBottomButton](#createrightalignedbottombutton)
- [createButton (default width)](#createbutton-default-width)
- [createButton (explicit width)](#createbutton-explicit-width)
- [drawProjectInfo](#drawprojectinfo)
- [drawSubRegionLabel](#drawsubregionlabel)
- [drawEmptySubRegionMessage](#drawemptysubregionmessage)
- [drawStatus](#drawstatus)
- [openProjectManager](#openprojectmanager)
- [openLitematicaMenu](#openlitematicamenu)
- [updatePlacementOrigin](#updateplacementorigin)
- [setOriginToPlayer](#setorigintoplayer)
- [setSavedStatus](#setsavedstatus)
- [clearStatus](#clearstatus)
- [setErrorStatus](#seterrorstatus)
- [getBottomButtonY](#getbottombuttony)
- [getTopControlsMaxX](#gettopcontrolsmaxx)
- [worldOriginFitsProjectRow](#worldoriginfitsprojectrow)
- [getCoordinateGroupY](#getcoordinategroupy)
- [getOriginGroupX](#getorigingroupx)
- [getCoordinateGroupsBottomY](#getcoordinategroupsbottomy)
- [getSubRegionLabelY](#getsubregionlabely)
- [getSubRegionListY](#getsubregionlisty)
- [getBottomNavigationButtonWidth](#getbottomnavigationbuttonwidth)
- [getBottomNavigationWidth](#getbottomnavigationwidth)
- [getProjectNameFieldWidth](#getprojectnamefieldwidth)
- [getProjectNameFieldBaseWidth](#getprojectnamefieldbasewidth)
- [getProjectNameTargetRightX](#getprojectnametargetrightx)
- [getLeftControlsRightForOrigin](#getleftcontrolsrightfororigin)
- [getActionButtonGroupWidth](#getactionbuttongroupwidth)
- [getSelectionButtonGroupWidth](#getselectionbuttongroupwidth)
- [getButtonWidth](#getbuttonwidth)
- [getProjectNameLabelY](#getprojectnamelabely)
- [getProjectNameFieldY](#getprojectnamefieldy)
- [getActionButtonY](#getactionbuttony)
- [getSelectedRegionId](#getselectedregionid)
- [onSelectionChange](#onselectionchange)
- [See Also](#see-also)


## Usage

`GuiLvcProjectEditor` is the in-game screen that shows a single Gitmatica project: it reloads the project state from disk, lists the project's sub-regions with a searchable selection list, shows the project name, exposes the placement origin through a `WidgetLvcBlockPosEditor`, and offers navigation back to `GuiLvcProjectManager` or the plain Litematica main menu. It is constructed by `GuiLvcProjectController` (the `PROJECT_EDITOR` action) and by `LvcSchematicPlacementRowActions`, always with the repository directory and project name, and then opened through `GuiBase.openGui`; the constructor performs no disk I/O, so the actual load happens in `initGui()`, which also re-runs whenever the screen is reopened. The origin coordinate widget calls back into `updatePlacementOrigin`, so the caller must have an active Gitmatica placement loaded or the save throws `LvcUserActionException`. All work runs on the client render thread — the class owns no task scheduler and reads/writes the repository synchronously.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcProjectEditor.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `MARGIN` (`int`)  -  Literal `10`; outer screen margin used by the list position, title, status line and bottom row.
- `SUB_REGION_LIST_X` (`int`)  -  `MARGIN - 2`, i.e. `8`; left edge the list widget is moved to in `initGui()`.
- `TOP_BUTTON_X` (`int`)  -  `LEFT - 9`; left edge of the top selection/action button columns (`LEFT` is inherited from `GuiBase`).
- `FORM_X` (`int`)  -  `TOP_BUTTON_X + 3`; left edge of the project-name label and read-only field.
- `TOP_Y` (`int`)  -  Literal `24`; y of the first button row, of the title column and of the failure message drawn when no state could be loaded.
- `BUTTON_HEIGHT` (`int`)  -  Literal `20`; height of every created `ButtonGeneric` and vertical step for wrapped rows.
- `BUTTON_GROUP_GAP` (`int`)  -  Literal `4`; horizontal gap between neighbouring buttons and between bottom navigation buttons.
- `TEXT_FIELD_HEIGHT` (`int`)  -  Literal `16`; height of the outlined project-name box.
- `COORDINATE_TOP_Y` (`int`)  -  `TOP - 5`; y of the origin editor when it can share the project-name row.
- `COORDINATE_GROUP_WIDTH` (`int`)  -  Literal `168`; width passed to `WidgetLvcBlockPosEditor`.
- `COORDINATE_GROUP_LEFT_GAP` (`int`)  -  Literal `16`; horizontal gap between the left control column and the origin group.
- `TITLE_COLUMN_GAP` (`int`)  -  Literal `8`; smallest gap left between the ellipsized title and the origin group.
- `TITLE_TOOLTIP_MAX_WIDTH` (`int`)  -  Literal `220`; upper bound for the wrapped title tooltip width.
- `TITLE_TOOLTIP_SCREEN_PADDING` (`int`)  -  Literal `32`; subtracted from the scaled window width to keep the tooltip on screen.
- `PROJECT_NAME_FIELD_WIDTH` (`int`)  -  Literal `286`; preferred maximum for the project-name field.
- `PROJECT_NAME_TOP_GAP` (`int`)  -  Literal `4`; gap between the first button row and the project-name label.
- `ACTION_BUTTON_TOP_GAP` (`int`)  -  Literal `4`; gap between the project-name field and the action button row.
- `STATUS_COLOR` (`int`)  -  Literal `0xFFAAAAAA`; neutral grey for informational text and hints.
- `ERROR_COLOR` (`int`)  -  Literal `0xFFFF5555`; colour applied by `setErrorStatus`.
- `SUCCESS_COLOR` (`int`)  -  Literal `0xFF55FF55`; colour applied by `setSavedStatus`.
- `INPUT_FILL_COLOR` (`int`)  -  Literal `0xE0000000`; fill colour of the outlined project-name box.
- `INPUT_OUTLINE_COLOR` (`int`)  -  Literal `0xFF808080`; outline colour of that box.
- `READ_ONLY_TEXT_COLOR` (`int`)  -  Literal `0xFFFFFFFF`; colour of the project name drawn inside the box.
- `repositoryDirectory` (`Path`)  -  Final repository root; passed to `LvcSemanticProjectEditor` for every read and origin write.
- `projectName` (`String`)  -  Current project name; seeded from the constructor, then replaced by `LvcProjectEditorState.projectName()` on each successful `refreshState()` and used in the screen title and when opening the project manager.
- `state` (`@Nullable LvcProjectEditorState`)  -  Last successfully loaded snapshot (`projectName`, `placementOrigin`, `regions`); `null` before the first load, after a failed load, and the single switch that hides all project content.
- `originEditor` (`@Nullable WidgetLvcBlockPosEditor`)  -  Coordinate widget created by `createOriginEditor()`; cleared at the start of every `initGui()` and re-created only when `state` is non-null.
- `selectedRegionId` (`@Nullable String`)  -  Id of the selected sub-region; preserved across `refreshState()` while the region still exists, otherwise reset to the first region's id or `null`.
- `statusText` (`String`)  -  Message drawn under the sub-region list, or as the whole body when `state` is `null`; starts as `""`.
- `statusColor` (`int`)  -  ARGB colour of `statusText`; `STATUS_COLOR` when neutral, `SUCCESS_COLOR` or `ERROR_COLOR` after the corresponding setters.

---

## GuiLvcProjectEditor (Constructor)

### Signature
```java
public GuiLvcProjectEditor(Path repositoryDirectory, String projectName)
```

### Description
Stores the repository directory and project name, seeds the inherited `title` with the translation of `gitmatica.gui.title.lvc_project_editor` formatted with `LvcReference.MOD_VERSION` and `projectName`, and passes `MARGIN, TOP_Y + 128` as a provisional list origin to `GuiListBase`. No state is read here; the real list position is set in `initGui()` via `setListPosition`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root of the project; must be readable by `LvcSemanticProjectEditor.readState` for the screen to show content. |
| `projectName` | `String` | Display name used in the title until a successful state load replaces it; also forwarded to `GuiLvcProjectManager`. |

### Returns
`GuiLvcProjectEditor` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Rebuilds the whole screen: clears `originEditor`, calls `refreshState()`, moves the list to `SUB_REGION_LIST_X`/`getSubRegionListY()`, then calls `super.initGui()` (which creates the list widget through `createListWidget`). When the state loaded, it adds the top button rows and the origin editor; the bottom navigation buttons are always added. Re-invoked from `setOriginToPlayer()` so the coordinate fields pick up the new origin.

### Parameters
None.

### Returns
`void`

---

## createListWidget

### Signature
```java
protected WidgetLvcProjectSubRegionList createListWidget(int listX, int listY)
```

### Description
Builds the sub-region list with the state's regions (or `List.of()` when `state` is `null`), sized by `getBrowserWidth()`/`getBrowserHeight()`. The same instance is passed as both the owning editor and the `ISelectionListener`, so list selection arrives back through `onSelectionChange`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `listX` | `int` | Left edge supplied by `GuiListBase`, derived from the list position set in `initGui()`. |
| `listY` | `int` | Top edge of the list. |

### Returns
`WidgetLvcProjectSubRegionList` for the current state.

---

## getBrowserWidth

### Signature
```java
protected int getBrowserWidth()
```

### Description
Returns `Math.max(120, screenWidth - SUB_REGION_LIST_X - MARGIN)`, so the list spans from its left offset to the right margin and never collapses below 120 pixels.

### Parameters
None.

### Returns
`int` list width in scaled pixels.

---

## getBrowserHeight

### Signature
```java
protected int getBrowserHeight()
```

### Description
Returns `Math.max(44, getBottomButtonY() - getSubRegionListY() - 8)`, reserving the bottom navigation row and the gap above it.

### Parameters
None.

### Returns
`int` list height in scaled pixels.

---

## drawContents

### Signature
```java
public void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
With `state == null` it draws only `statusText` (ellipsized to `getScreenWidth() - MARGIN * 2`, in `statusColor`) at `MARGIN, TOP_Y` and returns, so no project chrome and no list appear. Otherwise it draws the project info block, the bold sub-region label, the "no sub-regions" hint, delegates to `super.drawContents` for the list, and finally draws the status line.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context forwarded to every draw helper. |
| `mouseX` | `int` | Scaled cursor x. |
| `mouseY` | `int` | Scaled cursor y. |
| `partialTicks` | `float` | Frame interpolation factor passed to the superclass. |

### Returns
`void`

---

## onMouseClicked

### Signature
```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

### Description
Forwards the click to `originEditor.blurIfOutside(click)` when that widget exists, so a click anywhere else defocuses the coordinate text fields, then returns the superclass result.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Click position and button. |
| `doubleClick` | `boolean` | Whether the click is part of a double click. |

### Returns
`boolean` — `true` when a widget or button consumed the click.

---

## drawTitle

### Signature
```java
protected void drawTitle(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Draws the ellipsized screen title at `LEFT, TOP` in white. It deliberately does not call `super.drawTitle`, so the full title is never rendered past the available column width; the full text is instead offered as a tooltip by `drawHoveredWidget`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `mouseX` | `int` | Unused; kept for the override contract. |
| `mouseY` | `int` | Unused; kept for the override contract. |
| `partialTicks` | `float` | Unused; kept for the override contract. |

### Returns
`void`

---

## drawHoveredWidget

### Signature
```java
protected void drawHoveredWidget(GuiContext ctx, int mouseX, int mouseY)
```

### Description
Calls the superclass first so buttons and the origin widget keep their own hover rendering. Then, when the rendered (ellipsized) title differs from the full title and the cursor is inside the title rectangle, it draws the full title as wrapped hover text using `RenderUtils.drawHoverText`, at most `TITLE_TOOLTIP_MAX_WIDTH` wide and clamped to `scaledWindowWidth - TITLE_TOOLTIP_SCREEN_PADDING` (never below 80).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `mouseX` | `int` | Scaled cursor x. |
| `mouseY` | `int` | Scaled cursor y. |

### Returns
`void`

---

## getRenderedScreenTitle

### Signature
```java
private String getRenderedScreenTitle()
```

### Description
Returns the full title passed through `LvcGuiText.ellipsizeToWidth` with `getScreenTitleMaxWidth()` and this screen's `getStringWidth` as the measuring function.

### Parameters
None.

### Returns
`String` — the title as it can be drawn, possibly shortened with `...`.

---

## getScreenTitleMaxWidth

### Signature
```java
private int getScreenTitleMaxWidth()
```

### Description
Starts from `screenWidth - LEFT - MARGIN`. When a state is loaded and the origin group fits on the project row, it is further limited to `getOriginGroupX() - LEFT - TITLE_COLUMN_GAP` so the title never runs under the coordinate widget, and the result is clamped to at least 0.

### Parameters
None.

### Returns
`int` available title width in scaled pixels.

---

## refreshState

### Signature
```java
private void refreshState()
```

### Description
Calls `LvcSemanticProjectEditor.readState(repositoryDirectory)`, stores the result in `state`, adopts `state.projectName()` into `projectName`, rebuilds the translated title, restores the selection through `ensureSelectedRegionExists()`, and logs the loaded region count and placement origin via `LvcDiagnostics.debug`. Any `Exception` (unreadable or invalid repository, user-action errors) sets `state` to `null`, calls `setErrorStatus(e.getMessage())` and logs with `LvcDiagnostics.warn`; the screen then renders only the error text.

### Parameters
None.

### Returns
`void`

---

## ensureSelectedRegionExists

### Signature
```java
private void ensureSelectedRegionExists()
```

### Description
Keeps `selectedRegionId` if it still matches a region id in the new state; otherwise selects the first region's id, or `null` when the project has no regions (and immediately when `state` is `null`).

### Parameters
None.

### Returns
`void`

---

## createTopButtons

### Signature
```java
private void createTopButtons()
```

### Description
Adds the two top rows through `createWrappedButton`. The first row at `TOP_Y` holds `CHANGE_SELECTION_MODE` and `CHANGE_CORNER_MODE` (max x `getTopControlsMaxX()`); the second row at `getActionButtonY()` holds `NEW_SUB_REGION`, `SAVE_VERSION` and the disabled manual-origin on/off button (max x `screenWidth - MARGIN`). Only the origin and navigation controls end up enabled — `ButtonType.isEnabled()` returns `false` for the selection, new-sub-region, save-version and analyze-area types.

### Parameters
None.

### Returns
`void`

---

## createWrappedButton

### Signature
```java
private int createWrappedButton(int x, int y, int minX, int maxX, ButtonType type)
```

### Description
Computes `width = getStringWidth(type.getDisplayName()) + 10` and, if `x` has already moved past `minX` and the button would overflow `maxX`, wraps it to `minX` on a new row `BUTTON_HEIGHT + 2` lower. It then creates the button and returns the x coordinate immediately after it (the start x plus the created width).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Candidate left edge for this button. |
| `y` | `int` | Current row y. |
| `minX` | `int` | Left edge used after a wrap and compared against `x`. |
| `maxX` | `int` | Right edge that must not be exceeded. |
| `type` | `ButtonType` | Button identity, used for the label, enabled flag and listener. |

### Returns
`int` — x coordinate where the next button in the row can start.

---

## createManualOriginButton

### Signature
```java
private void createManualOriginButton(int x, int y)
```

### Description
Creates a `ButtonOnOff` labelled with `gitmatica.gui.button.lvc_project_editor.manual_origin` in the off state, immediately disables it, and registers a `ButtonListener` for `MANUAL_ORIGIN`. The control exists to show that manual origin editing is locked — the origin follows the Litematica tracking overlay, so the listener (were it reachable) only reports `gitmatica.message.lvc_project_editor.metadata_locked`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge of the button. |
| `y` | `int` | Row y of the button. |

### Returns
`void`

---

## createOriginEditor

### Signature
```java
private void createOriginEditor()
```

### Description
Adds a `WidgetLvcBlockPosEditor` at `getOriginGroupX()`/`getCoordinateGroupY()` with `COORDINATE_GROUP_WIDTH`, the `gitmatica.gui.label.lvc_project_editor.placement_origin` label, the `SET_ORIGIN_TO_PLAYER` button label, `state.placementOrigin()` as the initial value, `updatePlacementOrigin` as the accepted-value callback, an invalid-number callback that calls `setErrorStatus` with `gitmatica.error.lvc_project_editor.invalid_integer`, and `setOriginToPlayer` as the move-to-player action. It dereferences `state`, so it must only be called after a successful `refreshState()` (as `initGui()` does).

### Parameters
None.

### Returns
`void`

---

## createBottomButtons

### Signature
```java
private void createBottomButtons()
```

### Description
Adds the `ANALYZE_AREA` button at `MARGIN` (disabled) and right-aligns `LITEMATICA_MENU` at `screenWidth - MARGIN` with `PROJECT_MANAGER` placed one button gap to its left. Both right-hand buttons use `getBottomNavigationButtonWidth` for their width.

### Parameters
None.

### Returns
`void`

---

## createRightAlignedBottomButton

### Signature
```java
private int createRightAlignedBottomButton(int rightX, ButtonType type)
```

### Description
Creates a bottom button whose right edge sits at `rightX` by using `rightX - width` as its left edge, then returns the width so the caller can position the next button to its left.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `rightX` | `int` | Desired right edge in scaled pixels. |
| `type` | `ButtonType` | Which bottom action to create. |

### Returns
`int` — width of the created button.

---

## createButton (default width)

### Signature
```java
private int createButton(int x, int y, ButtonType type)
```

### Description
Convenience overload that delegates to `createButton(x, y, -1, type)`, letting `ButtonGeneric` size the button from its label.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge. |
| `y` | `int` | Row y. |
| `type` | `ButtonType` | Button identity. |

### Returns
`int` — the created button's width.

---

## createButton (explicit width)

### Signature
```java
private int createButton(int x, int y, int width, ButtonType type)
```

### Description
Creates a `ButtonGeneric` of `BUTTON_HEIGHT` with the type's display name, applies `type.isEnabled()`, and registers a new `ButtonListener(this, type)`; returns `button.getWidth()` so callers can chain positions. A `width` of `-1` means auto-size.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge. |
| `y` | `int` | Row y. |
| `width` | `int` | Explicit width, or `-1` to derive it from the label. |
| `type` | `ButtonType` | Button identity that supplies label, enabled state and dispatch. |

### Returns
`int` — the created button's width.

---

## drawProjectInfo

### Signature
```java
private void drawProjectInfo(GuiContext ctx)
```

### Description
Draws the `gitmatica.gui.label.lvc_project_editor.project_name` label at `FORM_X`/`getProjectNameLabelY()`, then an outlined box (`INPUT_FILL_COLOR` / `INPUT_OUTLINE_COLOR`) at `getProjectNameFieldY()` with `getProjectNameFieldWidth()` and `TEXT_FIELD_HEIGHT`, and finally the ellipsized project name in `READ_ONLY_TEXT_COLOR` inside it. The name is read-only: the box is painted, not a text field, so renaming does not happen from this screen.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |

### Returns
`void`

---

## drawSubRegionLabel

### Signature
```java
private void drawSubRegionLabel(GuiContext ctx)
```

### Description
Draws the bold `gitmatica.gui.label.lvc_project_editor.sub_regions` label with the region count (drawn as `"0"` if `state` is somehow `null`) at `MARGIN`/`getSubRegionLabelY()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |

### Returns
`void`

---

## drawEmptySubRegionMessage

### Signature
```java
private void drawEmptySubRegionMessage(GuiContext ctx)
```

### Description
When a state is loaded and its region list is empty, draws `gitmatica.gui.label.lvc_project_editor.no_sub_regions` at `MARGIN + 6` and `getSubRegionListY() + 24` in `STATUS_COLOR`; otherwise draws nothing.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |

### Returns
`void`

---

## drawStatus

### Signature
```java
private void drawStatus(GuiContext ctx)
```

### Description
When `statusText` is not blank, draws it ellipsized at `MARGIN`/`getBottomButtonY() + 6` in `statusColor`. The available width is the screen width minus the two bottom navigation buttons, three margins and the width of `litematica.gui.button.area_editor.analyze_area`, floored at 40 so the text always has room.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |

### Returns
`void`

---

## openProjectManager

### Signature
```java
private void openProjectManager()
```

### Description
Opens `new GuiLvcProjectManager(repositoryDirectory, projectName)` through `GuiBase.openGui`, replacing this screen.

### Parameters
None.

### Returns
`void`

---

## openLitematicaMenu

### Signature
```java
private void openLitematicaMenu()
```

### Description
Opens a fresh `GuiMainMenu` from Litematica through `GuiBase.openGui`, leaving the Gitmatica screens entirely.

### Parameters
None.

### Returns
`void`

---

## updatePlacementOrigin

### Signature
```java
private boolean updatePlacementOrigin(BlockPos origin)
```

### Description
Returns `false` immediately when no state is loaded. Otherwise it calls `LvcSemanticProjectEditor.updatePlacementOrigin(repositoryDirectory, origin)` — which moves the Litematica tracking overlay and throws `LvcUserActionException` when no Gitmatica placement is loaded — then re-reads the state, clears the status line, logs the accepted origin with `LvcDiagnostics.debug`, and returns `true`. Exceptions are caught and reported through `setErrorStatus(e.getMessage())`, returning `false` so the widget keeps the freshly typed value unconfirmed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `origin` | `BlockPos` | New placement origin in world coordinates, produced by the coordinate widget. |

### Returns
`boolean` — `true` when the origin was persisted, `false` when no state is loaded or the write failed.

---

## setOriginToPlayer

### Signature
```java
private void setOriginToPlayer()
```

### Description
Reads `Minecraft.getInstance()`, then reports `gitmatica.error.lvc_project.no_player` or `gitmatica.error.lvc_project.no_world` as an error message when the client player or level is absent. Otherwise it takes `PositionUtils.getEntityBlockPos(player)`, calls `LvcSemanticProjectEditor.updatePlacementOrigin`, clears the status and calls `initGui()` so the coordinate widget is rebuilt around the new origin; failures surface as `gitmatica.error.lvc_project_editor.save_failed` with the exception message.

### Parameters
None.

### Returns
`void`

---

## setSavedStatus

### Signature
```java
private void setSavedStatus(String key)
```

### Description
Sets `statusText` to `StringUtils.translate(key)` and switches `statusColor` to `SUCCESS_COLOR`. It is referenced by the `MANUAL_ORIGIN` button case to show `gitmatica.message.lvc_project_editor.metadata_locked`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `key` | `String` | Translation key of the success message; no formatting arguments are applied. |

### Returns
`void`

---

## clearStatus

### Signature
```java
private void clearStatus()
```

### Description
Resets `statusText` to `""` and `statusColor` back to `STATUS_COLOR`, hiding the status line.

### Parameters
None.

### Returns
`void`

---

## setErrorStatus

### Signature
```java
private void setErrorStatus(@Nullable String message)
```

### Description
Sets `statusText` to the given message, or to the translation of `gitmatica.error.lvc_project_editor.unknown_error` when the message is `null` or blank, and sets `statusColor` to `ERROR_COLOR`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `message` | `@Nullable String` | Raw error text, usually `Throwable.getMessage()`; may be `null`. |

### Returns
`void`

---

## getBottomButtonY

### Signature
```java
private int getBottomButtonY()
```

### Description
Returns `getScreenHeight() - 24`, the y of the bottom navigation row and of the status line offset.

### Parameters
None.

### Returns
`int` bottom row y in scaled pixels.

---

## getTopControlsMaxX

### Signature
```java
private int getTopControlsMaxX()
```

### Description
Returns `getScreenWidth() - MARGIN`, the right limit used when wrapping the selection-mode button row.

### Parameters
None.

### Returns
`int` right limit in scaled pixels.

---

## worldOriginFitsProjectRow

### Signature
```java
private boolean worldOriginFitsProjectRow()
```

### Description
Decides the layout mode for the origin editor: it returns `true` when `getLeftControlsRightForOrigin(getProjectNameFieldBaseWidth()) + COORDINATE_GROUP_LEFT_GAP + COORDINATE_GROUP_WIDTH + MARGIN` still fits within the screen width, meaning the origin group can sit on the project-name row instead of below the action row.

### Parameters
None.

### Returns
`boolean` — `true` when the origin group fits next to the left controls.

---

## getCoordinateGroupY

### Signature
```java
private int getCoordinateGroupY()
```

### Description
Returns `COORDINATE_TOP_Y` when `worldOriginFitsProjectRow()` is `true`, otherwise `getActionButtonY() + BUTTON_HEIGHT + 8`, placing the origin editor below the action button row.

### Parameters
None.

### Returns
`int` y of the origin editor.

---

## getOriginGroupX

### Signature
```java
private int getOriginGroupX()
```

### Description
Returns `FORM_X` when the origin group does not fit on the project row, otherwise `getLeftControlsRightForOrigin(getProjectNameFieldWidth()) + COORDINATE_GROUP_LEFT_GAP` so it sits to the right of the widest left control.

### Parameters
None.

### Returns
`int` x of the origin editor.

---

## getCoordinateGroupsBottomY

### Signature
```java
private int getCoordinateGroupsBottomY()
```

### Description
Returns `getCoordinateGroupY() + WidgetLvcBlockPosEditor.DEFAULT_HEIGHT` (`96`), the bottom edge of the origin editor used to keep the sub-region label clear of it.

### Parameters
None.

### Returns
`int` bottom y of the origin editor.

---

## getSubRegionLabelY

### Signature
```java
private int getSubRegionLabelY()
```

### Description
Returns the larger of the two y candidates, `getActionButtonY() + BUTTON_HEIGHT + 8` and `getCoordinateGroupsBottomY() + 12` (i.e. whichever sits lower on screen), so the label clears both the action buttons and the origin editor in either layout mode.

### Parameters
None.

### Returns
`int` y of the sub-region label.

---

## getSubRegionListY

### Signature
```java
private int getSubRegionListY()
```

### Description
Returns `getSubRegionLabelY() + 9`, the y where the sub-region list starts and where the empty-list hint is offset from.

### Parameters
None.

### Returns
`int` y of the list widget.

---

## getBottomNavigationButtonWidth

### Signature
```java
private int getBottomNavigationButtonWidth(ButtonType type)
```

### Description
Returns `getStringWidth(type.getDisplayName()) + 20`, giving the bottom navigation buttons extra padding on each side.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `ButtonType` | Bottom action whose label is measured. |

### Returns
`int` button width in scaled pixels.

---

## getBottomNavigationWidth

### Signature
```java
private int getBottomNavigationWidth()
```

### Description
Returns the combined width of the `PROJECT_MANAGER` and `LITEMATICA_MENU` buttons plus one `BUTTON_GROUP_GAP`, used to reserve room for them when measuring the status line.

### Parameters
None.

### Returns
`int` total width of the bottom-right navigation group.

---

## getProjectNameFieldWidth

### Signature
```java
private int getProjectNameFieldWidth()
```

### Description
Starts from `getProjectNameFieldBaseWidth()`. When the origin group does not share the project row, that base width is returned unchanged; otherwise the width is clamped so the box ends before the origin group (`availableRight - FORM_X`), with a floor of 140.

### Parameters
None.

### Returns
`int` project-name box width in scaled pixels.

---

## getProjectNameFieldBaseWidth

### Signature
```java
private int getProjectNameFieldBaseWidth()
```

### Description
Returns `min(min(PROJECT_NAME_FIELD_WIDTH, max(80, getProjectNameTargetRightX() - FORM_X)), max(80, screenWidth - FORM_X - MARGIN))` — the preferred width, a floor of 80, capped by the screen, and capped at `286`.

### Parameters
None.

### Returns
`int` base field width.

---

## getProjectNameTargetRightX

### Signature
```java
private int getProjectNameTargetRightX()
```

### Description
Returns `TOP_BUTTON_X` plus the widths of `NEW_SUB_REGION`, one gap, `SAVE_VERSION`, one gap and half of `MANUAL_ORIGIN` — the right edge where the read-only name box visually ends under the action row.

### Parameters
None.

### Returns
`int` target right edge of the name box.

---

## getLeftControlsRightForOrigin

### Signature
```java
private int getLeftControlsRightForOrigin(int projectNameFieldWidth)
```

### Description
Computes the right edge of the left control column as the maximum of `FORM_X + projectNameFieldWidth`, `TOP_BUTTON_X + getActionButtonGroupWidth()` and `TOP_BUTTON_X + getSelectionButtonGroupWidth()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectNameFieldWidth` | `int` | Field width to account for, either the base or the effective one. |

### Returns
`int` right edge used to place and to fit the origin group.

---

## getActionButtonGroupWidth

### Signature
```java
private int getActionButtonGroupWidth()
```

### Description
Returns the summed width of `NEW_SUB_REGION`, `SAVE_VERSION` and `MANUAL_ORIGIN` with two `BUTTON_GROUP_GAP`s between them.

### Parameters
None.

### Returns
`int` width of the action button group.

---

## getSelectionButtonGroupWidth

### Signature
```java
private int getSelectionButtonGroupWidth()
```

### Description
Returns the summed width of `CHANGE_SELECTION_MODE` and `CHANGE_CORNER_MODE` plus one `BUTTON_GROUP_GAP`.

### Parameters
None.

### Returns
`int` width of the selection-mode button group.

---

## getButtonWidth

### Signature
```java
private int getButtonWidth(ButtonType type)
```

### Description
Returns `getStringWidth(type.getDisplayName()) + 10`, matching the width `createWrappedButton` gives each wrapped button, so the layout arithmetic in the forward references agrees with the buttons actually created.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `ButtonType` | Button whose label is measured. |

### Returns
`int` width of that button in scaled pixels.

---

## getProjectNameLabelY

### Signature
```java
private int getProjectNameLabelY()
```

### Description
Returns `TOP_Y + BUTTON_HEIGHT + PROJECT_NAME_TOP_GAP`, the y of the project-name label below the first button row.

### Parameters
None.

### Returns
`int` label y in scaled pixels.

---

## getProjectNameFieldY

### Signature
```java
private int getProjectNameFieldY()
```

### Description
Returns `getProjectNameLabelY() + 13`, leaving room for the label line before the outlined box starts.

### Parameters
None.

### Returns
`int` y of the project-name box.

---

## getActionButtonY

### Signature
```java
private int getActionButtonY()
```

### Description
Returns `getProjectNameFieldY() + TEXT_FIELD_HEIGHT + ACTION_BUTTON_TOP_GAP`, the y of the second (action) button row; also used as the anchor that keeps the origin group and label clear of the controls when they stack.

### Parameters
None.

### Returns
`int` y of the action button row.

---

## getSelectedRegionId

### Signature
```java
@Nullable
public String getSelectedRegionId()
```

### Description
Exposes the currently selected sub-region id so the list widgets and the project controller can read the selection without reaching into the GUI's private state.

### Parameters
None.

### Returns
`@Nullable String` — the selected region id, or `null` when the project has no regions or no state was loaded.

---

## onSelectionChange

### Signature
```java
public void onSelectionChange(LvcManifest.Region entry)
```

### Description
Selection callback from the sub-region list: stores `entry.id()` in `selectedRegionId`. The entry is expected to be non-null, since the superclass only reports an actual selection.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `LvcManifest.Region` | Newly selected region entry; must be non-null. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GuiLvcProjectEditor_SDD.md](./GuiLvcProjectEditor_SDD.md)
