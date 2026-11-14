# MixinGuiGraphicsExtractorVerifierInventory

> **Software Detailed Documentation:** [MixinGuiGraphicsExtractorVerifierInventory_SDD.md](./MixinGuiGraphicsExtractorVerifierInventory_SDD.md)  
> **Source File:** [MixinGuiGraphicsExtractorVerifierInventory.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinGuiGraphicsExtractorVerifierInventory.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica_trackTransparentVerifierItem](#gitmatica_tracktransparentverifieritem)
- [gitmatica_fillTransparentVerifierItem](#gitmatica_filltransparentverifieritem)
- [gitmatica_blitTransparentVerifierItem](#gitmatica_blittransparentverifieritem)
- [gitmatica_textTransparentVerifierItem](#gitmatica_texttransparentverifieritem)
- [See Also](#see-also)


## Usage

`MixinGuiGraphicsExtractorVerifierInventory` makes the ghost item that [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md) substitutes for a missing container item render at half opacity, so it reads as "expected here" rather than "present here". It hooks the four GUI draw primitives the extractor emits for an item  -  item render states, rectangle fills, texture blits, and text  -  and scales their colour alpha by `VerifierInventoryOverlay.MISSING_ITEM_ALPHA` while `VerifierInventoryOverlay.isRenderingTransparentItem` is set. Mixin applies the class to `net.minecraft.client.gui.GuiGraphicsExtractor` at class load; the hooks run on the client thread during GUI extraction and always delegate to the original method, so batches drawn outside a ghost item are untouched.

---

## Decomposition Diagram

Function-level call decomposition for `MixinGuiGraphicsExtractorVerifierInventory.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## gitmatica_trackTransparentVerifierItem

### Signature
```java
@ModifyArg(method = "item(Lnet/minecraft/world/entity/LivingEntity;Lnet/minecraft/world/level/Level;Lnet/minecraft/world/item/ItemStack;III)V",
           at = @At(value = "INVOKE", target = "Lnet/minecraft/client/renderer/state/gui/GuiRenderState;addItem(Lnet/minecraft/client/renderer/state/gui/GuiItemRenderState;)V"),
           index = 0)
private GuiItemRenderState gitmatica_trackTransparentVerifierItem(GuiItemRenderState original)
```

### Description
Observes the render state passed to `GuiRenderState.addItem` while an item is extracted, recording it in `VerifierInventoryOverlay.transparentItemStates` when `isRenderingTransparentItem` is set, and returns the state unchanged. Recording is required because the item's final blit happens later in `GuiRenderer`, which cannot see the extractor's flag; `MixinGuiRendererVerifierInventory` consumes the set and clears it after each frame.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `original` | `GuiItemRenderState` | State the target is about to submit; returned unmodified. |

### Returns
`GuiItemRenderState`  -  the same state instance, so the target's call is unaffected.

---

## gitmatica_fillTransparentVerifierItem

### Signature
```java
@WrapMethod(method = "innerFill(Lcom/mojang/blaze3d/pipeline/RenderPipeline;Lnet/minecraft/client/gui/render/TextureSetup;IIIIILjava/lang/Integer;)V")
private void gitmatica_fillTransparentVerifierItem(RenderPipeline pipeline, TextureSetup textureSetup, int x1, int y1, int x2, int y2, int color, Integer color2,
                                                    Operation<Void> original)
```

### Description
Wraps the rectangle fill primitive. While a ghost item is rendering, `color`  -  and `color2` when non-null  -  have their alpha channel scaled by `VerifierInventoryOverlay.MISSING_ITEM_ALPHA` (`0.5F`) through `ARGB.color(round(alpha * 0.5), color)`, which keeps the RGB channels and only changes opacity. The call is then forwarded to `original`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pipeline` | `RenderPipeline` | Pipeline forwarded unchanged. |
| `textureSetup` | `TextureSetup` | Texture setup forwarded unchanged. |
| `x1` | `int` | Fill start x, forwarded unchanged. |
| `y1` | `int` | Fill start y, forwarded unchanged. |
| `x2` | `int` | Fill end x, forwarded unchanged. |
| `y2` | `int` | Fill end y, forwarded unchanged. |
| `color` | `int` | ARGB colour whose alpha is scaled while transparent rendering is active. |
| `color2` | `Integer` | Second ARGB colour for gradient fills; alpha scaled when non-null. |
| `original` | `Operation<Void>` | The wrapped call. |

### Returns
`void`

---

## gitmatica_blitTransparentVerifierItem

### Signature
```java
@WrapMethod(method = "innerBlit(Lcom/mojang/blaze3d/pipeline/RenderPipeline;Lcom/mojang/blaze3d/textures/GpuTextureView;Lcom/mojang/blaze3d/textures/GpuSampler;IIIIFFFFI)V")
private void gitmatica_blitTransparentVerifierItem(RenderPipeline pipeline, GpuTextureView atlasTexture, GpuSampler sampler,
                                                    int x0, int y0, int x1, int y1, float u0, float u1, float v0, float v1, int color,
                                                    Operation<Void> original)
```

### Description
Wraps the textured blit used for item sprites and atlas quadrants. While a ghost item renders it dims the colour, choosing the technique from the pipeline: when a blend function is present and its alpha destination factor is `BlendFactor.ZERO`, the alpha channel is ignored by the blend, so `ARGB.scaleRGB(color, MISSING_ITEM_ALPHA)` is used to darken the RGB channels instead; otherwise alpha is scaled with `ARGB.color(round(alpha * 0.5), color)`. The call is then forwarded to `original`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pipeline` | `RenderPipeline` | Pipeline whose blend function decides the dimming technique; forwarded unchanged. |
| `atlasTexture` | `GpuTextureView` | Texture view forwarded unchanged. |
| `sampler` | `GpuSampler` | Sampler forwarded unchanged. |
| `x0` | `int` | Blit start x, forwarded unchanged. |
| `y0` | `int` | Blit start y, forwarded unchanged. |
| `x1` | `int` | Blit end x, forwarded unchanged. |
| `y1` | `int` | Blit end y, forwarded unchanged. |
| `u0` | `float` | Texture u start, forwarded unchanged. |
| `u1` | `float` | Texture u end, forwarded unchanged. |
| `v0` | `float` | Texture v start, forwarded unchanged. |
| `v1` | `float` | Texture v end, forwarded unchanged. |
| `color` | `int` | ARGB tint whose alpha or RGB is scaled while transparent rendering is active. |
| `original` | `Operation<Void>` | The wrapped call. |

### Returns
`void`

---

## gitmatica_textTransparentVerifierItem

### Signature
```java
@WrapMethod(method = "text(Lnet/minecraft/client/gui/Font;Lnet/minecraft/util/FormattedCharSequence;IIIZ)V")
private void gitmatica_textTransparentVerifierItem(Font font, FormattedCharSequence text, int x, int y, int color, boolean shadow,
                                                    Operation<Void> original)
```

### Description
Wraps text drawing so a stack count or label drawn on the ghost item fades with it: while `isRenderingTransparentItem` is set, the alpha of `color` is scaled by `MISSING_ITEM_ALPHA` via `ARGB.color(round(alpha * 0.5), color)`. The call, including the shadow flag, is then forwarded to `original`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `font` | `Font` | Font forwarded unchanged. |
| `text` | `FormattedCharSequence` | Text forwarded unchanged. |
| `x` | `int` | Text x, forwarded unchanged. |
| `y` | `int` | Text y, forwarded unchanged. |
| `color` | `int` | ARGB text colour whose alpha is scaled while transparent rendering is active. |
| `shadow` | `boolean` | Whether the target draws a drop shadow; forwarded unchanged. |
| `original` | `Operation<Void>` | The wrapped call. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinGuiGraphicsExtractorVerifierInventory_SDD.md](./MixinGuiGraphicsExtractorVerifierInventory_SDD.md)
