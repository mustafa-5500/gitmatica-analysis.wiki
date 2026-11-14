# GitmaticaButtonIcons

> **Software Detailed Documentation:** [GitmaticaButtonIcons_SDD.md](./GitmaticaButtonIcons_SDD.md)  
> **Source File:** [GitmaticaButtonIcons.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GitmaticaButtonIcons.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GitmaticaButtonIcons (Constructor)](#gitmaticabuttonicons-constructor)
- [getWidth](#getwidth)
- [getHeight](#getheight)
- [getU](#getu)
- [getV](#getv)
- [getTexture](#gettexture)
- [renderAt](#renderat)
- [See Also](#see-also)


## Usage

`GitmaticaButtonIcons` is the enum of Gitmatica-owned button sprites and the project's implementation of malilib's `IGuiIcon`. Its only constant, `FOLDER`, is passed to the `ButtonGeneric` that `MixinGuiMainMenu` adds to Litematica's main menu, where it opens [`GuiLvcProjectBrowser`](./GuiLvcProjectBrowser.md); any malilib button that accepts an `IGuiIcon` can use the same constant. The enum is never instantiated by mod code: the constants are created once at class initialization, they are immutable, and `renderAt` must be called from the render thread with an active `GuiContext`.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaButtonIcons.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GitmaticaButtonIcons.java
skinparam packageStyle rectangle

rectangle "GitmaticaButtonIcons.java" <<FileLevel>> as file_GitmaticaButtonIcons {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaButtonIcons {
    component "GitmaticaButtonIcons.java::<b>getHeight()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaButtonIcons.java::<b>getTexture()</b>" <<FunctionLevel>> as m_2
    component "GitmaticaButtonIcons.java::<b>getU()</b>" <<FunctionLevel>> as m_3
    component "GitmaticaButtonIcons.java::<b>getV()</b>" <<FunctionLevel>> as m_4
    component "GitmaticaButtonIcons.java::<b>getWidth()</b>" <<FunctionLevel>> as m_5
    component "GitmaticaButtonIcons.java::<b>renderAt()</b>" <<FunctionLevel>> as m_6
  }
}

@enduml
```

PlantUML sources: [light theme](GitmaticaButtonIcons_decomposition_light.puml) · [dark theme](GitmaticaButtonIcons_decomposition_dark.puml)

---

## Fields

- `FOLDER` (`GitmaticaButtonIcons`)  -  Folder glyph for "open the LVC project browser"; constructed with `u = 0`, `v = 0`, `width = 14`, `height = 14`, i.e. the first 14x14 cell of the sheet.
- `TEXTURE` (`Identifier`)  -  `Identifier.fromNamespaceAndPath(LvcReference.MOD_ID, "textures/gui/gitmatica_buttons.png")`, which resolves to `gitmatica:textures/gui/gitmatica_buttons.png`; static and shared by every constant.
- `u` (`int`)  -  Column offset of the disabled/unselected frame in the sheet; `0` for `FOLDER`.
- `v` (`int`)  -  Row offset of the constant's frames; `0` for `FOLDER`.
- `width` (`int`)  -  Frame width in pixels, and the per-state column step used by `renderAt`; `14` for `FOLDER`.
- `height` (`int`)  -  Frame height in pixels; `14` for `FOLDER`.

---

## GitmaticaButtonIcons (Constructor)

### Signature
```java
GitmaticaButtonIcons(int u, int v, int width, int height)
```

### Description
Enum constructor, implicitly private and called only by the constant declarations, storing the four frame coordinates. It performs no validation, so a constant may declare a zero or negative size and would then render an empty or inverted rectangle.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `u` | `int` | Column offset of the disabled/unselected frame in `TEXTURE`. |
| `v` | `int` | Row offset of the constant's frames in `TEXTURE`. |
| `width` | `int` | Frame width, also the step added per state in `renderAt`. |
| `height` | `int` | Frame height. |

### Returns
`GitmaticaButtonIcons` instance.

---

## getWidth

### Signature
```java
public int getWidth()
```

### Description
Returns the stored frame width; malilib uses it to size and centre the icon inside a button.

### Parameters
None.

### Returns
`int`  -  the constant's `width` (`14` for `FOLDER`).

---

## getHeight

### Signature
```java
public int getHeight()
```

### Description
Returns the stored frame height; malilib uses it for vertical placement inside the button.

### Parameters
None.

### Returns
`int`  -  the constant's `height` (`14` for `FOLDER`).

---

## getU

### Signature
```java
public int getU()
```

### Description
Returns the base column offset stored at construction, i.e. the disabled/unselected frame. It does not account for the `enabled`/`selected` state; `renderAt` performs that adjustment.

### Parameters
None.

### Returns
`int`  -  the constant's `u` (`0` for `FOLDER`).

---

## getV

### Signature
```java
public int getV()
```

### Description
Returns the row offset stored at construction, shared by every state of the constant.

### Parameters
None.

### Returns
`int`  -  the constant's `v` (`0` for `FOLDER`).

---

## getTexture

### Signature
```java
public Identifier getTexture()
```

### Description
Returns the shared static sheet identifier `TEXTURE`; the element is addressed by the standard `gitmatica` namespace and the path `textures/gui/gitmatica_buttons.png`.

### Parameters
None.

### Returns
`Identifier`  -  the texture of the icon sheet; never `null`.

---

## renderAt

### Signature
```java
public void renderAt(GuiContext context, int x, int y, float zLevel, boolean enabled, boolean selected)
```

### Description
Selects the frame and draws it. It starts from `u = this.u`, adds `this.width` when `enabled` is `true` and adds `this.width` again when `selected` is `true`, so the sheet is read as four columns per icon: disabled/unselected, enabled/unselected, disabled/selected and enabled/selected. The frame is then drawn with `RenderUtils.drawTexturedRect(context, TEXTURE, x, y, u, this.v, this.width, this.height, zLevel)`, which also handles the depth state. The method changes no render state of its own and ignores malilib hover behaviour beyond the two flags.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `context` | `GuiContext` | Render context handed to `RenderUtils.drawTexturedRect`. |
| `x` | `int` | Left edge of the icon in GUI coordinates. |
| `y` | `int` | Top edge of the icon in GUI coordinates. |
| `zLevel` | `float` | Depth passed through to the textured-rectangle draw. |
| `enabled` | `boolean` | When `true`, advances one frame to the enabled column. |
| `selected` | `boolean` | When `true`, advances one frame to the selected column; combined with `enabled` it selects the fourth column. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GitmaticaButtonIcons_SDD.md](./GitmaticaButtonIcons_SDD.md)
