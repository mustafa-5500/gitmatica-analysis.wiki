# WidgetLvcCommitHistoryEntry

> **Software Detailed Documentation:** [WidgetLvcCommitHistoryEntry_SDD.md](./WidgetLvcCommitHistoryEntry_SDD.md)  
> **Source File:** [WidgetLvcCommitHistoryEntry.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitHistoryEntry.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcCommitHistoryEntry (Constructor)](#widgetlvccommithistoryentry-constructor)
- [canSelectAt](#canselectat)
- [render](#render)
- [drawCommitText](#drawcommittext)
- [See Also](#see-also)


## Usage

`WidgetLvcCommitHistoryEntry` renders one row of the commit history in the LVC project manager. [`WidgetLvcCommitHistoryList`](WidgetLvcCommitHistoryList.md) creates one instance per visible commit from `createListEntryWidget`, passing the already-fetched `LvcCommitInfo`, the row's odd/even index, and itself as the parent list. The row draws the commit message, author, and short hash on a single line and, when the list's undo predicate accepts the commit, registers an undo button whose click calls `list.undo(entry)`. The widget holds no repository handle and performs no Git work; the caller must supply a non-null list because the constructor queries it immediately.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcCommitHistoryEntry.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `TITLE_MAX_WIDTH` (`int`)  -  Maximum width of the commit-message column, `132` pixels; the message is ellipsized to whatever smaller width the row has left.
- `AUTHOR_MAX_WIDTH` (`int`)  -  Maximum width of the author column, `72` pixels (including its leading space).
- `UNDO_BUTTON_SIZE` (`int`)  -  Side length of the undo button, `16` pixels.
- `UNDO_ICON_SIZE` (`int`)  -  Side length the `GitmaticaIcons.UNDO` icon is scaled to, `12` pixels, centred inside the button.
- `HASH_SCROLLBAR_GUTTER` (`int`)  -  Space reserved at the right edge for the list's scrollbar, `9` pixels, used to place the hash when there is no undo button.
- `UNDO_SCROLLBAR_INSET` (`int`)  -  Distance from the row's right edge to the undo button, `20` pixels, which clears the scrollbar with room to spare.
- `list` (`WidgetLvcCommitHistoryList`)  -  Parent list. Supplies `canUndo` at construction and receives `undo` from the button listener.
- `isOdd` (`boolean`)  -  Row parity for the zebra background, copied from the list's `isOdd` argument.
- `undoButton` (`@Nullable ButtonGeneric`)  -  The registered undo button, or `null` when the list's undo predicate rejected the commit. Read by `canSelectAt`, `render`, and `drawCommitText`.

---

## WidgetLvcCommitHistoryEntry (Constructor)

### Signature
```java
public WidgetLvcCommitHistoryEntry(int x, int y, int width, int height, boolean isOdd,
                                   LvcCommitInfo entry, int listIndex,
                                   WidgetLvcCommitHistoryList list)
```

### Description
Passes the geometry and the `LvcCommitInfo` to `WidgetListEntryBase`, stores the list and the parity flag, then asks `list.canUndo(entry)`. When that predicate is true it builds a `ButtonGeneric` at `x + width - UNDO_SCROLLBAR_INSET` and `y + 1`, `UNDO_BUTTON_SIZE` square, with an empty label and the translated `gitmatica.gui.label.lvc_project.delete_latest_version` text as its hover text, and registers it with `addButton` using a listener that calls `list.undo(entry)`; the registered instance is kept in `undoButton`. Otherwise `undoButton` stays `null` and the row has no controls.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Row left edge in GUI-scaled coordinates. |
| `y` | `int` | Row top edge in GUI-scaled coordinates. |
| `width` | `int` | Row width; the undo button is positioned from its right edge. |
| `height` | `int` | Row height; the button is anchored one pixel below the top. |
| `isOdd` | `boolean` | Row parity used for the alternating background colour. |
| `entry` | `LvcCommitInfo` | Commit displayed by the row; also passed to the undo predicate. |
| `listIndex` | `int` | Index of the commit in the list, stored by the base class. |
| `list` | `WidgetLvcCommitHistoryList` | Parent list; must be non-null because `canUndo` is called here. |

### Returns
`WidgetLvcCommitHistoryEntry` instance.

---

## canSelectAt

### Signature
```java
public boolean canSelectAt(MouseButtonEvent click)
```

### Description
Returns `(undoButton == null || click.x() < undoButton.getX()) && super.canSelectAt(click)`. The extra condition keeps a click on the undo button from also selecting the row, so the button press is not treated as a row-selection press; when the row has no button the check reduces to the base implementation.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Click event; its `x()` is compared with the button's left edge. |

### Returns
`boolean`  -  `true` when the click may select this row.

---

## render

### Signature
```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Picks the row fill — `0xA0101010` on odd rows, `0xA0303030` on even rows, and `0xA0707070` when the row is selected or hovered — and draws it over the whole row rectangle. Selected rows additionally get a `0xFFE0E0E0` outline. It then calls `drawCommitText` followed by `super.render`, which draws the registered undo button, and finally, when `undoButton` is non-null, draws `GitmaticaIcons.UNDO` scaled to `UNDO_ICON_SIZE` and centred inside the button using `(UNDO_BUTTON_SIZE - UNDO_ICON_SIZE) / 2`. Drawing the icon after `super.render` keeps it above the button background.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `mouseX` | `int` | Cursor x, used for the hover highlight and the button's hover state. |
| `mouseY` | `int` | Cursor y, used for the hover highlight and the button's hover state. |
| `selected` | `boolean` | Whether the row is selected; drives both the highlight and the outline. |

### Returns
`void`

---

## drawCommitText

### Signature
```java
private void drawCommitText(GuiContext ctx)
```

### Description
Lays out the single text line at `x + 4`, `y + 5`. The hash is right-aligned at `undoButton.getX() - 4` when the button exists, otherwise at `x + width - HASH_SCROLLBAR_GUTTER`; the available text width is `hashX - textX - 6`, floored at `20`. The author string is prefixed with a space and ellipsized to `min(AUTHOR_MAX_WIDTH, availableTextWidth)`, the title is ellipsized to `min(TITLE_MAX_WIDTH, max(0, availableTextWidth - clippedAuthorWidth))` and becomes `""` when that budget is zero, so neither field can overlap the hash. The title is drawn in white, the author in grey `0xFF7A7A7A` immediately after it, and the short id in gold `0xFFFFD36A` at the computed hash position.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context passed to the string drawing helpers. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [WidgetLvcCommitHistoryEntry_SDD.md](./WidgetLvcCommitHistoryEntry_SDD.md)
