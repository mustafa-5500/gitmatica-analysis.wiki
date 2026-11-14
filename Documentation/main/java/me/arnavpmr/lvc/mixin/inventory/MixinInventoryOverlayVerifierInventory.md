# MixinInventoryOverlayVerifierInventory

> **Software Detailed Documentation:** [MixinInventoryOverlayVerifierInventory_SDD.md](./MixinInventoryOverlayVerifierInventory_SDD.md)  
> **Source File:** [MixinInventoryOverlayVerifierInventory.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinInventoryOverlayVerifierInventory.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica_shareVerifierInventorySlot](#gitmatica_shareverifierinventoryslot)
- [gitmatica_drawVerifierInventoryOverlay](#gitmatica_drawverifierinventoryoverlay)
- [gitmatica_delayVerifierInventoryTooltip](#gitmatica_delayverifierinventorytooltip)
- [gitmatica_cleanVerifierInventoryOverlay](#gitmatica_cleanverifierinventoryoverlay)
- [See Also](#see-also)


## Usage

`MixinInventoryOverlayVerifierInventory` patches malilib's `InventoryOverlay.renderInventoryStacks(...)`, the routine that draws an inventory grid, so that Gitmatica's verifier preview can paint each slot. [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md) installs a preview instance in `infoOverlayInstance` around the nested overlay call it makes from `renderSide`, and these static handlers act only while that field is non-null: they colour mismatched slots, substitute the expected stack for missing items, and defer the hovered tooltip until both sides have been drawn. Outside that window every handler forwards the original behaviour unchanged, so ordinary malilib and Litematica overlays render exactly as before.

---

## Decomposition Diagram

Function-level call decomposition for `MixinInventoryOverlayVerifierInventory.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## gitmatica_shareVerifierInventorySlot

### Signature
```java
@WrapOperation(method = "renderInventoryStacks(Lfi/dy/masa/malilib/render/GuiContext;Lfi/dy/masa/malilib/render/InventoryOverlayType;Lnet/minecraft/world/Container;IIIIILjava/util/Set;DD)V",
               at = @At(value = "INVOKE", target = "Lnet/minecraft/world/Container;getItem(I)Lnet/minecraft/world/item/ItemStack;"))
private static ItemStack gitmatica_shareVerifierInventorySlot(Container instance, int i, Operation<ItemStack> original, @Share("slotIndex") LocalIntRef slotIndex)
```

### Description
Intercepts the `Container.getItem(int)` invocation the overlay issues for each slot, records the slot index in the `@Share("slotIndex")` local reference, and then delegates to `original.call(instance, i)`. The shared index is what lets `gitmatica_drawVerifierInventoryOverlay` rebuild a `Slot` for the same position later in the same `renderInventoryStacks` invocation, because the wrapped `renderStackAt` call does not receive the index itself.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `instance` | `Container` | The inventory whose slot is being read; never null at this call site. |
| `i` | `int` | The slot index passed to `getItem`, captured for the later render hook. |
| `original` | `Operation<ItemStack>` | MixinExtras handle to the target's own `Container.getItem(int)` call. |
| `slotIndex` | `LocalIntRef` | Shared local written with `i`; read by the render and tooltip hooks of the same invocation. |

### Returns
`ItemStack` returned by the original `getItem` call, unmodified.

---

## gitmatica_drawVerifierInventoryOverlay

### Signature
```java
@WrapOperation(method = "renderInventoryStacks(Lfi/dy/masa/malilib/render/GuiContext;Lfi/dy/masa/malilib/render/InventoryOverlayType;Lnet/minecraft/world/Container;IIIIILjava/util/Set;DD)V",
               at = @At(value = "INVOKE", target = "Lfi/dy/masa/malilib/render/InventoryOverlay;renderStackAt(Lfi/dy/masa/malilib/render/GuiContext;Lnet/minecraft/world/item/ItemStack;FFFDD)V"))
private static void gitmatica_drawVerifierInventoryOverlay(GuiContext ctx, ItemStack stack, float x, float y, float scale, double mouseX, double mouseY,
                                                            Operation<Void> original, @Share("slotIndex") LocalIntRef slotIndex)
```

### Description
When `VerifierInventoryOverlay.infoOverlayInstance` is non-null, replaces `stack` with the preview's per-slot result from `drawStackInternal(ctx, new Slot(null, slotIndex.get(), (int) x, (int) y), stack)`. That call draws the mismatch colour rectangle at the slot and, for a `REMOVED` slot whose expected stack is non-empty, returns a copy of the expected stack while setting `isRenderingTransparentItem`; the handler then calls the original `renderStackAt` with the substituted stack and immediately calls `finalizeDrawStackInternal()` to clear that flag. When no preview instance is installed the handler simply forwards the original call.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | GUI drawing context, passed through to the original call. |
| `stack` | `ItemStack` | The stack the overlay is about to draw; may be empty. |
| `x` | `float` | Slot x position in GUI coordinates. |
| `y` | `float` | Slot y position in GUI coordinates. |
| `scale` | `float` | Item scale factor, forwarded unchanged. |
| `mouseX` | `double` | Mouse x position, forwarded unchanged. |
| `mouseY` | `double` | Mouse y position, forwarded unchanged. |
| `original` | `Operation<Void>` | MixinExtras handle to `InventoryOverlay.renderStackAt`. |
| `slotIndex` | `LocalIntRef` | Slot index captured by `gitmatica_shareVerifierInventorySlot`; becomes the synthetic slot's container slot. |

### Returns
`void`

---

## gitmatica_delayVerifierInventoryTooltip

### Signature
```java
@WrapWithCondition(method = "renderInventoryStacks(Lfi/dy/masa/malilib/render/GuiContext;Lfi/dy/masa/malilib/render/InventoryOverlayType;Lnet/minecraft/world/Container;IIIIILjava/util/Set;DD)V",
                   at = @At(value = "INVOKE", target = "Lfi/dy/masa/malilib/render/InventoryOverlay;renderStackToolTipStyled(Lfi/dy/masa/malilib/render/GuiContext;IILnet/minecraft/world/item/ItemStack;)V"))
private static boolean gitmatica_delayVerifierInventoryTooltip(GuiContext ctx, int x, int y, ItemStack stack)
```

### Description
While `VerifierInventoryOverlay.delayRenderingHoveredStack` is true — set by `renderPreviewTooltip` for the duration of the expected and found sides — stores `stack` into `VerifierInventoryOverlay.hoveredStackToRender` and returns `false`, so malilib skips the tooltip at that point. In every other case it returns `true`, leaving the normal tooltip call in place. `renderPreviewTooltip` draws the deferred stack once after both sides and resets `hoveredStackToRender` to `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | GUI drawing context of the tooltip call. |
| `x` | `int` | Tooltip x position (the hovered mouse position). |
| `y` | `int` | Tooltip y position (the hovered mouse position). |
| `stack` | `ItemStack` | The hovered stack that would have been described by the tooltip. |

### Returns
`boolean` — `false` to suppress the tooltip while deferred rendering is active, `true` to allow it.

---

## gitmatica_cleanVerifierInventoryOverlay

### Signature
```java
@Inject(method = "renderInventoryStacks(Lfi/dy/masa/malilib/render/GuiContext;Lfi/dy/masa/malilib/render/InventoryOverlayType;Lnet/minecraft/world/Container;IIIIILjava/util/Set;DD)V", at = @At("RETURN"))
private static void gitmatica_cleanVerifierInventoryOverlay(CallbackInfo ci)
```

### Description
On normal return from the overlay routine, resets `VerifierInventoryOverlay.infoOverlayInstance` to `null` so a preview cannot leak into a later overlay render. `renderSide` also clears the field after its own call; this hook is the matching cleanup for the bracketed window and matters when rendering returns early from inside the target method.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ci` | `CallbackInfo` | Mixin callback; unused. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinInventoryOverlayVerifierInventory_SDD.md](./MixinInventoryOverlayVerifierInventory_SDD.md)
