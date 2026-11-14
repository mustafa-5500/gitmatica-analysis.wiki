# MixinInventoryOverlayVerifierEmptySlots

> **Software Detailed Documentation:** [MixinInventoryOverlayVerifierEmptySlots_SDD.md](./MixinInventoryOverlayVerifierEmptySlots_SDD.md)  
> **Source File:** [MixinInventoryOverlayVerifierEmptySlots.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinInventoryOverlayVerifierEmptySlots.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$allowVerifierGhostSlots](#gitmaticaallowverifierghostslots)
- [See Also](#see-also)


## Usage

`MixinInventoryOverlayVerifierEmptySlots` redirects the `ItemStack.isEmpty()` call inside malilib's `InventoryOverlay.renderInventoryStacks`, the routine that draws an inventory grid for Litematica's info overlays. While Gitmatica's verifier preview is drawing — that is, while the `infoOverlayInstance` field of [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md) is non-null — the redirect answers `false` for empty stacks so the surrounding render code does not skip a slot that Gitmatica wants to fill with the schematic's expected item. Outside that window the redirect returns the original `isEmpty()` result, so ordinary overlays are untouched. The redirect is declared with `require = 0` and the mixin uses `priority = 900`; the class-level javadoc explains the low priority as a fallback for installs that do not have TechUtils (which redirects the same call at the default priority).

---

## Decomposition Diagram

Function-level call decomposition for `MixinInventoryOverlayVerifierEmptySlots.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## gitmatica$allowVerifierGhostSlots

### Signature
```java
@Redirect(
        method = "renderInventoryStacks(Lfi/dy/masa/malilib/render/GuiContext;Lfi/dy/masa/malilib/render/InventoryOverlayType;Lnet/minecraft/world/Container;IIIIILjava/util/Set;DD)V",
        at = @At(
                value = "INVOKE",
                target = "Lnet/minecraft/world/item/ItemStack;isEmpty()Z"),
        require = 0)
private static boolean gitmatica$allowVerifierGhostSlots(ItemStack stack)
```

### Description
Replaces the `ItemStack.isEmpty()` invocation inside the eleven-argument `renderInventoryStacks` overload and returns `VerifierInventoryOverlay.infoOverlayInstance == null && stack.isEmpty()`. While a verifier preview is being drawn the expression is `false` even for an empty stack, which makes the render loop treat the slot as occupied and draw the expected-item ghost Gitmatica substitutes for a missing block-entity item; when no preview is drawing it is exactly the original predicate.

The handler is `static` and takes the `ItemStack` receiver as its only parameter, the form Mixin requires when redirecting an instance invocation from inside a static target method. `require = 0` makes the redirect optional: on a malilib build whose `renderInventoryStacks` descriptor differs — or where another mod already redirected the same call — the mixin applies without the redirect instead of failing.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `stack` | `ItemStack` | The stack whose emptiness is being tested; may be empty, never null in this call site. |

### Returns
`boolean` — `true` only when no verifier preview is drawing and `stack` is genuinely empty; `false` while a preview is drawing.

---

## See Also

- **Software Detailed Design:** [MixinInventoryOverlayVerifierEmptySlots_SDD.md](./MixinInventoryOverlayVerifierEmptySlots_SDD.md)
