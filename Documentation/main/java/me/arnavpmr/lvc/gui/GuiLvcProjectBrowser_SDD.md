# GuiLvcProjectBrowser — Software Detailed Design

> **API Documentation:** [GuiLvcProjectBrowser.md](./GuiLvcProjectBrowser.md)  
> **Source File:** [GuiLvcProjectBrowser.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcProjectBrowser.java)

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
- [9. `createElements()`](#9-createelements)
- [10. `currentButtonTypes()`](#10-currentbuttontypes)
- [11. `createButton()`](#11-createbutton)
- [12. `calculateButtonRows()`](#12-calculatebuttonrows)
- [13. `createWrappedButtonRow()`](#13-createwrappedbuttonrow)
- [14. `getButtonWidth()`](#14-getbuttonwidth)
- [15. `getLeftButtonMaxRightX()`](#15-getleftbuttonmaxrightx)
- [16. `getBrowserPanelRightX()`](#16-getbrowserpanelrightx)
- [17. `getMetadataPanelRightX()`](#17-getmetadatapanelrightx)
- [18. `getPanelLeftX()`](#18-getpanelleftx)
- [19. `getButtonRowLeftX()`](#19-getbuttonrowleftx)
- [20. `getBrowserButtonRightX()`](#20-getbrowserbuttonrightx)
- [21. `getMetadataButtonRightX()`](#21-getmetadatabuttonrightx)
- [22. `shouldAnchorRight()`](#22-shouldanchorright)
- [23. `shouldAnchorLitematicaMenu()`](#23-shouldanchorlitematicamenu)
- [24. `hasButton()`](#24-hasbutton)
- [25. `getBottomButtonY()`](#25-getbottombuttony)
- [26. `getButtonRowsHeight()`](#26-getbuttonrowsheight)
- [27. `reCreateGuiElements()`](#27-recreateguielements)
- [28. `getSelectionListener()`](#28-getselectionlistener)
- [29. `onSelectionChange()`](#29-onselectionchange)
- [30. `createListWidget()`](#30-createlistwidget)
- [31. `getSelectedProjectEntry()`](#31-getselectedprojectentry)
- [32. `openSelectedProject()`](#32-openselectedproject)
- [33. `confirmDeleteSelectedProject()`](#33-confirmdeleteselectedproject)
- [34. `promptCreateProject()`](#34-promptcreateproject)
- [35. `showNotImplemented()`](#35-shownotimplemented)
- [36. `ProjectDeleter`](#36-projectdeleter)
- [37. `onActionConfirmed()`](#37-onactionconfirmed)
- [38. `onActionCancelled()`](#38-onactioncancelled)
- [39. `ProjectCreator`](#39-projectcreator)
- [40. `validateProjectName()`](#40-validateprojectname)
- [41. `createProject()`](#41-createproject)
- [42. `defaultDimension()`](#42-defaultdimension)
- [43. `ButtonListener`](#43-buttonlistener)
- [44. `actionPerformedWithButton()`](#44-actionperformedwithbutton)
- [45. `ButtonListener.Type`](#45-buttonlistenertype)


## Usage

`GuiLvcProjectBrowser` is the client-side project catalog opened from the Litematica main menu, the `OPEN_PROJECT_BROWSER` hotkey and the project manager's close action. It inherits `GuiListBase`, so its lifecycle is the standard malilib screen lifecycle: `initGui` runs on every open and resize, and all methods execute on the client thread. The screen reads only catalog state — the list widget enumerates `gitmatica-projects`, filters out non-project directories and summarizes the selected project — and mutates the filesystem only through `ProjectDeleter` (`LvcProjectCatalog.deleteProject`) and the dormant `ProjectCreator` (`LvcSemanticProjectOperations.createEmptyProject`). No task is scheduled and no operation handle is taken, so the screen never blocks on Gitmatica's single-operation registry.

---

## 1. Overview

The class is the layout and dispatch shell around `WidgetLvcProjectRepositoryBrowser`. It owns two responsibilities: computing the wrapped bottom action bar (which changes size with the window width and with whether a project is selected) and translating a button press into either a navigation (`GuiLvcProjectManager`, `GuiMainMenu`) or a small dialog workflow (delete confirmation, create-name input). The layout helpers are arithmetic on `GuiListBase` geometry (`getScreenWidth`, `getScreenHeight`, `getListX`) apart from `getButtonWidth`, which measures a throwaway `ButtonGeneric`; together they keep the button bar aligned with the browser/metadata split computed by the widget.

Selection drives the button set: `currentButtonTypes` returns five types when `getSelectedProjectEntry` finds a project row and three otherwise, and `onSelectionChange` rebuilds the bar so the two project-specific buttons appear and disappear with the selection. The create-project path (`promptCreateProject`, `ProjectCreator`) is retained but no longer wired to the `CREATE_PROJECT` button, which now reports a not-implemented message; the clone button has no implementation at all. Deletion is the only wired mutating action, and it delegates the actual recursion, retries and ownership checks to `LvcProjectCatalog`.

Nested types:

- `ProjectDeleter` (record)  -  `(Path repositoryDirectory, String projectName, GuiLvcProjectBrowser gui)` confirmation listener that deletes a catalog project and refreshes the screen.
- `ProjectCreator` (record)  -  `(GuiLvcProjectBrowser gui)` holder for the create-project validator/consumer pair; only reachable from the currently uncalled `promptCreateProject`.
- `ButtonListener` (record)  -  `(Type type, GuiLvcProjectBrowser gui)` per-button `IButtonActionListener`.
- `ButtonListener.Type` (enum)  -  `CREATE_PROJECT`, `CLONE_PROJECT`, `OPEN_PROJECT`, `DELETE_PROJECT`, `LITEMATICA_MENU`; each constant stores its translation key.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcProjectBrowser.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.semantic.LvcSemanticProjectOperations;
import me.arnavpmr.lvc.semantic.LvcEmptyProjectResult;
import me.arnavpmr.lvc.project.LvcProjectSelectionStorage;
import me.arnavpmr.lvc.project.LvcProjectPaths;
import me.arnavpmr.lvc.project.LvcProjectCatalog;
import java.io.IOException;
import java.nio.file.FileAlreadyExistsException;
import java.nio.file.Files;
import java.nio.file.Path;
import javax.annotation.Nullable;
import net.minecraft.client.Minecraft;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcFriendlyErrors.Operation;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcProjectRepositoryBrowser;
import me.arnavpmr.lvc.LvcReference;
import fi.dy.masa.litematica.gui.GuiMainMenu;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.GuiListBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.gui.button.ButtonBase;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.button.IButtonActionListener;
import fi.dy.masa.malilib.gui.interfaces.ISelectionListener;
import fi.dy.masa.malilib.gui.widgets.WidgetDirectoryEntry;
import fi.dy.masa.malilib.gui.widgets.WidgetFileBrowserBase.DirectoryEntry;
import fi.dy.masa.malilib.gui.widgets.WidgetFileBrowserBase.DirectoryEntryType;
import fi.dy.masa.malilib.interfaces.IConfirmationListener;
import fi.dy.masa.malilib.util.StringUtils;
```

- Gitmatica project/semantic layer (`LvcSemanticProjectOperations`, `LvcEmptyProjectResult`, `LvcProjectSelectionStorage`, `LvcProjectPaths`, `LvcProjectCatalog`, `LvcMinecraftWorldReader`)  -  empty-project creation, name/path validation, catalog deletion and the default dimension id.
- Gitmatica core (`LvcDiagnostics`, `LvcFriendlyErrors.Operation`, `LvcReference`)  -  debug logging, the `PROJECT_BROWSER` friendly-error operation and the mod version shown in the title.
- Java I/O (`IOException`, `FileAlreadyExistsException`, `Files`, `Path`)  -  delete failure handling, the create-time existence check and repository paths.
- Minecraft (`Minecraft`)  -  game directory, client level and player-independent state.
- Malilib/Litematica GUI (`GuiMainMenu`, `GuiBase`, `GuiListBase`, `MessageType`, `ButtonBase`, `ButtonGeneric`, `IButtonActionListener`, `ISelectionListener`, `WidgetDirectoryEntry`, `DirectoryEntry`, `DirectoryEntryType`, `IConfirmationListener`, `StringUtils`)  -  base screen and list skeleton, buttons, selection/confirmation contracts, translated labels and the entry model.
- `WidgetLvcProjectRepositoryBrowser`  -  the concrete list widget and its panel-width calculation.
- `javax.annotation.Nullable`  -  the nullable selection listener and selected-entry accessor.

---

## 3. Class Declaration

```java
public class GuiLvcProjectBrowser extends GuiListBase<DirectoryEntry, WidgetDirectoryEntry, WidgetLvcProjectRepositoryBrowser>
        implements ISelectionListener<DirectoryEntry>
{
```

`GuiListBase` supplies the title, the list widget slot, `initGui` and button plumbing; the three type parameters bind the screen to `DirectoryEntry` rows, their `WidgetDirectoryEntry` widgets and the catalog-specific `WidgetLvcProjectRepositoryBrowser`. Implementing `ISelectionListener<DirectoryEntry>` lets the same object be returned by `getSelectionListener` and receive `onSelectionChange`. The class is public because the main-menu mixin and the hotkey handler construct it from other packages, and it is non-final because malilib screens are ordinary subclassable classes; all nested types are private.

---

## 4. Instance Fields

```java
private static final int BUTTON_HEIGHT;
private static final int BUTTON_ROW_GAP;
private static final int BUTTON_BOTTOM_MARGIN;
private static final int BUTTON_TEXTURE_HORIZONTAL_INSET;
private int bottomActionRows;
```

| Field | Type | Description |
|-------|------|-------------|
| `BUTTON_HEIGHT` | `int` | Literal `20`; the height of one button row and the vertical step between rows. |
| `BUTTON_ROW_GAP` | `int` | Literal `4`; gap between wrapped rows and between the action bar and the list. |
| `BUTTON_BOTTOM_MARGIN` | `int` | Literal `4`; distance from the screen bottom to the last row. |
| `BUTTON_TEXTURE_HORIZONTAL_INSET` | `int` | Literal `2`; horizontal inset that aligns button textures with the panel edges. |
| `bottomActionRows` | `int` | Cached row count for the current button set; starts at `1`, recomputed in `initGui` before `super.initGui()` so `getBrowserHeight` sizes the list against the final bar height. |

---

## 5. Constructor

```java
public GuiLvcProjectBrowser()
```

The constructor calls `super(10, 30)` to anchor the list at the standard malilib content origin, sets `useTitleHierarchy = false` so the screen title is not prefixed with parent titles, and assigns `title = StringUtils.translate("gitmatica.gui.title.lvc_project_browser", LvcReference.MOD_VERSION)`. It creates no widgets and reads no game state, so constructing the screen before `initGui` is safe; the first `initGui` performs the selection-dependent layout.

---

## 6. `getBrowserWidth()`

```java
protected int getBrowserWidth()
```

Returns `getScreenWidth() - 20`, leaving a 10-pixel margin on each side. This is the total width passed to `WidgetLvcProjectRepositoryBrowser.getBrowserPanelWidthForTotalWidth`, so the browser/metadata split is derived from the same number the base class uses to size the list.

---

## 7. `getBrowserHeight()`

```java
protected int getBrowserHeight()
```

Returns `Math.max(0, getBottomButtonY() - BUTTON_ROW_GAP - getListY())`. The subtraction stops the list one 4-pixel gap above the action bar, and the clamp keeps very short windows valid. Because `getBottomButtonY` reads `bottomActionRows`, this method is only correct after `initGui` has refreshed that field; `initGui` does so before calling `super.initGui()`.

---

## 8. `initGui()`

```java
public void initGui()
```

The single full rebuild path. It first caches `bottomActionRows = calculateButtonRows(currentButtonTypes())`, then delegates to `super.initGui()` (list widget, title, base buttons), then calls `createElements()` to add the action bar. Ordering matters: `GuiListBase.initGui` calls `getBrowserHeight`, which reads `bottomActionRows`, so computing the row count afterwards would size the list for the previous selection. On a selection change the cheaper `reCreateGuiElements` is used instead.

---

## 9. `createElements()`

```java
private void createElements()
```

Creates the action bar at `getBottomButtonY()` for `currentButtonTypes()`. It adds only buttons, never the list widget, which is why callers that need a list refresh call `refreshEntries` on the widget in addition to this method.

---

## 10. `currentButtonTypes()`

```java
private ButtonListener.Type[] currentButtonTypes()
```

Reads `getSelectedProjectEntry()` and returns a five-element array (`CREATE_PROJECT`, `CLONE_PROJECT`, `OPEN_PROJECT`, `DELETE_PROJECT`, `LITEMATICA_MENU`) when a project row is selected, or a three-element array (`CREATE_PROJECT`, `CLONE_PROJECT`, `LITEMATICA_MENU`) otherwise. The order is the left-to-right layout order. A fresh array is allocated on every call, so the layout helpers cannot observe a stale selection.

---

## 11. `createButton()`

```java
private int createButton(int x, int y, ButtonListener.Type type)
```

Builds `new ButtonGeneric(x, y, -1, false, type.translationKey)` (auto width, not right-aligned), registers it with `addButton` using a new `ButtonListener(type, this)`, and returns `button.getWidth() + 2`. The returned value is both the inter-button gap and the input the wrapping algorithms use to advance `x`, so label widths are measured once per created button.

---

## 12. `calculateButtonRows()`

```java
private int calculateButtonRows(ButtonListener.Type[] types)
```

A widget-free simulation of `createWrappedButtonRow`: it walks the left-hand types from `getButtonRowLeftX()`, skips any type for which `shouldAnchorRight` is true, measures each with `getButtonWidth`, and increments `rows` (resetting `x` to the start) whenever `x > startX && x + width > maxRightX`. The `x > startX` guard allows a single button wider than the available span to occupy its own row without creating an empty one. The anchored menu never contributes a row: it shares the first row and does not affect the count.

---

## 13. `createWrappedButtonRow()`

```java
private void createWrappedButtonRow(int startY, ButtonListener.Type[] types)
```

If `shouldAnchorLitematicaMenu(types)` is true, it first creates the `LITEMATICA_MENU` button right-aligned at `getMetadataButtonRightX() - getButtonWidth(menu)` on `startY`, then lays out the remaining types left to right with the same wrap test as `calculateButtonRows`, advancing `y` by `BUTTON_HEIGHT + BUTTON_ROW_GAP` per new row. The anchored menu is skipped by the loop via `shouldAnchorRight`. The two wrapping routines must stay in sync: a mismatch would clip or overlap the bottom rows.

---

## 14. `getButtonWidth()`

```java
private int getButtonWidth(ButtonListener.Type type)
```

Measures the translated label by constructing a throwaway `new ButtonGeneric(0, 0, -1, false, type.translationKey)` and returning `getWidth()`. The temporary widget is never registered, so no state is mutated; the cost is one label lookup per measurement, which is acceptable during layout.

---

## 15. `getLeftButtonMaxRightX()`

```java
private int getLeftButtonMaxRightX(ButtonListener.Type[] types)
```

Returns the right boundary for wrapped left-hand buttons: when the Litematica menu is anchored, `getMetadataButtonRightX() - getButtonWidth(LITEMATICA_MENU) - BUTTON_ROW_GAP` so the wrapped buttons stop before the fixed menu; otherwise `getBrowserButtonRightX()`, letting the buttons use the full browser-plus-metadata width.

---

## 16. `getBrowserPanelRightX()`

```java
private int getBrowserPanelRightX()
```

Computes `getPanelLeftX() + WidgetLvcProjectRepositoryBrowser.getBrowserPanelWidthForTotalWidth(getBrowserWidth())`. The widget caps the browser panel and reserves a fixed info column, so this value is the boundary between the list and the metadata panel and the wrap boundary when the menu is not anchored.

---

## 17. `getMetadataPanelRightX()`

```java
private int getMetadataPanelRightX()
```

Returns `getPanelLeftX() + getBrowserWidth()`, the outer right edge of the content area. It is only used to anchor the right-aligned Litematica menu button.

---

## 18. `getPanelLeftX()`

```java
private int getPanelLeftX()
```

Returns `getListX()` — the same origin malilib uses for the list widget — so panels and button rows share one left edge.

---

## 19. `getButtonRowLeftX()`

```java
private int getButtonRowLeftX()
```

Returns `getPanelLeftX() - BUTTON_TEXTURE_HORIZONTAL_INSET`, moving the row two pixels outward so the button texture's horizontal inset lines up with the panel edge rather than stacking on top of it.

---

## 20. `getBrowserButtonRightX()`

```java
private int getBrowserButtonRightX()
```

Returns `getBrowserPanelRightX() + BUTTON_TEXTURE_HORIZONTAL_INSET`, the mirror of the left inset for the no-anchor case.

---

## 21. `getMetadataButtonRightX()`

```java
private int getMetadataButtonRightX()
```

Returns `getMetadataPanelRightX() + BUTTON_TEXTURE_HORIZONTAL_INSET`, the right edge used to place the anchored Litematica menu.

---

## 22. `shouldAnchorRight()`

```java
private boolean shouldAnchorRight(ButtonListener.Type type, ButtonListener.Type[] types)
```

Returns `true` only for `LITEMATICA_MENU` when `shouldAnchorLitematicaMenu(types)` is true. Both the row-count simulation and the real layout call it to exclude the anchored button from the left-hand flow.

---

## 23. `shouldAnchorLitematicaMenu()`

```java
private boolean shouldAnchorLitematicaMenu(ButtonListener.Type[] types)
```

Gates the right-aligned layout on `getBrowserWidth() >= 340` and on the presence of `LITEMATICA_MENU` in `types`. The threshold is the width below which the wrapped layout is preferred; under it the menu simply participates in wrapping instead of being pinned to the metadata panel edge.

---

## 24. `hasButton()`

```java
private boolean hasButton(ButtonListener.Type[] types, ButtonListener.Type target)
```

Linear identity scan (`type == target`) over the array. It exists so the anchoring decision does not depend on a fixed array length or index, which would break if `currentButtonTypes` ever returned a different set.

---

## 25. `getBottomButtonY()`

```java
private int getBottomButtonY()
```

Returns `getScreenHeight() - BUTTON_BOTTOM_MARGIN - getButtonRowsHeight(bottomActionRows)`. The block grows upward from a fixed bottom margin, so adding a wrapped row shortens the list rather than pushing buttons off-screen; this is the intended interaction with `getBrowserHeight`.

---

## 26. `getButtonRowsHeight()`

```java
private int getButtonRowsHeight(int rows)
```

Returns `rows * BUTTON_HEIGHT + Math.max(0, rows - 1) * BUTTON_ROW_GAP`. The clamp matters because `bottomActionRows` is always at least 1 in practice but the expression stays defined for zero.

---

## 27. `reCreateGuiElements()`

```java
private void reCreateGuiElements()
```

Calls `clearButtons()`, `clearWidgets()` and then `createElements()` to re-add the action bar. It does not recreate the list widget, so the current directory, the selection and the widget's cached summary survive the rebuild; callers that changed the catalog on disk call `refreshEntries()` on the widget separately. This is the cheap path used by `onSelectionChange`, `ProjectDeleter` and `ProjectCreator`, while `initGui` remains the full rebuild.

---

## 28. `getSelectionListener()`

```java
protected ISelectionListener<DirectoryEntry> getSelectionListener()
```

Returns `this`. `GuiListBase` passes the value to `createListWidget`, which is how the widget's `onSelectionChange` reaches the screen. The base signature is `@Nullable`; this implementation is never null, so the selection callback is always installed.

---

## 29. `onSelectionChange()`

```java
public void onSelectionChange(@Nullable DirectoryEntry entry)
```

Ignores the new entry and calls `reCreateGuiElements()` so the action bar matches the new selection. It is invoked by the widget after it has updated its own selection state and summary, so the rebuilt buttons read the same `getSelectedProjectEntry` value the user sees.

---

## 30. `createListWidget()`

```java
protected WidgetLvcProjectRepositoryBrowser createListWidget(int listX, int listY)
```

Returns a new `WidgetLvcProjectRepositoryBrowser(listX, listY, 100, 100, this.getSelectionListener())`. The `100 x 100` size is a placeholder: `GuiListBase` repositions and resizes the widget to `getBrowserWidth()` by `getBrowserHeight()` immediately afterwards. The widget resolves the catalog root, its own file filter and its summary panel.

---

## 31. `getSelectedProjectEntry()`

```java
@Nullable
private DirectoryEntry getSelectedProjectEntry()
```

Returns null when `getListWidget()` is null (screen before `initGui` or after teardown), otherwise `getLastSelectedEntry()` if and only if `entry.type() == DirectoryEntryType.FILE`. The widget emits catalog projects as `FILE` entries and plain navigable directories as `DIRECTORY` entries, so this test distinguishes a project from a folder even though both exist on disk as directories.

---

## 32. `openSelectedProject()`

```java
private void openSelectedProject()
```

With a selected project, opens `new GuiLvcProjectManager(entry.getFullPath(), entry.name())` through `GuiBase.openGui`; the project manager then resolves its own repository state. Without a selection it calls `addMessage(MessageType.INFO, "gitmatica.message.lvc_project_manager.no_project_selected")` and stays on the browser. It performs no validation of the path beyond the entry type, relying on the widget's catalog filter.

---

## 33. `confirmDeleteSelectedProject()`

```java
private void confirmDeleteSelectedProject()
```

Without a selection it shows the same no-project-selected info message. Otherwise it constructs `new ProjectDeleter(entry.getFullPath(), entry.name(), this)` and opens `new GuiLvcConfirmAction(420, "gitmatica.gui.title.lvc_project_manager.confirm_delete_project", deleter, this, "gitmatica.gui.message.lvc_project_manager.confirm_delete_project", entry.name())`. The dialog is parented to the browser so cancelling returns to the catalog, and the deletion itself happens only in `ProjectDeleter.onActionConfirmed`.

---

## 34. `promptCreateProject()`

```java
private void promptCreateProject()
```

Creates `new ProjectCreator(this)` and opens `new GuiLvcTextInputDialog(256, "gitmatica.gui.title.lvc_project_manager.create_project", "", this, creator::validateProjectName, (java.util.function.Consumer<String>) creator::createProject)`. The fully qualified cast selects the `Consumer<String>` overload over the `IStringConsumerFeedback` one. This method has no caller in the current screen — `CREATE_PROJECT` goes to `showNotImplemented` — so the dialog path is unreachable; `LvcCreateProjectAction.promptFromSaveGui` is the create-project path used from the schematic save screen.

---

## 35. `showNotImplemented()`

```java
private void showNotImplemented(String key)
```

Calls `addMessage(MessageType.INFO, key)`. It is the shared body of the `CREATE_PROJECT` (`gitmatica.message.lvc_project_manager.create_project_not_implemented`) and `CLONE_PROJECT` (`gitmatica.message.lvc_project_manager.clone_project_not_implemented`) cases, so neither button opens anything or mutates state.

---

## 36. `ProjectDeleter`

```java
private record ProjectDeleter(Path repositoryDirectory, String projectName, GuiLvcProjectBrowser gui) implements IConfirmationListener
```

Value object that carries the delete request across the confirmation dialog. The implicit canonical constructor stores the three components without validation; the record implements `IConfirmationListener` so `GuiLvcConfirmAction` can invoke the two callbacks. It is only constructed by `confirmDeleteSelectedProject`, which guarantees a non-null path and name from the selected entry.

---

## 37. `onActionConfirmed()`

```java
public boolean onActionConfirmed()
```

Runs the delete inside a `try`: `LvcProjectCatalog.deleteProject(Minecraft.getInstance().gameDirectory.toPath(), this.repositoryDirectory)`. It then obtains the list widget, calls `clearProjectSelection()` (which clears the selection, the cached summary and invokes the selection listener), calls `refreshEntries()` to re-read the catalog, calls `gui.reCreateGuiElements()` so the action bar drops the open/delete buttons, and shows `gitmatica.message.lvc_project_manager.project_deleted` with `projectName` at `SUCCESS` level. `IOException` and `RuntimeException` are both caught and routed to `LvcGuiMessages.showTaskError(Operation.PROJECT_BROWSER, "gitmatica.error.lvc_project_manager.delete_failed", e)`, returning `false` so the caller knows the action did not complete.

---

## 38. `onActionCancelled()`

```java
public boolean onActionCancelled()
```

Returns `false` without touching the list, the dialog or the catalog. Cancellation therefore leaves the selection exactly as the user left it.

---

## 39. `ProjectCreator`

```java
private record ProjectCreator(GuiLvcProjectBrowser gui)
```

Binds the two callbacks needed by `GuiLvcTextInputDialog` — `validateProjectName` and `createProject` — to the browser they refresh. The record exists because the dialog takes a validator and a consumer while the flow needs shared context (the game directory and the widget); the single `gui` component is that context. It is currently only created by the uncalled `promptCreateProject`.

---

## 40. `validateProjectName()`

```java
@Nullable
private String validateProjectName(String projectName)
```

Returns the translated `gitmatica.error.lvc_project_editor.project_name_required` for a null or blank name, otherwise calls `LvcProjectSelectionStorage.validateProjectName` (which itself rejects only blank names) and resolves `LvcProjectPaths.repositoryDirectory(gameDirectory, projectName)`, returning `gitmatica.error.lvc_project_manager.project_name_used` when `Files.exists(repositoryDirectory)`. An `IllegalArgumentException` from the path rules (blank, path element, separator, control character, absolute path, escaping the projects root) is caught and its raw `getMessage()` returned as the dialog error, so those messages are untranslated. Each rejection is logged through `LvcDiagnostics.debug` with the input, the resolved path where relevant, and the error.

---

## 41. `createProject()`

```java
private void createProject(String projectName)
```

Performs creation synchronously on the client thread — file-system work included — through `LvcSemanticProjectOperations.createEmptyProject(gameDirectory, projectName, defaultDimension())`, which normalizes the name, validates it, refuses an existing directory with `FileAlreadyExistsException` and initializes the manifest and empty repository. On success it refreshes the list widget, rebuilds the action bar and shows `gitmatica.message.lvc_project_manager.project_created` with `result.projectName()`. The `FileAlreadyExistsException` case shows `gitmatica.error.lvc_project_manager.project_name_used` at `ERROR` level; any other exception is reported through `showTaskError(Operation.PROJECT_BROWSER, "gitmatica.error.lvc_project.create_failed", e)`.

---

## 42. `defaultDimension()`

```java
private String defaultDimension()
```

Returns `LvcMinecraftWorldReader.dimensionId(Minecraft.getInstance().level)` when a client level is present, otherwise the literal `"minecraft:overworld"`. The value becomes the dimension of the new project's single `main` site, so creating a project from the main menu records the overworld rather than failing for lack of a world.

---

## 43. `ButtonListener`

```java
private record ButtonListener(Type type, GuiLvcProjectBrowser gui) implements IButtonActionListener
```

Per-button listener created by `createButton` and registered with `addButton`. It carries the button identity and the owning screen so the dispatch in `actionPerformedWithButton` needs no lookup table and each button gets an independent listener object. The canonical constructor is implicit and performs no validation.

---

## 44. `actionPerformedWithButton()`

```java
public void actionPerformedWithButton(ButtonBase button, int mouseButton)
```

A five-arm switch over `type`. `CREATE_PROJECT` and `CLONE_PROJECT` call `gui.showNotImplemented` with their respective keys; `OPEN_PROJECT` calls `gui.openSelectedProject()`; `DELETE_PROJECT` calls `gui.confirmDeleteSelectedProject()`; `LITEMATICA_MENU` replaces the screen with `new GuiMainMenu()`. The method ignores the button instance and the mouse button, and it does not re-check the operation registry or the selection before dispatching, so the handlers themselves own the null-selection messages.

---

## 45. `ButtonListener.Type`

```java
private enum Type
```

Five constants, each constructed with its translation key: `CREATE_PROJECT` → `gitmatica.gui.button.lvc_project.create_short`, `CLONE_PROJECT` → `gitmatica.gui.button.lvc_project.clone`, `OPEN_PROJECT` → `gitmatica.gui.button.lvc_project.open_project`, `DELETE_PROJECT` → `gitmatica.gui.button.lvc_project.delete`, `LITEMATICA_MENU` → `gitmatica.gui.button.lvc_project.litematica_menu`. The private final `translationKey` is read by `createButton` (label), `getButtonWidth` (measurement) and indirectly by the layout helpers. Because the constants also drive the selection-dependent array in `currentButtonTypes`, adding a constant requires updating the arrays, the switch and the anchoring logic.
