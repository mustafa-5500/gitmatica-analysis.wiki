# WidgetLvcSearchableListDropdown

> **Software Detailed Documentation:** [WidgetLvcSearchableListDropdown_SDD.md](./WidgetLvcSearchableListDropdown_SDD.md)  
> **Source File:** [WidgetLvcSearchableListDropdown.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcSearchableListDropdown.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcSearchableListDropdown (Constructor)](#widgetlvcsearchablelistdropdown-constructor)
- [setItems](#setitems)
- [setSelectedItem](#setselecteditem)
- [selectedItem](#selecteditem)
- [isOpen](#isopen)
- [isDraggingScrollbar](#isdraggingscrollbar)
- [close](#close)
- [setPosition](#setposition)
- [isMouseOver](#ismouseover)
- [onMouseClickedImpl](#onmouseclickedimpl)
- [onMouseDragged](#onmousedragged)
- [onMouseReleasedImpl](#onmousereleasedimpl)
- [onMouseScrolledImpl](#onmousescrolledimpl)
- [onKeyTypedImpl](#onkeytypedimpl)
- [onCharTypedImpl](#onchartypedimpl)
- [render](#render)
- [renderPopup](#renderpopup)
- [postRenderHovered](#postrenderhovered)
- [isValidItem](#isvaliditem)
- [itemMatchesFilter](#itemmatchesfilter)
- [itemLabel](#itemlabel)
- [emptyListText](#emptylisttext)
- [noSelectionText](#noselectiontext)
- [closedLabel](#closedlabel)
- [renderClosedIcon](#renderclosedicon)
- [renderRowIcon](#renderrowicon)
- [closedTooltipLines](#closedtooltiplines)
- [iconSize](#iconsize)
- [renderClosedValue](#renderclosedvalue)
- [renderOpenPanel](#renderopenpanel)
- [renderRows](#renderrows)
- [renderScrollbar](#renderscrollbar)
- [renderHoveredItemTooltip](#renderhovereditemtooltip)
- [setOpen](#setopen)
- [updateFilteredItems](#updatefiltereditems)
- [getItemIndexAt](#getitemindexat)
- [isMouseOverScrollbar](#ismouseoverscrollbar)
- [isMouseOverRow](#ismouseoverrow)
- [scrollToMouseY](#scrolltomousey)
- [getScrollbarTrackX](#getscrollbartrackx)
- [getScrollbarTrackY](#getscrollbartracky)
- [getScrollbarTrackHeight](#getscrollbartrackheight)
- [getScrollbarThumbHeight](#getscrollbarthumbheight)
- [isMouseOverButton](#ismouseoverbutton)
- [isMouseOverSearch](#ismouseoversearch)
- [getSearchTextX](#getsearchtextx)
- [getSearchTextY](#getsearchtexty)
- [getSearchTextWidth](#getsearchtextwidth)
- [getListY](#getlisty)
- [getOpenHeight](#getopenheight)
- [getVisibleRowCount](#getvisiblerowcount)
- [getMaxScroll](#getmaxscroll)
- [getVisibleRowLimit](#getvisiblerowlimit)
- [clampScrollOffset](#clampscrolloffset)
- [getClosedTextX](#getclosedtextx)
- [getRowTextX (No-args)](#getrowtextx-no-args)
- [getRowTextX (int)](#getrowtextx-int)
- [getRowTextRightX](#getrowtextrightx)
- [getArrowX](#getarrowx)
- [See Also](#see-also)


## Usage

`WidgetLvcSearchableListDropdown` is the abstract base class for the mod's Litematica-style combo box: a one-row closed control that expands into a scrollable, filter-as-you-type list. Subclasses supply the item label, the empty/no-selection texts and the row icons, while this class owns the search field, filtering, row scrolling, hit testing and painting. A concrete dropdown is wrapped in a `WidgetLvcPopupHost` — either through `GuiLvcPanelDialog.addPopup` (the delete, merge and rename branch dialogs) or directly by `WidgetLvcBranchControls` — and that host forwards input to the dropdown and calls `renderPopup` after the other widgets; a dropdown without a host never shows its expanded list. All state is confined to the client render thread.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcSearchableListDropdown.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcSearchableListDropdown.java
skinparam packageStyle rectangle

rectangle "WidgetLvcSearchableListDropdown.java" <<FileLevel>> as file_WidgetLvcSearchableListDropdown {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcSearchableListDropdown {
    component "WidgetLvcSearchableListDropdown.java::<b>WidgetLvcSearchableListDropdown()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcSearchableListDropdown.java::<b>clampScrollOffset()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcSearchableListDropdown.java::<b>close()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcSearchableListDropdown.java::<b>closedLabel()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcSearchableListDropdown.java::<b>closedTooltipLines()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcSearchableListDropdown.java::<b>getArrowX()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcSearchableListDropdown.java::<b>getClosedTextX()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcSearchableListDropdown.java::<b>getItemIndexAt()</b>" <<FunctionLevel>> as m_8
    component "WidgetLvcSearchableListDropdown.java::<b>getListY()</b>" <<FunctionLevel>> as m_9
    component "WidgetLvcSearchableListDropdown.java::<b>getMaxScroll()</b>" <<FunctionLevel>> as m_10
    component "WidgetLvcSearchableListDropdown.java::<b>getOpenHeight()</b>" <<FunctionLevel>> as m_11
    component "WidgetLvcSearchableListDropdown.java::<b>getRowTextRightX()</b>" <<FunctionLevel>> as m_12
    component "WidgetLvcSearchableListDropdown.java::<b>getRowTextX()</b>" <<FunctionLevel>> as m_13
    component "WidgetLvcSearchableListDropdown.java::<b>getScrollbarThumbHeight()</b>" <<FunctionLevel>> as m_14
    component "WidgetLvcSearchableListDropdown.java::<b>getScrollbarTrackHeight()</b>" <<FunctionLevel>> as m_15
    component "WidgetLvcSearchableListDropdown.java::<b>getScrollbarTrackX()</b>" <<FunctionLevel>> as m_16
    component "WidgetLvcSearchableListDropdown.java::<b>getScrollbarTrackY()</b>" <<FunctionLevel>> as m_17
    component "WidgetLvcSearchableListDropdown.java::<b>getSearchTextWidth()</b>" <<FunctionLevel>> as m_18
    component "WidgetLvcSearchableListDropdown.java::<b>getSearchTextX()</b>" <<FunctionLevel>> as m_19
    component "WidgetLvcSearchableListDropdown.java::<b>getSearchTextY()</b>" <<FunctionLevel>> as m_20
    component "WidgetLvcSearchableListDropdown.java::<b>getVisibleRowCount()</b>" <<FunctionLevel>> as m_21
    component "WidgetLvcSearchableListDropdown.java::<b>getVisibleRowLimit()</b>" <<FunctionLevel>> as m_22
    component "WidgetLvcSearchableListDropdown.java::<b>iconSize()</b>" <<FunctionLevel>> as m_23
    component "WidgetLvcSearchableListDropdown.java::<b>isDraggingScrollbar()</b>" <<FunctionLevel>> as m_24
    component "WidgetLvcSearchableListDropdown.java::<b>isMouseOver()</b>" <<FunctionLevel>> as m_25
    component "WidgetLvcSearchableListDropdown.java::<b>isMouseOverButton()</b>" <<FunctionLevel>> as m_26
    component "WidgetLvcSearchableListDropdown.java::<b>isMouseOverRow()</b>" <<FunctionLevel>> as m_27
    component "WidgetLvcSearchableListDropdown.java::<b>isMouseOverScrollbar()</b>" <<FunctionLevel>> as m_28
    component "WidgetLvcSearchableListDropdown.java::<b>isMouseOverSearch()</b>" <<FunctionLevel>> as m_29
    component "WidgetLvcSearchableListDropdown.java::<b>isOpen()</b>" <<FunctionLevel>> as m_30
    component "WidgetLvcSearchableListDropdown.java::<b>isValidItem()</b>" <<FunctionLevel>> as m_31
    component "WidgetLvcSearchableListDropdown.java::<b>itemMatchesFilter()</b>" <<FunctionLevel>> as m_32
    component "WidgetLvcSearchableListDropdown.java::<b>onCharTypedImpl()</b>" <<FunctionLevel>> as m_33
    component "WidgetLvcSearchableListDropdown.java::<b>onKeyTypedImpl()</b>" <<FunctionLevel>> as m_34
    component "WidgetLvcSearchableListDropdown.java::<b>onMouseClickedImpl()</b>" <<FunctionLevel>> as m_35
    component "WidgetLvcSearchableListDropdown.java::<b>onMouseDragged()</b>" <<FunctionLevel>> as m_36
    component "WidgetLvcSearchableListDropdown.java::<b>onMouseReleasedImpl()</b>" <<FunctionLevel>> as m_37
    component "WidgetLvcSearchableListDropdown.java::<b>onMouseScrolledImpl()</b>" <<FunctionLevel>> as m_38
    component "WidgetLvcSearchableListDropdown.java::<b>postRenderHovered()</b>" <<FunctionLevel>> as m_39
    component "WidgetLvcSearchableListDropdown.java::<b>render()</b>" <<FunctionLevel>> as m_40
    component "WidgetLvcSearchableListDropdown.java::<b>renderClosedValue()</b>" <<FunctionLevel>> as m_41
    component "WidgetLvcSearchableListDropdown.java::<b>renderHoveredItemTooltip()</b>" <<FunctionLevel>> as m_42
    component "WidgetLvcSearchableListDropdown.java::<b>renderOpenPanel()</b>" <<FunctionLevel>> as m_43
    component "WidgetLvcSearchableListDropdown.java::<b>renderPopup()</b>" <<FunctionLevel>> as m_44
    component "WidgetLvcSearchableListDropdown.java::<b>renderRows()</b>" <<FunctionLevel>> as m_45
    component "WidgetLvcSearchableListDropdown.java::<b>renderScrollbar()</b>" <<FunctionLevel>> as m_46
    component "WidgetLvcSearchableListDropdown.java::<b>scrollToMouseY()</b>" <<FunctionLevel>> as m_47
    component "WidgetLvcSearchableListDropdown.java::<b>selectedItem()</b>" <<FunctionLevel>> as m_48
    component "WidgetLvcSearchableListDropdown.java::<b>setItems()</b>" <<FunctionLevel>> as m_49
    component "WidgetLvcSearchableListDropdown.java::<b>setOpen()</b>" <<FunctionLevel>> as m_50
    component "WidgetLvcSearchableListDropdown.java::<b>setPosition()</b>" <<FunctionLevel>> as m_51
    component "WidgetLvcSearchableListDropdown.java::<b>setSelectedItem()</b>" <<FunctionLevel>> as m_52
    component "WidgetLvcSearchableListDropdown.java::<b>updateFilteredItems()</b>" <<FunctionLevel>> as m_53
  }
}

cloud "accept()" as ext_7
cloud "clamp()" as ext_15
cloud "clear()" as ext_16
cloud "contains()" as ext_5
cloud "ellipsizeToWidth()" as ext_10
cloud "emptyListText()" as ext_13
cloud "getHeight()" as ext_9
cloud "getWidth()" as ext_4
cloud "itemLabel()" as ext_2
cloud "key()" as ext_6
cloud "noSelectionText()" as ext_1
cloud "of()" as ext_3
cloud "renderAt()" as ext_8
cloud "renderClosedIcon()" as ext_11
cloud "renderRowIcon()" as ext_14
cloud "wrapTextToWidth()" as ext_12

m_1 <--> m_19
m_1 <--> m_20
m_1 <--> m_18
m_1 --> m_49
m_1 --> m_52
m_2 <--> m_10
m_3 --> m_50
m_4 --> ext_1
m_4 --> ext_2
m_5 --> ext_3
m_6 --> ext_4
m_7 <--> m_23
m_8 <--> m_9
m_8 <--> m_21
m_10 <--> m_22
m_11 <--> m_21
m_12 <--> m_10
m_12 <--> m_16
m_13 <--> m_23
m_14 <--> m_21
m_15 <--> m_21
m_17 <--> m_9
m_18 <--> m_6
m_18 <--> m_19
m_19 <--> m_7
m_21 <--> m_22
m_22 <--> m_9
m_25 <--> m_11
m_27 <--> m_10
m_27 <--> m_16
m_28 <--> m_10
m_28 <--> m_16
m_28 <--> m_17
m_28 <--> m_15
m_29 <--> m_19
m_29 <--> m_18
m_32 --> ext_2
m_32 --> ext_5
m_33 --> m_53
m_34 --> ext_6
m_34 --> m_50
m_34 --> m_53
m_35 <--> m_29
m_35 <--> m_26
m_35 --> m_50
m_35 <--> m_28
m_35 --> m_47
m_35 <--> m_8
m_35 --> ext_7
m_36 --> m_47
m_36 <--> m_36
m_38 --> m_2
m_39 <--> m_5
m_39 <--> m_26
m_40 --> m_40
m_40 --> m_41
m_41 <--> m_4
m_41 <--> m_7
m_41 <--> m_6
m_41 --> ext_8
m_41 --> ext_9
m_41 --> ext_10
m_41 --> ext_11
m_41 <--> m_23
m_42 <--> m_8
m_42 <--> m_9
m_42 <--> m_27
m_42 --> ext_2
m_42 <--> m_13
m_42 <--> m_12
m_42 --> ext_12
m_43 <--> m_11
m_43 --> m_45
m_43 --> m_46
m_43 --> m_42
m_44 --> m_43
m_45 <--> m_9
m_45 <--> m_21
m_45 <--> m_13
m_45 --> ext_13
m_45 <--> m_27
m_45 <--> m_12
m_45 --> ext_14
m_45 <--> m_23
m_45 --> ext_10
m_45 --> ext_2
m_46 <--> m_10
m_46 <--> m_16
m_46 <--> m_17
m_46 <--> m_15
m_46 <--> m_14
m_47 <--> m_10
m_47 <--> m_17
m_47 <--> m_15
m_47 <--> m_14
m_47 --> ext_15
m_47 --> m_2
m_49 --> ext_16
m_49 <--> m_31
m_49 --> ext_5
m_49 --> m_53
m_50 --> m_53
m_51 --> m_51
m_51 <--> m_19
m_51 <--> m_20
m_53 --> ext_16
m_53 <--> m_32
m_53 --> m_2
@enduml
```

PlantUML sources: [light theme](WidgetLvcSearchableListDropdown_decomposition_light.puml) · [dark theme](WidgetLvcSearchableListDropdown_decomposition_dark.puml)

---

## Fields

- `ROW_HEIGHT` (`int`)  -  Height of one list row in pixels, `18`.
- `SCROLLBAR_WIDTH` (`int`)  -  Width of the scrollbar track and thumb in pixels, `4`.
- `ICON_PADDING` (`int`)  -  Left inset of the closed-state icon and of each row icon, `2`.
- `ICON_TEXT_GAP` (`int`)  -  Gap between an icon and the text that follows it, `4`.
- `ARROW_PADDING` (`int`)  -  Right inset used when placing the open/close arrow, `5`.
- `TOOLTIP_MAX_WIDTH` (`int`)  -  Upper bound for a hovered-row tooltip's text width, `220`.
- `TOOLTIP_SCREEN_PADDING` (`int`)  -  Horizontal screen margin subtracted before a tooltip width is clamped, `32`.
- `items` (`List<T>`)  -  Accepted, de-duplicated items in insertion order; replaced only by `setItems`.
- `filteredItems` (`List<T>`)  -  Subset of `items` matching the current search text; rebuilt by `updateFilteredItems` and never modified elsewhere.
- `searchField` (`GuiTextFieldGeneric`)  -  Borderless Malilib text field holding the filter query; created by the constructor and reset on every open/close.
- `selectionConsumer` (`Consumer<T>`)  -  Callback invoked with the picked item; not null-checked, so a null consumer fails only when an item is clicked.
- `maxVisibleRows` (`int`)  -  Caller-requested row cap for the expanded panel, clamped to at least `1`.
- `selectedItem` (`@Nullable T`)  -  Current selection, or `null` when nothing is selected.
- `open` (`boolean`)  -  Whether the list panel is expanded.
- `draggingScrollbar` (`boolean`)  -  Whether a primary-button drag that started on the scrollbar is still in progress.
- `scrollOffset` (`int`)  -  Index of the first visible entry of `filteredItems`; always clamped to `[0, getMaxScroll()]`.

---

## WidgetLvcSearchableListDropdown (Constructor)

### Signature
```java
protected WidgetLvcSearchableListDropdown(int x, int y, int width, int height, int maxVisibleRows,
                                          List<T> items, @Nullable T selectedItem, Consumer<T> selectionConsumer)
```

### Description
Chains to `WidgetBase` for geometry, clamps `maxVisibleRows` to a minimum of `1`, stores the selection callback and builds the borderless 128-character search field at the computed search-text position. It then calls `setItems(items)` and `setSelectedItem(selectedItem)`; because `setItems` runs subclass hooks (`isValidItem`, `itemMatchesFilter` → `itemLabel`), those overrides are invoked before the subclass constructor body executes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge of the closed control in GUI coordinates. |
| `y` | `int` | Top edge of the closed control; the popup is anchored directly below it. |
| `width` | `int` | Width of the closed control and of the expanded panel. |
| `height` | `int` | Height of the closed control only. |
| `maxVisibleRows` | `int` | Requested row cap for the open panel; values below `1` become `1`. |
| `items` | `List<T>` | Initial items; `null` throws `NullPointerException` inside `setItems`. |
| `selectedItem` | `@Nullable T` | Initial selection, or `null` for none; not validated against `items`. |
| `selectionConsumer` | `Consumer<T>` | Callback for user picks; must be non-null before the first click. |

### Returns
`WidgetLvcSearchableListDropdown` instance.

---

## setItems

### Signature
```java
public void setItems(List<T> items)
```

### Description
Replaces the backing list with the entries of `items` that pass `isValidItem` and are not already present, preserving input order and dropping later duplicates. Finishes by calling `updateFilteredItems`, so the filter and scroll offset are recomputed immediately; the current selection is not cleared. A `null` list throws `NullPointerException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `items` | `List<T>` | New candidate items; non-null, duplicates and invalid entries are discarded. |

### Returns
`void`

---

## setSelectedItem

### Signature
```java
public void setSelectedItem(@Nullable T selectedItem)
```

### Description
Assigns the selection directly without validating it against `items`, without scrolling it into view and without invoking `selectionConsumer`. Passing `null` makes the closed control render `noSelectionText()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `selectedItem` | `@Nullable T` | New selection, or `null` to clear it. |

### Returns
`void`

---

## selectedItem

### Signature
```java
@Nullable
protected T selectedItem()
```

### Description
Protected read accessor for the current selection, letting subclasses vary their closed-state presentation without duplicating the field.

### Parameters
None.

### Returns
`T`  -  the current selection, or `null` when nothing is selected.

---

## isOpen

### Signature
```java
public boolean isOpen()
```

### Description
Reports whether the list panel is currently expanded. `WidgetLvcPopupHost` forwards it so dialogs and composite widgets can decide whether a click belongs to the popup.

### Parameters
None.

### Returns
`boolean`  -  `true` while the panel is open.

---

## isDraggingScrollbar

### Signature
```java
public boolean isDraggingScrollbar()
```

### Description
Reports whether the widget is mid-drag on its scrollbar thumb. The flag is set on a primary-button press over the track, cleared on release and on close.

### Parameters
None.

### Returns
`boolean`  -  `true` when a scrollbar drag is active.

---

## close

### Signature
```java
public void close()
```

### Description
Collapses the panel by calling `setOpen(false)`, which blurs and clears the search field, cancels any scrollbar drag and re-runs filtering. Used by `WidgetLvcPopupHost.close` when a click lands outside the popup.

### Parameters
None.

### Returns
`void`

---

## setPosition

### Signature
```java
public void setPosition(int x, int y)
```

### Description
Moves the widget through `WidgetBase.setPosition` and then repositions the search field to the new search-text coordinates via `LvcGuiTextFields.setPosition`, which also refreshes Malilib's cached text/caret offsets. The popup moves with the control because all popup geometry is derived from `x`, `y`, `width` and `height` on demand.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | New left edge in GUI coordinates. |
| `y` | `int` | New top edge in GUI coordinates. |

### Returns
`void`

---

## isMouseOver

### Signature
```java
public boolean isMouseOver(int mouseX, int mouseY)
```

### Description
Extends `WidgetBase` hit testing with the popup area: while `open`, the accepted vertical range reaches `getOpenHeight()` pixels below the closed control, otherwise it stops at the control's own bottom edge. Horizontally the test stays within `width`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Cursor X in GUI coordinates. |
| `mouseY` | `int` | Cursor Y in GUI coordinates. |

### Returns
`boolean`  -  `true` when the cursor is inside the closed control or the expanded panel.

---

## onMouseClickedImpl

### Signature
```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

### Description
Handles the click order: focus the search field when the panel is open and the click lands in the text area, toggle the panel when the header is clicked, and return `false` only for a click that misses the header while closed. While open, a primary-button press on the scrollbar starts a drag, a press on a row selects that item, closes the panel and fires `selectionConsumer`, and any other press is swallowed so it cannot reach the dialog behind the popup. Row hit testing uses only the Y coordinate; X containment is guaranteed by `isMouseOver` in the popup-host path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Position and button of the click; `input() == 0` is the primary button. |
| `doubleClick` | `boolean` | Forwarded to the search field so it can apply its own double-click selection. |

### Returns
`boolean`  -  `true` when the click was consumed, `false` only for clicks while closed and outside the control.

---

## onMouseDragged

### Signature
```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

### Description
While `draggingScrollbar` is set, maps the cursor Y onto the scroll offset with `scrollToMouseY` and reports the drag as consumed. Otherwise defers to `WidgetBase.onMouseDragged`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Current drag position and button; only `y()` is used for scrolling. |
| `dragXAmount` | `double` | Horizontal delta since the last drag event; forwarded unchanged to `super`. |
| `dragYAmount` | `double` | Vertical delta since the last drag event; forwarded unchanged to `super`. |

### Returns
`boolean`  -  `true` while the scrollbar drag owns the gesture.

---

## onMouseReleasedImpl

### Signature
```java
public void onMouseReleasedImpl(MouseButtonEvent click)
```

### Description
Clears `draggingScrollbar` when the released button is the primary button, ending a drag. Releases of other buttons leave the flag untouched, and `super` is not invoked.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Release event; only `input()` is inspected. |

### Returns
`void`

---

## onMouseScrolledImpl

### Signature
```java
public boolean onMouseScrolledImpl(double mouseX, double mouseY, double horizontalAmount, double verticalAmount)
```

### Description
Moves `scrollOffset` by one row per scroll notch (`verticalAmount > 0` scrolls up, `< 0` scrolls down), clamps it and consumes the event whenever the panel is open, regardless of cursor position or the horizontal delta. Returns `false` when closed so scrolling falls through to the dialog.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `double` | Cursor X; unused. |
| `mouseY` | `double` | Cursor Y; unused. |
| `horizontalAmount` | `double` | Horizontal scroll delta; unused. |
| `verticalAmount` | `double` | Vertical delta; sign selects the direction, magnitude is ignored. |

### Returns
`boolean`  -  `true` when the open panel consumed the scroll.

---

## onKeyTypedImpl

### Signature
```java
protected boolean onKeyTypedImpl(KeyEvent input)
```

### Description
Ignores keys while closed. Escape closes the panel and consumes the key; every other key is forwarded to `searchField.keyPressed`, and if the field's text changed the filtered list is rebuilt. The return value is whatever the text field reported, so an unhandled key can still trigger re-filtering.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `KeyEvent` | Key event; `KeyCodes.KEY_ESCAPE` is intercepted before the field sees it. |

### Returns
`boolean`  -  `true` when the event was consumed by the escape handler or the text field.

---

## onCharTypedImpl

### Signature
```java
protected boolean onCharTypedImpl(CharacterEvent input)
```

### Description
Ignores typed characters while closed; otherwise forwards them to `searchField.charTyped` and rebuilds the filtered list when the field's text changed. The text field's handled flag is returned unchanged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `CharacterEvent` | Typed character event, forwarded verbatim to the text field. |

### Returns
`boolean`  -  `true` when the text field accepted the character.

---

## render

### Signature
```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Renders the inherited widget state and then the closed control via `renderClosedValue`. Only the 1-row closed state is drawn here; the expanded panel is painted later by `renderPopup` so it overlays sibling widgets.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Cursor X in GUI coordinates. |
| `mouseY` | `int` | Cursor Y in GUI coordinates. |
| `selected` | `boolean` | Malilib selection flag, forwarded to `super` and otherwise unused. |

### Returns
`void`

---

## renderPopup

### Signature
```java
public void renderPopup(GuiContext ctx, int mouseX, int mouseY)
```

### Description
Draws the expanded panel when `open` is set, and nothing otherwise. `WidgetLvcPopupHost.renderPopup` forwards to it from `GuiLvcPanelDialog` after the dialog's widgets and buttons have been drawn, which is what keeps the popup on top.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Cursor X, used for row hover and tooltips. |
| `mouseY` | `int` | Cursor Y, used for row hover and tooltips. |

### Returns
`void`

---

## postRenderHovered

### Signature
```java
public void postRenderHovered(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Draws the closed-state tooltip returned by `closedTooltipLines()` when the panel is closed, the line list is non-empty and the cursor is over the closed control.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Cursor X in GUI coordinates. |
| `mouseY` | `int` | Cursor Y in GUI coordinates. |
| `selected` | `boolean` | Malilib selection flag; unused. |

### Returns
`void`

---

## isValidItem

### Signature
```java
protected boolean isValidItem(@Nullable T item)
```

### Description
Admission test applied by `setItems`; the default rejects only `null`. Subclasses narrow it, for example `WidgetLvcBranchDropdown` also rejects blank strings.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `item` | `@Nullable T` | Candidate item, possibly `null` from the caller's list. |

### Returns
`boolean`  -  `true` when the item may be stored.

---

## itemMatchesFilter

### Signature
```java
protected boolean itemMatchesFilter(T item, String filter)
```

### Description
Default filter predicate: an empty filter matches everything, otherwise the lowercased `itemLabel` must contain the filter as a substring. `filter` is already trimmed and lowercased (with `Locale.ROOT`) by `updateFilteredItems`, so overrides need not normalise it again.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `item` | `T` | Item being tested; non-null because invalid entries never reach `items`. |
| `filter` | `String` | Trimmed, lowercased query; empty means no filtering. |

### Returns
`boolean`  -  `true` when the item should appear in the panel.

---

## itemLabel

### Signature
```java
protected abstract String itemLabel(T item)
```

### Description
Supplies the text used both for the visible row/closed label and for filter matching. Implementations must return a stable, non-null string; it may be called during the superclass constructor, before subclass fields are initialised.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `item` | `T` | Item to label; may be the currently selected item. |

### Returns
`String`  -  display and match text for the item.

---

## emptyListText

### Signature
```java
protected abstract String emptyListText()
```

### Description
Text drawn inside the panel when no item matches the current filter, so the expanded panel is never blank.

### Parameters
None.

### Returns
`String`  -  message displayed when no item matches the filter.

---

## noSelectionText

### Signature
```java
protected abstract String noSelectionText()
```

### Description
Text rendered by `closedLabel` when no item is selected; the default `closedLabel` returns it verbatim.

### Parameters
None.

### Returns
`String`  -  label shown while nothing is selected.

---

## closedLabel

### Signature
```java
protected String closedLabel(@Nullable T selectedItem)
```

### Description
Default closed-state label: `noSelectionText()` for a `null` selection, `itemLabel(selectedItem)` otherwise. Subclasses override it to replace the text entirely, for example to show a detached-HEAD commit id.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `selectedItem` | `@Nullable T` | Current selection, possibly `null`. |

### Returns
`String`  -  label to draw in the closed control.

---

## renderClosedIcon

### Signature
```java
protected abstract void renderClosedIcon(GuiContext ctx, int x, int y)
```

### Description
Draws the icon at the left of the closed control, vertically centred by the caller. Not called while the panel is open, because the search icon takes that slot.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `x` | `int` | Icon left edge, already inset by `ICON_PADDING`. |
| `y` | `int` | Icon top edge, already centred against `iconSize()`. |

### Returns
`void`

---

## renderRowIcon

### Signature
```java
protected abstract void renderRowIcon(GuiContext ctx, T item, int x, int y)
```

### Description
Draws the per-item icon inside a list row, before the row label. Called once per visible row during `renderRows`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `item` | `T` | Row item, used for per-item icon selection. |
| `x` | `int` | Icon left edge inside the row. |
| `y` | `int` | Icon top edge, vertically centred in the row. |

### Returns
`void`

---

## closedTooltipLines

### Signature
```java
protected List<String> closedTooltipLines()
```

### Description
Lines for the hover tooltip of the closed control; the default is an empty immutable list, which suppresses the tooltip. Subclasses return translation keys resolved elsewhere, as `WidgetLvcBranchDropdown` does.

### Parameters
None.

### Returns
`List<String>`  -  tooltip lines; never `null`.

---

## iconSize

### Signature
```java
protected int iconSize()
```

### Description
Square icon edge in pixels, default `14`. Used for the closed icon offset, the search-text X, every row text X and the row icon centring. It is called from the constructor while the search field geometry is computed, so overrides must not depend on subclass state.

### Parameters
None.

### Returns
`int`  -  icon width and height in pixels.

---

## renderClosedValue

### Signature
```java
private void renderClosedValue(GuiContext ctx)
```

### Description
Paints the outlined closed box (`0xFF101010` fill, `0xFFC0C0C0` border). When open it draws the search icon, extracts the search field's render state and draws the up arrow; when closed it draws the icon from `renderClosedIcon`, the ellipsized `closedLabel` in `0xFFE0E0E0` and the down arrow. The up/down arrow is placed at `getArrowX()`, and the label width is `getArrowX() - textX - ICON_TEXT_GAP`, floored at `8`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context, also used to reach the `GuiGraphics` for the text field. |

### Returns
`void`

---

## renderOpenPanel

### Signature
```java
private void renderOpenPanel(GuiContext ctx, int mouseX, int mouseY)
```

### Description
Paints the popup background (`0xF0101010` fill, `0xFFE0E0E0` border) at `y + height` with height `getOpenHeight()`, then delegates to `renderRows`, `renderScrollbar` and `renderHoveredItemTooltip` in that order so rows sit under the scrollbar and the tooltip draws last.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Cursor X for row hover and tooltips. |
| `mouseY` | `int` | Cursor Y for row hover and tooltips. |

### Returns
`void`

---

## renderRows

### Signature
```java
private void renderRows(GuiContext ctx, int mouseX, int mouseY)
```

### Description
Draws `emptyListText()` once when `filteredItems` is empty, otherwise the rows from `scrollOffset` up to `min(size, scrollOffset + getVisibleRowCount())`. Row backgrounds alternate `0xA0303030`/`0xA0101010` (based on the absolute item index), switch to `0xA0707070` when selected or hovered, then the row icon from `renderRowIcon` and the ellipsized label in `0xFFFFFFFF`. Selection is decided with `item.equals(this.selectedItem)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Cursor X used for row hover testing. |
| `mouseY` | `int` | Cursor Y used for row hover testing. |

### Returns
`void`

---

## renderScrollbar

### Signature
```java
private void renderScrollbar(GuiContext ctx)
```

### Description
Returns immediately when `getMaxScroll()` is `0`. Otherwise draws a `0xA0202020` track at `getScrollbarTrackX`/`getScrollbarTrackY` with `getScrollbarTrackHeight()` and a `0xFFE0E0E0` thumb whose offset is `(trackHeight - thumbHeight) * scrollOffset / maxScroll`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |

### Returns
`void`

---

## renderHoveredItemTooltip

### Signature
```java
private void renderHoveredItemTooltip(GuiContext ctx, int mouseX, int mouseY)
```

### Description
When the cursor is over a row and that row's label is wider than the row's text area, draws the label as a wrapped tooltip using `LvcGuiText.wrapTextToWidth`. The wrap width is `max(80, min(220, scaledWindowWidth - 32))`, keeping the tooltip on screen on narrow windows.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Cursor X, tooltip anchor and row hit test. |
| `mouseY` | `int` | Cursor Y, tooltip anchor and row hit test. |

### Returns
`void`

---

## setOpen

### Signature
```java
private void setOpen(boolean open)
```

### Description
Central state transition for the panel. Opening clears and focuses the search field; closing blurs and clears it and resets `draggingScrollbar`. Both directions finish with `updateFilteredItems()`, which restores the unfiltered list, clamps `scrollOffset` and therefore keeps the previous scroll position across a reopen when the list is unchanged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `open` | `boolean` | Target state. |

### Returns
`void`

---

## updateFilteredItems

### Signature
```java
private void updateFilteredItems()
```

### Description
Reads `searchField.getValueWrapper()`, trims and lowercases it with `Locale.ROOT`, rebuilds `filteredItems` from `items` in order using `itemMatchesFilter`, and clamps `scrollOffset`. An empty `items` list therefore always yields an empty `filteredItems`, whatever the query.

### Parameters
None.

### Returns
`void`

---

## getItemIndexAt

### Signature
```java
private int getItemIndexAt(int mouseY)
```

### Description
Converts a cursor Y into an index into `filteredItems`: returns `-1` above the list or below the last visible row, otherwise `scrollOffset + (mouseY - getListY()) / ROW_HEIGHT` when that index is in range. It ignores X entirely and never checks the panel bounds below the last row.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseY` | `int` | Cursor Y in GUI coordinates. |

### Returns
`int`  -  filtered-list index, or `-1` when no row is under the cursor.

---

## isMouseOverScrollbar

### Signature
```java
private boolean isMouseOverScrollbar(int mouseX, int mouseY)
```

### Description
True only when scrolling is possible (`getMaxScroll() > 0`) and the cursor lies inside the `SCROLLBAR_WIDTH`-wide track rectangle.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Cursor X in GUI coordinates. |
| `mouseY` | `int` | Cursor Y in GUI coordinates. |

### Returns
`boolean`  -  `true` when the cursor is on the scrollbar.

---

## isMouseOverRow

### Signature
```java
private boolean isMouseOverRow(int mouseX, int mouseY, int rowY)
```

### Description
Horizontal/vertical band test for one row: the X range is bounded by the scrollbar track when scrolling is possible, otherwise by the panel's right edge minus one; the Y range is `rowY` to `rowY + ROW_HEIGHT`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Cursor X in GUI coordinates. |
| `mouseY` | `int` | Cursor Y in GUI coordinates. |
| `rowY` | `int` | Top edge of the row being tested. |

### Returns
`boolean`  -  `true` when the cursor is inside that row's drawable area.

---

## scrollToMouseY

### Signature
```java
private void scrollToMouseY(int mouseY)
```

### Description
Maps the cursor Y onto `scrollOffset` so the thumb centre follows the cursor: it clamps `mouseY - trackY - thumbHeight / 2` to `[0, travel]`, scales by `maxScroll / travel` and rounds, then clamps again. Returns unchanged when `getMaxScroll()` or the thumb travel is non-positive.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseY` | `int` | Cursor Y in GUI coordinates. |

### Returns
`void`

---

## getScrollbarTrackX

### Signature
```java
private int getScrollbarTrackX()
```

### Description
Left edge of the scrollbar track, `x + width - SCROLLBAR_WIDTH - 1`, leaving a one-pixel right margin inside the panel.

### Parameters
None.

### Returns
`int`  -  track X in GUI coordinates.

---

## getScrollbarTrackY

### Signature
```java
private int getScrollbarTrackY()
```

### Description
Top edge of the scrollbar track, which is the first row's top edge (`getListY()`).

### Parameters
None.

### Returns
`int`  -  track Y in GUI coordinates.

---

## getScrollbarTrackHeight

### Signature
```java
private int getScrollbarTrackHeight()
```

### Description
Track height in pixels, `getVisibleRowCount() * ROW_HEIGHT`, so the track spans exactly the visible rows.

### Parameters
None.

### Returns
`int`  -  track height in pixels.

---

## getScrollbarThumbHeight

### Signature
```java
private int getScrollbarThumbHeight(int trackHeight)
```

### Description
Thumb height proportional to the visible fraction of the list, `max(12, trackHeight * visibleRows / max(visibleRows, filteredItems.size()))`; the inner `max` guards against a zero-length filtered list and the outer floor keeps the thumb draggable.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `trackHeight` | `int` | Track height in pixels, normally from `getScrollbarTrackHeight()`. |

### Returns
`int`  -  thumb height in pixels, at least `12`.

---

## isMouseOverButton

### Signature
```java
private boolean isMouseOverButton(int mouseX, int mouseY)
```

### Description
Hit test for the closed control only: `x` to `x + width` and `y` to `y + height`, excluding the popup area added by `isMouseOver`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Cursor X in GUI coordinates. |
| `mouseY` | `int` | Cursor Y in GUI coordinates. |

### Returns
`boolean`  -  `true` when the cursor is on the closed control.

---

## isMouseOverSearch

### Signature
```java
private boolean isMouseOverSearch(int mouseX, int mouseY)
```

### Description
Hit test for the embedded search field: the X range is `getSearchTextX()` to `getSearchTextX() + getSearchTextWidth()`, the Y range is the closed control's band. Used while open to decide whether a click focuses the text field instead of closing the panel.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Cursor X in GUI coordinates. |
| `mouseY` | `int` | Cursor Y in GUI coordinates. |

### Returns
`boolean`  -  `true` when the cursor is over the search text area.

---

## getSearchTextX

### Signature
```java
private int getSearchTextX()
```

### Description
Left edge of the search text, shared with the closed label so the text does not jump when the panel opens. Delegates to `getClosedTextX()`.

### Parameters
None.

### Returns
`int`  -  search text X in GUI coordinates.

---

## getSearchTextY

### Signature
```java
private int getSearchTextY()
```

### Description
Top edge of the 14-pixel-tall search field, `y + (height - 14) / 2 + 1`, which centres it in the closed control.

### Parameters
None.

### Returns
`int`  -  search field Y in GUI coordinates.

---

## getSearchTextWidth

### Signature
```java
private int getSearchTextWidth()
```

### Description
Width available to the search field: the gap between `getSearchTextX()` and `getArrowX()`, less `ICON_TEXT_GAP`, floored at `20`.

### Parameters
None.

### Returns
`int`  -  search field width in pixels.

---

## getListY

### Signature
```java
private int getListY()
```

### Description
Top edge of the first list row, `y + height + 1`, one pixel below the closed control so the two boxes do not share a border.

### Parameters
None.

### Returns
`int`  -  first row Y in GUI coordinates.

---

## getOpenHeight

### Signature
```java
private int getOpenHeight()
```

### Description
Total popup height, `getVisibleRowCount() * ROW_HEIGHT + 2`, i.e. the rows plus a one-pixel border on each side.

### Parameters
None.

### Returns
`int`  -  popup height in pixels.

---

## getVisibleRowCount

### Signature
```java
private int getVisibleRowCount()
```

### Description
Number of rows the panel draws: `1` when the filtered list is empty (so `emptyListText()` has a row), otherwise `min(getVisibleRowLimit(), filteredItems.size())`.

### Parameters
None.

### Returns
`int`  -  rows to draw, always at least `1`.

---

## getMaxScroll

### Signature
```java
private int getMaxScroll()
```

### Description
Largest legal `scrollOffset`, `max(0, filteredItems.size() - getVisibleRowLimit())`. Zero means everything fits and the scrollbar is hidden.

### Parameters
None.

### Returns
`int`  -  maximum scroll offset, never negative.

---

## getVisibleRowLimit

### Signature
```java
private int getVisibleRowLimit()
```

### Description
Caps the panel by both the constructor's `maxVisibleRows` and the screen: `availableHeight = max(ROW_HEIGHT, scaledWindowHeight - getListY() - 2)`, then `max(1, min(maxVisibleRows, availableHeight / ROW_HEIGHT))`. The result depends on the current GUI scale, so it can change while the panel is open.

### Parameters
None.

### Returns
`int`  -  row capacity of the panel, at least `1`.

---

## clampScrollOffset

### Signature
```java
private void clampScrollOffset()
```

### Description
Forces `scrollOffset` into `[0, getMaxScroll()]`. Called after filtering, after scrolling and after a scrollbar drag, so the offset can never point past the end of the filtered list.

### Parameters
None.

### Returns
`void`

---

## getClosedTextX

### Signature
```java
private int getClosedTextX()
```

### Description
Left edge of the closed label, `x + ICON_PADDING + iconSize() + ICON_TEXT_GAP`, which clears the closed icon.

### Parameters
None.

### Returns
`int`  -  label X in GUI coordinates.

---

## getRowTextX (No-args)

### Signature
```java
private int getRowTextX()
```

### Description
Left edge of the row text using the standard row origin, `getRowTextX(x + 1)`; used for the `emptyListText()` message.

### Parameters
None.

### Returns
`int`  -  row text X in GUI coordinates.

---

## getRowTextX (int)

### Signature
```java
private int getRowTextX(int rowX)
```

### Description
Left edge of the row text inside a row that starts at `rowX`, adding `ICON_PADDING + iconSize() + ICON_TEXT_GAP`. Also used to measure the tooltip trigger width in `renderHoveredItemTooltip`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `rowX` | `int` | Left edge of the row being drawn. |

### Returns
`int`  -  row text X in GUI coordinates.

---

## getRowTextRightX

### Signature
```java
private int getRowTextRightX(int rowX, int rowWidth)
```

### Description
Right limit of the row text: `rowX + rowWidth - ICON_PADDING`, additionally capped at `getScrollbarTrackX() - 2` when a scrollbar is drawn, so text never runs under the track.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `rowX` | `int` | Left edge of the row. |
| `rowWidth` | `int` | Row width in pixels. |

### Returns
`int`  -  right limit of the text area in GUI coordinates.

---

## getArrowX

### Signature
```java
private int getArrowX()
```

### Description
Left edge of the open/close arrow, `x + width - ARROW_PADDING - Icons.ARROW_DOWN.getWidth()`. Both arrow icons share this X, and it also bounds the label and search-text widths.

### Parameters
None.

### Returns
`int`  -  arrow X in GUI coordinates.

---

## See Also

- **Software Detailed Design:** [WidgetLvcSearchableListDropdown_SDD.md](./WidgetLvcSearchableListDropdown_SDD.md)
- **Concrete subclass:** [WidgetLvcBranchDropdown.md](./WidgetLvcBranchDropdown.md)
- **Popup host:** [WidgetLvcPopupHost.md](./WidgetLvcPopupHost.md)
- **Text helpers:** [LvcGuiText.md](../LvcGuiText.md)
- **Text field positioning:** [LvcGuiTextFields.md](../../util/LvcGuiTextFields.md)
