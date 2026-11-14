# GuiLvcConfigs — Software Detailed Design

> **API Documentation:** [GuiLvcConfigs.md](./GuiLvcConfigs.md)  
> **Source File:** [GuiLvcConfigs.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcConfigs.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `initGui()`](#6-initgui)
- [7. `useKeybindSearch()`](#7-usekeybindsearch)
- [8. `getConfigs()`](#8-getconfigs)
- [9. `useAllTab()`](#9-usealltab)
- [10. `getAllConfigs()`](#10-getallconfigs)
- [11. `createButton()`](#11-createbutton)
- [12. `ConfigGuiTab` (enum)](#12-configguitab-enum)
- [13. `ConfigGuiTab()` (constructor)](#13-configguitab-constructor)
- [14. `getDisplayName()`](#14-getdisplayname)
- [15. `ButtonListener` (record)](#15-buttonlistener-record)
- [16. `actionPerformedWithButton()`](#16-actionperformedwithbutton)


## Usage

A fresh `GuiLvcConfigs` is created every time the config screen is opened: ModMenu calls the no-arg constructor from `GitmaticaModMenuIntegration` (then sets the ModMenu parent), and Litematica's config-screen registry stores `GuiLvcConfigs::new` via `GitmaticaInitialization`. The screen only reads the already-initialised static lists in `LvcConfigs.Generic` and `LvcHotkeys`; it never loads or saves the config file. Everything runs on the client/render thread, and the instance lives only as long as the screen.

---

## 1. Overview

`GuiLvcConfigs` gives Gitmatica one config screen with two kinds of content: the four boolean toggles of `LvcConfigs.Generic.OPTIONS` and the seven hotkeys of `LvcHotkeys.HOTKEY_LIST`. malilib's `GuiConfigsBase` supplies the list widget, the search field, and option rendering; the subclass decides which list is shown and wraps the raw options in `ConfigOptionWrapper`. It implements `IConfigGuiAllTab`, which advertises a shared "All" tab, and builds its own three-button strip so All/Generic/Hotkeys selection stays in one `selectedTab` field. The Generic and Hotkeys labels are borrowed from Litematica (`litematica.gui.button.config_gui.*`) so both config screens look consistent, and the All label comes from the interface's static key.

The tab state is per-instance: every `initGui` rebuilds the buttons from `selectedTab`, disabling the active one, and `ButtonListener` recreates the list widget before calling `initGui` again. The screen keeps no repository, task, or hotkey state; pressing a hotkey row is handled by malilib, not by this class.

Nested types:

- `ConfigGuiTab`  -  private enum (`ALL`, `GENERIC`, `HOTKEYS`) with a `translationKey` per constant and `getDisplayName()`; drives the tab strip and the list selection.
- `ButtonListener`  -  private record implementing `IButtonActionListener`; applies a clicked tab to its owning `GuiLvcConfigs`.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcConfigs.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcConfigs.java
skinparam packageStyle rectangle

rectangle "GuiLvcConfigs.java" <<FileLevel>> as file_GuiLvcConfigs {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcConfigs {
    component "GuiLvcConfigs.java::<b>GuiLvcConfigs()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcConfigs.java::<b>actionPerformedWithButton()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcConfigs.java::<b>createButton()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcConfigs.java::<b>getAllConfigs()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcConfigs.java::<b>getConfigs()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcConfigs.java::<b>getDisplayName()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcConfigs.java::<b>initGui()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcConfigs.java::<b>useAllTab()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcConfigs.java::<b>useKeybindSearch()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "addButton()" as ext_1
cloud "getWidth()" as ext_2

m_2 --> m_7
m_3 <--> m_6
m_3 --> ext_1
m_3 --> ext_2
m_5 <--> m_4
m_7 --> m_7
m_7 <--> m_3
@enduml
```

PlantUML sources: [light theme](GuiLvcConfigs_decomposition_light.puml) · [dark theme](GuiLvcConfigs_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;
import me.arnavpmr.lvc.LvcReference;
import me.arnavpmr.lvc.config.LvcConfigs;
import me.arnavpmr.lvc.config.LvcHotkeys;

import fi.dy.masa.malilib.config.IConfigBase;
import fi.dy.masa.malilib.gui.GuiConfigsBase;
import fi.dy.masa.malilib.gui.button.ButtonBase;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.button.IButtonActionListener;
import fi.dy.masa.malilib.gui.interfaces.IConfigGuiAllTab;
import fi.dy.masa.malilib.util.StringUtils;
```

- Java collections and null check (`ArrayList`, `List`, `Objects`)  -  building the combined option list and guarding the list-widget lookup in the tab listener.
- LVC config types (`LvcReference`, `LvcConfigs`, `LvcHotkeys`)  -  mod id/version for the screen title, the generic option list, and the hotkey list.
- malilib (`IConfigBase`, `GuiConfigsBase`, `ButtonBase`, `ButtonGeneric`, `IButtonActionListener`, `IConfigGuiAllTab`, `StringUtils`)  -  config-list base class, button type and callback interface, the All-tab contract, and label translation.

---

## 3. Class Declaration

```java
public class GuiLvcConfigs extends GuiConfigsBase implements IConfigGuiAllTab
{
```

Public and non-final so ModMenu and Litematica can instantiate it through a no-arg constructor reference; `GuiConfigsBase` provides the option list and search behavior, while `IConfigGuiAllTab` exposes the shared All tab.

---

## 4. Instance Fields

```java
private ConfigGuiTab selectedTab;
```

| Field | Type | Description |
|-------|------|-------------|
| `selectedTab` | `ConfigGuiTab` | Active tab, initialised to `ConfigGuiTab.GENERIC`; only `ButtonListener.actionPerformedWithButton` writes it, and `initGui`, `useKeybindSearch`, `getConfigs`, and `createButton` read it. Because it is not reset in `initGui`, the choice survives screen resizes and list rebuilds for the lifetime of the instance. |

---

## 5. Constructor

```java
public GuiLvcConfigs()
```

Passes `(10, 50, LvcReference.MOD_ID, null, "gitmatica.gui.title.configs", LvcReference.MOD_VERSION)` to `GuiConfigsBase`: the list origin, the mod id, a `null` parent screen, the title key, and the version as the title's format argument (`gitmatica.gui.title.configs` is `Gitmatica Configs - %s`). The field initializer sets `GENERIC` as the starting tab. Nothing is read from disk and no argument is validated.

---

## 6. `initGui()`

```java
public void initGui()
```

Runs `super.initGui()` first, then `clearOptions()` empties the inherited option collection, and finally iterates `ConfigGuiTab.values()` creating each tab button at `y = 26`. The cursor starts at `x = 10` and each `createButton` return value moves it right. The method does not populate option rows and does not reset `selectedTab`, so rebuilding the screen keeps the current tab; when the tab listener calls this method after switching tabs, the newly selected button is recreated disabled.

---

## 7. `useKeybindSearch()`

```java
protected boolean useKeybindSearch()
```

Returns `true` for `ALL` and `HOTKEYS`, because those two tabs contain `ConfigHotkey` entries that malilib should search by keybind name rather than by option name. `GENERIC` contains only `ConfigBoolean` options and returns `false`.

---

## 8. `getConfigs()`

```java
public List<ConfigOptionWrapper> getConfigs()
```

Dispatches on `selectedTab`: `ALL` returns `getAllConfigs()`, `GENERIC` returns `ConfigOptionWrapper.createFor(LvcConfigs.Generic.OPTIONS)`, and every other value (`HOTKEYS`) returns `ConfigOptionWrapper.createFor(LvcHotkeys.HOTKEY_LIST)`. The `List<? extends IConfigBase>` local unifies both static lists for the wrapper factory. A new wrapper list is created on each call; the static option lists themselves are never mutated.

---

## 9. `useAllTab()`

```java
public boolean useAllTab()
```

Always returns `true`, telling malilib and `IConfigGuiAllTab` consumers that the combined tab is supported. The All tab's contents are supplied separately by `getAllConfigs`, so this method has no side effects.

---

## 10. `getAllConfigs()`

```java
public List<ConfigOptionWrapper> getAllConfigs()
```

Allocates an `ArrayList`, adds the wrapped `LvcConfigs.Generic.OPTIONS`, then adds the wrapped `LvcHotkeys.HOTKEY_LIST`. Generic options therefore appear before hotkeys in the All tab, and each group keeps the order declared in its owning class. The returned list is mutable but is not cached between calls.

---

## 11. `createButton()`

```java
private int createButton(int x, int y, ConfigGuiTab tab)
```

Creates `new ButtonGeneric(x, y, -1, 20, tab.getDisplayName())`: width `-1` lets malilib size the button to its label, height is fixed at 20. The button is disabled when `selectedTab == tab`, so the active tab cannot be clicked again. It is registered with `addButton` and a new `ButtonListener(tab, this)`, and the method returns `button.getWidth() + 2` as the next tab's x offset (two pixels of spacing). Because `initGui` recreates every button, the disabled state always tracks the current tab.

---

## 12. `ConfigGuiTab` (enum)

```java
private enum ConfigGuiTab
```

Private three-constant tab model. `ALL` gets its label from `IConfigGuiAllTab.getTranslationKey()` (the shared All-tab key), while `GENERIC` and `HOTKEYS` reuse Litematica's `litematica.gui.button.config_gui.generic` and `litematica.gui.button.config_gui.hotkeys` keys so the strip is worded exactly like Litematica's config screen. Each constant carries one `translationKey`; the constant order (`ALL`, `GENERIC`, `HOTKEYS`) is the order of the buttons, and `values()` is iterated by `initGui`.

---

## 13. `ConfigGuiTab()` (constructor)

```java
private ConfigGuiTab(String translationKey)
```

Enum constructor (implicitly private) that stores the label key on the constant. It is called only by the three constant declarations and performs no lookup at construction time; translation is deferred to `getDisplayName`.

---

## 14. `getDisplayName()`

```java
private String getDisplayName()
```

Returns `StringUtils.translate(this.translationKey)`, the localized label used by `createButton`. The result is not memoized, so the label follows the active language if the screen is rebuilt after a language change.

---

## 15. `ButtonListener` (record)

```java
private record ButtonListener(ConfigGuiTab tab, GuiLvcConfigs parent) implements IButtonActionListener
```

Private record that adapts a tab button to malilib's `IButtonActionListener`. The `tab` component selects the new tab and `parent` is the screen to mutate; the canonical constructor is implicit and does not null-check either component. A listener instance is created per button in `createButton`, so it is short-lived and screen-bound.

---

## 16. `actionPerformedWithButton()`

```java
public void actionPerformedWithButton(ButtonBase button, int mouseButton)
```

Writes `parent.selectedTab = tab`, calls `parent.reCreateListWidget()` so the option list is rebuilt for the new tab, then resets that widget's scroll position with `Objects.requireNonNull(parent.getListWidget()).resetScrollbarPosition()`. Finally it calls `parent.initGui()`, which recreates the tab strip with the clicked button disabled. The `button` and `mouseButton` arguments are ignored. If `reCreateListWidget` leaves `getListWidget()` null, the `requireNonNull` throws before the strip is redrawn.
