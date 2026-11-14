# MixinGuiMainMenu — Software Detailed Design

> **API Documentation:** [MixinGuiMainMenu.md](./MixinGuiMainMenu.md)  
> **Source File:** [MixinGuiMainMenu.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiMainMenu.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `getButtonWidth()`](#4-getbuttonwidth)
- [5. `gitmatica$addProjectBrowserButton()`](#5-gitmaticaaddprojectbrowserbutton)


## Usage

Mixin applies this class to Litematica's `GuiMainMenu` at class load. The single hook runs on the client thread inside `initGui`, after Litematica has laid out its own buttons, and builds one extra button that lives as long as the screen instance. The class holds no fields and keeps no reference to the browser it opens, so repeated screen initialisations (window resize, returning from a child screen) each add a fresh button to the freshly built widget list.

---

## 1. Overview

Litematica's main menu is the hub screen for Litematica's GUIs, and Gitmatica's project browser is otherwise reachable only from in-world GUIs. `MixinGuiMainMenu` gives the browser a root-level entry point by appending one more `ButtonGeneric` after the menu has finished initialising, rather than overwriting `initGui`; adding at `TAIL` means Litematica's buttons, spacing and listeners are untouched.

The button is positioned in the menu's second column: `x = 12 + getButtonWidth() + 20` and `y = 52`, with `getButtonWidth()` as its width and 20 as its height, so it lines up with the existing buttons. The width comes from the target's private method through a `@Shadow` stub — Mixin aliases the call to Litematica's implementation, and the stub body (`throw new AssertionError()`) documents that the method must never execute on its own. The label is the translation key `gitmatica.gui.button.change_menu.lvc_project_browser` ("Project Browser") and the icon is [`GitmaticaButtonIcons.FOLDER`](../../gui/GitmaticaButtonIcons.md), a 14×14 sprite from Gitmatica's `textures/gui/gitmatica_buttons.png`.

The press listener follows malilib's `ButtonGeneric`/`IButtonActionListener` pattern: it constructs a new [`GuiLvcProjectBrowser`](../../gui/GuiLvcProjectBrowser.md), assigns the main menu's parent screen as the browser's parent so closing the browser returns to whatever opened the menu, and calls `GuiBase.openGui`. The browser screen is created per click rather than cached, so it always re-reads the project catalog. The class declares no fields and no constructor. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinGuiMainMenu.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiMainMenu.java
skinparam packageStyle rectangle

rectangle "MixinGuiMainMenu.java" <<FileLevel>> as file_MixinGuiMainMenu {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinGuiMainMenu {
    component "MixinGuiMainMenu.java::<b>addProjectBrowserButton()</b>" <<FunctionLevel>> as m_1
    component "MixinGuiMainMenu.java::<b>getButtonWidth()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "GuiLvcProjectBrowser()" as ext_2
cloud "addButton()" as ext_1

m_1 --> m_2
m_1 --> ext_1
m_1 --> ext_2
@enduml
```

PlantUML sources: [light theme](MixinGuiMainMenu_decomposition_light.puml) · [dark theme](MixinGuiMainMenu_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.gui;
```

```java
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.Shadow;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

import fi.dy.masa.litematica.gui.GuiMainMenu;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.util.StringUtils;
import me.arnavpmr.lvc.gui.GitmaticaButtonIcons;
import me.arnavpmr.lvc.gui.GuiLvcProjectBrowser;
```

- Mixin runtime (`Mixin`, `Shadow`, `At`, `Inject`, `CallbackInfo`)  -  target declaration, the private-method alias and the tail injection into `initGui`.
- Litematica `GuiMainMenu`  -  the screen being extended.
- malilib (`GuiBase`, `ButtonGeneric`, `StringUtils`)  -  the mixin's compile-time supertype, the button type, and the label lookup.
- Gitmatica [`GitmaticaButtonIcons`](../../gui/GitmaticaButtonIcons.md)  -  the folder icon drawn on the button.
- Gitmatica [`GuiLvcProjectBrowser`](../../gui/GuiLvcProjectBrowser.md)  -  the screen the button opens.

---

## 3. Class Declaration

```java
@Mixin(GuiMainMenu.class)
abstract class MixinGuiMainMenu extends GuiBase
{
```

The class is package-private and `abstract`, and extends `GuiBase` so that `this.addButton(...)` and `this.getParent()` resolve against the same supertype Litematica's menu uses. At runtime the handlers are merged into the `GuiMainMenu` instance, which already extends `GuiBase`, so the declared supertype only serves the compiler. `@Mixin(GuiMainMenu.class)` names Litematica's main menu as the target.

---

## 4. `getButtonWidth()`

```java
@Shadow
private int getButtonWidth()
```

This is a shadow, not an implementation: `@Shadow` tells Mixin that the method exists on the target and that calls to it inside this class must be redirected to the target's private `GuiMainMenu.getButtonWidth()`. The body throws `AssertionError` so that running the mixin class outside a Mixin transformation fails loudly instead of silently returning a default width.

The handler uses the returned width twice — as the width of the new button and as part of its x offset — which keeps the Gitmatica button the same size as Litematica's and places it one 20-pixel gap to the right of the first column.

---

## 5. `gitmatica$addProjectBrowserButton()`

```java
@Inject(method = "initGui", at = @At("TAIL"))
private void gitmatica$addProjectBrowserButton(CallbackInfo callbackInfo)
```

`initGui` is called every time the screen is initialised and rebuilds Litematica's widget list, so injecting at `TAIL` guarantees the new button is added after that list exists and that the button is recreated on resize. The handler reads `getButtonWidth()`, derives `x = 12 + width + 20` and `y = 52`, and builds a `ButtonGeneric(x, y, width, 20, label, GitmaticaButtonIcons.FOLDER)` with the label from `StringUtils.translate("gitmatica.gui.button.change_menu.lvc_project_browser")`.

`this.addButton(button, listener)` registers the listener inherited from `GuiBase`; the lambda ignores `pressed`/`mouseButton` and acts on every press. It creates the browser, copies the menu's parent onto it with `setParent(this.getParent())`, and opens it with `GuiBase.openGui(browser)`. No state is cached between invocations, so each click opens a new browser with a fresh project listing.
