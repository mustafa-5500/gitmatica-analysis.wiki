# LvcButtonRowLayout

> **Software Detailed Documentation:** [LvcButtonRowLayout_SDD.md](./LvcButtonRowLayout_SDD.md)  
> **Source File:** [LvcButtonRowLayout.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcButtonRowLayout.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcButtonRowLayout (Constructor)](#lvcbuttonrowlayout-constructor)
- [next](#next)
- [See Also](#see-also)


## Usage

`LvcButtonRowLayout` places a left-to-right row of `ButtonGeneric`s whose widths follow their localized labels, with a floor so short labels still produce a clickable button. A dialog creates it in `initGui` with its left padding, button-row Y, button height, gap, minimum width, text padding, and a text-measuring function (the dialogs pass their own `this::getStringWidth`), then calls `next(label)` once per button and adds each returned widget with `addButton`. Current callers are `GuiLvcDeleteVersionDialog`, [`GuiLvcMergeConflictDialog`](./GuiLvcMergeConflictDialog.md), [`GuiLvcNoticeDialog`](./GuiLvcNoticeDialog.md), [`GuiLvcRecoveryDialog`](./GuiLvcRecoveryDialog.md), and [`GuiLvcWarningConfirmDialog`](./GuiLvcWarningConfirmDialog.md). The instance is single-use per layout pass: it keeps a mutable cursor and never wraps, so buttons run past the dialog edge if their total width exceeds the space.

---

## Decomposition Diagram

Function-level call decomposition for `LvcButtonRowLayout.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `y` (`int`)  -  Common top edge for every button in the row; copied from the constructor.
- `height` (`int`)  -  Common button height; copied from the constructor.
- `gap` (`int`)  -  Horizontal pixels inserted after each button; copied from the constructor.
- `minimumWidth` (`int`)  -  Lower bound applied to every computed button width.
- `textPadding` (`int`)  -  Pixels added to the measured label width before the minimum-width clamp.
- `textWidth` (`ToIntFunction<String>`)  -  Label measurement function supplied by the dialog; must be non-null and is called once per `next`.
- `nextX` (`int`)  -  Mutable cursor holding the left edge of the next button; starts at the constructor's `x` and advances by `width + gap` on each `next` call.

---

## LvcButtonRowLayout (Constructor)

### Signature
```java
LvcButtonRowLayout(int x, int y, int height, int gap, int minimumWidth, int textPadding,
                   ToIntFunction<String> textWidth)
```

### Description
Stores the geometry and measurement function, and initializes `nextX` to `x`, the left edge of the first button. No values are validated and no widget is created, so the caller controls layout entirely through the arguments.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge of the first button, in GUI pixels. |
| `y` | `int` | Top edge shared by all buttons in the row. |
| `height` | `int` | Height shared by all buttons in the row. |
| `gap` | `int` | Horizontal spacing after each button. |
| `minimumWidth` | `int` | Smallest allowed button width, regardless of label size. |
| `textPadding` | `int` | Added to the measured label width to obtain the unclamped width. |
| `textWidth` | `ToIntFunction<String>` | Measures a label's rendered width; typically the dialog's `getStringWidth`. |

### Returns
`LvcButtonRowLayout` instance.

---

## next

### Signature
```java
ButtonGeneric next(String label)
```

### Description
Computes `Math.max(minimumWidth, textWidth.applyAsInt(label) + textPadding)` and creates a `ButtonGeneric` at `(nextX, y)` with that width and the row height. It then advances `nextX` by `width + gap`, so repeated calls lay buttons out contiguously from left to right. The returned widget is not registered with any screen; the caller must add it via `addButton`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `label` | `String` | Already-translated button text; both measured and displayed verbatim. |

### Returns
`ButtonGeneric`  -  a new button positioned at the current cursor.

---

## See Also

- **Software Detailed Design:** [LvcButtonRowLayout_SDD.md](./LvcButtonRowLayout_SDD.md)
