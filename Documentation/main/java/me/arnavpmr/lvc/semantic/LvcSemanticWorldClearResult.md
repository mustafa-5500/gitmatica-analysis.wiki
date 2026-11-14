# LvcSemanticWorldClearResult

> **Software Detailed Documentation:** [LvcSemanticWorldClearResult_SDD.md](./LvcSemanticWorldClearResult_SDD.md)  
> **Source File:** [LvcSemanticWorldClearResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticWorldClearResult.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcSemanticWorldClearResult` reports a completed semantic Clear Area: how many tracked sub-regions the active site contained and how many blocks the restore engine actually turned into air. The GUI path produces it from [`LvcSemanticClearTask`](../task/LvcSemanticClearTask.md)`result()` after the chunked engine finishes, and the synchronous [`LvcSemanticProjectOperations`](./LvcSemanticProjectOperations.md).`clearSemanticArea` builds the same pair after looping the engine to completion. `LvcAreaWorkflow` passes `clearedBlocks()` and `regionCount()` to the `gitmatica.message.lvc_project.clear_area_cleared` success message. Only successful runs produce the record; both values are plain counts taken from one engine run, and the implicit accessors are its only members.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticWorldClearResult.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticWorldClearResult.java
skinparam packageStyle rectangle

rectangle "LvcSemanticWorldClearResult.java" <<FileLevel>> as file_LvcSemanticWorldClearResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticWorldClearResult {
    component "LvcSemanticWorldClearResult.java::<b>LvcSemanticWorldClearResult()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcSemanticWorldClearResult_decomposition_light.puml) · [dark theme](LvcSemanticWorldClearResult_decomposition_dark.puml)

---

## Fields

- `regionCount` (`int`)  -  Number of tracked sub-regions of the active site (`site.regions().size()`) captured when the clear started; `LvcSemanticClearTask` caches it in `init()` before stepping the engine. Never negative in produced instances.
- `clearedBlocks` (`int`)  -  Value of `LvcSemanticRestoreEngine.restoredBlocks()` at completion, i.e. the number of target blocks `LvcSemanticWorldApplier.clearBlock` actually changed. Positions that were already air are not counted, because `clearBlock` returns false for them and the engine increments only on true.

---

## See Also

- **Software Detailed Design:** [LvcSemanticWorldClearResult_SDD.md](./LvcSemanticWorldClearResult_SDD.md)
