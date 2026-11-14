# LvcTrackingOverlayRevisionTarget

> **Software Detailed Documentation:** [LvcTrackingOverlayRevisionTarget_SDD.md](./LvcTrackingOverlayRevisionTarget_SDD.md)  
> **Source File:** [LvcTrackingOverlayRevisionTarget.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevisionTarget.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcTrackingOverlayRevisionTarget` is the resolved commit pair for a requested overlay revision: the `HEAD` that was current when resolution ran, the commit whose tree should be rendered, and whether that tree is the synthetic air schematic used when a parent revision cannot exist. It is produced by [`LvcTrackingOverlayRevisionResolver.resolve`](./LvcTrackingOverlayRevisionResolver.md), which throws `IOException` if the repository or `HEAD` cannot be read, and it is consumed by `LvcSemanticOverlayTask` to choose the manifest and chunk source and by `LvcTrackingOverlayRevisionResolver.displayName` to build the overlay name. The canonical constructor performs no validation, so consumers should treat the resolver's output as the only valid source of instances and must handle the nullable `sourceCommitId`. The component accessors are implicit record members.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayRevisionTarget.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevisionTarget.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayRevisionTarget.java" <<FileLevel>> as file_LvcTrackingOverlayRevisionTarget {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayRevisionTarget {
    component "LvcTrackingOverlayRevisionTarget.java::<b>LvcTrackingOverlayRevisionTarget()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayRevisionTarget_decomposition_light.puml) · [dark theme](LvcTrackingOverlayRevisionTarget_decomposition_dark.puml)

---

## Fields

- `headCommitId` (`String`)  -  Full object id (`RevCommit.getName()`) of `HEAD` at resolution time; never null. It is both the revision guard  -  `LvcSemanticOverlayTask.validateRevisionHead` rejects the switch if the repository's `HEAD` no longer equals it  -  and the fallback descriptor commit id when `sourceCommitId` is null.
- `sourceCommitId` (`@Nullable String`)  -  Full id of the commit whose tree is rendered: `HEAD` for `CURRENT`, `HEAD`'s first parent for `PARENT`, and `null` only when `PARENT` is requested on a root commit. Consumers must handle null; the overlay task reads the manifest from `headCommitId` in that case, and `displayName` requires a non-null source whenever `airSchematic` is false.
- `airSchematic` (`boolean`)  -  `true` when the requested parent does not exist, meaning the overlay is an all-air schematic showing the entire build as added. The resolver constructs it as `true` exactly when `sourceCommitId` is `null`; the record itself does not enforce that pairing.

---

## See Also

- **Software Detailed Design:** [LvcTrackingOverlayRevisionTarget_SDD.md](./LvcTrackingOverlayRevisionTarget_SDD.md)
