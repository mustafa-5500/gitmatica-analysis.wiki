# LvcSemanticCheckoutPreflight

> **Software Detailed Documentation:** [LvcSemanticCheckoutPreflight_SDD.md](./LvcSemanticCheckoutPreflight_SDD.md)  
> **Source File:** [LvcSemanticCheckoutPreflight.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticCheckoutPreflight.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcSemanticCheckoutPreflight` is the value returned by the semantic preflight checks in [`LvcSemanticProjectOperations`](./LvcSemanticProjectOperations.md): it pairs the world-versus-site scan (`scanResult`) with the active site's tracked region count (`regionCount`). `preflightSemanticCheckout` and `preflightSemanticClearArea` delegate to the same private routine, so the record describes either "can this version be checked out?" or "can this area be cleared?" with the same data; the checks the record supports are `scanResult.clean()` and `scanResult.unknownChunks()`, and `regionCount` is the count formatted by `LvcOperationCoordinator.regionCountText(int)` in GUI messages. The record has no in-tree consumer at this revision - the GUI checkout flow uses `LvcSemanticCheckoutTask.PreflightResult` and Clear Area uses [`LvcSemanticClearTask`](../task/LvcSemanticClearTask.md) - but it is the return contract of the synchronous operations API. The implicit `scanResult()` and `regionCount()` accessors are its only members.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticCheckoutPreflight.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticCheckoutPreflight.java
skinparam packageStyle rectangle

rectangle "LvcSemanticCheckoutPreflight.java" <<FileLevel>> as file_LvcSemanticCheckoutPreflight {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticCheckoutPreflight {
    component "LvcSemanticCheckoutPreflight.java::<b>LvcSemanticCheckoutPreflight()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcSemanticCheckoutPreflight_decomposition_light.puml) · [dark theme](LvcSemanticCheckoutPreflight_decomposition_dark.puml)

---

## Fields

- `scanResult` (`LvcSemanticScanResult`)  -  Comparison of the live world against the active site's checked-out manifest, built by `LvcSemanticScanResult.compare` from `LvcCaptureEngine.scanSite` output and `LvcSemanticRepository.computeTrackedHashesFromFullObjects`. It counts unchanged, changed, added, removed and unknown tracked chunks and may carry up to eight mismatch samples when the site is dirty and no tracked chunk is unloaded. Never null in produced instances.
- `regionCount` (`int`)  -  Number of tracked sub-regions in the active site (`site.regions().size()`), read from the manifest while the preflight runs. Non-negative in produced instances; it counts regions, not chunks.

---

## See Also

- **Software Detailed Design:** [LvcSemanticCheckoutPreflight_SDD.md](./LvcSemanticCheckoutPreflight_SDD.md)
