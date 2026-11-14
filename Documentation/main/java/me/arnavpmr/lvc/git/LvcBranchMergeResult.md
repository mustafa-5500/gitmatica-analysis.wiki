# LvcBranchMergeResult

> **Software Detailed Documentation:** [LvcBranchMergeResult_SDD.md](./LvcBranchMergeResult_SDD.md)  
> **Source File:** [LvcBranchMergeResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcBranchMergeResult.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcBranchMergeResult` is the immutable outcome object returned by both `LvcBranchMergeOps.mergeBranch` overloads. The merge workflow reads `status()` to choose its message and to skip the world restore when nothing changed, `commitId()` to drive the post-merge semantic restore and to focus the new history entry, and passes `targetBranch()`, `sourceBranch()` and `previousHead()` into the remote-apply path so a server-side apply can be journalled and rolled back. It is constructed only by `LvcBranchMergeOps` and carries no validation: the implicit canonical constructor stores the components in declaration order, so the producer is responsible for non-null branch names and for making `commitId` the head that results from the merge.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBranchMergeResult.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcBranchMergeResult.java
skinparam packageStyle rectangle

rectangle "LvcBranchMergeResult.java" <<FileLevel>> as file_LvcBranchMergeResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcBranchMergeResult {
    component "LvcBranchMergeResult.java::<b>LvcBranchMergeResult()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcBranchMergeResult_decomposition_light.puml) · [dark theme](LvcBranchMergeResult_decomposition_dark.puml)

---

## Fields

- `status` (`LvcBranchMergeStatus`)  -  Classification of the merge; non-null and decides whether the caller schedules a world restore at all.
- `targetBranch` (`String`)  -  Short name of the branch that was checked out during the merge, with the `refs/heads/` prefix removed; the target branch cannot be the source branch.
- `sourceBranch` (`String`)  -  Normalized short name of the merged branch (trimmed, `refs/heads/` prefix stripped); the same value that was used for the source ref lookup.
- `commitId` (`String`)  -  Full SHA-1-style hex id of the resulting head: the unchanged target head for `UP_TO_DATE`, the source tip for `FAST_FORWARD`, or the new merge commit for `MERGED`.
- `previousHead` (`@Nullable String`)  -  Hex id of the target head at the time of the call, forwarded to the remote-apply path as the rollback anchor; declared nullable so consumers must treat it as possibly absent.
- `regionCount` (`int`)  -  Total number of regions across all sites of the manifest that is current after the merge (target, source or merged manifest depending on the status).
- `mergedChunks` (`int`)  -  Number of chunk objects whose content was merged three-way; always `0` for `UP_TO_DATE` and `FAST_FORWARD`.

---

## See Also

- **Software Detailed Design:** [LvcBranchMergeResult_SDD.md](./LvcBranchMergeResult_SDD.md)
