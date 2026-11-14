# MixinKeyCallbackHotkeys — Software Detailed Design

> **API Documentation:** [MixinKeyCallbackHotkeys.md](./MixinKeyCallbackHotkeys.md)  
> **Source File:** [MixinKeyCallbackHotkeys.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/hotkey/MixinKeyCallbackHotkeys.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$openChangeViewerForTrackingPlacement()`](#4-gitmaticaopenchangeviewerfortrackingplacement)


## Usage

Mixin applies this class to Litematica's `KeyCallbacks$KeyCallbackHotkeys` at class load. The hook runs on the client thread during Litematica's key handling, before Litematica's own `onKeyAction` body executes; it opens a screen and writes one log line, and otherwise returns without side effects. The class has no fields and keeps no state between key events.

---

## 1. Overview

Litematica's `KeyCallbacks.KeyCallbackHotkeys` implements the hotkey callbacks used outside GUI screens, and its `onKeyAction(KeyAction, IKeybind)` returns whether the key was consumed. One of those hotkeys, `Hotkeys.OPEN_GUI_SCHEMATIC_VERIFIER`, normally opens Litematica's schematic verifier screen. When the selected placement is one of Gitmatica's tracking overlays, the verifier's data and filtering are driven by Gitmatica, so the same hotkey should open [`GuiLvcChangeViewer`](../../gui/GuiLvcChangeViewer.md) instead; placements that are not Gitmatica overlays must keep Litematica's verifier, which is why the hook checks the placement rather than replacing the hotkey globally.

The injection is `HEAD` with `cancellable = true`. `HEAD` is required because the goal is to pre-empt Litematica before it constructs its verifier GUI, and cancellation is expressed the Mixin way for a returning method: setting the callback's return value both skips the original body and supplies the boolean the caller sees. The handler sets `true`, so malilib treats the key as handled and does not pass it on.

The keybind test is an identity comparison against `Hotkeys.OPEN_GUI_SCHEMATIC_VERIFIER.getKeybind()`; a different keybind with the same action is ignored. The placement test delegates to [`LvcTrackingOverlayService.isSemanticTrackingPlacement`](../../overlay/LvcTrackingOverlayService.md), which is null-safe and recognises the generated cache file under the repository's `.git` directory. That guard is also the constructor precondition for `GuiLvcChangeViewer`: its constructor resolves the tracking repository directory from the placement's schematic file and fails on a non-tracking placement. The class declares no fields and no constructor. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinKeyCallbackHotkeys.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/hotkey/MixinKeyCallbackHotkeys.java
skinparam packageStyle rectangle

rectangle "MixinKeyCallbackHotkeys.java" <<FileLevel>> as file_MixinKeyCallbackHotkeys {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinKeyCallbackHotkeys {
    component "MixinKeyCallbackHotkeys.java::<b>openChangeViewerForTrackingPlacement()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "GuiLvcChangeViewer()" as ext_3
cloud "info()" as ext_2
cloud "isSemanticTrackingPlacement()" as ext_1

m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
@enduml
```

PlantUML sources: [light theme](MixinKeyCallbackHotkeys_decomposition_light.puml) · [dark theme](MixinKeyCallbackHotkeys_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.hotkey;
```

```java
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfoReturnable;

import fi.dy.masa.litematica.config.Hotkeys;
import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.hotkeys.IKeybind;
import fi.dy.masa.malilib.hotkeys.KeyAction;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.gui.GuiLvcChangeViewer;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
```

- Mixin runtime (`Mixin`, `At`, `Inject`, `CallbackInfoReturnable`)  -  target declaration and the cancellable head injection into the boolean-returning handler.
- Litematica (`Hotkeys`, `DataManager`, `SchematicPlacement`)  -  the verifier hotkey constant, the placement manager and the placement type.
- malilib (`GuiBase`, `IKeybind`, `KeyAction`)  -  screen opening, the keybind parameter and the key-action parameter.
- Gitmatica `LvcDiagnostics`  -  the debug line naming the placement being opened.
- Gitmatica [`GuiLvcChangeViewer`](../../gui/GuiLvcChangeViewer.md)  -  the screen the hotkey opens for tracking placements.
- Gitmatica [`LvcTrackingOverlayService`](../../overlay/LvcTrackingOverlayService.md)  -  the semantic-placement predicate that gates the redirect.

---

## 3. Class Declaration

```java
@Mixin(targets = "fi.dy.masa.litematica.event.KeyCallbacks$KeyCallbackHotkeys")
abstract class MixinKeyCallbackHotkeys
{
```

The target is written as a string (`targets = ...`) because it is a nested class of Litematica's `KeyCallbacks` that Gitmatica does not import; the `$` separates the outer class from the inner one in the binary name. The mixin is package-private and `abstract`, and it declares no state — its only job is the one cancellable injection.

---

## 4. `gitmatica$openChangeViewerForTrackingPlacement()`

```java
@Inject(method = "onKeyAction", at = @At("HEAD"), cancellable = true)
private void gitmatica$openChangeViewerForTrackingPlacement(
        KeyAction action,
        IKeybind key,
        CallbackInfoReturnable<Boolean> callbackInfo)
```

The handler starts with `key != Hotkeys.OPEN_GUI_SCHEMATIC_VERIFIER.getKeybind()` and returns for any other keybind, so unrelated hotkeys are unaffected. It then resolves `DataManager.getSchematicPlacementManager().getSelectedSchematicPlacement()`; a null result — the common case with no placement selected — leaves the original handler to run.

For a selected placement, `LvcTrackingOverlayService.isSemanticTrackingPlacement(placement)` decides between the two behaviours. When it returns false, the method falls out without touching `callbackInfo`, Litematica opens its verifier, and the return value is whatever the original computes. When it returns true, the handler logs `opening Gitmatica Change Viewer for placement='{}'` with the placement name at info level, opens a new `GuiLvcChangeViewer` through `GuiBase.openGui`, and calls `callbackInfo.setReturnValue(true)` to cancel the original. The `action` parameter is not inspected: the redirect applies to whichever key action triggered the hotkey, matching Litematica's own handling of the same callback.
