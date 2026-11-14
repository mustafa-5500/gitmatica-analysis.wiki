# LvcUpdateAreasResult

> **Software Detailed Documentation:** [LvcUpdateAreasResult_SDD.md](./LvcUpdateAreasResult_SDD.md)  
> **Source File:** [LvcUpdateAreasResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcUpdateAreasResult.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcUpdateAreasResult` is the outcome object of a semantic update-areas operation: the commit produced by the update and the active site's region count afterwards. [`LvcSemanticProjectOperations`](LvcSemanticProjectOperations.md) builds it in `updateSemanticAreas` from `LvcSemanticRepository.CommitResult` and the updated manifest. Because `commit` is `@Nullable`, callers must handle the no-change case before using methods such as `RevCommit.getName()`. The two accessors are implicit record accessors.

---

## Decomposition Diagram

Function-level call decomposition for `LvcUpdateAreasResult.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcUpdateAreasResult.java
skinparam packageStyle rectangle

rectangle "LvcUpdateAreasResult.java" <<FileLevel>> as file_LvcUpdateAreasResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcUpdateAreasResult {
    component "LvcUpdateAreasResult.java::<b>LvcUpdateAreasResult()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcUpdateAreasResult_decomposition_light.puml) · [dark theme](LvcUpdateAreasResult_decomposition_dark.puml)

---

## Fields

- `commit` (`@Nullable RevCommit`)  -  Commit created by the update, or `null` when the underlying `LvcRepository.commitFilePatterns` found a clean working tree (no manifest, index, or object changes).
- `regionCount` (`int`)  -  Total number of sub-regions recorded for the active site after the update, read from the updated manifest; not the number of regions added, changed, or removed.

---

## See Also

- **Software Detailed Design:** [LvcUpdateAreasResult_SDD.md](./LvcUpdateAreasResult_SDD.md)
