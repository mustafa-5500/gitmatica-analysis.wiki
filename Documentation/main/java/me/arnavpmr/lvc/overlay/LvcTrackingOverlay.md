# LvcTrackingOverlay

> **Software Detailed Documentation:** [LvcTrackingOverlay_SDD.md](./LvcTrackingOverlay_SDD.md)  
> **Source File:** [LvcTrackingOverlay.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlay.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcTrackingOverlay` is the handle Gitmatica keeps for one in-world tracking overlay: the Litematica `SchematicPlacement` that renders the generated cache schematic, the `SchematicVerifier` attached to that placement, and whether a verification run was started. [`LvcTrackingOverlayService`](./LvcTrackingOverlayService.md) returns it from `loadTrackingOverlay`, `addSemanticTrackingOverlay`, `addSemanticTrackingOverlayForRevision`, `getReusableSemanticTrackingOverlay` and `refreshVerifierIfCurrent`, and [`LvcSemanticOverlayTask`](../task/LvcSemanticOverlayTask.md) publishes it as its result; `GuiLvcChangeViewer` stores the pair when it finishes a revision switch. Constructing the record has no side effects — it does not add the placement to Litematica's placement manager, focus it, or start verification — so callers should only use instances the service produced. The component accessors are implicit record members.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlay.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlay.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlay.java" <<FileLevel>> as file_LvcTrackingOverlay {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlay {
    component "LvcTrackingOverlay.java::<b>LvcTrackingOverlay()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlay_decomposition_light.puml) · [dark theme](LvcTrackingOverlay_decomposition_dark.puml)

---

## Fields

- `placement` (`SchematicPlacement`)  -  The Litematica placement for the generated semantic cache schematic. It is registered in `DataManager.getSchematicPlacementManager()` (newly added, or rediscovered there after a restart) and is normally the focused selection, so it is the live world render handle; never null.
- `verifier` (`SchematicVerifier`)  -  The verifier owned by `placement` (`placement.getSchematicVerifier()`), so completion listeners, filters and change info stay attached to the same placement when verification restarts; never null.
- `verifierStarted` (`boolean`)  -  Whether verification was actually started for this overlay, or found active/paused/finished when an existing placement was wrapped. `false` means no run is in flight (start was skipped, the dimension did not match, or the verifier was reset); the service only attaches a completion listener when this is `true` and the verifier is not finished.

---

## See Also

- **Software Detailed Design:** [LvcTrackingOverlay_SDD.md](./LvcTrackingOverlay_SDD.md)
