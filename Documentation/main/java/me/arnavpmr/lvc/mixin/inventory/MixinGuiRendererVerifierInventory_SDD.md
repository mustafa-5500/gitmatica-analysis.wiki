# MixinGuiRendererVerifierInventory — Software Detailed Design

> **API Documentation:** [MixinGuiRendererVerifierInventory.md](./MixinGuiRendererVerifierInventory.md)  
> **Source File:** [MixinGuiRendererVerifierInventory.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinGuiRendererVerifierInventory.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica_clearTransparentVerifierItemStates()`](#4-gitmatica_cleartransparentverifieritemstates)
- [5. `gitmatica_makeVerifierItemAtlasTransparent()`](#5-gitmatica_makeverifieritematlastransparent)


## Usage

Mixin applies this class to Minecraft's `GuiRenderer` at class load, and both hooks run on the client render thread — one during the per-frame GUI item submission, one after the frame's render pass. The class has no lifecycle or state of its own; its state is the static `VerifierInventoryOverlay.transparentItemStates` set, which another mixin populates during item extraction. Nothing in Gitmatica constructs or calls the class.

---

## 1. Overview

When a verifier inventory slot has a `REMOVED` diff with a non-empty expected stack, `VerifierInventoryOverlay.drawStackInternal` returns `expected.copy()` and sets `isRenderingTransparentItem` for the duration of that one `renderStackAt` call. That flag is consumed immediately downstream by `MixinGuiGraphicsExtractorVerifierInventory`, which records the resulting `GuiItemRenderState` in `transparentItemStates` while it is true. The problem is that by the time the item reaches `GuiRenderer.submitBlitFromItemAtlas`, the stack has become an atlas blit with no memory of the flag, so the alpha information has to be re-attached at render-state construction.

This class does that re-attachment. It wraps the `new BlitRenderState(...)` expression in `submitBlitFromItemAtlas` and checks the set for the `GuiItemRenderState` supplied through `@Local(argsOnly = true)`. A ghost item gets its alpha multiplied by `MISSING_ITEM_ALPHA` while its RGB stays intact, and is switched to `RenderPipelines.GUI_TEXTURED`, the general GUI texture pipeline that honours the reduced alpha. The second hook clears the set at the end of `GuiRenderer.render()` so entries live for exactly one frame; without it the set would grow for the lifetime of the renderer and a stale state object submitted again later would be treated as a ghost.

The class declares no fields, because the only state it touches is static on [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md). Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinGuiRendererVerifierInventory.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/inventory/MixinGuiRendererVerifierInventory.java
skinparam packageStyle rectangle

rectangle "MixinGuiRendererVerifierInventory.java" <<FileLevel>> as file_MixinGuiRendererVerifierInventory {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinGuiRendererVerifierInventory {
    component "MixinGuiRendererVerifierInventory.java::<b>gitmatica_clearTransparentVerifierItemStates()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "clear()" as ext_1

m_1 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinGuiRendererVerifierInventory_decomposition_light.puml) · [dark theme](MixinGuiRendererVerifierInventory_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.inventory;
```

```java
import javax.annotation.Nullable;
import com.llamalad7.mixinextras.injector.wrapoperation.Operation;
import com.llamalad7.mixinextras.injector.wrapoperation.WrapOperation;
import com.llamalad7.mixinextras.sugar.Local;
import com.mojang.blaze3d.pipeline.RenderPipeline;
import net.minecraft.client.gui.navigation.ScreenRectangle;
import net.minecraft.client.gui.render.GuiRenderer;
import net.minecraft.client.gui.render.TextureSetup;
import net.minecraft.client.renderer.RenderPipelines;
import net.minecraft.client.renderer.state.gui.BlitRenderState;
import net.minecraft.client.renderer.state.gui.GuiItemRenderState;
import net.minecraft.util.ARGB;
import org.joml.Matrix3x2fc;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryOverlay;
```

- `javax.annotation.Nullable`  -  marks the optional scissor and bounds rectangles in the wrapper signature.
- MixinExtras (`Operation`, `WrapOperation`, `Local`)  -  wrap the `BlitRenderState` constructor and inject the submitted state as a local.
- `RenderPipeline`  -  the pipeline argument that is swapped for `RenderPipelines.GUI_TEXTURED`.
- Minecraft rendering (`ScreenRectangle`, `GuiRenderer`, `TextureSetup`, `RenderPipelines`, `BlitRenderState`, `GuiItemRenderState`, `ARGB`)  -  target class, constructor arguments, the ghost-item test state and the alpha arithmetic.
- `org.joml.Matrix3x2fc`  -  pose argument forwarded to the constructor.
- Mixin runtime (`Mixin`, `At`, `Inject`, `CallbackInfo`)  -  target declaration and the end-of-frame hook.
- Gitmatica [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md)  -  the transparency set and the `MISSING_ITEM_ALPHA` constant.

---

## 3. Class Declaration

```java
@Mixin(GuiRenderer.class)
public class MixinGuiRendererVerifierInventory
{
```

`@Mixin(GuiRenderer.class)` targets Minecraft's GUI renderer that batches item submissions into `BlitRenderState`s. The class is `public` and non-abstract; both handlers are instance methods because `render()` and `submitBlitFromItemAtlas` are instance methods, and Mixin merges them into the renderer instance. Gitmatica never instantiates this class.

---

## 4. `gitmatica_clearTransparentVerifierItemStates()`

```java
@Inject(method = "render()V", at = @At("RETURN"))
private void gitmatica_clearTransparentVerifierItemStates(CallbackInfo ci)
```

The injection sits at `RETURN` of the no-argument `render()` and clears `VerifierInventoryOverlay.transparentItemStates`. Each frame's item extraction adds only the ghost items drawn in that frame, so the clear bounds the set to one frame of entries and guarantees that a `GuiItemRenderState` recorded last frame cannot fade a different item this frame. Using `RETURN` also means the clear happens only after the render pass completes; clearing at `HEAD` would race the same frame's submissions.

The handler suppresses no exception and performs no other work, so a failure inside the render pass still leaves the set to be cleared on the next successful return.

---

## 5. `gitmatica_makeVerifierItemAtlasTransparent()`

```java
@WrapOperation(method = "submitBlitFromItemAtlas(Lnet/minecraft/client/renderer/state/gui/GuiItemRenderState;Lnet/minecraft/client/gui/render/GuiItemAtlas$SlotView;)V",
               at = @At(value = "NEW", target = "Lnet/minecraft/client/renderer/state/gui/BlitRenderState;"))
private BlitRenderState gitmatica_makeVerifierItemAtlasTransparent(RenderPipeline pipeline,
                                                                    TextureSetup textureSetup,
                                                                    Matrix3x2fc pose,
                                                                    int x1,
                                                                    int y1,
                                                                    int x2,
                                                                    int y2,
                                                                    float u1,
                                                                    float u2,
                                                                    float v1,
                                                                    float v2,
                                                                    int color,
                                                                    @Nullable ScreenRectangle scissorArea,
                                                                    @Nullable ScreenRectangle bounds,
                                                                    Operation<BlitRenderState> original,
                                                                    @Local(argsOnly = true) GuiItemRenderState state)
```

The `@At(value = "NEW", target = "Lnet/minecraft/client/renderer/state/gui/BlitRenderState;")` point intercepts the `BlitRenderState` construction inside `submitBlitFromItemAtlas`; because the constructor's arguments are exposed to the wrapper, the handler can change the pipeline and the packed colour before the object exists. `@Local(argsOnly = true) GuiItemRenderState state` supplies `submitBlitFromItemAtlas`'s own first argument, which is the identity used against `transparentItemStates` — a `ReferenceOpenHashSet`, so the test is reference identity rather than value equality.

For a ghost item the handler computes `ARGB.color(Math.round(ARGB.alpha(color) * VerifierInventoryOverlay.MISSING_ITEM_ALPHA), color)`: `ARGB.color(alpha, rgb)` sets the alpha while keeping the RGB packed in the second argument, so tints from the item model survive and only opacity changes. It also replaces the incoming pipeline with `RenderPipelines.GUI_TEXTURED`; the reduced alpha is meant to be drawn by the general GUI texture pipeline rather than by the item-atlas pipeline the renderer selected. Both branches finish with `original.call(pipeline, textureSetup, pose, x1, y1, x2, y2, u1, u2, v1, v2, color, scissorArea, bounds)`, so the wrapper is transparent apart from the ghost-item case and the returned state is the one the renderer submits.
