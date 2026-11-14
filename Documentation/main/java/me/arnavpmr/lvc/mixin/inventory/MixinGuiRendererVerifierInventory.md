# MixinGuiRendererVerifierInventory

> **Software Detailed Documentation:** [MixinGuiRendererVerifierInventory_SDD.md](./MixinGuiRendererVerifierInventory_SDD.md)  
> **Source File:** [MixinGuiRendererVerifierInventory.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinGuiRendererVerifierInventory.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica_clearTransparentVerifierItemStates](#gitmatica_cleartransparentverifieritemstates)
- [gitmatica_makeVerifierItemAtlasTransparent](#gitmatica_makeverifieritematlastransparent)
- [See Also](#see-also)


## Usage

`MixinGuiRendererVerifierInventory` patches Minecraft's `GuiRenderer` so the ghost expected items drawn by Gitmatica's verifier inventory preview are rendered at `VerifierInventoryOverlay.MISSING_ITEM_ALPHA` (0.5F). Gitmatica's item-extractor mixin records every `GuiItemRenderState` submitted while `isRenderingTransparentItem` is set into `VerifierInventoryOverlay.transparentItemStates`; this class consumes that set while `GuiRenderer.submitBlitFromItemAtlas` builds its `BlitRenderState`, then clears the set after each `GuiRenderer.render()` pass. Nothing calls it directly: Mixin merges the hooks into the renderer, and they run on the client render thread.

---

## Decomposition Diagram

Function-level call decomposition for `MixinGuiRendererVerifierInventory.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## gitmatica_clearTransparentVerifierItemStates

### Signature
```java
@Inject(method = "render()V", at = @At("RETURN"))
private void gitmatica_clearTransparentVerifierItemStates(CallbackInfo ci)
```

### Description
After `GuiRenderer.render()` returns, clears `VerifierInventoryOverlay.transparentItemStates`. The set holds the `GuiItemRenderState`s that were submitted while a ghost expected item was being drawn, and clearing it each frame keeps it from growing without bound and keeps the ghost decision scoped to the frame that recorded it. The handler is an instance method because the target `render` is an instance method.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ci` | `CallbackInfo` | Mixin callback; unused. |

### Returns
`void`

---

## gitmatica_makeVerifierItemAtlasTransparent

### Signature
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

### Description
Wraps the `new BlitRenderState(...)` construction inside `GuiRenderer.submitBlitFromItemAtlas`. When `VerifierInventoryOverlay.transparentItemStates` contains the submitted `state`, the handler keeps the colour's RGB channels but multiplies its alpha by `VerifierInventoryOverlay.MISSING_ITEM_ALPHA` (`ARGB.alpha(color) * 0.5F`, rounded) and swaps the pipeline to `RenderPipelines.GUI_TEXTURED`; otherwise pipeline and colour pass through untouched. Both paths construct the state through `original.call(...)`, so the returned object is the `BlitRenderState` the renderer submits.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pipeline` | `RenderPipeline` | Pipeline the item-atlas blit would use; replaced with `RenderPipelines.GUI_TEXTURED` for ghost items. |
| `textureSetup` | `TextureSetup` | Texture and sampler setup, forwarded unchanged. |
| `pose` | `Matrix3x2fc` | 2D transform of the blit, forwarded unchanged. |
| `x1` | `int` | Left edge of the blit in GUI coordinates. |
| `y1` | `int` | Top edge of the blit in GUI coordinates. |
| `x2` | `int` | Right edge of the blit in GUI coordinates. |
| `y2` | `int` | Bottom edge of the blit in GUI coordinates. |
| `u1` | `float` | Left texture coordinate. |
| `u2` | `float` | Right texture coordinate. |
| `v1` | `float` | Top texture coordinate. |
| `v2` | `float` | Bottom texture coordinate. |
| `color` | `int` | Packed ARGB tint; alpha is scaled by `MISSING_ITEM_ALPHA` for ghost items. |
| `scissorArea` | `ScreenRectangle` | Optional scissor rectangle; may be null. |
| `bounds` | `ScreenRectangle` | Optional bounds rectangle; may be null. |
| `original` | `Operation<BlitRenderState>` | MixinExtras handle to the `BlitRenderState` constructor. |
| `state` | `GuiItemRenderState` | The submitted item state, supplied by `@Local(argsOnly = true)`; identifies whether the item is a ghost. |

### Returns
`BlitRenderState`  -  the render state built by the original constructor call, with the possibly modified pipeline and colour.

---

## See Also

- **Software Detailed Design:** [MixinGuiRendererVerifierInventory_SDD.md](./MixinGuiRendererVerifierInventory_SDD.md)
