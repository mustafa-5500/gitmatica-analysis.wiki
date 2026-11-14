# GitmaticaHudRenderer — Software Detailed Design

> **API Documentation:** [GitmaticaHudRenderer.md](./GitmaticaHudRenderer.md)  
> **Source File:** [GitmaticaHudRenderer.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaHudRenderer.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `onExtractGuiOverlayPost()`](#4-onextractguioverlaypost)
- [5. `getProfilerSectionSupplier()`](#5-getprofilersectionsupplier)


## Usage

This renderer is part of Gitmatica's client startup path: `GitmaticaInitialization.registerModHandlers()` constructs one instance and hands it to MaLiLib's `RenderEventHandler`, which calls it once per frame on the client render thread while the in-game HUD is drawn. Its only job is to give [`LvcGuiMessages`](../../gui/LvcGuiMessages.md) a draw hook for messages that were queued while no screen was open. The class is stateless, lives for the whole client session, and is never re-registered.

---

## 1. Overview

Gitmatica reports successes and failures through `LvcGuiMessages`. When a screen implementing MaLiLib's `IMessageConsumer` is open the message goes to that screen's message list; otherwise it is buffered in `LvcGuiMessages.IN_GAME_MESSAGES` and must be painted by something. `GitmaticaHudRenderer` is that something: an `IRenderer` whose `onExtractGuiOverlayPost` hook runs after the GUI overlay extraction and forwards to `LvcGuiMessages.renderInGameMessages`, which owns message expiry, the "a screen is open" guard, HUD-visibility checks, wrapping and drawing.

The class deliberately contains no rendering logic and no state. All policy (lifetime, centering, screen/HUD suppression) stays in `LvcGuiMessages`, so the renderer cannot drift from the message model. The second hook, `getProfilerSectionSupplier`, only labels the renderer for MaLiLib's profiler as `gitmatica_render_handler`.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaHudRenderer.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaHudRenderer.java
skinparam packageStyle rectangle

rectangle "GitmaticaHudRenderer.java" <<FileLevel>> as file_GitmaticaHudRenderer {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaHudRenderer {
    component "GitmaticaHudRenderer.java::<b>getProfilerSectionSupplier()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaHudRenderer.java::<b>onExtractGuiOverlayPost()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "renderInGameMessages()" as ext_1

m_2 --> ext_1
@enduml
```

PlantUML sources: [light theme](GitmaticaHudRenderer_decomposition_light.puml) · [dark theme](GitmaticaHudRenderer_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica;
```

```java
import java.util.function.Supplier;
```

```java
import net.minecraft.util.profiling.ProfilerFiller;

import fi.dy.masa.malilib.interfaces.IRenderer;
import fi.dy.masa.malilib.render.GuiContext;
import me.arnavpmr.lvc.LvcReference;
import me.arnavpmr.lvc.gui.LvcGuiMessages;
```

- Java (`Supplier`)  -  return type of the profiler-section hook.
- Minecraft (`ProfilerFiller`)  -  profiler argument in the overlay callback signature.
- MaLiLib (`IRenderer`, `GuiContext`)  -  the renderer callback interface and the draw context it receives.
- Gitmatica (`LvcReference`, `LvcGuiMessages`)  -  mod id for the profiler section name and the message renderer being delegated to.

The import list is intentionally small: the integration layer only bridges MaLiLib's event to the GUI package.

---

## 3. Class Declaration

```java
final class GitmaticaHudRenderer implements IRenderer
{
```

The class is package-private and `final`: it is an implementation detail of `me.arnavpmr.lvc.integration.litematica`, constructible only by [`GitmaticaInitialization`](./GitmaticaInitialization.md) in the same package, and not part of the addon-facing API. It implements MaLiLib's `IRenderer` and overrides exactly the two methods it needs.

---

## 4. `onExtractGuiOverlayPost()`

```java
public void onExtractGuiOverlayPost(GuiContext context, float partialTicks, ProfilerFiller profiler)
```

The method body is a single call, `LvcGuiMessages.renderInGameMessages(context)`; `partialTicks` and `profiler` are ignored. The callee never draws while a `Screen` is open (`GuiUtils.getCurrentScreen() != null`) or while the HUD is hidden (`ctx.mc().gui.hud.isHidden()`), and it removes expired messages before rendering, so the callback is cheap when nothing is queued. Exceptions are not caught here: a failure inside message drawing propagates to MaLiLib's render event.

---

## 5. `getProfilerSectionSupplier()`

```java
public Supplier<String> getProfilerSectionSupplier()
```

Returns a lambda that concatenates `LvcReference.MOD_ID` (`"gitmatica"`) with the literal `"_render_handler"`, producing the profiler section name `gitmatica_render_handler`. The supplier is created on each call and captures no state, matching MaLiLib's expectation that the section name is available before the frame is profiled.
