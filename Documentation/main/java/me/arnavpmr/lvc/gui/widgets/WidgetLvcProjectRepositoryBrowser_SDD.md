# WidgetLvcProjectRepositoryBrowser — Software Detailed Design

> **API Documentation:** [WidgetLvcProjectRepositoryBrowser.md](./WidgetLvcProjectRepositoryBrowser.md)  
> **Source File:** [WidgetLvcProjectRepositoryBrowser.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectRepositoryBrowser.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `getRootDirectory()`](#6-getrootdirectory)
- [7. `getFileFilter()`](#7-getfilefilter)
- [8. `getBrowserWidthForTotalWidth()`](#8-getbrowserwidthfortotalwidth)
- [9. `getBrowserPanelWidthForTotalWidth()`](#9-getbrowserpanelwidthfortotalwidth)
- [10. `clearProjectSelection()`](#10-clearprojectselection)
- [11. `onMouseClicked()`](#11-onmouseclicked)
- [12. `onMouseDragged()`](#12-onmousedragged)
- [13. `onMouseReleased()`](#13-onmousereleased)
- [14. `drawContents()`](#14-drawcontents)
- [15. `drawBrowserContents()`](#15-drawbrowsercontents)
- [16. `hasScrollableEntries()`](#16-hasscrollableentries)
- [17. `isMouseOverScrollbar()`](#17-ismouseoverscrollbar)
- [18. `scrollToMouseY()`](#18-scrolltomousey)
- [19. `getScrollbarX()`](#19-getscrollbarx)
- [20. `getScrollbarY()`](#20-getscrollbary)
- [21. `getScrollbarHeight()`](#21-getscrollbarheight)
- [22. `getEntriesTotalHeight()`](#22-getentriestotalheight)
- [23. `getUsableEntriesHeight()`](#23-getusableentriesheight)
- [24. `getBrowserEntryVisualX()`](#24-getbrowserentryvisualx)
- [25. `getBrowserEntryVisualWidth()`](#25-getbrowserentryvisualwidth)
- [26. `refreshBrowserEntries()`](#26-refreshbrowserentries)
- [27. `getSubDirectories()`](#27-getsubdirectories)
- [28. `createListEntryWidget()`](#28-createlistentrywidget)
- [29. `onSelectionChange()`](#29-onselectionchange)
- [30. `drawAdditionalContents()`](#30-drawadditionalcontents)
- [31. `drawSelectedProjectInfo()`](#31-drawselectedprojectinfo)
- [32. `getInfoWidthForTotalWidth()`](#32-getinfowidthfortotalwidth)
- [33. `formatOrigin()`](#33-formatorigin)
- [34. `reposDirectory()`](#34-reposdirectory)
- [35. `gameDirectory()`](#35-gamedirectory)
- [36. `defaultDirectory()`](#36-defaultdirectory)
- [37. `ensureCurrentDirectoryInsideProjectRoot()`](#37-ensurecurrentdirectoryinsideprojectroot)
- [38. `ensureDirectoryExists()`](#38-ensuredirectoryexists)
- [39. `WidgetLvcProjectEntry()`](#39-widgetlvcprojectentry)
- [40. `getDisplayName()` (WidgetLvcProjectEntry)](#40-getdisplayname-widgetlvcprojectentry)
- [41. `accept()` (VisibleDirectoryFilter)](#41-accept-visibledirectoryfilter)


## Usage

The widget is created by `GuiLvcProjectBrowser.createListWidget` while the Project Manager screen builds its elements, and it lives exactly as long as that screen's widget list (the screen calls `reCreateGuiElements` after deletes and creates, which discards and rebuilds the widget). Construction, listing, rendering and event handling all happen on the Minecraft client thread; the only expensive work is the JGit summarization triggered from `onSelectionChange`, which runs synchronously on that thread and is memoized by `LvcProjectCatalog`. The widget is never reused across screens and has no shutdown step.

---

## 1. Overview

`WidgetLvcProjectRepositoryBrowser` specializes maliLib's `WidgetFileBrowserBase` for one directory layout: every child of `<game directory>/gitmatica-projects` (resolved through `LvcProjectPaths.reposDirectory`) that contains a `.git` folder and passes `LvcProjectCatalog.isProjectRepository` is presented as a single selectable row, while ordinary directories stay browsable. Because the entries are emitted as `DirectoryEntryType.FILE` but are physically directories, the browser shows projects without descending into them, and `getSubDirectories` additionally refuses to navigate into a project repository. The widget also replaces the base class's rendering and mouse handling with a version that owns its scrollbar geometry (8 px bar inset 9 px from the browser panel's right edge) and paints a metadata panel to the right of the list, so a screen can show the selected project's name, version count and tracked origin without a second widget.

Collaborators are narrow: `DataManager.getDirectoryCache()` supplies and persists the per-context current directory, `LvcProjectPaths` computes the root, `LvcProjectCatalog` classifies and summarizes repositories, `LvcProject`/`LvcProjectSummary` carry the selection data, `RenderUtils`/`GuiContext` draw, `StringUtils` translates the info labels, and `LvcDiagnostics` records every swallowed I/O failure at debug (or warn, for a missing root). The invariants are: the current directory never escapes the repository root, only non-hidden directories are listed, a project repository is never entered, and `selectedProject`/`selectedSummary` are non-null only while a `FILE` entry is selected.

Nested types:

- `WidgetLvcProjectEntry` (`private static class`, extends `WidgetDirectoryEntry`)  -  the row widget produced by `createListEntryWidget`; overrides `getDisplayName` and otherwise relies on the base row behavior.
- `VisibleDirectoryFilter` (`private static class`, implements `DirectoryStream.Filter<Path>`)  -  accepts existing directories whose name does not start with `.`; shared by the listing and the subdirectory navigation.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcProjectRepositoryBrowser.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectRepositoryBrowser.java
skinparam packageStyle rectangle

rectangle "WidgetLvcProjectRepositoryBrowser.java" <<FileLevel>> as file_WidgetLvcProjectRepositoryBrowser {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcProjectRepositoryBrowser {
    component "WidgetLvcProjectRepositoryBrowser.java::<b>WidgetLvcProjectEntry()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcProjectRepositoryBrowser.java::<b>WidgetLvcProjectRepositoryBrowser()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcProjectRepositoryBrowser.java::<b>accept()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcProjectRepositoryBrowser.java::<b>clearProjectSelection()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcProjectRepositoryBrowser.java::<b>createListEntryWidget()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcProjectRepositoryBrowser.java::<b>defaultDirectory()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcProjectRepositoryBrowser.java::<b>drawAdditionalContents()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcProjectRepositoryBrowser.java::<b>drawBrowserContents()</b>" <<FunctionLevel>> as m_8
    component "WidgetLvcProjectRepositoryBrowser.java::<b>drawContents()</b>" <<FunctionLevel>> as m_9
    component "WidgetLvcProjectRepositoryBrowser.java::<b>drawSelectedProjectInfo()</b>" <<FunctionLevel>> as m_10
    component "WidgetLvcProjectRepositoryBrowser.java::<b>ensureCurrentDirectoryInsideProjectRoot()</b>" <<FunctionLevel>> as m_11
    component "WidgetLvcProjectRepositoryBrowser.java::<b>ensureDirectoryExists()</b>" <<FunctionLevel>> as m_12
    component "WidgetLvcProjectRepositoryBrowser.java::<b>formatOrigin()</b>" <<FunctionLevel>> as m_13
    component "WidgetLvcProjectRepositoryBrowser.java::<b>gameDirectory()</b>" <<FunctionLevel>> as m_14
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getBrowserEntryVisualWidth()</b>" <<FunctionLevel>> as m_15
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getBrowserEntryVisualX()</b>" <<FunctionLevel>> as m_16
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getBrowserPanelWidthForTotalWidth()</b>" <<FunctionLevel>> as m_17
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getBrowserWidthForTotalWidth()</b>" <<FunctionLevel>> as m_18
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getDisplayName()</b>" <<FunctionLevel>> as m_19
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getEntriesTotalHeight()</b>" <<FunctionLevel>> as m_20
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getFileFilter()</b>" <<FunctionLevel>> as m_21
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getInfoWidthForTotalWidth()</b>" <<FunctionLevel>> as m_22
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getRootDirectory()</b>" <<FunctionLevel>> as m_23
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getScrollbarHeight()</b>" <<FunctionLevel>> as m_24
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getScrollbarX()</b>" <<FunctionLevel>> as m_25
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getScrollbarY()</b>" <<FunctionLevel>> as m_26
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getSubDirectories()</b>" <<FunctionLevel>> as m_27
    component "WidgetLvcProjectRepositoryBrowser.java::<b>getUsableEntriesHeight()</b>" <<FunctionLevel>> as m_28
    component "WidgetLvcProjectRepositoryBrowser.java::<b>hasScrollableEntries()</b>" <<FunctionLevel>> as m_29
    component "WidgetLvcProjectRepositoryBrowser.java::<b>isMouseOverScrollbar()</b>" <<FunctionLevel>> as m_30
    component "WidgetLvcProjectRepositoryBrowser.java::<b>onMouseClicked()</b>" <<FunctionLevel>> as m_31
    component "WidgetLvcProjectRepositoryBrowser.java::<b>onMouseDragged()</b>" <<FunctionLevel>> as m_32
    component "WidgetLvcProjectRepositoryBrowser.java::<b>onMouseReleased()</b>" <<FunctionLevel>> as m_33
    component "WidgetLvcProjectRepositoryBrowser.java::<b>onSelectionChange()</b>" <<FunctionLevel>> as m_34
    component "WidgetLvcProjectRepositoryBrowser.java::<b>refreshBrowserEntries()</b>" <<FunctionLevel>> as m_35
    component "WidgetLvcProjectRepositoryBrowser.java::<b>reposDirectory()</b>" <<FunctionLevel>> as m_36
    component "WidgetLvcProjectRepositoryBrowser.java::<b>scrollToMouseY()</b>" <<FunctionLevel>> as m_37
  }
}

cloud "LvcProject()" as ext_14
cloud "canSelectAt()" as ext_12
cloud "clamp()" as ext_18
cloud "clear()" as ext_16
cloud "contains()" as ext_1
cloud "debug()" as ext_10
cloud "getInstance()" as ext_8
cloud "getMaxValue()" as ext_17
cloud "getValue()" as ext_4
cloud "isMouseOver()" as ext_3
cloud "isProjectRepository()" as ext_9
cloud "normalize()" as ext_6
cloud "onMouseClickedSearchBar()" as ext_11
cloud "origin()" as ext_5
cloud "render()" as ext_2
cloud "setValue()" as ext_19
cloud "summarize()" as ext_15
cloud "type()" as ext_13
cloud "warn()" as ext_7

m_2 <--> m_6
m_2 --> m_11
m_4 --> m_34
m_5 --> m_1
m_5 <--> m_15
m_6 <--> m_36
m_6 --> m_12
m_7 --> m_10
m_8 <--> m_29
m_8 --> ext_1
m_8 --> ext_2
m_8 --> ext_3
m_8 <--> m_24
m_8 <--> m_20
m_8 <--> m_25
m_8 --> ext_4
m_9 --> m_8
m_9 --> m_7
m_10 <--> m_22
m_10 --> ext_5
m_10 <--> m_13
m_11 <--> m_36
m_11 --> ext_6
m_12 --> ext_7
m_14 --> ext_8
m_17 <--> m_22
m_18 <--> m_17
m_19 <--> m_19
m_23 <--> m_36
m_27 --> ext_9
m_27 --> ext_10
m_29 <--> m_20
m_29 <--> m_28
m_30 <--> m_29
m_30 <--> m_25
m_30 <--> m_26
m_30 <--> m_24
m_31 <--> m_30
m_31 --> m_37
m_31 --> ext_11
m_31 <--> m_16
m_31 <--> m_15
m_31 --> ext_3
m_31 --> ext_12
m_31 <--> m_31
m_32 --> m_37
m_32 <--> m_32
m_33 <--> m_33
m_34 --> ext_13
m_34 --> ext_14
m_34 --> ext_15
m_34 --> ext_10
m_34 --> m_34
m_35 --> ext_16
m_35 --> ext_9
m_35 --> ext_10
m_36 <--> m_36
m_36 <--> m_14
m_37 --> ext_17
m_37 <--> m_24
m_37 <--> m_20
m_37 --> ext_18
m_37 <--> m_26
m_37 --> ext_4
m_37 --> ext_19
@enduml
```

PlantUML sources: [light theme](WidgetLvcProjectRepositoryBrowser_decomposition_light.puml) · [dark theme](WidgetLvcProjectRepositoryBrowser_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import me.arnavpmr.lvc.project.LvcProjectPaths;
import me.arnavpmr.lvc.project.LvcProjectCatalog;
import me.arnavpmr.lvc.project.LvcProjectSummary;
import me.arnavpmr.lvc.project.LvcProject;
import java.io.IOException;
import java.nio.file.DirectoryStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import javax.annotation.Nullable;
import net.minecraft.client.Minecraft;
import net.minecraft.client.input.MouseButtonEvent;
import net.minecraft.core.BlockPos;
import me.arnavpmr.lvc.LvcDiagnostics;
import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.gui.Icons;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.interfaces.ISelectionListener;
import fi.dy.masa.malilib.gui.widgets.WidgetDirectoryEntry;
import fi.dy.masa.malilib.gui.widgets.WidgetFileBrowserBase;
import fi.dy.masa.malilib.gui.widgets.WidgetFileBrowserBase.DirectoryEntry;
import fi.dy.masa.malilib.gui.widgets.WidgetFileBrowserBase.DirectoryEntryType;
import fi.dy.masa.malilib.gui.widgets.WidgetBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- Project model and catalog  -  `LvcProjectPaths` (repository root), `LvcProjectCatalog` (`isProjectRepository`, `summarize`), `LvcProjectSummary` (name, version count, origin), `LvcProject` (name plus directory).
- File system  -  `IOException`, `DirectoryStream`, `Files`, `Path`, `ArrayList`, `Collections`, `List`: scanning the current directory, collecting and sorting entries, reporting scan failures.
- Nullability  -  `javax.annotation.Nullable` on the selection fields, the selection callback, the info-panel arguments and the origin.
- Minecraft client  -  `Minecraft` for the game directory, `MouseButtonEvent` for input, `BlockPos` for the tracked origin.
- Litematica / maliLib  -  `DataManager` (shared directory cache), `Icons` (`Icons.DUMMY` passed to the base browser), `GuiBase` (white/reset text escapes), `ISelectionListener`, `WidgetDirectoryEntry`, `WidgetFileBrowserBase` with its nested `DirectoryEntry` and `DirectoryEntryType`, `WidgetBase` (hovered-widget type), `GuiContext`, `RenderUtils` (outlined boxes), `StringUtils` (translations).
- Diagnostics  -  `LvcDiagnostics` for swallowed `IOException`s (`debug`) and root-creation failures (`warn`).

---

## 3. Class Declaration

```java
public class WidgetLvcProjectRepositoryBrowser extends WidgetFileBrowserBase implements ISelectionListener<DirectoryEntry>
{
```

The class is non-final and public: `GuiLvcProjectBrowser` instantiates it, and `drawSelectedProjectInfo` is left `protected` as an extension point. Extending `WidgetFileBrowserBase` reuses the Litematica directory cache, the entry-widget lifecycle, the search bar and the scrollbar object; implementing `ISelectionListener<DirectoryEntry>` is what lets the constructor register the widget as its own listener (`setSelectionListener(this)`) and re-broadcast selections to the caller's listener. The nested classes are private because the row widget and the directory filter are implementation details.

---

## 4. Instance Fields

```java
private static final String BROWSER_CONTEXT;
private static final int INFO_WIDTH;
private static final int SCROLLBAR_WIDTH;
private static final int SCROLLBAR_RIGHT_OFFSET;
private final ISelectionListener<DirectoryEntry> selectionListener;
protected final int infoWidth;
@Nullable private LvcProject selectedProject;
@Nullable private LvcProjectSummary selectedSummary;
private boolean draggingScrollbar;
```

| Field | Type | Description |
|-------|------|-------------|
| `BROWSER_CONTEXT` | `String` | Cache context key `"lvc_project_repositories"`; passed to the base browser and reused by `ensureCurrentDirectoryInsideProjectRoot` to rewrite the cached directory. |
| `INFO_WIDTH` | `int` | Upper bound (`170`) for the info panel width; consumed by `getInfoWidthForTotalWidth` and copied into `infoWidth`. |
| `SCROLLBAR_WIDTH` | `int` | Drawn and hit-tested scrollbar width (`8`). |
| `SCROLLBAR_RIGHT_OFFSET` | `int` | Offset (`9`) from the browser panel's right edge to the scrollbar's left edge. |
| `selectionListener` | `ISelectionListener<DirectoryEntry>` | Caller's listener, assigned once in the constructor and invoked from `clearProjectSelection` and `onSelectionChange`; never null in normal use. |
| `infoWidth` | `int` | `protected final` mirror of `INFO_WIDTH` for subclasses; written in the constructor, never read by this class (drawing uses the static `getInfoWidthForTotalWidth(this.totalWidth)`). |
| `selectedProject` | `@Nullable LvcProject` | Selection projection built in `onSelectionChange` for `FILE` entries; reset to `null` by `clearProjectSelection` and at the start of every selection change. |
| `selectedSummary` | `@Nullable LvcProjectSummary` | Result of `LvcProjectCatalog.summarize` for `selectedProject`; `null` when no project is selected or when summarization failed. |
| `draggingScrollbar` | `boolean` | Set by `onMouseClicked` on a left press over the bar, cleared by `onMouseReleased`/`drawBrowserContents`; makes `onMouseDragged` track the cursor. |

---

## 5. Constructor

```java
public WidgetLvcProjectRepositoryBrowser(int x, int y, int width, int height, ISelectionListener<DirectoryEntry> selectionListener)
```

The `super(...)` call passes the given bounds, `DataManager.getDirectoryCache()`, `BROWSER_CONTEXT`, the result of `defaultDirectory()` (which creates the repository root on first use), a `null` selection listener and `Icons.DUMMY`; because `defaultDirectory()` only touches static state, it is safe that it runs before this class's field initializers. The constructor then sets the inherited `browserEntryHeight` to `14`, stores `infoWidth = INFO_WIDTH`, calls `ensureCurrentDirectoryInsideProjectRoot()` to pull a stale cached directory back under the root, and finally installs `this` as the browser's selection listener so `onSelectionChange` fires before the caller's listener sees the entry.

---

## 6. `getRootDirectory()`

```java
protected Path getRootDirectory()
```

Returns `reposDirectory()` on every call, so the root follows the current Minecraft game directory instead of a value cached at construction. The base class consumes it in `currentDirectoryIsRoot()`, `switchToRootDirectory()`, `switchToParentDirectory()` and in the `WidgetDirectoryNavigation` it builds, so the project area is the hard boundary of navigation. `LvcProjectPaths.reposDirectory` only resolves and normalizes `gitmatica-projects`, so the method performs no I/O and cannot fail.

---

## 7. `getFileFilter()`

```java
protected FileFilter getFileFilter()
```

Returns `new FileFilter()`, the base class's default filter, whose `accept` keeps only regular files whose names do not start with `.`. The override is required because `getFileFilter()` is abstract, but the filter never influences this widget's listing: `refreshBrowserEntries` replaces the base listing pipeline and scans with `VisibleDirectoryFilter`, and `getSubDirectories` does the same, so the regular-file-only rule cannot hide the project repositories, which are directories presented as `FILE` entries. Returning a new instance on every call keeps filter state from being shared with the base class.

---

## 8. `getBrowserWidthForTotalWidth()`

```java
protected int getBrowserWidthForTotalWidth(int width)
```

Forwards to `getBrowserPanelWidthForTotalWidth(width)` so the base class lays out the browser column with the same width the info panel reserves. This override is what keeps row widths, the scrollbar position and the info panel from overlapping; `GuiLvcProjectBrowser` uses the same static formula to align its button rows and metadata panel, so the two sides cannot drift apart.

---

## 9. `getBrowserPanelWidthForTotalWidth()`

```java
public static int getBrowserPanelWidthForTotalWidth(int width)
```

Implements `Math.max(14, width - 6 - getInfoWidthForTotalWidth(width))`: 6 px cover the panel padding and outline, and the info panel gets the rest of the reserve from `getInfoWidthForTotalWidth`. The `max(14, ...)` floor keeps a degenerate layout from producing a zero-width list, and the method is static and public because the owning screen calls it before the widget exists. It is also used by `getBrowserWidthForTotalWidth` so both classes agree on one formula.

---

## 10. `clearProjectSelection()`

```java
public void clearProjectSelection()
```

Nulls `selectedProject` and `selectedSummary`, calls the base class's `clearSelection()` and then invokes `selectionListener.onSelectionChange(null)` directly rather than through `onSelectionChange`; the direct call guarantees the caller is notified even though the cached fields were already reset. `GuiLvcProjectBrowser`'s delete flow calls this before refreshing the entries, which is why the info panel disappears immediately after a successful delete. The method is safe to call when nothing is selected.

---

## 11. `onMouseClicked()`

```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

The method handles three regions in order. First, a left press (`click.input() == 0`) inside the bar rectangle returned by `isMouseOverScrollbar` jumps the thumb to the cursor through `scrollToMouseY`, sets `draggingScrollbar = true` and returns `true`, so a scrollbar click never reaches a row. Second, `onMouseClickedSearchBar(click, doubleClick)` gets the chance to consume the press for the search field. Third, it computes `relativeY` from the click position relative to `browserEntriesStartY + browserEntriesOffsetY`, checks that the click lies within `[getBrowserEntryVisualX(), getBrowserEntryVisualX() + getBrowserEntryVisualWidth())`, and walks `listWidgets`; for the row under the cursor it recomputes the list index, calls `onEntryClicked(this.listContents.get(entryIndex), entryIndex)` only when `canSelectAt(click)` and the index is in range, and returns the row widget's own `onMouseClicked`. The method intentionally bypasses `WidgetFileBrowserBase`'s click handling to install the custom scrollbar behaviour, and returns `false` for clicks outside every region so the screen can still handle them.

---

## 12. `onMouseDragged()`

```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

While `draggingScrollbar` is set, the method feeds `click.y()` to `scrollToMouseY` and returns `true`, which keeps the drag from being interpreted as a row drag or text selection and makes the thumb follow the cursor. In every other case the call is delegated to `WidgetFileBrowserBase.onMouseDragged` with the drag amounts unchanged, so the base class's multi-select and scrolling behaviour is preserved.

---

## 13. `onMouseReleased()`

```java
public boolean onMouseReleased(MouseButtonEvent click)
```

On a left-button release, an active scrollbar drag is ended by clearing `draggingScrollbar` and setting `handled = true`; the base class's `onMouseReleased` is invoked afterwards (the `||` evaluates the super call first) so the base bookkeeping always runs. The return value is `true` when either the base class consumed the release or the drag state was reset, allowing the screen to treat the event as consumed. When no drag is active the method is a pure pass-through.

---

## 14. `drawContents()`

```java
public void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Reimplements the frame instead of extending the base implementation: it draws the browser panel with `RenderUtils.drawOutlinedBox(ctx, posX, posY, browserWidth, browserHeight, 0xB0000000, COLOR_HORIZONTAL_BAR)`, then calls `drawBrowserContents` for the rows/scrollbar/search bar, then `drawAdditionalContents` for the info panel. Not calling `super.drawContents` replaces the base background drawing with this single outlined box, and the search bar is rendered inside `drawBrowserContents` as part of the same pass. The inherited `COLOR_HORIZONTAL_BAR` constant supplies the outline colour.

---

## 15. `drawBrowserContents()`

```java
private void drawBrowserContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

The render loop walks `listWidgets`, resolves `isSelected` either from `selectedEntries.contains(entry)` when `allowMultiSelection` is on or from `entry.equals(getLastSelectedEntry())` otherwise, calls `widget.render(ctx, mouseX, mouseY, isSelected)` and remembers the widget under the cursor as `hovered`. If `hasScrollableEntries()` is true it computes the track (`getScrollbarHeight()`, `Math.max(getEntriesTotalHeight(), scrollbarHeight)`, `getScrollbarX()`, `getScrollbarY()`) and renders `scrollBar` with `SCROLLBAR_WIDTH`; when `scrollBar.getValue()` differs from `lastScrollbarPosition` it stores the new value and calls `reCreateListEntryWidgets()`, which is what keeps the visible rows in sync with the thumb without rebuilding them every frame. Otherwise it clears `scrollBar.setIsDragging(false)` and `draggingScrollbar`, so a list that stops overflowing cannot keep a stale drag. Finally the search bar is rendered when present, promoted to `hovered` if no row is hovered, and the result is stored in `hoveredWidget`.

---

## 16. `hasScrollableEntries()`

```java
private boolean hasScrollableEntries()
```

Compares `getEntriesTotalHeight()` with `getUsableEntriesHeight()`. The result controls whether the scrollbar is drawn and whether `isMouseOverScrollbar` accepts input, so a list that fits never shows a bar and never intercepts clicks in that strip. It depends on the base class's entry offset, meaning the value can change after a resize without any list refresh.

---

## 17. `isMouseOverScrollbar()`

```java
private boolean isMouseOverScrollbar(int mouseX, int mouseY)
```

Returns `true` only when `hasScrollableEntries()` is true and both coordinates fall inside `[getScrollbarX(), getScrollbarX() + SCROLLBAR_WIDTH)` and `[getScrollbarY(), getScrollbarY() + getScrollbarHeight())`. The `hasScrollableEntries` term is evaluated first, so the method needs no separate guard for negative or zero track heights. Because the bar sits inside the browser panel, the test cannot match a click in the info panel.

---

## 18. `scrollToMouseY()`

```java
private void scrollToMouseY(int mouseY)
```

The method derives the thumb geometry from the same numbers used for rendering: `slideHeight = getScrollbarHeight() - 2`, `totalHeight = Math.max(getEntriesTotalHeight(), getScrollbarHeight())`, `thumbHeight = (int) (Math.min(1.0F, slideHeight / (float) totalHeight) * slideHeight)` and `travel = slideHeight - thumbHeight`. It returns without side effects when `scrollBar.getMaxValue() <= 0` or `travel <= 0` (the thumb fills the track, so there is nothing to map). Otherwise it clamps `mouseY - getScrollbarY() - 1 - thumbHeight / 2` to `[0, travel]` with `Math.clamp`, converts the offset to a scrollbar value via `Math.round(relativeY * maxScroll / (float) travel)` and, when the value changed, updates `lastScrollbarPosition` and calls `reCreateListEntryWidgets()` so the drag repaints the correct rows immediately.

---

## 19. `getScrollbarX()`

```java
private int getScrollbarX()
```

Returns `posX + browserWidth - SCROLLBAR_RIGHT_OFFSET`, i.e. the bar's left edge sits 9 px inside the browser panel's right edge. Using `browserWidth` (not the total widget width) keeps the bar out of the info panel; the same x is shared by rendering, hit-testing and `scrollToMouseY`.

---

## 20. `getScrollbarY()`

```java
private int getScrollbarY()
```

Returns `browserEntriesStartY + browserEntriesOffsetY`, the top of the entry viewport, so the track begins level with the first visible row and scrolls together with the list. It is used for both drawing and hit-testing, and `scrollToMouseY` measures its cursor offset from this value.

---

## 21. `getScrollbarHeight()`

```java
private int getScrollbarHeight()
```

Returns `browserHeight - browserEntriesOffsetY - 8`, leaving 8 px at the bottom of the panel. The result is not clamped to a minimum, which is acceptable because the consumers guard themselves: `scrollToMouseY` returns early when `travel <= 0`, and `drawBrowserContents` only renders the bar when the list actually overflows.

---

## 22. `getEntriesTotalHeight()`

```java
private int getEntriesTotalHeight()
```

Iterates `listContents` and sums `getBrowserEntryHeightFor(entry)`; with the constructor's `browserEntryHeight = 14` this is normally 14 px per row, and the result is `0` for an empty directory. No caching is involved, so the method runs once per frame for the scrollbar, again inside `hasScrollableEntries()`, and again on every scrollbar click test; that cost is negligible for the project counts a repository root holds. The total can legitimately exceed the usable height, which is exactly the overflow condition.

---

## 23. `getUsableEntriesHeight()`

```java
private int getUsableEntriesHeight()
```

Returns `browserHeight - browserPaddingY - browserEntriesOffsetY`, the vertical space the base class leaves for rows below the search bar and padding. This is the threshold `hasScrollableEntries()` compares against, so changes to the browser height or the entry offset take effect on the next frame without recalculating the list.

---

## 24. `getBrowserEntryVisualX()`

```java
private int getBrowserEntryVisualX()
```

Returns `posX + 2`, the 2 px inset used both as the row widget's x (`createListEntryWidget`) and as the left bound of the click hit-test in `onMouseClicked`. The inset keeps the selection highlight and row background inside the panel outline.

---

## 25. `getBrowserEntryVisualWidth()`

```java
private int getBrowserEntryVisualWidth()
```

Returns `Math.max(0, browserWidth - 4)`, matching the 2 px inset on both sides. The clamp prevents a negative width when the panel is collapsed by an extreme layout, which would otherwise produce invalid row geometries. It is used for the row widget width and for the right bound of the click hit-test.

---

## 26. `refreshBrowserEntries()`

```java
protected void refreshBrowserEntries()
```

The listing pipeline is: clear `listContents`; read `widgetSearchBar.getFilter()` into `filterText` (null when the base class created no search bar); create two buckets, `directories` and `projects`; and, only if `Files.isDirectory(this.currentDirectory)`, open a `DirectoryStream` through `VisibleDirectoryFilter`. For each path it takes `entry.getFileName().toString()`, skips it when `filterText != null` and `matchesFilter(name.toLowerCase(Locale.ROOT), filterText)` is false, then classifies it with `LvcProjectCatalog.isProjectRepository`: a repository becomes `new DirectoryEntry(DirectoryEntryType.FILE, currentDirectory, name, null)` in `projects`, anything else `DirectoryEntryType.DIRECTORY` in `directories`. An `IOException` from opening or iterating the stream is logged at debug level and the entries collected so far are kept, so a locked directory degrades to a partial list instead of an empty browser. After the scan both buckets are sorted with the comparable `DirectoryEntry` ordering, directories are appended before projects, and `reCreateListEntryWidgets()` rebuilds the row widgets and the scrollbar range. Emitting projects as `FILE` entries is the key design decision: it makes a repository selectable like a file while the base class's navigation treats it as something that cannot be entered, and `getSubDirectories` enforces the same rule for direct navigation.

---

## 27. `getSubDirectories()`

```java
protected List<Path> getSubDirectories(Path dir)
```

Lists `dir` through the same `VisibleDirectoryFilter` and adds every child for which `LvcProjectCatalog.isProjectRepository` returns `false`. Excluding repositories means the browser cannot descend into a project's Git working tree even when navigation is driven by the base class's `WidgetDirectoryNavigation` or restored from the directory cache, complementing the `FILE` classification used by `refreshBrowserEntries`. An `IOException` is logged at debug level and the directories collected so far are returned, so a failed scan produces an empty navigation list rather than an exception in the base class.

---

## 28. `createListEntryWidget()`

```java
protected WidgetDirectoryEntry createListEntryWidget(int x, int y, int listIndex, boolean isOdd, DirectoryEntry entry)
```

Returns `new WidgetLvcProjectEntry(x, y, getBrowserEntryVisualWidth(), getBrowserEntryHeightFor(entry), isOdd, entry, listIndex, this, this.iconProvider)`. The row therefore inherits the visual width and the height used by `getEntriesTotalHeight`, and receives the browser as its navigator plus the base class's `iconProvider`. The `listIndex` is what `onMouseClicked` later uses to map the widget back to `listContents`.

---

## 29. `onSelectionChange()`

```java
public void onSelectionChange(@Nullable DirectoryEntry entry)
```

The listener is installed by the constructor, so it fires for every selection and deselection the base browser performs. It first clears `selectedProject` and `selectedSummary`; if `entry` is non-null and `entry.type() == DirectoryEntryType.FILE`, it builds `new LvcProject(entry.name(), entry.getFullPath())` and tries `LvcProjectCatalog.summarize(selectedProject)`, catching `Exception` broadly so a missing manifest, a corrupt repository or a JGit failure is logged at debug level and merely leaves the summary null (the info panel then falls back to the project name and zero versions). The entry is forwarded to `selectionListener` last, unmodified, which is how `GuiLvcProjectBrowser` learns to rebuild its buttons. Summarization runs on the client thread and may touch disk, but `LvcProjectCatalog` caches results by manifest timestamp, overlay origin and branch-ref snapshot.

---

## 30. `drawAdditionalContents()`

```java
protected void drawAdditionalContents(GuiContext ctx, int mouseX, int mouseY)
```

The hook is called by `drawContents` after the list and exists so the info panel is drawn in the same pass as the browser. The implementation only forwards the cached fields to `drawSelectedProjectInfo(ctx, this.selectedProject, this.selectedSummary)`; it ignores the cursor coordinates. Keeping the indirection lets a subclass replace the side panel without reimplementing `drawContents`.

---

## 31. `drawSelectedProjectInfo()`

```java
protected void drawSelectedProjectInfo(GuiContext ctx, @Nullable LvcProject project,
                                       @Nullable LvcProjectSummary summary)
```

The panel geometry is derived from `getInfoWidthForTotalWidth(this.totalWidth)`: if that width is `0` or `min(100, browserHeight)` is not positive, the method returns without drawing at all. Otherwise the box is placed at `x = posX + totalWidth - effectiveInfoWidth + 4`, `y = posY + 4` and outlined with `RenderUtils.drawOutlinedBox(ctx, x - 4, y - 4, effectiveInfoWidth, infoHeight, 0xA0000000, COLOR_HORIZONTAL_BAR)`; a null `project` stops after the empty box. The content lines are drawn 12 px apart at the inherited text colour `0xFFB0B0B0`: `"Name: " + <white>name<reset>` using `gitmatica.gui.label.lvc_project_manager.project`, `gitmatica.gui.label.lvc_project_manager.versions` with the white-wrapped count, the `...origin` label, then `formatOrigin(origin, w, r)` indented 8 px. `name`, `versions` and `origin` come from the summary when it exists, otherwise from `project.name()`, `0` and `null`, so a failed summarization still renders a valid panel.

---

## 32. `getInfoWidthForTotalWidth()`

```java
private static int getInfoWidthForTotalWidth(int width)
```

Returns `0` when `width < 340`, so narrow screens show only the list, and `Math.min(INFO_WIDTH, Math.max(0, width - 150))` otherwise, reserving at least 150 px for the list column and never exceeding the 170 px `INFO_WIDTH` cap. It is static because `getBrowserPanelWidthForTotalWidth` needs it without an instance and the calculation depends only on its argument; the same `340` threshold appears in `GuiLvcProjectBrowser.shouldAnchorLitematicaMenu`, which keeps the screen's button layout consistent with the panel appearing. The function is monotonic in `width`, so resizing never toggles the panel on and off erratically.

---

## 33. `formatOrigin()`

```java
private String formatOrigin(@Nullable BlockPos origin, String w, String r)
```

Returns the `gitmatica.gui.label.lvc_project_manager.origin_unknown` translation when `origin` is null. Otherwise it formats the literal pattern `"x: %s%d%s, y: %s%d%s, z: %s%d%s"` with the white escape `w` before and the reset escape `r` after each coordinate from `BlockPos.getX()`, `getY()` and `getZ()`. The coordinate string is built here rather than through the existing `gitmatica.gui.label.lvc_project_manager.origin_coords` key, so the three numbers can be individually coloured; `w` and `r` are supplied by the caller so the method stays independent of `GuiBase`.

---

## 34. `reposDirectory()`

```java
private static Path reposDirectory()
```

Composes `LvcProjectPaths.reposDirectory(gameDirectory())`, producing `<game directory>/gitmatica-projects` (the literal `"gitmatica-projects"` comes from `LvcProjectPaths.REPOS_DIRECTORY`). The method is static because it is reached from the constructor's `super(...)` argument list, where no instance state may be touched, and it performs no I/O or validation of its own. All callers — `getRootDirectory`, `defaultDirectory` and `ensureCurrentDirectoryInsideProjectRoot` — therefore agree on one root.

---

## 35. `gameDirectory()`

```java
private static Path gameDirectory()
```

Returns `Minecraft.getInstance().gameDirectory.toPath()`. It requires an initialized `Minecraft` singleton, which holds for every GUI construction path; there is no null guard because the widget is a client-only screen component. The conversion to `Path` is what lets the rest of the class use NIO APIs instead of `java.io.File`.

---

## 36. `defaultDirectory()`

```java
private static Path defaultDirectory()
```

Resolves `reposDirectory()` and calls `ensureDirectoryExists(repos)` before returning it, so the very first open of the Project Manager creates `gitmatica-projects` instead of showing a broken browser. Because creation failures are only logged by `ensureDirectoryExists`, the method always returns the intended path and the browser simply lists nothing when the directory cannot be created. It is invoked from the constructor's `super(...)` arguments and therefore must stay static and free of instance state.

---

## 37. `ensureCurrentDirectoryInsideProjectRoot()`

```java
private void ensureCurrentDirectoryInsideProjectRoot()
```

The guard normalizes both sides to absolute paths — `reposDirectory().toAbsolutePath().normalize()` and `this.currentDirectory.toAbsolutePath().normalize()` — and compares them with `startsWith`. If the cached current directory lies outside the root (for example the cache was populated for another install or the game directory moved), it assigns `this.currentDirectory = root` and calls `DataManager.getDirectoryCache().setCurrentDirectoryForContext(BROWSER_CONTEXT, root)` so the shared cache is corrected as well and the next screen build starts at the root. It only runs once, from the constructor, after the base class has restored the cached directory. The comparison is prefix-based on normalized paths, which is what prevents a sibling directory such as `gitmatica-projects-old` from being confused with the root.

---

## 38. `ensureDirectoryExists()`

```java
private static void ensureDirectoryExists(Path dir)
```

Calls `Files.createDirectories(dir)`, which creates missing parents and is a no-op when the directory already exists. An `IOException` (permissions, read-only installation, a file occupying the path) is logged through `LvcDiagnostics.warn` and swallowed, because a missing project root must not prevent the Project Manager from opening; the browser then shows an empty list. The method deliberately does not verify that the resulting path is a directory, so the write failure surfaces later as an empty or failed directory listing.

---

## 39. `WidgetLvcProjectEntry()`

```java
private WidgetLvcProjectEntry(int x, int y, int width, int height, boolean isOdd, DirectoryEntry entry,
                              int listIndex, WidgetFileBrowserBase navigator,
                              fi.dy.masa.malilib.gui.interfaces.IFileBrowserIconProvider iconProvider)
```

The private constructor forwards all nine arguments to `WidgetDirectoryEntry` and adds no state of its own, which keeps `createListEntryWidget` the only construction site. It exists so the row class can override `getDisplayName` while reusing the base row's layout, selection highlight and click handling. Being private, it cannot be subclassed or instantiated from outside the outer class.

---

## 40. `getDisplayName()` (WidgetLvcProjectEntry)

```java
protected String getDisplayName()
```

Returns `this.entry.getDisplayName()`, so a project row is labelled with the repository directory name exactly as the base row would label it. The override is the row's label hook: `WidgetDirectoryEntry` renders its text through this protected method, so a project-specific decoration can be introduced here without touching the base class.

---

## 41. `accept()` (VisibleDirectoryFilter)

```java
public boolean accept(Path entry)
```

Accepts a path only when `Files.isDirectory(entry)` is true and `entry.getFileName().toString()` does not start with `.`. The first test excludes regular files; the second hides dot-prefixed directories such as `.git` and editor folders, so neither file entries nor hidden folders can be mistaken for a project. The filter is stateless and shared by `refreshBrowserEntries` and `getSubDirectories`, so the listing and the navigation always agree about what is visible. `Files.isDirectory` swallows its own `IOException` and returns `false`, so unreadable entries are silently skipped.
