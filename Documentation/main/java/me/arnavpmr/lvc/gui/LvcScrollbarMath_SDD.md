# LvcScrollbarMath — Software Detailed Design

> **API Documentation:** [LvcScrollbarMath.md](./LvcScrollbarMath.md)  
> **Source File:** [LvcScrollbarMath.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcScrollbarMath.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `offsetFromMouseY()`](#5-offsetfrommousey)


## Usage

The method is pure arithmetic over integers, so it can be called from any mouse-drag callback on the client thread without state or synchronization. Callers are expected to derive `trackY`, `trackHeight`, `thumbHeight`, and `maxScroll` from their own scrollbar widget and to apply the returned offset to that widget; the helper reads and writes nothing else. No Gitmatica class calls it at present  -  the equivalent calculation is inlined in the scrollbar drag code of `WidgetLvcProjectRepositoryBrowser` and `WidgetLvcSearchableListDropdown`  -  so it currently serves as the reference implementation of that mapping.

---

## 1. Overview

Dragging a scrollbar thumb requires mapping the cursor's Y position to an offset: the thumb must stay inside the track, its centre should sit under the cursor, and the result must be scaled by the maximum scroll value while never exceeding it. `LvcScrollbarMath` isolates that formula so it can be shared by the widgets that implement vertical scrolling, and it documents the two degenerate cases explicitly rather than letting them divide by zero  -  no scrolling needed (`maxScroll <= 0`) or a track that cannot fit the thumb (`travel <= 0`) both return `0`.

The calculation uses `Math.clamp` for the cursor position and a `float` division for the final scale, so the offset changes smoothly along the track instead of collapsing to integer steps. The helper does not render anything, does not know the scrollbar widget or the content height, and does not clamp against its own notion of the scroll range: the returned value is already within `[0, maxScroll]`, but it is the caller's job to decide when a drag is active and to store the result.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcScrollbarMath.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

No imports: the class uses only `java.lang.Math`, which is implicitly available.

The helper therefore has no Minecraft, malilib, or Gitmatica dependency beyond its package, keeping the formula easy to reason about and reusable from any widget.

---

## 3. Class Declaration

```java
final class LvcScrollbarMath
{
```

Package-private and `final`, with no implemented interface and no inheritance beyond `Object`. All behavior lives in one `static` method; the class is a namespace, not a type users pass around.

---

## 4. Constructor

```java
private LvcScrollbarMath()
```

Empty private constructor whose only purpose is to make the utility class non-instantiable. Java would otherwise supply a public default constructor, which would suggest that instances carry state that they do not.

---

## 5. `offsetFromMouseY()`

```java
static int offsetFromMouseY(int mouseY, int trackY, int trackHeight, int thumbHeight, int maxScroll)
```

First computes the free travel as `trackHeight - thumbHeight` and returns `0` when `maxScroll <= 0` or `travel <= 0`. It then evaluates `Math.clamp(mouseY - trackY - thumbHeight / 2, 0, travel)`: subtracting `trackY` makes the position track-relative, subtracting half the thumb height centres the thumb on the cursor (integer division truncates), and the clamp saturates the thumb at both ends. Finally it scales the clamped position by `maxScroll / (float) travel` and rounds to the nearest integer, so the result is a whole offset in `[0, maxScroll]` without integer-division truncation of the ratio.
