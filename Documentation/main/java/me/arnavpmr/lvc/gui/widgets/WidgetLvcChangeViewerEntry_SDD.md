# WidgetLvcChangeViewerEntry — Software Detailed Design

> **API Documentation:** [WidgetLvcChangeViewerEntry.md](./WidgetLvcChangeViewerEntry.md)  
> **Source File:** [WidgetLvcChangeViewerEntry.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcChangeViewerEntry.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `setMaxNameLengths()`](#6-setmaxnamelengths)
- [7. `getCurrentSortColumn()`](#7-getcurrentsortcolumn)
- [8. `getSortInReverse()`](#8-getsortinreverse)
- [9. `getColumnPosX()`](#9-getcolumnposx)
- [10. `onMouseClickedImpl()`](#10-onmouseclickedimpl)
- [11. `canSelectAt()`](#11-canselectat)
- [12. `render()`](#12-render)
- [13. `postRenderHovered()`](#13-postrenderhovered)
- [14. `hoveredInventoryPreview()`](#14-hoveredinventorypreview)
- [15. `createButton()`](#15-createbutton)
- [16. `isExpanded()`](#16-isexpanded)
- [17. `renderExpandableRow()`](#17-renderexpandablerow)
- [18. `isOverExpansionArrow()`](#18-isoverexpansionarrow)
- [19. `renderDataRow()`](#19-renderdatarow)
- [20. `renderStateIcon()`](#20-renderstateicon)
- [21. `canShowInventoryPreview()`](#21-canshowinventorypreview)
- [22. `HideButtonListener` (record)](#22-hidebuttonlistener-record)
- [23. `actionPerformedWithButton()`](#23-actionperformedwithbutton)


## Usage

`WidgetLvcChangeViewerEntry` is constructed by `WidgetListLvcChangeViewerEntries.createListEntryWidget` for every visible row of the LVC Change Viewer and lives until that list rebuilds its entry widgets after a filter, expansion or scroll change. All construction, layout, rendering and input happen on the Minecraft client thread during the screen's render/input pass; the widget performs no I/O and no background work. Its only cross-frame state is the static column-width block (`maxNameLengthBefore`, `maxNameLengthAfter`, `maxCountLength`), which `GuiLvcChangeViewer.refreshSpatialGroups` primes through `setMaxNameLengths` before the rows are shown.

---

## 1. Overview

The class is the row renderer and row input handler of the change viewer. It receives an immutable `LvcChangeEntry` and turns its five `Type` values into five visual forms: a sortable header, a group disclosure row, a kind disclosure row (colored by the semantic mismatch color), a data row with before/after block-state icons and a count, and an empty-state label. Expansion requests go to `LvcChangeViewerView`, which owns the group/kind maps and rebuilds the list; header clicks write directly into the Litematica `SchematicVerifier`'s sort criteria, the same state `getCurrentSortColumn` reads back for the sort arrow.

Data-row content is prepared when the tooltip is built in the constructor by `WidgetLvcBlockStateDiffTooltip`, which resolves the expected and found states into item stacks, registry names, display names and column widths (formatted property lists are derived from the two states at draw time). The row therefore never re-derives names during rendering; it only reads the tooltip's `stateBefore`/`stateAfter`, `stackBefore`/`stackAfter` and `nameBefore`/`nameAfter` fields. A second per-row widget, the hide `ButtonGeneric`, forwards to `view.hideMismatch` and is created only when the row's mismatch exists.

Two invariants shape the code. First, column geometry is global rather than per-row: all rows in all change viewers share the static widths, so a row must not be rendered before `setMaxNameLengths` has run for the current mismatch set (otherwise the name columns collapse to the header/zero widths). Second, expansion is delegated: the row never mutates `LvcChangeViewerView` state itself, and the view is responsible for calling `refreshEntries()` after `toggleExpanded`, whereas header sorting calls `listWidget.refreshEntries()` directly because it only changed verifier state.

Nested types:

- `HideButtonListener`  -  private record `(LvcChangeEntry entry, LvcChangeViewerView view)` implementing `IButtonActionListener`; its single `actionPerformedWithButton` override hides the row's mismatch through the view. It carries no additional state.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcChangeViewerEntry.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import java.util.List;
import java.util.Objects;
import javax.annotation.Nullable;
import net.minecraft.client.input.MouseButtonEvent;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.RenderShape;
import net.minecraft.world.level.block.state.BlockState;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Kind;
import fi.dy.masa.litematica.gui.Icons;
import fi.dy.masa.malilib.gui.interfaces.IGuiIcon;
import me.arnavpmr.lvc.gui.GitmaticaIcons;
import fi.dy.masa.litematica.gui.widgets.WidgetSchematicVerificationResult;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.BlockMismatch;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.SortCriteria;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryPreview;
import fi.dy.masa.litematica.util.ItemUtils;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.button.ButtonBase;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.button.IButtonActionListener;
import fi.dy.masa.malilib.gui.widgets.WidgetListEntrySortable;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.GuiUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- Java (`List`, `Objects`)  -  the mismatch list consumed by `setMaxNameLengths` and null-safe label text.
- `javax.annotation.Nullable`  -  documents the optional tooltip/button fields and the package-private preview hook.
- Minecraft client input (`MouseButtonEvent`)  -  click type and coordinates for selection, disclosure and sorting.
- Minecraft block/item types (`ItemStack`, `Blocks`, `RenderShape`, `BlockState`)  -  state-to-item resolution and the block-model-vs-item-icon decision.
- Gitmatica diff (`LvcSpatialDiffGroups.Kind`)  -  kind rows are rendered with this enum's semantic color.
- Litematica GUI (`Icons`, `WidgetSchematicVerificationResult`)  -  disclosure/sort icons, block display names and GUI model rendering.
- Litematica verifier (`SchematicVerifier`, `BlockMismatch`, `SortCriteria`)  -  sort state read/written by the header and the mismatch payload of a data row.
- Litematica item utility (`ItemUtils`)  -  `getItemForState` resolves a block state to the stack drawn in the state slot.
- maliLib GUI (`GuiBase`, `IGuiIcon`, `ButtonBase`, `ButtonGeneric`, `IButtonActionListener`, `WidgetListEntrySortable`)  -  base row class, text format escapes, button plumbing and the sortable-row contract.
- maliLib render/utilities (`GuiContext`, `RenderUtils`, `GuiUtils`, `StringUtils`)  -  rectangle/outline drawing, screen bounds for tooltip flipping, and translated text/width measurement.
- Gitmatica GUI/integration (`GitmaticaIcons`, `VerifierInventoryPreview`)  -  the collapsed-arrow icon and the inventory-preview payload exposed to the list.

---

## 3. Class Declaration

```java
public class WidgetLvcChangeViewerEntry extends WidgetListEntrySortable<LvcChangeEntry>
{
```

`public` and non-final so the change-viewer list can construct rows and the class can be extended like the other maliLib list rows. `WidgetListEntrySortable<LvcChangeEntry>` supplies the row contract (per-entry rendering, `getMouseOverColumn`, `renderColumnHeader`, sortable-column bookkeeping) and lets the class override the sortable hooks it needs — current sort column, reverse flag, column x, click handling and selectability — plus its own rendering and hover hooks.

---

## 4. Instance Fields

```java
private static final int DATA_INDENT;
private static final int GROUP_INDENT;
private static final int KIND_INDENT;
private static final int DISCLOSURE_ICON_WIDTH;
private static final int DISCLOSURE_CLICK_PADDING;
private static final int DISCLOSURE_TEXT_GAP;
private static final int HEADER_OUTLINE_INSET;
private static final int STATE_COLUMN_PADDING;
private static final String HEADER_BEFORE;
private static final String HEADER_AFTER;
private static final String HEADER_COUNT;
private static int maxNameLengthBefore;
private static int maxNameLengthAfter;
private static int maxCountLength;
private final WidgetListLvcChangeViewerEntries listWidget;
private final LvcChangeViewerView view;
private final SchematicVerifier verifier;
private final LvcChangeEntry entry;
private final boolean isOdd;
@Nullable private final WidgetLvcBlockStateDiffTooltip mismatchTooltip;
@Nullable private final ButtonGeneric buttonHide;
```

| Field | Type | Description |
|-------|------|-------------|
| `DATA_INDENT` | `int` | `44`; left offset of the first data column and the base for group and kind labels. |
| `GROUP_INDENT` | `int` | `4`; disclosure-icon indent for group rows. |
| `KIND_INDENT` | `int` | `20`; disclosure-icon indent for kind rows, one level deeper than groups. |
| `DISCLOSURE_ICON_WIDTH` | `int` | `Math.max(Icons.ARROW_DOWN.getWidth(), GitmaticaIcons.ARROW_RIGHT.getWidth())`; keeps icon centering, label offset and hit box identical for both arrow icons. |
| `DISCLOSURE_CLICK_PADDING` | `int` | `4`; horizontal slack added on both sides of the disclosure hit box. |
| `DISCLOSURE_TEXT_GAP` | `int` | `4`; gap between the disclosure icon and the label. |
| `HEADER_OUTLINE_INSET` | `int` | `3`; left inset for the header's first column. |
| `STATE_COLUMN_PADDING` | `int` | `40`; spacing between adjacent state/count columns. |
| `HEADER_BEFORE` | `String` | `"gitmatica.gui.label.lvc_change_viewer.before"`. |
| `HEADER_AFTER` | `String` | `"gitmatica.gui.label.lvc_change_viewer.after"`. |
| `HEADER_COUNT` | `String` | `"litematica.gui.label.schematic_verifier.count"`, reusing Litematica's count title. |
| `maxNameLengthBefore` | `int` | Static cached pixel width of the widest expected-state name; written only by `setMaxNameLengths` and read by every row. |
| `maxNameLengthAfter` | `int` | Static cached pixel width of the widest found-state name. |
| `maxCountLength` | `int` | Static cached pixel width of the count column, seeded with seven digits. |
| `listWidget` | `WidgetListLvcChangeViewerEntries` | Owning list, used only to refresh entries after a header sort. |
| `view` | `LvcChangeViewerView` | Expansion state and mutation callbacks; also the source of the verifier. |
| `verifier` | `SchematicVerifier` | Snapshot of `view.verifier()` taken in the constructor; the row never calls `view.verifier()` again. |
| `entry` | `LvcChangeEntry` | Immutable row model; all rendering and input decisions switch on `entry.type()`. |
| `isOdd` | `boolean` | Zebra striping flag from the list. |
| `mismatchTooltip` | `WidgetLvcBlockStateDiffTooltip` | Non-null only for a `DATA` row with a mismatch; owns the precomputed names, states and stacks. |
| `buttonHide` | `ButtonGeneric` | Non-null under the same condition as `mismatchTooltip`; the only child button of the row. |

---

## 5. Constructor

```java
public WidgetLvcChangeViewerEntry(int x, int y, int width, int height, boolean isOdd,
                                  WidgetListLvcChangeViewerEntries listWidget,
                                  LvcChangeViewerView view, LvcChangeEntry entry, int listIndex)
```

Initialization is a single pass: the superclass receives coordinates, `entry` as the row payload and `listIndex`; `columnCount` is set to `3` so the sortable base knows how many column headers exist; then the owner, view, `view.verifier()` and zebra flag are stored. The only branch is the data-row tooltip: when `entry.type() == LvcChangeEntry.Type.DATA && entry.mismatch() != null`, a `WidgetLvcBlockStateDiffTooltip` is built from `stateExpected()`/`stateFound()` and a hide button is created at `x + width`, `y + 1`; otherwise both fields stay `null`. The constructor performs no I/O, and a null verifier from the view would already be a contract violation because `getCurrentSortColumn` and `getSortInReverse` dereference it on the first render.

---

## 6. `setMaxNameLengths()`

```java
public static void setMaxNameLengths(List<BlockMismatch> mismatches)
```

The method runs in three phases. First it resets all three static widths from the current language: the before/after widths become the widths of `GuiBase.TXT_BOLD + translated(HEADER_BEFORE/AFTER) + GuiBase.TXT_RST`, and the count width becomes `7 *` the width of `"8"`. Second it walks every mismatch, resolves `ItemUtils.getItemForState` for `stateExpected()` and `stateFound()`, asks `WidgetSchematicVerificationResult.BlockMismatchInfo.getDisplayName(state, stack)` for each name, and takes the maximum of the current width and the measured name. Third it widens the count width with the bold translated `HEADER_COUNT` title.

The measurement uses `StringUtils.getStringWidth`, the same metric the row renderer uses, so the computed columns match drawn text. Nothing here is per-instance: the fields are static and the caller (`GuiLvcChangeViewer.refreshSpatialGroups`) feeds the complete `allChangeEntries()` list each time the verifier result changes, which is also the only way the widths grow back after shrinking. An empty list is safe (the header widths remain), but a null list throws in the enhanced `for`.

---

## 7. `getCurrentSortColumn()`

```java
protected int getCurrentSortColumn()
```

Returns `this.verifier.getSortCriteria().ordinal()`. The value is fed back into the sortable base's header rendering and sorting logic, so it must agree with the column indices returned by `getColumnPosX` and written by `onMouseClickedImpl`; the code relies on `SortCriteria.NAME_EXPECTED`, `NAME_FOUND` and `COUNT` being the first three constants in that order. It performs no validation and would throw `NullPointerException` if the verifier were null.

---

## 8. `getSortInReverse()`

```java
protected boolean getSortInReverse()
```

Returns `this.verifier.getSortInReverse()` so the sort direction shown by the header and used by the base class is always the verifier's own state. Keeping the flag in one place is what lets an external verifier sort (started from another screen or restored from config) stay reflected in the change viewer without local synchronization.

---

## 9. `getColumnPosX()`

```java
protected int getColumnPosX(int column)
```

The method computes three anchors from the row's `x`: `x1 = x + DATA_INDENT`, `x2 = x1 + maxNameLengthBefore + STATE_COLUMN_PADDING`, `x3 = x2 + maxNameLengthAfter + STATE_COLUMN_PADDING`. `HEADER` rows short-circuit column `0` to `x + HEADER_OUTLINE_INSET`; everything else goes through a `switch` returning `x1` for `0`, `x2` for `1`, `x3` for `2`, `x3 + maxCountLength + 20` for `3`, and `x1` for any other value.

Columns `0`-`2` are the three drawn/sortable columns (expected name, found name, count); column `3` exists for the base class's trailing-column query and returns the slot after the count. Because the anchors depend on the static widths, all rows in a refresh shift together when `setMaxNameLengths` changes them.

---

## 10. `onMouseClickedImpl()`

```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

The order of the branches is significant. A left click (`click.input() == 0`) that `isOverExpansionArrow` reports on calls `this.view.toggleExpanded(this.entry)` and returns `true` immediately, so a disclosure click can never also re-sort or change selection; the view rebuilds the list. Otherwise the sortable base is offered the click (`super.onMouseClickedImpl`) and a `true` result ends the method, which is how the base class performs its own selection and row-press handling.

Only a `HEADER` row continues past that point. `getMouseOverColumn` maps the click to a column, and column `0`, `1` or `2` writes `SortCriteria.NAME_EXPECTED`, `NAME_FOUND` or `COUNT` into the verifier, then `this.listWidget.refreshEntries()` rebuilds the rows in the verifier's new order. Clicks in other columns (including the right margin) return `false` so the screen can handle them.

---

## 11. `canSelectAt()`

```java
public boolean canSelectAt(MouseButtonEvent click)
```

The method rejects, in order: any non-left click (`click.input() != 0`), `HEADER` rows, `EMPTY` rows, and clicks whose position is over the disclosure arrow. It then requires that the click is left of the hide button when one exists (`click.x() < this.buttonHide.getX()`) and finally delegates to `super.canSelectAt(click)`. The net effect is that group/kind labels and data rows are selectable, while the header, the empty-state row, the expand arrow and the hide button never change the selection.

---

## 12. `render()`

```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Rendering starts with the row background: `0xA0101010` for odd rows and `0xA0303030` for even rows, overridden by `0xA0707070` when `selected` and by `0xA0505050` when the row is merely hovered; selected rows also receive a `0xFFE0E0E0` outline. Three column anchors and `y + 7` are computed once, then a `switch` on `entry.type()` draws the body: `HEADER` prints the three bold translated titles (`HEADER_BEFORE`, `HEADER_AFTER`, `HEADER_COUNT`) and calls `renderColumnHeader(ctx, mouseX, mouseY, Icons.ARROW_DOWN, Icons.ARROW_UP)` to let the base draw the sort markers; `GROUP` and `KIND` call `renderExpandableRow` with `GROUP_INDENT`/`KIND_INDENT`, white for groups and `LvcChangeEntry.kindTextColor` for kinds, and only kinds pass `showCount = true`; `EMPTY` prints `Objects.toString(entry.label(), "")` in `0xFFB0B0B0` at `x + DATA_INDENT + 18`; `DATA` calls `renderDataRow`.

The final `super.render` is essential: the hide button is registered through `addButton` and is painted by the base class's child-widget pass after the row body. The background and selected outline are painted here rather than by the base class, so the zebra colors and selection frame are the row's own.

---

## 13. `postRenderHovered()`

```java
public void postRenderHovered(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

This hook runs after the base class has drawn the row and is responsible only for the block-state diff tooltip. It first returns when `canShowInventoryPreview()` is true and the mouse is left of the hide button (or there is no hide button), because the owning list draws the inventory preview tooltip instead; the two tooltips must not overlap.

Otherwise, when both `mismatchTooltip` and `buttonHide` exist and the mouse is left of the button, it starts at `mouseX + 10`, `mouseY`, flips to `mouseX - width - 10` if the right edge would exceed `GuiUtils.getCurrentScreenWidth()`, and flips to `mouseY - height - 2` if the bottom edge would exceed `GuiUtils.getCurrentScreenHeight()`. It then calls `setPosition` and renders the tooltip with `selected = false`. The flipping is bounded once, not iteratively, which is sufficient because the tooltip is smaller than the screen.

---

## 14. `hoveredInventoryPreview()`

```java
@Nullable
VerifierInventoryPreview hoveredInventoryPreview(int mouseX, int mouseY)
```

Package-private rather than private so `WidgetListLvcChangeViewerEntries.hoveredInventoryPreview` can query every visible row while looking for the one under the cursor. It returns `null` when the mouse is outside the row or at/right of the hide button, otherwise it returns `this.entry.inventoryPreview()`. That value is itself nullable: only a `DATA` row of kind `INVENTORIES_CHANGED` with a mismatch and a stored `VerifierInventoryPreview` returns non-null, so callers must still null-check.

---

## 15. `createButton()`

```java
private ButtonGeneric createButton(int x, int y)
```

Creates the row's hide button with `new ButtonGeneric(x, y, -1, true, StringUtils.translate("gitmatica.gui.button.lvc_change_viewer.hide"))`: an automatic-width button at the given position with the translated label. It then registers it through `this.addButton(button, new HideButtonListener(this.entry, this.view))`, which is what makes the button part of the row's child widgets and therefore rendered by `super.render`. The method is called only from the constructor, only for `DATA` rows with a mismatch, and always at `x + width`, `y + 1` so the button hugs the right edge.

---

## 16. `isExpanded()`

```java
private boolean isExpanded()
```

Group rows are expanded according to `view.isGroupExpanded(entry.groupAnchor())` when the anchor is non-null. Kind rows are expanded only when the anchor and kind are both non-null and `view.isKindExpanded(anchor, kind)` is true. Every other row returns `false`, so `renderExpandableRow` would draw the collapsed arrow if it were ever called for them. The method reads view state only; it never caches the answer between frames, which keeps it consistent with the state restored from the saved viewer state.

---

## 17. `renderExpandableRow()`

```java
private void renderExpandableRow(GuiContext ctx, int indent, int color, boolean showCount, int countX)
```

Selects the icon from `isExpanded()` — `Icons.ARROW_DOWN` when expanded, `GitmaticaIcons.ARROW_RIGHT` otherwise — computes `iconX = x + indent` and vertically centers the icon with `(height - icon.getHeight()) / 2`, then renders it with `icon.renderAt(ctx, iconX, iconY, 0, true, false)`. The label is drawn at `x + indent + DISCLOSURE_ICON_WIDTH + DISCLOSURE_TEXT_GAP`, `y + 7` with the caller's color, converted through `Objects.toString(entry.label(), "")` so a `KIND` row without a label still renders safely. When `showCount` is true it prints `entry.count()` at `countX`, `y + 7` in white; for kinds the count is the summed mismatch count produced by `LvcChangeEntry.mismatchCount`.

---

## 18. `isOverExpansionArrow()`

```java
private boolean isOverExpansionArrow(MouseButtonEvent click)
```

Maps the row type to an indent: `GROUP_INDENT` for `GROUP`, `KIND_INDENT` for `KIND`, and `-1` for everything else, in which case the method returns `false`. It then accepts a click whose x is at least `iconX - DISCLOSURE_CLICK_PADDING` but below `iconX + DISCLOSURE_ICON_WIDTH + DISCLOSURE_CLICK_PADDING`, and whose y is inside `[y, y + height)`. Both `onMouseClickedImpl` and `canSelectAt` use this one predicate, so the expand hit box and the "don't select here" region can never diverge.

---

## 19. `renderDataRow()`

```java
private void renderDataRow(GuiContext ctx, int x1, int x2, int x3)
```

The method returns early when either `mismatchTooltip` or `entry.mismatch()` is null, which makes it safe to call for a `DATA` row that somehow lost its payload. It prints the precomputed `mismatchTooltip.nameBefore` at `x1 + 20`, `nameAfter` at `x2 + 20` and `entry.mismatch().count()` at `x3` on the line at `y + 7`. On the second line it paints two 16x16 `0x20FFFFFF` slots at `x1`/`x2`, `y + 3` and renders the before and after states into them through `renderStateIcon`, using the tooltip's `stateBefore`/`stackBefore` and `stateAfter`/`stackAfter`.

---

## 20. `renderStateIcon()`

```java
private void renderStateIcon(GuiContext ctx, int x, int y, BlockState state, ItemStack stack)
```

The method decides between a rendered block model and a flat item icon. `hasModel` is `state.getRenderShape() == RenderShape.MODEL`; `isAirItem` is `stack.isEmpty()`; `useBlockModel` is true when the state has a model and either the resolved stack is empty or the block is `Blocks.FLOWER_POT` (the pot is forced to its model even though it has an item). If `useBlockModel` is set and Litematica's `RenderUtils.stateModelHasQuads(state)` confirms the model actually has quads, the block is drawn with `WidgetSchematicVerificationResult.renderModelInGui(ctx, x, y, 1, state)`; otherwise the item stack is drawn with `ctx.renderItem` and decorated with `ctx.renderItemDecorations`.

---

## 21. `canShowInventoryPreview()`

```java
private boolean canShowInventoryPreview()
```

Returns `this.entry.inventoryPreview() != null`, a cheap accessor check with no side effects. `postRenderHovered` uses it to suppress the block-state diff tooltip whenever the list will draw the richer inventory preview for the same row, so the two hover surfaces stay mutually exclusive.

---

## 22. `HideButtonListener` (record)

```java
private record HideButtonListener(LvcChangeEntry entry,
                                  LvcChangeViewerView view) implements IButtonActionListener
```

Private nested record that adapts the row's hide button to the view. The implicit canonical constructor stores the two components directly: there is no validation, no defensive copy and no extra state, which is acceptable because both references come from the enclosing row and both types are stable for the row's lifetime. Being a record, it also gets value-based `equals`/`hashCode`, although the button machinery never uses them. The type is private, so only `createButton` can create it and the listener cannot escape the outer class.

---

## 23. `actionPerformedWithButton()`

```java
public void actionPerformedWithButton(ButtonBase button, int mouseButton)
```

maliLib's action callback for the row's hide button. It reads `entry.mismatch()` and, when non-null, calls `view.hideMismatch(mismatch)`; the mismatch is then hidden by the verifier extension and the view rebuilds its screen, so no further state is updated here. The `button` and `mouseButton` arguments are deliberately ignored: the button exists for exactly one mismatch, so any activation path (mouse or otherwise) performs the same action. The null guard is defensive, since the button is only created when a mismatch exists.
