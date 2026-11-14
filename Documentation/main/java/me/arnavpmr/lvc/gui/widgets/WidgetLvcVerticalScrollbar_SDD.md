# WidgetLvcVerticalScrollbar — Software Detailed Design

> **API Documentation:** [WidgetLvcVerticalScrollbar.md](./WidgetLvcVerticalScrollbar.md)  
> **Source File:** [WidgetLvcVerticalScrollbar.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcVerticalScrollbar.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `setRange()`](#6-setrange)
- [7. `getValue()`](#7-getvalue)
- [8. `setValue()`](#8-setvalue)
- [9. `offsetValue()`](#9-offsetvalue)
- [10. `reset()`](#10-reset)
- [11. `isMouseOver()`](#11-ismouseover)
- [12. `onMouseClickedImpl()`](#12-onmouseclickedimpl)
- [13. `onMouseDragged()`](#13-onmousedragged)
- [14. `onMouseReleasedImpl()`](#14-onmousereleasedimpl)
- [15. `render()`](#15-render)
- [16. `isVisible()`](#16-isvisible)
- [17. `getMaxValue()`](#17-getmaxvalue)
- [18. `getThumbHeight()`](#18-getthumbheight)
- [19. `scrollToMouseY()`](#19-scrolltomousey)


## Usage

[`WidgetLvcCommitMetadataPanel`](WidgetLvcCommitMetadataPanel.md) and [`WidgetLvcCommitHistoryList`](WidgetLvcCommitHistoryList.md) each own one instance for their whole lifetime, create it during GUI construction at hard-coded track coordinates, and keep its range in sync while rendering or refreshing. The widget is not part of the GUI's child-widget tree: the owners render it after their content and forward `onMouseClicked`, `onMouseDragged`, `onMouseReleased` and (in the metadata panel) wheel deltas themselves. Everything runs on the client render thread; the scrollbar holds no reference to the content it scrolls.

---

## 1. Overview

This class factors out the repetitive thumb geometry and drag math that the commit metadata panel and the commit history list both need. It is deliberately passive: it never paints content, never queries a list, and never decides what a "row" is. The owner supplies `contentHeight` and `viewportHeight` in whatever unit makes sense, reads `value` to shift its own drawing, and calls `setRange` again whenever those extents change.

The central invariant is `0 <= value <= getMaxValue()`, enforced by `setRange`, `setValue` and `scrollToMouseY`. Visibility is derived rather than stored: the bar only draws and accepts input when there is overflow (`getMaxValue() > 0`), a positive track height and a positive viewport. Because `getMaxValue()` is positive whenever `render` divides by it, the thumb-position expression cannot divide by zero.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcVerticalScrollbar.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcVerticalScrollbar.java
skinparam packageStyle rectangle

rectangle "WidgetLvcVerticalScrollbar.java" <<FileLevel>> as file_WidgetLvcVerticalScrollbar {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcVerticalScrollbar {
    component "WidgetLvcVerticalScrollbar.java::<b>WidgetLvcVerticalScrollbar()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcVerticalScrollbar.java::<b>getMaxValue()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcVerticalScrollbar.java::<b>getThumbHeight()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcVerticalScrollbar.java::<b>getValue()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcVerticalScrollbar.java::<b>isMouseOver()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcVerticalScrollbar.java::<b>isVisible()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcVerticalScrollbar.java::<b>offsetValue()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcVerticalScrollbar.java::<b>onMouseClickedImpl()</b>" <<FunctionLevel>> as m_8
    component "WidgetLvcVerticalScrollbar.java::<b>onMouseDragged()</b>" <<FunctionLevel>> as m_9
    component "WidgetLvcVerticalScrollbar.java::<b>onMouseReleasedImpl()</b>" <<FunctionLevel>> as m_10
    component "WidgetLvcVerticalScrollbar.java::<b>render()</b>" <<FunctionLevel>> as m_11
    component "WidgetLvcVerticalScrollbar.java::<b>reset()</b>" <<FunctionLevel>> as m_12
    component "WidgetLvcVerticalScrollbar.java::<b>scrollToMouseY()</b>" <<FunctionLevel>> as m_13
    component "WidgetLvcVerticalScrollbar.java::<b>setRange()</b>" <<FunctionLevel>> as m_14
    component "WidgetLvcVerticalScrollbar.java::<b>setValue()</b>" <<FunctionLevel>> as m_15
  }
}

cloud "clamp()" as ext_1

m_3 --> ext_1
m_5 <--> m_6
m_5 <--> m_5
m_6 <--> m_2
m_7 --> m_15
m_8 <--> m_5
m_8 --> m_13
m_9 --> m_13
m_11 <--> m_6
m_11 <--> m_3
m_11 <--> m_2
m_13 <--> m_3
m_13 --> ext_1
m_13 <--> m_2
m_14 --> ext_1
m_14 <--> m_2
m_15 --> ext_1
m_15 <--> m_2
@enduml
```

PlantUML sources: [light theme](WidgetLvcVerticalScrollbar_decomposition_light.puml) · [dark theme](WidgetLvcVerticalScrollbar_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import net.minecraft.client.input.MouseButtonEvent;

import fi.dy.masa.malilib.gui.widgets.WidgetBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
```

- `MouseButtonEvent`  -  normalised click/drag/release event with button id and cursor position.
- `WidgetBase`  -  geometry and the overridable mouse hooks (`onMouseClickedImpl`, `onMouseDragged`, `onMouseReleasedImpl`).
- `GuiContext` / `RenderUtils`  -  draw context and the rectangle primitive used for the track and thumb.

---

## 3. Class Declaration

```java
public class WidgetLvcVerticalScrollbar extends WidgetBase
{
```

A public, non-final widget extending `WidgetBase` so the GUI layer can call `onMouseClicked`, `onMouseDragged` and `onMouseReleased` from the owning panel. It overrides hit testing and the three mouse hooks but adds no new interface.

---

## 4. Instance Fields

```java
private static final int TRACK_COLOR;
private static final int THUMB_COLOR;
private static final int MINIMUM_THUMB_HEIGHT;
private int contentHeight;
private int viewportHeight;
private int value;
private boolean dragging;
```

| Field | Type | Description |
|-------|------|-------------|
| `TRACK_COLOR` | `int` | `0xA0202020`: translucent dark track. |
| `THUMB_COLOR` | `int` | `0xFFE0E0E0`: opaque light thumb. |
| `MINIMUM_THUMB_HEIGHT` | `int` | `14`: floor for the computed thumb height. |
| `contentHeight` | `int` | Caller-reported content extent; initialised to `0` and clamped non-negative by `setRange`. |
| `viewportHeight` | `int` | Visible extent; initialised from the constructor's `height`, then replaced by `setRange`. |
| `value` | `int` | Current offset; mutated only through the clamping mutators and `scrollToMouseY`. |
| `dragging` | `boolean` | True between a primary-button press on the bar and the matching release. |

---

## 5. Constructor

```java
public WidgetLvcVerticalScrollbar(int x, int y, int width, int height)
```

Calls `super(x, y, width, height)` and sets `viewportHeight = Math.max(0, height)`. `contentHeight` and `value` remain `0`, so `getMaxValue()` returns `0` and the bar is invisible until the owner calls `setRange`. No colours or ranges are configurable; the geometry is the only input.

---

## 6. `setRange()`

```java
public void setRange(int contentHeight, int viewportHeight)
```

The single range-update entry point. Both arguments are floored at `0` (negative content or viewport cannot produce a negative range) and `value` is clamped to the new maximum. This is also how the bar hides itself when content fits: a `contentHeight <= viewportHeight` makes `getMaxValue()` return `0`, which fails `isVisible`.

---

## 7. `getValue()`

```java
public int getValue()
```

Returns the raw stored offset; because every writer clamps, no defensive copy or re-clamp is needed by callers.

---

## 8. `setValue()`

```java
public void setValue(int value)
```

Clamps the argument with `Math.clamp(value, 0, getMaxValue())` and stores it. Programmatic scrolling (for example restoring a saved position) goes through this method, so out-of-range input is saturated rather than stored.

---

## 9. `offsetValue()`

```java
public void offsetValue(int amount)
```

Delegates to `setValue(this.value + amount)`, inheriting the clamp. The metadata panel uses it to convert a wheel delta into a pixel step and compares the value before/after to decide whether the scroll was consumed.

---

## 10. `reset()`

```java
public void reset()
```

Sets `value = 0` and `dragging = false`. It does not touch the range; a caller that resets must still call `setRange` if the content changed at the same time.

---

## 11. `isMouseOver()`

```java
public boolean isMouseOver(int mouseX, int mouseY)
```

Combines the private visibility test with `WidgetBase.isMouseOver`. The visibility precondition makes a hidden or empty scrollbar transparent to input, so clicks around it reach the list underneath instead of being swallowed.

---

## 12. `onMouseClickedImpl()`

```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

Rejects non-primary buttons (`click.input() != 0`) and clicks outside the visible track. On acceptance it sets `dragging = true` and calls `scrollToMouseY((int) click.y())`, which centres the thumb on the cursor before the first drag frame, then returns `true`. There is no thumb-vs-track distinction: any press on the track starts a drag.

---

## 13. `onMouseDragged()`

```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

Returns `false` unless a drag is active. When it is, the thumb is re-centred with `scrollToMouseY((int) click.y())` using absolute coordinates, so the delta arguments are intentionally ignored and the method still returns `true` when the value did not change.

---

## 14. `onMouseReleasedImpl()`

```java
public void onMouseReleasedImpl(MouseButtonEvent click)
```

Clears `dragging` on a primary-button release regardless of where the cursor is. That guarantees a drag cannot get stuck if the release lands outside the panel.

---

## 15. `render()`

```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Returns immediately when `isVisible` is false. Otherwise it computes the thumb height, the available travel (`height - thumbHeight`) and the thumb top as `y + travel * value / getMaxValue()`. The track is filled with `TRACK_COLOR` over the full widget rect, then the thumb with `THUMB_COLOR`; the cursor and `selected` arguments are unused. The division is safe because visibility guarantees a positive maximum.

---

## 16. `isVisible()`

```java
private boolean isVisible()
```

Returns `getMaxValue() > 0 && height > 0 && viewportHeight > 0`. This single predicate gates drawing, hit testing and therefore dragging; it is recomputed rather than cached so a `setRange` or `setSize` takes effect immediately.

---

## 17. `getMaxValue()`

```java
private int getMaxValue()
```

Returns `Math.max(0, contentHeight - viewportHeight)`. Used by every clamp, by visibility and by the thumb-position formula, which keeps the range definition in one place.

---

## 18. `getThumbHeight()`

```java
private int getThumbHeight()
```

Returns the full track height when `contentHeight <= 0` (an unmeasured bar is treated as a solid thumb that never renders because it is invisible). Otherwise it computes `height * viewportHeight / contentHeight` and clamps it between `min(MINIMUM_THUMB_HEIGHT, height)` and `height`, so the thumb stays grabbable on long content but never overflows the track, even when the track itself is shorter than 14 pixels.

---

## 19. `scrollToMouseY()`

```java
private void scrollToMouseY(int mouseY)
```

Implements the drag mapping. With `travel = height - thumbHeight`, a non-positive travel (content fits or the thumb fills the track) forces `value = 0`. Otherwise the cursor is converted into a relative thumb offset, clamped to `[0, travel]`, and mapped to the value range with `Math.round(relativeY * getMaxValue() / (float) travel)`. The final value is not re-clamped, but the arithmetic guarantees it is within `[0, getMaxValue()]`.
