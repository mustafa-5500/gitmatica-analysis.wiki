# MixinMinecraftGui — Software Detailed Design

> **API Documentation:** [MixinMinecraftGui.md](./MixinMinecraftGui.md)  
> **Source File:** [MixinMinecraftGui.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinMinecraftGui.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$onScreenChanged()`](#4-gitmaticaonscreenchanged)


## Usage

`MixinMinecraftGui` is applied to `net.minecraft.client.gui.Gui` at class load. The hook runs on the client thread as part of the screen switch, before the new screen is initialized and before its first frame renders, which is what lets the overlay's binding be in place when slots first ask for a preview. The class holds no state; the binding it refreshes lives entirely in [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md).

---

## 1. Overview

`Gui.setScreen` is the single funnel through which the client installs a screen, so it is the only reliable signal that a container screen has just opened. Gitmatica pairs this hook with `MixinMultiPlayerGameModeInventory`: that hook records the block position of a successful `useItemOn`, and this hook hands the resulting screen to `VerifierInventoryOverlay.onScreenChanged`, which clears all binding state, looks up the schematic inventory at the remembered position, checks that the screen matches the clicked block and that the container size matches the expected inventory, and then binds the screen's container to a fresh preview.

Injecting at `HEAD` rather than `RETURN` matters: the binding must exist before the new screen's first render pass asks the overlay to color slots, and the pending click position must be cleared before any later interaction can reuse it. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinMinecraftGui.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/inventory/MixinMinecraftGui.java
skinparam packageStyle rectangle

rectangle "MixinMinecraftGui.java" <<FileLevel>> as file_MixinMinecraftGui {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinMinecraftGui {
    component "MixinMinecraftGui.java::<b>onScreenChanged()</b>" <<FunctionLevel>> as m_1
  }
}

m_1 --> m_1
@enduml
```

PlantUML sources: [light theme](MixinMinecraftGui_decomposition_light.puml) · [dark theme](MixinMinecraftGui_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.inventory;
```

```java
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

import net.minecraft.client.gui.Gui;
import net.minecraft.client.gui.screens.Screen;

import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryOverlay;
```

- Mixin runtime (`Mixin`, `At`, `Inject`, `CallbackInfo`) — declares the target and the head hook.
- `Gui` and `Screen` — the vanilla target class and the screen type passed to `setScreen`.
- Gitmatica ([`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md)) — owns the container binding this hook refreshes.

---

## 3. Class Declaration

```java
@Mixin(Gui.class)
abstract class MixinMinecraftGui
{
```

`@Mixin` names the vanilla `Gui` class, which owns `setScreen(Screen)` in this Minecraft version, with Mixin's default priority. The class is `abstract` and package-private so that only Mixin can apply it; no Gitmatica code references the type.

---

## 4. `gitmatica$onScreenChanged()`

```java
@Inject(method = "setScreen", at = @At("HEAD"))
private void gitmatica$onScreenChanged(Screen screen, CallbackInfo callbackInfo)
```

At `HEAD` of `Gui.setScreen(Screen)` the argument is the screen about to become current, and it is passed through unchanged; the callee's parameter is `@Nullable` because closing a screen calls `setScreen(null)`. The handler performs no validation of its own — `VerifierInventoryOverlay.onScreenChanged` clears `boundContainer`, `boundPos`, `boundExpected`, `boundPreview` and `boundContainerSignature`, then either returns early (screen is not a `MenuAccess`, or no pending click position) or calls `bindOpenContainer` to validate the menu against the expected schematic inventory. Since the callback is not inspected or cancelled, the screen switch proceeds exactly as without the mixin.
