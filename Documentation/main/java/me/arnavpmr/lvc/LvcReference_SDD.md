# LvcReference — Software Detailed Design

> **API Documentation:** [LvcReference.md](./LvcReference.md)  
> **Source File:** [LvcReference.java](../../../../../../../src/main/java/me/arnavpmr/lvc/LvcReference.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)


## Usage

`LvcReference` is loaded on demand by any class that needs a mod-identifying string; it has no lifecycle beyond JVM class initialization. It is read during client startup (config handler and hotkey registration), while building screens, and when the HUD render handler is registered, always as a static field access with no locking and no tick-thread constraint. The one non-literal field, `MOD_VERSION`, pulls in [`Gitmatica`](./Gitmatica.md)'s static initializer, which resolves the version from Fabric's mod metadata.

---

## 1. Overview

`LvcReference` is the single source of truth for Gitmatica's identity strings. Keeping `MOD_ID`, `MOD_NAME`, and `MOD_VERSION` in a small, import-free class lets config code, GUI code, resource identifiers, and the Litematica integration agree on the mod's name without importing the mod initializer or repeating literals. `MOD_ID` is therefore declared once and drives the config file name (`gitmatica.json`), the config-key prefixes (`gitmatica.config.generic`, `gitmatica.config.hotkeys`), texture identifiers, Litematica's `ConfigManager` registration, and the HUD render-handler key (`gitmatica_render_handler`).

The class is stateless and non-instantiable: it exists only to turn three values into a stable public surface. It deliberately depends on nothing (no imports); its single coupling to `Gitmatica` is the `MOD_VERSION` initializer, which reads `Gitmatica.MOD_VERSION` so the version is resolved from Fabric's metadata in exactly one place.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcReference.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/LvcReference.java
skinparam packageStyle rectangle

rectangle "LvcReference.java" <<FileLevel>> as file_LvcReference {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcReference {
    component "LvcReference.java::<b>LvcReference()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcReference_decomposition_light.puml) · [dark theme](LvcReference_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

The file declares no imports; the only external type it names, `Gitmatica`, is in the same package.

---

## 3. Class Declaration

```java
public final class LvcReference
{
```

`final` and a private constructor make the class a closed namespace: it cannot be subclassed or instantiated, only read statically.

---

## 4. Instance Fields

```java
public static final String MOD_ID;
public static final String MOD_NAME;
public static final String MOD_VERSION;
```

| Field | Type | Description |
|-------|------|-------------|
| `MOD_ID` | `String` | `"gitmatica"`; compile-time constant used for config registration, config keys, config file name, texture identifiers, and handler names. |
| `MOD_NAME` | `String` | `"Gitmatica"`; compile-time constant shown as the Litematica hotkey-category name and stored in the Litematica `ModInfo`. |
| `MOD_VERSION` | `String` | Read from `Gitmatica.MOD_VERSION` during class initialization; not a compile-time constant, so it is resolved at runtime from Fabric's mod metadata. |

Because `MOD_ID` and `MOD_NAME` have constant initializers, `javac` inlines them at use sites. `MOD_VERSION` is not a constant expression: its initializer reads `Gitmatica.MOD_VERSION`, so first access initializes `LvcReference` and, transitively, `Gitmatica` if that class has not been initialized yet. That is safe here because `Gitmatica`'s own static initializer only reads the constant `MOD_ID`, not `MOD_VERSION`, so no initialization cycle touches a still-unassigned field.

---

## 5. Constructor

```java
private LvcReference()
```

Empty private constructor: it documents and enforces the non-instantiable design and prevents accidental `new LvcReference()` in mod code. It has no initialization work because all state is static.
