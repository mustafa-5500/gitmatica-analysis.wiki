# LvcProjectCreationResult

> **Software Detailed Documentation:** [LvcProjectCreationResult_SDD.md](./LvcProjectCreationResult_SDD.md)  
> **Source File:** [LvcProjectCreationResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcProjectCreationResult.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcProjectCreationResult` is the success value of creating a new LVC project from a Litematica selection: it carries the Git repository directory that was created and the full id of the commit that captured the selection. [`LvcSemanticProjectOperations`](./LvcSemanticProjectOperations.md) builds it synchronously in `createProject`, and [`LvcSemanticInitProjectTask`](../task/LvcSemanticInitProjectTask.md) returns it through the task callback used by the GUI's create-project action. `LvcCreateProjectAction` then reads `repositoryDirectory()` to open the project manager window and `commitId()` for the `gitmatica.message.lvc_project.created` message. Both components are non-null in instances produced by those paths, but the record validates nothing; the implicit `repositoryDirectory()` and `commitId()` accessors return the components as stored.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectCreationResult.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcProjectCreationResult.java
skinparam packageStyle rectangle

rectangle "LvcProjectCreationResult.java" <<FileLevel>> as file_LvcProjectCreationResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectCreationResult {
    component "LvcProjectCreationResult.java::<b>LvcProjectCreationResult()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcProjectCreationResult_decomposition_light.puml) · [dark theme](LvcProjectCreationResult_decomposition_dark.puml)

---

## Fields

- `repositoryDirectory` (`Path`)  -  Root directory of the created project repository, `gitmatica-projects/<display name>` under the game directory as resolved by `LvcProjectPaths.repositoryDirectory`. The directory already exists and contains the initialised `.git` repository when the result is created; the path is normalized but is absolute only when the producer was given an absolute game directory (the GUI passes `minecraft.gameDirectory.toPath()`).
- `commitId` (`String`)  -  Full 40-character SHA-1 commit name (`RevCommit.getName()`) of the commit that records the project manifest and its captured chunk objects. It comes from the initialising commit returned by `LvcCapturePublishCommitFlow.initProject` or `LvcSemanticRepository.initProjectFromCapture`, so it is never null in produced instances.

---

## See Also

- **Software Detailed Design:** [LvcProjectCreationResult_SDD.md](./LvcProjectCreationResult_SDD.md)
