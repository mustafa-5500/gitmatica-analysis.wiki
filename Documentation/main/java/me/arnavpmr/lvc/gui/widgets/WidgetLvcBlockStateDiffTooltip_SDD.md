# WidgetLvcBlockStateDiffTooltip — Software Detailed Design

> **API Documentation:** [WidgetLvcBlockStateDiffTooltip.md](./WidgetLvcBlockStateDiffTooltip.md)  
> **Source File:** [WidgetLvcBlockStateDiffTooltip.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBlockStateDiffTooltip.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. Constructor (TooltipContent)](#6-constructor-tooltipcontent)
- [7. `render()`](#7-render)
- [8. `registryName()`](#8-registryname)
- [9. `columnWidth()`](#9-columnwidth)
- [10. `totalHeight()`](#10-totalheight)
- [11. `createContent()`](#11-createcontent)
- [12. `renderHoverIcon()`](#12-renderhovericon)


## Usage

[`WidgetLvcChangeViewerEntry`](WidgetLvcChangeViewerEntry.md) constructs one tooltip per `DATA` row that has a block mismatch, during row-widget construction, and keeps it for the row's lifetime. It is never added to a GUI's widget list; instead `postRenderHovered` calls `setPosition` and `render` once per hovered frame, after the row's own painting. All work is synchronous on the client render thread; there is no retained game state beyond the two `BlockState` references and the precomputed item stacks and strings.

---

## 1. Overview

The tooltip renders a Litematica-style before/after block comparison without re-deriving item or translation data every frame. Construction resolves both states into `ItemStack`s, display names, registry ids and column widths; rendering only draws the stored values and re-formats the property lists. This split keeps registry lookups out of the render loop and lets the owning row reuse the resolved fields (`stateBefore`, `stackBefore`, `nameBefore`, …) to paint its own icons and labels.

The sizing invariant is that `columnWidthBefore` matches the width of the left column exactly, the right column starts at `x + columnWidthBefore + 30`, and the total width is the sum of both columns plus 40 pixels of padding. `WidgetBase` is constructed at `(0, 0)` and the caller is responsible for repositioning it inside the screen bounds.

Nested types: a private record `TooltipContent` (`stackBefore`, `stackAfter`, `registryBefore`, `registryAfter`, `nameBefore`, `nameAfter`, `columnWidthBefore`, `totalWidth`) is a construction-only carrier that groups the values produced by `createContent` so the two constructors do not repeat eight parameters each.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcBlockStateDiffTooltip.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import java.util.List;
import net.minecraft.core.registries.BuiltInRegistries;
import net.minecraft.resources.Identifier;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.RenderShape;
import net.minecraft.world.level.block.state.BlockState;

import fi.dy.masa.litematica.gui.widgets.WidgetSchematicVerificationResult;
import fi.dy.masa.litematica.util.ItemUtils;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.widgets.WidgetBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.StringUtils;
import fi.dy.masa.malilib.util.game.BlockUtils;
```

- `List`  -  return type of `BlockUtils.getFormattedBlockStateProperties`.
- `BuiltInRegistries`, `Identifier`  -  block registry lookup for the registry-id caption.
- `ItemStack`, `Blocks`, `RenderShape`, `BlockState`  -  icon rendering decisions and state access.
- `WidgetSchematicVerificationResult`, `ItemUtils`  -  Litematica helpers for display names, item resolution and in-GUI block models.
- `GuiBase`, `WidgetBase`, `GuiContext`, `RenderUtils`, `StringUtils`  -  widget base, colour constants, drawing primitives, font metrics and translation.
- `BlockUtils`  -  formatted block-state property lines.

---

## 3. Class Declaration

```java
final class WidgetLvcBlockStateDiffTooltip extends WidgetBase
{
```

Package-private and `final`: it is an internal rendering helper for the change viewer, not part of the mod's public widget surface, and it is not designed for subclassing. Extending `WidgetBase` supplies the x/y/width/height geometry, `setPosition` and the no-op `super.render` used by `render`.

---

## 4. Instance Fields

```java
private static final String HEADER_BEFORE;
private static final String HEADER_AFTER;
final BlockState stateBefore;
final BlockState stateAfter;
final ItemStack stackBefore;
final ItemStack stackAfter;
final String nameBefore;
final String nameAfter;
private final String registryBefore;
private final String registryAfter;
private final int columnWidthBefore;
```

| Field | Type | Description |
|-------|------|-------------|
| `HEADER_BEFORE` | `String` | `"gitmatica.gui.label.lvc_change_viewer.before"`; translated at render time. |
| `HEADER_AFTER` | `String` | `"gitmatica.gui.label.lvc_change_viewer.after"`; translated at render time. |
| `stateBefore` | `BlockState` | Expected state; package-visible for reuse by the owning row. |
| `stateAfter` | `BlockState` | Found state; package-visible for reuse by the owning row. |
| `stackBefore` | `ItemStack` | Resolved item for the expected state; package-visible. |
| `stackAfter` | `ItemStack` | Resolved item for the found state; package-visible. |
| `nameBefore` | `String` | Display name for the expected state; package-visible. |
| `nameAfter` | `String` | Display name for the found state; package-visible. |
| `registryBefore` | `String` | Registry id or `"<null>"` for the expected block; private. |
| `registryAfter` | `String` | Registry id or `"<null>"` for the found block; private. |
| `columnWidthBefore` | `int` | Width of the left column; sets the right column's x offset. |

---

## 5. Constructor

```java
WidgetLvcBlockStateDiffTooltip(BlockState stateBefore, BlockState stateAfter)
```

The package-private constructor computes `TooltipContent` through `createContent(stateBefore, stateAfter)` and immediately delegates to the private constructor. Because `createContent` performs registry and item lookups, this constructor is the expensive one; callers create it once per mismatch row rather than per frame. Positions stay `(0, 0)` until the owner calls `setPosition`.

---

## 6. Constructor (TooltipContent)

```java
private WidgetLvcBlockStateDiffTooltip(BlockState stateBefore, BlockState stateAfter,
                                       TooltipContent content)
```

Chains to `WidgetBase(0, 0, content.totalWidth(), totalHeight(stateBefore, stateAfter))` and assigns the six public-to-package fields plus `registryBefore`, `registryAfter` and `columnWidthBefore` from the record. `totalHeight` is recomputed from the states rather than carried in `TooltipContent`, so the record only caches width-related and textual data. No validation is performed; a `null` state would fail later in `renderHoverIcon` or the property formatting.

---

## 7. `render()`

```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Calls `super.render`, then paints the background mask inset by one pixel and an outlined box in `GuiBase.COLOR_HORIZONTAL_BAR`. The two bold captions are translated through `StringUtils.translate` and drawn in white at `x + 10` and `x + columnWidthBefore + 30`; each column then gets a 16x16 translucent slot, the display name offset 20 pixels from the column start, the registry id in blue and the property lines in grey from `BlockUtils.getFormattedBlockStateProperties(state, " = ")`. The last step renders both icons with `renderHoverIcon`, which may draw a 3D block model or a flat item with decorations.

---

## 8. `registryName()`

```java
private static String registryName(BlockState state)
```

Fetches the block's key from `BuiltInRegistries.BLOCK` and returns `id.toString()`. If the registry lookup yields `null`, which the method defends against, it returns the literal `"<null>"` so the column still has printable text. This value is measured by `columnWidth` and drawn by `render`.

---

## 9. `columnWidth()`

```java
private static int columnWidth(BlockState state, String registryName, String displayName)
```

Computes the widest of three widths: the display name plus 20 pixels for the icon and gap, the registry id, and the longest formatted property line. The `+20` keeps the name from overlapping the icon slot. The method is called twice by `createContent`; only the left result is retained as `columnWidthBefore`, because the right column's width is implicit in `totalWidth`.

---

## 10. `totalHeight()`

```java
private static int totalHeight(BlockState before, BlockState after)
```

Formats both states' property lists and returns `max(beforeLines, afterLines) * (StringUtils.getFontHeight() + 2) + 60`. The fixed 60 pixels cover the caption row, the 20-pixel icon/name band, gaps and padding. Using the taller list means the shorter column simply ends early rather than clipping.

---

## 11. `createContent()`

```java
private static TooltipContent createContent(BlockState before, BlockState after)
```

Resolves both sides once: `ItemUtils.getItemForState` for the stacks, `registryName` for the registry ids and `WidgetSchematicVerificationResult.BlockMismatchInfo.getDisplayName` for the names (which honours custom or translated block names). It then computes `columnWidthBefore` and `totalWidth = columnWidthBefore + columnWidth(after, …) + 40`, returning a new `TooltipContent`. The record is immutable and discarded after the constructor copies its values.

---

## 12. `renderHoverIcon()`

```java
private static void renderHoverIcon(GuiContext ctx, int x, int y, BlockState state, ItemStack stack)
```

Decides between model and item drawing. The model path requires `RenderShape.MODEL`, either an empty resolved stack or the `Blocks.FLOWER_POT` block, and `fi.dy.masa.litematica.render.RenderUtils.stateModelHasQuads(state)`; when all hold, `WidgetSchematicVerificationResult.renderModelInGui(ctx, x, y, 1, state)` draws the block model. Otherwise the stack is drawn with `ctx.renderItem` followed by `ctx.renderItemDecorations`, which also draws overlays such as stack counts and durability bars.
