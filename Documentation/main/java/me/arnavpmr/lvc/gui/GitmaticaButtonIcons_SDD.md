# GitmaticaButtonIcons — Software Detailed Design

> **API Documentation:** [GitmaticaButtonIcons.md](./GitmaticaButtonIcons.md)  
> **Source File:** [GitmaticaButtonIcons.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GitmaticaButtonIcons.java)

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


## Usage

The enum is consumed by malilib's button rendering through the `IGuiIcon` interface. `MixinGuiMainMenu` uses the single `FOLDER` constant when it appends the project-browser button to Litematica's main menu, so pressing that button opens [`GuiLvcProjectBrowser`](./GuiLvcProjectBrowser.md). The constants are immutable singletons initialised once by the class loader; `renderAt` runs on the render thread during the button's draw pass, and the texture identifier is resolved at class-initialization time, so a missing image shows as a missing-texture placeholder rather than failing at construction.

---

## 1. Overview

`GitmaticaButtonIcons` gives Gitmatica a small, typed icon set that malilib buttons can consume without Gitmatica borrowing Litematica's icons. Each constant records one cell of an in-house sheet (`textures/gui/gitmatica_buttons.png`) plus the frame size, and the `IGuiIcon` methods expose exactly those numbers to malilib's `ButtonGeneric`. The enum owns no mutable state and no resources beyond the static `Identifier`.

The sheet layout convention is encoded in `renderAt`: for a given constant, the four horizontally adjacent frames of width `width` at row `v` are disabled/unselected, enabled/unselected, disabled/selected and enabled/selected, in that order. Adding a new icon therefore means adding a constant whose `u` is the first column of its frame group, plus four matching frames in the sheet; `FOLDER` uses the first group (`u = 0`, `v = 0`, 14x14).

Nested types: none  -  enum constants are fields, not nested types.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaButtonIcons.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import net.minecraft.resources.Identifier;

import fi.dy.masa.malilib.gui.interfaces.IGuiIcon;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import me.arnavpmr.lvc.LvcReference;
```

- `Identifier`  -  the texture key type; `Identifier.fromNamespaceAndPath` builds the `gitmatica`-namespaced path.
- `IGuiIcon`  -  the malilib interface whose six accessors and `renderAt` this enum implements.
- `GuiContext`, `RenderUtils`  -  the render context and the textured-rectangle draw used by `renderAt`.
- `LvcReference`  -  `MOD_ID` (`"gitmatica"`) supplies the texture namespace.

---

## 3. Class Declaration

```java
public enum GitmaticaButtonIcons implements IGuiIcon
{
```

Public enum implementing malilib's `IGuiIcon`, with one constant and no other supertype beyond the implicit `Enum`. It is public because the mixin that adds the main-menu button lives in `me.arnavpmr.lvc.mixin.gui` and must reference the constant; the constructor is implicitly private, so only the constant declarations can create instances.

---

## 4. Instance Fields

```java
FOLDER(0, 0, 14, 14);

private static final Identifier TEXTURE;

private final int u;
private final int v;
private final int width;
private final int height;
```

| Field | Type | Description |
|-------|------|-------------|
| `FOLDER` | `GitmaticaButtonIcons` | The only constant: a 14x14 folder glyph at sheet origin `(0, 0)`, used on the main-menu button that opens the project browser. |
| `TEXTURE` | `Identifier` | Static, shared sheet key `gitmatica:textures/gui/gitmatica_buttons.png`, built once from `LvcReference.MOD_ID` and the literal `"textures/gui/gitmatica_buttons.png"`. |
| `u` | `int` | Base column of the constant's frame group, i.e. the disabled/unselected frame. |
| `v` | `int` | Row of the constant's frame group. |
| `width` | `int` | Frame width, also the column step between the four states. |
| `height` | `int` | Frame height. |

The four coordinate fields are `final` and read only by the enum's own methods. `TEXTURE` is not a compile-time constant: it is assigned during class initialization, after the constants have been created, and no constructor reads it, so the ordering is safe.

---

## 5. Constructor

```java
GitmaticaButtonIcons(int u, int v, int width, int height)
```

Declared without an access modifier, which for an enum means private; only the constant list can call it, once per constant during class initialization. The body copies the four arguments into the fields without range checks, trimming or defaults, so a constant may be declared with an arbitrary sprite rectangle. `FOLDER(0, 0, 14, 14)` is the sole invocation.

---

## 6. `getWidth()`

```java
public int getWidth()
```

Returns `this.width`. malilib reads it to reserve horizontal space and to centre the icon in a `ButtonGeneric`; it is also the step `renderAt` adds per state, so changing it changes both the drawn size and the assumed sheet pitch.

---

## 7. `getHeight()`

```java
public int getHeight()
```

Returns `this.height`, the frame height used by malilib for vertical centring. It is independent of `width`; no code assumes a square frame.

---

## 8. `getU()`

```java
public int getU()
```

Returns `this.u`, the disabled/unselected column. It is the raw construction value, not the state-adjusted column that `renderAt` computes, so a caller reading `getU()` for custom drawing must apply the same `enabled`/`selected` offsets itself.

---

## 9. `getV()`

```java
public int getV()
```

Returns `this.v`, the row shared by all four states of the constant.

---

## 10. `getTexture()`

```java
public Identifier getTexture()
```

Returns the static `TEXTURE`. The identifier is created with `Identifier.fromNamespaceAndPath(LvcReference.MOD_ID, "textures/gui/gitmatica_buttons.png")`, so the namespace is always `gitmatica` and the path follows the standard `textures/gui` layout. The method never allocates and never returns null.

---

## 11. `renderAt()`

```java
public void renderAt(GuiContext context, int x, int y, float zLevel, boolean enabled, boolean selected)
```

Computes the frame column `u` from the base `this.u`: it adds `this.width` once when `enabled`, and again when `selected`, producing the four-state order disabled/unselected (base), enabled/unselected (`+width`), disabled/selected (`+2 * width`) and enabled/selected (`+3 * width`). It then delegates the actual draw to `RenderUtils.drawTexturedRect(context, TEXTURE, x, y, u, this.v, this.width, this.height, zLevel)`, which binds the sheet and draws the quad. The method touches no other render state and performs no bounds check against the sheet, so a constant whose fourth column lies outside the image renders the atlas's clamped or transparent pixels rather than throwing.
