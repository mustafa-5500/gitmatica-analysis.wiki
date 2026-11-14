# MixinMinecraftGui

> **Software Detailed Documentation:** [MixinMinecraftGui_SDD.md](./MixinMinecraftGui_SDD.md)  
> **Source File:** [MixinMinecraftGui.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/inventory/MixinMinecraftGui.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$onScreenChanged](#gitmaticaonscreenchanged)
- [See Also](#see-also)


## Usage

`MixinMinecraftGui` reports every screen switch to [`VerifierInventoryOverlay`](../../integration/litematica/verifier/VerifierInventoryOverlay.md) before the new screen is shown. The overlay uses the notification to bind the container behind a just-opened `MenuAccess` screen to the schematic's expected inventory, and to clear its binding and pending click position for any other screen. Mixin applies the class to `net.minecraft.client.gui.Gui` at class load, so no Gitmatica code calls the private handler; it runs on the client thread as part of the screen switch.

---

## Decomposition Diagram

Function-level call decomposition for `MixinMinecraftGui.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/inventory/MixinMinecraftGui.java
skinparam packageStyle rectangle

rectangle "MixinMinecraftGui.java" <<FileLevel>> as file_MixinMinecraftGui {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinMinecraftGui {
    component "MixinMinecraftGui.java::<b>onScreenChanged()</b>" <<FunctionLevel>> as m_1
  }
}

m_1 --> m_1
@enduml
```

PlantUML sources: [light theme](MixinMinecraftGui_decomposition_light.puml) · [dark theme](MixinMinecraftGui_decomposition_dark.puml)

---

## gitmatica$onScreenChanged

### Signature
```java
@Inject(method = "setScreen", at = @At("HEAD"))
private void gitmatica$onScreenChanged(Screen screen, CallbackInfo callbackInfo)
```

### Description
Injects at the head of `Gui.setScreen(Screen)` and forwards the incoming screen — which may be `null` when a screen is closed — to `VerifierInventoryOverlay.onScreenChanged(Screen)`. That method clears the bound container, position, expected side, preview, and signature, then binds a new container only when the screen is a `MenuAccess` and a successful container click was recorded; a non-`MenuAccess` screen also drops the pending click position. The handler never cancels, so the screen switch always proceeds.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `screen` | `Screen` | Screen about to become current; `null` when the current screen is being closed. |
| `callbackInfo` | `CallbackInfo` | Injection callback; not inspected or cancelled. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinMinecraftGui_SDD.md](./MixinMinecraftGui_SDD.md)
