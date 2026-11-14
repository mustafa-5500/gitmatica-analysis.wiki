# LvcLatestCommitUndoResult

> **Software Detailed Documentation:** [LvcLatestCommitUndoResult_SDD.md](./LvcLatestCommitUndoResult_SDD.md)  
> **Source File:** [LvcLatestCommitUndoResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcLatestCommitUndoResult.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [shortCommitId](#shortcommitid)
- [shortParentCommitId](#shortparentcommitid)
- [shortCommit](#shortcommit)
- [See Also](#see-also)


## Usage

`LvcLatestCommitUndoResult` reports a completed "delete latest version" reset: it carries the commit that was removed from the branch, its first parent (the commit HEAD now points at), and the branch that was reset. `LvcGitUndoOps` returns it from both undo calls - `undoLatestCommitKeepChanges`, used by `LvcVersionDeleteWorkflow` when the player keeps the changes, and `undoLatestCommitDeleteChanges`, currently exercised only by `LvcCheckoutUndoIntegrationTest` - after `git reset` has run, and `LvcVersionDeleteWorkflow` then reads `shortCommitId()` to name the deleted version in its success message. The components are full commit ids copied from a `LvcLatestCommitUndoTarget`, which `LvcGitUndoOps` computed before the reset. The implicit canonical constructor is public and validates nothing, so callers outside the undo helper must supply three non-null strings themselves.

---

## Decomposition Diagram

Function-level call decomposition for `LvcLatestCommitUndoResult.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcLatestCommitUndoResult.java
skinparam packageStyle rectangle

rectangle "LvcLatestCommitUndoResult.java" <<FileLevel>> as file_LvcLatestCommitUndoResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcLatestCommitUndoResult {
    component "LvcLatestCommitUndoResult.java::<b>LvcLatestCommitUndoResult()</b>" <<FunctionLevel>> as m_1
    component "LvcLatestCommitUndoResult.java::<b>shortCommit()</b>" <<FunctionLevel>> as m_2
    component "LvcLatestCommitUndoResult.java::<b>shortCommitId()</b>" <<FunctionLevel>> as m_3
    component "LvcLatestCommitUndoResult.java::<b>shortParentCommitId()</b>" <<FunctionLevel>> as m_4
  }
}

m_1 <--> m_3
m_1 <--> m_2
m_1 <--> m_4
m_3 <--> m_2
m_4 <--> m_2
@enduml
```

PlantUML sources: [light theme](LvcLatestCommitUndoResult_decomposition_light.puml) · [dark theme](LvcLatestCommitUndoResult_decomposition_dark.puml)

---

## Fields

- `commitId` (`String`) - Full 40-character SHA-1 of the commit that was removed from the branch; non-null in instances built by `LvcGitUndoOps`.
- `parentCommitId` (`String`) - Full SHA-1 of the removed commit's first parent, which is the commit the reset pointed the branch at.
- `branchName` (`String`) - Short branch name, with the `refs/heads/` prefix stripped, of the branch that was reset.

---

## shortCommitId

### Signature
```java
public String shortCommitId()
```

### Description
Delegates to `shortCommit`, returning at most the first eight characters of `commitId`. The GUI uses that form in the delete-version success message, where a full SHA-1 would be unreadable.

### Parameters
None.

### Returns
`String` - the first eight characters of `commitId`, or the whole value when it is shorter than eight characters.

---

## shortParentCommitId

### Signature
```java
public String shortParentCommitId()
```

### Description
Delegates to `shortCommit` for `parentCommitId`, giving the abbreviated form of the commit the branch was reset to. It mirrors `shortCommitId()` for messages that mention both sides of the reset; no in-tree caller reads it at this revision.

### Parameters
None.

### Returns
`String` - the first eight characters of `parentCommitId`, or the whole value when it is shorter than eight characters.

---

## shortCommit

### Signature
```java
private static String shortCommit(String commitId)
```

### Description
Shared truncation helper for both accessors: it returns `commitId.substring(0, Math.min(8, commitId.length()))`, so ids of eight or more characters are cut to eight and shorter ones - including the empty string - are returned unchanged. There is no null check and no ellipsis is appended, so a null component fails with `NullPointerException` from `substring`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Commit id to shorten; must be non-null. |

### Returns
`String` - the shortened commit id.

---

## See Also

- **Software Detailed Design:** [LvcLatestCommitUndoResult_SDD.md](./LvcLatestCommitUndoResult_SDD.md)
