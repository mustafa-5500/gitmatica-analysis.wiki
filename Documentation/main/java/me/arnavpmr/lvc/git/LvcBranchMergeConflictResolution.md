# LvcBranchMergeConflictResolution

> **Software Detailed Documentation:** [LvcBranchMergeConflictResolution_SDD.md](./LvcBranchMergeConflictResolution_SDD.md)  
> **Source File:** [LvcBranchMergeConflictResolution.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcBranchMergeConflictResolution.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcBranchMergeConflictResolution` names the three sides a player can pick when an LVC branch merge cannot be resolved automatically. [`LvcBranchMergeOps`](./LvcBranchMergeOps.md) signals that situation by throwing [`LvcMergeConflictException`](./LvcMergeConflictException.md); the merge-conflict dialog then offers one button per constant and hands the choice to the four-argument `mergeBranch` overload, whose `conflictResolution` parameter accepts `null` to keep the strict fail-on-conflict behaviour. The choice is not per file: the semantic merge engine applies the selected side to every conflict it meets in that merge, while non-conflicting edits from both branches are still merged normally.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBranchMergeConflictResolution.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcBranchMergeConflictResolution.java
skinparam packageStyle rectangle

rectangle "LvcBranchMergeConflictResolution.java" <<FileLevel>> as file_LvcBranchMergeConflictResolution {
}

@enduml
```

PlantUML sources: [light theme](LvcBranchMergeConflictResolution_decomposition_light.puml) · [dark theme](LvcBranchMergeConflictResolution_decomposition_dark.puml)

---

## Fields

- `BASE` (`LvcBranchMergeConflictResolution`)  -  Resolve with the merge-base (common ancestor) content.
- `INCOMING` (`LvcBranchMergeConflictResolution`)  -  Resolve with the source branch's content, meaning the branch being merged in.
- `YOURS` (`LvcBranchMergeConflictResolution`)  -  Resolve with the checked-out, target branch's content, meaning the branch the merge is applied to.

---

## See Also

- **Software Detailed Design:** [LvcBranchMergeConflictResolution_SDD.md](./LvcBranchMergeConflictResolution_SDD.md)
