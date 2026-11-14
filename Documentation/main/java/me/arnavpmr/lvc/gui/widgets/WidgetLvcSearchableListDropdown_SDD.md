# WidgetLvcSearchableListDropdown — Software Detailed Design

> **API Documentation:** [WidgetLvcSearchableListDropdown.md](./WidgetLvcSearchableListDropdown.md)  
> **Source File:** [WidgetLvcSearchableListDropdown.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcSearchableListDropdown.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `setItems()`](#6-setitems)
- [7. `setSelectedItem()`](#7-setselecteditem)
- [8. `selectedItem()`](#8-selecteditem)
- [9. `isOpen()`](#9-isopen)
- [10. `isDraggingScrollbar()`](#10-isdraggingscrollbar)
- [11. `close()`](#11-close)
- [12. `setPosition()`](#12-setposition)
- [13. `isMouseOver()`](#13-ismouseover)
- [14. `onMouseClickedImpl()`](#14-onmouseclickedimpl)
- [15. `onMouseDragged()`](#15-onmousedragged)
- [16. `onMouseReleasedImpl()`](#16-onmousereleasedimpl)
- [17. `onMouseScrolledImpl()`](#17-onmousescrolledimpl)
- [18. `onKeyTypedImpl()`](#18-onkeytypedimpl)
- [19. `onCharTypedImpl()`](#19-onchartypedimpl)
- [20. `render()`](#20-render)
- [21. `renderPopup()`](#21-renderpopup)
- [22. `postRenderHovered()`](#22-postrenderhovered)
- [23. `isValidItem()`](#23-isvaliditem)
- [24. `itemMatchesFilter()`](#24-itemmatchesfilter)
- [25. `itemLabel()`](#25-itemlabel)
- [26. `emptyListText()`](#26-emptylisttext)
- [27. `noSelectionText()`](#27-noselectiontext)
- [28. `closedLabel()`](#28-closedlabel)
- [29. `renderClosedIcon()`](#29-renderclosedicon)
- [30. `renderRowIcon()`](#30-renderrowicon)
- [31. `closedTooltipLines()`](#31-closedtooltiplines)
- [32. `iconSize()`](#32-iconsize)
- [33. `renderClosedValue()`](#33-renderclosedvalue)
- [34. `renderOpenPanel()`](#34-renderopenpanel)
- [35. `renderRows()`](#35-renderrows)
- [36. `renderScrollbar()`](#36-renderscrollbar)
- [37. `renderHoveredItemTooltip()`](#37-renderhovereditemtooltip)
- [38. `setOpen()`](#38-setopen)
- [39. `updateFilteredItems()`](#39-updatefiltereditems)
- [40. `getItemIndexAt()`](#40-getitemindexat)
- [41. `isMouseOverScrollbar()`](#41-ismouseoverscrollbar)
- [42. `isMouseOverRow()`](#42-ismouseoverrow)
- [43. `scrollToMouseY()`](#43-scrolltomousey)
- [44. `getScrollbarTrackX()`](#44-getscrollbartrackx)
- [45. `getScrollbarTrackY()`](#45-getscrollbartracky)
- [46. `getScrollbarTrackHeight()`](#46-getscrollbartrackheight)
- [47. `getScrollbarThumbHeight()`](#47-getscrollbarthumbheight)
- [48. `isMouseOverButton()`](#48-ismouseoverbutton)
- [49. `isMouseOverSearch()`](#49-ismouseoversearch)
- [50. `getSearchTextX()`](#50-getsearchtextx)
- [51. `getSearchTextY()`](#51-getsearchtexty)
- [52. `getSearchTextWidth()`](#52-getsearchtextwidth)
- [53. `getListY()`](#53-getlisty)
- [54. `getOpenHeight()`](#54-getopenheight)
- [55. `getVisibleRowCount()`](#55-getvisiblerowcount)
- [56. `getMaxScroll()`](#56-getmaxscroll)
- [57. `getVisibleRowLimit()`](#57-getvisiblerowlimit)
- [58. `clampScrollOffset()`](#58-clampscrolloffset)
- [59. `getClosedTextX()`](#59-getclosedtextx)
- [60. `getRowTextX()` (No-args)](#60-getrowtextx-no-args)
- [61. `getRowTextX()` (int)](#61-getrowtextx-int)
- [62. `getRowTextRightX()`](#62-getrowtextrightx)
- [63. `getArrowX()`](#63-getarrowx)


## Usage

The dropdown is a building block of the branch-management GUIs: `GuiLvcDeleteBranchDialog`, `GuiLvcMergeBranchDialog` and `GuiLvcRenameBranchDialog` create a `WidgetLvcBranchDropdown` through `GuiLvcPanelDialog.addPopup`, and `GuiLvcProjectManager` composes `WidgetLvcBranchControls`, which constructs one directly and owns a `WidgetLvcPopupHost` for it. The host centralises the popup contract — it forwards clicks, drags, release, scroll, key and char events and calls `render`/`renderPopup` at the right time — so this class never registers itself with a screen. Its lifecycle is: constructed once by the owning dialog, mutated through `setItems`/`setSelectedItem` when repository state refreshes, and destroyed with the dialog. Everything runs on the client render thread; the class performs no I/O, no scheduling and no epoch checks, and it only stores the caller's `Consumer` for later callback.

---

## 1. Overview

`WidgetLvcSearchableListDropdown` implements a single-select combo box with an incremental text filter, in the visual idiom of Litematica/Malilib widgets. It owns four concerns: (1) admission and de-duplication of the candidate list (`items`), (2) filter-as-you-type through a `GuiTextFieldGeneric` (`filteredItems`), (3) a scrollable popup with a proportional scrollbar, and (4) hit testing plus drawing for both the closed control and the open panel. Concrete presentation is delegated to seven subclass hooks — `itemLabel`, `emptyListText`, `noSelectionText`, `closedLabel`, `renderClosedIcon`, `renderRowIcon`, `closedTooltipLines` — plus two policy hooks, `isValidItem` and `itemMatchesFilter`, and one geometry hook, `iconSize`.

Key collaborators are the Malilib `WidgetBase` (geometry, `textRenderer`, `fontHeight`, `drawString`, `getStringWidth`, input dispatch to the `*Impl` hooks), `GuiTextFieldGeneric` for text capture, `RenderUtils` for boxes, rectangles and hover text, `GuiUtils` for the scaled screen height used to cap the panel, Litematica's `Icons` for the search/up/down glyphs, `LvcGuiText` for ellipsizing and wrapping, and `LvcGuiTextFields` for repositioning the text field when the widget moves. Two invariants hold at all times: `filteredItems` is exactly the subset of `items` accepted by `itemMatchesFilter` under the current search text, and `scrollOffset` is within `[0, getMaxScroll()]` — every mutation ends in `updateFilteredItems` or `clampScrollOffset`. The popup is anchored entirely by derived geometry (`getListY`, `getOpenHeight`, `getScrollbarTrack*`), so it follows the control after `setPosition` without extra state.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcSearchableListDropdown.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;
import java.util.function.Consumer;
import javax.annotation.Nullable;
import net.minecraft.client.input.CharacterEvent;
import net.minecraft.client.input.KeyEvent;
import net.minecraft.client.input.MouseButtonEvent;
import me.arnavpmr.lvc.gui.LvcGuiText;
import me.arnavpmr.lvc.util.LvcGuiTextFields;

import fi.dy.masa.litematica.gui.Icons;
import fi.dy.masa.malilib.gui.GuiTextFieldGeneric;
import fi.dy.masa.malilib.gui.widgets.WidgetBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.GuiUtils;
import fi.dy.masa.malilib.util.KeyCodes;
```

- `java.util` (`ArrayList`, `List`)  -  the `items`/`filteredItems` lists are mutable and rebuilt in place.
- `java.util.Locale`  -  `Locale.ROOT` keeps the lowercase filter matching locale-independent.
- `java.util.function.Consumer`  -  the `selectionConsumer` callback invoked on a user pick.
- `javax.annotation.Nullable`  -  marks the optional selection and nullable item parameters.
- `net.minecraft.client.input` (`CharacterEvent`, `KeyEvent`, `MouseButtonEvent`)  -  Minecraft 26.2 input records handed in by Malilib; `MouseButtonEvent.input()` distinguishes mouse buttons.
- `me.arnavpmr.lvc.gui.LvcGuiText`  -  `ellipsizeToWidth` for single-line labels and `wrapTextToWidth` for the hovered-row tooltip.
- `me.arnavpmr.lvc.util.LvcGuiTextFields`  -  `setPosition`, which moves the text field and refreshes its cached text position after `setPosition`.
- `fi.dy.masa.litematica.gui.Icons`  -  `FILE_ICON_SEARCH`, `ARROW_UP` and `ARROW_DOWN`, the latter also supplying the arrow width used for layout.
- Malilib GUI/render (`GuiTextFieldGeneric`, `WidgetBase`, `GuiContext`, `RenderUtils`, `GuiUtils`)  -  the widget base class, text input, draw context, primitives and scaled screen height.
- `fi.dy.masa.malilib.util.KeyCodes`  -  `KEY_ESCAPE`, which closes the popup before the text field sees the key.

---

## 3. Class Declaration

```java
public abstract class WidgetLvcSearchableListDropdown<T> extends WidgetBase
{
```

The class is `abstract` with a generic item type and a `protected` constructor: the widget cannot be used directly, only through a subclass that supplies labels and icons. Extending Malilib's `WidgetBase` gives it the standard widget geometry and the `onMouseClicked`/`onMouseDragged`/`onMouseReleased`/`onMouseScrolled`/`onKeyTyped`/`onCharTyped` entry points that dispatch into the `*Impl` methods overridden here.

---

## 4. Instance Fields

```java
private static final int ROW_HEIGHT;
private static final int SCROLLBAR_WIDTH;
private static final int ICON_PADDING;
private static final int ICON_TEXT_GAP;
private static final int ARROW_PADDING;
private static final int TOOLTIP_MAX_WIDTH;
private static final int TOOLTIP_SCREEN_PADDING;
private final List<T> items;
private final List<T> filteredItems;
private final GuiTextFieldGeneric searchField;
private final Consumer<T> selectionConsumer;
private final int maxVisibleRows;
@Nullable private T selectedItem;
private boolean open;
private boolean draggingScrollbar;
private int scrollOffset;
```

| Field | Type | Description |
|-------|------|-------------|
| `ROW_HEIGHT` | `static final int` | `18`; the single unit of vertical list geometry, used for rows, track height and thumbnail scaling. |
| `SCROLLBAR_WIDTH` | `static final int` | `4`; width of the track and thumb drawn by `renderScrollbar`. |
| `ICON_PADDING` | `static final int` | `2`; left inset for the closed icon and for each row icon. |
| `ICON_TEXT_GAP` | `static final int` | `4`; space between an icon and the text after it. |
| `ARROW_PADDING` | `static final int` | `5`; right inset before the open/close arrow. |
| `TOOLTIP_MAX_WIDTH` | `static final int` | `220`; hard cap on the wrapped tooltip width. |
| `TOOLTIP_SCREEN_PADDING` | `static final int` | `32`; screen-width margin subtracted before the tooltip cap is applied. |
| `items` | `List<T>` | Admitted items in insertion order; only `setItems` writes it, and it keeps the caller's order minus invalid entries and duplicates. |
| `filteredItems` | `List<T>` | Filtered view rebuilt by `updateFilteredItems`; all rendering and hit testing indexes into it. |
| `searchField` | `GuiTextFieldGeneric` | Filter input; constructed once, bordered off, limited to `128` characters, and cleared on every open/close transition. |
| `selectionConsumer` | `Consumer<T>` | Selection callback, stored as given and never null-checked; it is invoked only from `onMouseClickedImpl`. |
| `maxVisibleRows` | `int` | Row cap supplied by the caller, normalised to `>= 1`; the effective cap is smaller when the screen is short. |
| `selectedItem` | `@Nullable T` | Selection compared by `equals` during rendering and used for the closed label; may reference an item no longer in `items`. |
| `open` | `boolean` | Popup visibility flag; gates input handling and the extended `isMouseOver` area. |
| `draggingScrollbar` | `boolean` | Set on a primary-button press over the track, cleared on release or close. |
| `scrollOffset` | `int` | First visible filtered index; clamped by `clampScrollOffset` after each change. |

---

## 5. Constructor

```java
protected WidgetLvcSearchableListDropdown(int x, int y, int width, int height, int maxVisibleRows,
                                          List<T> items, @Nullable T selectedItem, Consumer<T> selectionConsumer)
```

Initialisation is ordered: `super(x, y, width, height)` establishes the geometry, `maxVisibleRows` is clamped with `Math.max(1, maxVisibleRows)`, and the consumer is stored as-is. The search field is then created at `getSearchTextX()`/`getSearchTextY()` with height `14`, width `getSearchTextWidth()` and the inherited `textRenderer`, configured borderless with `setMaxLength(128)`, text colour `0xFFFFFFFF` and uneditable colour `0xFFAAAAAA`. Finally `setItems(items)` and `setSelectedItem(selectedItem)` are applied.

Two construction-order hazards are real: `getSearchTextX()`/`getSearchTextWidth()` call the overridable `iconSize()`, and `setItems` → `updateFilteredItems` → `itemMatchesFilter` → `itemLabel` invokes subclass hooks, all before the subclass constructor body runs — overrides must therefore not depend on subclass field initialisation. Neither `items` nor `selectionConsumer` is validated, so a `null` list fails with `NullPointerException` inside `setItems` and a `null` consumer fails later on the first pick.

---

## 6. `setItems()`

```java
public void setItems(List<T> items)
```

Clears `this.items` and re-adds each entry of the argument that passes `isValidItem(item)` and is not already present (`!this.items.contains(item)`, an `equals` check), so the first occurrence wins and input order is preserved. It then calls `updateFilteredItems()`, which rebuilds `filteredItems` and clamps `scrollOffset`. The current selection is deliberately left alone — a selection that is no longer in the list keeps rendering until the caller calls `setSelectedItem`. `null` input throws `NullPointerException` on the for-each.

---

## 7. `setSelectedItem()`

```java
public void setSelectedItem(@Nullable T selectedItem)
```

Assigns `selectedItem` unconditionally: the value is not checked with `isValidItem`, not looked up in `items`, not scrolled into view and not echoed to `selectionConsumer`. This makes the setter idempotent and free of side effects, which matters because callers refresh the selection from repository state while the popup may be open. Passing `null` restores the `noSelectionText()` presentation on the next render.

---

## 8. `selectedItem()`

```java
@Nullable
protected T selectedItem()
```

Protected read accessor for subclasses that need the selection to build a custom closed label or icon, without granting external mutation. It returns the field verbatim, including stale selections that are no longer in `items`.

---

## 9. `isOpen()`

```java
public boolean isOpen()
```

Returns the `open` flag. `WidgetLvcPopupHost.isOpen` forwards to it, and `GuiLvcPanelDialog.isPopupOpen` uses the host to suppress button hover and to decide whether a click belongs to the popup, so this flag indirectly controls dialog-level input routing.

---

## 10. `isDraggingScrollbar()`

```java
public boolean isDraggingScrollbar()
```

Returns `draggingScrollbar`, which is set by `onMouseClickedImpl` when the primary button goes down on the track and cleared by `onMouseReleasedImpl` and by `setOpen(false)`. The flag is maintained purely as observable widget state: no class in this repository reads it, so it exists for hosts that need to know whether a drag currently belongs to the scrollbar.

---

## 11. `close()`

```java
public void close()
```

Delegates to `setOpen(false)`, which blurs and clears the search field, resets `draggingScrollbar` and re-runs filtering to restore the full list. `WidgetLvcPopupHost.close` calls it when a modal click lands outside the dropdown, and `WidgetLvcBranchControls.closePopup` exposes that to the project panel.

---

## 12. `setPosition()`

```java
public void setPosition(int x, int y)
```

After `super.setPosition(x, y)`, the search field is repositioned with `LvcGuiTextFields.setPosition(this.searchField, this.getSearchTextX(), this.getSearchTextY())`. That helper sets the field's X/Y and then re-toggles its border state to refresh Malilib's shadowed text and caret offsets, which would otherwise keep rendering at the old location. All popup geometry is recomputed from the new `x`/`y`, so no additional state needs updating.

---

## 13. `isMouseOver()`

```java
public boolean isMouseOver(int mouseX, int mouseY)
```

Computes `bottom` as `y + height + getOpenHeight()` when open and `y + height` when closed, then tests the cursor against the horizontal span `[x, x + width)` and the vertical span `[y, bottom)`. Extending the hit box while open is what lets `WidgetLvcPopupHost.handleModalClick` route clicks in the panel to the dropdown instead of treating them as background clicks that would close it.

---

## 14. `onMouseClickedImpl()`

```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

The branch order is significant. (1) If open and `isMouseOverSearch(mouseX, mouseY)`, the click is forwarded to `searchField.mouseClicked(click, doubleClick)` and consumed, so clicking the text area never toggles the panel. (2) If `isMouseOverButton`, the panel toggles and the click is consumed — this is how the closed control opens and how the header closes the panel again. (3) If closed, return `false`. (4) If the primary button (`click.input() == 0`) is over the scrollbar, `scrollToMouseY(mouseY)` jumps the thumb to the cursor and `draggingScrollbar` is set. (5) Otherwise `getItemIndexAt(mouseY)` resolves a row: the item is assigned to `selectedItem`, the panel closes, and `selectionConsumer.accept(item)` fires. (6) Any remaining click while open returns `true` — the popup is modal and must swallow presses that miss every row, otherwise they would leak into the dialog beneath.

Note that row resolution uses only `mouseY`; horizontal containment is guaranteed only because the popup host checks `isMouseOver` before forwarding.

---

## 15. `onMouseDragged()`

```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

While `draggingScrollbar` is set it ignores the deltas and calls `scrollToMouseY((int) click.y())`, returning `true` so the gesture stays captured by the scrollbar. For every other drag it defers to `WidgetBase.onMouseDragged`, preserving the base class behaviour for subclasses that place interactive content elsewhere.

---

## 16. `onMouseReleasedImpl()`

```java
public void onMouseReleasedImpl(MouseButtonEvent click)
```

Clears `draggingScrollbar` when `click.input() == 0`. Releases of other buttons are ignored, and `super` is not called, so only the drag flag is affected. Without this reset a drag that ended outside the widget would keep scrolling on the next mouse move.

---

## 17. `onMouseScrolledImpl()`

```java
public boolean onMouseScrolledImpl(double mouseX, double mouseY, double horizontalAmount, double verticalAmount)
```

Returns `false` immediately when closed, letting the dialog scroll instead. When open it decrements `scrollOffset` for `verticalAmount > 0` and increments it for `verticalAmount < 0` — one row per event, magnitude ignored — then calls `clampScrollOffset()` and returns `true`. The cursor position and horizontal delta are unused, so scrolling anywhere on screen moves the open list.

---

## 18. `onKeyTypedImpl()`

```java
protected boolean onKeyTypedImpl(KeyEvent input)
```

Bails out with `false` when the panel is closed. `KeyCodes.KEY_ESCAPE` is intercepted before the text field, closing the panel and consuming the event. All other keys are delegated to `searchField.keyPressed(input)`; the field value is captured before and after the call, and `updateFilteredItems()` runs only when the text actually changed. The method returns the field's handled flag, so a key the field ignores can still have triggered a re-filter if it modified the text.

---

## 19. `onCharTypedImpl()`

```java
protected boolean onCharTypedImpl(CharacterEvent input)
```

The character-level twin of `onKeyTypedImpl`: it returns `false` while closed, otherwise forwards the event to `searchField.charTyped(input)` and re-filters when the captured value differs from the value after the call. It does not intercept escape, because escape arrives as a `KeyEvent`.

---

## 20. `render()`

```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Calls `super.render(...)` and then `renderClosedValue(ctx)`. Only the closed control is drawn here; the open panel is painted later through `renderPopup`, which the popup host invokes after the dialog has drawn its other widgets and buttons, guaranteeing the panel sits above them.

---

## 21. `renderPopup()`

```java
public void renderPopup(GuiContext ctx, int mouseX, int mouseY)
```

Draws the expanded panel via `renderOpenPanel` when `open` is set and does nothing otherwise. `WidgetLvcPopupHost.renderPopup` and `WidgetLvcBranchControls.renderPopup` forward here, and `GuiLvcPanelDialog.drawContents` calls the host after `drawPanelForeground`, so the popup is always the last thing drawn in the panel.

---

## 22. `postRenderHovered()`

```java
public void postRenderHovered(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Collects `closedTooltipLines()` once, and when the panel is closed, the list is non-empty and the cursor is over the closed control, draws those lines with `RenderUtils.drawHoverText`. The `selected` flag is unused; the `open` guard keeps the tooltip from overlapping the panel.

---

## 23. `isValidItem()`

```java
protected boolean isValidItem(@Nullable T item)
```

Admission policy used only by `setItems`; the default rejects `null` alone. Subclasses tighten it — `WidgetLvcBranchDropdown` also rejects blank strings — and may rely on being called with `null` candidates from the caller's list. Because it runs during construction, an override must not read subclass fields.

---

## 24. `itemMatchesFilter()`

```java
protected boolean itemMatchesFilter(T item, String filter)
```

Default predicate: `filter.isEmpty()` matches everything, otherwise `itemLabel(item).toLowerCase(Locale.ROOT).contains(filter)`. The `filter` argument has already been trimmed and lowercased by `updateFilteredItems`, so this method performs no normalisation of its own; overrides that match on different text can ignore `itemLabel` entirely.

---

## 25. `itemLabel()`

```java
protected abstract String itemLabel(T item)
```

The single presentation seam for text: used for row labels, the closed label (through `closedLabel`), the tooltip source text and filter matching. Implementations must be deterministic and must not return `null`, because `itemMatchesFilter` calls `.toLowerCase` on the result and `renderHoveredItemTooltip` measures it with `getStringWidth`.

---

## 26. `emptyListText()`

```java
protected abstract String emptyListText()
```

Supplies the message drawn in the single reserved row when `filteredItems` is empty, so a search with no matches shows an explanation instead of a blank panel. `getVisibleRowCount()` deliberately returns `1` in that case so the text has a row to occupy.

---

## 27. `noSelectionText()`

```java
protected abstract String noSelectionText()
```

Returns the closed-state text used by `closedLabel` when `selectedItem` is `null`. Subclasses usually return a short dash or an untranslated "none" token.

---

## 28. `closedLabel()`

```java
protected String closedLabel(@Nullable T selectedItem)
```

Default closed label: `noSelectionText()` when the selection is `null`, `itemLabel(selectedItem)` otherwise. Subclasses override it to replace the text wholesale — `WidgetLvcBranchDropdown` returns the detached commit id when HEAD is detached — and typically call `super` for the normal case. The result is ellipsized to the available width by `renderClosedValue`.

---

## 29. `renderClosedIcon()`

```java
protected abstract void renderClosedIcon(GuiContext ctx, int x, int y)
```

Draws the icon at the left of the closed control. The caller has already computed `x = this.x + ICON_PADDING` and `y = this.y + (this.height - this.iconSize()) / 2`, so implementations only need to render at the given position. It is not called while open, where the search glyph occupies the same slot.

---

## 30. `renderRowIcon()`

```java
protected abstract void renderRowIcon(GuiContext ctx, T item, int x, int y)
```

Draws the icon for one list row, before the row text. Coordinates are the row's icon origin (`rowX + ICON_PADDING`, vertically centred within `ROW_HEIGHT`), and the method is called once per visible row from `renderRows`, so implementations should avoid heavy work.

---

## 31. `closedTooltipLines()`

```java
protected List<String> closedTooltipLines()
```

Returns the lines shown by `postRenderHovered` when hovering the closed control; the default is `List.of()`, which suppresses the tooltip entirely. Subclasses return already-translated lines, as `WidgetLvcBranchDropdown` does with `StringUtils.translate`.

---

## 32. `iconSize()`

```java
protected int iconSize()
```

Returns the square icon edge in pixels, default `14`. It participates in `getClosedTextX`, `getSearchTextX`, both `getRowTextX` overloads and the vertical centring of the closed icon and row icons. Since the constructor calls it while creating the search field, an override that reads subclass state would see uninitialised values.

---

## 33. `renderClosedValue()`

```java
private void renderClosedValue(GuiContext ctx)
```

Draws the closed control: an outlined box over the full `width`×`height` with fill `0xFF101010` and border `0xFFC0C0C0`. When open, it renders `Icons.FILE_ICON_SEARCH` at `x + ICON_PADDING + 1` (vertically centred), extracts the search field's render state via `searchField.extractRenderState(ctx.getGuiGraphics(), 0, 0, 0f)` and draws `Icons.ARROW_UP` at `getArrowX()`. When closed, it ellipsizes `closedLabel(selectedItem)` to `max(8, getArrowX() - textX - ICON_TEXT_GAP)`, renders the icon from `renderClosedIcon`, draws the text at `0xFFE0E0E0` on the line `y + (height - fontHeight + 1) / 2` and draws `Icons.ARROW_DOWN`. Both branches reuse the same arrow X so the glyph does not shift when toggling.

---

## 34. `renderOpenPanel()`

```java
private void renderOpenPanel(GuiContext ctx, int mouseX, int mouseY)
```

Draws the popup box at `panelY = y + height` with height `getOpenHeight()`, fill `0xF0101010` and border `0xFFE0E0E0`, then runs `renderRows`, `renderScrollbar` and `renderHoveredItemTooltip` in that order. The scrollbar therefore paints over any row that runs beneath it, and the tooltip paints last, on top of both.

---

## 35. `renderRows()`

```java
private void renderRows(GuiContext ctx, int mouseX, int mouseY)
```

Starts at `getListY()`. If `filteredItems` is empty it draws `emptyListText()` at `getRowTextX()` and `getListY() + 5` in `0xFFAAAAAA` and returns. Otherwise it iterates from `scrollOffset` to `min(filteredItems.size(), scrollOffset + getVisibleRowCount())`, advancing a local `y` by `ROW_HEIGHT` per row and drawing at `y + 5` for the label. Per row it computes: the background colour — `0xA0303030` for even absolute indices, `0xA0101010` for odd, overridden to `0xA0707070` when the row is selected (`item.equals(this.selectedItem)`) or hovered (`isMouseOverRow(mouseX, mouseY, y)`) — the rectangle `x + 1` wide `max(1, width - 2)`, the icon from `renderRowIcon` and the ellipsized label in `0xFFFFFFFF`. `iconSize()` is consulted for both the icon and the text offset, so a subclass changing it must keep `renderRowIcon` consistent.

---

## 36. `renderScrollbar()`

```java
private void renderScrollbar(GuiContext ctx)
```

Returns without drawing when `getMaxScroll() <= 0`, i.e. when every filtered item fits. Otherwise it computes the track from `getScrollbarTrackX/Y/Height`, the thumb height from `getScrollbarThumbHeight(trackHeight)` and the thumb offset as `(trackHeight - thumbHeight) * scrollOffset / maxScroll`, then draws a `0xA0202020` track and a `0xFFE0E0E0` thumb, both `SCROLLBAR_WIDTH` wide.

---

## 37. `renderHoveredItemTooltip()`

```java
private void renderHoveredItemTooltip(GuiContext ctx, int mouseX, int mouseY)
```

Resolves the row under the cursor with `getItemIndexAt(mouseY)`, recomputes its top edge as `getListY() + (itemIndex - scrollOffset) * ROW_HEIGHT` and re-checks `isMouseOverRow` so the tooltip is skipped when the cursor is on the scrollbar. It then measures `itemLabel(item)` against the row's text width and, only when the label overflows, draws the label as a wrapped hover text with `LvcGuiText.wrapTextToWidth`. The wrap width is `max(80, min(TOOLTIP_MAX_WIDTH, GuiUtils.getScaledWindowWidth() - TOOLTIP_SCREEN_PADDING))`, which keeps the tooltip on narrow windows while never exceeding `220` pixels.

---

## 38. `setOpen()`

```java
private void setOpen(boolean open)
```

The single place that changes `open`. Opening clears the search text with `setValueWrapper("")` and focuses the field; closing unfocuses and clears it and resets `draggingScrollbar`. Both directions end with `updateFilteredItems()`, which repopulates `filteredItems` from the now-empty filter and clamps `scrollOffset` — so a reopen keeps the previous scroll position when the list is unchanged. Because focus is granted here, `onKeyTypedImpl` and `onCharTypedImpl` only route text to the field while open.

---

## 39. `updateFilteredItems()`

```java
private void updateFilteredItems()
```

Reads `searchField.getValueWrapper()`, applies `trim()` and `toLowerCase(Locale.ROOT)`, clears `filteredItems`, re-adds every entry of `items` for which `itemMatchesFilter(item, filter)` holds, then calls `clampScrollOffset()`. It is invoked from `setItems`, `setOpen` and both text handlers, and it is the only method that writes `filteredItems`, which keeps the filtering invariant in one place.

---

## 40. `getItemIndexAt()`

```java
private int getItemIndexAt(int mouseY)
```

Converts a cursor Y to an index into `filteredItems`: `relativeY = mouseY - getListY()`, `-1` when negative, `row = relativeY / ROW_HEIGHT`, `-1` when `row` is outside `[0, getVisibleRowCount())`, otherwise `scrollOffset + row` provided it is inside the filtered list. The X coordinate is never inspected and the bottom of the last row is not double-checked beyond the row count, so callers that need strict containment rely on `isMouseOver`.

---

## 41. `isMouseOverScrollbar()`

```java
private boolean isMouseOverScrollbar(int mouseX, int mouseY)
```

Combines `getMaxScroll() > 0` with a rectangle test against the track: `[getScrollbarTrackX(), + SCROLLBAR_WIDTH)` horizontally and `[getScrollbarTrackY(), + getScrollbarTrackHeight())` vertically. The scrollbar dimension check matters because the track is only meaningful when scrolling is possible.

---

## 42. `isMouseOverRow()`

```java
private boolean isMouseOverRow(int mouseX, int mouseY, int rowY)
```

Row band test used for hover shading and tooltip gating. The horizontal limit is `getScrollbarTrackX()` when a scrollbar is drawn and `x + width - 1` otherwise, so a row never reports a hover over the track; the vertical test is `[rowY, rowY + ROW_HEIGHT)`.

---

## 43. `scrollToMouseY()`

```java
private void scrollToMouseY(int mouseY)
```

Implements click-and-drag scrolling by inverting the thumb position. It first computes `maxScroll`, the track geometry, the thumb height and `travel = trackHeight - thumbHeight`, returning early when `maxScroll <= 0` or `travel <= 0`. It then clamps `mouseY - trackY - thumbHeight / 2` into `[0, travel]` with `Math.clamp`, scales it by `maxScroll / (float) travel`, rounds, and calls `clampScrollOffset()` so floating-point rounding cannot push the offset out of range.

---

## 44. `getScrollbarTrackX()`

```java
private int getScrollbarTrackX()
```

Returns `x + width - SCROLLBAR_WIDTH - 1`, the left edge of the track one pixel inside the panel's right border. The same value bounds row hover tests and caps the row text right edge.

---

## 45. `getScrollbarTrackY()`

```java
private int getScrollbarTrackY()
```

Returns `getListY()`, so the track starts exactly at the first row and the proportionally computed thumb maps linearly onto row indices.

---

## 46. `getScrollbarTrackHeight()`

```java
private int getScrollbarTrackHeight()
```

Returns `getVisibleRowCount() * ROW_HEIGHT`, the drawn height of the visible rows. Because it is derived rather than stored, it follows filter changes and screen-height changes automatically.

---

## 47. `getScrollbarThumbHeight()`

```java
private int getScrollbarThumbHeight(int trackHeight)
```

Computes `Math.max(12, trackHeight * visibleRows / Math.max(visibleRows, filteredItems.size()))`. The inner `max` prevents a division by zero when the filtered list is empty, and the outer floor of `12` keeps the thumb large enough to grab even on very long lists.

---

## 48. `isMouseOverButton()`

```java
private boolean isMouseOverButton(int mouseX, int mouseY)
```

Tests the closed control only: `[x, x + width)` by `[y, y + height)`. `onMouseClickedImpl` uses it to toggle the panel, and `postRenderHovered` uses it to gate the closed-state tooltip, so the tooltip never appears while the cursor is in the popup area.

---

## 49. `isMouseOverSearch()`

```java
private boolean isMouseOverSearch(int mouseX, int mouseY)
```

Tests the search text area: `[getSearchTextX(), getSearchTextX() + getSearchTextWidth())` horizontally by the closed control's vertical band. It is consulted only while open, to route a click into the text field instead of toggling the panel closed.

---

## 50. `getSearchTextX()`

```java
private int getSearchTextX()
```

Returns `getClosedTextX()`, deliberately sharing the closed label's X so that the typed query appears exactly where the selected value was. This keeps the text from shifting horizontally when the panel opens.

---

## 51. `getSearchTextY()`

```java
private int getSearchTextY()
```

Returns `y + (height - 14) / 2 + 1`, centring the fixed 14-pixel-tall field in the closed control with a one-pixel downward bias to compensate for the font baseline.

---

## 52. `getSearchTextWidth()`

```java
private int getSearchTextWidth()
```

Returns `Math.max(20, getArrowX() - getSearchTextX() - ICON_TEXT_GAP)`, the room between the icon and the arrow minus the standard gap. The floor of `20` keeps the field usable in very narrow controls.

---

## 53. `getListY()`

```java
private int getListY()
```

Returns `y + height + 1`: the popup starts one pixel below the closed control so the two outlined boxes keep separate borders. Every row calculation and the scrollbar track are derived from it.

---

## 54. `getOpenHeight()`

```java
private int getOpenHeight()
```

Returns `getVisibleRowCount() * ROW_HEIGHT + 2` — the rows plus a one-pixel border top and bottom. `isMouseOver` and `renderOpenPanel` both use it, so the clickable area and the drawn panel can never disagree.

---

## 55. `getVisibleRowCount()`

```java
private int getVisibleRowCount()
```

Returns `1` when `filteredItems` is empty — reserving a row for `emptyListText()` — and otherwise `min(getVisibleRowLimit(), filteredItems.size())`. The value is recomputed on every call rather than cached, so a resize or a filter change is reflected immediately in the panel height, the hit testing and the scrollbar geometry.

---

## 56. `getMaxScroll()`

```java
private int getMaxScroll()
```

Returns `Math.max(0, filteredItems.size() - getVisibleRowLimit())`, the largest legal `scrollOffset`. A value of `0` is the signal used by `renderScrollbar`, `isMouseOverScrollbar`, `isMouseOverRow` and `scrollToMouseY` to treat scrolling as unnecessary.

---

## 57. `getVisibleRowLimit()`

```java
private int getVisibleRowLimit()
```

Computes the effective row cap from two constraints: `availableHeight = Math.max(ROW_HEIGHT, GuiUtils.getScaledWindowHeight() - getListY() - 2)` and `Math.max(1, Math.min(maxVisibleRows, availableHeight / ROW_HEIGHT))`. The result adapts to the current GUI scale, so the same dropdown can show fewer rows when the window shrinks while open.

---

## 58. `clampScrollOffset()`

```java
private void clampScrollOffset()
```

Assigns `Math.max(0, Math.min(scrollOffset, getMaxScroll()))`. Called after filtering, after wheel scrolling and after every scrollbar drag, it is the guard that keeps `filteredItems.get(scrollOffset + row)` from ever going out of bounds in rendering.

---

## 59. `getClosedTextX()`

```java
private int getClosedTextX()
```

Returns `x + ICON_PADDING + iconSize() + ICON_TEXT_GAP`, the X just past the closed icon. It is the base for both the closed label and the search text position.

---

## 60. `getRowTextX()` (No-args)

```java
private int getRowTextX()
```

Convenience overload returning `getRowTextX(this.x + 1)`, i.e. the row text origin for a standard inset row. Used only for the `emptyListText()` message, which has no per-row origin to pass.

---

## 61. `getRowTextX()` (int)

```java
private int getRowTextX(int rowX)
```

Returns `rowX + ICON_PADDING + iconSize() + ICON_TEXT_GAP`, the text origin inside a row that starts at `rowX`. `renderRows` calls it for drawing and `renderHoveredItemTooltip` calls it to compute the width threshold above which a tooltip is needed.

---

## 62. `getRowTextRightX()`

```java
private int getRowTextRightX(int rowX, int rowWidth)
```

Returns `rowX + rowWidth - ICON_PADDING`, lowered to `getScrollbarTrackX() - 2` when `getMaxScroll() > 0`, so labels stop short of the track with a two-pixel gap. Both `renderRows` and `renderHoveredItemTooltip` derive their text width from it, which keeps ellipsizing and tooltip triggering consistent.

---

## 63. `getArrowX()`

```java
private int getArrowX()
```

Returns `x + width - ARROW_PADDING - Icons.ARROW_DOWN.getWidth()`, the shared X for the up and down arrows. It also bounds the closed label and the search field widths, and the layout assumes `ARROW_UP` and `ARROW_DOWN` have the same width.
