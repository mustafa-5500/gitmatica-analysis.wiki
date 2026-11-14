# WidgetLvcCommitMetadataPanel

> **Software Detailed Documentation:** [WidgetLvcCommitMetadataPanel_SDD.md](./WidgetLvcCommitMetadataPanel_SDD.md)  
> **Source File:** [WidgetLvcCommitMetadataPanel.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitMetadataPanel.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcCommitMetadataPanel (Constructor)](#widgetlvccommitmetadatapanel-constructor)
- [resetScroll](#resetscroll)
- [onMouseClickedImpl](#onmouseclickedimpl)
- [onMouseDragged](#onmousedragged)
- [onMouseReleasedImpl](#onmousereleasedimpl)
- [onMouseScrolledImpl](#onmousescrolledimpl)
- [render](#render)
- [createLines](#createlines)
- [addInlineLine](#addinlineline)
- [addWrappedInlineLine](#addwrappedinlineline)
- [addBlockLines](#addblocklines)
- [getTextWidth](#gettextwidth)
- [getViewportHeight](#getviewportheight)
- [getContentHeight](#getcontentheight)
- [CommitMetadataLine](#commitmetadataline)
- [See Also](#see-also)


## Usage

A read-only, scrollable sidebar panel that prints the metadata of the selected commit: message, author, date, short id, optional description and the changed-file summary. `GuiLvcProjectManager.initGui()` creates it once per screen build with a supplier that returns the manager's current `selectedCommit`, and `onSelectionChange` calls `resetScroll()` whenever the selection actually changes so the new commit's text starts at the top. The panel pulls its data through the supplier on every frame instead of caching a commit, so the host stays authoritative; `null` is a valid supplier result and renders the translated "no commit selected" label.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcCommitMetadataPanel.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `SCROLL_STEP` (`int`)  -  `12`; both the line advance in `render` and the wheel step in `onMouseScrolledImpl`.
- `TEXT_PADDING` (`int`)  -  `6`; inset of the text area from the panel's top, left and bottom edges.
- `SCROLLBAR_GUTTER_WIDTH` (`int`)  -  `16`; horizontal space reserved on the right for the scrollbar when computing `getTextWidth`.
- `SCROLLBAR_TRACK_RIGHT_OFFSET` (`int`)  -  `9`; distance from the panel's right edge to the scrollbar track's left edge.
- `SCROLLBAR_TRACK_WIDTH` (`int`)  -  `4`; scrollbar track width.
- `TEXT_COLOR` (`int`)  -  `0xFFB0B0B0`; opaque grey used for labels and block text.
- `VALUE_COLOR` (`int`)  -  `0xFFFFFFFF`; opaque white used for inline values.
- `selectedCommitSupplier` (`Supplier<LvcCommitInfo>`)  -  Pulled on every `render`; may return `null`, which selects the empty-state message.
- `scrollbar` (`WidgetLvcVerticalScrollbar`)  -  Owned scrollbar; range is recomputed from the measured content height each frame.
- `contentHeight` (`int`)  -  Last measured content height in pixels; written by `render` and currently not read anywhere else.

---

## WidgetLvcCommitMetadataPanel (Constructor)

### Signature
```java
public WidgetLvcCommitMetadataPanel(int x, int y, int width, int height,
                                    Supplier<LvcCommitInfo> selectedCommitSupplier)
```

### Description
Stores the supplier and creates the vertical scrollbar at `x + width - SCROLLBAR_TRACK_RIGHT_OFFSET`, `y + TEXT_PADDING`, `SCROLLBAR_TRACK_WIDTH` wide and `Math.max(0, height - TEXT_PADDING * 2)` tall. No content is measured until the first `render`, so the scrollbar starts with an empty range and its value at 0.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Panel left edge. |
| `y` | `int` | Panel top edge. |
| `width` | `int` | Panel width; drives the text width and the scrollbar X. |
| `height` | `int` | Panel height; drives the viewport height and the scrollbar height. |
| `selectedCommitSupplier` | `Supplier<LvcCommitInfo>` | Returns the commit to display, or `null` for the empty state. |

### Returns
`WidgetLvcCommitMetadataPanel` instance.

---

## resetScroll

### Signature
```java
public void resetScroll()
```

### Description
Calls `scrollbar.reset()`, which sets the value to 0 and clears the drag flag, so a newly selected commit is shown from its first line.

### Parameters
None.

### Returns
`void`

---

## onMouseClickedImpl

### Signature
```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

### Description
Delegates the click entirely to `scrollbar.onMouseClicked`; the scrollbar only accepts left clicks inside its own track (jumping the thumb to the cursor and starting a drag), so a click on the text area returns `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | The click. |
| `doubleClick` | `boolean` | Passed through to the scrollbar, which ignores it. |

### Returns
`boolean`  -  `true` when the scrollbar started tracking the drag.

---

## onMouseDragged

### Signature
```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

### Description
Forwards the drag to the scrollbar, which continues a thumb drag started by a previous click. Returns `false` when the scrollbar is not dragging.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Drag event with the current cursor Y. |
| `dragXAmount` | `double` | Horizontal delta; unused by the scrollbar. |
| `dragYAmount` | `double` | Vertical delta; unused, since the thumb follows the cursor position. |

### Returns
`boolean`  -  `true` while the scrollbar is being dragged.

---

## onMouseReleasedImpl

### Signature
```java
public void onMouseReleasedImpl(MouseButtonEvent click)
```

### Description
Forwards the release to the scrollbar, which clears its drag flag when the left button is released.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | The release event. |

### Returns
`void`

---

## onMouseScrolledImpl

### Signature
```java
public boolean onMouseScrolledImpl(double mouseX, double mouseY, double horizontalAmount, double verticalAmount)
```

### Description
Ignores the wheel unless the cursor is inside the panel rectangle and `verticalAmount` is non-zero. It then offsets the scrollbar by `(int) (-verticalAmount * SCROLL_STEP)` (scrolling up moves the content down) and returns whether the clamped value actually changed; at either end of the content the result is `false`, letting the screen handle the event.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `double` | Cursor X, tested against the panel bounds. |
| `mouseY` | `double` | Cursor Y, tested against the panel bounds. |
| `horizontalAmount` | `double` | Horizontal wheel amount; ignored. |
| `verticalAmount` | `double` | Vertical wheel amount; positive scrolls towards the top. |

### Returns
`boolean`  -  `true` when the scroll position changed.

---

## render

### Signature
```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Returns immediately for a non-positive width or height, otherwise paints an outlined box (`0xA0000000` fill, `0xFF999999` outline), asks the supplier for the selected commit and, when it is `null`, clears `contentHeight`, sets the scrollbar range to `(0, getViewportHeight())`, draws the translated `gitmatica.gui.label.lvc_project.no_commit_selected` label at the text origin and returns without drawing the scrollbar. With a commit it builds the line list, measures the content height, sets the scrollbar range, pushes a `ScreenRectangle` scissor over the text area (`getTextWidth() + 1` wide, `getViewportHeight()` tall), draws each line from `textY - scrollbar.getValue()`, popping the scissor afterwards, and finally renders the scrollbar.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Cursor X for the scrollbar hover state. |
| `mouseY` | `int` | Cursor Y for the scrollbar hover state. |
| `selected` | `boolean` | Ignored; the scrollbar is rendered unselected. |

### Returns
`void`

---

## createLines

### Signature
```java
private List<CommitMetadataLine> createLines(LvcCommitInfo commit, int maxWidth)
```

### Description
Builds the display list in a fixed order: the title (`gitmatica.gui.label.lvc_project.info_title`) with `commit.message()` wrapped inline; author, date and version as single ellipsized inline lines from `commit.author()`, `commit.time()` and `commit.shortId()`; an indented block for `commit.description()` only when it is non-null and not blank; and a changes block from `commit.changes()` that falls back to the translated `gitmatica.gui.label.lvc_project.changes_unavailable` when the value is null or blank.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | [`LvcCommitInfo`](../../git/LvcCommitInfo.md) | Commit whose metadata is rendered; must not be null. |
| `maxWidth` | `int` | Available text width in pixels, from `getTextWidth`. |

### Returns
`List<CommitMetadataLine>`  -  display lines in render order; never empty.

---

## addInlineLine

### Signature
```java
private void addInlineLine(List<CommitMetadataLine> lines, String labelKey, String value, int maxWidth)
```

### Description
Appends one line whose label is `StringUtils.translate(labelKey) + ": "` and whose value is ellipsized with `LvcGuiText.ellipsizeToWidth` to `Math.max(20, maxWidth - labelWidth)`. The value is drawn at `labelWidth`, so label and value never overlap even when the panel is narrow.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `lines` | `List<CommitMetadataLine>` | Target list to append to. |
| `labelKey` | `String` | Translation key of the label. |
| `value` | `String` | Raw value text; assumed non-null. |
| `maxWidth` | `int` | Available width for label plus value. |

### Returns
`void`

---

## addWrappedInlineLine

### Signature
```java
private void addWrappedInlineLine(List<CommitMetadataLine> lines, String labelKey, String value, int maxWidth)
```

### Description
Like `addInlineLine` but wraps instead of ellipsizing: `LvcGuiText.wrapTextToWidth` splits the value at `Math.max(20, maxWidth - labelWidth)`, the first wrapped segment is appended on the label line, and each remaining segment becomes its own line with an empty label and `indent = labelWidth`, which continues the value under the first one.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `lines` | `List<CommitMetadataLine>` | Target list to append to. |
| `labelKey` | `String` | Translation key of the label. |
| `value` | `String` | Raw value text; assumed non-null. |
| `maxWidth` | `int` | Available width for label plus value. |

### Returns
`void`

---

## addBlockLines

### Signature
```java
private void addBlockLines(List<CommitMetadataLine> lines, String labelKey, String value, int maxWidth)
```

### Description
Appends the label on its own line (`StringUtils.translate(labelKey) + ":"`, null value), then one indented line per wrapped segment of the value, wrapped at `Math.max(20, maxWidth - 12)` with a fixed indent of 12 px. Used for the multi-line description and changes sections.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `lines` | `List<CommitMetadataLine>` | Target list to append to. |
| `labelKey` | `String` | Translation key of the block heading. |
| `value` | `String` | Block text to wrap; assumed non-null. |
| `maxWidth` | `int` | Available text width, reduced by the 12 px indent. |

### Returns
`void`

---

## getTextWidth

### Signature
```java
private int getTextWidth()
```

### Description
Returns `Math.max(20, width - TEXT_PADDING - SCROLLBAR_GUTTER_WIDTH)`, the width left for text after the left padding and the scrollbar gutter; the 20 px floor keeps wrapping arithmetic meaningful for very narrow panels.

### Parameters
None.

### Returns
`int`  -  usable text width in pixels.

---

## getViewportHeight

### Signature
```java
private int getViewportHeight()
```

### Description
Returns `Math.max(0, height - TEXT_PADDING * 2)`, the height of the clipped text area and the viewport height given to the scrollbar.

### Parameters
None.

### Returns
`int`  -  viewport height in pixels.

---

## getContentHeight

### Signature
```java
private int getContentHeight(int lineCount)
```

### Description
Returns `0` for a non-positive line count, otherwise `(lineCount - 1) * SCROLL_STEP + Math.max(0, fontHeight - 1)`: the vertical distance from the first line's top to the last line's top, plus the height of the last line's glyphs.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `lineCount` | `int` | Number of display lines produced by `createLines`. |

### Returns
`int`  -  total content height in pixels.

---

## CommitMetadataLine

### Signature
```java
private record CommitMetadataLine(String label, @Nullable String value, int indent, int valueOffset)
```

### Description
One pre-measured display line. `indent` shifts the whole line right of the text origin; `valueOffset` sets where the value is drawn relative to the indented label position. Label-only lines (the block headings) carry a `null` value, which `render` uses to skip the value draw; continuation lines of a wrapped value carry an empty label and reuse `indent` as the value's offset.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `label` | `String` | Already-translated label text, possibly empty but never null. |
| `value` | `String` | Already-wrapped/ellipsized value text, or `null` for label-only lines. |
| `indent` | `int` | Horizontal offset of the line from the text origin. |
| `valueOffset` | `int` | Horizontal offset of the value from the indented line X. |

### Returns
`CommitMetadataLine` instance.

---

## See Also

- **Software Detailed Design:** [WidgetLvcCommitMetadataPanel_SDD.md](./WidgetLvcCommitMetadataPanel_SDD.md)
