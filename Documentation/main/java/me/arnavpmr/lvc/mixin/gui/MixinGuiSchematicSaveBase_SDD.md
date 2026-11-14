# MixinGuiSchematicSaveBase — Software Detailed Design

> **API Documentation:** [MixinGuiSchematicSaveBase.md](./MixinGuiSchematicSaveBase.md)  
> **Source File:** [MixinGuiSchematicSaveBase.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiSchematicSaveBase.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$addCreateProjectButton()`](#4-gitmaticaaddcreateprojectbutton)


## Usage

Mixin applies this class to Litematica's `GuiSchematicSaveBase` at class load. The hook runs on the client thread inside `initGui`, after the save screen has built its own buttons, and is a no-op for every screen that is not a `GuiSchematicSave`. The class keeps no fields and no reference to the created button: `initGui` is re-run on resize and each run adds a fresh button to the rebuilt widget list.

---

## 1. Overview

`GuiSchematicSaveBase` is the shared base of Litematica's schematic save screens, but only the `GuiSchematicSave` subclass is the screen that saves a selection to a schematic file and therefore works from the area selection Gitmatica's create-project flow consumes. The handler guards with `gui instanceof GuiSchematicSave` so no other subclass gains a button that would launch a prompt with no usable selection.

The button is positioned relative to Litematica's save button rather than at a fixed offset: `x = 10 + gui.getStringWidth(saveLabel) + 14`, where `saveLabel` is the translation of `litematica.gui.button.save_schematic`, and `y = 54`. Its width is `gui.getStringWidth(createLabel) + 10` for the translated `gitmatica.gui.button.lvc_project.create` label, so both the position and the size track the active language instead of assuming English text lengths. Height is 20 and no icon is supplied, unlike the main-menu button.

The click listener delegates entirely to [`LvcCreateProjectAction.promptFromSaveGui(gui)`](../../gui/LvcCreateProjectAction.md). That method validates the player, world and current selection, rejects the click with a GUI message when a task is already running, and only then opens the project-name input dialog; the mixin performs no validation itself. The cast `(GuiSchematicSaveBase) (Object) this` is the standard mixin idiom: the mixin class has no declared relation to the target type, so the compiler only accepts the conversion through `Object`. The class declares no fields and no constructor. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinGuiSchematicSaveBase.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiSchematicSaveBase.java
skinparam packageStyle rectangle

rectangle "MixinGuiSchematicSaveBase.java" <<FileLevel>> as file_MixinGuiSchematicSaveBase {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinGuiSchematicSaveBase {
    component "MixinGuiSchematicSaveBase.java::<b>addCreateProjectButton()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "addButton()" as ext_1
cloud "promptFromSaveGui()" as ext_2

m_1 --> ext_1
m_1 --> ext_2
@enduml
```

PlantUML sources: [light theme](MixinGuiSchematicSaveBase_decomposition_light.puml) · [dark theme](MixinGuiSchematicSaveBase_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.gui;
```

```java
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

import fi.dy.masa.litematica.gui.GuiSchematicSave;
import fi.dy.masa.litematica.gui.GuiSchematicSaveBase;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.util.StringUtils;
import me.arnavpmr.lvc.gui.LvcCreateProjectAction;
```

- Mixin runtime (`Mixin`, `At`, `Inject`, `CallbackInfo`)  -  target declaration and the tail injection into `initGui`.
- Litematica (`GuiSchematicSave`, `GuiSchematicSaveBase`)  -  the target base screen and the one subclass the button is limited to.
- malilib (`ButtonGeneric`, `StringUtils`)  -  the button type and the translated-label measurement.
- Gitmatica [`LvcCreateProjectAction`](../../gui/LvcCreateProjectAction.md)  -  the click action that runs the create-project workflow.

---

## 3. Class Declaration

```java
@Mixin(GuiSchematicSaveBase.class)
abstract class MixinGuiSchematicSaveBase
{
```

`@Mixin(GuiSchematicSaveBase.class)` targets the base class of Litematica's save screens rather than `GuiSchematicSave` itself, so the injection point is inherited by every save screen and the `instanceof` guard performs the filtering at runtime. The class is package-private and `abstract`; Mixin merges the handler into the target instance and Gitmatica never references the mixin type.

---

## 4. `gitmatica$addCreateProjectButton()`

```java
@Inject(method = "initGui", at = @At("TAIL"))
private void gitmatica$addCreateProjectButton(CallbackInfo callbackInfo)
```

The handler first casts `this` to `GuiSchematicSaveBase` for the inherited `getStringWidth` and `addButton` members, then returns unless the instance is a `GuiSchematicSave`. It translates `litematica.gui.button.save_schematic`, computes `x = 10 + saveWidth + 14`, and builds `new ButtonGeneric(x, 54, createWidth + 10, 20, createLabel)` where `createLabel` is the translation of `gitmatica.gui.button.lvc_project.create`.

`gui.addButton(button, listener)` registers a listener that ignores the press and mouse-button arguments and calls `LvcCreateProjectAction.promptFromSaveGui(gui)`; the save GUI is passed through so the action can attach validation and task errors to the screen the player is looking at. Because the injection is at `TAIL`, Litematica's own buttons are already registered and the new button is appended after them, leaving the save workflow untouched.
