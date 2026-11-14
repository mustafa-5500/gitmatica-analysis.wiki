# WidgetLvcBlockStateDiffTooltip

> **Software Detailed Documentation:** [WidgetLvcBlockStateDiffTooltip_SDD.md](./WidgetLvcBlockStateDiffTooltip_SDD.md)  
> **Source File:** [WidgetLvcBlockStateDiffTooltip.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBlockStateDiffTooltip.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcBlockStateDiffTooltip (Constructor)](#widgetlvcblockstatedifftooltip-constructor)
- [WidgetLvcBlockStateDiffTooltip (Constructor, TooltipContent)](#widgetlvcblockstatedifftooltip-constructor-tooltipcontent)
- [render](#render)
- [registryName](#registryname)
- [columnWidth](#columnwidth)
- [totalHeight](#totalheight)
- [createContent](#createcontent)
- [renderHoverIcon](#renderhovericon)
- [See Also](#see-also)


## Usage

`WidgetLvcBlockStateDiffTooltip` draws the side-by-side block-state comparison used by the LVC change viewer: a "before" and an "after" column, each with an item or block-model icon, the display name, the registry id and the formatted block-state properties. It is package-private and has no other consumers: [`WidgetLvcChangeViewerEntry`](WidgetLvcChangeViewerEntry.md) creates one per `DATA` row that carries a non-null `BlockMismatch`, positions it near the cursor and calls `render` from `postRenderHovered`. The widget is not added to the GUI tree, so callers must call `setPosition` before `render`; the constructor leaves it at `(0, 0)` with the size derived from the precomputed content.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcBlockStateDiffTooltip.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBlockStateDiffTooltip.java
skinparam packageStyle rectangle

rectangle "WidgetLvcBlockStateDiffTooltip.java" <<FileLevel>> as file_WidgetLvcBlockStateDiffTooltip {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcBlockStateDiffTooltip {
    component "WidgetLvcBlockStateDiffTooltip.java::<b>TooltipContent()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcBlockStateDiffTooltip.java::<b>WidgetLvcBlockStateDiffTooltip()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcBlockStateDiffTooltip.java::<b>columnWidth()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcBlockStateDiffTooltip.java::<b>createContent()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcBlockStateDiffTooltip.java::<b>registryName()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcBlockStateDiffTooltip.java::<b>render()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcBlockStateDiffTooltip.java::<b>renderHoverIcon()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcBlockStateDiffTooltip.java::<b>totalHeight()</b>" <<FunctionLevel>> as m_8
  }
}

cloud "getDisplayName()" as ext_1

m_2 <--> m_8
m_4 <--> m_5
m_4 --> ext_1
m_4 <--> m_3
m_4 --> m_1
m_6 --> m_6
m_6 --> m_7
@enduml
```

PlantUML sources: [light theme](WidgetLvcBlockStateDiffTooltip_decomposition_light.puml) · [dark theme](WidgetLvcBlockStateDiffTooltip_decomposition_dark.puml)

---

## Fields

- `HEADER_BEFORE` (`String`)  -  Translation key `"gitmatica.gui.label.lvc_change_viewer.before"` for the left column caption.
- `HEADER_AFTER` (`String`)  -  Translation key `"gitmatica.gui.label.lvc_change_viewer.after"` for the right column caption.
- `stateBefore` (`BlockState`)  -  Expected block state; package-visible so the change-viewer row can render the matching icon.
- `stateAfter` (`BlockState`)  -  Found block state; package-visible for the row's icon rendering.
- `stackBefore` (`ItemStack`)  -  Item resolved from `stateBefore` by `ItemUtils.getItemForState`, used for the icon and its decorations.
- `stackAfter` (`ItemStack`)  -  Item resolved from `stateAfter`.
- `nameBefore` (`String`)  -  Display name of `stateBefore`, resolved through `WidgetSchematicVerificationResult.BlockMismatchInfo.getDisplayName`.
- `nameAfter` (`String`)  -  Display name of `stateAfter`, resolved the same way.
- `registryBefore` (`String`)  -  Registry id of `stateBefore.getBlock()`, or the literal `"<null>"` when the block has no registry key.
- `registryAfter` (`String`)  -  Registry id of `stateAfter.getBlock()`, or `"<null>"`.
- `columnWidthBefore` (`int`)  -  Pixel width of the left column, computed by `columnWidth`; determines the x offset of the right column.

---

## WidgetLvcBlockStateDiffTooltip (Constructor)

### Signature
```java
WidgetLvcBlockStateDiffTooltip(BlockState stateBefore, BlockState stateAfter)
```

### Description
Package-private entry point. It precomputes all display data by calling `createContent(stateBefore, stateAfter)` and delegates to the private content constructor; `WidgetBase` receives a zero position and the computed total width and height. The resulting tooltip is unsized for screen edges until the caller positions it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `stateBefore` | `BlockState` | State shown in the left ("before") column; must be non-null. |
| `stateAfter` | `BlockState` | State shown in the right ("after") column; must be non-null. |

### Returns
`WidgetLvcBlockStateDiffTooltip` instance.

---

## WidgetLvcBlockStateDiffTooltip (Constructor, TooltipContent)

### Signature
```java
private WidgetLvcBlockStateDiffTooltip(BlockState stateBefore, BlockState stateAfter,
                                       TooltipContent content)
```

### Description
Private delegating constructor. It calls `super(0, 0, content.totalWidth(), totalHeight(stateBefore, stateAfter))` and copies the item stacks, registry names, display names and `columnWidthBefore` out of the content record. The height is recomputed from the states rather than stored in the record.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `stateBefore` | `BlockState` | Expected state, stored for rendering. |
| `stateAfter` | `BlockState` | Found state, stored for rendering. |
| `content` | `TooltipContent` | Precomputed stacks, names, registry ids and column width from `createContent`. |

### Returns
`WidgetLvcBlockStateDiffTooltip` instance.

---

## render

### Signature
```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Calls `super.render`, then paints a background mask and an outlined box using `GuiBase.COLOR_HORIZONTAL_BAR`. It draws the two bold, white, translated column captions at `x + 10` and `x + columnWidthBefore + 30`, a 16x16 item slot per column, the display names beside the slots, the registry ids in blue (`0xFF4060FF`), and the formatted block-state properties with `" = "` separators in grey (`0xFFB0B0B0`). It finishes by rendering both side icons through `renderHoverIcon`, so a block model (when applicable) is drawn instead of a flat item.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context used for strings, rectangles and item rendering. |
| `mouseX` | `int` | Cursor X in GUI coordinates. |
| `mouseY` | `int` | Cursor Y in GUI coordinates. |
| `selected` | `boolean` | Forwarded to `super.render`; the tooltip itself has no selected state. |

### Returns
`void`

---

## registryName

### Signature
```java
private static String registryName(BlockState state)
```

### Description
Looks the state's block up in `BuiltInRegistries.BLOCK` and returns the identifier's `toString()`, or the literal `"<null>"` when the registry has no key for the block. The returned string is displayed verbatim in the tooltip and also measured by `columnWidth`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `state` | `BlockState` | State whose block registry id is needed. |

### Returns
`String`  -  namespaced registry id, or `"<null>"`.

---

## columnWidth

### Signature
```java
private static int columnWidth(BlockState state, String registryName, String displayName)
```

### Description
Computes one column's pixel width as the maximum of the display-name width plus 20 pixels (the icon and gap allowance), the registry-id width, and the widest formatted block-state property line produced by `BlockUtils.getFormattedBlockStateProperties(state, " = ")`. Both columns use this rule; the left result is stored as `columnWidthBefore` and also sets the right column's offset.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `state` | `BlockState` | State whose property lines are measured. |
| `registryName` | `String` | Precomputed registry id for the state. |
| `displayName` | `String` | Precomputed display name for the state. |

### Returns
`int`  -  required column width in pixels.

---

## totalHeight

### Signature
```java
private static int totalHeight(BlockState before, BlockState after)
```

### Description
Returns `max(propertyCountBefore, propertyCountAfter) * (fontHeight + 2) + 60`, reserving a fixed 60 pixels for the caption, icon/name row and paddings on top of the taller property list. The same formula sizes both constructors.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `before` | `BlockState` | State supplying the left property list. |
| `after` | `BlockState` | State supplying the right property list. |

### Returns
`int`  -  total tooltip height in pixels.

---

## createContent

### Signature
```java
private static TooltipContent createContent(BlockState before, BlockState after)
```

### Description
Resolves the display data for both states: `ItemUtils.getItemForState` for the stacks, `registryName` for the registry ids and `WidgetSchematicVerificationResult.BlockMismatchInfo.getDisplayName` for the names. It computes `columnWidthBefore`, derives `totalWidth` as the two column widths plus 40 pixels of padding and returns an immutable `TooltipContent` record. This keeps all registry/item lookups in one pass.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `before` | `BlockState` | Expected state. |
| `after` | `BlockState` | Found state. |

### Returns
`TooltipContent`  -  precomputed stacks, names, registry ids, left column width and total width.

---

## renderHoverIcon

### Signature
```java
private static void renderHoverIcon(GuiContext ctx, int x, int y, BlockState state, ItemStack stack)
```

### Description
Chooses how to draw one side's icon. A block model is rendered via `WidgetSchematicVerificationResult.renderModelInGui` when the state uses `RenderShape.MODEL`, the resolved stack is empty or the block is `Blocks.FLOWER_POT`, and `fi.dy.masa.litematica.render.RenderUtils.stateModelHasQuads(state)` reports quads. Otherwise the item stack is drawn with `ctx.renderItem` plus `ctx.renderItemDecorations` (count/durability overlays).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `x` | `int` | Left edge of the icon slot. |
| `y` | `int` | Top edge of the icon slot. |
| `state` | `BlockState` | State that decides between model and item rendering. |
| `stack` | `ItemStack` | Item resolved for the state; may be empty. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [WidgetLvcBlockStateDiffTooltip_SDD.md](./WidgetLvcBlockStateDiffTooltip_SDD.md)
