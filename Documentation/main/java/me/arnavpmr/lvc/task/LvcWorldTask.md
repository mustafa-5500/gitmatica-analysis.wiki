# LvcWorldTask

> **Software Detailed Documentation:** [LvcWorldTask_SDD.md](./LvcWorldTask_SDD.md)  
> **Source File:** [LvcWorldTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcWorldTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [See Also](#see-also)


## Usage

`LvcWorldTask` is a package-private marker interface that declares no methods. Every Gitmatica task implements it: `LvcTaskBase` does so for all task engines, and the two specialized tasks that extend Litematica base classes directly (`LvcSparseCommandPasteTask` and `LvcAuthoritativeClientSyncTask`) declare it themselves. `LvcTaskRegistry` tests `task instanceof LvcWorldTask` to find and stop Gitmatica tasks in both Litematica schedulers when a world unloads, and the integration suite asserts that the specialized tasks stay world-bound. Because the interface is package-private (it has no `public` modifier), only classes in `me.arnavpmr.lvc.task` can implement it, which keeps unrelated `ITask` implementations out of that cleanup predicate.

---

## Decomposition Diagram

Function-level call decomposition for `LvcWorldTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcWorldTask.java
skinparam packageStyle rectangle

rectangle "LvcWorldTask.java" <<FileLevel>> as file_LvcWorldTask {
}

@enduml
```

PlantUML sources: [light theme](LvcWorldTask_decomposition_light.puml) · [dark theme](LvcWorldTask_decomposition_dark.puml)

---

## See Also

- **Software Detailed Design:** [LvcWorldTask_SDD.md](./LvcWorldTask_SDD.md)
