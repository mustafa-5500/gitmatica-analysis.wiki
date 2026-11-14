# MixinClientPacketListenerInventory

> **Software Detailed Documentation:** [MixinClientPacketListenerInventory_SDD.md](./MixinClientPacketListenerInventory_SDD.md)  
> **Source File:** [MixinClientPacketListenerInventory.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinClientPacketListenerInventory.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$markVerifierBlockEntityChanged](#gitmaticamarkverifierblockentitychanged)
- [gitmatica$markOpenContainerSlotChanged](#gitmaticamarkopencontainerslotchanged)
- [gitmatica$markOpenContainerContentChanged](#gitmaticamarkopencontainercontentchanged)
- [See Also](#see-also)


## Usage

`MixinClientPacketListenerInventory` adds three return hooks to `ClientPacketListener`, the client-side handler for inbound play packets. The hooks keep Gitmatica's container-verifier overlay in step with what the server reports: a block-entity update is reported to Litematica's `SchematicVerifier`, and slot/content updates invalidate the preview that [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md) keeps for the open container. Mixin applies the class to `ClientPacketListener` at class load, so Gitmatica code never constructs it or calls its handlers; each handler runs on the client thread that processes the packet, after the vanilla handler has applied the update.

---

## Decomposition Diagram

Function-level call decomposition for `MixinClientPacketListenerInventory.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/inventory/MixinClientPacketListenerInventory.java
skinparam packageStyle rectangle

rectangle "MixinClientPacketListenerInventory.java" <<FileLevel>> as file_MixinClientPacketListenerInventory {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinClientPacketListenerInventory {
    component "MixinClientPacketListenerInventory.java::<b>markOpenContainerContentChanged()</b>" <<FunctionLevel>> as m_1
    component "MixinClientPacketListenerInventory.java::<b>markOpenContainerSlotChanged()</b>" <<FunctionLevel>> as m_2
    component "MixinClientPacketListenerInventory.java::<b>markVerifierBlockEntityChanged()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "markOpenContainerChanged()" as ext_1

m_1 --> ext_1
m_2 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinClientPacketListenerInventory_decomposition_light.puml) · [dark theme](MixinClientPacketListenerInventory_decomposition_dark.puml)

---

## gitmatica$markVerifierBlockEntityChanged

### Signature
```java
@Inject(method = "handleBlockEntityData", at = @At("RETURN"))
private void gitmatica$markVerifierBlockEntityChanged(
        ClientboundBlockEntityDataPacket packet,
        CallbackInfo callbackInfo)
```

### Description
Runs after `ClientPacketListener.handleBlockEntityData` has written the packet's block-entity data into the client level. It passes `packet.getPos()` to the static `SchematicVerifier.markVerifierBlockChanges(BlockPos)`, which is how Litematica's verifier is informed that the block at that position changed. The handler never cancels; the callback info is unused.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `packet` | `ClientboundBlockEntityDataPacket` | The update that was just applied; only its `getPos()` is read. |
| `callbackInfo` | `CallbackInfo` | Injection callback; not inspected or cancelled. |

### Returns
`void`

---

## gitmatica$markOpenContainerSlotChanged

### Signature
```java
@Inject(method = "handleContainerSetSlot", at = @At("RETURN"))
private void gitmatica$markOpenContainerSlotChanged(
        ClientboundContainerSetSlotPacket packet,
        CallbackInfo callbackInfo)
```

### Description
Runs after `ClientPacketListener.handleContainerSetSlot` has applied a single-slot container update. It calls `VerifierInventoryOverlay.markOpenContainerChanged()`, which rebuilds the bound container's verifier preview and its inventory signature when an overlay is bound to the open container, and is a no-op otherwise. The packet's contents and slot index are not read here — the overlay re-reads the container itself.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `packet` | `ClientboundContainerSetSlotPacket` | The slot update; used only as the injection anchor, not inspected. |
| `callbackInfo` | `CallbackInfo` | Injection callback; not inspected or cancelled. |

### Returns
`void`

---

## gitmatica$markOpenContainerContentChanged

### Signature
```java
@Inject(method = "handleContainerContent", at = @At("RETURN"))
private void gitmatica$markOpenContainerContentChanged(
        ClientboundContainerSetContentPacket packet,
        CallbackInfo callbackInfo)
```

### Description
Runs after `ClientPacketListener.handleContainerContent` has replaced a container's full contents, which is the packet that arrives when a menu is first opened. Like the slot hook it calls `VerifierInventoryOverlay.markOpenContainerChanged()` so the overlay's cached preview cannot still hold the pre-update contents. The handler does not inspect the packet.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `packet` | `ClientboundContainerSetContentPacket` | The full-content update; used only as the injection anchor, not inspected. |
| `callbackInfo` | `CallbackInfo` | Injection callback; not inspected or cancelled. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinClientPacketListenerInventory_SDD.md](./MixinClientPacketListenerInventory_SDD.md)
