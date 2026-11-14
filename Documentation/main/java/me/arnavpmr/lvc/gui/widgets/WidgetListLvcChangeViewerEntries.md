# WidgetListLvcChangeViewerEntries

> **Software Detailed Documentation:** [WidgetListLvcChangeViewerEntries_SDD.md](./WidgetListLvcChangeViewerEntries_SDD.md)  
> **Source File:** [WidgetListLvcChangeViewerEntries.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetListLvcChangeViewerEntries.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetListLvcChangeViewerEntries (Constructor)](#widgetlistlvcchangeviewerentries-constructor)
- [drawContents](#drawcontents)
- [shouldRenderHoverStuff](#shouldrenderhoverstuff)
- [offsetSelectionOrScrollbar](#offsetselectionorscrollbar)
- [createHeaderWidget](#createheaderwidget)
- [refreshBrowserEntries](#refreshbrowserentries)
- [createListEntryWidget](#createlistentrywidget)
- [addGroup](#addgroup)
- [hoveredInventoryPreview](#hoveredinventorypreview)
- [See Also](#see-also)


## Usage

`WidgetListLvcChangeViewerEntries` is the scrollable list behind the LVC change viewer. It flattens the viewer's spatial diff groups into a single-row stream of group headers, change-kind headers and individual mismatch rows, and draws an inventory-diff tooltip for the row under the cursor. [`GuiLvcChangeViewer`](../GuiLvcChangeViewer.md) builds it in `createListWidget`, passing itself as both the `LvcChangeViewerView` data source and the selection listener; the list is then rebuilt by the base class through `refreshBrowserEntries` whenever the viewer refreshes. Callers must keep the view's group filters, expansion state and spatial groups current before triggering a refresh, because the list reads all of them during the rebuild.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetListLvcChangeViewerEntries.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `lastScrollbarPosition` (`int`)  -  Static copy of the scrollbar value, written on every `drawContents` frame and on every `offsetSelectionOrScrollbar` call; shared by all instances so a newly opened viewer can restore the previous scroll offset.
- `view` (`LvcChangeViewerView`)  -  Live data source for spatial groups, filter/expansion state and the locked inventory preview; assigned once in the constructor and never null.
- `scrollbarRestored` (`boolean`)  -  Per-instance one-shot flag; set to `true` after the saved scrollbar position has been applied during the first refresh, so later refreshes leave user scrolling alone.

---

## WidgetListLvcChangeViewerEntries (Constructor)

### Signature
```java
public WidgetListLvcChangeViewerEntries(int x, int y, int width, int height,
                                        LvcChangeViewerView view,
                                        ISelectionListener<LvcChangeEntry> selectionListener)
```

### Description
Chains to `WidgetListBase` for geometry, the selection listener and list bookkeeping, then fixes `browserEntryHeight` at `22` pixels, stores the view and enables multi-selection (`allowMultiSelection = true`). No rows are built in the constructor; the first `refreshEntries` call drives `refreshBrowserEntries`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge of the list area in GUI coordinates. |
| `y` | `int` | Top edge of the list area in GUI coordinates. |
| `width` | `int` | Width of the browser area in pixels; forwarded to every row widget. |
| `height` | `int` | Height of the browser area in pixels. |
| `view` | [`LvcChangeViewerView`](LvcChangeViewerView.md) | Data source queried for groups, filters, expansion state and the locked preview; must remain valid for the widget's lifetime. |
| `selectionListener` | `ISelectionListener<LvcChangeEntry>` | Callback forwarded to the base list and notified when a selectable row is picked. |

### Returns
`WidgetListLvcChangeViewerEntries` instance.

---

## drawContents

### Signature
```java
public void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Draws the rows through `super.drawContents`, then overlays an inventory comparison when one is available: the `view.lockedInventoryPreview()` takes priority, and only when it is `null` is the row under the cursor searched through `hoveredInventoryPreview`. A non-null preview is handed to `VerifierInventoryOverlay.renderPreviewTooltip` with the `gitmatica.gui.label.lvc_change_viewer.before` and `...after` label keys. The method finally stores `scrollBar.getValue()` in `lastScrollbarPosition`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context used by the base list and the preview overlay. |
| `mouseX` | `int` | Cursor X in GUI coordinates, used for row hover detection. |
| `mouseY` | `int` | Cursor Y in GUI coordinates, used for row hover detection. |
| `partialTicks` | `float` | Frame interpolation factor, passed unchanged to the base implementation. |

### Returns
`void`

---

## shouldRenderHoverStuff

### Signature
```java
protected boolean shouldRenderHoverStuff()
```

### Description
Returns `true` only while `view.lockedInventoryPreview()` is `null`. While a preview is locked the base class's hover rendering is suppressed, so the pinned inventory tooltip is not drawn over by a row tooltip.

### Parameters
None.

### Returns
`boolean`  -  `true` when normal hover decoration may be rendered; `false` while an inventory preview is locked.

---

## offsetSelectionOrScrollbar

### Signature
```java
protected void offsetSelectionOrScrollbar(int amount, boolean changeSelection)
```

### Description
Delegates to `WidgetListBase` to move the selection and/or scrollbar, then copies the resulting `scrollBar.getValue()` into `lastScrollbarPosition`. This keeps the saved position current when the list is scrolled with the keyboard rather than the mouse.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `amount` | `int` | Number of rows (positive or negative) to offset by. |
| `changeSelection` | `boolean` | Whether the selection should move with the scrollbar. |

### Returns
`void`

---

## createHeaderWidget

### Signature
```java
protected WidgetLvcChangeViewerEntry createHeaderWidget(int x, int y, int listIndexStart,
                                                        int usableHeight, int usedHeight)
```

### Description
Creates the widget for the list's header row from `LvcChangeEntry.header()`, marked as an odd (shaded) row. If `usedHeight + browserEntryHeight` exceeds `usableHeight`, the header would not fit and the method returns `null` instead.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge of the header row. |
| `y` | `int` | Top edge of the header row. |
| `listIndexStart` | `int` | List index assigned to the header row. |
| `usableHeight` | `int` | Vertical space available to the list content. |
| `usedHeight` | `int` | Vertical space already consumed by earlier widgets. |

### Returns
[`WidgetLvcChangeViewerEntry`](WidgetLvcChangeViewerEntry.md)  -  the header row widget, or `null` when it does not fit.

---

## refreshBrowserEntries

### Signature
```java
protected void refreshBrowserEntries()
```

### Description
Rebuilds `listContents` from the view's spatial groups. Each visible group is expanded into rows by `addGroup`, with the group number counting every group (visible or not) so the translated group label matches the viewer's ordering. When no group is visible, a single `LvcChangeEntry.empty` row is added using the `gitmatica.gui.label.lvc_change_viewer.empty_category` translation. After the first `reCreateListEntryWidgets`, the method restores `lastScrollbarPosition` once if it does not exceed `scrollBar.getMaxValue()`, then rebuilds the row widgets again so the restored offset is reflected.

### Parameters
None.

### Returns
`void`

---

## createListEntryWidget

### Signature
```java
protected WidgetLvcChangeViewerEntry createListEntryWidget(int x, int y, int listIndex,
                                                           boolean isOdd, LvcChangeEntry entry)
```

### Description
Constructs the row widget for one `LvcChangeEntry`, using the list's `browserEntryWidth` and the row height returned by `getBrowserEntryHeightFor(entry)`, and passing itself, the view, the entry and the list index to [`WidgetLvcChangeViewerEntry`](WidgetLvcChangeViewerEntry.md).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge of the row. |
| `y` | `int` | Top edge of the row. |
| `listIndex` | `int` | Zero-based index of the row in `listContents`. |
| `isOdd` | `boolean` | Whether the row uses the alternate background shade. |
| `entry` | `LvcChangeEntry` | Row model built by `refreshBrowserEntries`/`addGroup`. |

### Returns
[`WidgetLvcChangeViewerEntry`](WidgetLvcChangeViewerEntry.md)  -  the new row widget.

---

## addGroup

### Signature
```java
private void addGroup(Group<Entry> group, int groupNumber)
```

### Description
Appends the `GROUP` row and stops there if `view.isGroupExpanded(group.anchor())` is `false`. Otherwise it walks `Kind.values()` in enum order (`INVENTORIES_CHANGED`, `BLOCKS_ADDED`, `BLOCKS_REMOVED`, `BLOCKS_CHANGED`, `BLOCKSTATE_CHANGED`), skipping kinds hidden by `isKindVisible` and kinds with no entries; each surviving kind gets a `KIND` row, followed by one `DATA` row per entry when `isKindExpanded` is true.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `group` | `Group<Entry>` | Spatial diff group with an immutable anchor and per-kind entry lists. |
| `groupNumber` | `int` | One-based group number used in the translated group label and carried into the child rows. |

### Returns
`void`

---

## hoveredInventoryPreview

### Signature
```java
@Nullable
private VerifierInventoryPreview hoveredInventoryPreview(int mouseX, int mouseY)
```

### Description
Scans the live row widgets in `listWidgets` and returns the first non-null preview reported by `WidgetLvcChangeViewerEntry.hoveredInventoryPreview` for the cursor position. Only inventory-change data rows yield a preview; the search stops at the first hit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Cursor X in GUI coordinates. |
| `mouseY` | `int` | Cursor Y in GUI coordinates. |

### Returns
[`VerifierInventoryPreview`](../../integration/litematica/verifier/VerifierInventoryPreview.md)  -  the preview of the hovered inventory row, or `null` when no row is hovered or the row has no inventory preview.

---

## See Also

- **Software Detailed Design:** [WidgetListLvcChangeViewerEntries_SDD.md](./WidgetListLvcChangeViewerEntries_SDD.md)
