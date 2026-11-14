# LvcBranchMergeStatus

> **Software Detailed Documentation:** [LvcBranchMergeStatus_SDD.md](./LvcBranchMergeStatus_SDD.md)  
> **Source File:** [LvcBranchMergeStatus.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcBranchMergeStatus.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcBranchMergeStatus` classifies what `LvcBranchMergeOps.mergeBranch` did, and is the first thing callers inspect on [`LvcBranchMergeResult`](./LvcBranchMergeResult.md). The merge workflow switches on it: `UP_TO_DATE` returns to the player immediately with an informational message and schedules no world restore, while `FAST_FORWARD` and `MERGED` both schedule the restore and differ only in the success message they show. The constants are also asserted directly by the merge integration tests, so the classification is part of the observable contract rather than a display detail. The values follow the order in which the merge method evaluates the two histories: already contained, fast-forwardable, then divergent.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBranchMergeStatus.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcBranchMergeStatus.java
skinparam packageStyle rectangle

rectangle "LvcBranchMergeStatus.java" <<FileLevel>> as file_LvcBranchMergeStatus {
}

@enduml
```

PlantUML sources: [light theme](LvcBranchMergeStatus_decomposition_light.puml) · [dark theme](LvcBranchMergeStatus_decomposition_dark.puml)

---

## Fields

- `UP_TO_DATE` (`LvcBranchMergeStatus`)  -  The source tip is already an ancestor of the target head, so nothing is written, `commitId` is the unchanged target head and `mergedChunks` is `0`.
- `FAST_FORWARD` (`LvcBranchMergeStatus`)  -  The target head is an ancestor of the source tip, so the target branch is hard-reset to the source commit; no merge commit is created and `previousHead` records the discarded target head.
- `MERGED` (`LvcBranchMergeStatus`)  -  The histories diverged, the semantic merge engine produced a merged manifest, and a merge commit with the target head as first parent and the source head as second parent was created.

---

## See Also

- **Software Detailed Design:** [LvcBranchMergeStatus_SDD.md](./LvcBranchMergeStatus_SDD.md)
