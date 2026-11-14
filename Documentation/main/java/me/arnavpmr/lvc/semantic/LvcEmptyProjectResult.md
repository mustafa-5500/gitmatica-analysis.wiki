# LvcEmptyProjectResult

> **Software Detailed Documentation:** [LvcEmptyProjectResult_SDD.md](./LvcEmptyProjectResult_SDD.md)  
> **Source File:** [LvcEmptyProjectResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcEmptyProjectResult.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcEmptyProjectResult` is the value [`LvcSemanticProjectOperations`](LvcSemanticProjectOperations.md) returns from `createEmptyProject` after creating a new semantic project directory and its empty manifest. `GuiLvcProjectBrowser` uses `projectName()` in the project-created message and refreshes its repository list, while integration tests inspect both components. The record is a plain carrier: it does not create, validate, or own the directory it names.

---

## Decomposition Diagram

Function-level call decomposition for `LvcEmptyProjectResult.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcEmptyProjectResult.java
skinparam packageStyle rectangle

rectangle "LvcEmptyProjectResult.java" <<FileLevel>> as file_LvcEmptyProjectResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcEmptyProjectResult {
    component "LvcEmptyProjectResult.java::<b>LvcEmptyProjectResult()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcEmptyProjectResult_decomposition_light.puml) · [dark theme](LvcEmptyProjectResult_decomposition_dark.puml)

---

## Fields

- `repositoryDirectory` (`Path`)  -  Repository directory computed by `LvcProjectPaths.repositoryDirectory` (under the game run directory's `gitmatica-projects/` folder) and created before the result is returned.
- `projectName` (`String`)  -  Normalized display name used as the manifest name and the site name; it is the trimmed input, or a generated `lvc-project-<epochMillis>` name when the input was null or blank.

---

## See Also

- **Software Detailed Design:** [LvcEmptyProjectResult_SDD.md](./LvcEmptyProjectResult_SDD.md)
