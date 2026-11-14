# GitmaticaIcons

> **Software Detailed Documentation:** [GitmaticaIcons_SDD.md](./GitmaticaIcons_SDD.md)  
> **Source File:** [GitmaticaIcons.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GitmaticaIcons.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GitmaticaIcons (Constructor)](#gitmaticaicons-constructor)
- [getWidth](#getwidth)
- [getHeight](#getheight)
- [getU](#getu)
- [getV](#getv)
- [getTexture](#gettexture)
- [renderAt](#renderat)
- [renderScaledAt](#renderscaledat)
- [See Also](#see-also)


## Usage

`GitmaticaIcons` is the enum of Gitmatica-owned GUI sprites, all sampled from the single atlas `gitmatica:textures/gui/gitmatica_widgets.png` (100×103 pixels). Gitmatica widgets and mixins reference constants directly — for example the schematic-entry and schematic-placement mixins draw `SCHEMATIC_TYPE_FILE`, the commit-history row draws `UNDO`, and the branch dropdown uses `BRANCH`/`CHECK`/`DETACHED_HEAD`. Callers either use the `IGuiIcon` contract through `renderAt` (natural size) or `renderScaledAt` to fit a specific box; the enum is initialized at class-load and the constructor is not callable from outside.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaIcons.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `SCHEMATIC_TYPE_FILE` (`GitmaticaIcons`)  -  Atlas cell `(18, 1, 12, 12)`; the file-type badge that marks LVC tracking overlays in Litematica schematic rows.
- `UNDO` (`GitmaticaIcons`)  -  Atlas cell `(1, 35, 16, 16)`; undo-style glyph drawn on the commit-history row's "delete latest version" button.
- `ARROW_RIGHT` (`GitmaticaIcons`)  -  Atlas cell `(18, 35, 16, 16)`; collapsed-row arrow in the change viewer, paired with Litematica's `Icons.ARROW_DOWN`.
- `DETACHED_HEAD` (`GitmaticaIcons`)  -  Atlas cell `(18, 52, 16, 16)`; detached-HEAD badge for the branch dropdown's closed label.
- `CHECK` (`GitmaticaIcons`)  -  Atlas cell `(1, 69, 16, 16)`; check mark identifying the branch that is currently checked out.
- `BRANCH` (`GitmaticaIcons`)  -  Atlas cell `(1, 86, 16, 16)`; generic branch glyph used for rows that are not the HEAD branch.
- `TEXTURE_WIDTH` (`int`)  -  `100`; source-atlas width used to normalize U coordinates in `renderScaledAt`.
- `TEXTURE_HEIGHT` (`int`)  -  `103`; source-atlas height used to normalize V coordinates.
- `TEXTURE` (`Identifier`)  -  `Identifier.fromNamespaceAndPath(LvcReference.MOD_ID, "textures/gui/gitmatica_widgets.png")`, the texture bound by every render call.
- `u` (`int`)  -  Left edge of the constant's cell in the atlas, in source pixels.
- `v` (`int`)  -  Top edge of the constant's cell in the atlas, in source pixels.
- `width` (`int`)  -  Source cell width in pixels; also the UV width sampled by `renderScaledAt`.
- `height` (`int`)  -  Source cell height in pixels; also the UV height sampled by `renderScaledAt`.

---

## GitmaticaIcons (Constructor)

### Signature
```java
GitmaticaIcons(int u, int v, int width, int height)
```

### Description
Enum constructor (implicitly private) that stores the four atlas coordinates on the constant. It performs no bounds check against `TEXTURE_WIDTH`/`TEXTURE_HEIGHT`; the constant declarations are the only call sites.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `u` | `int` | Left edge of the cell in the atlas. |
| `v` | `int` | Top edge of the cell in the atlas. |
| `width` | `int` | Cell width in source pixels. |
| `height` | `int` | Cell height in source pixels. |

### Returns
`GitmaticaIcons` instance.

---

## getWidth

### Signature
```java
public int getWidth()
```

### Description
Returns the constant's declared source width, as required by `IGuiIcon`; `renderAt` uses it as the default draw width.

### Parameters
None.

### Returns
`int`  -  source cell width in pixels.

---

## getHeight

### Signature
```java
public int getHeight()
```

### Description
Returns the constant's declared source height; `renderAt` uses it as the default draw height.

### Parameters
None.

### Returns
`int`  -  source cell height in pixels.

---

## getU

### Signature
```java
public int getU()
```

### Description
Returns the constant's atlas U coordinate, exposed through `IGuiIcon` for callers that draw the texture themselves.

### Parameters
None.

### Returns
`int`  -  source-pixel U offset.

---

## getV

### Signature
```java
public int getV()
```

### Description
Returns the constant's atlas V coordinate, exposed through `IGuiIcon`.

### Parameters
None.

### Returns
`int`  -  source-pixel V offset.

---

## getTexture

### Signature
```java
public Identifier getTexture()
```

### Description
Returns the shared `TEXTURE` identifier for `gitmatica_widgets.png`; every constant resolves to the same atlas.

### Parameters
None.

### Returns
`Identifier`  -  the Gitmatica widget-atlas texture.

---

## renderAt

### Signature
```java
public void renderAt(GuiContext context, int x, int y, float zLevel, boolean enabled, boolean selected)
```

### Description
Draws the icon at `(x, y)` in its declared size by delegating to `renderScaledAt(context, x, y, this.width, this.height)`. The `zLevel`, `enabled`, and `selected` arguments required by `IGuiIcon` are ignored: this icon set has no hover, disabled, or selected variants.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `context` | `GuiContext` | Active render context; provides texture binding, pose, and scissor. |
| `x` | `int` | Left edge in GUI coordinates. |
| `y` | `int` | Top edge in GUI coordinates. |
| `zLevel` | `float` | Ignored. |
| `enabled` | `boolean` | Ignored. |
| `selected` | `boolean` | Ignored. |

### Returns
`void`

---

## renderScaledAt

### Signature
```java
public void renderScaledAt(GuiContext context, int x, int y, int width, int height)
```

### Description
Binds `TEXTURE` with `context.bindTexture(TEXTURE)` and returns without drawing when the binding is `null` (the atlas is not available yet). It computes `uScale = 1.0F / TEXTURE_WIDTH` and `vScale = 1.0F / TEXTURE_HEIGHT`, then adds a `MaLiLibTexturedGuiElement` to the context with the `RenderPipelines.GUI_TEXTURED` pipeline, `context.setupTexture(texture)`, a `Matrix3x2f` copy of `context.pose()`, the destination rectangle `x`/`y` to `x + width`/`y + height`, the UV rectangle from `(u, v)` to `(u + this.width, v + this.height)` scaled by the atlas factors, full-white tint `-1`, and `context.peekLastScissor()`. The source cell's own dimensions define the UV extent while the `width`/`height` arguments define the on-screen size.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `context` | `GuiContext` | Render context that receives the element. |
| `x` | `int` | Left edge of the destination rectangle. |
| `y` | `int` | Top edge of the destination rectangle. |
| `width` | `int` | Destination width in GUI pixels. |
| `height` | `int` | Destination height in GUI pixels. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GitmaticaIcons_SDD.md](./GitmaticaIcons_SDD.md)
- **Related:** [`GitmaticaButtonIcons`](./GitmaticaButtonIcons.md), [`WidgetLvcCommitHistoryEntry`](./widgets/WidgetLvcCommitHistoryEntry.md), [`WidgetLvcBranchDropdown`](./widgets/WidgetLvcBranchDropdown.md), [`LvcReference`](../LvcReference.md)
