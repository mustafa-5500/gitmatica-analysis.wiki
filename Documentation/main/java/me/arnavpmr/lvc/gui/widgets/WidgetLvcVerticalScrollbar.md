# WidgetLvcVerticalScrollbar

> **Software Detailed Documentation:** [WidgetLvcVerticalScrollbar_SDD.md](./WidgetLvcVerticalScrollbar_SDD.md)  
> **Source File:** [WidgetLvcVerticalScrollbar.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcVerticalScrollbar.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcVerticalScrollbar (Constructor)](#widgetlvcverticalscrollbar-constructor)
- [setRange](#setrange)
- [getValue](#getvalue)
- [setValue](#setvalue)
- [offsetValue](#offsetvalue)
- [reset](#reset)
- [isMouseOver](#ismouseover)
- [onMouseClickedImpl](#onmouseclickedimpl)
- [onMouseDragged](#onmousedragged)
- [onMouseReleasedImpl](#onmousereleasedimpl)
- [render](#render)
- [isVisible](#isvisible)
- [getMaxValue](#getmaxvalue)
- [getThumbHeight](#getthumbheight)
- [scrollToMouseY](#scrolltomousey)
- [See Also](#see-also)


## Usage

`WidgetLvcVerticalScrollbar` is a standalone vertical scrollbar for panels that manage their own scrolling instead of using malilib's list base. [`WidgetLvcCommitMetadataPanel`](WidgetLvcCommitMetadataPanel.md) and [`WidgetLvcCommitHistoryList`](WidgetLvcCommitHistoryList.md) create it at fixed track coordinates, call `setRange` whenever content or viewport size changes, render it, and forward mouse click/drag/release events to it because it is not registered as a child widget. The value is an offset in the caller's units (pixels for the metadata panel, rows for the history list); it is always clamped to `[0, getMaxValue()]` and changes through `setValue`, `offsetValue` or a mouse drag.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcVerticalScrollbar.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `TRACK_COLOR` (`int`)  -  ARGB colour of the track background, `0xA0202020`.
- `THUMB_COLOR` (`int`)  -  ARGB colour of the draggable thumb, `0xFFE0E0E0`.
- `MINIMUM_THUMB_HEIGHT` (`int`)  -  Lower bound in pixels for the thumb height, `14` (further capped by the widget height).
- `contentHeight` (`int`)  -  Total height of the scrollable content in caller units; `0` until `setRange` is called.
- `viewportHeight` (`int`)  -  Height of the visible viewport in the same units; initialised from the widget height and never negative.
- `value` (`int`)  -  Current scroll offset in caller units; always within `[0, contentHeight - viewportHeight]` after any mutator.
- `dragging` (`boolean`)  -  Whether a primary-button drag started on the widget and has not been released yet.

---

## WidgetLvcVerticalScrollbar (Constructor)

### Signature
```java
public WidgetLvcVerticalScrollbar(int x, int y, int width, int height)
```

### Description
Chains to `WidgetBase` with the track geometry and initialises `viewportHeight` to `max(0, height)`. `contentHeight` and `value` keep their default `0`, so the widget starts out invisible (`isVisible` requires a positive maximum) until the owner reports a content range through `setRange`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge of the track in GUI coordinates. |
| `y` | `int` | Top edge of the track in GUI coordinates. |
| `width` | `int` | Track width in pixels; the thumb uses the same width. |
| `height` | `int` | Track height in pixels; also the initial viewport height. |

### Returns
`WidgetLvcVerticalScrollbar` instance.

---

## setRange

### Signature
```java
public void setRange(int contentHeight, int viewportHeight)
```

### Description
Stores both values clamped to at least `0` and re-clamps `value` into `[0, getMaxValue()]`. Callers invoke it whenever the content grows, shrinks or the viewport is resized, including per-refresh (the history list calls it with the row count and visible-row count, the metadata panel with pixel heights).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `contentHeight` | `int` | Total content extent in caller units; negative values become `0`. |
| `viewportHeight` | `int` | Visible viewport extent in the same units; negative values become `0`. |

### Returns
`void`

---

## getValue

### Signature
```java
public int getValue()
```

### Description
Returns the current scroll offset. The value is always clamped, so callers can use it directly as a content offset.

### Parameters
None.

### Returns
`int`  -  current offset in caller units, `0` when there is nothing to scroll.

---

## setValue

### Signature
```java
public void setValue(int value)
```

### Description
Clamps the requested value to `[0, getMaxValue()]` and stores it. Out-of-range requests are silently saturated rather than rejected.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `int` | Desired offset in caller units. |

### Returns
`void`

---

## offsetValue

### Signature
```java
public void offsetValue(int amount)
```

### Description
Adds `amount` to the current value through `setValue`, so the result is clamped. Callers use it for wheel input, converting a scroll delta into their own unit step.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `amount` | `int` | Signed delta in caller units. |

### Returns
`void`

---

## reset

### Signature
```java
public void reset()
```

### Description
Sets `value` back to `0` and clears `dragging`, which is used when the displayed content no longer matches the old offset (for example when the selected commit changes).

### Parameters
None.

### Returns
`void`

---

## isMouseOver

### Signature
```java
public boolean isMouseOver(int mouseX, int mouseY)
```

### Description
Returns `isVisible() && super.isMouseOver(mouseX, mouseY)`. Invisible scrollbars therefore reject hit tests, letting clicks pass through to the panel underneath.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Cursor X in GUI coordinates. |
| `mouseY` | `int` | Cursor Y in GUI coordinates. |

### Returns
`boolean`  -  `true` only when the widget is visible and the cursor is inside its bounds.

---

## onMouseClickedImpl

### Signature
```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

### Description
Handles primary-button presses only (`click.input() == 0`); any other button or a press outside the visible track returns `false`. On a valid press it sets `dragging = true` and jumps the thumb so its centre follows the cursor via `scrollToMouseY`, returning `true` to consume the event. The check is against the whole track, not the thumb alone, so clicking the track performs a page-style jump.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Press event carrying button id and cursor position. |
| `doubleClick` | `boolean` | Ignored; double clicks behave like single clicks. |

### Returns
`boolean`  -  `true` when the press started a drag.

---

## onMouseDragged

### Signature
```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

### Description
When `dragging` is set, it calls `scrollToMouseY((int) click.y())` and returns `true`; otherwise it returns `false` without calling the base implementation. The drag delta arguments are ignored because the thumb position is derived from the absolute cursor Y.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Drag event carrying the current cursor position. |
| `dragXAmount` | `double` | Horizontal drag delta; unused. |
| `dragYAmount` | `double` | Vertical drag delta; unused. |

### Returns
`boolean`  -  `true` while a drag is in progress.

---

## onMouseReleasedImpl

### Signature
```java
public void onMouseReleasedImpl(MouseButtonEvent click)
```

### Description
Clears `dragging` when the primary button is released (`click.input() == 0`). The release position is not checked, so a drag that ends outside the widget still stops cleanly.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Release event; only its button id is inspected. |

### Returns
`void`

---

## render

### Signature
```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Returns immediately when `isVisible` is false. Otherwise it computes `thumbHeight` from `getThumbHeight` and places the thumb at `y + (height - thumbHeight) * value / getMaxValue()`, then fills the track with `TRACK_COLOR` and the thumb with `THUMB_COLOR` using `RenderUtils.drawRect`. `selected` is ignored.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context used for the two rectangles. |
| `mouseX` | `int` | Cursor X; unused. |
| `mouseY` | `int` | Cursor Y; unused. |
| `selected` | `boolean` | Unused; the scrollbar has no selected state. |

### Returns
`void`

---

## isVisible

### Signature
```java
private boolean isVisible()
```

### Description
Reports whether the scrollbar should be drawn and hit-tested: the maximum value must be positive and both the widget height and viewport height must be non-zero. This keeps a zero-range scrollbar (content fits, no viewport) completely inert.

### Parameters
None.

### Returns
`boolean`  -  `true` when there is scrollable overflow and a non-zero height.

---

## getMaxValue

### Signature
```java
private int getMaxValue()
```

### Description
Returns `max(0, contentHeight - viewportHeight)`, the largest legal offset. Every value mutation clamps against it.

### Parameters
None.

### Returns
`int`  -  maximum scroll offset, never negative.

---

## getThumbHeight

### Signature
```java
private int getThumbHeight()
```

### Description
Returns the full widget height when `contentHeight <= 0` (nothing measured yet). Otherwise it scales the track by `viewportHeight / contentHeight` and clamps the result to `[min(MINIMUM_THUMB_HEIGHT, height), height]`, so the thumb never disappears below the 14-pixel minimum but also never exceeds the track.

### Parameters
None.

### Returns
`int`  -  thumb height in pixels.

---

## scrollToMouseY

### Signature
```java
private void scrollToMouseY(int mouseY)
```

### Description
Tracks a click or drag position: with `travel = height - thumbHeight`, a non-positive travel sets `value = 0`. Otherwise it clamps `mouseY - y - thumbHeight / 2` into `[0, travel]` so the thumb centre follows the cursor, and maps that position onto the range with `Math.round(relativeY * getMaxValue() / (float) travel)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseY` | `int` | Cursor Y in GUI coordinates. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [WidgetLvcVerticalScrollbar_SDD.md](./WidgetLvcVerticalScrollbar_SDD.md)
