# MixinGuiGraphicsExtractorVerifierInventory — Software Detailed Design

> **API Documentation:** [MixinGuiGraphicsExtractorVerifierInventory.md](./MixinGuiGraphicsExtractorVerifierInventory.md)  
> **Source File:** [MixinGuiGraphicsExtractorVerifierInventory.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinGuiGraphicsExtractorVerifierInventory.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica_trackTransparentVerifierItem()`](#4-gitmatica_tracktransparentverifieritem)
- [5. `gitmatica_fillTransparentVerifierItem()`](#5-gitmatica_filltransparentverifieritem)
- [6. `gitmatica_blitTransparentVerifierItem()`](#6-gitmatica_blittransparentverifieritem)
- [7. `gitmatica_textTransparentVerifierItem()`](#7-gitmatica_texttransparentverifieritem)


## Usage

The mixin is applied to `net.minecraft.client.gui.GuiGraphicsExtractor` at class load and is never instantiated by Gitmatica code. The extractor is the GUI-thread object every screen draws through, so the four hooks fire for all GUI drawing; each checks `VerifierInventoryOverlay.isRenderingTransparentItem`, which the container-screen mixin sets around a ghost item and clears after the slot, so the hooks are effectively no-ops for normal drawing. The item-state hook cooperates with a second mixin on `GuiRenderer` that applies the alpha at submit time; the two are decoupled through the static `transparentItemStates` set.

---

## 1. Overview

When the verifier inventory overlay replaces a slot's missing item with the expected one, the item must look like a preview, not like a real item. The item is drawn through several different primitives  -  `item(...)` which submits a `GuiItemRenderState`, rectangle fills for slot tints and item backgrounds, texture blits for sprites, and text for stack counts  -  and each needs its own alpha treatment. Rather than modifying the overlay's drawing code, this mixin wraps the primitives at the extractor level, so any path that draws while the flag is set is faded consistently.

Collaborators: [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md) (`isRenderingTransparentItem`, `transparentItemStates`, `MISSING_ITEM_ALPHA = 0.5F`), `ARGB` (`color` and `scaleRGB`), `RenderPipeline`/`BlendFactor` for the blend-dependent choice in the blit hook, and `MixinGuiRendererVerifierInventory`, which drains `transparentItemStates` when it submits the item's atlas blit and clears the set after `GuiRenderer.render()`.

Invariants: every hook calls `original` exactly once, with the same arguments apart from the adjusted colour, so geometry, ordering, and scissor state are unchanged; the mutation window is a single slot extraction because the container-screen hook calls `finalizeDrawStack()` on return.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinGuiGraphicsExtractorVerifierInventory.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/inventory/MixinGuiGraphicsExtractorVerifierInventory.java
skinparam packageStyle rectangle

rectangle "MixinGuiGraphicsExtractorVerifierInventory.java" <<FileLevel>> as file_MixinGuiGraphicsExtractorVerifierInventory {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinGuiGraphicsExtractorVerifierInventory {
    component "MixinGuiGraphicsExtractorVerifierInventory.java::<b>gitmatica_blitTransparentVerifierItem()</b>" <<FunctionLevel>> as m_1
    component "MixinGuiGraphicsExtractorVerifierInventory.java::<b>gitmatica_fillTransparentVerifierItem()</b>" <<FunctionLevel>> as m_2
    component "MixinGuiGraphicsExtractorVerifierInventory.java::<b>gitmatica_textTransparentVerifierItem()</b>" <<FunctionLevel>> as m_3
    component "MixinGuiGraphicsExtractorVerifierInventory.java::<b>gitmatica_trackTransparentVerifierItem()</b>" <<FunctionLevel>> as m_4
  }
}

@enduml
```

PlantUML sources: [light theme](MixinGuiGraphicsExtractorVerifierInventory_decomposition_light.puml) · [dark theme](MixinGuiGraphicsExtractorVerifierInventory_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.inventory;
```

```java
import com.llamalad7.mixinextras.injector.wrapmethod.WrapMethod;
import com.llamalad7.mixinextras.injector.wrapoperation.Operation;
import com.mojang.blaze3d.pipeline.RenderPipeline;
import com.mojang.blaze3d.platform.BlendFactor;
import com.mojang.blaze3d.textures.GpuSampler;
import com.mojang.blaze3d.textures.GpuTextureView;
import net.minecraft.client.gui.Font;
import net.minecraft.client.gui.GuiGraphicsExtractor;
import net.minecraft.client.gui.render.TextureSetup;
import net.minecraft.client.renderer.state.gui.GuiItemRenderState;
import net.minecraft.util.ARGB;
import net.minecraft.util.FormattedCharSequence;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.ModifyArg;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryOverlay;
```

- MixinExtras (`WrapMethod`, `Operation`)  -  wrap the three private draw primitives so the original is called with adjusted arguments; `ModifyArg` from Spigot mixin rewrites the item-state argument.
- `com.mojang.blaze3d.*`  -  `RenderPipeline` (also the blend-function source), `BlendFactor` (alpha destination factor test), and the texture view/sampler parameters of the blit.
- `net.minecraft.*`  -  the target `GuiGraphicsExtractor`, the `Font`/`FormattedCharSequence` text parameters, `TextureSetup`, `GuiItemRenderState`, and `ARGB` for colour math.
- `VerifierInventoryOverlay`  -  supplies the transparency flag, the alpha factor, and the recorded item states.

---

## 3. Class Declaration

```java
@Mixin(GuiGraphicsExtractor.class)
public class MixinGuiGraphicsExtractorVerifierInventory
{
```

`@Mixin` targets the GUI extraction helper. Unlike the other Gitmatica mixins this class is `public`; it declares no shadowed members and needs no target superclass, so the package-private, non-instantiable shape used elsewhere is not required here. It has no fields and no constructor. `@WrapMethod` is used instead of `@Inject` because the primitives must always run, with a possibly modified colour, and their `void` result must be preserved; `@ModifyArg` is used for the item state because only the argument changes, not the call.

---

## 4. `gitmatica_trackTransparentVerifierItem()`

```java
@ModifyArg(method = "item(Lnet/minecraft/world/entity/LivingEntity;Lnet/minecraft/world/level/Level;Lnet/minecraft/world/item/ItemStack;III)V",
           at = @At(value = "INVOKE", target = "Lnet/minecraft/client/renderer/state/gui/GuiRenderState;addItem(Lnet/minecraft/client/renderer/state/gui/GuiItemRenderState;)V"),
           index = 0)
private GuiItemRenderState gitmatica_trackTransparentVerifierItem(GuiItemRenderState original)
```

Modifies argument `0` of the single `addItem` call inside `GuiGraphicsExtractor.item(...)`. When `VerifierInventoryOverlay.isRenderingTransparentItem` is `true`, the state is added to `VerifierInventoryOverlay.transparentItemStates`; the state itself is returned unchanged, so this hook only records identity. The record is needed because item geometry is deferred: `GuiGraphicsExtractor` submits states, and `GuiRenderer` later turns them into blits, at which point the extractor's flag has already been reset. `transparentItemStates` is a reference-identity set, so exactly the submitted instances are matched.

---

## 5. `gitmatica_fillTransparentVerifierItem()`

```java
@WrapMethod(method = "innerFill(Lcom/mojang/blaze3d/pipeline/RenderPipeline;Lnet/minecraft/client/gui/render/TextureSetup;IIIIILjava/lang/Integer;)V")
private void gitmatica_fillTransparentVerifierItem(...)
```

Wraps the fill primitive used for slot backgrounds, tints, and item-count backdrops. Where the flag is set, both colours are rebuilt with `ARGB.color(Math.round(ARGB.alpha(color) * VerifierInventoryOverlay.MISSING_ITEM_ALPHA), color)`, which replaces only the alpha channel, so a translucent red slot tint stays red but becomes half as opaque. A `null` `color2` stays `null`, because only non-null values are rewritten. The wrapped call is always made.

---

## 6. `gitmatica_blitTransparentVerifierItem()`

```java
@WrapMethod(method = "innerBlit(Lcom/mojang/blaze3d/pipeline/RenderPipeline;Lcom/mojang/blaze3d/textures/GpuTextureView;Lcom/mojang/blaze3d/textures/GpuSampler;IIIIFFFFI)V")
private void gitmatica_blitTransparentVerifierItem(...)
```

Wraps the textured blit. The alpha channel is only a usable dimming control when the pipeline actually blends with it, so the hook inspects `pipeline.getColorTargetState().blendFunction()`: if a blend function is present and its `alpha().destFactor()` is `BlendFactor.ZERO`, the destination alpha ignores the source alpha and `ARGB.scaleRGB(color, MISSING_ITEM_ALPHA)` is applied to darken the sprite instead; otherwise `ARGB.color(Math.round(ARGB.alpha(color) * MISSING_ITEM_ALPHA), color)` is used. When the flag is clear the colour is forwarded unchanged.

---

## 7. `gitmatica_textTransparentVerifierItem()`

```java
@WrapMethod(method = "text(Lnet/minecraft/client/gui/Font;Lnet/minecraft/util/FormattedCharSequence;IIIZ)V")
private void gitmatica_textTransparentVerifierItem(...)
```

Wraps text drawing so stack counts and labels drawn on the ghost item fade with it: while the flag is set the colour's alpha is halved with `ARGB.color(Math.round(ARGB.alpha(color) * MISSING_ITEM_ALPHA), color)`. The shadow flag and all coordinates are forwarded unchanged, and the original is always called, so normal GUI text outside a ghost item is unaffected.
