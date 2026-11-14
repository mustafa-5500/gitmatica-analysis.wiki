# LvcCommitInfo

> **Software Detailed Documentation:** [LvcCommitInfo_SDD.md](./LvcCommitInfo_SDD.md)  
> **Source File:** [LvcCommitInfo.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcCommitInfo.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [See Also](#see-also)


## Usage

`LvcCommitInfo` is the immutable, display-ready description of one history commit, produced in bulk by [`LvcGitHistoryOps`](./LvcGitHistoryOps.md) `listCommits`. The project GUI consumes it throughout: the history list renders `shortId`, `message` and `author` and filters on `message`, `description`, `author`, `id` and `shortId`; the metadata panel renders `message`, `author`, `time`, `shortId`, `description` and `changes`; and the checkout and version-delete workflows use `id()` as the Git handle while showing `shortId()` to the player. The record declares no validation, and the display code defensively null-checks `description` and `changes` even though `listCommits` supplies both.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCommitInfo.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcCommitInfo.java
skinparam packageStyle rectangle

rectangle "LvcCommitInfo.java" <<FileLevel>> as file_LvcCommitInfo {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCommitInfo {
    component "LvcCommitInfo.java::<b>LvcCommitInfo()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcCommitInfo_decomposition_light.puml) · [dark theme](LvcCommitInfo_decomposition_dark.puml)

---

## Fields

- `id` (`String`)  -  Full commit hash from `RevCommit.getName()`; the stable handle used for checkout, reset, delete and undo operations.
- `shortId` (`String`)  -  The first eight characters of `id` (fewer only for shorter hashes); the abbreviated form shown in the history list and metadata panel and accepted as a search prefix.
- `message` (`String`)  -  Commit short message (`RevCommit.getShortMessage()`, effectively the first line); the history entry title and the main filter text.
- `description` (`String`)  -  Remainder of the full commit message after the short message, stripped; empty when the message is blank, and the whole trimmed message when the short message is not a prefix of it.
- `author` (`String`)  -  Author name from `RevCommit.getAuthorIdent().getName()`; the author identity, not the committer.
- `time` (`String`)  -  Author timestamp preformatted as `yyyy-MM-dd HH:mm:ss` in the JVM default time zone by `LvcGitHistoryOps.formatCommitTime`.
- `subRegionCount` (`int`)  -  Number of regions across all sites of the manifest stored at that commit, or `-1` when the manifest blob is missing, unparseable or lacks a `sites` array.
- `changes` (`String`)  -  Change-summary slot; `listCommits` always passes `""`, so the metadata panel substitutes the translated `gitmatica.gui.label.lvc_project.changes_unavailable` label when it is blank.

---

## See Also

- **Software Detailed Design:** [LvcCommitInfo_SDD.md](./LvcCommitInfo_SDD.md)
