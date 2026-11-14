# GitmaticaIcons — Software Detailed Design

> **API Documentation:** [GitmaticaIcons.md](./GitmaticaIcons.md)  
> **Source File:** [GitmaticaIcons.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GitmaticaIcons.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `getWidth()`](#6-getwidth)
- [7. `getHeight()`](#7-getheight)
- [8. `getU()`](#8-getu)
- [9. `getV()`](#9-getv)
- [10. `getTexture()`](#10-gettexture)
- [11. `renderAt()`](#11-renderat)
- [12. `renderScaledAt()`](#12-renderscaledat)


## Usage

The constants are referenced statically from rendering code: Litematica's schematic-entry and schematic-placement mixins call `SCHEMATIC_TYPE_FILE.renderAt(...)` to badge tracking overlays, `WidgetLvcCommitHistoryEntry` calls `UNDO.renderScaledAt(...)` for its delete-latest-version button, `WidgetLvcBranchDropdown` uses `BRANCH`, `CHECK`, and `DETACHED_HEAD`, and `WidgetLvcChangeViewerEntry` uses `ARROW_RIGHT` next to `Icons.ARROW_DOWN`. The enum has no lifecycle beyond class initialisation and no mutable state, so it is safe to use from any client-thread render pass.

---

## 1. Overview

`GitmaticaIcons` keeps Gitmatica's GUI art out of Litematica's icon enums. The class comment states the reason: sampling a Gitmatica-owned texture avoids resource-atlas overrides and lets the addon coexist with an unmodified Litematica jar. All six sprites live in one 100×103 atlas at `gitmatica:textures/gui/gitmatica_widgets.png`, and each constant records the source cell (U, V, width, height) that the two render methods sample.

The interface contract is small: `getWidth`, `getHeight`, `getU`, `getV`, and `getTexture` report the cell geometry and texture, while `renderAt` is the `IGuiIcon` draw entry point. `renderScaledAt` is Gitmatica's addition: it decouples the source cell from the destination rectangle so a 16×16 cell can be drawn into an 8×8 button slot or a 12×12 badge, with the UV range always taken from the constant's own dimensions. Rendering binds the shared texture through `GuiContext`, queues one `MaLiLibTexturedGuiElement` with the current pose copy and scissor, and silently skips the draw if the texture binding is unavailable. Both methods ignore any enabled/selected/z-level state because the atlas has no state variants.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaIcons.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GitmaticaIcons.java
skinparam packageStyle rectangle

rectangle "GitmaticaIcons.java" <<FileLevel>> as file_GitmaticaIcons {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaIcons {
    component "GitmaticaIcons.java::<b>getHeight()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaIcons.java::<b>getTexture()</b>" <<FunctionLevel>> as m_2
    component "GitmaticaIcons.java::<b>getU()</b>" <<FunctionLevel>> as m_3
    component "GitmaticaIcons.java::<b>getV()</b>" <<FunctionLevel>> as m_4
    component "GitmaticaIcons.java::<b>getWidth()</b>" <<FunctionLevel>> as m_5
    component "GitmaticaIcons.java::<b>renderAt()</b>" <<FunctionLevel>> as m_6
    component "GitmaticaIcons.java::<b>renderScaledAt()</b>" <<FunctionLevel>> as m_7
  }
}

m_6 --> m_7
@enduml
```

PlantUML sources: [light theme](GitmaticaIcons_decomposition_light.puml) · [dark theme](GitmaticaIcons_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import org.apache.commons.lang3.tuple.Pair;
import org.joml.Matrix3x2f;

import com.mojang.blaze3d.textures.GpuSampler;
import com.mojang.blaze3d.textures.GpuTextureView;
import net.minecraft.client.renderer.RenderPipelines;
import net.minecraft.resources.Identifier;

import fi.dy.masa.malilib.gui.interfaces.IGuiIcon;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.element.MaLiLibTexturedGuiElement;
import me.arnavpmr.lvc.LvcReference;
```

- Apache Commons (`Pair`)  -  the `GpuTextureView`/`GpuSampler` pair returned by `GuiContext.bindTexture`.
- JOML (`Matrix3x2f`)  -  a snapshot of the current GUI pose passed to the queued element.
- Minecraft/Blaze3D (`GpuSampler`, `GpuTextureView`, `RenderPipelines`, `Identifier`)  -  texture handles, the `GUI_TEXTURED` render pipeline, and the resource location type.
- malilib (`IGuiIcon`, `GuiContext`, `MaLiLibTexturedGuiElement`)  -  the icon contract, texture binding/pose/scissor access, and the textured quad element.
- LVC (`LvcReference`)  -  mod id used to build the texture identifier.

---

## 3. Class Declaration

```java
public enum GitmaticaIcons implements IGuiIcon
{
```

A public enum implementing malilib's `IGuiIcon`, so any widget that accepts an `IGuiIcon` can take these constants. The enum is closed: adding an icon means adding a constant and its atlas cell. The constructor is implicitly private, and the class carries only the shared texture metadata and per-constant cells.

---

## 4. Instance Fields

```java
SCHEMATIC_TYPE_FILE(18, 1, 12, 12),
UNDO(1, 35, 16, 16),
ARROW_RIGHT(18, 35, 16, 16),
DETACHED_HEAD(18, 52, 16, 16),
CHECK(1, 69, 16, 16),
BRANCH(1, 86, 16, 16);
private static final int TEXTURE_WIDTH;
private static final int TEXTURE_HEIGHT;
private static final Identifier TEXTURE;
private final int u;
private final int v;
private final int width;
private final int height;
```

| Field | Type | Description |
|-------|------|-------------|
| `SCHEMATIC_TYPE_FILE` | `GitmaticaIcons` | Badge for LVC tracking overlays in schematic lists; cell `(18, 1)`, 12×12. |
| `UNDO` | `GitmaticaIcons` | Undo-style glyph on the commit-history delete-latest-version button; cell `(1, 35)`, 16×16. |
| `ARROW_RIGHT` | `GitmaticaIcons` | Collapsed change-viewer row arrow; cell `(18, 35)`, 16×16. |
| `DETACHED_HEAD` | `GitmaticaIcons` | Detached-HEAD marker in the branch dropdown; cell `(18, 52)`, 16×16. |
| `CHECK` | `GitmaticaIcons` | Checked-out branch marker; cell `(1, 69)`, 16×16. |
| `BRANCH` | `GitmaticaIcons` | Generic branch glyph; cell `(1, 86)`, 16×16. |
| `TEXTURE_WIDTH` | `int` | `100`, the atlas width in source pixels. |
| `TEXTURE_HEIGHT` | `int` | `103`, the atlas height in source pixels. |
| `TEXTURE` | `Identifier` | `gitmatica:textures/gui/gitmatica_widgets.png`, shared by every constant. |
| `u` | `int` | Source-cell left edge, used for the U range. |
| `v` | `int` | Source-cell top edge, used for the V range. |
| `width` | `int` | Source-cell width; the default draw width and the UV width. |
| `height` | `int` | Source-cell height; the default draw height and the UV height. |

---

## 5. Constructor

```java
GitmaticaIcons(int u, int v, int width, int height)
```

Assigns the four arguments to the final fields in declaration order. There is no validation that the cell lies inside the 100×103 atlas. The constant declarations are the only call sites, so every new icon must declare its cell explicitly.

---

## 6. `getWidth()`

```java
public int getWidth()
```

Returns the constant's `width`, which is both the source-cell width and the natural draw width. Widgets that size themselves from `IGuiIcon.getWidth()` therefore reserve exactly the cell width.

---

## 7. `getHeight()`

```java
public int getHeight()
```

Returns the constant's `height`; the natural draw height and source-cell height.

---

## 8. `getU()`

```java
public int getU()
```

Returns the source-pixel U offset of the cell, exposed so external `IGuiIcon` consumers can sample the atlas without calling `renderAt`.

---

## 9. `getV()`

```java
public int getV()
```

Returns the source-pixel V offset of the cell.

---

## 10. `getTexture()`

```java
public Identifier getTexture()
```

Returns the single static `TEXTURE` identifier. All constants share one atlas, so switching between icons never changes the bound texture.

---

## 11. `renderAt()`

```java
public void renderAt(GuiContext context, int x, int y, float zLevel, boolean enabled, boolean selected)
```

A thin `IGuiIcon` adapter that calls `renderScaledAt(context, x, y, this.width, this.height)`. The `zLevel`, `enabled`, and `selected` parameters are accepted for interface compatibility but ignored; the atlas has no pressed/highlighted variants, and callers such as the schematic mixins pass `false, false` plus the widget's own `zLevel`. Because the natural size is used, the drawn cell is never stretched by this method.

---

## 12. `renderScaledAt()`

```java
public void renderScaledAt(GuiContext context, int x, int y, int width, int height)
```

The only method that touches the render pipeline:

1. `Pair<GpuTextureView, GpuSampler> texture = context.bindTexture(TEXTURE)`; if the result is `null` the method returns without queuing anything, so a missing atlas produces an empty draw rather than an exception.
2. Computes `uScale = 1.0F / TEXTURE_WIDTH` and `vScale = 1.0F / TEXTURE_HEIGHT`.
3. Queues `new MaLiLibTexturedGuiElement(...)` with `RenderPipelines.GUI_TEXTURED`, `context.setupTexture(texture)`, `new Matrix3x2f(context.pose())`, the destination rectangle from `(x, y)` to `(x + width, y + height)`, the UV rectangle from `(this.u, this.v)` to `(this.u + this.width, this.v + this.height)` scaled by the atlas factors, tint colour `-1` (full white), and `context.peekLastScissor()`.

The UV range always comes from the constant's own cell, while `width`/`height` control only the destination size. All cells are square, so callers that pass a square destination keep the art undistorted. There is no nine-slice or tiling behavior; a larger destination simply stretches the single cell.
