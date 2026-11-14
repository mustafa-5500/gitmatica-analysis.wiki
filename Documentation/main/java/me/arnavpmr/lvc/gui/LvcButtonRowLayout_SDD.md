# LvcButtonRowLayout — Software Detailed Design

> **API Documentation:** [LvcButtonRowLayout.md](./LvcButtonRowLayout.md)  
> **Source File:** [LvcButtonRowLayout.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcButtonRowLayout.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `next()`](#6-next)


## Usage

The dialogs create a `LvcButtonRowLayout` inside `initGui`, immediately consume it to build their button row, and drop the reference; a re-initialization builds a fresh instance rather than reusing the old cursor. It only computes positions and constructs `ButtonGeneric`s  -  registration with the screen, listeners, and rendering all stay with the caller. There is no repository access, scheduling, or shared state, so it runs entirely on the client thread as part of screen layout.

---

## 1. Overview

Each small dialog would otherwise repeat the same three-line width calculation: measure the translated label with `getStringWidth`, clamp the result to a minimum so short labels remain clickable, and advance an X cursor by width plus gap. `LvcButtonRowLayout` captures that pattern once, parameterised by the row geometry and the dialog's own measuring function, so the five dialog callers (`GuiLvcDeleteVersionDialog`, `GuiLvcMergeConflictDialog`, `GuiLvcNoticeDialog`, `GuiLvcRecoveryDialog`, `GuiLvcWarningConfirmDialog`) lay out their OK/CANCEL/choice buttons consistently.

The object is intentionally stateful but short-lived: `nextX` is the only mutable field, and each `next` call advances it monotonically. There is no wrapping, centring, or right-alignment support, and the helper never checks whether the accumulated row still fits inside the dialog, so callers choose the minimum width and padding that keep their longest label inside the panel.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcButtonRowLayout.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcButtonRowLayout.java
skinparam packageStyle rectangle

rectangle "LvcButtonRowLayout.java" <<FileLevel>> as file_LvcButtonRowLayout {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcButtonRowLayout {
    component "LvcButtonRowLayout.java::<b>next()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcButtonRowLayout_decomposition_light.puml) · [dark theme](LvcButtonRowLayout_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.function.ToIntFunction;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
```

- `java.util.function.ToIntFunction`  -  the injected label-width measurement (`String` to `int`).
- `ButtonGeneric` (malilib)  -  the concrete widget constructed by `next`.

No Minecraft or Gitmatica imports are needed; the class only performs integer arithmetic and widget construction.

---

## 3. Class Declaration

```java
final class LvcButtonRowLayout
{
```

Package-private and `final`: a GUI-package-only helper that is not meant to be subclassed or exposed outside `me.arnavpmr.lvc.gui`. It implements no interface and overrides nothing.

---

## 4. Instance Fields

```java
private final int y;
private final int height;
private final int gap;
private final int minimumWidth;
private final int textPadding;
private final ToIntFunction<String> textWidth;
private int nextX;
```

| Field | Type | Description |
|-------|------|-------------|
| `y` | `int` | Top edge used for every button; immutable after construction. |
| `height` | `int` | Button height used for every button; immutable. |
| `gap` | `int` | Spacing added after each button when the cursor advances. |
| `minimumWidth` | `int` | Floor applied to each computed width. |
| `textPadding` | `int` | Constant added to the measured label width. |
| `textWidth` | `ToIntFunction<String>` | Caller-supplied measurement function, invoked once per `next`. |
| `nextX` | `int` | Mutable cursor; starts at the constructor's `x` and only increases. |

`nextX` is the sole mutable field, which is why a layout instance works for exactly one left-to-right pass. All other fields are `final` and set once in the constructor.

---

## 5. Constructor

```java
LvcButtonRowLayout(int x, int y, int height, int gap, int minimumWidth, int textPadding,
                   ToIntFunction<String> textWidth)
```

Assigns `nextX` from `x` and copies the six geometry/measurement arguments into their fields in declaration order. There is no validation: a negative `gap` makes buttons overlap, a negative `minimumWidth` is effectively ignored by the `Math.max`, and a null `textWidth` defers failure to the first `next` call. No widget is created and no screen state is touched.

---

## 6. `next()`

```java
ButtonGeneric next(String label)
```

Measures the label through `textWidth.applyAsInt(label)`, adds `textPadding`, and takes the larger of that and `minimumWidth` as the button width. It constructs `new ButtonGeneric(nextX, y, width, height, label)`, then advances `nextX` by `width + gap` so the following call starts after the gap. The widget is returned unregistered; the caller adds it to the screen and supplies its action listener, and no reference to the layout is retained by the button.
