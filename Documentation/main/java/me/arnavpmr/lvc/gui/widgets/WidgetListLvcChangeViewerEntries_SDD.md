# WidgetListLvcChangeViewerEntries — Software Detailed Design

> **API Documentation:** [WidgetListLvcChangeViewerEntries.md](./WidgetListLvcChangeViewerEntries.md)  
> **Source File:** [WidgetListLvcChangeViewerEntries.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetListLvcChangeViewerEntries.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `drawContents()`](#6-drawcontents)
- [7. `shouldRenderHoverStuff()`](#7-shouldrenderhoverstuff)
- [8. `offsetSelectionOrScrollbar()`](#8-offsetselectionorscrollbar)
- [9. `createHeaderWidget()`](#9-createheaderwidget)
- [10. `refreshBrowserEntries()`](#10-refreshbrowserentries)
- [11. `createListEntryWidget()`](#11-createlistentrywidget)
- [12. `addGroup()`](#12-addgroup)
- [13. `hoveredInventoryPreview()`](#13-hoveredinventorypreview)


## Usage

`GuiLvcChangeViewer.createListWidget` instantiates this list when the change-viewer screen is opened, passing the GUI as both the `LvcChangeViewerView` and the `ISelectionListener`. The instance lives only for that screen; all of its work happens on the client render thread during refresh and drawing, and it performs no repository or network access. The static `lastScrollbarPosition` deliberately outlives the instance so reopening the viewer resumes near the previous scroll offset.

---

## 1. Overview

`WidgetListLvcChangeViewerEntries` adapts the viewer's hierarchical diff model to malilib's flat `WidgetListBase` row protocol. The view exposes `List<Group<Entry>>` with per-kind entry lists plus independent visibility and expansion flags; this class projects that hierarchy into `LvcChangeEntry` rows (`GROUP`, `KIND`, `DATA`, `HEADER`, `EMPTY`) and lets [`WidgetLvcChangeViewerEntry`](WidgetLvcChangeViewerEntry.md) render each one. It also owns two pieces of cross-cutting behavior: the header row is created through `createHeaderWidget`, and inventory previews are resolved centrally so a row's tooltip can be pinned (`lockedInventoryPreview`) or shown on hover.

Invariants: exactly one header row is present and only when it fits; every visible group contributes a group row; a kind row appears only if the kind is visible, the group contains entries of that kind, and the group is expanded; data rows appear only under an expanded kind; group numbers count all groups, not just visible ones; `scrollbarRestored` flips only after a successful restore.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetListLvcChangeViewerEntries.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetListLvcChangeViewerEntries.java
skinparam packageStyle rectangle

rectangle "WidgetListLvcChangeViewerEntries.java" <<FileLevel>> as file_WidgetListLvcChangeViewerEntries {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetListLvcChangeViewerEntries {
    component "WidgetListLvcChangeViewerEntries.java::<b>WidgetListLvcChangeViewerEntries()</b>" <<FunctionLevel>> as m_1
    component "WidgetListLvcChangeViewerEntries.java::<b>addGroup()</b>" <<FunctionLevel>> as m_2
    component "WidgetListLvcChangeViewerEntries.java::<b>createHeaderWidget()</b>" <<FunctionLevel>> as m_3
    component "WidgetListLvcChangeViewerEntries.java::<b>createListEntryWidget()</b>" <<FunctionLevel>> as m_4
    component "WidgetListLvcChangeViewerEntries.java::<b>drawContents()</b>" <<FunctionLevel>> as m_5
    component "WidgetListLvcChangeViewerEntries.java::<b>hoveredInventoryPreview()</b>" <<FunctionLevel>> as m_6
    component "WidgetListLvcChangeViewerEntries.java::<b>offsetSelectionOrScrollbar()</b>" <<FunctionLevel>> as m_7
    component "WidgetListLvcChangeViewerEntries.java::<b>refreshBrowserEntries()</b>" <<FunctionLevel>> as m_8
    component "WidgetListLvcChangeViewerEntries.java::<b>shouldRenderHoverStuff()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "WidgetLvcChangeViewerEntry()" as ext_9
cloud "clear()" as ext_13
cloud "data()" as ext_7
cloud "empty()" as ext_16
cloud "entries()" as ext_4
cloud "getMaxValue()" as ext_17
cloud "getValue()" as ext_12
cloud "group()" as ext_1
cloud "header()" as ext_8
cloud "isGroupExpanded()" as ext_2
cloud "isGroupVisible()" as ext_15
cloud "isKindExpanded()" as ext_6
cloud "isKindVisible()" as ext_3
cloud "kind()" as ext_5
cloud "lockedInventoryPreview()" as ext_10
cloud "renderPreviewTooltip()" as ext_11
cloud "setValue()" as ext_18
cloud "spatialGroups()" as ext_14

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_3 <--> m_4
m_3 --> ext_8
m_4 --> ext_9
m_5 --> m_5
m_5 --> ext_10
m_5 <--> m_6
m_5 --> ext_11
m_5 --> ext_12
m_6 <--> m_6
m_7 --> m_7
m_7 --> ext_12
m_8 --> ext_13
m_8 --> ext_14
m_8 --> ext_15
m_8 --> m_2
m_8 --> ext_16
m_8 --> ext_17
m_8 --> ext_18
m_9 --> ext_10
@enduml
```

PlantUML sources: [light theme](WidgetListLvcChangeViewerEntries_decomposition_light.puml) · [dark theme](WidgetListLvcChangeViewerEntries_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import javax.annotation.Nullable;

import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Group;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Kind;
import me.arnavpmr.lvc.diff.LvcVerifierDiffGroups.Entry;

import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryOverlay;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryPreview;
import fi.dy.masa.malilib.gui.interfaces.ISelectionListener;
import fi.dy.masa.malilib.gui.widgets.WidgetListBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.StringUtils;
```

- `javax.annotation.Nullable`  -  marks the nullable return of `hoveredInventoryPreview`.
- `LvcSpatialDiffGroups.Group` / `.Kind`  -  the group and change-kind model that is flattened into rows.
- `LvcVerifierDiffGroups.Entry`  -  per-kind mismatch entries consumed by `addGroup`.
- `VerifierInventoryOverlay` / `VerifierInventoryPreview`  -  draws the before/after inventory tooltip once a preview is resolved.
- `ISelectionListener`, `WidgetListBase`, `GuiContext`  -  malilib list base class, selection callback contract and render context.
- `StringUtils`  -  translation of the empty-category label.

---

## 3. Class Declaration

```java
public class WidgetListLvcChangeViewerEntries
        extends WidgetListBase<LvcChangeEntry, WidgetLvcChangeViewerEntry>
{
```

A concrete, non-final list widget: it fixes the entry type parameters to `LvcChangeEntry`/`WidgetLvcChangeViewerEntry` and overrides only the hooks the change viewer needs, leaving scrolling, selection bookkeeping and row layout to `WidgetListBase`.

---

## 4. Instance Fields

```java
private static int lastScrollbarPosition;
private final LvcChangeViewerView view;
private boolean scrollbarRestored;
```

| Field | Type | Description |
|-------|------|-------------|
| `lastScrollbarPosition` | `int` | Static memory of the last scrollbar value, written by `drawContents` and `offsetSelectionOrScrollbar` and read once per instance by `refreshBrowserEntries`; defaults to `0`. |
| `view` | [`LvcChangeViewerView`](LvcChangeViewerView.md) | Read-only data source assigned in the constructor; queried on every refresh and draw. |
| `scrollbarRestored` | `boolean` | Guards the one-time scroll restore; a restore attempt is only marked done once the saved position is within the current maximum. |

---

## 5. Constructor

```java
public WidgetListLvcChangeViewerEntries(int x, int y, int width, int height,
                                        LvcChangeViewerView view,
                                        ISelectionListener<LvcChangeEntry> selectionListener)
```

Calls `WidgetListBase(x, y, width, height, selectionListener)`, which sets up the browser geometry, the internal scrollbar and selection handling. It then fixes `browserEntryHeight` at `22`, stores `view` and sets `allowMultiSelection = true`. The constructor does not validate `view` and builds no rows: `refreshBrowserEntries` is invoked later by the base list.

---

## 6. `drawContents()`

```java
public void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

First delegates all row painting, scrolling and hover handling to `WidgetListBase.drawContents`. It then resolves an inventory preview: `view.lockedInventoryPreview()` wins, otherwise `hoveredInventoryPreview(mouseX, mouseY)` scans the built row widgets. When a preview exists, `VerifierInventoryOverlay.renderPreviewTooltip` draws the two-column comparison centered on screen using `gitmatica.gui.label.lvc_change_viewer.before` and `gitmatica.gui.label.lvc_change_viewer.after`. Finally the current `scrollBar.getValue()` is copied into the static `lastScrollbarPosition`, which makes every rendered frame a checkpoint for the next viewer instance.

---

## 7. `shouldRenderHoverStuff()`

```java
protected boolean shouldRenderHoverStuff()
```

Returns `view.lockedInventoryPreview() == null`. While a preview is pinned, the base list must not draw competing hover decoration; once the lock is released the normal hover rendering resumes. The check is re-evaluated every frame, so the transition needs no explicit invalidation.

---

## 8. `offsetSelectionOrScrollbar()`

```java
protected void offsetSelectionOrScrollbar(int amount, boolean changeSelection)
```

Calls the base implementation to move selection and/or scrollbar, then records `scrollBar.getValue()` in `lastScrollbarPosition`. This is the keyboard-scrolling path (mouse dragging is covered by `drawContents`), so both input routes update the same remembered position.

---

## 9. `createHeaderWidget()`

```java
protected WidgetLvcChangeViewerEntry createHeaderWidget(int x, int y, int listIndexStart,
                                                        int usableHeight, int usedHeight)
```

Base-class hook for the list's header row. It reserves one `browserEntryHeight` row and returns `null` when `usedHeight + height > usableHeight`, which suppresses the header instead of clipping it. Otherwise it builds the row through `createListEntryWidget(x, y, listIndexStart, true, LvcChangeEntry.header())`, marking it as an odd/shaded row; `WidgetLvcChangeViewerEntry` recognises the `HEADER` type and paints the three column captions and sort arrow.

---

## 10. `refreshBrowserEntries()`

```java
protected void refreshBrowserEntries()
```

The flattening algorithm: clear `listContents`; iterate `view.spatialGroups()` with `groupNumber` starting at `1`; for each group call `addGroup` only when `view.isGroupVisible(group)` is true, but increment `groupNumber` regardless so labels stay stable when filters hide groups. If no group was visible, add a single `EMPTY` row carrying the translated `gitmatica.gui.label.lvc_change_viewer.empty_category` text. Call `reCreateListEntryWidgets` to materialise row widgets, then perform the one-time scroll restore: if `scrollbarRestored` is false and `lastScrollbarPosition <= scrollBar.getMaxValue()`, set the scrollbar value, mark the flag and rebuild the row widgets a second time so the offset is applied. If the saved position is out of range the flag stays false, allowing a later refresh with more content to retry.

---

## 11. `createListEntryWidget()`

```java
protected WidgetLvcChangeViewerEntry createListEntryWidget(int x, int y, int listIndex,
                                                           boolean isOdd, LvcChangeEntry entry)
```

Factory for every row (including the header). It forwards the list's `browserEntryWidth`, the height from `getBrowserEntryHeightFor(entry)` and the row parity to the [`WidgetLvcChangeViewerEntry`](WidgetLvcChangeViewerEntry.md) constructor together with `this`, the view, the entry and the list index. The row keeps those references for the rest of its life, so the view used here must be the same instance the list was built with.

---

## 12. `addGroup()`

```java
private void addGroup(Group<Entry> group, int groupNumber)
```

Appends the group row via `LvcChangeEntry.group(group, groupNumber)` and returns immediately if `view.isGroupExpanded(group.anchor())` is false. It then iterates `Kind.values()` in declaration order; a kind is skipped when `view.isKindVisible(kind)` is false or `group.entries(kind)` is empty. Each surviving kind contributes `LvcChangeEntry.kind(group, groupNumber, kind)`, and only when `view.isKindExpanded(group.anchor(), kind)` is true are the individual entries appended as `LvcChangeEntry.data(...)` rows. Expansion and visibility are therefore evaluated per group/kind at refresh time, not cached.

---

## 13. `hoveredInventoryPreview()`

```java
@Nullable
private VerifierInventoryPreview hoveredInventoryPreview(int mouseX, int mouseY)
```

Walks the live `listWidgets` and asks each `WidgetLvcChangeViewerEntry.hoveredInventoryPreview(mouseX, mouseY)` for a preview, returning the first non-null result. Rows only report a preview for `DATA` + `INVENTORIES_CHANGED` entries with a mismatch, and they exclude the hide-button area. Returns `null` when the cursor is over no row or the hovered row has no inventory diff.
