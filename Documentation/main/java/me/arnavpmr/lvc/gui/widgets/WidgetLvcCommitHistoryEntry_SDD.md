# WidgetLvcCommitHistoryEntry — Software Detailed Design

> **API Documentation:** [WidgetLvcCommitHistoryEntry.md](./WidgetLvcCommitHistoryEntry.md)  
> **Source File:** [WidgetLvcCommitHistoryEntry.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitHistoryEntry.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `canSelectAt()`](#6-canselectat)
- [7. `render()`](#7-render)
- [8. `drawCommitText()`](#8-drawcommittext)


## Usage

[`WidgetLvcCommitHistoryList`](WidgetLvcCommitHistoryList.md) constructs one entry widget per visible row from `createListEntryWidget`, which happens every time the list rebuilds its visible entries (scrolling, filtering, or a history refresh). Each widget is held in the list's `listWidgets` until the next rebuild and is discarded after that, so it never outlives a single layout pass. Construction, rendering, and clicks all run on the client thread; the widget reads only the immutable `LvcCommitInfo` and never opens the repository, so it has no epoch or thread-safety obligations. The undo button's presence is decided once, at construction time, from the list's predicate.

---

## 1. Overview

`WidgetLvcCommitHistoryEntry` is the visual row for one commit in the project manager's history panel. The panel is narrow and every row is only 18 pixels tall (the list's `browserEntryHeight`), so the row packs three pieces of information into a single line: the commit message, the author, and the short hash. The hash is right-aligned and the message is clipped against it, which keeps the hashes vertically aligned across all rows and makes scanning the history easy.

The second responsibility is the undo affordance. The row does not decide whether undo is allowed; `WidgetLvcCommitHistoryList.canUndo` forwards to a predicate supplied by `GuiLvcProjectManager`, which accepts only the newest commit when the history has more than one entry and HEAD is attached. When accepted, the constructor adds a 16×16 button at the right side of the row and draws a scaled undo icon over it; a click on that button calls `undo`, which forwards to the controller's delete-latest-version prompt. `canSelectAt` exists to keep that button click from also selecting the row.

The remaining layout invariant is that the text region and the hash region never overlap. `drawCommitText` computes the hash x first, derives the available text width from it, and clamps that width at 20 pixels; if the author consumes everything, the title degrades to an empty string rather than being drawn over the hash.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcCommitHistoryEntry.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitHistoryEntry.java
skinparam packageStyle rectangle

rectangle "WidgetLvcCommitHistoryEntry.java" <<FileLevel>> as file_WidgetLvcCommitHistoryEntry {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcCommitHistoryEntry {
    component "WidgetLvcCommitHistoryEntry.java::<b>WidgetLvcCommitHistoryEntry()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcCommitHistoryEntry.java::<b>canSelectAt()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcCommitHistoryEntry.java::<b>drawCommitText()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcCommitHistoryEntry.java::<b>render()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "addButton()" as ext_2
cloud "canUndo()" as ext_1
cloud "ellipsizeToWidth()" as ext_5
cloud "isMouseOver()" as ext_7
cloud "message()" as ext_6
cloud "renderScaledAt()" as ext_8
cloud "shortId()" as ext_4
cloud "undo()" as ext_3

m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
m_2 <--> m_2
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_4 --> ext_7
m_4 --> m_3
m_4 --> m_4
m_4 --> ext_8
@enduml
```

PlantUML sources: [light theme](WidgetLvcCommitHistoryEntry_decomposition_light.puml) · [dark theme](WidgetLvcCommitHistoryEntry_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import javax.annotation.Nullable;
import net.minecraft.client.input.MouseButtonEvent;
import me.arnavpmr.lvc.git.LvcCommitInfo;
import me.arnavpmr.lvc.gui.LvcGuiText;
import me.arnavpmr.lvc.gui.GitmaticaIcons;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.widgets.WidgetListEntryBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- `javax.annotation.Nullable`  -  marks `undoButton` as absent on rows that cannot be undone.
- `MouseButtonEvent`  -  the click payload inspected by `canSelectAt`.
- `LvcCommitInfo`  -  the record the row renders, also the type parameter of the base class.
- `LvcGuiText`  -  `ellipsizeToWidth` for the message and author columns.
- `GitmaticaIcons`  -  the `UNDO` sprite drawn over the button.
- `ButtonGeneric`  -  the undo button added to the base entry widget.
- `WidgetListEntryBase`  -  base class providing `entry`, `listIndex`, `addButton`, `render`, and `canSelectAt`.
- `GuiContext` / `RenderUtils`  -  render context plus rectangle and outline helpers.
- `StringUtils`  -  translation of the undo button's hover text.

---

## 3. Class Declaration

```java
public class WidgetLvcCommitHistoryEntry extends WidgetListEntryBase<LvcCommitInfo>
{
```

A non-final list-entry widget parameterised on `LvcCommitInfo`. The base class owns the entry reference, the list index, the child-button list, and the default selection logic; this class adds the commit-specific painting and the optional undo button. It overrides `canSelectAt` and `render` and adds one private drawing helper.

---

## 4. Instance Fields

```java
private static final int TITLE_MAX_WIDTH;
private static final int AUTHOR_MAX_WIDTH;
private static final int UNDO_BUTTON_SIZE;
private static final int UNDO_ICON_SIZE;
private static final int HASH_SCROLLBAR_GUTTER;
private static final int UNDO_SCROLLBAR_INSET;
private final WidgetLvcCommitHistoryList list;
private final boolean isOdd;
@Nullable private final ButtonGeneric undoButton;
```

| Field | Type | Description |
|-------|------|-------------|
| `TITLE_MAX_WIDTH` | `int` | `132`; cap for the message column before the remaining width is taken into account. |
| `AUTHOR_MAX_WIDTH` | `int` | `72`; cap for the author column, including its leading space. |
| `UNDO_BUTTON_SIZE` | `int` | `16`; side of the undo button and the icon centring reference. |
| `UNDO_ICON_SIZE` | `int` | `12`; side the icon is scaled to. |
| `HASH_SCROLLBAR_GUTTER` | `int` | `9`; right-edge reservation for the list scrollbar when there is no undo button. |
| `UNDO_SCROLLBAR_INSET` | `int` | `20`; distance of the undo button from the row's right edge. |
| `list` | `WidgetLvcCommitHistoryList` | Parent list, assigned once; used for `canUndo` during construction and by the button listener for `undo`. |
| `isOdd` | `boolean` | Row parity for the zebra background; assigned once. |
| `undoButton` | `ButtonGeneric` | The registered button, or null. Written once in the constructor and read by all three methods below. |

---

## 5. Constructor

```java
public WidgetLvcCommitHistoryEntry(int x, int y, int width, int height, boolean isOdd,
                                   LvcCommitInfo entry, int listIndex,
                                   WidgetLvcCommitHistoryList list)
```

The constructor first delegates to `super(x, y, width, height, entry, listIndex)`, which stores the entry and index and prepares the child-button list, then assigns `list` and `isOdd`. The undo branch is driven by `this.list.canUndo(entry)`: when true, a `ButtonGeneric` is created at `x + width - UNDO_SCROLLBAR_INSET`, `y + 1`, with `UNDO_BUTTON_SIZE` for both dimensions, an empty label, and `StringUtils.translate("gitmatica.gui.label.lvc_project.delete_latest_version")` as its hover text; `addButton` registers it with a listener that ignores both its button and mouse-button arguments and calls `this.list.undo(entry)`, and the returned instance is stored in `undoButton`. When the predicate is false the field stays null and no button is registered. The position is absolute (not relative to the row), which is why the constructor needs the row's `x` and `y`.

---

## 6. `canSelectAt()`

```java
public boolean canSelectAt(MouseButtonEvent click)
```

Combines the base selection test with a horizontal guard: `(this.undoButton == null || click.x() < this.undoButton.getX()) && super.canSelectAt(click)`. Clicks at or to the right of the button's left edge are therefore reserved for the button, so pressing undo does not also change the selected commit. When the row has no button, the first clause short-circuits to `true` and only the base test decides. Only the x coordinate is checked here; the y coordinate is constrained by the row bounds that the caller already tested.

---

## 7. `render()`

```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Selects the fill colour from the row parity (`0xA0101010` odd, `0xA0303030` even) and overrides it with `0xA0707070` when the row is selected or hovered, then fills the row with `RenderUtils.drawRect`. Selected rows also receive a `0xFFE0E0E0` outline via `RenderUtils.drawOutline`. The order after that is significant: `drawCommitText` paints the text first, `super.render` paints the registered undo button (and any other child widgets) above it, and the icon is drawn last so `GitmaticaIcons.UNDO.renderScaledAt` appears on top at `buttonX + (UNDO_BUTTON_SIZE - UNDO_ICON_SIZE) / 2` and the same offset vertically. Because the button is a real child widget, malilib's base hover and click routing apply to it; the icon itself is not interactive.

---

## 8. `drawCommitText()`

```java
private void drawCommitText(GuiContext ctx)
```

Implements the single-line layout. The text origin is `this.x + 4`, `this.y + 5`. The hash's right edge is `undoButton.getX() - 4` when the button exists, otherwise `this.x + this.width - HASH_SCROLLBAR_GUTTER`, so the hash never slides under the button or the scrollbar. The hash is right-aligned by subtracting `getStringWidth(entry.shortId())`, and `availableTextWidth = max(20, hashX - textX - 6)` reserves a 6-pixel gap before it. The author string is `" " + entry.author()` so the message and author are visually separated, and is ellipsized to `min(AUTHOR_MAX_WIDTH, availableTextWidth)`; the title budget is `min(TITLE_MAX_WIDTH, max(0, availableTextWidth - clippedAuthorWidth))` and the title is drawn as `""` when that is zero. Finally the three strings are drawn in one pass: title in `0xFFFFFFFF`, author in `0xFF7A7A7A` starting at the title's measured end, and hash in `0xFFFFD36A` at the computed hash x. No state is mutated and the entry record is only read.
