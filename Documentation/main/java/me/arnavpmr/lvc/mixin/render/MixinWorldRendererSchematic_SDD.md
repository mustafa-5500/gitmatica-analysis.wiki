# MixinWorldRendererSchematic — Software Detailed Design

> **API Documentation:** [MixinWorldRendererSchematic.md](./MixinWorldRendererSchematic.md)  
> **Source File:** [MixinWorldRendererSchematic.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/render/MixinWorldRendererSchematic.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$normalDepthForFilteredBase()` (ConfigBooleanHotkeyed)](#4-gitmaticanormaldepthforfilteredbase-configbooleanhotkeyed)
- [5. `gitmatica$normalDepthForFilteredBase()` (IKeybind)](#5-gitmaticanormaldepthforfilteredbase-ikeybind)
- [6. `gitmatica$hasActiveFilter()`](#6-gitmaticahasactivefilter)


## Usage

Mixin applies this class to Litematica's `WorldRendererSchematic` at class load; the redirects run on the client render thread while the schematic overlay is rendered for the current frame. The class is stateless and holds no cached placement or filter — every call re-reads `DataManager` and the verifier's current filter, so a filter change made through the change viewer takes effect on the next frame. Gitmatica code never constructs or calls it.

---

## 1. Overview

Litematica's verifier can draw its mismatch markers through blocks while an option is enabled and its hotkey is held. Gitmatica's change viewer narrows the verifier to a filtered subset of mismatches, and the filtered-out positions must not stay visible through terrain: doing so would hide which changes the filter actually selected. The class javadoc states the contract directly — keep filtered-out changes at normal depth while the render-through hotkey is held, and let the verifier marker pass render the included changes through blocks using the filtered positions.

The mixin enforces that contract at the two reads that `WorldRendererSchematic.renderBlockOverlay` performs for the through-blocks path, the `ConfigBooleanHotkeyed` value and the `IKeybind` held state. Both redirects funnel through `gitmatica$hasActiveFilter()`, which resolves the selected placement from `DataManager.getSchematicPlacementManager()`, requires `placement.hasVerifier()`, and then reads the extension's `gitmatica$getRenderThroughMismatchFilter()` — a [`VerifierRenderFilter`](../../integration/litematica/verifier/VerifierRenderFilter.md) whose `active` flag decides the answer. With no selection or no verifier the helper returns `false`, so both redirects reproduce the target's original values and unmodified Litematica behaviour.

`GitmaticaVerifiers.extension` throws `IllegalStateException("Gitmatica verifier mixin was not applied")` if the verifier mixin is absent. That failure is unreachable in a correctly installed build because the verifier mixin is listed as a required mixin, and the `hasVerifier()` guard additionally keeps the call off placements that never had a verifier. The class declares no fields and no constructor. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinWorldRendererSchematic.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/render/MixinWorldRendererSchematic.java
skinparam packageStyle rectangle

rectangle "MixinWorldRendererSchematic.java" <<FileLevel>> as file_MixinWorldRendererSchematic {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinWorldRendererSchematic {
    component "MixinWorldRendererSchematic.java::<b>hasActiveFilter()</b>" <<FunctionLevel>> as m_1
    component "MixinWorldRendererSchematic.java::<b>normalDepthForFilteredBase()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "active()" as ext_3
cloud "extension()" as ext_1
cloud "getRenderThroughMismatchFilter()" as ext_2

m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
m_2 <--> m_1
@enduml
```

PlantUML sources: [light theme](MixinWorldRendererSchematic_decomposition_light.puml) · [dark theme](MixinWorldRendererSchematic_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.render;
```

```java
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Redirect;

import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.render.schematic.WorldRendererSchematic;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.malilib.config.options.ConfigBooleanHotkeyed;
import fi.dy.masa.malilib.hotkeys.IKeybind;
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifiers;
```

- Mixin runtime (`Mixin`, `At`, `Redirect`)  -  target class and the two invocation redirects.
- Litematica (`DataManager`, `WorldRendererSchematic`, `SchematicPlacement`)  -  the target renderer, the selected-placement lookup and its type.
- malilib (`ConfigBooleanHotkeyed`, `IKeybind`)  -  the receiver types of the two redirected calls.
- Gitmatica [`GitmaticaVerifiers`](../../integration/litematica/verifier/GitmaticaVerifiers.md)  -  obtains the `GitmaticaVerifier` extension that exposes the render filter.

---

## 3. Class Declaration

```java
@Mixin(WorldRendererSchematic.class)
abstract class MixinWorldRendererSchematic
{
```

The `@Mixin` annotation names Litematica's schematic world renderer as the target. The class is package-private and `abstract`, the conventional shape for a handler-only mixin: Mixin merges the redirects into the target instance, no Java code references the type, and declaring it `abstract` documents that it is never instantiated on its own.

---

## 4. `gitmatica$normalDepthForFilteredBase()` (ConfigBooleanHotkeyed)

```java
@Redirect(
        method = "renderBlockOverlay",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/malilib/config/options/ConfigBooleanHotkeyed;getBooleanValue()Z"))
private boolean gitmatica$normalDepthForFilteredBase(
        ConfigBooleanHotkeyed option)
```

The redirect matches the boolean getter by its owner and descriptor, so it only affects the option read inside `renderBlockOverlay`. The handler evaluates `gitmatica$hasActiveFilter()` first and returns `false` when a filter is active, otherwise it returns `option.getBooleanValue()`. Returning `false` is what forces the base overlay down to normal depth: Litematica treats the combination of this option and the held hotkey as "render through blocks", and suppressing either operand suppresses that path.

The option object itself is never mutated; the redirect changes only the value the target method observes for this call, so a player's configured setting is restored automatically as soon as the filter is cleared.

---

## 5. `gitmatica$normalDepthForFilteredBase()` (IKeybind)

```java
@Redirect(
        method = "renderBlockOverlay",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/malilib/hotkeys/IKeybind;isKeybindHeld()Z"))
private boolean gitmatica$normalDepthForFilteredBase(IKeybind keybind)
```

The second redirect covers the hotkey half of the same decision. While a filter is active it answers `false`, so holding the render-through hotkey cannot re-enable through-blocks drawing for filtered-out changes; with no active filter it returns `keybind.isKeybindHeld()` and the target method sees the real hold state.

Both redirects share the same handler name and are disambiguated by their parameter type. They are deliberately independent: Litematica reads the option and the keybind separately, and a build that changes one call site still gets the other half of the behaviour.

---

## 6. `gitmatica$hasActiveFilter()`

```java
private boolean gitmatica$hasActiveFilter()
```

The helper resolves the current selection through `DataManager.getSchematicPlacementManager().getSelectedSchematicPlacement()` and short-circuits with `false` when the result is null or `placement.hasVerifier()` is false — the common case while the player looks at an overlay for an untracked placement. For a verifier placement it obtains the `GitmaticaVerifier` view with `GitmaticaVerifiers.extension(placement.getSchematicVerifier())` and returns `gitmatica$getRenderThroughMismatchFilter().active()`.

The method is called twice per redirected pair per frame (once from each redirect) and performs no caching, so it always reflects the filter most recently installed by `gitmatica$setRenderThroughMismatchFilter` or cleared by `gitmatica$clearRenderThroughMismatchFilter`. The returned record is immutable, so reading it twice within a frame cannot observe a half-updated filter.
