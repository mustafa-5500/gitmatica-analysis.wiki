# WidgetLvcCommitMetadataPanel — Software Detailed Design

> **API Documentation:** [WidgetLvcCommitMetadataPanel.md](./WidgetLvcCommitMetadataPanel.md)  
> **Source File:** [WidgetLvcCommitMetadataPanel.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitMetadataPanel.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `resetScroll()`](#6-resetscroll)
- [7. `onMouseClickedImpl()`](#7-onmouseclickedimpl)
- [8. `onMouseDragged()`](#8-onmousedragged)
- [9. `onMouseReleasedImpl()`](#9-onmousereleasedimpl)
- [10. `onMouseScrolledImpl()`](#10-onmousescrolledimpl)
- [11. `render()`](#11-render)
- [12. `createLines()`](#12-createlines)
- [13. `addInlineLine()`](#13-addinlineline)
- [14. `addWrappedInlineLine()`](#14-addwrappedinlineline)
- [15. `addBlockLines()`](#15-addblocklines)
- [16. `getTextWidth()`](#16-gettextwidth)
- [17. `getViewportHeight()`](#17-getviewportheight)
- [18. `getContentHeight()`](#18-getcontentheight)
- [19. `CommitMetadataLine`](#19-commitmetadataline)


## Usage

`GuiLvcProjectManager.initGui()` adds one instance as a widget on the sidebar, sized by `getSidebarX()`/`getSidebarWidth()`/`getInfoPanelHeight()` and fed `() -> this.selectedCommit`; `onSelectionChange` calls `resetScroll()` when the selected commit id changes, and `initGui` builds a fresh panel on every screen rebuild. The panel runs entirely on the client render thread, reads its commit from the supplier during each `render` call, and never triggers repository access — the manager loads `LvcCommitInfo` elsewhere and publishes it through `selectedCommit`.

---

## 1. Overview

`WidgetLvcCommitMetadataPanel` is the commit-inspector half of the project manager sidebar: a bordered box with a fixed-width vertical scrollbar that prints the selected commit's message, author, time, short id, optional description and change summary. It exists so the sidebar can show commit details without duplicating layout maths in the screen class: the panel owns text wrapping, ellipsizing, clipping, line metrics and wheel/drag scrolling.

The data flow is one-way and pull-based. `render` asks `selectedCommitSupplier` for the current [`LvcCommitInfo`](../../git/LvcCommitInfo.md), converts it into a list of pre-measured `CommitMetadataLine`s, measures the total height, publishes that range to its [`WidgetLvcVerticalScrollbar`](WidgetLvcVerticalScrollbar.md), clips the text area with a `ScreenRectangle` scissor, and draws lines offset by the scrollbar value. The scrollbar is a child widget in all but name: every input hook (`onMouseClickedImpl`, `onMouseDragged`, `onMouseReleasedImpl`, `onMouseScrolledImpl`) forwards to it.

The protected invariants are: text never paints outside the text column (scissor), the scrollbar range is recomputed from the same line list that is drawn, so the thumb always matches the content, and a `null` commit produces an explicit empty state rather than a blank box. Failure is not modelled: every label goes through `StringUtils.translate`, and a missing description or changes value is substituted with translated text.

Nested types:

- `CommitMetadataLine`  -  private record `(String label, @Nullable String value, int indent, int valueOffset)` describing one pre-measured display line.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcCommitMetadataPanel.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitMetadataPanel.java
skinparam packageStyle rectangle

rectangle "WidgetLvcCommitMetadataPanel.java" <<FileLevel>> as file_WidgetLvcCommitMetadataPanel {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcCommitMetadataPanel {
    component "WidgetLvcCommitMetadataPanel.java::<b>CommitMetadataLine()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcCommitMetadataPanel.java::<b>WidgetLvcCommitMetadataPanel()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcCommitMetadataPanel.java::<b>addBlockLines()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcCommitMetadataPanel.java::<b>addInlineLine()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcCommitMetadataPanel.java::<b>addWrappedInlineLine()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcCommitMetadataPanel.java::<b>createLines()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcCommitMetadataPanel.java::<b>getContentHeight()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcCommitMetadataPanel.java::<b>getTextWidth()</b>" <<FunctionLevel>> as m_8
    component "WidgetLvcCommitMetadataPanel.java::<b>getViewportHeight()</b>" <<FunctionLevel>> as m_9
    component "WidgetLvcCommitMetadataPanel.java::<b>onMouseClickedImpl()</b>" <<FunctionLevel>> as m_10
    component "WidgetLvcCommitMetadataPanel.java::<b>onMouseDragged()</b>" <<FunctionLevel>> as m_11
    component "WidgetLvcCommitMetadataPanel.java::<b>onMouseReleasedImpl()</b>" <<FunctionLevel>> as m_12
    component "WidgetLvcCommitMetadataPanel.java::<b>onMouseScrolledImpl()</b>" <<FunctionLevel>> as m_13
    component "WidgetLvcCommitMetadataPanel.java::<b>render()</b>" <<FunctionLevel>> as m_14
    component "WidgetLvcCommitMetadataPanel.java::<b>resetScroll()</b>" <<FunctionLevel>> as m_15
  }
}

cloud "WidgetLvcVerticalScrollbar()" as ext_1
cloud "ellipsizeToWidth()" as ext_3
cloud "getValue()" as ext_9
cloud "isMouseOver()" as ext_8
cloud "label()" as ext_12
cloud "message()" as ext_4
cloud "offsetValue()" as ext_10
cloud "onMouseClicked()" as ext_6
cloud "onMouseReleased()" as ext_7
cloud "reset()" as ext_13
cloud "setRange()" as ext_11
cloud "shortId()" as ext_5
cloud "wrapTextToWidth()" as ext_2

m_2 --> ext_1
m_3 --> m_1
m_3 --> ext_2
m_4 --> m_1
m_4 --> ext_3
m_5 --> ext_2
m_5 --> m_1
m_6 --> m_5
m_6 --> ext_4
m_6 --> m_4
m_6 --> ext_5
m_6 --> m_3
m_10 --> ext_6
m_11 <--> m_11
m_12 --> ext_7
m_13 --> ext_8
m_13 --> ext_9
m_13 --> ext_10
m_14 --> ext_11
m_14 <--> m_9
m_14 <--> m_8
m_14 <--> m_6
m_14 <--> m_7
m_14 --> ext_9
m_14 --> ext_12
m_14 --> m_14
m_15 --> ext_13
@enduml
```

PlantUML sources: [light theme](WidgetLvcCommitMetadataPanel_decomposition_light.puml) · [dark theme](WidgetLvcCommitMetadataPanel_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Supplier;
import javax.annotation.Nullable;
import net.minecraft.client.gui.navigation.ScreenRectangle;
import net.minecraft.client.input.MouseButtonEvent;

import me.arnavpmr.lvc.git.LvcCommitInfo;
import me.arnavpmr.lvc.gui.LvcGuiText;

import fi.dy.masa.malilib.gui.widgets.WidgetBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- `ArrayList`/`List`  -  the per-frame line list built by `createLines` and the helpers.
- `Supplier`, `Nullable`  -  the lazily pulled selection and the nullable `value` component of `CommitMetadataLine`.
- `ScreenRectangle`  -  clip rectangle for `GuiContext.pushScissor`.
- `MouseButtonEvent`  -  parameter type of the mouse overrides.
- `LvcCommitInfo`  -  the read-only commit view model being rendered.
- `LvcGuiText`  -  `ellipsizeToWidth` and `wrapTextToWidth` used by the line builders.
- Malilib (`WidgetBase`, `GuiContext`, `RenderUtils`, `StringUtils`)  -  base widget, draw context, the outlined box, and translation lookups.

---

## 3. Class Declaration

```java
public class WidgetLvcCommitMetadataPanel extends WidgetBase
{
```

A non-final `WidgetBase` subclass with no interfaces; it owns its scrollbar rather than being one, and exposes only `resetScroll` beyond the inherited widget API.

---

## 4. Instance Fields

```java
private static final int SCROLL_STEP;
private static final int TEXT_PADDING;
private static final int SCROLLBAR_GUTTER_WIDTH;
private static final int SCROLLBAR_TRACK_RIGHT_OFFSET;
private static final int SCROLLBAR_TRACK_WIDTH;
private static final int TEXT_COLOR;
private static final int VALUE_COLOR;
private final Supplier<LvcCommitInfo> selectedCommitSupplier;
private final WidgetLvcVerticalScrollbar scrollbar;
private int contentHeight;
```

| Field | Type | Description |
|-------|------|-------------|
| `SCROLL_STEP` | `int` | `12`; line advance and wheel step. |
| `TEXT_PADDING` | `int` | `6`; text inset on left, top and bottom. |
| `SCROLLBAR_GUTTER_WIDTH` | `int` | `16`; right-hand space excluded from the text width. |
| `SCROLLBAR_TRACK_RIGHT_OFFSET` | `int` | `9`; scrollbar X offset from the right edge. |
| `SCROLLBAR_TRACK_WIDTH` | `int` | `4`; scrollbar width. |
| `TEXT_COLOR` | `int` | `0xFFB0B0B0`; label and block text colour. |
| `VALUE_COLOR` | `int` | `0xFFFFFFFF`; inline value colour. |
| `selectedCommitSupplier` | `Supplier<LvcCommitInfo>` | Final, called on every `render`; may return `null`. |
| `scrollbar` | `WidgetLvcVerticalScrollbar` | Final child created in the constructor; range updated each frame. |
| `contentHeight` | `int` | Mutable cache of the last measured content height; written in `render` and not read. |

---

## 5. Constructor

```java
public WidgetLvcCommitMetadataPanel(int x, int y, int width, int height,
                                    Supplier<LvcCommitInfo> selectedCommitSupplier)
```

Stores the supplier and constructs the scrollbar once: X is `x + width - SCROLLBAR_TRACK_RIGHT_OFFSET`, Y is `y + TEXT_PADDING`, width is `SCROLLBAR_TRACK_WIDTH` and height is `Math.max(0, height - TEXT_PADDING * 2)`, so the track spans exactly the text viewport. Nothing else is initialised: the scrollbar's range stays `(0, 0)` and `contentHeight` stays `0` until the first `render`, which means the scrollbar is invisible until content has been measured.

---

## 6. `resetScroll()`

```java
public void resetScroll()
```

Calls `scrollbar.reset()`, which zeroes the value and clears the drag flag; the next `render` re-establishes the range, so the new commit starts at its first line. The manager invokes it only when the selected commit id actually changed, avoiding a scroll reset on identical re-selection.

---

## 7. `onMouseClickedImpl()`

```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

Forwards the click to `scrollbar.onMouseClicked`, whose `onMouseClickedImpl` accepts only left clicks inside the visible track, jumps the thumb to the cursor and starts dragging; all other clicks return `false`, so the text area does not swallow clicks from the sidebar. The panel performs no hit test of its own.

---

## 8. `onMouseDragged()`

```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

Delegates to `scrollbar.onMouseDragged`, which moves the thumb to the cursor Y only while its own drag flag is set and returns `true` in that case, `false` otherwise.

---

## 9. `onMouseReleasedImpl()`

```java
public void onMouseReleasedImpl(MouseButtonEvent click)
```

Delegates to `scrollbar.onMouseReleased`, which clears the drag flag for left-button releases. It is safe for any release, including one that started outside the panel.

---

## 10. `onMouseScrolledImpl()`

```java
public boolean onMouseScrolledImpl(double mouseX, double mouseY, double horizontalAmount, double verticalAmount)
```

Guards on `isMouseOver((int) mouseX, (int) mouseY)` and `verticalAmount != 0`, then records the old value, applies `scrollbar.offsetValue((int) (-verticalAmount * SCROLL_STEP))` and returns `previous != scrollbar.getValue()`. The negative sign maps a positive (up) scroll to a smaller offset. Because `WidgetLvcVerticalScrollbar.setValue` clamps to `[0, contentHeight - viewportHeight]`, the method returns `false` at both ends, which lets the screen scroll something else instead of consuming the event.

---

## 11. `render()`

```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Order of operations: bail out when `width <= 0` or `height <= 0`; draw the outlined box (`RenderUtils.drawOutlinedBox(ctx, x, y, width, height, 0xA0000000, 0xFF999999)`); read the supplier's commit; on `null`, zero `contentHeight`, set the scrollbar range to `(0, getViewportHeight())`, draw `gitmatica.gui.label.lvc_project.no_commit_selected` at `(textX, textY)` in `0xFFAAAAAA` and return without rendering the scrollbar. With a commit, it builds `lines` via `createLines(commit, getTextWidth())`, computes `contentHeight`, calls `scrollbar.setRange(contentHeight, getViewportHeight())`, pushes a `ScreenRectangle(textX, textY, getTextWidth() + 1, getViewportHeight())` scissor, draws each line at `drawY = textY - scrollbar.getValue()` (label at `textX + indent` in `TEXT_COLOR`, value at `lineX + valueOffset` in `VALUE_COLOR` when non-null) advancing `drawY` by `SCROLL_STEP`, pops the scissor, and renders the scrollbar last so the thumb is not clipped. Line heights are therefore fixed at `SCROLL_STEP` regardless of `fontHeight`; only the measured content height accounts for the last line's glyph height.

---

## 12. `createLines()`

```java
private List<CommitMetadataLine> createLines(LvcCommitInfo commit, int maxWidth)
```

Produces the display list in fixed order: `info_title` + `commit.message()` through `addWrappedInlineLine`; `info_author` + `commit.author()`, `info_date` + `commit.time()` and `info_version` + `commit.shortId()` through `addInlineLine`; the `info_description` block only when `commit.description()` is non-null and not blank; and always the `info_changes` block, whose value falls back to `StringUtils.translate("gitmatica.gui.label.lvc_project.changes_unavailable")` when `commit.changes()` is null or blank. The `subRegionCount` component is not displayed. Each helper receives `maxWidth` unchanged and applies its own deduction.

---

## 13. `addInlineLine()`

```java
private void addInlineLine(List<CommitMetadataLine> lines, String labelKey, String value, int maxWidth)
```

Builds `label = StringUtils.translate(labelKey) + ": "`, measures it with `getStringWidth`, and appends one `CommitMetadataLine(label, ellipsizedValue, 0, labelWidth)` where the value is clipped by `LvcGuiText.ellipsizeToWidth(value, Math.max(20, maxWidth - labelWidth), this::getStringWidth)`. The 20 px floor prevents negative widths on narrow panels, and the ellipsis keeps every inline line at exactly one row.

---

## 14. `addWrappedInlineLine()`

```java
private void addWrappedInlineLine(List<CommitMetadataLine> lines, String labelKey, String value, int maxWidth)
```

Same label construction as `addInlineLine`, but the value is split by `LvcGuiText.wrapTextToWidth(value, Math.max(20, maxWidth - labelWidth), ...)`. Segment 0 is appended on the label line with `valueOffset = labelWidth`; every further segment becomes a `("", segment, labelWidth, 0)` line, whose `indent` aligns the continuation text under the first value. `wrapTextToWidth` never returns an empty list (it yields `[ "" ]` for blank input), so the `get(0)` access is safe.

---

## 15. `addBlockLines()`

```java
private void addBlockLines(List<CommitMetadataLine> lines, String labelKey, String value, int maxWidth)
```

Adds the block heading as `(StringUtils.translate(labelKey) + ":", null, 0, 0)` — a label-only line the renderer skips the value draw for — then wraps the value at `Math.max(20, maxWidth - 12)` with `LvcGuiText.wrapTextToWidth` and appends each segment as `("", segment, 12, 0)`, giving a fixed 12 px indent. Used for the description and changes blocks, whose text can span several lines and must keep paragraph breaks (`\R` splits inside `wrapTextToWidth` produce empty segments, which are preserved as blank lines).

---

## 16. `getTextWidth()`

```java
private int getTextWidth()
```

Returns `Math.max(20, width - TEXT_PADDING - SCROLLBAR_GUTTER_WIDTH)`. The gutter is wider than the 4 px track so text never runs into the scrollbar or the panel border; it is also the width of the scissor rectangle, plus one pixel of slack.

---

## 17. `getViewportHeight()`

```java
private int getViewportHeight()
```

Returns `Math.max(0, height - TEXT_PADDING * 2)`, used both for the scissor and as the scrollbar's viewport, so the measured range and the visible region always use the same number.

---

## 18. `getContentHeight()`

```java
private int getContentHeight(int lineCount)
```

Returns `0` for a non-positive count, otherwise `(lineCount - 1) * SCROLL_STEP + Math.max(0, this.fontHeight - 1)`. The first term is the distance from the first to the last line top, the second approximates the last line's glyph height, so a single-line commit measures less than `SCROLL_STEP` and produces no scrolling.

---

## 19. `CommitMetadataLine`

```java
private record CommitMetadataLine(String label, @Nullable String value, int indent, int valueOffset)
```

A private record holding one display line that has already been translated, wrapped or ellipsized, so `render` performs no string processing. `indent` shifts the whole line from the text origin and `valueOffset` positions the value relative to the indented X; label-only lines use `value == null`, which `render` treats as "draw the label only", and continuation lines use an empty label with the continuation text in `value` plus `indent = labelWidth`. The record has no compact constructor and no extra methods, so it accepts any combination of values; correctness relies on the three helpers being its only producers.
