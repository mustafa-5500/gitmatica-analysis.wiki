# GuiLvcProjectBrowser

> **Software Detailed Documentation:** [GuiLvcProjectBrowser_SDD.md](./GuiLvcProjectBrowser_SDD.md)  
> **Source File:** [GuiLvcProjectBrowser.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcProjectBrowser.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcProjectBrowser (Constructor)](#guilvcprojectbrowser-constructor)
- [getBrowserWidth](#getbrowserwidth)
- [getBrowserHeight](#getbrowserheight)
- [initGui](#initgui)
- [createElements](#createelements)
- [currentButtonTypes](#currentbuttontypes)
- [createButton](#createbutton)
- [calculateButtonRows](#calculatebuttonrows)
- [createWrappedButtonRow](#createwrappedbuttonrow)
- [getButtonWidth](#getbuttonwidth)
- [getLeftButtonMaxRightX](#getleftbuttonmaxrightx)
- [getBrowserPanelRightX](#getbrowserpanelrightx)
- [getMetadataPanelRightX](#getmetadatapanelrightx)
- [getPanelLeftX](#getpanelleftx)
- [getButtonRowLeftX](#getbuttonrowleftx)
- [getBrowserButtonRightX](#getbrowserbuttonrightx)
- [getMetadataButtonRightX](#getmetadatabuttonrightx)
- [shouldAnchorRight](#shouldanchorright)
- [shouldAnchorLitematicaMenu](#shouldanchorlitematicamenu)
- [hasButton](#hasbutton)
- [getBottomButtonY](#getbottombuttony)
- [getButtonRowsHeight](#getbuttonrowsheight)
- [reCreateGuiElements](#recreateguielements)
- [getSelectionListener](#getselectionlistener)
- [onSelectionChange](#onselectionchange)
- [createListWidget](#createlistwidget)
- [getSelectedProjectEntry](#getselectedprojectentry)
- [openSelectedProject](#openselectedproject)
- [confirmDeleteSelectedProject](#confirmdeleteselectedproject)
- [promptCreateProject](#promptcreateproject)
- [showNotImplemented](#shownotimplemented)
- [ProjectDeleter (record)](#projectdeleter-record)
- [onActionConfirmed](#onactionconfirmed)
- [onActionCancelled](#onactioncancelled)
- [ProjectCreator (record)](#projectcreator-record)
- [validateProjectName](#validateprojectname)
- [createProject](#createproject)
- [defaultDimension](#defaultdimension)
- [ButtonListener (record)](#buttonlistener-record)
- [actionPerformedWithButton](#actionperformedwithbutton)
- [ButtonListener.Type (enum)](#buttonlistenertype-enum)
- [See Also](#see-also)


## Usage

`GuiLvcProjectBrowser` is the project-catalog screen: it lists the LVC repositories under the `gitmatica-projects` directory and provides open, delete and Litematica-menu actions; the create and clone buttons are present but only report that the action is not implemented. It is constructed with no arguments by the Litematica main-menu mixin (`MixinGuiMainMenu`), by the `OPEN_PROJECT_BROWSER` hotkey handler in `LvcHotkeyActions`, and by `GuiLvcProjectController` when a project is closed; callers then hand it to `GuiBase.openGui`. The screen owns no repository state: the list widget (`WidgetLvcProjectRepositoryBrowser`) enumerates and summarizes catalog entries, while the screen only lays out the bottom button rows and forwards the selected entry to `GuiLvcProjectManager` or to the delete confirmation dialog. The constructor reads no game state, so the screen can be opened from the main menu without a loaded world; only the create-project path needs a game directory and a dimension, and it falls back to `minecraft:overworld` when no level exists.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcProjectBrowser.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcProjectBrowser.java
skinparam packageStyle rectangle

rectangle "GuiLvcProjectBrowser.java" <<FileLevel>> as file_GuiLvcProjectBrowser {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcProjectBrowser {
    component "GuiLvcProjectBrowser.java::<b>GuiLvcProjectBrowser()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcProjectBrowser.java::<b>ProjectCreator()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcProjectBrowser.java::<b>actionPerformedWithButton()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcProjectBrowser.java::<b>calculateButtonRows()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcProjectBrowser.java::<b>confirmDeleteSelectedProject()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcProjectBrowser.java::<b>createButton()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcProjectBrowser.java::<b>createElements()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcProjectBrowser.java::<b>createListWidget()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcProjectBrowser.java::<b>createProject()</b>" <<FunctionLevel>> as m_9
    component "GuiLvcProjectBrowser.java::<b>createWrappedButtonRow()</b>" <<FunctionLevel>> as m_10
    component "GuiLvcProjectBrowser.java::<b>currentButtonTypes()</b>" <<FunctionLevel>> as m_11
    component "GuiLvcProjectBrowser.java::<b>defaultDimension()</b>" <<FunctionLevel>> as m_12
    component "GuiLvcProjectBrowser.java::<b>getBottomButtonY()</b>" <<FunctionLevel>> as m_13
    component "GuiLvcProjectBrowser.java::<b>getBrowserButtonRightX()</b>" <<FunctionLevel>> as m_14
    component "GuiLvcProjectBrowser.java::<b>getBrowserHeight()</b>" <<FunctionLevel>> as m_15
    component "GuiLvcProjectBrowser.java::<b>getBrowserPanelRightX()</b>" <<FunctionLevel>> as m_16
    component "GuiLvcProjectBrowser.java::<b>getBrowserWidth()</b>" <<FunctionLevel>> as m_17
    component "GuiLvcProjectBrowser.java::<b>getButtonRowLeftX()</b>" <<FunctionLevel>> as m_18
    component "GuiLvcProjectBrowser.java::<b>getButtonRowsHeight()</b>" <<FunctionLevel>> as m_19
    component "GuiLvcProjectBrowser.java::<b>getButtonWidth()</b>" <<FunctionLevel>> as m_20
    component "GuiLvcProjectBrowser.java::<b>getLeftButtonMaxRightX()</b>" <<FunctionLevel>> as m_21
    component "GuiLvcProjectBrowser.java::<b>getMetadataButtonRightX()</b>" <<FunctionLevel>> as m_22
    component "GuiLvcProjectBrowser.java::<b>getMetadataPanelRightX()</b>" <<FunctionLevel>> as m_23
    component "GuiLvcProjectBrowser.java::<b>getPanelLeftX()</b>" <<FunctionLevel>> as m_24
    component "GuiLvcProjectBrowser.java::<b>getSelectedProjectEntry()</b>" <<FunctionLevel>> as m_25
    component "GuiLvcProjectBrowser.java::<b>getSelectionListener()</b>" <<FunctionLevel>> as m_26
    component "GuiLvcProjectBrowser.java::<b>hasButton()</b>" <<FunctionLevel>> as m_27
    component "GuiLvcProjectBrowser.java::<b>initGui()</b>" <<FunctionLevel>> as m_28
    component "GuiLvcProjectBrowser.java::<b>onActionCancelled()</b>" <<FunctionLevel>> as m_29
    component "GuiLvcProjectBrowser.java::<b>onActionConfirmed()</b>" <<FunctionLevel>> as m_30
    component "GuiLvcProjectBrowser.java::<b>onSelectionChange()</b>" <<FunctionLevel>> as m_31
    component "GuiLvcProjectBrowser.java::<b>openSelectedProject()</b>" <<FunctionLevel>> as m_32
    component "GuiLvcProjectBrowser.java::<b>promptCreateProject()</b>" <<FunctionLevel>> as m_33
    component "GuiLvcProjectBrowser.java::<b>reCreateGuiElements()</b>" <<FunctionLevel>> as m_34
    component "GuiLvcProjectBrowser.java::<b>shouldAnchorLitematicaMenu()</b>" <<FunctionLevel>> as m_35
    component "GuiLvcProjectBrowser.java::<b>shouldAnchorRight()</b>" <<FunctionLevel>> as m_36
    component "GuiLvcProjectBrowser.java::<b>showNotImplemented()</b>" <<FunctionLevel>> as m_37
    component "GuiLvcProjectBrowser.java::<b>validateProjectName()</b>" <<FunctionLevel>> as m_38
  }
}

cloud "GuiLvcProjectManager()" as ext_17
cloud "WidgetLvcProjectRepositoryBrowser()" as ext_11
cloud "addButton()" as ext_9
cloud "clearProjectSelection()" as ext_16
cloud "createEmptyProject()" as ext_5
cloud "debug()" as ext_1
cloud "deleteProject()" as ext_15
cloud "dimensionId()" as ext_8
cloud "exists()" as ext_4
cloud "getBrowserPanelWidthForTotalWidth()" as ext_13
cloud "getInstance()" as ext_3
cloud "getListY()" as ext_12
cloud "getWidth()" as ext_10
cloud "repositoryDirectory()" as ext_2
cloud "show()" as ext_6
cloud "showTaskError()" as ext_7
cloud "type()" as ext_14

m_2 <--> m_38
m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> m_9
m_2 --> ext_5
m_2 <--> m_12
m_2 --> m_34
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_3 --> m_37
m_3 --> m_32
m_3 --> m_5
m_4 <--> m_18
m_4 <--> m_21
m_4 <--> m_36
m_4 <--> m_20
m_5 <--> m_25
m_6 --> ext_9
m_6 --> ext_10
m_7 --> m_10
m_7 <--> m_13
m_7 <--> m_11
m_8 --> ext_11
m_8 <--> m_26
m_9 --> ext_5
m_9 --> ext_3
m_9 <--> m_12
m_9 --> m_34
m_9 --> ext_6
m_9 --> ext_1
m_9 --> ext_7
m_10 <--> m_18
m_10 <--> m_21
m_10 <--> m_35
m_10 <--> m_6
m_10 <--> m_22
m_10 <--> m_20
m_10 <--> m_36
m_11 <--> m_25
m_12 --> ext_3
m_12 --> ext_8
m_13 <--> m_19
m_14 <--> m_16
m_15 <--> m_13
m_15 --> ext_12
m_16 <--> m_24
m_16 --> ext_13
m_16 <--> m_17
m_18 <--> m_24
m_20 --> ext_10
m_21 <--> m_35
m_21 <--> m_22
m_21 <--> m_20
m_21 <--> m_14
m_22 <--> m_23
m_23 <--> m_24
m_23 <--> m_17
m_25 --> ext_14
m_28 <--> m_4
m_28 <--> m_11
m_28 --> m_28
m_28 --> m_7
m_30 --> ext_15
m_30 --> ext_3
m_30 --> ext_16
m_30 --> m_34
m_30 --> ext_6
m_30 --> ext_7
m_31 --> m_34
m_32 <--> m_25
m_32 --> ext_17
m_33 <--> m_2
m_34 --> m_7
m_35 <--> m_17
m_35 <--> m_27
m_36 <--> m_35
m_38 --> ext_1
m_38 <--> m_38
m_38 --> ext_2
m_38 --> ext_3
m_38 --> ext_4
@enduml
```

PlantUML sources: [light theme](GuiLvcProjectBrowser_decomposition_light.puml) · [dark theme](GuiLvcProjectBrowser_decomposition_dark.puml)

---

## Fields

- `BUTTON_HEIGHT` (`int`)  -  Height in pixels of one action-button row; literal value `20`, used by `getButtonRowsHeight` and as the per-row step in `createWrappedButtonRow`.
- `BUTTON_ROW_GAP` (`int`)  -  Vertical gap in pixels between wrapped action rows; literal value `4`.
- `BUTTON_BOTTOM_MARGIN` (`int`)  -  Margin in pixels kept between the bottom of the screen and the action rows; literal value `4`.
- `BUTTON_TEXTURE_HORIZONTAL_INSET` (`int`)  -  Horizontal inset of `2` pixels applied to button-row coordinates so the button texture edges line up with the panels.
- `bottomActionRows` (`int`)  -  Number of rows the current bottom action bar needs; initialized to `1` and recomputed from `calculateButtonRows` at the start of `initGui`. It must be current before `super.initGui()` runs because `getBrowserHeight` reads it while the base class creates the list widget.

---

## GuiLvcProjectBrowser (Constructor)

### Signature
```java
public GuiLvcProjectBrowser()
```

### Description
Initializes the `GuiListBase` skeleton with the list origin `(10, 30)`, disables the inherited title hierarchy, and sets the title to `gitmatica.gui.title.lvc_project_browser` with `LvcReference.MOD_VERSION` as its argument. No widgets or buttons are created here; `initGui` does that.

### Parameters
None.

### Returns
`GuiLvcProjectBrowser` instance.

---

## getBrowserWidth

### Signature
```java
protected int getBrowserWidth()
```

### Description
Returns `getScreenWidth() - 20`, the width of the browser plus metadata area (a 10-pixel margin on each side). It is recomputed on every call so it follows GUI rescaling.

### Parameters
None.

### Returns
`int`  -  content width in GUI pixels.

---

## getBrowserHeight

### Signature
```java
protected int getBrowserHeight()
```

### Description
Returns the space between the list origin and the bottom action rows: `getBottomButtonY() - BUTTON_ROW_GAP - getListY()`, clamped to `0` with `Math.max` so a very short window produces an empty list instead of a negative height. The result depends on `bottomActionRows`, which `initGui` updates before calling `super.initGui()`.

### Parameters
None.

### Returns
`int`  -  list height in GUI pixels, never negative.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Recomputes `bottomActionRows` from `currentButtonTypes()` first, so the base class sizes the list against the real action-row count, then calls `super.initGui()` to create the list widget and title, then `createElements()` to add the buttons. It is the only path that rebuilds the whole screen.

### Parameters
None.

### Returns
`void`

---

## createElements

### Signature
```java
private void createElements()
```

### Description
Creates the bottom action rows at `getBottomButtonY()` for the button types returned by `currentButtonTypes()`. It only adds buttons; the list widget created by `super.initGui()` is left untouched.

### Parameters
None.

### Returns
`void`

---

## currentButtonTypes

### Signature
```java
private ButtonListener.Type[] currentButtonTypes()
```

### Description
Chooses the action set from the current selection. With a selected project row it returns `CREATE_PROJECT`, `CLONE_PROJECT`, `OPEN_PROJECT`, `DELETE_PROJECT` and `LITEMATICA_MENU`; with no selection it returns only `CREATE_PROJECT`, `CLONE_PROJECT` and `LITEMATICA_MENU`, so the two project-specific buttons are absent until a row is selected.

### Parameters
None.

### Returns
`ButtonListener.Type[]`  -  new array of the button types to show, in left-to-right order.

---

## createButton

### Signature
```java
private int createButton(int x, int y, ButtonListener.Type type)
```

### Description
Creates an auto-width `ButtonGeneric` at `(x, y)` labelled with `type.translationKey`, registers it with a new `ButtonListener(type, this)`, and returns the horizontal advance `button.getWidth() + 2` used by the wrapping layout. The button is added through `addButton`, so it is cleared by `clearButtons` on the next rebuild.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | GUI x coordinate of the button's left edge. |
| `y` | `int` | GUI y coordinate of the button's top edge. |
| `type` | `ButtonListener.Type` | Button identity, used for the label and recorded in the listener. |

### Returns
`int`  -  width consumed by the button plus the 2-pixel inter-button gap.

---

## calculateButtonRows

### Signature
```java
private int calculateButtonRows(ButtonListener.Type[] types)
```

### Description
Dry-runs the wrapping algorithm used by `createWrappedButtonRow` without creating widgets and returns how many rows the left-hand buttons need. Right-anchored buttons (the Litematica menu when it is anchored) are skipped, and the `x > startX` guard prevents an oversized first button from starting an empty row.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `types` | `ButtonListener.Type[]` | Button set that will be laid out. |

### Returns
`int`  -  row count, at least `1`.

---

## createWrappedButtonRow

### Signature
```java
private void createWrappedButtonRow(int startY, ButtonListener.Type[] types)
```

### Description
Lays out the action bar. When `shouldAnchorLitematicaMenu(types)` is true, the `LITEMATICA_MENU` button is placed first, right-aligned in the metadata panel; the remaining types are then packed left to right from `getButtonRowLeftX()`, wrapping to a new row at `BUTTON_HEIGHT + BUTTON_ROW_GAP` whenever a button would cross `getLeftButtonMaxRightX(types)`. The anchored menu is the only right-aligned button.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `startY` | `int` | Y coordinate of the first row. |
| `types` | `ButtonListener.Type[]` | Button set to create, in left-to-right order. |

### Returns
`void`

---

## getButtonWidth

### Signature
```java
private int getButtonWidth(ButtonListener.Type type)
```

### Description
Measures a button label by constructing a temporary `ButtonGeneric` with the type's translation key and returning its width. It creates no registered widget, so it is safe to call while computing layout.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `ButtonListener.Type` | Button whose label should be measured. |

### Returns
`int`  -  label width of the button in GUI pixels.

---

## getLeftButtonMaxRightX

### Signature
```java
private int getLeftButtonMaxRightX(ButtonListener.Type[] types)
```

### Description
Returns the right boundary the left-hand buttons may not cross. When the Litematica menu is anchored, the boundary is the metadata panel's button edge minus the menu width and one `BUTTON_ROW_GAP`; otherwise it is the browser panel's button edge, allowing the left buttons to span the full browser-plus-metadata width.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `types` | `ButtonListener.Type[]` | Button set being laid out. |

### Returns
`int`  -  maximum right edge in GUI pixels.

---

## getBrowserPanelRightX

### Signature
```java
private int getBrowserPanelRightX()
```

### Description
Returns the right edge of the browser panel: `getPanelLeftX()` plus `WidgetLvcProjectRepositoryBrowser.getBrowserPanelWidthForTotalWidth(getBrowserWidth())`. The remainder of the content width belongs to the metadata/info panel.

### Parameters
None.

### Returns
`int`  -  browser panel right edge in GUI pixels.

---

## getMetadataPanelRightX

### Signature
```java
private int getMetadataPanelRightX()
```

### Description
Returns the right edge of the metadata panel, `getPanelLeftX() + getBrowserWidth()`, i.e. the full content width. It is the anchor edge for the right-aligned Litematica menu button.

### Parameters
None.

### Returns
`int`  -  metadata panel right edge in GUI pixels.

---

## getPanelLeftX

### Signature
```java
private int getPanelLeftX()
```

### Description
Returns `getListX()`, the x coordinate of the list widget, which is also the left edge of both panels.

### Parameters
None.

### Returns
`int`  -  panel left edge.

---

## getButtonRowLeftX

### Signature
```java
private int getButtonRowLeftX()
```

### Description
Returns `getPanelLeftX() - BUTTON_TEXTURE_HORIZONTAL_INSET`, shifting the button row two pixels left so the button texture borders align with the panel edge.

### Parameters
None.

### Returns
`int`  -  x coordinate where the first left-hand button starts.

---

## getBrowserButtonRightX

### Signature
```java
private int getBrowserButtonRightX()
```

### Description
Returns `getBrowserPanelRightX() + BUTTON_TEXTURE_HORIZONTAL_INSET`, the right boundary used for wrapping when the Litematica menu is not anchored.

### Parameters
None.

### Returns
`int`  -  right button boundary of the browser panel.

---

## getMetadataButtonRightX

### Signature
```java
private int getMetadataButtonRightX()
```

### Description
Returns `getMetadataPanelRightX() + BUTTON_TEXTURE_HORIZONTAL_INSET`, the right edge on which the anchored Litematica menu button is aligned.

### Parameters
None.

### Returns
`int`  -  right button boundary of the metadata panel.

---

## shouldAnchorRight

### Signature
```java
private boolean shouldAnchorRight(ButtonListener.Type type, ButtonListener.Type[] types)
```

### Description
Reports whether this type is the right-aligned button: true only for `LITEMATICA_MENU` when `shouldAnchorLitematicaMenu(types)` is also true. The wrapping loops use it to skip that button on the left side.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `ButtonListener.Type` | Button being considered. |
| `types` | `ButtonListener.Type[]` | Complete button set. |

### Returns
`boolean`  -  `true` when the button is anchored on the right.

---

## shouldAnchorLitematicaMenu

### Signature
```java
private boolean shouldAnchorLitematicaMenu(ButtonListener.Type[] types)
```

### Description
Anchoring only makes sense on wide layouts, so it returns `getBrowserWidth() >= 340 && hasButton(types, LITEMATICA_MENU)`. Below that threshold the Litematica menu stays in the wrapped left-hand flow.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `types` | `ButtonListener.Type[]` | Complete button set. |

### Returns
`boolean`  -  `true` when the menu exists and the content is at least 340 pixels wide.

---

## hasButton

### Signature
```java
private boolean hasButton(ButtonListener.Type[] types, ButtonListener.Type target)
```

### Description
Linear scan over the array returning `true` when an element is identical (`==`) to `target`. Used to test for the Litematica menu without duplicating the button-set logic.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `types` | `ButtonListener.Type[]` | Button set to scan. |
| `target` | `ButtonListener.Type` | Constant to look for. |

### Returns
`boolean`  -  `true` when `target` is present.

---

## getBottomButtonY

### Signature
```java
private int getBottomButtonY()
```

### Description
Returns the y coordinate of the first action row: `getScreenHeight() - BUTTON_BOTTOM_MARGIN - getButtonRowsHeight(bottomActionRows)`. With more wrapped rows the bar grows upward, keeping the bottom margin constant.

### Parameters
None.

### Returns
`int`  -  top y of the action-bar block.

---

## getButtonRowsHeight

### Signature
```java
private int getButtonRowsHeight(int rows)
```

### Description
Returns the total height of `rows` rows: `rows * BUTTON_HEIGHT + max(0, rows - 1) * BUTTON_ROW_GAP`. A row count of zero yields zero.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `rows` | `int` | Number of stacked rows. |

### Returns
`int`  -  pixel height of the stack.

---

## reCreateGuiElements

### Signature
```java
private void reCreateGuiElements()
```

### Description
Clears the registered buttons and widgets and calls `createElements()` to rebuild the action bar. The list widget is not recreated, so the current directory and selection stay in place; this is the cheap refresh used by `onSelectionChange`, `ProjectDeleter` and `ProjectCreator`.

### Parameters
None.

### Returns
`void`

---

## getSelectionListener

### Signature
```java
@Nullable
protected ISelectionListener<DirectoryEntry> getSelectionListener()
```

### Description
Returns `this`, which `GuiListBase` registers with the list widget so row selection reaches `onSelectionChange`. The `@Nullable` annotation comes from the base-class signature; this implementation never returns null.

### Parameters
None.

### Returns
`ISelectionListener<DirectoryEntry>`  -  this screen.

---

## onSelectionChange

### Signature
```java
public void onSelectionChange(@Nullable DirectoryEntry entry)
```

### Description
Called by the list widget whenever the selected row changes. The entry is ignored; the method rebuilds the action bar so `OPEN_PROJECT` and `DELETE_PROJECT` appear for a selected project and disappear when nothing is selected.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `DirectoryEntry` | Newly selected row, or null when the selection was cleared. |

### Returns
`void`

---

## createListWidget

### Signature
```java
protected WidgetLvcProjectRepositoryBrowser createListWidget(int listX, int listY)
```

### Description
Constructs `WidgetLvcProjectRepositoryBrowser` at the given position with a placeholder `100 x 100` size and this screen as the selection listener. `GuiListBase` resizes the widget to `getBrowserWidth()` by `getBrowserHeight()` after creation.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `listX` | `int` | x coordinate of the list widget. |
| `listY` | `int` | y coordinate of the list widget. |

### Returns
`WidgetLvcProjectRepositoryBrowser`  -  new catalog list widget.

---

## getSelectedProjectEntry

### Signature
```java
@Nullable
private DirectoryEntry getSelectedProjectEntry()
```

### Description
Returns the last selected list row, but only when its type is `DirectoryEntryType.FILE`; otherwise null. That check is what distinguishes a project from a navigable folder: the widget emits real directories as `DIRECTORY` entries and catalog projects as `FILE` entries, so the type encodes "project root" rather than "regular file on disk".

### Parameters
None.

### Returns
`@Nullable DirectoryEntry`  -  selected project row, or null when there is no list widget or no project is selected.

---

## openSelectedProject

### Signature
```java
private void openSelectedProject()
```

### Description
Opens `GuiLvcProjectManager` for the selected project with the entry's full path and name. With no selection it shows the `gitmatica.message.lvc_project_manager.no_project_selected` info message instead of navigating.

### Parameters
None.

### Returns
`void`

---

## confirmDeleteSelectedProject

### Signature
```java
private void confirmDeleteSelectedProject()
```

### Description
Asks for confirmation before deleting the selected project. It builds a `ProjectDeleter` for the entry and opens a 420-pixel-wide `GuiLvcConfirmAction` titled `gitmatica.gui.title.lvc_project_manager.confirm_delete_project` with message `gitmatica.gui.message.lvc_project_manager.confirm_delete_project` and the project name as argument. With no selection it shows the no-project-selected info message.

### Parameters
None.

### Returns
`void`

---

## promptCreateProject

### Signature
```java
private void promptCreateProject()
```

### Description
Opens a `GuiLvcTextInputDialog` (256 characters, title `gitmatica.gui.title.lvc_project_manager.create_project`) wired to a new `ProjectCreator`: `validateProjectName` is the dialog validator and `createProject` is the consumer run after the name is accepted. The method currently has no caller — the `CREATE_PROJECT` button reports that the action is not implemented — so this is a retained but unreachable creation path.

### Parameters
None.

### Returns
`void`

---

## showNotImplemented

### Signature
```java
private void showNotImplemented(String key)
```

### Description
Sends the given translation key as an `INFO` message through `addMessage`. Despite the name it does not throw or log; it is the placeholder used by the create and clone buttons.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `key` | `String` | Translation key to display, e.g. `gitmatica.message.lvc_project_manager.create_project_not_implemented`. |

### Returns
`void`

---

## ProjectDeleter (record)

### Signature
```java
private record ProjectDeleter(Path repositoryDirectory, String projectName, GuiLvcProjectBrowser gui) implements IConfirmationListener
```

### Description
Confirmation listener that owns the delete action. `confirmDeleteSelectedProject` creates it and passes it to `GuiLvcConfirmAction`, which calls back into it when the user confirms or cancels. It carries the resolved project path, the display name used in messages, and the browser to refresh. The canonical constructor is implicit and performs no validation.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Absolute path of the project root to delete, taken from the selected entry's `getFullPath()`. |
| `projectName` | `String` | Display name of the project, used in the success message. |
| `gui` | `GuiLvcProjectBrowser` | Screen whose list and action bar are refreshed after the delete. |

### Returns
`ProjectDeleter` record instance.

---

## onActionConfirmed

### Signature
```java
public boolean onActionConfirmed()
```

### Description
Performs the delete: it calls `LvcProjectCatalog.deleteProject` with `Minecraft.getInstance().gameDirectory.toPath()` and the recorded repository path, clears the list widget's project selection and refreshes its entries, rebuilds the action bar, and shows `gitmatica.message.lvc_project_manager.project_deleted` with the project name. `clearProjectSelection` itself triggers `onSelectionChange`, so the bar is rebuilt twice; the second rebuild is harmless. An `IOException` or `RuntimeException` is reported through `LvcGuiMessages.showTaskError(Operation.PROJECT_BROWSER, "gitmatica.error.lvc_project_manager.delete_failed", e)` and returns `false`.

### Parameters
None.

### Returns
`boolean`  -  `true` when the project was deleted, `false` when the failure was reported.

---

## onActionCancelled

### Signature
```java
public boolean onActionCancelled()
```

### Description
Does nothing and returns `false`, leaving the project, the list and the action bar untouched.

### Parameters
None.

### Returns
`boolean`  -  always `false`.

---

## ProjectCreator (record)

### Signature
```java
private record ProjectCreator(GuiLvcProjectBrowser gui)
```

### Description
Collects the two callbacks that the create-project dialog needs — the name validator and the create action — and binds them to the browser they must refresh. It is only created by `promptCreateProject`, which currently has no caller, so the record and its methods are dormant.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gui` | `GuiLvcProjectBrowser` | Screen whose list and action bar are refreshed after creation. |

### Returns
`ProjectCreator` record instance.

---

## validateProjectName

### Signature
```java
@Nullable
private String validateProjectName(String projectName)
```

### Description
Validator for the create-project dialog. A null or blank name returns the translated `gitmatica.error.lvc_project_editor.project_name_required`; otherwise it runs `LvcProjectSelectionStorage.validateProjectName` and resolves the candidate path with `LvcProjectPaths.repositoryDirectory`, returning `gitmatica.error.lvc_project_manager.project_name_used` when that path already exists. An `IllegalArgumentException` from the project-path rules is returned as its raw message (which is untranslated English), so the dialog shows either a translated key or the exception text. Every rejection is logged with `LvcDiagnostics.debug`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | Text typed into the dialog; may be null or blank. |

### Returns
`@Nullable String`  -  an error message to display, or null when the name is acceptable.

---

## createProject

### Signature
```java
private void createProject(String projectName)
```

### Description
Creates the repository synchronously on the client thread by calling `LvcSemanticProjectOperations.createEmptyProject(gameDirectory, projectName, defaultDimension())`. On success it refreshes the list widget, rebuilds the action bar and shows `gitmatica.message.lvc_project_manager.project_created` with `result.projectName()`. A `FileAlreadyExistsException` shows the project-name-used error; any other exception is routed through `LvcGuiMessages.showTaskError(Operation.PROJECT_BROWSER, "gitmatica.error.lvc_project.create_failed", e)`. Failures are also logged with `LvcDiagnostics.debug`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | Validated project name accepted by the dialog. |

### Returns
`void`

---

## defaultDimension

### Signature
```java
private String defaultDimension()
```

### Description
Returns `LvcMinecraftWorldReader.dimensionId(Minecraft.getInstance().level)` when a world is loaded, and `"minecraft:overworld"` otherwise, so a project can be created before joining a world.

### Parameters
None.

### Returns
`String`  -  dimension id stored as the new project site's dimension.

---

## ButtonListener (record)

### Signature
```java
private record ButtonListener(Type type, GuiLvcProjectBrowser gui) implements IButtonActionListener
```

### Description
Per-button action listener created by `createButton`, binding the button identity to the owning screen so `addButton` can be given a fresh listener per button. The canonical constructor is implicit and performs no validation.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `ButtonListener.Type` | Which button was created. |
| `gui` | `GuiLvcProjectBrowser` | Screen that owns the list and the dialogs. |

### Returns
`ButtonListener` record instance.

---

## actionPerformedWithButton

### Signature
```java
public void actionPerformedWithButton(ButtonBase button, int mouseButton)
```

### Description
Dispatches on the recorded type and ignores both parameters. `CREATE_PROJECT` and `CLONE_PROJECT` show their not-implemented info messages; `OPEN_PROJECT` calls `openSelectedProject`; `DELETE_PROJECT` calls `confirmDeleteSelectedProject`; `LITEMATICA_MENU` replaces the screen with a new `GuiMainMenu`. No button is repeat-guarded, so rapid clicks run the action again.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `button` | `ButtonBase` | Button that was pressed; unused. |
| `mouseButton` | `int` | Mouse button index; unused. |

### Returns
`void`

---

## ButtonListener.Type (enum)

### Signature
```java
private enum Type
```

### Description
Button identities for the action bar, each carrying the translation key used as its label: `CREATE_PROJECT` (`gitmatica.gui.button.lvc_project.create_short`), `CLONE_PROJECT` (`gitmatica.gui.button.lvc_project.clone`), `OPEN_PROJECT` (`gitmatica.gui.button.lvc_project.open_project`), `DELETE_PROJECT` (`gitmatica.gui.button.lvc_project.delete`) and `LITEMATICA_MENU` (`gitmatica.gui.button.lvc_project.litematica_menu`). The constructor stores the key in the private final `translationKey`, which `createButton` and `getButtonWidth` read directly.

### Parameters
None.

### Returns
`ButtonListener.Type`  -  constant identifying the button.

---

## See Also

- **Software Detailed Design:** [GuiLvcProjectBrowser_SDD.md](./GuiLvcProjectBrowser_SDD.md)
