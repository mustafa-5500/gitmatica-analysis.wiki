# MixinMultiPlayerGameModeInventory

> **Software Detailed Documentation:** [MixinMultiPlayerGameModeInventory_SDD.md](./MixinMultiPlayerGameModeInventory_SDD.md)  
> **Source File:** [MixinMultiPlayerGameModeInventory.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinMultiPlayerGameModeInventory.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$rememberOpenedContainer](#gitmaticarememberopenedcontainer)
- [See Also](#see-also)


## Usage

`MixinMultiPlayerGameModeInventory` observes successful block interactions so Gitmatica can remember which block the player used to open a container. On the return of `MultiPlayerGameMode.useItemOn`, a consuming `InteractionResult` records the hit block position in [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md); the screen hook in `MixinMinecraftGui` later drains that position to bind the opened menu to the schematic's expected inventory. Mixin applies the class at class load, and no Gitmatica code calls the private handler, which runs on the client thread that performs the interaction.

---

## Decomposition Diagram

Function-level call decomposition for `MixinMultiPlayerGameModeInventory.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/inventory/MixinMultiPlayerGameModeInventory.java
skinparam packageStyle rectangle

rectangle "MixinMultiPlayerGameModeInventory.java" <<FileLevel>> as file_MixinMultiPlayerGameModeInventory {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinMultiPlayerGameModeInventory {
    component "MixinMultiPlayerGameModeInventory.java::<b>rememberOpenedContainer()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "onContainerClick()" as ext_1

m_1 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinMultiPlayerGameModeInventory_decomposition_light.puml) · [dark theme](MixinMultiPlayerGameModeInventory_decomposition_dark.puml)

---

## gitmatica$rememberOpenedContainer

### Signature
```java
@Inject(method = "useItemOn", at = @At("RETURN"))
private void gitmatica$rememberOpenedContainer(
        LocalPlayer player,
        InteractionHand hand,
        BlockHitResult hitResult,
        CallbackInfoReturnable<InteractionResult> callbackInfo)
```

### Description
Injects at the return of `MultiPlayerGameMode.useItemOn(LocalPlayer, InteractionHand, BlockHitResult)`. When the returned `InteractionResult.consumesAction()` is true — the interaction did something, such as opening a chest, barrel, or shulker box — it calls `VerifierInventoryOverlay.onContainerClick(hitResult)`, which stores an immutable copy of `hitResult.getBlockPos()` as the pending click position. Non-consuming results are ignored, and a later successful click overwrites a position that no screen change consumed. The handler dereferences `callbackInfo.getReturnValue()` without a null check, so it assumes the target returned a non-null `InteractionResult`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `player` | `LocalPlayer` | Local player that performed the interaction; not used by the handler. |
| `hand` | `InteractionHand` | Hand used for the interaction; not used by the handler. |
| `hitResult` | `BlockHitResult` | Result of the block ray trace; its block position is remembered when the interaction was consumed. |
| `callbackInfo` | `CallbackInfoReturnable<InteractionResult>` | Carries the `InteractionResult` the target is about to return; its `getReturnValue()` decides whether the click is recorded. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinMultiPlayerGameModeInventory_SDD.md](./MixinMultiPlayerGameModeInventory_SDD.md)
