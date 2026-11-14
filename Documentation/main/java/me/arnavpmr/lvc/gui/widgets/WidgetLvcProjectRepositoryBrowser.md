# WidgetLvcProjectRepositoryBrowser

> **Software Detailed Documentation:** [WidgetLvcProjectRepositoryBrowser_SDD.md](./WidgetLvcProjectRepositoryBrowser_SDD.md)  
> **Source File:** [WidgetLvcProjectRepositoryBrowser.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectRepositoryBrowser.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcProjectRepositoryBrowser (Constructor)](#widgetlvcprojectrepositorybrowser-constructor)
- [getRootDirectory](#getrootdirectory)
- [getFileFilter](#getfilefilter)
- [getBrowserWidthForTotalWidth](#getbrowserwidthfortotalwidth)
- [getBrowserPanelWidthForTotalWidth](#getbrowserpanelwidthfortotalwidth)
- [clearProjectSelection](#clearprojectselection)
- [onMouseClicked](#onmouseclicked)
- [onMouseDragged](#onmousedragged)
- [onMouseReleased](#onmousereleased)
- [drawContents](#drawcontents)
- [drawBrowserContents](#drawbrowsercontents)
- [hasScrollableEntries](#hasscrollableentries)
- [isMouseOverScrollbar](#ismouseoverscrollbar)
- [scrollToMouseY](#scrolltomousey)
- [getScrollbarX](#getscrollbarx)
- [getScrollbarY](#getscrollbary)
- [getScrollbarHeight](#getscrollbarheight)
- [getEntriesTotalHeight](#getentriestotalheight)
- [getUsableEntriesHeight](#getusableentriesheight)
- [getBrowserEntryVisualX](#getbrowserentryvisualx)
- [getBrowserEntryVisualWidth](#getbrowserentryvisualwidth)
- [refreshBrowserEntries](#refreshbrowserentries)
- [getSubDirectories](#getsubdirectories)
- [createListEntryWidget](#createlistentrywidget)
- [onSelectionChange](#onselectionchange)
- [drawAdditionalContents](#drawadditionalcontents)
- [drawSelectedProjectInfo](#drawselectedprojectinfo)
- [getInfoWidthForTotalWidth](#getinfowidthfortotalwidth)
- [formatOrigin](#formatorigin)
- [reposDirectory](#reposdirectory)
- [gameDirectory](#gamedirectory)
- [defaultDirectory](#defaultdirectory)
- [ensureCurrentDirectoryInsideProjectRoot](#ensurecurrentdirectoryinsideprojectroot)
- [ensureDirectoryExists](#ensuredirectoryexists)
- [WidgetLvcProjectEntry (Constructor)](#widgetlvcprojectentry-constructor)
- [getDisplayName (WidgetLvcProjectEntry)](#getdisplayname-widgetlvcprojectentry)
- [accept (VisibleDirectoryFilter)](#accept-visibledirectoryfilter)
- [See Also](#see-also)


## Usage

`WidgetLvcProjectRepositoryBrowser` is the project list of the Project Manager screen: a maliLib/Litematica file browser rooted at `<game directory>/gitmatica-projects` that shows each LVC project repository as a selectable row and paints the selected project's name, version count and origin in a right-hand info panel. `GuiLvcProjectBrowser.createListWidget` constructs it with the screen coordinates and the screen itself as the `ISelectionListener`, then relies on the forwarded `onSelectionChange` callbacks to rebuild its buttons; `GuiLvcProjectBrowser` also uses the static `getBrowserPanelWidthForTotalWidth` to align its panels. The widget reads the file system and summarizes the selected repository on the calling (client) thread, so the repositories directory must be reachable through `Minecraft.getInstance().gameDirectory` before construction.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcProjectRepositoryBrowser.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `BROWSER_CONTEXT` (`String`)  -  Directory-cache context key `"lvc_project_repositories"`, passed to `WidgetFileBrowserBase` and reused when the cache's current directory has to be reset.
- `INFO_WIDTH` (`int`)  -  Maximum width of the project info panel, `170`.
- `SCROLLBAR_WIDTH` (`int`)  -  Width in pixels of the custom scrollbar, `8`.
- `SCROLLBAR_RIGHT_OFFSET` (`int`)  -  Distance in pixels from the browser panel's right edge to the scrollbar, `9`.
- `selectionListener` (`ISelectionListener<DirectoryEntry>`)  -  Caller-supplied listener that receives every selection change; set from the constructor argument and never reassigned.
- `infoWidth` (`int`)  -  `protected final` copy of `INFO_WIDTH` (`170`) exposed to subclasses; assigned in the constructor and not read by this class, which computes the live width through `getInfoWidthForTotalWidth`.
- `selectedProject` (`@Nullable LvcProject`)  -  Project built from the selected `FILE` entry as `new LvcProject(entry.name(), entry.getFullPath())`; `null` when nothing is selected, when a directory entry is selected, or after `clearProjectSelection`.
- `selectedSummary` (`@Nullable LvcProjectSummary`)  -  Summary returned by `LvcProjectCatalog.summarize` for `selectedProject`; stays `null` when no project is selected or when summarization threw.
- `draggingScrollbar` (`boolean`)  -  `true` between a left-button press on the scrollbar and the matching release; drives `onMouseDragged`.

---

## WidgetLvcProjectRepositoryBrowser (Constructor)

### Signature
```java
public WidgetLvcProjectRepositoryBrowser(int x, int y, int width, int height, ISelectionListener<DirectoryEntry> selectionListener)
```

### Description
Builds the browser with `DataManager.getDirectoryCache()`, the `BROWSER_CONTEXT` cache key and `defaultDirectory()` (which also creates the repositories directory), sets the inherited row height to `14`, stores `INFO_WIDTH`, forces the current directory back inside the repository root and registers the widget as its own selection listener so selection changes pass through `onSelectionChange` before reaching `selectionListener`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Screen-space x of the widget's left edge. |
| `y` | `int` | Screen-space y of the widget's top edge. |
| `width` | `int` | Total widget width, including the info panel area; the list column is narrower (see `getBrowserPanelWidthForTotalWidth`). |
| `height` | `int` | Total widget height; also bounds the info panel and the scrollbar track. |
| `selectionListener` | `ISelectionListener<DirectoryEntry>` | Receiver of selection changes, called with `null` on deselection; expected non-null. |

### Returns
`WidgetLvcProjectRepositoryBrowser` instance.

---

## getRootDirectory

### Signature
```java
protected Path getRootDirectory()
```

### Description
Returns the repository root from `reposDirectory()`, i.e. `<game directory>/gitmatica-projects`. The base browser uses it as the root of its directory navigation widget and as the boundary in `currentDirectoryIsRoot`, `switchToRootDirectory` and `switchToParentDirectory`, so navigation cannot leave the project area.

### Parameters
None.

### Returns
`Path`  -  the repository root path; no I/O is performed to produce it.

---

## getFileFilter

### Signature
```java
protected FileFilter getFileFilter()
```

### Description
Returns a new instance of the base class's `FileFilter`, whose `accept` keeps only regular, non-hidden files. The override exists because `getFileFilter()` is abstract; this widget never relies on the filter, since `refreshBrowserEntries` and `getSubDirectories` scan with `VisibleDirectoryFilter` instead. The regular-file rule therefore cannot hide the project repositories, which are directories presented as `FILE` entries.

### Parameters
None.

### Returns
`FileFilter`  -  a new default filter accepting regular files whose names do not start with `.`.

---

## getBrowserWidthForTotalWidth

### Signature
```java
protected int getBrowserWidthForTotalWidth(int width)
```

### Description
Overrides the base class's column split so the directory list ends exactly where the info panel begins; it simply returns `getBrowserPanelWidthForTotalWidth(width)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `width` | `int` | Total widget width in pixels. |

### Returns
`int`  -  width of the list column, at least `14`.

---

## getBrowserPanelWidthForTotalWidth

### Signature
```java
public static int getBrowserPanelWidthForTotalWidth(int width)
```

### Description
Computes the list-column width as `Math.max(14, width - 6 - getInfoWidthForTotalWidth(width))`. It is `public static` so `GuiLvcProjectBrowser` can anchor its button rows and metadata panel to the same split instead of duplicating the arithmetic.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `width` | `int` | Total widget width in pixels. |

### Returns
`int`  -  list-column width; the `6` reserves the panel padding and border, and the result never drops below `14`.

---

## clearProjectSelection

### Signature
```java
public void clearProjectSelection()
```

### Description
Nulls `selectedProject` and `selectedSummary`, clears the base class's selection and calls `selectionListener.onSelectionChange(null)` directly (bypassing `onSelectionChange`). `GuiLvcProjectBrowser` calls it after deleting a project so the screen drops project-specific buttons and the info panel.

### Parameters
None.

### Returns
`void`

---

## onMouseClicked

### Signature
```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

### Description
Handles a left-button press on the custom scrollbar first (scrolls the thumb under the cursor and starts a drag), then forwards to `onMouseClickedSearchBar`, then hit-tests the entry rows: for the hovered `WidgetDirectoryEntry` whose list index is inside `listContents` it calls `onEntryClicked` and finally `widget.onMouseClicked`. Returns `true` when one of those paths consumed the click.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Press event carrying screen coordinates, button index (`input()`) and modifiers. |
| `doubleClick` | `boolean` | Whether the press is the second click of a double click; forwarded unchanged to the row widget. |

### Returns
`boolean`  -  `true` if the scrollbar, the search bar or an entry row handled the press, `false` otherwise.

---

## onMouseDragged

### Signature
```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

### Description
While `draggingScrollbar` is set, maps the cursor's y coordinate through `scrollToMouseY` and consumes the drag so no row or search-bar dragging starts. Any other drag is delegated to `WidgetFileBrowserBase.onMouseDragged`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Current drag event; its `y` positions the scrollbar thumb. |
| `dragXAmount` | `double` | Horizontal movement since the previous drag event, unused on the scrollbar path. |
| `dragYAmount` | `double` | Vertical movement since the previous drag event, unused on the scrollbar path. |

### Returns
`boolean`  -  `true` when the scrollbar drag or the base class handled the event.

---

## onMouseReleased

### Signature
```java
public boolean onMouseReleased(MouseButtonEvent click)
```

### Description
Clears `draggingScrollbar` on a left-button release, then runs the base class's release handling. Because the base call is evaluated first, base bookkeeping always happens; the stored `handled` flag only determines the result when the base class returns `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Release event; only `input() == 0` ends a scrollbar drag. |

### Returns
`boolean`  -  `true` if the base class or the scrollbar drag consumed the release.

---

## drawContents

### Signature
```java
public void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Replaces the base implementation: draws the browser panel frame with `RenderUtils.drawOutlinedBox` (fill `0xB0000000`, outline `COLOR_HORIZONTAL_BAR`), then the rows, scrollbar and search bar through `drawBrowserContents`, then the info panel through `drawAdditionalContents`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context for the current frame. |
| `mouseX` | `int` | Cursor x in screen space, used for hover and scrollbar rendering. |
| `mouseY` | `int` | Cursor y in screen space. |
| `partialTicks` | `float` | Partial tick time forwarded to the scrollbar renderer. |

### Returns
`void`

---

## drawBrowserContents

### Signature
```java
private void drawBrowserContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Renders every `WidgetDirectoryEntry` with its selection state (multi-selection compares `selectedEntries`, single selection compares `getLastSelectedEntry()`), then draws the scrollbar when `hasScrollableEntries()` is true and re-creates the row widgets whenever the scrollbar value moved. When the list fits, the drag state is cleared; the search bar is rendered afterwards and recorded in `hoveredWidget` when no row is hovered.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context for the current frame. |
| `mouseX` | `int` | Cursor x in screen space. |
| `mouseY` | `int` | Cursor y in screen space. |
| `partialTicks` | `float` | Partial tick time passed to `scrollBar.render`. |

### Returns
`void`

---

## hasScrollableEntries

### Signature
```java
private boolean hasScrollableEntries()
```

### Description
Compares `getEntriesTotalHeight()` against `getUsableEntriesHeight()`. It gates both scrollbar rendering and `isMouseOverScrollbar`, so a list that fits neither draws nor accepts scrollbar input.

### Parameters
None.

### Returns
`boolean`  -  `true` when the rows are taller than the viewport.

---

## isMouseOverScrollbar

### Signature
```java
private boolean isMouseOverScrollbar(int mouseX, int mouseY)
```

### Description
Hit-tests the scrollbar rectangle built from `getScrollbarX`, `getScrollbarY` and `getScrollbarHeight`, but only when `hasScrollableEntries()` is true.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Cursor x in screen space. |
| `mouseY` | `int` | Cursor y in screen space. |

### Returns
`boolean`  -  `true` when the list overflows and the cursor is inside the bar.

---

## scrollToMouseY

### Signature
```java
private void scrollToMouseY(int mouseY)
```

### Description
Converts a cursor y into a scrollbar value so the thumb is centred under the cursor: it derives the thumb height from the visible ratio, clamps the offset to the track with `Math.clamp`, scales it to `scrollBar.getMaxValue()` and re-creates the row widgets when the value changed. It returns early when `maxScroll <= 0` or when there is no travel left (`travel <= 0`, i.e. the thumb fills the track).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseY` | `int` | Cursor y in screen space, normally from the click or drag event. |

### Returns
`void`

---

## getScrollbarX

### Signature
```java
private int getScrollbarX()
```

### Description
Returns `posX + browserWidth - SCROLLBAR_RIGHT_OFFSET`, placing the 8 px bar 9 px inside the browser panel's right edge so it does not overlap the info panel.

### Parameters
None.

### Returns
`int`  -  screen-space x of the scrollbar.

---

## getScrollbarY

### Signature
```java
private int getScrollbarY()
```

### Description
Returns `browserEntriesStartY + browserEntriesOffsetY`, the top of the entry viewport, so the bar starts level with the first visible row.

### Parameters
None.

### Returns
`int`  -  screen-space y of the scrollbar top.

---

## getScrollbarHeight

### Signature
```java
private int getScrollbarHeight()
```

### Description
Returns `browserHeight - browserEntriesOffsetY - 8`. The value is not clamped; a degenerate (zero or negative) track is tolerated because `scrollToMouseY` returns before touching the value when there is no thumb travel.

### Parameters
None.

### Returns
`int`  -  scrollbar height in pixels.

---

## getEntriesTotalHeight

### Signature
```java
private int getEntriesTotalHeight()
```

### Description
Sums `getBrowserEntryHeightFor(entry)` over `listContents` and returns `0` for an empty list. It performs no caching, so it is recomputed on every frame and on every scrollbar or click test.

### Parameters
None.

### Returns
`int`  -  total height in pixels of all rows.

---

## getUsableEntriesHeight

### Signature
```java
private int getUsableEntriesHeight()
```

### Description
Returns the viewport height available to rows, `browserHeight - browserPaddingY - browserEntriesOffsetY`, and is the reference value `hasScrollableEntries` compares against.

### Parameters
None.

### Returns
`int`  -  usable viewport height in pixels.

---

## getBrowserEntryVisualX

### Signature
```java
private int getBrowserEntryVisualX()
```

### Description
Returns `posX + 2`, the 2 px left inset applied to row hit-testing and to the row widget's x position, keeping the selection highlight inside the panel border.

### Parameters
None.

### Returns
`int`  -  screen-space x of the entry rows.

---

## getBrowserEntryVisualWidth

### Signature
```java
private int getBrowserEntryVisualWidth()
```

### Description
Returns `Math.max(0, browserWidth - 4)`, the row width matching the 2 px inset on both sides; clamped so a collapsed panel never produces a negative width.

### Parameters
None.

### Returns
`int`  -  row width in pixels, never negative.

---

## refreshBrowserEntries

### Signature
```java
protected void refreshBrowserEntries()
```

### Description
Rebuilds `listContents` from disk: it clears the list, reads the search text from `widgetSearchBar` (or `null` when there is no search bar), scans `currentDirectory` through `VisibleDirectoryFilter`, skips names that do not match the filter, classifies each surviving directory with `LvcProjectCatalog.isProjectRepository` (project repositories become `DirectoryEntryType.FILE` rows, everything else `DirectoryEntryType.DIRECTORY`), sorts both groups, appends directories before projects and calls `reCreateListEntryWidgets`. An `IOException` is logged at debug level through `LvcDiagnostics` and leaves whatever was collected so far in the list.

### Parameters
None.

### Returns
`void`

---

## getSubDirectories

### Signature
```java
protected List<Path> getSubDirectories(Path dir)
```

### Description
Returns the visible subdirectories of `dir` that are **not** LVC project repositories, so navigation can descend into plain folders but never into a project's Git payload. An `IOException` is logged through `LvcDiagnostics` and the directories collected up to that point are returned.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `dir` | `Path` | Directory to list; normally the browser's current directory. |

### Returns
`List<Path>`  -  visible, non-project child directories; possibly empty, never `null`.

---

## createListEntryWidget

### Signature
```java
protected WidgetDirectoryEntry createListEntryWidget(int x, int y, int listIndex, boolean isOdd, DirectoryEntry entry)
```

### Description
Creates a `WidgetLvcProjectEntry` sized with `getBrowserEntryVisualWidth()` and `getBrowserEntryHeightFor(entry)`, passing the row's index and the browser as its navigator/icon provider.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Row x in screen space. |
| `y` | `int` | Row y in screen space. |
| `listIndex` | `int` | Index of the entry in `listContents`; used by the click path. |
| `isOdd` | `boolean` | Alternating-row flag forwarded to the base widget. |
| `entry` | `DirectoryEntry` | Entry the row renders and selects. |

### Returns
`WidgetDirectoryEntry`  -  a new `WidgetLvcProjectEntry` for the row.

---

## onSelectionChange

### Signature
```java
public void onSelectionChange(@Nullable DirectoryEntry entry)
```

### Description
Resets the cached selection and, for a `FILE` entry, builds `selectedProject` from the entry name and `entry.getFullPath()` and tries to fill `selectedSummary` through `LvcProjectCatalog.summarize`. Summarization failures (including `IOException` and JGit errors) are caught broadly and logged at debug level, leaving `selectedSummary` null; the entry is then forwarded to `selectionListener`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `@Nullable DirectoryEntry` | Newly selected entry, or `null` when the selection was cleared. |

### Returns
`void`

---

## drawAdditionalContents

### Signature
```java
protected void drawAdditionalContents(GuiContext ctx, int mouseX, int mouseY)
```

### Description
Extension hook invoked by `drawContents` after the rows; the implementation forwards to `drawSelectedProjectInfo` with the cached `selectedProject` and `selectedSummary`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context for the current frame. |
| `mouseX` | `int` | Cursor x in screen space. |
| `mouseY` | `int` | Cursor y in screen space. |

### Returns
`void`

---

## drawSelectedProjectInfo

### Signature
```java
protected void drawSelectedProjectInfo(GuiContext ctx, @Nullable LvcProject project,
                                       @Nullable LvcProjectSummary summary)
```

### Description
Draws the right-hand info panel: it computes the live panel width with `getInfoWidthForTotalWidth(this.totalWidth)`, returns without drawing when that width or `min(100, browserHeight)` is not positive, paints an outlined box with fill `0xA0000000`, and then prints the project name (summary name when available), the version count (`0` without a summary), the `Origin:` label and the formatted origin. The three lines use `0xFFB0B0B0`, white/reset escapes from `GuiBase` and the `gitmatica.gui.label.lvc_project_manager.*` translation keys.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context for the current frame. |
| `project` | `@Nullable LvcProject` | Selected project; when `null` only the empty panel border is drawn. |
| `summary` | `@Nullable LvcProjectSummary` | Catalog summary supplying name, version count and origin; when `null` the project name is used and the version count is `0`. |

### Returns
`void`

---

## getInfoWidthForTotalWidth

### Signature
```java
private static int getInfoWidthForTotalWidth(int width)
```

### Description
Returns `0` for a browser narrower than `340` px (no room for the panel), otherwise `Math.min(INFO_WIDTH, Math.max(0, width - 150))`, reserving at least 150 px for the list column.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `width` | `int` | Total widget width in pixels. |

### Returns
`int`  -  info panel width, `0` when the widget is too narrow.

---

## formatOrigin

### Signature
```java
private String formatOrigin(@Nullable BlockPos origin, String w, String r)
```

### Description
Formats a schematic origin as `x: <x>, y: <y>, z: <z>` with the white escape `w` and reset escape `r` wrapped around each coordinate, or returns the `gitmatica.gui.label.lvc_project_manager.origin_unknown` translation when `origin` is null. It builds the coordinate string directly instead of using the `origin_coords` translation key.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `origin` | `@Nullable BlockPos` | Tracked overlay origin, or `null` when the project has no placed overlay. |
| `w` | `String` | White text escape (normally `GuiBase.TXT_WHITE`) placed before each number. |
| `r` | `String` | Reset escape (normally `GuiBase.TXT_RST`) placed after each number. |

### Returns
`String`  -  the formatted coordinate line or the translated unknown-origin label.

---

## reposDirectory

### Signature
```java
private static Path reposDirectory()
```

### Description
Resolves the project root by passing `gameDirectory()` to `LvcProjectPaths.reposDirectory`, yielding `<game directory>/gitmatica-projects`. Being static, it is usable while the superclass constructor arguments are evaluated.

### Parameters
None.

### Returns
`Path`  -  the LVC repositories directory.

---

## gameDirectory

### Signature
```java
private static Path gameDirectory()
```

### Description
Returns `Minecraft.getInstance().gameDirectory.toPath()`. Requires a running client with an initialized `Minecraft` instance.

### Parameters
None.

### Returns
`Path`  -  the Minecraft run directory.

---

## defaultDirectory

### Signature
```java
private static Path defaultDirectory()
```

### Description
Returns `reposDirectory()` after calling `ensureDirectoryExists`, so the browser always opens on an existing directory even on a fresh installation. Creation failures are only logged (at warn level) and the path is still returned.

### Parameters
None.

### Returns
`Path`  -  the repositories directory, created if missing.

---

## ensureCurrentDirectoryInsideProjectRoot

### Signature
```java
private void ensureCurrentDirectoryInsideProjectRoot()
```

### Description
Compares `currentDirectory` with the repository root after absolute normalization; when the shared directory cache restored a directory outside the root, it rewrites `currentDirectory` to the root and stores that root in `DataManager.getDirectoryCache().setCurrentDirectoryForContext(BROWSER_CONTEXT, root)`.

### Parameters
None.

### Returns
`void`

---

## ensureDirectoryExists

### Signature
```java
private static void ensureDirectoryExists(Path dir)
```

### Description
Calls `Files.createDirectories(dir)`, which is a no-op for an existing directory. An `IOException` is logged through `LvcDiagnostics.warn` and swallowed so a read-only installation still opens an empty browser.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `dir` | `Path` | Directory to create; may already exist. |

### Returns
`void`

---

## WidgetLvcProjectEntry (Constructor)

### Signature
```java
private WidgetLvcProjectEntry(int x, int y, int width, int height, boolean isOdd, DirectoryEntry entry,
                              int listIndex, WidgetFileBrowserBase navigator,
                              fi.dy.masa.malilib.gui.interfaces.IFileBrowserIconProvider iconProvider)
```

### Description
Private constructor of the nested row widget; it only forwards every argument to `WidgetDirectoryEntry`, keeping `createListEntryWidget` the single place where project rows are built.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Row x in screen space. |
| `y` | `int` | Row y in screen space. |
| `width` | `int` | Row width, from `getBrowserEntryVisualWidth()`. |
| `height` | `int` | Row height, from `getBrowserEntryHeightFor(entry)`. |
| `isOdd` | `boolean` | Alternating-row flag. |
| `entry` | `DirectoryEntry` | Entry the row renders. |
| `listIndex` | `int` | Index of the entry in `listContents`. |
| `navigator` | `WidgetFileBrowserBase` | Owning browser, used by the base widget for navigation callbacks. |
| `iconProvider` | `IFileBrowserIconProvider` | Icon source, normally the browser's `iconProvider`. |

### Returns
`WidgetLvcProjectEntry` instance.

---

## getDisplayName (WidgetLvcProjectEntry)

### Signature
```java
protected String getDisplayName()
```

### Description
Returns `this.entry.getDisplayName()`, so a project row shows the repository directory name exactly as the base class would. The override is the label hook of the row widget.

### Parameters
None.

### Returns
`String`  -  the entry's display name.

---

## accept (VisibleDirectoryFilter)

### Signature
```java
public boolean accept(Path entry)
```

### Description
Accepts a path only when `Files.isDirectory(entry)` is true and its file name does not start with `.`. Used by both `refreshBrowserEntries` and `getSubDirectories`, so files (including the `.git` directory's contents), dot-prefixed directories and inaccessible paths never appear in the project list.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `Path` | Candidate child path produced by a directory stream. |

### Returns
`boolean`  -  `true` for non-hidden directories.

---

## See Also

- **Software Detailed Design:** [WidgetLvcProjectRepositoryBrowser_SDD.md](./WidgetLvcProjectRepositoryBrowser_SDD.md)
