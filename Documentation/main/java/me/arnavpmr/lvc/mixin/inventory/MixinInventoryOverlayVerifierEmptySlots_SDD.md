# MixinInventoryOverlayVerifierEmptySlots — Software Detailed Design

> **API Documentation:** [MixinInventoryOverlayVerifierEmptySlots.md](./MixinInventoryOverlayVerifierEmptySlots.md)  
> **Source File:** [MixinInventoryOverlayVerifierEmptySlots.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinInventoryOverlayVerifierEmptySlots.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$allowVerifierGhostSlots()`](#4-gitmaticaallowverifierghostslots)


## Usage

`MixinInventoryOverlayVerifierEmptySlots` is applied by Mixin when malilib's `InventoryOverlay` class is loaded, which happens as soon as an overlay screen or Litematica's info overlay renders. Its single handler runs on the render thread inside `InventoryOverlay.renderInventoryStacks` and only reads one static field, so it must stay allocation-free and side-effect-free apart from that read. The class has no state and no lifecycle of its own.

---

## 1. Overview

When Litematica's verifier shows a container comparison, Gitmatica draws both sides of the comparison through malilib's `InventoryOverlay`. For the "found" side, a slot whose expected item is absent must still show the expected stack as a ghost; malilib, however, skips stacks that report `isEmpty()`, so a plain overlay would render an empty hole. `VerifierInventoryOverlay.renderSide` already brackets the nested `InventoryOverlay.renderInventoryStacks(...)` call by assigning `infoOverlayInstance = new VerifierInventoryOverlay(...)` before it and resetting it to `null` afterwards, which gives this redirect a precise "a verifier side is drawing right now" signal. The redirect flips `ItemStack.isEmpty()` to `false` only inside that bracket.

The class-level javadoc records why the mixin is optional and lower priority: the TechUtils mod redirects the same `ItemStack.isEmpty()` call at the default priority and always allows empty slots, so this class is a fallback for installs without TechUtils. `priority = 900` and `require = 0` make the redirect subordinate and non-fatal when the call site is already claimed or the descriptor changes. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinInventoryOverlayVerifierEmptySlots.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/inventory/MixinInventoryOverlayVerifierEmptySlots.java
skinparam packageStyle rectangle

rectangle "MixinInventoryOverlayVerifierEmptySlots.java" <<FileLevel>> as file_MixinInventoryOverlayVerifierEmptySlots {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinInventoryOverlayVerifierEmptySlots {
    component "MixinInventoryOverlayVerifierEmptySlots.java::<b>allowVerifierGhostSlots()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](MixinInventoryOverlayVerifierEmptySlots_decomposition_light.puml) · [dark theme](MixinInventoryOverlayVerifierEmptySlots_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.inventory;
```

```java
import net.minecraft.world.item.ItemStack;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Redirect;

import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryOverlay;
```

- `ItemStack` — the receiver type of the redirected `isEmpty()` invocation and the handler parameter.
- Mixin runtime (`Mixin`, `At`, `Redirect`) — declares the target class and the method-call redirect.
- Gitmatica ([`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md)) — supplies the `infoOverlayInstance` flag the redirect tests.

`fi.dy.masa.malilib.render.InventoryOverlay` is referenced by its fully qualified name in the `@Mixin` annotation instead of an import.

---

## 3. Class Declaration

```java
@Mixin(
        value = fi.dy.masa.malilib.render.InventoryOverlay.class,
        priority = 900)
abstract class MixinInventoryOverlayVerifierEmptySlots
{
```

`value` names malilib's `InventoryOverlay` as the target; `priority = 900` places the mixin below Mixin's default 1000, the ordering the javadoc relies on to stay a fallback to TechUtils' default-priority redirect. The class is `abstract` and package-private like the other Gitmatica mixins: Mixin transforms the target with it, and no Java code references it.

---

## 4. `gitmatica$allowVerifierGhostSlots()`

```java
@Redirect(
        method = "renderInventoryStacks(Lfi/dy/masa/malilib/render/GuiContext;Lfi/dy/masa/malilib/render/InventoryOverlayType;Lnet/minecraft/world/Container;IIIIILjava/util/Set;DD)V",
        at = @At(
                value = "INVOKE",
                target = "Lnet/minecraft/world/item/ItemStack;isEmpty()Z"),
        require = 0)
private static boolean gitmatica$allowVerifierGhostSlots(ItemStack stack)
```

The `method` descriptor selects the eleven-argument overload — `GuiContext`, `InventoryOverlayType`, `Container`, five `int`s (x, y, slots per row, start index, count), `Set<Integer>` of disabled slots and two `double`s (mouse x/y) — which is the overload `VerifierInventoryOverlay.renderSide` calls, so the redirect only affects inventory grids drawn through that path. The handler is `static` and receives the `ItemStack` receiver as its parameter, the shape Mixin requires for an instance invocation inside a static target method.

It returns `VerifierInventoryOverlay.infoOverlayInstance == null && stack.isEmpty()`: while `renderSide` has a preview instance installed the answer is `false`, letting the render loop draw the slot and Gitmatica's substituted expected stack; at all other times it is the untouched `isEmpty()` value. `require = 0` is deliberate — if malilib renames or re-signatures the overload, or another mod has already redirected this invocation, the mixin still applies and simply loses the ghost-slot behavior.
