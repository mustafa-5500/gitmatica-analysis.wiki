# LvcTrackingOverlayEntry

> **Software Detailed Documentation:** [LvcTrackingOverlayEntry_SDD.md](./LvcTrackingOverlayEntry_SDD.md)  
> **Source File:** [LvcTrackingOverlayEntry.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayEntry.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcTrackingOverlayEntry` is the package-private registry value that pairs the live [`LvcTrackingOverlay`](./LvcTrackingOverlay.md) for a repository with the optional descriptor recording the commit, site, dimension, cache file, overlay name and revision it was built from. `LvcTrackingOverlayService` builds entries whenever an overlay becomes tracked — in `trackOverlay` for added, restored, focused and refreshed overlays, and in `persistedEntryIfCurrent` when it reattaches to a placement that survived a restart — and `LvcTrackingOverlayRegistry.entry` hands them back to service code that compares the tracked overlay against the project's current `HEAD` (`entryMatchesTarget`) or asks which revision is displayed. The descriptor is nullable: it is `null` when no HEAD or cache file was available at tracking time, so consumers fall back to cache-freshness checks. The record is package-private and its accessors are implicit, so only the `me.arnavpmr.lvc.overlay` package can name or construct it.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayEntry.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayEntry.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayEntry.java" <<FileLevel>> as file_LvcTrackingOverlayEntry {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayEntry {
    component "LvcTrackingOverlayEntry.java::<b>LvcTrackingOverlayEntry()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayEntry_decomposition_light.puml) · [dark theme](LvcTrackingOverlayEntry_decomposition_dark.puml)

---

## Fields

- `overlay` (`LvcTrackingOverlay`)  -  The tracked overlay handle (placement, verifier, `verifierStarted`); never null, and its placement is the one already registered with Litematica for this repository.
- `descriptor` (`@Nullable LvcTrackingOverlayDescriptor`)  -  Immutable metadata snapshot persisted to `.git/lvc-cache/tracking-overlay.json`; `null` when the service could not determine a commit or cache file, in which case no descriptor is written and matching relies on `isSemanticTrackingCacheCurrent`. Returned as-is; the record neither copies nor validates it.

---

## See Also

- **Software Detailed Design:** [LvcTrackingOverlayEntry_SDD.md](./LvcTrackingOverlayEntry_SDD.md)
