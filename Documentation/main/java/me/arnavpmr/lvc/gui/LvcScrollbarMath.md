# LvcScrollbarMath

> **Software Detailed Documentation:** [LvcScrollbarMath_SDD.md](./LvcScrollbarMath_SDD.md)  
> **Source File:** [LvcScrollbarMath.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcScrollbarMath.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcScrollbarMath (Constructor)](#lvcscrollbarmath-constructor)
- [offsetFromMouseY](#offsetfrommousey)
- [See Also](#see-also)


## Usage

`LvcScrollbarMath` is a package-private static helper that converts a mouse Y coordinate over a vertical scrollbar into a scroll offset, which is the calculation needed while dragging a thumb. It takes the track geometry and the track's maximum scroll value and returns the offset whose thumb position centres on the cursor's fraction of the free travel. The same clamp-and-round formula is currently inlined (with slightly different track insets) in [`WidgetLvcProjectRepositoryBrowser`](./widgets/WidgetLvcProjectRepositoryBrowser.md) and [`WidgetLvcSearchableListDropdown`](./widgets/WidgetLvcSearchableListDropdown.md), and no class in the current tree calls `LvcScrollbarMath`; it is the shared extraction point for that logic. The class is never instantiated.

---

## Decomposition Diagram

Function-level call decomposition for `LvcScrollbarMath.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcScrollbarMath.java
skinparam packageStyle rectangle

rectangle "LvcScrollbarMath.java" <<FileLevel>> as file_LvcScrollbarMath {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcScrollbarMath {
    component "LvcScrollbarMath.java::<b>LvcScrollbarMath()</b>" <<FunctionLevel>> as m_1
    component "LvcScrollbarMath.java::<b>offsetFromMouseY()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "clamp()" as ext_1

m_2 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcScrollbarMath_decomposition_light.puml) · [dark theme](LvcScrollbarMath_decomposition_dark.puml)

---

## LvcScrollbarMath (Constructor)

### Signature
```java
private LvcScrollbarMath()
```

### Description
Private no-op constructor that prevents instantiation of this constants-free utility class.

### Parameters
None.

### Returns
`LvcScrollbarMath` instance.

---

## offsetFromMouseY

### Signature
```java
static int offsetFromMouseY(int mouseY, int trackY, int trackHeight, int thumbHeight, int maxScroll)
```

### Description
Computes `travel = trackHeight - thumbHeight` and returns `0` when `maxScroll <= 0` or `travel <= 0`, so a disabled or too-small scrollbar cannot divide by zero. Otherwise it clamps `mouseY - trackY - thumbHeight / 2` to `[0, travel]`, so the thumb's centre follows the cursor and dragging beyond either end saturates, and scales the result with `Math.round(relativeY * maxScroll / (float) travel)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseY` | `int` | Cursor Y in GUI pixels, relative to the screen. |
| `trackY` | `int` | Top edge of the scrollbar track. |
| `trackHeight` | `int` | Full track height; must exceed `thumbHeight` for any scrolling. |
| `thumbHeight` | `int` | Height of the draggable thumb; halved (integer division) to centre it on the cursor. |
| `maxScroll` | `int` | Maximum scroll offset; `0` or less disables the mapping. |

### Returns
`int`  -  scroll offset in `[0, maxScroll]`, or `0` when there is no scrollable travel.

---

## See Also

- **Software Detailed Design:** [LvcScrollbarMath_SDD.md](./LvcScrollbarMath_SDD.md)
