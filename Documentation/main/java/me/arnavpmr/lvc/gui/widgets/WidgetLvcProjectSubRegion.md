# WidgetLvcProjectSubRegion

> **Software Detailed Documentation:** [WidgetLvcProjectSubRegion_SDD.md](./WidgetLvcProjectSubRegion_SDD.md)  
> **Source File:** [WidgetLvcProjectSubRegion.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectSubRegion.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcProjectSubRegion (Constructor)](#widgetlvcprojectsubregion-constructor)
- [createButton](#createbutton)
- [canSelectAt](#canselectat)
- [render](#render)
- [postRenderHovered](#postrenderhovered)
- [vectorText](#vectortext)
- [See Also](#see-also)


## Usage

`WidgetLvcProjectSubRegion` is one row of the project editor's sub-region list. `WidgetLvcProjectSubRegionList.createListEntryWidget` builds it for each [`LvcManifest.Region`](../../model/LvcManifest.md), and `GuiLvcProjectEditor` supplies the list and the selected-region id used for highlighting. The row paints the region name, reports its min/size as hover text and hosts three right-aligned action buttons (remove, rename, configure) that are created disabled with an empty listener, so in this revision they are inert rather than working actions.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcProjectSubRegion.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectSubRegion.java
skinparam packageStyle rectangle

rectangle "WidgetLvcProjectSubRegion.java" <<FileLevel>> as file_WidgetLvcProjectSubRegion {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcProjectSubRegion {
    component "WidgetLvcProjectSubRegion.java::<b>WidgetLvcProjectSubRegion()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcProjectSubRegion.java::<b>actionPerformedWithButton()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcProjectSubRegion.java::<b>canSelectAt()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcProjectSubRegion.java::<b>createButton()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcProjectSubRegion.java::<b>getDisplayName()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcProjectSubRegion.java::<b>postRenderHovered()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcProjectSubRegion.java::<b>render()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcProjectSubRegion.java::<b>vectorText()</b>" <<FunctionLevel>> as m_8
  }
}

cloud "addButton()" as ext_1
cloud "ellipsizeToWidth()" as ext_6
cloud "getEditorGui()" as ext_4
cloud "getSelectedRegionId()" as ext_5
cloud "id()" as ext_3
cloud "isMouseOver()" as ext_2

m_1 <--> m_4
m_3 <--> m_3
m_4 <--> m_5
m_4 --> ext_1
m_6 --> ext_2
m_6 <--> m_8
m_6 --> m_6
m_7 --> ext_3
m_7 --> ext_4
m_7 --> ext_5
m_7 --> ext_2
m_7 --> ext_6
m_7 --> m_7
@enduml
```

PlantUML sources: [light theme](WidgetLvcProjectSubRegion_decomposition_light.puml) · [dark theme](WidgetLvcProjectSubRegion_decomposition_dark.puml)

---

## Fields

- `parent` (`WidgetLvcProjectSubRegionList`)  -  Owning list; used to reach the editor GUI and its current `selectedRegionId`. Assigned once and never null.
- `isOdd` (`boolean`)  -  Row parity, used to alternate the background shade when the row is neither selected nor hovered.
- `buttonsStartX` (`int`)  -  X coordinate one pixel left of the leftmost button; everything to its right is treated as button territory for hit testing and hover text.

---

## WidgetLvcProjectSubRegion (Constructor)

### Signature
```java
public WidgetLvcProjectSubRegion(int x, int y, int width, int height, boolean isOdd,
                                 LvcManifest.Region entry, int listIndex,
                                 WidgetLvcProjectSubRegionList parent)
```

### Description
Chains to `WidgetListEntryBase` with the geometry, the region entry and the list index, then stores `isOdd` and `parent`. It lays out the three action buttons right-to-left from `x + width - 2` at `y + 1`: `REMOVE`, then `RENAME`, then `CONFIGURE`, each created by `createButton`. The final right-to-left cursor becomes `buttonsStartX`, which `canSelectAt`, `render` and `postRenderHovered` use as the boundary between the selectable label area and the buttons.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge of the row in GUI coordinates. |
| `y` | `int` | Top edge of the row in GUI coordinates. |
| `width` | `int` | Row width in pixels; buttons are placed from its right edge. |
| `height` | `int` | Row height in pixels. |
| `isOdd` | `boolean` | Alternate-row flag for the background shade. |
| `entry` | [`LvcManifest.Region`](../../model/LvcManifest.md) | Region displayed by this row; also stored by the base entry widget. |
| `listIndex` | `int` | Zero-based row index in the owning list. |
| `parent` | `WidgetLvcProjectSubRegionList` | Owning list, queried for the editor GUI and its selected region id. |

### Returns
`WidgetLvcProjectSubRegion` instance.

---

## createButton

### Signature
```java
private int createButton(int x, int y, ButtonType type)
```

### Description
Creates an auto-width (`-1`) `ButtonGeneric` at the given position with the translated label of `type`, disables it with `setEnabled(false)`, and registers it with the row through `addButton` and a `ButtonListener` whose action is empty. It returns `button.getX() - 1`, which the constructor uses as the next button's right edge, producing a one-pixel gap between buttons.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Right edge at which the button is placed. |
| `y` | `int` | Top edge of the button. |
| `type` | `ButtonType` | Which label to use; `REMOVE`, `RENAME` or `CONFIGURE`. |

### Returns
`int`  -  the left edge of the created button minus one pixel.

---

## canSelectAt

### Signature
```java
public boolean canSelectAt(MouseButtonEvent click)
```

### Description
Returns `false` for clicks at or right of `buttonsStartX`, so pressing a button never changes the list selection. Otherwise it defers to `WidgetListEntryBase.canSelectAt(click)`; the base implementation's button and header checks still apply.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Click event carrying the cursor position. |

### Returns
`boolean`  -  `true` when the click lies in the selectable label area and the base class also allows selection.

---

## render

### Signature
```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Recomputes `selected` from `entry.id().equals(parent.getEditorGui().getSelectedRegionId())`, ignoring the parameter, so the row always reflects the editor's authoritative selection. It fills the row with `0xA0707070` when selected or hovered, `0xA0101010` for odd rows and `0xA0303030` for even rows, and adds a `0xFFE0E0E0` outline when selected. When the entry is non-null it draws the region name in white, ellipsized by `LvcGuiText.ellipsizeToWidth` to `max(24, buttonsStartX - x - 8)` pixels, and finally calls `super.render` so the child buttons paint.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `mouseX` | `int` | Cursor X for hover highlighting. |
| `mouseY` | `int` | Cursor Y for hover highlighting. |
| `selected` | `boolean` | Ignored; selection is derived from the parent editor GUI. |

### Returns
`void`

---

## postRenderHovered

### Signature
```java
public void postRenderHovered(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
When the entry is non-null and the cursor is over the label area — `x` to `buttonsStartX - 10`, full row height — it draws a hover text with two lines: `gitmatica.gui.label.lvc_project_editor.region_min` and `gitmatica.gui.label.lvc_project_editor.region_size`, each followed by the vector formatted by `vectorText`. It then calls `super.postRenderHovered` so the buttons can render their own hover feedback.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `mouseX` | `int` | Cursor X in GUI coordinates. |
| `mouseY` | `int` | Cursor Y in GUI coordinates. |
| `selected` | `boolean` | Forwarded to the base implementation. |

### Returns
`void`

---

## vectorText

### Signature
```java
private String vectorText(List<Integer> vector)
```

### Description
Formats the first three elements of the vector as `"x, y, z"`. It assumes the list has at least three entries; the manifest's `Region` validation guarantees that for `min` and `size`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `vector` | `List<Integer>` | Region `min` or `size`, with at least three components. |

### Returns
`String`  -  comma-and-space separated coordinates.

---

## See Also

- **Software Detailed Design:** [WidgetLvcProjectSubRegion_SDD.md](./WidgetLvcProjectSubRegion_SDD.md)
