# LvcGuiTextFields

> **Software Detailed Documentation:** [LvcGuiTextFields_SDD.md](./LvcGuiTextFields_SDD.md)  
> **Source File:** [LvcGuiTextFields.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/util/LvcGuiTextFields.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcGuiTextFields (Constructor)](#lvcguitextfields-constructor)
- [setPosition](#setposition)
- [refreshTextPosition](#refreshtextposition)
- [See Also](#see-also)


## Usage

`LvcGuiTextFields` is the shared helper for repositioning malilib `GuiTextFieldGeneric` widgets. Dialog `layoutDialog` methods and widget `setPosition` overrides call `setPosition` after computing their layout coordinates, and `refreshTextPosition` is available when code has already changed the widget's x/y directly. The helper exists because malilib's text field shadows the vanilla edit-box position, so moving the widget does not automatically move the rendered text and caret; callers must go through `setPosition` (or call the refresh afterwards) to keep them aligned, and all calls happen on the client thread while a screen is being laid out.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGuiTextFields.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/util/LvcGuiTextFields.java
skinparam packageStyle rectangle

rectangle "LvcGuiTextFields.java" <<FileLevel>> as file_LvcGuiTextFields {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGuiTextFields {
    component "LvcGuiTextFields.java::<b>LvcGuiTextFields()</b>" <<FunctionLevel>> as m_1
    component "LvcGuiTextFields.java::<b>refreshTextPosition()</b>" <<FunctionLevel>> as m_2
    component "LvcGuiTextFields.java::<b>setPosition()</b>" <<FunctionLevel>> as m_3
  }
}

m_3 --> m_2
@enduml
```

PlantUML sources: [light theme](LvcGuiTextFields_decomposition_light.puml) · [dark theme](LvcGuiTextFields_decomposition_dark.puml)

---

## LvcGuiTextFields (Constructor)

### Signature
```java
private LvcGuiTextFields()
```

### Description
Private no-op constructor that keeps this static utility class non-instantiable.

### Parameters
None.

### Returns
`LvcGuiTextFields` instance.

---

## setPosition

### Signature
```java
public static void setPosition(GuiTextFieldGeneric field, int x, int y)
```

### Description
Null-checks `field`, assigns the new widget origin with `field.setX(x)` and `field.setY(y)`, and then calls `refreshTextPosition` so the vanilla text and caret positions are recalculated for the new origin. Without the refresh the text and caret would keep drawing from the old origin even though the field's reported bounds moved.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `field` | `GuiTextFieldGeneric` | Text field to move; non-null. |
| `x` | `int` | New X position of the field, in screen coordinates. |
| `y` | `int` | New Y position of the field, in screen coordinates. |

### Returns
`void`

---

## refreshTextPosition

### Signature
```java
public static void refreshTextPosition(GuiTextFieldGeneric field)
```

### Description
Null-checks `field` and reassigns its current border state with `field.setBordered(field.isBordered())`. The value does not change, but the setter call makes malilib and vanilla recompute the text and caret caches against the field's current x/y; the same-value setter is the workaround for the shadowed position fields.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `field` | `GuiTextFieldGeneric` | Text field whose caches should be refreshed; non-null. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcGuiTextFields_SDD.md](./LvcGuiTextFields_SDD.md)
