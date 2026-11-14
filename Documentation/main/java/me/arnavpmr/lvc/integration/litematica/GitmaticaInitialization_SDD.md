# GitmaticaInitialization — Software Detailed Design

> **API Documentation:** [GitmaticaInitialization.md](./GitmaticaInitialization.md)  
> **Source File:** [GitmaticaInitialization.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaInitialization.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `registerModHandlers()`](#4-registermodhandlers)


## Usage

`GitmaticaInitialization` is created and registered in `Gitmatica.onInitialize` through `InitializationHandler.getInstance().registerInitializationHandler(new GitmaticaInitialization())`, and MaLiLib invokes `registerModHandlers` once during client startup, before any world is loaded. The instance has no fields and no lifecycle beyond that single call; the config handler, config screen factory, keybind provider, HUD renderer, and world-load listener it registers remain active for the whole client session. All work is registration on the client thread, with no async JGit work, task scheduling, or epoch coupling.

---

## 1. Overview

`GitmaticaInitialization` is the one place where Gitmatica attaches itself to the public MaLiLib surfaces: configuration, the config screen registry, keybinds, the in-game HUD renderer, and the world-load lifecycle. It exists so the Fabric entrypoint stays a thin bootstrap (`Gitmatica.onInitialize` registers this handler and then runs the optional mixin audit) and so every public registration can be audited in a single method. Litematica itself is never re-initialized or replaced here; its internals are reached only through narrow mixins, which is why every call in `registerModHandlers` targets MaLiLib APIs.

Ordering inside the method matters. `LvcConfigs.init()` runs before the config handler and screen factory are registered, so the debug-logging flag and its change callback are installed before the config handler can read or write the config file; the keybind provider is registered before `LvcKeyCallbacks.init()` attaches callbacks to the same hotkeys; and a single `GitmaticaWorldLoadListener` instance is shared between the pre and post hooks so both callbacks operate on the same stateless object. The registration targets are MaLiLib singletons (`ConfigManager.getInstance()`, `InputEventHandler.getKeybindManager()`, `RenderEventHandler.getInstance()`, `WorldLoadHandler.getInstance()`, and the static `Registry.CONFIG_SCREEN`), so exactly one handler exists per target. There is no exception handling: a collaborator failure leaves startup partially registered and propagates out of MaLiLib initialization.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaInitialization.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaInitialization.java
skinparam packageStyle rectangle

rectangle "GitmaticaInitialization.java" <<FileLevel>> as file_GitmaticaInitialization {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaInitialization {
    component "GitmaticaInitialization.java::<b>registerModHandlers()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "getInstance()" as ext_2
cloud "init()" as ext_1

m_1 --> ext_1
m_1 --> ext_2
@enduml
```

PlantUML sources: [light theme](GitmaticaInitialization_decomposition_light.puml) · [dark theme](GitmaticaInitialization_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica;
```

```java
import fi.dy.masa.malilib.config.ConfigManager;
import fi.dy.masa.malilib.event.InputEventHandler;
import fi.dy.masa.malilib.event.RenderEventHandler;
import fi.dy.masa.malilib.event.WorldLoadHandler;
import fi.dy.masa.malilib.interfaces.IInitializationHandler;
import fi.dy.masa.malilib.registry.Registry;
import fi.dy.masa.malilib.util.data.ModInfo;
import me.arnavpmr.lvc.LvcReference;
import me.arnavpmr.lvc.config.LvcConfigs;
import me.arnavpmr.lvc.config.LvcInputHandler;
import me.arnavpmr.lvc.config.LvcKeyCallbacks;
import me.arnavpmr.lvc.gui.GuiLvcConfigs;
```

- MaLiLib config, event, registry, and interface types (`ConfigManager`, `InputEventHandler`, `RenderEventHandler`, `WorldLoadHandler`, `IInitializationHandler`, `Registry`, `ModInfo`)  -  the public registration surfaces and the handler contract.
- Gitmatica config and GUI types (`LvcReference`, `LvcConfigs`, `LvcInputHandler`, `LvcKeyCallbacks`, `GuiLvcConfigs`)  -  the mod identity, config handler, keybind provider/callbacks, and config screen factory being registered.
- `GitmaticaHudRenderer` and `GitmaticaWorldLoadListener` are in the same package and need no import.

---

## 3. Class Declaration

```java
public final class GitmaticaInitialization implements IInitializationHandler
{
```

`final` with no fields: a one-shot registration handler that implements MaLiLib's `IInitializationHandler` contract (`registerModHandlers`) and has no extension point beyond that interface.

---

## 4. `registerModHandlers()`

```java
public void registerModHandlers()
```

Runs the registration sequence in source order. First `LvcConfigs.init()` installs the debug-logging state and its value-change callback, then a fresh `LvcConfigs` is registered with `ConfigManager.getInstance().registerConfigHandler(LvcReference.MOD_ID, ...)` so MaLiLib can load and save `gitmatica.json`. Next `Registry.CONFIG_SCREEN.registerConfigScreenFactory` receives a `ModInfo` built from `LvcReference.MOD_ID` and `LvcReference.MOD_NAME` with `GuiLvcConfigs::new` as the screen factory, which adds Gitmatica to the config-screen list. Keybind setup follows: `InputEventHandler.getKeybindManager().registerKeybindProvider(LvcInputHandler.getInstance())` makes the provider's hotkeys known to MaLiLib, and `LvcKeyCallbacks.init()` attaches the shared `ProjectHotkeyCallback` to every hotkey in `LvcHotkeys.HOTKEY_LIST`.

The final two registrations wire rendering and world lifecycle. `RenderEventHandler.getInstance().registerInGameGuiRenderer(new GitmaticaHudRenderer())` adds the overlay renderer that forwards to `LvcGuiMessages.renderInGameMessages`, and a single `new GitmaticaWorldLoadListener()` is stored in a local and registered with both `registerWorldLoadPreHandler` and `registerWorldLoadPostHandler` on `WorldLoadHandler.getInstance()`, so the same instance receives both phases. The method returns nothing, keeps no reference to the created objects, and has no error handling: any thrown exception escapes `registerModHandlers` and aborts mod initialization after the earlier registrations have already taken effect.
