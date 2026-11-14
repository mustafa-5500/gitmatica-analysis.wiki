# MixinWorldRendererSchematic

> **Software Detailed Documentation:** [MixinWorldRendererSchematic_SDD.md](./MixinWorldRendererSchematic_SDD.md)  
> **Source File:** [MixinWorldRendererSchematic.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/render/MixinWorldRendererSchematic.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$normalDepthForFilteredBase (ConfigBooleanHotkeyed)](#gitmaticanormaldepthforfilteredbase-configbooleanhotkeyed)
- [gitmatica$normalDepthForFilteredBase (IKeybind)](#gitmaticanormaldepthforfilteredbase-ikeybind)
- [gitmatica$hasActiveFilter](#gitmaticahasactivefilter)
- [See Also](#see-also)


## Usage

`MixinWorldRendererSchematic` keeps the filtered-out changes of a verifier overlay at normal render depth while a Gitmatica mismatch filter is active, even if the player is holding Litematica's render-through hotkey. It redirects the `ConfigBooleanHotkeyed.getBooleanValue()` and `IKeybind.isKeybindHeld()` reads inside `WorldRendererSchematic.renderBlockOverlay` to `false` whenever the selected placement's verifier reports an active [`VerifierRenderFilter`](../../integration/litematica/verifier/VerifierRenderFilter.md); the included changes are instead drawn through blocks by the verifier marker pass, using the filtered positions supplied by the verifier mixin. Gitmatica never references the class — Mixin applies it to Litematica's renderer and the handlers run on the client render thread during the schematic overlay pass.

---

## Decomposition Diagram

Function-level call decomposition for `MixinWorldRendererSchematic.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/render/MixinWorldRendererSchematic.java
skinparam packageStyle rectangle

rectangle "MixinWorldRendererSchematic.java" <<FileLevel>> as file_MixinWorldRendererSchematic {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinWorldRendererSchematic {
    component "MixinWorldRendererSchematic.java::<b>hasActiveFilter()</b>" <<FunctionLevel>> as m_1
    component "MixinWorldRendererSchematic.java::<b>normalDepthForFilteredBase()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "active()" as ext_3
cloud "extension()" as ext_1
cloud "getRenderThroughMismatchFilter()" as ext_2

m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
m_2 <--> m_1
@enduml
```

PlantUML sources: [light theme](MixinWorldRendererSchematic_decomposition_light.puml) · [dark theme](MixinWorldRendererSchematic_decomposition_dark.puml)

---

## gitmatica$normalDepthForFilteredBase (ConfigBooleanHotkeyed)

### Signature
```java
@Redirect(
        method = "renderBlockOverlay",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/malilib/config/options/ConfigBooleanHotkeyed;getBooleanValue()Z"))
private boolean gitmatica$normalDepthForFilteredBase(
        ConfigBooleanHotkeyed option)
```

### Description
Replaces the boolean read of the `ConfigBooleanHotkeyed` option that `renderBlockOverlay` consults for the through-blocks rendering path. While `gitmatica$hasActiveFilter()` is true the redirect returns `false`, which disables that path for the base overlay; otherwise it returns `option.getBooleanValue()` unchanged so Litematica's own setting still applies.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `option` | `ConfigBooleanHotkeyed` | The configuration option whose value the target method read. |

### Returns
`boolean` — `false` when a mismatch filter is active, otherwise the option's configured value.

---

## gitmatica$normalDepthForFilteredBase (IKeybind)

### Signature
```java
@Redirect(
        method = "renderBlockOverlay",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/malilib/hotkeys/IKeybind;isKeybindHeld()Z"))
private boolean gitmatica$normalDepthForFilteredBase(IKeybind keybind)
```

### Description
Replaces the held-state check of the keybind used by the same through-blocks path. While a filter is active it answers `false`, so holding the render-through hotkey no longer makes the base overlay draw through blocks; without an active filter it returns `keybind.isKeybindHeld()` and Litematica behaves normally.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `keybind` | `IKeybind` | The keybind whose held state the target method queried. |

### Returns
`boolean` — `false` when a mismatch filter is active, otherwise the keybind's real held state.

---

## gitmatica$hasActiveFilter

### Signature
```java
private boolean gitmatica$hasActiveFilter()
```

### Description
Reads the selected `SchematicPlacement` from `DataManager.getSchematicPlacementManager()` and returns `false` when there is no selection or the placement has no verifier. Otherwise it asks `GitmaticaVerifiers.extension(placement.getSchematicVerifier())` for the `GitmaticaVerifier` view and returns `gitmatica$getRenderThroughMismatchFilter().active()`. A required-mixin failure inside `GitmaticaVerifiers.extension` surfaces as `IllegalStateException`; the `hasVerifier()` guard keeps that path out of ordinary no-verifier frames.

### Parameters
None.

### Returns
`boolean` — `true` only when a selected verifier placement currently has an active `VerifierRenderFilter`.

---

## See Also

- **Software Detailed Design:** [MixinWorldRendererSchematic_SDD.md](./MixinWorldRendererSchematic_SDD.md)
