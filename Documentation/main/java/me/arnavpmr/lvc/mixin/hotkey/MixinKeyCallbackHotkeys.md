# MixinKeyCallbackHotkeys

> **Software Detailed Documentation:** [MixinKeyCallbackHotkeys_SDD.md](./MixinKeyCallbackHotkeys_SDD.md)  
> **Source File:** [MixinKeyCallbackHotkeys.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/hotkey/MixinKeyCallbackHotkeys.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$openChangeViewerForTrackingPlacement](#gitmaticaopenchangeviewerfortrackingplacement)
- [See Also](#see-also)


## Usage

`MixinKeyCallbackHotkeys` routes Litematica's "open schematic verifier" hotkey to Gitmatica's change viewer when the selected placement is a Gitmatica tracking placement. The hook fires at the head of `KeyCallbacks$KeyCallbackHotkeys.onKeyAction`, checks that the pressed keybind is `Hotkeys.OPEN_GUI_SCHEMATIC_VERIFIER.getKeybind()`, resolves the selected `SchematicPlacement`, and — if `LvcTrackingOverlayService.isSemanticTrackingPlacement` accepts it — logs the placement name, opens `new GuiLvcChangeViewer(placement)` and reports the key as handled. For any other keybind, no selection, or an untracked placement it returns without consuming the action, so Litematica's own verifier GUI opens as before.

---

## Decomposition Diagram

Function-level call decomposition for `MixinKeyCallbackHotkeys.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/hotkey/MixinKeyCallbackHotkeys.java
skinparam packageStyle rectangle

rectangle "MixinKeyCallbackHotkeys.java" <<FileLevel>> as file_MixinKeyCallbackHotkeys {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinKeyCallbackHotkeys {
    component "MixinKeyCallbackHotkeys.java::<b>openChangeViewerForTrackingPlacement()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "GuiLvcChangeViewer()" as ext_3
cloud "info()" as ext_2
cloud "isSemanticTrackingPlacement()" as ext_1

m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
@enduml
```

PlantUML sources: [light theme](MixinKeyCallbackHotkeys_decomposition_light.puml) · [dark theme](MixinKeyCallbackHotkeys_decomposition_dark.puml)

---

## gitmatica$openChangeViewerForTrackingPlacement

### Signature
```java
@Inject(method = "onKeyAction", at = @At("HEAD"), cancellable = true)
private void gitmatica$openChangeViewerForTrackingPlacement(
        KeyAction action,
        IKeybind key,
        CallbackInfoReturnable<Boolean> callbackInfo)
```

### Description
Guards on keybind identity first and returns immediately for any other hotkey, so the handler adds no work to unrelated key presses. It then reads the selected placement from `DataManager.getSchematicPlacementManager()` and, when the placement is non-null and a semantic tracking placement, writes an info-level line through `LvcDiagnostics.info`, opens a `GuiLvcChangeViewer` for that placement with `GuiBase.openGui`, and calls `callbackInfo.setReturnValue(true)` to cancel Litematica's handler and mark the key consumed. For a tracking placement the change viewer resolves the repository directory from the placement's schematic file, which is exactly what the semantic-placement check guarantees.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `KeyAction` | The key action malilib reports (press/hold/release); inspected by Litematica's original handler, not by this hook. |
| `key` | `IKeybind` | The keybind that triggered the callback; compared by identity with Litematica's verifier hotkey. |
| `callbackInfo` | `CallbackInfoReturnable<Boolean>` | Return-value handle for the boolean `onKeyAction`; `setReturnValue(true)` cancels the original and reports the key as handled. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinKeyCallbackHotkeys_SDD.md](./MixinKeyCallbackHotkeys_SDD.md)
