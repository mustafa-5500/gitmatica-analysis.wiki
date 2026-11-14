# WidgetLvcCommitHistoryList

> **Software Detailed Documentation:** [WidgetLvcCommitHistoryList_SDD.md](./WidgetLvcCommitHistoryList_SDD.md)  
> **Source File:** [WidgetLvcCommitHistoryList.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitHistoryList.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcCommitHistoryList (Constructor)](#widgetlvccommithistorylist-constructor)
- [setSize](#setsize)
- [focusCommitAfterNextRefresh](#focuscommitafternextrefresh)
- [refreshHistory](#refreshhistory)
- [blurSearch](#blursearch)
- [onMouseClicked](#onmouseclicked)
- [onMouseDragged](#onmousedragged)
- [onMouseReleased](#onmousereleased)
- [canUndo](#canundo)
- [undo](#undo)
- [getAllEntries](#getallentries)
- [entryMatchesFilter](#entrymatchesfilter)
- [onMouseClickedSearchBar](#onmouseclickedsearchbar)
- [onKeyTypedSearchBar](#onkeytypedsearchbar)
- [onCharTypedSearchBar](#onchartypedsearchbar)
- [drawContents](#drawcontents)
- [drawHistoryContents](#drawhistorycontents)
- [updateHistoryScrollbar](#updatehistoryscrollbar)
- [syncListScrollFromHistoryScrollbar](#synclistscrollfromhistoryscrollbar)
- [createListEntryWidget](#createlistentrywidget)
- [retainVisibleSelection](#retainvisibleselection)
- [indexOf](#indexof)
- [selectIndex](#selectindex)
- [WidgetLvcCommitSearchBar (Constructor)](#widgetlvccommitsearchbar-constructor)
- [render (WidgetLvcCommitSearchBar)](#render-widgetlvccommitsearchbar)
- [clearFilter (WidgetLvcCommitSearchBar)](#clearfilter-widgetlvccommitsearchbar)
- [blur (WidgetLvcCommitSearchBar)](#blur-widgetlvccommitsearchbar)
- [See Also](#see-also)


## Usage

`WidgetLvcCommitHistoryList` is the commit-history pane of the LVC Project Manager screen. `GuiLvcProjectManager.createListWidget` constructs it with suppliers for the current history and selected commit, the screen's `onSelectionChange`, an undo predicate and an undo action, and the screen calls `refreshHistory` after every history-mutating operation. The list never owns commit data: it rebuilds itself from `historySupplier` on each refresh, filters rows by the search text, keeps the selected commit anchored, and mirrors the list scroll offset onto the custom scrollbar it draws on the right edge. All calls must happen on the Minecraft client thread, and the suppliers must return the screen's live list and selection objects.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcCommitHistoryList.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitHistoryList.java
skinparam packageStyle rectangle

rectangle "WidgetLvcCommitHistoryList.java" <<FileLevel>> as file_WidgetLvcCommitHistoryList {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcCommitHistoryList {
    component "WidgetLvcCommitHistoryList.java::<b>WidgetLvcCommitHistoryList()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcCommitHistoryList.java::<b>WidgetLvcCommitSearchBar()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcCommitHistoryList.java::<b>blur()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcCommitHistoryList.java::<b>blurSearch()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcCommitHistoryList.java::<b>canUndo()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcCommitHistoryList.java::<b>clearFilter()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcCommitHistoryList.java::<b>createListEntryWidget()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcCommitHistoryList.java::<b>drawContents()</b>" <<FunctionLevel>> as m_8
    component "WidgetLvcCommitHistoryList.java::<b>drawHistoryContents()</b>" <<FunctionLevel>> as m_9
    component "WidgetLvcCommitHistoryList.java::<b>entryMatchesFilter()</b>" <<FunctionLevel>> as m_10
    component "WidgetLvcCommitHistoryList.java::<b>focusCommitAfterNextRefresh()</b>" <<FunctionLevel>> as m_11
    component "WidgetLvcCommitHistoryList.java::<b>getAllEntries()</b>" <<FunctionLevel>> as m_12
    component "WidgetLvcCommitHistoryList.java::<b>indexOf()</b>" <<FunctionLevel>> as m_13
    component "WidgetLvcCommitHistoryList.java::<b>onCharTypedSearchBar()</b>" <<FunctionLevel>> as m_14
    component "WidgetLvcCommitHistoryList.java::<b>onKeyTypedSearchBar()</b>" <<FunctionLevel>> as m_15
    component "WidgetLvcCommitHistoryList.java::<b>onMouseClicked()</b>" <<FunctionLevel>> as m_16
    component "WidgetLvcCommitHistoryList.java::<b>onMouseClickedSearchBar()</b>" <<FunctionLevel>> as m_17
    component "WidgetLvcCommitHistoryList.java::<b>onMouseDragged()</b>" <<FunctionLevel>> as m_18
    component "WidgetLvcCommitHistoryList.java::<b>onMouseReleased()</b>" <<FunctionLevel>> as m_19
    component "WidgetLvcCommitHistoryList.java::<b>refreshHistory()</b>" <<FunctionLevel>> as m_20
    component "WidgetLvcCommitHistoryList.java::<b>render()</b>" <<FunctionLevel>> as m_21
    component "WidgetLvcCommitHistoryList.java::<b>retainVisibleSelection()</b>" <<FunctionLevel>> as m_22
    component "WidgetLvcCommitHistoryList.java::<b>selectIndex()</b>" <<FunctionLevel>> as m_23
    component "WidgetLvcCommitHistoryList.java::<b>setSize()</b>" <<FunctionLevel>> as m_24
    component "WidgetLvcCommitHistoryList.java::<b>syncListScrollFromHistoryScrollbar()</b>" <<FunctionLevel>> as m_25
    component "WidgetLvcCommitHistoryList.java::<b>undo()</b>" <<FunctionLevel>> as m_26
    component "WidgetLvcCommitHistoryList.java::<b>updateHistoryScrollbar()</b>" <<FunctionLevel>> as m_27
  }
}

cloud "WidgetLvcCommitHistoryEntry()" as ext_4
cloud "WidgetLvcVerticalScrollbar()" as ext_1
cloud "accept()" as ext_10
cloud "contains()" as ext_5
cloud "getValue()" as ext_11
cloud "id()" as ext_8
cloud "isMouseOver()" as ext_6
cloud "message()" as ext_7
cloud "setPosition()" as ext_2
cloud "setRange()" as ext_12
cloud "setValue()" as ext_3
cloud "shortId()" as ext_9

m_1 --> m_2
m_1 --> ext_1
m_2 --> ext_2
m_4 --> m_3
m_6 --> ext_3
m_7 --> ext_4
m_8 --> m_9
m_9 --> ext_5
m_9 --> m_21
m_9 --> ext_6
m_9 --> m_27
m_10 --> ext_7
m_10 --> ext_8
m_10 --> ext_9
m_10 --> ext_5
m_13 --> ext_8
m_14 <--> m_14
m_14 --> m_22
m_15 <--> m_15
m_15 --> m_22
m_16 --> m_27
m_16 <--> m_16
m_16 --> m_25
m_17 <--> m_17
m_17 --> m_22
m_18 <--> m_18
m_18 --> m_25
m_19 <--> m_19
m_20 <--> m_13
m_20 --> m_6
m_20 --> ext_8
m_20 --> m_23
m_21 --> m_21
m_22 <--> m_13
m_22 --> ext_8
m_22 --> m_23
m_23 --> ext_10
m_23 --> ext_3
m_23 --> ext_11
m_24 --> m_24
m_25 --> ext_11
m_25 --> ext_3
m_26 --> ext_10
m_27 --> ext_12
m_27 --> ext_3
m_27 --> ext_11
@enduml
```

PlantUML sources: [light theme](WidgetLvcCommitHistoryList_decomposition_light.puml) · [dark theme](WidgetLvcCommitHistoryList_decomposition_dark.puml)

---

## Fields

- `ROW_HEIGHT` (`int`)  -  Fixed row height `18`, assigned to the inherited `browserEntryHeight`.
- `SEARCH_HEIGHT` (`int`)  -  Height `18` of the embedded search bar.
- `SEARCH_OFFSET_Y` (`int`)  -  Vertical offset `23` at which list entries start, leaving room for the search bar; also assigned to the inherited `browserEntriesOffsetY`.
- `SCROLLBAR_TRACK_RIGHT_OFFSET` (`int`)  -  Distance `5` from the widget's right edge to the custom scrollbar track.
- `SCROLLBAR_TRACK_WIDTH` (`int`)  -  Width `4` of the custom scrollbar track.
- `historySupplier` (`Supplier<List<LvcCommitInfo>>`)  -  Supplies the complete commit list on every refresh; must never return `null`.
- `selectedCommitSupplier` (`Supplier<LvcCommitInfo>`)  -  Supplies the screen's currently selected commit, or `null`; used to keep selection anchored across refreshes and filters.
- `selectionConsumer` (`Consumer<LvcCommitInfo>`)  -  Screen callback that receives the new selection, `null` when the selection is cleared; also passed to the superclass as its selection listener.
- `undoPredicate` (`Predicate<LvcCommitInfo>`)  -  Decides whether a commit gets an undo button; queried by `WidgetLvcCommitHistoryEntry`.
- `undoConsumer` (`Consumer<LvcCommitInfo>`)  -  Action invoked when a row's undo button is pressed.
- `searchBar` (`WidgetLvcCommitSearchBar`)  -  The list's own search bar, also installed as the inherited `widgetSearchBar`.
- `historyScrollbar` (`WidgetLvcVerticalScrollbar`)  -  Custom scrollbar drawn over the right gutter; its value is mirrored onto the inherited `scrollBar`, which actually scrolls the rows.
- `pendingFocusedCommitId` (`@Nullable String`)  -  Commit id to select on the next `refreshHistory`, consumed and cleared by it; `null` when there is no pending focus.

---

## WidgetLvcCommitHistoryList (Constructor)

### Signature
```java
public WidgetLvcCommitHistoryList(int x, int y, int width, int height,
                                  Supplier<List<LvcCommitInfo>> historySupplier,
                                  Supplier<LvcCommitInfo> selectedCommitSupplier,
                                  Consumer<LvcCommitInfo> selectionConsumer,
                                  Predicate<LvcCommitInfo> undoPredicate,
                                  Consumer<LvcCommitInfo> undoConsumer)
```

### Description
Forwards the geometry and `selectionConsumer::accept` to `WidgetListBase`, stores the five callbacks, sets `browserEntryHeight` to `ROW_HEIGHT`, and builds the two owned widgets from the constructor geometry: the search bar at `(x + 4, y + 4)` with width `max(20, width - 8)` and height `SEARCH_HEIGHT`, and the vertical scrollbar at `x + width - SCROLLBAR_TRACK_RIGHT_OFFSET`, `y + 4 + SEARCH_OFFSET_Y`, width `SCROLLBAR_TRACK_WIDTH`, height `max(0, height - SEARCH_OFFSET_Y - 4)`. It also installs the search bar as `widgetSearchBar` and sets `browserEntriesOffsetY` to `SEARCH_OFFSET_Y`, so entries begin below the search field.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Screen-space x of the widget's left edge. |
| `y` | `int` | Screen-space y of the widget's top edge. |
| `width` | `int` | Widget width; the scrollbar is placed relative to its right edge. |
| `height` | `int` | Widget height; bounds the scrollbar track below the search bar. |
| `historySupplier` | `Supplier<List<LvcCommitInfo>>` | Commit source; read on every `refreshEntries`/empty-state check. |
| `selectedCommitSupplier` | `Supplier<LvcCommitInfo>` | Current selection source used to re-anchor the selection. |
| `selectionConsumer` | `Consumer<LvcCommitInfo>` | Selection callback, also registered as the base list's selection listener. |
| `undoPredicate` | `Predicate<LvcCommitInfo>` | Per-commit undo availability test. |
| `undoConsumer` | `Consumer<LvcCommitInfo>` | Undo action for a commit. |

### Returns
`WidgetLvcCommitHistoryList` instance.

---

## setSize

### Signature
```java
public void setSize(int width, int height)
```

### Description
Calls the superclass resize and then sets `browserEntryWidth` to `max(1, width - 4)`, reserving the right gutter for the custom scrollbar. It does not move or resize `searchBar` or `historyScrollbar`; both keep the geometry computed in the constructor.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `width` | `int` | New widget width. |
| `height` | `int` | New widget height, forwarded to the superclass. |

### Returns
`void`

---

## focusCommitAfterNextRefresh

### Signature
```java
public void focusCommitAfterNextRefresh(String commitId)
```

### Description
Records `commitId` in `pendingFocusedCommitId` so the next `refreshHistory` selects that commit even if the history list has just changed. It is used by the checkout, commit, merge and delete flows to bring the resulting commit into view, and `refreshHistory` clears the search filter if the filter hides it. The method performs no refresh itself.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Full commit id to focus; matched exactly against `LvcCommitInfo.id()`. |

### Returns
`void`

---

## refreshHistory

### Signature
```java
public void refreshHistory()
```

### Description
Rebuilds the rows from `historySupplier`, then resolves which row to select. It consumes `pendingFocusedCommitId`; if that commit is not visible and a search filter is active, it clears the filter through `searchBar.clearFilter()`, refreshes again and retries. If there is still no match it falls back to the id of `selectedCommitSupplier`; finally it selects that index, or index `0` when the list is non-empty, or clears the selection. The selection is applied through `selectIndex`, so the scroll position is adjusted to reveal it.

### Parameters
None.

### Returns
`void`

---

## blurSearch

### Signature
```java
public void blurSearch()
```

### Description
Calls `searchBar.blur()`, which only clears the focus flag of the underlying search box; the filter text and the filtered rows stay as they are. It is reached through the screen's `blurBranchOverlayInputs` when a branch action opens a dialog or dropdown, so further typing does not continue in the history search box.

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
Refreshes the custom scrollbar's range and value from the list state first, then offers the click to `historyScrollbar`. When the scrollbar handles it, the list scroll offset is synchronized from the scrollbar value and the method returns `true`; otherwise the click is passed to the base list, which handles row selection.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Mouse event. |
| `doubleClick` | `boolean` | Passed through to the scrollbar and the base list. |

### Returns
`true` when the scrollbar or the base list handled the click.

---

## onMouseDragged

### Signature
```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

### Description
When `historyScrollbar` is dragging, the drag is applied to the scrollbar, the list offset is synchronized from it and the method returns `true`; otherwise the drag goes to the base list (row drag/selection behavior). The scrollbar keeps its own `dragging` flag, so drags that started elsewhere fall through.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Drag event. |
| `dragXAmount` | `double` | Horizontal drag delta. |
| `dragYAmount` | `double` | Vertical drag delta. |

### Returns
`true` when the scrollbar or the base list handled the drag.

---

## onMouseReleased

### Signature
```java
public boolean onMouseReleased(MouseButtonEvent click)
```

### Description
Always forwards the release to `historyScrollbar.onMouseReleased` so its drag flag is cleared, then returns the base list's result. The scrollbar's return value is ignored because a release never needs to be consumed on its behalf.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Release event. |

### Returns
The base list's `onMouseReleased` result.

---

## canUndo

### Signature
```java
boolean canUndo(LvcCommitInfo commit)
```

### Description
Package-private bridge to `undoPredicate.test(commit)`, called by `WidgetLvcCommitHistoryEntry` when deciding whether to create an undo button. It has no null guard; the predicate owns that decision.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `LvcCommitInfo` | Commit to test. |

### Returns
`true` when the commit can be undone.

---

## undo

### Signature
```java
void undo(LvcCommitInfo commit)
```

### Description
Package-private bridge that passes the commit to `undoConsumer`, which starts the screen's undo/delete workflow. The list is not modified here; the workflow calls the screen's `refreshHistory` when it finishes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `LvcCommitInfo` | Commit to undo. |

### Returns
`void`

---

## getAllEntries

### Signature
```java
protected Collection<LvcCommitInfo> getAllEntries()
```

### Description
Returns `historySupplier.get()` unchanged. The base class consumes this collection each time `refreshEntries()` rebuilds `listContents`, so the supplier is the list's single data source and its list should be the screen's current history snapshot.

### Parameters
None.

### Returns
The full commit collection, unfiltered and unsorted.

---

## entryMatchesFilter

### Signature
```java
protected boolean entryMatchesFilter(LvcCommitInfo entry, String filterText)
```

### Description
Implements the search rule used on every refresh. It lower-cases the trimmed filter with `Locale.ROOT`, splits it on `\\s+`, and requires every non-empty token to match at least one of: the combined `message + "\n" + description + "\n" + author` text via `contains`, the lower-cased `shortId` via `startsWith`, or the lower-cased `id` via `startsWith`. Hash matching is prefix-only, while message/description/author matching is substring. An all-whitespace filter therefore matches everything.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `LvcCommitInfo` | Commit to test; `id()`, `shortId()`, `message()`, `description()` and `author()` must be non-null. |
| `filterText` | `String` | Raw text from the search box. |

### Returns
`true` when all filter tokens match the commit.

---

## onMouseClickedSearchBar

### Signature
```java
protected boolean onMouseClickedSearchBar(MouseButtonEvent click, boolean doubleClick)
```

### Description
Delegates to the base search-bar click handling; when the base handled the click it calls `retainVisibleSelection()` so opening or toggling the search box does not lose the selected commit. The return value tells the base whether the click was consumed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Mouse event. |
| `doubleClick` | `boolean` | Passed through to the base. |

### Returns
`true` when the search bar handled the click.

---

## onKeyTypedSearchBar

### Signature
```java
protected boolean onKeyTypedSearchBar(KeyEvent input)
```

### Description
Delegates to the base key handling and, when it returns `true`, re-applies `retainVisibleSelection()` to the filtered list. This is how the selected commit stays selected (or falls back to the first visible row) while the user types or presses navigation keys in the search box.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `KeyEvent` | Key event. |

### Returns
`true` when the search bar handled the key.

---

## onCharTypedSearchBar

### Signature
```java
protected boolean onCharTypedSearchBar(CharacterEvent input)
```

### Description
Delegates to the base character handling and calls `retainVisibleSelection()` when the character was accepted, keeping the selection stable as filter characters are typed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `CharacterEvent` | Character event. |

### Returns
`true` when the search bar accepted the character.

---

## drawContents

### Signature
```java
public void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Fully replaces the base contents rendering. It draws an outlined box over the browser rectangle (`posX`, `posY`, `browserWidth`, `browserHeight`) with fill `0xB0000000` and outline `0xFF999999`, paints the rows, scrollbar and search bar through `drawHistoryContents`, and, when `listContents` is empty, prints `"gitmatica.gui.label.lvc_project.history_empty"` if `historySupplier.get()` is empty or `"gitmatica.gui.label.lvc_project.history_no_matches"` otherwise at `posX + 6`, `posY + SEARCH_OFFSET_Y + 5` in `0xFFAAAAAA`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Mouse x for hover rendering. |
| `mouseY` | `int` | Mouse y for hover rendering. |
| `partialTicks` | `float` | Unused. |

### Returns
`void`

---

## drawHistoryContents

### Signature
```java
private void drawHistoryContents(GuiContext ctx, int mouseX, int mouseY)
```

### Description
Iterates the already-created `listWidgets`, computes each row's selected state (membership in `selectedEntries` when `allowMultiSelection` is set, otherwise equality with `getLastSelectedEntry()`), renders it, and remembers the last row under the mouse as `hovered`. It then refreshes and renders `historyScrollbar` and renders `searchBar`, and finally sets `hoveredWidget` to the hovered row, or to the search bar when no row is hovered but the search bar is. It creates no widgets, so the rows must already have been built by `refreshEntries`/`reCreateListEntryWidgets`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Mouse x for hover detection. |
| `mouseY` | `int` | Mouse y for hover detection. |

### Returns
`void`

---

## updateHistoryScrollbar

### Signature
```java
private void updateHistoryScrollbar()
```

### Description
Mirrors the list state onto the custom scrollbar: `setRange(listContents.size(), maxVisibleBrowserEntries)` and `setValue(scrollBar.getValue())`. The scrollbar clamps the value internally, so the call is safe when the list shrinks. It is invoked before click/drag handling and on every painted frame.

### Parameters
None.

### Returns
`void`

---

## syncListScrollFromHistoryScrollbar

### Signature
```java
private void syncListScrollFromHistoryScrollbar()
```

### Description
Reads the custom scrollbar's value and, when it differs from the inherited `scrollBar.getValue()`, writes it into `scrollBar`, records it in `lastScrollbarPosition`, and calls `reCreateListEntryWidgets()` so the visible row window moves. The early exit keeps repeated scrollbar events from rebuilding the widgets unnecessarily.

### Parameters
None.

### Returns
`void`

---

## createListEntryWidget

### Signature
```java
protected WidgetLvcCommitHistoryEntry createListEntryWidget(int x, int y, int listIndex,
                                                             boolean isOdd, LvcCommitInfo entry)
```

### Description
Builds one history row at `browserEntryWidth` and `getBrowserEntryHeightFor(entry)`, passing the row's index, zebra flag, commit and `this` so the row can call `canUndo`/`undo` back on the list. It is the only construction site for `WidgetLvcCommitHistoryEntry` in this list.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Screen-space x of the row. |
| `y` | `int` | Screen-space y of the row. |
| `listIndex` | `int` | Index of the entry in `listContents`. |
| `isOdd` | `boolean` | Zebra-stripe flag. |
| `entry` | `LvcCommitInfo` | Commit rendered by the row. |

### Returns
`WidgetLvcCommitHistoryEntry` for the commit.

---

## retainVisibleSelection

### Signature
```java
private void retainVisibleSelection()
```

### Description
Re-anchors the selection after the filter changes: it looks up the id of `selectedCommitSupplier.get()`, selects it when still visible, and otherwise selects index `0` of the filtered list or clears the selection when the list is empty. It is called from the three search-bar event overrides.

### Parameters
None.

### Returns
`void`

---

## indexOf

### Signature
```java
private int indexOf(@Nullable String commitId)
```

### Description
Linear-scans `listContents` and returns the first index whose `LvcCommitInfo.id()` equals `commitId` exactly (case-sensitive). A `null` id returns `-1` immediately, which the callers treat as "not found".

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Full commit id to find; may be `null`. |

### Returns
`int`  -  index in `listContents`, or `-1` when absent or `null`.

---

## selectIndex

### Signature
```java
private void selectIndex(int index)
```

### Description
Selects a row and keeps it visible. An out-of-range index (including `-1`) clears the selection, notifies `selectionConsumer` with `null`, resets the scroll offset to `0` and rebuilds the rows. A valid index first adjusts the scroll offset only when necessary — `index` when it is above the viewport, `max(0, index - maxVisibleBrowserEntries + 1)` when it is below it — then records the selection with `setLastSelectedEntry(listContents.get(index), index)` and calls `reCreateListEntryWidgets()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `index` | `int` | Target index in `listContents`; may be `-1` or out of range. |

### Returns
`void`

---

## WidgetLvcCommitSearchBar (Constructor)

### Signature
```java
private WidgetLvcCommitSearchBar(int x, int y, int width, int height)
```

### Description
Private nested search bar. It forwards `(x, y, width, height, 0, Icons.FILE_ICON_SEARCH, LeftRight.LEFT)` to `WidgetSearchBar`, then positions the search icon at `(x + 4, y + 3)`, vertically centers `searchBox` with `(height - fontHeight) / 2`, removes its border, caps the query at 128 characters and sets the white/`0xFFAAAAAA` text colors for editable and uneditable states. The subclass exists because it draws its own background and icon and needs direct access to the protected `searchBox`, `searchOpen`, `iconSearch` and `guiContext` members.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Screen-space x of the search bar. |
| `y` | `int` | Screen-space y of the search bar. |
| `width` | `int` | Search bar width. |
| `height` | `int` | Search bar height; used to center the text box. |

### Returns
`WidgetLvcCommitSearchBar` instance.

---

## render (WidgetLvcCommitSearchBar)

### Signature
```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Stores `ctx` in the inherited `guiContext`, then draws the bar's outlined box (`0xA0000000` fill, `0xFF999999` outline) and the search icon. Only when `searchOpen` is true does it extract the search box's render state through `ctx.getGuiGraphics()`, so a closed search bar shows just the icon and frame instead of stale text.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Mouse x, passed to the text box render state. |
| `mouseY` | `int` | Mouse y, passed to the text box render state. |
| `selected` | `boolean` | Unused. |

### Returns
`void`

---

## clearFilter (WidgetLvcCommitSearchBar)

### Signature
```java
private void clearFilter()
```

### Description
Empties the search box with `searchBox.setValue("")`. `refreshHistory` calls it when a pending focus commit is hidden by the filter and must be revealed; the caller then re-runs `refreshEntries()` explicitly, because setting the text does not refresh the list by itself.

### Parameters
None.

### Returns
`void`

---

## blur (WidgetLvcCommitSearchBar)

### Signature
```java
private void blur()
```

### Description
Drops keyboard focus from the search box with `searchBox.setFocused(false)`, leaving the filter text intact. It is exposed to the outer list through `blurSearch`.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [WidgetLvcCommitHistoryList_SDD.md](./WidgetLvcCommitHistoryList_SDD.md)
