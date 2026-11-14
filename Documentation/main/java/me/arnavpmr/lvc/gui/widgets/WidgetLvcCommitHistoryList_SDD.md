# WidgetLvcCommitHistoryList — Software Detailed Design

> **API Documentation:** [WidgetLvcCommitHistoryList.md](./WidgetLvcCommitHistoryList.md)  
> **Source File:** [WidgetLvcCommitHistoryList.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitHistoryList.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `setSize()`](#6-setsize)
- [7. `focusCommitAfterNextRefresh()`](#7-focuscommitafternextrefresh)
- [8. `refreshHistory()`](#8-refreshhistory)
- [9. `blurSearch()`](#9-blursearch)
- [10. `onMouseClicked()`](#10-onmouseclicked)
- [11. `onMouseDragged()`](#11-onmousedragged)
- [12. `onMouseReleased()`](#12-onmousereleased)
- [13. `canUndo()`](#13-canundo)
- [14. `undo()`](#14-undo)
- [15. `getAllEntries()`](#15-getallentries)
- [16. `entryMatchesFilter()`](#16-entrymatchesfilter)
- [17. `onMouseClickedSearchBar()`](#17-onmouseclickedsearchbar)
- [18. `onKeyTypedSearchBar()`](#18-onkeytypedsearchbar)
- [19. `onCharTypedSearchBar()`](#19-onchartypedsearchbar)
- [20. `drawContents()`](#20-drawcontents)
- [21. `drawHistoryContents()`](#21-drawhistorycontents)
- [22. `updateHistoryScrollbar()`](#22-updatehistoryscrollbar)
- [23. `syncListScrollFromHistoryScrollbar()`](#23-synclistscrollfromhistoryscrollbar)
- [24. `createListEntryWidget()`](#24-createlistentrywidget)
- [25. `retainVisibleSelection()`](#25-retainvisibleselection)
- [26. `indexOf()`](#26-indexof)
- [27. `selectIndex()`](#27-selectindex)
- [28. `WidgetLvcCommitSearchBar()`](#28-widgetlvccommitsearchbar)
- [29. `render()` (WidgetLvcCommitSearchBar)](#29-render-widgetlvccommitsearchbar)
- [30. `clearFilter()` (WidgetLvcCommitSearchBar)](#30-clearfilter-widgetlvccommitsearchbar)
- [31. `blur()` (WidgetLvcCommitSearchBar)](#31-blur-widgetlvccommitsearchbar)


## Usage

`WidgetLvcCommitHistoryList` is created by `GuiLvcProjectManager.createListWidget` while the Project Manager screen builds its widgets, and it lives exactly as long as that screen; `GuiLvcProjectManager.refreshHistory` reloads the history through `LvcGitHistoryOps.listCommits` and then calls `refreshHistory()` on this widget. Everything runs on the Minecraft client thread inside the screen's render/input pass: filtering, selection re-anchoring, scrolling and row creation are all synchronous, and the only repeated external calls are the `Supplier`/`Consumer` callbacks back into the screen. The list has no shutdown step; it stops being used when the screen is replaced.

---

## 1. Overview

The widget is the history half of the Project Manager: it presents `LvcCommitInfo` records in a searchable, scrollable list and reports the selected commit to the screen. It is a thin specialization of maliLib's `WidgetListBase`: the base class owns `listContents`, `listWidgets`, the row window, the internal `scrollBar` and the selection listener; this class supplies the data (`getAllEntries`), the filter rule (`entryMatchesFilter`), the row factory (`createListEntryWidget`), the empty-state rendering and a custom search bar and scrollbar.

The custom scrollbar exists because the class fully replaces `drawContents` instead of calling the base implementation. The base `scrollBar` still drives which row range is materialized, but it is not painted; `historyScrollbar` is painted in the 4 px right gutter, and its value is copied into `scrollBar` in `syncListScrollFromHistoryScrollbar`, followed by an explicit `reCreateListEntryWidgets()` because writing the model value does not itself rebuild the rows. `updateHistoryScrollbar` performs the opposite copy (list size and visible count into the scrollbar, plus the current `scrollBar` value) before clicks, drags and paints, so the two are never out of step for more than one event.

Selection is the second invariant. The widget never derives the selected row from a local index; it always re-reads `selectedCommitSupplier` and maps the commit id to the current filtered contents with `indexOf`, so a refresh caused by a commit, filter edit, focus request or screen resize keeps the same commit selected when it is still visible and falls back to the first row otherwise. The suppliers are expected to return the screen's live objects and are never cached or copied.

Nested types:

- `WidgetLvcCommitSearchBar`  -  private static class extending maliLib's `WidgetSearchBar`, created once in the constructor. It positions and styles the search box (borderless, 128-character limit, white/`0xFFAAAAAA` text colors) and overrides `render` to draw its own outlined frame and icon before extracting the text-box render state; it adds `clearFilter()` and `blur()` for the outer list.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcCommitHistoryList.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import java.util.Collection;
import java.util.List;
import java.util.Locale;
import java.util.function.Consumer;
import java.util.function.Predicate;
import java.util.function.Supplier;
import javax.annotation.Nullable;
import net.minecraft.client.input.CharacterEvent;
import net.minecraft.client.input.KeyEvent;
import net.minecraft.client.input.MouseButtonEvent;
import me.arnavpmr.lvc.git.LvcCommitInfo;
import fi.dy.masa.litematica.gui.Icons;
import fi.dy.masa.malilib.gui.LeftRight;
import fi.dy.masa.malilib.gui.widgets.WidgetBase;
import fi.dy.masa.malilib.gui.widgets.WidgetListBase;
import fi.dy.masa.malilib.gui.widgets.WidgetSearchBar;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- Java collections and functional types (`Collection`, `List`, `Locale`, `Consumer`, `Predicate`, `Supplier`)  -  the data-source contract, locale-stable lower-casing and the five screen callbacks.
- `javax.annotation.Nullable`  -  marks the optional pending focus id and the nullable `indexOf` argument.
- Minecraft input events (`CharacterEvent`, `KeyEvent`, `MouseButtonEvent`)  -  signatures of the overridden search-bar and scrollbar hooks.
- Gitmatica git model (`LvcCommitInfo`)  -  the row payload and the object every supplier/consumer exchanges.
- Litematica GUI (`Icons`)  -  `FILE_ICON_SEARCH` for the search bar.
- maliLib widgets (`WidgetBase`, `WidgetListBase`, `WidgetSearchBar`, `LeftRight`)  -  base list and search bar, the hover-widget type and the icon side for the search field.
- maliLib render/utilities (`GuiContext`, `RenderUtils`, `StringUtils`)  -  box/row drawing and translated empty-state labels.

---

## 3. Class Declaration

```java
public class WidgetLvcCommitHistoryList extends WidgetListBase<LvcCommitInfo, WidgetLvcCommitHistoryEntry>
{
```

`public` and non-final so screens can construct and extend it; the generic parameters bind the list to `LvcCommitInfo` rows and `WidgetLvcCommitHistoryEntry` widgets. `WidgetListBase` provides the scrolling/selection/entry-rebuild machinery and the hooks this class overrides: `setSize`, `getAllEntries`, `entryMatchesFilter`, the three search-bar event methods, `drawContents`, `createListEntryWidget`, and the mouse click/drag/release handlers.

---

## 4. Instance Fields

```java
private static final int ROW_HEIGHT;
private static final int SEARCH_HEIGHT;
private static final int SEARCH_OFFSET_Y;
private static final int SCROLLBAR_TRACK_RIGHT_OFFSET;
private static final int SCROLLBAR_TRACK_WIDTH;
private final Supplier<List<LvcCommitInfo>> historySupplier;
private final Supplier<LvcCommitInfo> selectedCommitSupplier;
private final Consumer<LvcCommitInfo> selectionConsumer;
private final Predicate<LvcCommitInfo> undoPredicate;
private final Consumer<LvcCommitInfo> undoConsumer;
private final WidgetLvcCommitSearchBar searchBar;
private final WidgetLvcVerticalScrollbar historyScrollbar;
@Nullable private String pendingFocusedCommitId;
```

| Field | Type | Description |
|-------|------|-------------|
| `ROW_HEIGHT` | `int` | `18`; copied into the inherited `browserEntryHeight` so every row is one line high. |
| `SEARCH_HEIGHT` | `int` | `18`; height passed to the search bar constructor. |
| `SEARCH_OFFSET_Y` | `int` | `23`; top offset of the entry area below the search bar, assigned to `browserEntriesOffsetY`. |
| `SCROLLBAR_TRACK_RIGHT_OFFSET` | `int` | `5`; x distance from the widget's right edge to the custom scrollbar. |
| `SCROLLBAR_TRACK_WIDTH` | `int` | `4`; width of the custom scrollbar, matching the gutter left by `setSize`. |
| `historySupplier` | `Supplier<List<LvcCommitInfo>>` | Screen-owned source of the full history; read by `getAllEntries` and by the empty-state check. |
| `selectedCommitSupplier` | `Supplier<LvcCommitInfo>` | Screen-owned current selection; used to re-anchor after refresh and filter changes. |
| `selectionConsumer` | `Consumer<LvcCommitInfo>` | Screen selection callback, stored for the explicit `null` notification and passed to the superclass as the list's selection listener. |
| `undoPredicate` | `Predicate<LvcCommitInfo>` | Consulted by `WidgetLvcCommitHistoryEntry` through `canUndo`. |
| `undoConsumer` | `Consumer<LvcCommitInfo>` | Invoked by the row's undo button through `undo`. |
| `searchBar` | `WidgetLvcCommitSearchBar` | Owned search bar, also assigned to `widgetSearchBar` so the base class routes search events to it. |
| `historyScrollbar` | `WidgetLvcVerticalScrollbar` | Owned scrollbar painted in the right gutter; never attached to the base widget list, only driven manually. |
| `pendingFocusedCommitId` | `String` | One-shot focus request written by `focusCommitAfterNextRefresh` and consumed by `refreshHistory`; mutable, `null` when idle. |

---

## 5. Constructor

```java
public WidgetLvcCommitHistoryList(int x, int y, int width, int height,
                                  Supplier<List<LvcCommitInfo>> historySupplier,
                                  Supplier<LvcCommitInfo> selectedCommitSupplier,
                                  Consumer<LvcCommitInfo> selectionConsumer,
                                  Predicate<LvcCommitInfo> undoPredicate,
                                  Consumer<LvcCommitInfo> undoConsumer)
```

The superclass call is `super(x, y, width, height, selectionConsumer::accept)`, which both stores the geometry and registers the screen consumer as the base list's selection listener; the consumer is additionally kept in a field for the explicit deselection path in `selectIndex`. The constructor then stores the four remaining callbacks, sets `browserEntryHeight = ROW_HEIGHT`, and lays out the two owned widgets from the constructor coordinates: the search bar is `(x + 4, y + 4, max(20, width - 8), SEARCH_HEIGHT)` and the scrollbar is `(x + width - 5, y + 27, 4, max(0, height - 27))`. It installs the search bar as `widgetSearchBar` and sets `browserEntriesOffsetY = SEARCH_OFFSET_Y` so rows start below it.

No validation is performed on the callbacks; a null supplier or consumer fails later at the first dereference. The geometry work is done here once, which is why a later `setSize` cannot relocate the search bar or the scrollbar.

---

## 6. `setSize()`

```java
public void setSize(int width, int height)
```

The override first lets `WidgetListBase` resize its browser area, then narrows every row to `max(1, width - 4)` so the 4 px scrollbar gutter stays free. The search bar and `historyScrollbar` are not touched: they keep the geometry computed in the constructor even if the screen is resized, and only the row width follows the new size. The `max(1, ...)` guard prevents a zero or negative row width on a degenerate layout.

---

## 7. `focusCommitAfterNextRefresh()`

```java
public void focusCommitAfterNextRefresh(String commitId)
```

Stores the id in `pendingFocusedCommitId` without refreshing or selecting anything. The request is consumed by the next `refreshHistory`, which is how the checkout, commit, merge and delete flows — through `GuiLvcProjectManager.focusHistoryCommitAfterNextRefresh` — bring the resulting commit into view. A second call before the refresh simply overwrites the earlier id.

---

## 8. `refreshHistory()`

```java
public void refreshHistory()
```

The method has four stages. First it calls `refreshEntries()` so the base class rebuilds `listContents` from `getAllEntries`, applies `entryMatchesFilter` and materializes the row widgets. Second it consumes `pendingFocusedCommitId` into a local and clears the field, then resolves its index with `indexOf`. Third, if a focus id was requested, is not visible and `hasFilter()` is true, it clears the search filter with `searchBar.clearFilter()`, calls `refreshEntries()` again and retries `indexOf` — this is what makes a commit found after checkout visible even when a stale search text hid it.

Finally, when no index has been found, it falls back to the id of `selectedCommitSupplier.get()` so the previous selection survives the refresh; `selectIndex` is then called with the resolved index, with `0` when the list is non-empty, or with `-1` when it is empty, which clears the selection. The whole method assumes the client thread, since it rebuilds widgets and touches the search box.

---

## 9. `blurSearch()`

```java
public void blurSearch()
```

Delegates to `searchBar.blur()`, which clears the search box's focus flag only. The filter text and the filtered `listContents` are untouched, so a caller that wants to release the keyboard without changing the result can call this. It is public because the screen (`GuiLvcProjectManager.blurBranchOverlayInputs`, invoked before branch dialogs and dropdowns open) decides when the history input should lose focus.

---

## 10. `onMouseClicked()`

```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

Before any click logic the method calls `updateHistoryScrollbar()` so the custom scrollbar knows the current content size, viewport size and list offset. The click is then offered to `historyScrollbar.onMouseClicked`; when the scrollbar consumes it, `syncListScrollFromHistoryScrollbar()` copies the new value into the base `scrollBar` and returns `true`. Only clicks outside the scrollbar reach `super.onMouseClicked`, which performs row selection and the base class's own click handling.

---

## 11. `onMouseDragged()`

```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

If `historyScrollbar.onMouseDragged` reports that its thumb is being dragged, the list offset is synchronized from the scrollbar value and the drag is consumed. Otherwise the drag is forwarded to the base list, which can still perform its own drag behavior. Because the scrollbar tracks its own `dragging` flag (set on press, cleared on release), a drag that begins on a row never scrolls the list through the scrollbar.

---

## 12. `onMouseReleased()`

```java
public boolean onMouseReleased(MouseButtonEvent click)
```

The release is always forwarded to `historyScrollbar.onMouseReleased`, which clears its drag flag when the left button is released; this happens even if the press was never seen by the scrollbar, and the scrollbar's return value is discarded. The method then returns the base list's release result so normal selection/click completion continues.

---

## 13. `canUndo()`

```java
boolean canUndo(LvcCommitInfo commit)
```

Package-private test that exposes `undoPredicate` to `WidgetLvcCommitHistoryEntry`, which calls it in its constructor to decide whether to create an undo button. It performs no null check and no state change; the predicate owns the policy (the Project Manager allows undo only for the newest commit, on an attached `HEAD`, when the history has more than one commit).

---

## 14. `undo()`

```java
void undo(LvcCommitInfo commit)
```

Package-private action that forwards the commit to `undoConsumer`, typically `GuiLvcProjectController::promptDeleteLatestVersion`. It does not update the history or selection itself; the resulting workflow calls back into `GuiLvcProjectManager.refreshHistory`, which in turn calls this list's `refreshHistory`.

---

## 15. `getAllEntries()`

```java
protected Collection<LvcCommitInfo> getAllEntries()
```

Returns `historySupplier.get()` directly, without copying, sorting or null-checking. The base class calls this from `refreshEntries()` to repopulate `listContents`, then applies `entryMatchesFilter` for each entry; the returned collection is therefore expected to be the screen's current history snapshot and stable for the duration of the call.

---

## 16. `entryMatchesFilter()`

```java
protected boolean entryMatchesFilter(LvcCommitInfo entry, String filterText)
```

The filter is token-based and conjunctive. The method trims `filterText`, lower-cases it with `Locale.ROOT` and splits on `\\s+`; it lower-cases the entry's `message() + "\n" + description() + "\n" + author()` into one searchable text and the `id()` and `shortId()` into separate hash strings. Each non-empty token must be contained in the text, or be a prefix of the short hash, or be a prefix of the full hash; the first token that matches none of the three rejects the entry.

Two consequences are deliberate: typing a fragment from the middle of a hash does not match (hashes use `startsWith`, text uses `contains`), and an all-whitespace filter produces a single empty token that is skipped, so everything matches. The method assumes all compared strings are non-null.

---

## 17. `onMouseClickedSearchBar()`

```java
protected boolean onMouseClickedSearchBar(MouseButtonEvent click, boolean doubleClick)
```

Wraps the base search-bar click handling: when the base reports that it handled the click, the method calls `retainVisibleSelection()` before returning `true`. This keeps the selected commit anchored while the search box's state changes, even when the contents were re-filtered as part of that handling.

---

## 18. `onKeyTypedSearchBar()`

```java
protected boolean onKeyTypedSearchBar(KeyEvent input)
```

Wraps the base search-bar key handling and calls `retainVisibleSelection()` when the key was accepted, so navigating in or editing the filter does not silently drop the selection. It returns the base result unchanged.

---

## 19. `onCharTypedSearchBar()`

```java
protected boolean onCharTypedSearchBar(CharacterEvent input)
```

Same pattern as the key hook for typed characters: it delegates to the base, and when a character was accepted it re-anchors the selection through `retainVisibleSelection()`, keeping the selected commit selected while typed characters change the filter.

---

## 20. `drawContents()`

```java
public void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

This override replaces the base contents painting completely. It draws an outlined box at `posX`, `posY`, `browserWidth`, `browserHeight` with fill `0xB0000000` and outline `0xFF999999`, then calls `drawHistoryContents` for rows, scrollbar and search bar. If `listContents` is empty it prints a left-aligned message at `posX + 6`, `posY + SEARCH_OFFSET_Y + 5`: `"gitmatica.gui.label.lvc_project.history_empty"` when `historySupplier.get()` is empty (no commits at all) and `"gitmatica.gui.label.lvc_project.history_no_matches"` otherwise (filter hid everything), both in `0xFFAAAAAA`. `partialTicks` is unused.

Because the base implementation is not called, the class must maintain the mirrored scrollbar, the hover widget and the row widgets itself; those responsibilities are spread across `drawHistoryContents`, `updateHistoryScrollbar` and `syncListScrollFromHistoryScrollbar`.

---

## 21. `drawHistoryContents()`

```java
private void drawHistoryContents(GuiContext ctx, int mouseX, int mouseY)
```

Iterates `listWidgets` in order. For each row it reads the entry, computes `selected` as membership in `selectedEntries` when `allowMultiSelection` is set or as equality with `getLastSelectedEntry()` otherwise, renders the row with that flag, and remembers the row as `hovered` when `isMouseOver` reports the cursor on it. The last row under the mouse wins.

After the loop it calls `updateHistoryScrollbar()`, renders `historyScrollbar` and `searchBar`, and resolves `hoveredWidget`: the hovered row when there is one, otherwise the search bar when the cursor is over it, otherwise `null`. The widgets are read from `listWidgets` and never created here, so a missing refresh leaves the area empty rather than materializing rows.

---

## 22. `updateHistoryScrollbar()`

```java
private void updateHistoryScrollbar()
```

Copies the list state into the custom scrollbar: `setRange(listContents.size(), maxVisibleBrowserEntries)` sets content and viewport sizes, and `setValue(scrollBar.getValue())` mirrors the base offset. `WidgetLvcVerticalScrollbar` clamps the value in both setters, so a shrinking list cannot leave a stale offset behind. The method is called before click/drag handling and once per painted frame, which keeps the thumb geometry correct without a change listener.

---

## 23. `syncListScrollFromHistoryScrollbar()`

```java
private void syncListScrollFromHistoryScrollbar()
```

Reads the custom scrollbar value and, when it differs from the inherited `scrollBar.getValue()`, writes it to `scrollBar`, records it in `lastScrollbarPosition` and calls `reCreateListEntryWidgets()` to materialize the newly visible row range. The equality check avoids rebuilding widgets on every click or drag event that did not actually move the offset. The method is the only path that scrolls the list from the custom scrollbar.

---

## 24. `createListEntryWidget()`

```java
protected WidgetLvcCommitHistoryEntry createListEntryWidget(int x, int y, int listIndex,
                                                             boolean isOdd, LvcCommitInfo entry)
```

Factory called by the base class whenever it needs a row widget. It builds `new WidgetLvcCommitHistoryEntry(x, y, browserEntryWidth, getBrowserEntryHeightFor(entry), isOdd, entry, listIndex, this)`, handing the row the list itself so the undo button can call back into `canUndo` and `undo`. The row width always comes from `browserEntryWidth` (maintained by `setSize`), not from the widget's outer width, which keeps the scrollbar gutter clear.

---

## 25. `retainVisibleSelection()`

```java
private void retainVisibleSelection()
```

Re-resolves the selection from the screen's current commit. It takes `selectedCommitSupplier.get()`, maps its id through `indexOf`, and calls `selectIndex` with that index, or with `0` when the filtered list is non-empty, or with `-1` when it is empty. The method never clears the filter and never reads `pendingFocusedCommitId`; it is the generic "keep the same commit after the contents changed" helper used by the search-bar hooks.

---

## 26. `indexOf()`

```java
private int indexOf(@Nullable String commitId)
```

Returns `-1` immediately for a `null` id, otherwise scans `listContents` in order and returns the first index whose `LvcCommitInfo.id()` is `String.equals` to `commitId`. The comparison is exact and case-sensitive, so short hashes are not matched here; the callers supply full commit ids. A missing commit yields `-1`, which the callers interpret as "not visible".

---

## 27. `selectIndex()`

```java
private void selectIndex(int index)
```

Two branches. An index outside `[0, listContents.size())` clears the selection with `clearSelection()`, notifies `selectionConsumer` with `null` directly, resets `scrollBar.setValue(0)` and calls `reCreateListEntryWidgets()` so no row is drawn as selected. A valid index first brings the row into view without unnecessary movement: if it lies above the current offset it scrolls to `index`, and if it lies at or below `offset + maxVisibleBrowserEntries` it scrolls to `max(0, index - maxVisibleBrowserEntries + 1)`, placing the row at the bottom edge. It then records the selection with `setLastSelectedEntry(listContents.get(index), index)` and rebuilds the widgets; the invalid branch notifies the consumer directly because it has no entry to hand to the selection setter.

---

## 28. `WidgetLvcCommitSearchBar()`

```java
private WidgetLvcCommitSearchBar(int x, int y, int width, int height)
```

Private constructor of the nested search bar. It calls `super(x, y, width, height, 0, Icons.FILE_ICON_SEARCH, LeftRight.LEFT)`, then pins the search icon at `(x + 4, y + 3)`, centers the text box vertically with `searchBox.setY(y + (height - fontHeight) / 2)`, removes the text box border, limits input to 128 characters and sets `0xFFFFFFFF` for editable and `0xFFAAAAAA` for uneditable text. The subclass is private because only the outer list constructs it, and it exists to own this styling plus a custom `render`.

---

## 29. `render()` (WidgetLvcCommitSearchBar)

```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

The override stores `ctx` in the inherited `guiContext` hook and draws the bar manually: an outlined box at `x`, `y`, `width`, `height` with fill `0xA0000000` and outline `0xFF999999`, then `iconSearch.render(ctx, true, false)`. Only when `searchOpen` is true does it extract the text box's render state with `ctx.getGuiGraphics()`; a closed bar therefore shows no text. `selected` is unused, and `mouseX`/`mouseY` are forwarded to the text box.

---

## 30. `clearFilter()` (WidgetLvcCommitSearchBar)

```java
private void clearFilter()
```

Empties the query with `searchBox.setValue("")`. It deliberately does not refresh the list, because the only caller (`refreshHistory`) needs to clear the filter and then run `refreshEntries()` itself before retrying `indexOf`; refreshing inside the setter would rebuild the entries twice.

---

## 31. `blur()` (WidgetLvcCommitSearchBar)

```java
private void blur()
```

Clears the text box focus with `searchBox.setFocused(false)` while leaving the query text and the filtered rows intact. It is reached from the outer `blurSearch`, which the screen calls through `blurBranchOverlayInputs` before branch dialogs and dropdowns take over input.
