# LvcProject

> **Software Detailed Documentation:** [LvcProject_SDD.md](./LvcProject_SDD.md)  
> **Source File:** [LvcProject.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/project/LvcProject.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcProject` is the value pair Gitmatica's project browsing code passes around: a display name together with the `Path` of the project's LVC repository working tree. `LvcProjectCatalog.listProjects` creates one for each accepted child of the `gitmatica-projects` directory, and `WidgetLvcProjectRepositoryBrowser` creates one for the project entry the player selects, then hands it to `LvcProjectCatalog.summarize`. Instances are constructed directly with `new LvcProject(name, directory)`; the record applies no validation, so the caller must supply the intended repository path, and consumers read the components through `name()` and `directory()`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProject.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/project/LvcProject.java
skinparam packageStyle rectangle

rectangle "LvcProject.java" <<FileLevel>> as file_LvcProject {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProject {
    component "LvcProject.java::<b>LvcProject()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcProject_decomposition_light.puml) · [dark theme](LvcProject_decomposition_dark.puml)

---

## Fields

- `name` (`String`)  -  Project display name. The catalog uses the repository directory's file name and the browser uses the directory entry's name, but the record itself neither derives nor trims the value and does not reject `null` or blank input; behind the `name()` accessor.
- `directory` (`Path`)  -  Repository working-tree path, stored exactly as supplied. The record does not normalize it or check that it exists or holds a Git repository; `LvcProjectCatalog.summarize` performs `toAbsolutePath().normalize()` itself. Behind the `directory()` accessor.

---

## See Also

- **Software Detailed Design:** [LvcProject_SDD.md](./LvcProject_SDD.md)
