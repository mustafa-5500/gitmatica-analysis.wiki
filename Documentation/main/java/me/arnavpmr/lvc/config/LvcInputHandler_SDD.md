# LvcInputHandler — Software Detailed Design

> **API Documentation:** [LvcInputHandler.md](./LvcInputHandler.md)  
> **Source File:** [LvcInputHandler.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/config/LvcInputHandler.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `getInstance()`](#6-getinstance)
- [7. `addKeysToMap()`](#7-addkeystomap)
- [8. `addHotkeys()`](#8-addhotkeys)


## Usage

`LvcInputHandler` is created when its class initializes and registered once by `GitmaticaInitialization.registerModHandlers` with `InputEventHandler.getKeybindManager().registerKeybindProvider(...)`, after `LvcConfigs.init()` and before `LvcKeyCallbacks.init()`. malilib then calls the provider callbacks on the client thread while setting up input dispatch and while building the hotkey configuration screen. The provider has no lifecycle beyond startup, no tick work, and no mutable state: every answer is derived from `LvcHotkeys.HOTKEY_LIST` and `LvcReference`.

---

## 1. Overview

`LvcInputHandler` adapts Gitmatica's static hotkey definitions to malilib's keybind-provider SPI. The interface separates two concerns: `addKeysToMap` fills the dispatch map that turns a key press into a hotkey action, and `addHotkeys` publishes the same list in the configuration GUI under one translated category. Both methods delegate immediately to the supplied `IKeybindManager` and never mutate the hotkey objects, so the provider cannot desynchronize the actual bindings from the options.

The singleton exists because registration happens once at startup and both callbacks must act on the same provider object; the private constructor prevents parallel instances. The class keeps no cache, no filtering, and no null handling of its own  -  `manager` is always supplied by malilib  -  so any change to `LvcHotkeys.HOTKEY_LIST` is picked up the next time malilib calls the provider.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcInputHandler.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/config/LvcInputHandler.java
skinparam packageStyle rectangle

rectangle "LvcInputHandler.java" <<FileLevel>> as file_LvcInputHandler {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcInputHandler {
    component "LvcInputHandler.java::<b>LvcInputHandler()</b>" <<FunctionLevel>> as m_1
    component "LvcInputHandler.java::<b>addHotkeys()</b>" <<FunctionLevel>> as m_2
    component "LvcInputHandler.java::<b>addKeysToMap()</b>" <<FunctionLevel>> as m_3
    component "LvcInputHandler.java::<b>getInstance()</b>" <<FunctionLevel>> as m_4
  }
}

@enduml
```

PlantUML sources: [light theme](LvcInputHandler_decomposition_light.puml) · [dark theme](LvcInputHandler_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.config;
```

```java
import me.arnavpmr.lvc.LvcReference;

import fi.dy.masa.malilib.hotkeys.IHotkey;
import fi.dy.masa.malilib.hotkeys.IKeybindManager;
import fi.dy.masa.malilib.hotkeys.IKeybindProvider;
```

- [`LvcReference`](../LvcReference.md)  -  supplies `MOD_NAME` for the category label and `MOD_ID` for the category translation key.
- malilib hotkeys (`IHotkey`, `IKeybindManager`, `IKeybindProvider`)  -  the provider contract, the manager that owns the key map, and the element type used while iterating `HOTKEY_LIST`.

---

## 3. Class Declaration

```java
public final class LvcInputHandler implements IKeybindProvider
{
```

`final` closes the class, the private constructor enforces the eager singleton, and `IKeybindProvider` is the malilib interface whose two callbacks malilib invokes after the provider is registered. No superclass and no other interface are involved.

---

## 4. Instance Fields

```java
private static final LvcInputHandler INSTANCE;
```

| Field | Type | Description |
|-------|------|-------------|
| `INSTANCE` | `LvcInputHandler` | Eager singleton constructed in the field initializer; effectively immutable because it is `static final` and the constructor is private. |

---

## 5. Constructor

```java
private LvcInputHandler()
```

Empty private constructor, called only from the `INSTANCE` initializer. It prevents any code outside the class from creating a second provider and has no initialization work.

---

## 6. `getInstance()`

```java
public static LvcInputHandler getInstance()
```

Returns `INSTANCE` directly. Because the field is initialized when the class is first loaded, the method never returns `null` and has no lazy-initialization branch. `GitmaticaInitialization` uses it as the single argument to `registerKeybindProvider`.

---

## 7. `addKeysToMap()`

```java
public void addKeysToMap(IKeybindManager manager)
```

Iterates `LvcHotkeys.HOTKEY_LIST`, viewing each element as an `IHotkey`, and calls `manager.addKeybindToMap(hotkey.getKeybind())`. This is the step that makes malilib route a pressed key to the hotkey's current callback; the method submits unbound hotkeys too, because malilib binds them only once the user assigns a key. There is no null check on `manager`; the argument comes from malilib's input event handler.

---

## 8. `addHotkeys()`

```java
public void addHotkeys(IKeybindManager manager)
```

Registers the list in the config GUI with `manager.addHotkeysForCategory(LvcReference.MOD_NAME, LvcReference.MOD_ID + ".hotkeys.category.project", LvcHotkeys.HOTKEY_LIST)`. The second argument is the literal translation key `gitmatica.hotkeys.category.project` (rendered as `Project hotkeys` in `en_us.json`), and the first is the displayed mod name `Gitmatica`. The whole immutable list is passed through, so category membership and ordering follow `LvcHotkeys.HOTKEY_LIST` exactly.
