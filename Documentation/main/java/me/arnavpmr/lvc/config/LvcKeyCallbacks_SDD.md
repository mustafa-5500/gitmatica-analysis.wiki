# LvcKeyCallbacks — Software Detailed Design

> **API Documentation:** [LvcKeyCallbacks.md](./LvcKeyCallbacks.md)  
> **Source File:** [LvcKeyCallbacks.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/config/LvcKeyCallbacks.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `init()`](#5-init)
- [6. `onKeyAction()`](#6-onkeyaction)


## Usage

`LvcKeyCallbacks.init()` runs once during client startup from `GitmaticaInitialization.registerModHandlers`, immediately after `LvcInputHandler` is registered as the keybind provider. It mutates each `ConfigHotkey`'s keybind callback, so it must run on the client thread after `LvcHotkeys` is initialized. From then on malilib's input handling invokes `ProjectHotkeyCallback.onKeyAction` on the client thread for a bound key press, and the callback hands the binding to `LvcHotkeyActions`. The outer class has no fields, no instance state, and no teardown.

---

## 1. Overview

`LvcKeyCallbacks` is the bridge between the passive hotkey definitions in `LvcHotkeys` and the GUI action dispatcher `LvcHotkeyActions`. Two responsibilities are separated: `init()` performs the one-time wiring, and the private nested `ProjectHotkeyCallback` implements malilib's `IHotkeyCallback` contract by ignoring the `KeyAction` and delegating the `IKeybind` to `LvcHotkeyActions.handle`. One callback instance is shared by all seven hotkeys because dispatch is keyed by the `IKeybind` passed into `onKeyAction`, not by which option owns the callback.

The class keeps no state outside the keybind objects themselves, so `init()` can be re-run and simply replaces each keybind's callback with a new equivalent instance; nothing caches a reference to the old callback. It performs no validation of the keybind list and no null checks  -  `LvcHotkeys.HOTKEY_LIST` is a fixed immutable list, and each `ConfigHotkey` always has a keybind. The boolean returned by `onKeyAction` is malilib's consumed flag and is passed through unchanged from `LvcHotkeyActions.handle`.

Nested types: `ProjectHotkeyCallback`  -  a private static final `IHotkeyCallback` implementation whose single method `onKeyAction` delegates to `LvcHotkeyActions.handle` and returns its boolean; it stores no state, so one instance serves every hotkey.

---

## Decomposition Diagram

Function-level call decomposition for `LvcKeyCallbacks.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/config/LvcKeyCallbacks.java
skinparam packageStyle rectangle

rectangle "LvcKeyCallbacks.java" <<FileLevel>> as file_LvcKeyCallbacks {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcKeyCallbacks {
    component "LvcKeyCallbacks.java::<b>LvcKeyCallbacks()</b>" <<FunctionLevel>> as m_1
    component "LvcKeyCallbacks.java::<b>init()</b>" <<FunctionLevel>> as m_2
    component "LvcKeyCallbacks.java::<b>onKeyAction()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "handle()" as ext_1

m_3 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcKeyCallbacks_decomposition_light.puml) · [dark theme](LvcKeyCallbacks_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.config;
```

```java
import me.arnavpmr.lvc.gui.LvcHotkeyActions;

import fi.dy.masa.malilib.hotkeys.IHotkeyCallback;
import fi.dy.masa.malilib.hotkeys.IKeybind;
import fi.dy.masa.malilib.hotkeys.KeyAction;
```

- [`LvcHotkeyActions`](../gui/LvcHotkeyActions.md)  -  the dispatcher that turns a fired binding into a GUI action.
- malilib hotkeys (`IHotkeyCallback`, `IKeybind`, `KeyAction`)  -  the callback interface implemented by the nested class, the binding passed to it, and the action type it ignores.

---

## 3. Class Declaration

```java
public final class LvcKeyCallbacks
{
```

The outer class is `final`, stateless, and never instantiated; it only hosts the static `init()` method and the nested callback. `ProjectHotkeyCallback` is `private static final` and implements `IHotkeyCallback`, so no other code can install or subclass it.

---

## 4. Constructor

```java
private LvcKeyCallbacks()
```

Empty private constructor that prevents instantiation of the wiring class. It has no initialization work; the only state it touches at runtime lives in the `ConfigHotkey` objects populated by `init()`.

---

## 5. `init()`

```java
public static void init()
```

Creates a single `ProjectHotkeyCallback` and then loops over `LvcHotkeys.HOTKEY_LIST`, calling `hotkey.getKeybind().setCallback(callback)` on each entry. The loop uses `var`, so it accepts the concrete `ConfigHotkey` elements without importing that type. The method neither registers a keybind provider nor adds keys to the map  -  that is `LvcInputHandler`'s job, done just before this call in `GitmaticaInitialization`. Re-invoking it installs a fresh equivalent callback on every keybind and leaves no stale references behind.

---

## 6. `onKeyAction()`

```java
public boolean onKeyAction(KeyAction action, IKeybind key)
```

The nested callback's only method and the only place malilib enters Gitmatica's hotkey path. It discards `action` and returns `LvcHotkeyActions.handle(key)`, so the shared instance needs no per-hotkey state. `LvcHotkeyActions.handle` requires a client player and level, a selected `SchematicPlacement`, and a repository directory before doing anything, then opens the browser, manager, or editor, or forwards discard/clear/save/undo to a `GuiLvcProjectManager`; it catches `Exception`, logs a warning, shows an error message, and still returns `true`. Consequently this method returns `false` only for the early no-op paths, and `true` whenever Gitmatica handled or attempted the action.
