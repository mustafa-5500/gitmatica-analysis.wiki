# MixinInventoryOverlayVerifierInventory — Software Detailed Design

> **API Documentation:** [MixinInventoryOverlayVerifierInventory.md](./MixinInventoryOverlayVerifierInventory.md)  
> **Source File:** [MixinInventoryOverlayVerifierInventory.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinInventoryOverlayVerifierInventory.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica_shareVerifierInventorySlot()`](#4-gitmatica_shareverifierinventoryslot)
- [5. `gitmatica_drawVerifierInventoryOverlay()`](#5-gitmatica_drawverifierinventoryoverlay)
- [6. `gitmatica_delayVerifierInventoryTooltip()`](#6-gitmatica_delayverifierinventorytooltip)
- [7. `gitmatica_cleanVerifierInventoryOverlay()`](#7-gitmatica_cleanverifierinventoryoverlay)


## Usage

Mixin applies this class to malilib's `InventoryOverlay` when that class is loaded, which happens as soon as an inventory screen or Litematica's info overlay renders. All four handlers are `static` because the target `renderInventoryStacks` overload is static, and they run on the client render thread inside the per-side render call that `VerifierInventoryOverlay.renderPreviewTooltip` makes through `renderSide`. The handlers own no state: they read and write the static preview fields of [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md) plus the per-invocation `@Share` local.

---

## 1. Overview

Litematica's verifier inventory preview draws the expected and found inventories side by side through malilib's `InventoryOverlay.renderInventoryStacks`. That renderer only understands a `Container`; it has no notion of a diff, a ghost item, or a per-slot status. `VerifierInventoryOverlay.renderSide` therefore brackets its nested `renderInventoryStacks` call with `infoOverlayInstance = new VerifierInventoryOverlay(preview, colorSlots)` before the call and `infoOverlayInstance = null` after it, and `drawStackInternal` uses that instance to draw the slot background from `VerifierInventorySlotDiff` and to return a copy of the expected stack for `REMOVED` slots while setting `isRenderingTransparentItem`.

This mixin supplies the hook points inside the static overlay routine that make that substitution possible. Three separate facts have to travel between malilib's loop iterations: the slot index (the wrapped `renderStackAt` call does not receive it), the stack to draw (which the preview may replace), and the hovered stack (which must be drawn only once, after both sides, instead of once per side). The first is carried by a `@Share("slotIndex")` `LocalIntRef` written in the `getItem` wrap, the second is produced by wrapping `renderStackAt`, and the third by a conditional wrap of `renderStackToolTipStyled` around `renderPreviewTooltip`'s `delayRenderingHoveredStack` bracket.

The `@Share` key `"slotIndex"` is written by the `Container.getItem` wrap and read by the `renderStackAt` wrap; MixinExtras requires all handlers that use a share to be declared on the same target method, which is why all four hooks carry the full eleven-argument `renderInventoryStacks` descriptor. The synthetic `Slot(null, slotIndex.get(), (int) x, (int) y)` passed to `drawStackInternal` has a `null` container deliberately: only `getContainerSlot()`, `slot.x` and `slot.y` are consumed, so no real inventory is needed and the `(int)` casts keep the overlay rectangle aligned with the slot origin.

The class declares no fields and no constructor. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinInventoryOverlayVerifierInventory.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/inventory/MixinInventoryOverlayVerifierInventory.java
skinparam packageStyle rectangle

rectangle "MixinInventoryOverlayVerifierInventory.java" <<FileLevel>> as file_MixinInventoryOverlayVerifierInventory {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinInventoryOverlayVerifierInventory {
    component "MixinInventoryOverlayVerifierInventory.java::<b>gitmatica_cleanVerifierInventoryOverlay()</b>" <<FunctionLevel>> as m_1
    component "MixinInventoryOverlayVerifierInventory.java::<b>gitmatica_delayVerifierInventoryTooltip()</b>" <<FunctionLevel>> as m_2
  }
}

@enduml
```

PlantUML sources: [light theme](MixinInventoryOverlayVerifierInventory_decomposition_light.puml) · [dark theme](MixinInventoryOverlayVerifierInventory_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.inventory;
```

```java
import com.llamalad7.mixinextras.injector.v2.WrapWithCondition;
import com.llamalad7.mixinextras.injector.wrapoperation.Operation;
import com.llamalad7.mixinextras.injector.wrapoperation.WrapOperation;
import com.llamalad7.mixinextras.sugar.Share;
import com.llamalad7.mixinextras.sugar.ref.LocalIntRef;
import net.minecraft.world.Container;
import net.minecraft.world.inventory.Slot;
import net.minecraft.world.item.ItemStack;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryOverlay;
import fi.dy.masa.malilib.render.GuiContext;
```

- MixinExtras injectors (`WrapWithCondition`, `WrapOperation`, `Operation`)  -  replace the `getItem` and `renderStackAt` calls and gate the tooltip call.
- MixinExtras sugar (`Share`, `LocalIntRef`)  -  carry the slot index from the `getItem` wrap to the `renderStackAt` wrap within one invocation.
- Minecraft (`Container`, `Slot`, `ItemStack`)  -  receiver and parameter types of the wrapped calls, plus the synthetic `Slot` handed to the preview.
- Mixin runtime (`Mixin`, `At`, `Inject`, `CallbackInfo`)  -  target declaration and the end-of-method cleanup hook.
- malilib `GuiContext`  -  drawing context forwarded to the original render call.
- Gitmatica [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md)  -  preview instance, deferred hovered stack and transparency flag read by the handlers.

`fi.dy.masa.malilib.render.InventoryOverlay` is referenced by its fully qualified name in the `@Mixin` annotation and in the `target` strings instead of an import, so the class file does not link against a malilib name that Mixin itself only resolves at transform time.

---

## 3. Class Declaration

```java
@Mixin(value = fi.dy.masa.malilib.render.InventoryOverlay.class)
public class MixinInventoryOverlayVerifierInventory
{
```

`value` names malilib's `InventoryOverlay` as the target. The class is `public` and non-abstract — the only Gitmatica mixin in this package that is not `abstract` — and declares no instance state: every handler is `static`, matching the static `renderInventoryStacks` overload it hooks. Because the target is resolved through the annotation's `value`, Mixin can merge the handlers even though the mixin class is public; Gitmatica code never constructs or references it.

---

## 4. `gitmatica_shareVerifierInventorySlot()`

```java
@WrapOperation(method = "renderInventoryStacks(Lfi/dy/masa/malilib/render/GuiContext;Lfi/dy/masa/malilib/render/InventoryOverlayType;Lnet/minecraft/world/Container;IIIIILjava/util/Set;DD)V",
               at = @At(value = "INVOKE", target = "Lnet/minecraft/world/Container;getItem(I)Lnet/minecraft/world/item/ItemStack;"))
private static ItemStack gitmatica_shareVerifierInventorySlot(Container instance, int i, Operation<ItemStack> original, @Share("slotIndex") LocalIntRef slotIndex)
```

The `method` descriptor selects the eleven-argument overload — `GuiContext`, `InventoryOverlayType`, `Container`, five `int`s, `Set<Integer>` of disabled slots and two `double`s of mouse position — which is exactly the overload `VerifierInventoryOverlay.renderSide` calls, so the hook never sees grids drawn by other malilib code paths. The wrap targets the `Container.getItem(int)` invocation that the loop performs once per slot, before any empty-slot decision.

The handler writes `i` into the `@Share("slotIndex")` reference and returns `original.call(instance, i)` unchanged. It does not alter rendering or inventory content; its only job is to make the slot index observable to the later `renderStackAt` wrap, because that call's argument list contains the x/y pixel position but not the container slot. The share is keyed per invocation of the target method, so nested or re-entrant overlay calls cannot observe each other's index.

---

## 5. `gitmatica_drawVerifierInventoryOverlay()`

```java
@WrapOperation(method = "renderInventoryStacks(Lfi/dy/masa/malilib/render/GuiContext;Lfi/dy/masa/malilib/render/InventoryOverlayType;Lnet/minecraft/world/Container;IIIIILjava/util/Set;DD)V",
               at = @At(value = "INVOKE", target = "Lfi/dy/masa/malilib/render/InventoryOverlay;renderStackAt(Lfi/dy/masa/malilib/render/GuiContext;Lnet/minecraft/world/item/ItemStack;FFFDD)V"))
private static void gitmatica_drawVerifierInventoryOverlay(GuiContext ctx, ItemStack stack, float x, float y, float scale, double mouseX, double mouseY,
                                                            Operation<Void> original, @Share("slotIndex") LocalIntRef slotIndex)
```

This is the substitution point. With `VerifierInventoryOverlay.infoOverlayInstance != null`, the handler asks the installed preview to process the slot via `drawStackInternal`, passing a synthetic `Slot` whose null container is safe because `drawStackInternal` reads only `getContainerSlot()`, `slot.x` and `slot.y`. The cast `(int) x` / `(int) y` is what makes the rectangle math land on the same pixel grid malilib uses for the item.

`drawStackInternal` returns the input stack for `MATCH` slots, paints `diff.getOverlayColor()` for every non-matching diff, and for `REMOVED` slots with a non-empty expected stack sets `isRenderingTransparentItem = true` and returns `expected.copy()`. The handler then calls `original.call(...)` with whatever stack came back and immediately calls `finalizeDrawStackInternal()` so the transparency flag covers only this one stack submission. When no preview instance is installed, the handler is a pass-through and `Info` overlays outside the verifier keep their original behaviour.

---

## 6. `gitmatica_delayVerifierInventoryTooltip()`

```java
@WrapWithCondition(method = "renderInventoryStacks(Lfi/dy/masa/malilib/render/GuiContext;Lfi/dy/masa/malilib/render/InventoryOverlayType;Lnet/minecraft/world/Container;IIIIILjava/util/Set;DD)V",
                   at = @At(value = "INVOKE", target = "Lfi/dy/masa/malilib/render/InventoryOverlay;renderStackToolTipStyled(Lfi/dy/masa/malilib/render/GuiContext;IILnet/minecraft/world/item/ItemStack;)V"))
private static boolean gitmatica_delayVerifierInventoryTooltip(GuiContext ctx, int x, int y, ItemStack stack)
```

`renderPreviewTooltip` installs two inventory grids (expected then found). If each grid drew the hovered item's tooltip at the end of its own `renderInventoryStacks`, the tooltip would be painted twice, partially under the second grid. The handler prevents that: while `delayRenderingHoveredStack` is true it saves the stack in `hoveredStackToRender` and returns `false` so the call is skipped; `renderPreviewTooltip` later draws the saved stack once with `InventoryOverlay.renderStackToolTipStyled` and nulls the field. Returning `true` outside the bracket keeps every other overlay's tooltip exactly where malilib draws it.

Only the return value controls the call — the arguments are not modified and the item stack is not copied. Because the condition wrapper runs at each of the tooltip call sites in the target method, it only matters that the verifier preview path is the one `renderSide` uses; other callers of `renderInventoryStacks` never set `delayRenderingHoveredStack`.

---

## 7. `gitmatica_cleanVerifierInventoryOverlay()`

```java
@Inject(method = "renderInventoryStacks(Lfi/dy/masa/malilib/render/GuiContext;Lfi/dy/masa/malilib/render/InventoryOverlayType;Lnet/minecraft/world/Container;IIIIILjava/util/Set;DD)V", at = @At("RETURN"))
private static void gitmatica_cleanVerifierInventoryOverlay(CallbackInfo ci)
```

The hook runs once on every normal return from the overlay routine and sets `VerifierInventoryOverlay.infoOverlayInstance = null`. `renderSide` already clears the field after its own call, so this is defence in depth: if malilib returns early, the static preview would otherwise stay installed and the next unrelated overlay would be painted with verifier colours. The injection uses `RETURN` rather than `TAIL` so it fires on all normal return paths, not only the fall-through end of the method.
