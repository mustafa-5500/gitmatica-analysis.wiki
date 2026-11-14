# WidgetLvcChangeViewerEntry

> **Software Detailed Documentation:** [WidgetLvcChangeViewerEntry_SDD.md](./WidgetLvcChangeViewerEntry_SDD.md)  
> **Source File:** [WidgetLvcChangeViewerEntry.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcChangeViewerEntry.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcChangeViewerEntry (Constructor)](#widgetlvcchangeviewerentry-constructor)
- [setMaxNameLengths](#setmaxnamelengths)
- [getCurrentSortColumn](#getcurrentsortcolumn)
- [getSortInReverse](#getsortinreverse)
- [getColumnPosX](#getcolumnposx)
- [onMouseClickedImpl](#onmouseclickedimpl)
- [canSelectAt](#canselectat)
- [render](#render)
- [postRenderHovered](#postrenderhovered)
- [hoveredInventoryPreview](#hoveredinventorypreview)
- [createButton](#createbutton)
- [isExpanded](#isexpanded)
- [renderExpandableRow](#renderexpandablerow)
- [isOverExpansionArrow](#isoverexpansionarrow)
- [renderDataRow](#renderdatarow)
- [renderStateIcon](#renderstateicon)
- [canShowInventoryPreview](#canshowinventorypreview)
- [HideButtonListener (record)](#hidebuttonlistener-record)
- [actionPerformedWithButton](#actionperformedwithbutton)
- [See Also](#see-also)


## Usage

`WidgetLvcChangeViewerEntry` is one row of the LVC Change Viewer list: it owns no diff data, only the `LvcChangeEntry` handed to it by `WidgetListLvcChangeViewerEntries.createListEntryWidget`, and turns that record into a header, group, kind, data or empty row. Expansion and hide requests are forwarded to the `LvcChangeViewerView`, and the header row rewrites the Litematica `SchematicVerifier` sort criteria, so the widget only works when the view supplies a live verifier. Before any row is rendered, the screen must call the static `setMaxNameLengths` with the complete mismatch list, because the three column widths are static state shared by every row.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcChangeViewerEntry.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcChangeViewerEntry.java
skinparam packageStyle rectangle

rectangle "WidgetLvcChangeViewerEntry.java" <<FileLevel>> as file_WidgetLvcChangeViewerEntry {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcChangeViewerEntry {
    component "WidgetLvcChangeViewerEntry.java::<b>WidgetLvcChangeViewerEntry()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcChangeViewerEntry.java::<b>actionPerformedWithButton()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcChangeViewerEntry.java::<b>canSelectAt()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcChangeViewerEntry.java::<b>canShowInventoryPreview()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcChangeViewerEntry.java::<b>createButton()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcChangeViewerEntry.java::<b>getColumnPosX()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcChangeViewerEntry.java::<b>getCurrentSortColumn()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcChangeViewerEntry.java::<b>getSortInReverse()</b>" <<FunctionLevel>> as m_8
    component "WidgetLvcChangeViewerEntry.java::<b>hoveredInventoryPreview()</b>" <<FunctionLevel>> as m_9
    component "WidgetLvcChangeViewerEntry.java::<b>isExpanded()</b>" <<FunctionLevel>> as m_10
    component "WidgetLvcChangeViewerEntry.java::<b>isOverExpansionArrow()</b>" <<FunctionLevel>> as m_11
    component "WidgetLvcChangeViewerEntry.java::<b>onMouseClickedImpl()</b>" <<FunctionLevel>> as m_12
    component "WidgetLvcChangeViewerEntry.java::<b>postRenderHovered()</b>" <<FunctionLevel>> as m_13
    component "WidgetLvcChangeViewerEntry.java::<b>render()</b>" <<FunctionLevel>> as m_14
    component "WidgetLvcChangeViewerEntry.java::<b>renderDataRow()</b>" <<FunctionLevel>> as m_15
    component "WidgetLvcChangeViewerEntry.java::<b>renderExpandableRow()</b>" <<FunctionLevel>> as m_16
    component "WidgetLvcChangeViewerEntry.java::<b>renderStateIcon()</b>" <<FunctionLevel>> as m_17
    component "WidgetLvcChangeViewerEntry.java::<b>setMaxNameLengths()</b>" <<FunctionLevel>> as m_18
  }
}

cloud "WidgetLvcBlockStateDiffTooltip()" as ext_4
cloud "addButton()" as ext_7
cloud "count()" as ext_18
cloud "getDisplayName()" as ext_20
cloud "getHeight()" as ext_14
cloud "getWidth()" as ext_13
cloud "hideMismatch()" as ext_5
cloud "inventoryPreview()" as ext_6
cloud "isGroupExpanded()" as ext_9
cloud "isKindExpanded()" as ext_11
cloud "isMouseOver()" as ext_8
cloud "kind()" as ext_10
cloud "kindTextColor()" as ext_16
cloud "label()" as ext_17
cloud "mismatch()" as ext_3
cloud "renderAt()" as ext_19
cloud "setPosition()" as ext_15
cloud "toggleExpanded()" as ext_12
cloud "type()" as ext_2
cloud "verifier()" as ext_1

m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
m_1 --> ext_4
m_1 <--> m_5
m_2 --> ext_3
m_2 --> ext_5
m_3 --> ext_2
m_3 <--> m_11
m_3 <--> m_3
m_4 --> ext_6
m_5 --> ext_7
m_6 --> ext_2
m_8 <--> m_8
m_9 --> ext_8
m_9 --> ext_6
m_10 --> ext_2
m_10 --> ext_9
m_10 --> ext_10
m_10 --> ext_11
m_11 --> ext_2
m_12 <--> m_11
m_12 --> ext_12
m_12 <--> m_12
m_12 --> ext_2
m_13 <--> m_4
m_13 --> ext_13
m_13 --> ext_14
m_13 --> ext_15
m_13 --> m_14
m_14 --> ext_8
m_14 <--> m_6
m_14 --> ext_2
m_14 --> m_16
m_14 --> ext_10
m_14 --> ext_16
m_14 --> ext_17
m_14 --> m_15
m_14 --> m_14
m_15 --> ext_3
m_15 --> ext_18
m_15 --> m_17
m_16 <--> m_10
m_16 --> ext_14
m_16 --> ext_19
m_16 --> ext_17
m_16 --> ext_18
m_18 --> ext_20
@enduml
```

PlantUML sources: [light theme](WidgetLvcChangeViewerEntry_decomposition_light.puml) · [dark theme](WidgetLvcChangeViewerEntry_decomposition_dark.puml)

---

## Fields

- `DATA_INDENT` (`int`)  -  44 px from the row's left edge to the first data column; group and kind rows also use it as their label base.
- `GROUP_INDENT` (`int`)  -  4 px indent of a group row's disclosure icon.
- `KIND_INDENT` (`int`)  -  20 px indent of a kind row's disclosure icon, one level below the group icon.
- `DISCLOSURE_ICON_WIDTH` (`int`)  -  Wider of `Icons.ARROW_DOWN` and `GitmaticaIcons.ARROW_RIGHT`, so click box, label offset and centering stay stable when the icon changes.
- `DISCLOSURE_CLICK_PADDING` (`int`)  -  4 px of extra clickable margin on each side of the disclosure icon.
- `DISCLOSURE_TEXT_GAP` (`int`)  -  4 px gap between the disclosure icon and the row label.
- `HEADER_OUTLINE_INSET` (`int`)  -  3 px left inset for the header row's first column, aligning the sortable title with the row outline.
- `STATE_COLUMN_PADDING` (`int`)  -  40 px gap between a name column and the next column.
- `HEADER_BEFORE` (`String`)  -  Translation key `"gitmatica.gui.label.lvc_change_viewer.before"` used as the expected-state column title.
- `HEADER_AFTER` (`String`)  -  Translation key `"gitmatica.gui.label.lvc_change_viewer.after"` used as the found-state column title.
- `HEADER_COUNT` (`String`)  -  Litematica's own translation key `"litematica.gui.label.schematic_verifier.count"` used as the count column title.
- `maxNameLengthBefore` (`int`, static)  -  Pixel width of the widest expected-state display name seen by `setMaxNameLengths`; starts at `0`.
- `maxNameLengthAfter` (`int`, static)  -  Pixel width of the widest found-state display name seen by `setMaxNameLengths`; starts at `0`.
- `maxCountLength` (`int`, static)  -  Pixel width reserved for the count column; starts at `0` and is widened to at least seven digits by `setMaxNameLengths`.
- `listWidget` (`WidgetListLvcChangeViewerEntries`)  -  Owning list, refreshed after a header click changes the sort criteria; never reassigned.
- `view` (`LvcChangeViewerView`)  -  Source of expansion state and target of `toggleExpanded`/`hideMismatch`; never reassigned.
- `verifier` (`SchematicVerifier`)  -  Verifier read once from `view.verifier()` in the constructor; supplies `getSortCriteria()` and `getSortInReverse()`.
- `entry` (`LvcChangeEntry`)  -  Immutable row model whose `type()`, `label()`, `kind()`, `count()` and `mismatch()` drive rendering and input handling.
- `isOdd` (`boolean`)  -  Zebra-stripe flag; `true` selects the darker row background.
- `mismatchTooltip` (`@Nullable WidgetLvcBlockStateDiffTooltip`)  -  Diff tooltip built for a `DATA` row with a non-null mismatch, `null` for every other row.
- `buttonHide` (`@Nullable ButtonGeneric`)  -  Per-row hide button created next to `mismatchTooltip`; `null` when the row has no mismatch or is not a `DATA` row.

---

## WidgetLvcChangeViewerEntry (Constructor)

### Signature
```java
public WidgetLvcChangeViewerEntry(int x, int y, int width, int height, boolean isOdd,
                                  WidgetListLvcChangeViewerEntries listWidget,
                                  LvcChangeViewerView view, LvcChangeEntry entry, int listIndex)
```

### Description
Forwards the geometry and `listIndex` to `WidgetListEntrySortable`, sets the inherited `columnCount` to `3`, and stores the row model, the owning list, the view and `view.verifier()`. For a `DATA` row whose `mismatch()` is non-null it eagerly constructs the block-state diff tooltip and registers a hide button at the row's right edge; all other row types keep both fields `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Screen-space x of the row's left edge. |
| `y` | `int` | Screen-space y of the row's top edge. |
| `width` | `int` | Row width in pixels. |
| `height` | `int` | Row height in pixels; used for icon centering and the disclosure hit box. |
| `isOdd` | `boolean` | Zebra-stripe flag copied into the field. |
| `listWidget` | `WidgetListLvcChangeViewerEntries` | Owning list; must be the list that created this row. |
| `view` | `LvcChangeViewerView` | View providing expansion state and the verifier; must return a non-null verifier. |
| `entry` | `LvcChangeEntry` | Row model; determines which rendering branch and controls the row exposes. |
| `listIndex` | `int` | Index of this row inside the list contents. |

### Returns
`WidgetLvcChangeViewerEntry` instance.

---

## setMaxNameLengths

### Signature
```java
public static void setMaxNameLengths(List<BlockMismatch> mismatches)
```

### Description
Recomputes the three static column widths shared by every row. It seeds the before/after widths with the bold translated `HEADER_BEFORE`/`HEADER_AFTER` titles, seeds the count width with seven digits (`7 *` the width of `"8"`), then walks the mismatches and widens the before width with `WidgetSchematicVerificationResult.BlockMismatchInfo.getDisplayName` of `stateExpected()` (using `ItemUtils.getItemForState`) and the after width with the display name of `stateFound()`. Finally it folds in the bold translated `HEADER_COUNT` title. Because the fields are static, one call configures all change-viewer rows and the values must be recomputed whenever the mismatch set changes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatches` | `List<BlockMismatch>` | Every mismatch currently listed in the viewer; must be non-null, iterated in order. |

### Returns
`void`

---

## getCurrentSortColumn

### Signature
```java
protected int getCurrentSortColumn()
```

### Description
Returns `verifier.getSortCriteria().ordinal()` so the sortable header marks the column matching Litematica's current sort criteria. The mapping relies on `SortCriteria`'s declaration order lining up with the three sortable columns (expected name, found name, count).

### Parameters
None.

### Returns
`int`  -  ordinal of the active sort criterion.

---

## getSortInReverse

### Signature
```java
protected boolean getSortInReverse()
```

### Description
Returns `verifier.getSortInReverse()`, so the header arrow direction follows the verifier's own sort state rather than a list-local flag.

### Parameters
None.

### Returns
`true` when the verifier sorts in descending order.

---

## getColumnPosX

### Signature
```java
protected int getColumnPosX(int column)
```

### Description
Computes column anchor points from the row's `x`: `x1 = x + DATA_INDENT`, `x2 = x1 + maxNameLengthBefore + STATE_COLUMN_PADDING`, `x3 = x2 + maxNameLengthAfter + STATE_COLUMN_PADDING`. Columns `0`, `1` and `2` return `x1`, `x2` and `x3`; column `3` returns `x3 + maxCountLength + 20`; any other value falls back to `x1`. A `HEADER` row overrides column `0` with `x + HEADER_OUTLINE_INSET` so the title starts at the outline.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `column` | `int` | Column index; `0`-`2` are the rendered columns, `3` the optional trailing count slot. |

### Returns
`int`  -  screen-space x for the requested column.

---

## onMouseClickedImpl

### Signature
```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

### Description
A left click that lands on a group or kind disclosure arrow calls `view.toggleExpanded(entry)` and returns `true`; the view rebuilds the list itself. Otherwise the sortable base gets the click first, and if it consumes it the method returns `true`. For a `HEADER` row only, an unconsumed left click in column `0`, `1` or `2` sets the verifier sort criteria to `NAME_EXPECTED`, `NAME_FOUND` or `COUNT` respectively and calls `listWidget.refreshEntries()`; clicks in other columns return `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Mouse event; `input() == 0` is the left button. |
| `doubleClick` | `boolean` | Passed through to the base implementation. |

### Returns
`true` when the click was handled (expansion, base handling or a header sort), `false` otherwise.

---

## canSelectAt

### Signature
```java
public boolean canSelectAt(MouseButtonEvent click)
```

### Description
Rejects selection for non-left clicks, `HEADER` and `EMPTY` rows, clicks on the disclosure arrow, clicks at or right of the hide button, and anything the sortable base rejects. Only a left click on the selectable part of a `GROUP`, `KIND` or `DATA` row returns `true`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Mouse event whose `input()` and coordinates are inspected. |

### Returns
`true` when the click may change the selection.

---

## render

### Signature
```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Paints the row background and then the type-specific content. The background is `0xA0101010` when `isOdd`, `0xA0303030` otherwise, overridden by `0xA0707070` when selected and `0xA0505050` when merely hovered; selected rows also get a `0xFFE0E0E0` outline. `HEADER` draws the three bold column titles and delegates the sort arrows to `renderColumnHeader`; `GROUP` and `KIND` call `renderExpandableRow` with the group/kind indent and, for kinds, the semantic color from `LvcChangeEntry.kindTextColor`; `EMPTY` prints its label in gray; `DATA` calls `renderDataRow`. Finally `super.render` draws the registered buttons.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Mouse x for hover detection. |
| `mouseY` | `int` | Mouse y for hover detection. |
| `selected` | `boolean` | Whether the row is currently selected. |

### Returns
`void`

---

## postRenderHovered

### Signature
```java
public void postRenderHovered(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Draws the block-state diff tooltip for a data row. It returns early when the row offers an inventory preview and the mouse is left of the hide button, because the list renders that preview instead. Otherwise, when the tooltip and hide button exist and the mouse has not reached the button, it positions the tooltip at `mouseX + 10`/`mouseY`, flips it to the left of the cursor if it would overflow `GuiUtils.getCurrentScreenWidth()`, flips it above the cursor if it would overflow the screen height, and renders it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Current mouse x. |
| `mouseY` | `int` | Current mouse y. |
| `selected` | `boolean` | Passed to the tooltip's own render call as `false`. |

### Returns
`void`

---

## hoveredInventoryPreview

### Signature
```java
@Nullable
VerifierInventoryPreview hoveredInventoryPreview(int mouseX, int mouseY)
```

### Description
Package-private hook called by `WidgetListLvcChangeViewerEntries` while scanning rows for a hovered inventory preview. It returns `null` when the mouse is outside the row or over the hide button; otherwise it returns `entry.inventoryPreview()`, which is non-null only for a `DATA` row of kind `INVENTORIES_CHANGED` whose mismatch carries a preview.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Current mouse x. |
| `mouseY` | `int` | Current mouse y. |

### Returns
`VerifierInventoryPreview` for the row, or `null` when there is none or the mouse is over the hide button.

---

## createButton

### Signature
```java
private ButtonGeneric createButton(int x, int y)
```

### Description
Builds the per-row hide button: a `ButtonGeneric` at the given position with automatic width (`-1`) and the translated `"gitmatica.gui.button.lvc_change_viewer.hide"` label, registered through `addButton` with a `HideButtonListener` bound to `entry` and `view`. It is called only from the constructor, and only for `DATA` rows that have a mismatch.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Screen-space x of the button, normally the row's right edge. |
| `y` | `int` | Screen-space y of the button, normally `row y + 1`. |

### Returns
`ButtonGeneric`  -  the registered hide button.

---

## isExpanded

### Signature
```java
private boolean isExpanded()
```

### Description
Reports whether the row's disclosure triangle should point down. A `GROUP` row asks `view.isGroupExpanded(entry.groupAnchor())`; a `KIND` row with non-null anchor and kind asks `view.isKindExpanded(entry.groupAnchor(), entry.kind())`; every other row returns `false`.

### Parameters
None.

### Returns
`true` when the group or kind is expanded.

---

## renderExpandableRow

### Signature
```java
private void renderExpandableRow(GuiContext ctx, int indent, int color, boolean showCount, int countX)
```

### Description
Renders a group or kind row: picks `Icons.ARROW_DOWN` when `isExpanded()` and `GitmaticaIcons.ARROW_RIGHT` otherwise, centers it vertically in the row at `x + indent`, then prints `entry.label()` (via `Objects.toString`, so a null label becomes `""`) at `indent + DISCLOSURE_ICON_WIDTH + DISCLOSURE_TEXT_GAP` with the given color. When `showCount` is set it also prints `entry.count()` at `countX` in white.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `indent` | `int` | Pixel indent of the disclosure icon (`GROUP_INDENT` or `KIND_INDENT`). |
| `color` | `int` | ARGB text color. |
| `showCount` | `boolean` | Whether to print the aggregated count; `true` for kind rows. |
| `countX` | `int` | Screen-space x of the count column. |

### Returns
`void`

---

## isOverExpansionArrow

### Signature
```java
private boolean isOverExpansionArrow(MouseButtonEvent click)
```

### Description
Hit-tests the disclosure icon of `GROUP` and `KIND` rows. The indent is `GROUP_INDENT` for groups and `KIND_INDENT` for kinds; any other row returns `false`. The click matches when its x lies within `iconX - DISCLOSURE_CLICK_PADDING` (inclusive) to `iconX + DISCLOSURE_ICON_WIDTH + DISCLOSURE_CLICK_PADDING` (exclusive) and its y lies inside the row.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Mouse event whose coordinates are tested. |

### Returns
`true` when the click is on the row's disclosure icon.

---

## renderDataRow

### Signature
```java
private void renderDataRow(GuiContext ctx, int x1, int x2, int x3)
```

### Description
Draws a data row from the tooltip's precomputed content. It returns immediately when the tooltip or the entry's mismatch is `null`. Otherwise it prints `nameBefore` at `x1 + 20`, `nameAfter` at `x2 + 20` and the mismatch count at `x3`, all on the first text line, then paints two 16x16 `0x20FFFFFF` state backgrounds at `y + 3` and renders the before/after icons through `renderStateIcon`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `x1` | `int` | x of the expected-state column. |
| `x2` | `int` | x of the found-state column. |
| `x3` | `int` | x of the count column. |

### Returns
`void`

---

## renderStateIcon

### Signature
```java
private void renderStateIcon(GuiContext ctx, int x, int y, BlockState state, ItemStack stack)
```

### Description
Chooses between a block model and an item icon for one state. The block model is used only when the state's render shape is `RenderShape.MODEL`, the resolved stack is empty or the block is `Blocks.FLOWER_POT`, and Litematica's `stateModelHasQuads` confirms the model has geometry; it is then drawn with `WidgetSchematicVerificationResult.renderModelInGui`. In every other case the stack is drawn with `ctx.renderItem` plus `ctx.renderItemDecorations`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `x` | `int` | Screen-space x of the 16x16 slot. |
| `y` | `int` | Screen-space y of the slot. |
| `state` | `BlockState` | State whose model/icon is drawn. |
| `stack` | `ItemStack` | Item resolved from the state by the tooltip. |

### Returns
`void`

---

## canShowInventoryPreview

### Signature
```java
private boolean canShowInventoryPreview()
```

### Description
Returns whether `entry.inventoryPreview()` is non-null; when it is, `postRenderHovered` skips the block-state diff tooltip so the two hover surfaces never overlap.

### Parameters
None.

### Returns
`true` when the row carries an inventory preview.

---

## HideButtonListener (record)

### Signature
```java
private record HideButtonListener(LvcChangeEntry entry,
                                  LvcChangeViewerView view) implements IButtonActionListener
```

### Description
Private nested record that connects a row's hide button to the view. Its components are the row model and the owning view; the implicit canonical constructor stores both without validation or defensive copies. The record is created only by `createButton` for `DATA` rows with a mismatch, and it is not exposed outside the outer class.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `LvcChangeEntry` | Row whose `mismatch()` is hidden when the button fires. |
| `view` | `LvcChangeViewerView` | Callback target; `hideMismatch` removes the mismatch and rebuilds the viewer. |

### Returns
`HideButtonListener` instance.

---

## actionPerformedWithButton

### Signature
```java
public void actionPerformedWithButton(ButtonBase button, int mouseButton)
```

### Description
maliLib callback invoked when the row's hide button is pressed. It hides `entry.mismatch()` through `view.hideMismatch` when that mismatch is non-null; the button and mouse-button arguments are ignored, so any activation path hides the same mismatch.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `button` | `ButtonBase` | Button that fired; unused. |
| `mouseButton` | `int` | Mouse button index; unused. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [WidgetLvcChangeViewerEntry_SDD.md](./WidgetLvcChangeViewerEntry_SDD.md)
