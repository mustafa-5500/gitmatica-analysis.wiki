# MixinAbstractContainerScreenInventory

> **Software Detailed Documentation:** [MixinAbstractContainerScreenInventory_SDD.md](./MixinAbstractContainerScreenInventory_SDD.md)  
> **Source File:** [MixinAbstractContainerScreenInventory.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinAbstractContainerScreenInventory.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [MixinAbstractContainerScreenInventory (Constructor)](#mixinabstractcontainerscreeninventory-constructor)
- [gitmatica$drawInventoryDiffSlot](#gitmaticadrawinventorydiffslot)
- [gitmatica$finishInventoryDiffSlot](#gitmaticafinishinventorydiffslot)
- [gitmatica$exposeGhostItemToTooltipProviders](#gitmaticaexposeghostitemtotooltipproviders)
- [gitmatica$restoreGhostTooltipSlot](#gitmaticarestoreghosttooltipslot)
- [See Also](#see-also)


## Usage

`MixinAbstractContainerScreenInventory` makes every vanilla container screen render Gitmatica's verifier inventory diff: a bound slot can be tinted, a slot whose item is missing can display the expected item as a translucent ghost, and the ghost is exposed to tooltip providers for the moment the tooltip is built. Mixin applies it to `net.minecraft.client.gui.screens.inventory.AbstractContainerScreen` at class load, so the hooks run on the client thread during GUI extraction, once per slot for `extractSlot` and once per frame for `extractTooltip`. The work is delegated to [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md); this class only rewires the two calls whose values the overlay must substitute.

---

## Decomposition Diagram

Function-level call decomposition for `MixinAbstractContainerScreenInventory.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/inventory/MixinAbstractContainerScreenInventory.java
skinparam packageStyle rectangle

rectangle "MixinAbstractContainerScreenInventory.java" <<FileLevel>> as file_MixinAbstractContainerScreenInventory {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinAbstractContainerScreenInventory {
    component "MixinAbstractContainerScreenInventory.java::<b>MixinAbstractContainerScreenInventory()</b>" <<FunctionLevel>> as m_1
    component "MixinAbstractContainerScreenInventory.java::<b>finishInventoryDiffSlot()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "finalizeDrawStack()" as ext_1

m_2 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinAbstractContainerScreenInventory_decomposition_light.puml) · [dark theme](MixinAbstractContainerScreenInventory_decomposition_dark.puml)

---

## Fields

- `hoveredSlot` (`Slot`)  -  `@Shadow @Nullable` accessor to the target screen's hovered slot. `null` when the cursor is not over a slot, which is why both `extractTooltip` hooks check it before touching a slot.

---

## MixinAbstractContainerScreenInventory (Constructor)

### Signature
```java
protected MixinAbstractContainerScreenInventory(Component title)
```

### Description
Delegates to the `Screen` superclass. It exists only because the mixin extends `Screen` (the target's superclass) to be a legal mixin class for a screen; the target's constructor is not replaced and this one is never executed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `title` | `Component` | Screen title, forwarded to `Screen`. |

### Returns
`MixinAbstractContainerScreenInventory` instance.

---

## gitmatica$drawInventoryDiffSlot

### Signature
```java
@ModifyExpressionValue(
        method = "extractSlot",
        at = @At(
                value = "INVOKE",
                target = "Lnet/minecraft/world/inventory/Slot;getItem()Lnet/minecraft/world/item/ItemStack;",
                ordinal = 0))
private ItemStack gitmatica$drawInventoryDiffSlot(
        ItemStack stack,
        @Local(argsOnly = true) GuiGraphicsExtractor graphics,
        @Local(argsOnly = true) Slot slot)
```

### Description
Replaces the value of the first `Slot.getItem()` call in `extractSlot` with `VerifierInventoryOverlay.drawScreenStack(GuiContext.fromGuiGraphics(graphics), slot, stack)`. That call returns the original stack unchanged for unbound slots and for slots whose diff is `MATCH`; otherwise it tints the slot and, for a `REMOVED` diff with a non-empty expected stack, returns a copy of the expected stack and sets `VerifierInventoryOverlay.isRenderingTransparentItem` so the item is drawn translucent.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `stack` | `ItemStack` | Value the target method would have used; may be empty. |
| `graphics` | `GuiGraphicsExtractor` | Target method argument, adapted to `GuiContext` for drawing. |
| `slot` | `Slot` | Slot being extracted; the overlay checks whether it is bound to the open container. |

### Returns
`ItemStack`  -  the original stack or the expected stack copy supplied by the overlay.

---

## gitmatica$finishInventoryDiffSlot

### Signature
```java
@Inject(method = "extractSlot", at = @At("RETURN"))
private void gitmatica$finishInventoryDiffSlot(CallbackInfo callbackInfo)
```

### Description
Calls `VerifierInventoryOverlay.finalizeDrawStack()` after each slot is extracted, resetting `isRenderingTransparentItem` so a ghost-item flag set by one slot cannot leak into the next slot's rendering.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `callbackInfo` | `CallbackInfo` | Injection callback; never cancelled. |

### Returns
`void`

---

## gitmatica$exposeGhostItemToTooltipProviders

### Signature
```java
@ModifyExpressionValue(
        method = "extractTooltip",
        at = @At(
                value = "INVOKE",
                target = "Lnet/minecraft/world/inventory/Slot;hasItem()Z"))
private boolean gitmatica$exposeGhostItemToTooltipProviders(
        boolean hasStack,
        @Share("gitmatica$previousItem") LocalRef<ItemStack> previousItem)
```

### Description
Rewrites the `Slot.hasItem()` result that decides whether a tooltip is built. When the slot really is empty, it calls `VerifierInventoryOverlay.setSlotToExpectedItem(hoveredSlot)`; that method writes the expected stack of a `REMOVED` diff slot into the slot via `setByPlayer` and returns `true`. The hook re-reads `hoveredSlot.hasItem()`, stores the previous stack in the shared `LocalRef` when the ghost is now present, and otherwise restores the previous stack immediately so the container is never left modified.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `hasStack` | `boolean` | Original `hasItem()` result. |
| `previousItem` | `LocalRef<ItemStack>` | Sharing slot (`gitmatica$previousItem`) for the value replaced by the ghost, consumed by `gitmatica$restoreGhostTooltipSlot`. |

### Returns
`boolean`  -  `true` when a tooltip should be built, including the ghost-item case.

---

## gitmatica$restoreGhostTooltipSlot

### Signature
```java
@Inject(
        method = "extractTooltip",
        at = @At(
                value = "INVOKE",
                target = "Lnet/minecraft/world/inventory/Slot;getItem()Lnet/minecraft/world/item/ItemStack;",
                shift = At.Shift.AFTER))
private void gitmatica$restoreGhostTooltipSlot(
        CallbackInfo callbackInfo,
        @Share("gitmatica$previousItem") LocalRef<ItemStack> previousItem)
```

### Description
Runs right after the tooltip's `Slot.getItem()` call and restores the saved previous stack into `hoveredSlot` with `setByPlayer`, undoing the temporary ghost substitution. When no ghost was installed the shared reference is `null` and nothing happens, so a real item is never overwritten.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `callbackInfo` | `CallbackInfo` | Injection callback; never cancelled. |
| `previousItem` | `LocalRef<ItemStack>` | Sharing slot written by `gitmatica$exposeGhostItemToTooltipProviders`; `null` when no ghost was installed. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinAbstractContainerScreenInventory_SDD.md](./MixinAbstractContainerScreenInventory_SDD.md)
