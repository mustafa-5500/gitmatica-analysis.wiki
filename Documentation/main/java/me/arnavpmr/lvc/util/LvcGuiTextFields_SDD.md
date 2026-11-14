# LvcGuiTextFields — Software Detailed Design

> **API Documentation:** [LvcGuiTextFields.md](./LvcGuiTextFields.md)  
> **Source File:** [LvcGuiTextFields.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/util/LvcGuiTextFields.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `setPosition()`](#5-setposition)
- [6. `refreshTextPosition()`](#6-refreshtextposition)


## Usage

The helper is used while screens and widgets are laid out: the `layoutDialog` methods of `GuiLvcTextInputDialog` and `GuiLvcCommitMessageDialog`, and the `setPosition` overrides of `WidgetLvcBlockPosEditor` and `WidgetLvcSearchableListDropdown`, all call `setPosition` once their layout arithmetic has produced coordinates. Everything runs on the client thread during screen layout, and `LvcGuiTextFields` itself has no lifecycle or state  -  it only sequences calls on the widget it is given. The caller must already have created the `GuiTextFieldGeneric` and must call this helper instead of assigning `x`/`y` directly.

---

## 1. Overview

malilib's `GuiTextFieldGeneric` shadows the vanilla edit box's position fields, so changing the widget origin with `setX`/`setY` updates the widget bounds while the vanilla text and caret caches keep the old base position. The symptom is a field that reports a new location but renders its text offset from the box. `LvcGuiTextFields` centralizes the two-step fix: move the widget, then force the vanilla caches to re-evaluate by re-applying the field's current border state.

The workaround deliberately makes a no-op state write  -  `field.setBordered(field.isBordered())`  -  because the setter is the path that recalculates the vanilla caches, and the value change itself is irrelevant. Keeping both steps in one place means a future malilib or Minecraft change only has to be fixed here, and call sites cannot accidentally use only half of the pattern.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGuiTextFields.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.util;
```

```java
import java.util.Objects;

import fi.dy.masa.malilib.gui.GuiTextFieldGeneric;
```

- `java.util.Objects`  -  `requireNonNull` guards on the field argument.
- `GuiTextFieldGeneric`  -  the malilib text-field type whose `setX`, `setY`, `setBordered`, and `isBordered` methods this class sequences.

---

## 3. Class Declaration

```java
public final class LvcGuiTextFields
{
```

`final` with a private constructor: a static, GUI-thread-only helper with no state.

---

## 4. Constructor

```java
private LvcGuiTextFields()
```

Empty private constructor that makes the utility class non-instantiable.

---

## 5. `setPosition()`

```java
public static void setPosition(GuiTextFieldGeneric field, int x, int y)
```

Null-checks the field, calls `setX(x)` and `setY(y)`, then delegates to `refreshTextPosition(field)`. The ordering matters: the refresh reads the position via the just-updated shadowed fields, so reversing the calls would refresh the old origin. The method returns after the refresh and performs no other layout work  -  it does not resize the field, adjust its height, or re-register it with the screen.

---

## 6. `refreshTextPosition()`

```java
public static void refreshTextPosition(GuiTextFieldGeneric field)
```

Null-checks the field and issues `field.setBordered(field.isBordered())`, a same-value call whose only purpose is to trigger the vanilla text and caret position recalculation that direct `x`/`y` writes miss. It is public because callers that change the position by other means still need the same fix. The method never changes the visible border state and throws only when `field` is `null`.
