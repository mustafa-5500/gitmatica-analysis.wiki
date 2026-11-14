# LvcHotkeys — Software Detailed Design

> **API Documentation:** [LvcHotkeys.md](./LvcHotkeys.md)  
> **Source File:** [LvcHotkeys.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/config/LvcHotkeys.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)


## Usage

`LvcHotkeys` is initialized when the class is first touched, normally during client startup when `LvcConfigs` loads or saves the `"Hotkeys"` section, `LvcInputHandler` registers the binds, `LvcKeyCallbacks.init()` installs their callback, and `GuiLvcConfigs` builds the hotkey tab. The `ConfigHotkey` objects live for the whole process and malilib mutates their keybind state in place when the user rebinds or when `gitmatica.json` is applied; `HOTKEY_LIST` is an immutable list of references to those same objects, not a copy. All reads and writes happen on the client thread during config and input handling, and the class has no lifecycle or teardown.

---

## 1. Overview

`LvcHotkeys` is the single source of truth for Gitmatica's hotkey set, its option names, its translation-key prefix, and its display order. Seven `ConfigHotkey`s are constructed with an empty default binding and `.apply(HOTKEYS_KEY)`, which makes malilib resolve their labels and tooltips from `gitmatica.config.hotkeys.name.<option>` and `gitmatica.config.hotkeys.comment.<option>`; the English strings live in `en_us.json`. `HOTKEY_LIST` bundles the same objects in declaration order for all four consumers: `LvcConfigs` reads and writes the section, `LvcInputHandler` feeds malilib's key map and config category, `LvcKeyCallbacks.init()` attaches the shared callback, and `GuiLvcConfigs` renders the tab. `LvcHotkeyActions` relies on object identity  -  it compares the fired `IKeybind` with each constant's `getKeybind()`  -  so the singleton constants must never be replaced.

Invariants: `HOTKEY_LIST` is an immutable `ImmutableList` and is never modified or reordered, the constants are `static final` and never reassigned, and the option names (`"openProjectBrowser"`, `"openProjectManager"`, `"openProjectEditor"`, `"discardChanges"`, `"clearArea"`, `"saveVersion"`, `"undoLastSave"`) are the JSON keys and translation-key suffixes, so renaming one breaks existing saved bindings and translations. The holder has no constructor logic and no methods of its own.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcHotkeys.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/config/LvcHotkeys.java
skinparam packageStyle rectangle

rectangle "LvcHotkeys.java" <<FileLevel>> as file_LvcHotkeys {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcHotkeys {
    component "LvcHotkeys.java::<b>LvcHotkeys()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcHotkeys_decomposition_light.puml) · [dark theme](LvcHotkeys_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.config;
```

```java
import java.util.List;
import com.google.common.collect.ImmutableList;
import me.arnavpmr.lvc.LvcReference;

import fi.dy.masa.malilib.config.options.ConfigHotkey;
```

- `java.util.List`  -  declared field type of `HOTKEY_LIST`.
- `ImmutableList`  -  builds the immutable hotkey list shared by every consumer.
- [`LvcReference`](../LvcReference.md)  -  supplies `MOD_ID` for the `gitmatica.config.hotkeys` translation prefix.
- `ConfigHotkey`  -  malilib option type that owns one rebindable key combination and its callback.

---

## 3. Class Declaration

```java
public final class LvcHotkeys
{
```

A `final` holder with only static fields and a private constructor: it implements no interface and is never instantiated, so the seven hotkeys form a closed, process-wide registry.

---

## 4. Instance Fields

```java
private static final String HOTKEYS_KEY;
public static final ConfigHotkey OPEN_PROJECT_BROWSER;
public static final ConfigHotkey OPEN_PROJECT_MANAGER;
public static final ConfigHotkey OPEN_PROJECT_EDITOR;
public static final ConfigHotkey DISCARD_CHANGES;
public static final ConfigHotkey CLEAR_AREA;
public static final ConfigHotkey SAVE_VERSION;
public static final ConfigHotkey UNDO_LAST_SAVE;
public static final List<ConfigHotkey> HOTKEY_LIST;
```

| Field | Type | Description |
|-------|------|-------------|
| `HOTKEYS_KEY` | `String` | Translation-key prefix `"gitmatica.config.hotkeys"`; applied to every hotkey option. |
| `OPEN_PROJECT_BROWSER` | `ConfigHotkey` | `"openProjectBrowser"`, unbound by default; opens the project browser. |
| `OPEN_PROJECT_MANAGER` | `ConfigHotkey` | `"openProjectManager"`, unbound by default; opens the selected project's manager. |
| `OPEN_PROJECT_EDITOR` | `ConfigHotkey` | `"openProjectEditor"`, unbound by default; opens the selected project's editor. |
| `DISCARD_CHANGES` | `ConfigHotkey` | `"discardChanges"`, unbound by default; maps to the project-manager discard action. |
| `CLEAR_AREA` | `ConfigHotkey` | `"clearArea"`, unbound by default; maps to the project-manager clear-area action. |
| `SAVE_VERSION` | `ConfigHotkey` | `"saveVersion"`, unbound by default; maps to the project-manager save-version action. |
| `UNDO_LAST_SAVE` | `ConfigHotkey` | `"undoLastSave"`, unbound by default; maps to the project-manager undo-last-save action. |
| `HOTKEY_LIST` | `List<ConfigHotkey>` | `ImmutableList.of(...)` over the seven constants in declaration order; immutable and shared, never copied. |

The order of `HOTKEY_LIST` is significant: it drives the order of the JSON entries written by `LvcConfigs`, the entries registered by `LvcInputHandler`, the rows shown by `GuiLvcConfigs`, and the callback-wiring loop in `LvcKeyCallbacks.init()`. The default `""` binding leaves every action unassigned until the user configures it.

---

## 5. Constructor

```java
private LvcHotkeys()
```

Empty private constructor that documents and enforces the non-instantiable design. It has no initialization work because every hotkey is created in the static field initializers, in the same order they appear in `HOTKEY_LIST`.
