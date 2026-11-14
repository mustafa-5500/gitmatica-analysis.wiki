# GitmaticaModMenuIntegration — Software Detailed Design

> **API Documentation:** [GitmaticaModMenuIntegration.md](./GitmaticaModMenuIntegration.md)  
> **Source File:** [GitmaticaModMenuIntegration.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/modmenu/GitmaticaModMenuIntegration.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `getModConfigScreenFactory()`](#4-getmodconfigscreenfactory)


## Usage

This is an optional-integration adapter: `fabric.mod.json` lists it under the `"modmenu"` entrypoint, so Fabric Loader hands the class to ModMenu only when ModMenu is installed and asks for its API implementation. ModMenu then calls `getModConfigScreenFactory()` when the user opens the config screen, and the returned factory runs on the client thread while that screen is being created. There is no state, no initialization, and no interaction with `GitmaticaInitialization`.

---

## 1. Overview

Gitmatica's config screen is a MaLiLib `GuiConfigsBase` subclass, `GuiLvcConfigs`, while ModMenu expects a `ConfigScreenFactory` that receives the parent screen ModMenu wants the config screen to return to. This class is the thin adapter between the two: it implements `ModMenuApi`, and its single method captures the `GuiLvcConfigs` construction into a lambda so that no screen instance exists until ModMenu actually creates one.

Keeping construction inside the lambda matters because GUI objects hold widget lists and parent-screen references that are only valid while the screen is in use; creating one during mod loading would leave a stale instance. The factory also preserves ModMenu's navigation contract by calling `setParent(parent)` on every newly created GUI.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaModMenuIntegration.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/modmenu/GitmaticaModMenuIntegration.java
skinparam packageStyle rectangle

rectangle "GitmaticaModMenuIntegration.java" <<FileLevel>> as file_GitmaticaModMenuIntegration {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaModMenuIntegration {
    component "GitmaticaModMenuIntegration.java::<b>getModConfigScreenFactory()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "GuiLvcConfigs()" as ext_1

m_1 --> ext_1
@enduml
```

PlantUML sources: [light theme](GitmaticaModMenuIntegration_decomposition_light.puml) · [dark theme](GitmaticaModMenuIntegration_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.modmenu;
```

```java
import com.terraformersmc.modmenu.api.ConfigScreenFactory;
import com.terraformersmc.modmenu.api.ModMenuApi;
import me.arnavpmr.lvc.gui.GuiLvcConfigs;
```

- ModMenu (`ConfigScreenFactory`, `ModMenuApi`)  -  the entrypoint interface to implement and the factory type it must return.
- Gitmatica (`GuiLvcConfigs`)  -  the MaLiLib config GUI shown from ModMenu.

---

## 3. Class Declaration

```java
public final class GitmaticaModMenuIntegration implements ModMenuApi
{
```

`public` because Fabric Loader instantiates entrypoints reflectively from another package; `final` because it is a stateless adapter with no extension point. It implements ModMenu's `ModMenuApi` and overrides only the config-screen factory, leaving ModMenu's other default methods untouched.

---

## 4. `getModConfigScreenFactory()`

```java
public ConfigScreenFactory<?> getModConfigScreenFactory()
```

Returns the lambda `parent -> { ... }`: it creates a `GuiLvcConfigs` through its no-argument constructor, calls `gui.setParent(parent)` so the GUI's Back button targets ModMenu's screen, and returns the GUI as the factory's `Screen`. The wildcard return type keeps ModMenu's generic factory signature without naming the concrete screen type. No exception handling is performed; failures surface to ModMenu while it opens the screen.
