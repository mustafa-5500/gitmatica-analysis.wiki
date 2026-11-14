# LvcProjectSummary

> **Software Detailed Documentation:** [LvcProjectSummary_SDD.md](./LvcProjectSummary_SDD.md)  
> **Source File:** [LvcProjectSummary.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/project/LvcProjectSummary.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcProjectSummary` is the read-only view of one LVC project that the project browser renders: the manifest's display name, the number of versions (commits) reachable from local branches, and the world origin of the project's tracking overlay when one is loaded. It is produced by `LvcProjectCatalog.summarize`, which computes the values and caches the record, and it is consumed by `WidgetLvcProjectRepositoryBrowser` when the selected entry changes. The record carries no repository handle and no paths, so it is safe to keep in GUI state; `origin()` is `null` whenever no Gitmatica tracking placement is currently attached to the repository.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectSummary.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/project/LvcProjectSummary.java
skinparam packageStyle rectangle

rectangle "LvcProjectSummary.java" <<FileLevel>> as file_LvcProjectSummary {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectSummary {
    component "LvcProjectSummary.java::<b>LvcProjectSummary()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcProjectSummary_decomposition_light.puml) · [dark theme](LvcProjectSummary_decomposition_dark.puml)

---

## Fields

- `name` (`String`)  -  Project display name read from `LvcManifest.name()`; never null for a repository that passed validation, but the record itself performs no null or blank check.
- `versionCount` (`int`)  -  Commit count across all local branches, as returned by `LvcGitHistoryOps.countCommitsAcrossLocalBranches`; `0` for a repository with no commits.
- `origin` (`@Nullable BlockPos`)  -  World-space origin of the loaded tracking placement, or `null` when `LvcTrackingOverlayService.trackingOverlayOrigin` finds no placement; the value is a Minecraft `BlockPos` and is immutable.

---

## See Also

- **Software Detailed Design:** [LvcProjectSummary_SDD.md](./LvcProjectSummary_SDD.md)
