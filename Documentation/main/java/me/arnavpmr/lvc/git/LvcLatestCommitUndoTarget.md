# LvcLatestCommitUndoTarget

> **Software Detailed Documentation:** [LvcLatestCommitUndoTarget_SDD.md](./LvcLatestCommitUndoTarget_SDD.md)  
> **Source File:** [LvcLatestCommitUndoTarget.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcLatestCommitUndoTarget.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [shortCommitId](#shortcommitid)
- [shortParentCommitId](#shortparentcommitid)
- [shortCommit](#shortcommit)
- [See Also](#see-also)


## Usage

`LvcLatestCommitUndoTarget` describes the reset that "delete latest version" would perform, without performing it: the commit that would be removed, its first parent (where HEAD would move), and the branch that would move. `LvcGitUndoOps.latestCommitUndoTarget(Path)` builds it by resolving HEAD and `HEAD`'s first parent, and `LvcVersionDeleteWorkflow` reads `branchName()` and `parentCommitId()` to drive a remote delete, where the reset runs on the server instead of locally. The same record is the intermediate value inside `LvcGitUndoOps.undoLatestCommit`, whose `LvcLatestCommitUndoResult` copies its three components. The implicit canonical constructor validates nothing, but `LvcGitUndoOps` refuses to produce one when there is no HEAD commit or when that commit has no parent, so production instances always name an existing parent.

---

## Decomposition Diagram

Function-level call decomposition for `LvcLatestCommitUndoTarget.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcLatestCommitUndoTarget.java
skinparam packageStyle rectangle

rectangle "LvcLatestCommitUndoTarget.java" <<FileLevel>> as file_LvcLatestCommitUndoTarget {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcLatestCommitUndoTarget {
    component "LvcLatestCommitUndoTarget.java::<b>LvcLatestCommitUndoTarget()</b>" <<FunctionLevel>> as m_1
    component "LvcLatestCommitUndoTarget.java::<b>shortCommit()</b>" <<FunctionLevel>> as m_2
    component "LvcLatestCommitUndoTarget.java::<b>shortCommitId()</b>" <<FunctionLevel>> as m_3
    component "LvcLatestCommitUndoTarget.java::<b>shortParentCommitId()</b>" <<FunctionLevel>> as m_4
  }
}

m_1 <--> m_3
m_1 <--> m_2
m_1 <--> m_4
m_3 <--> m_2
m_4 <--> m_2
@enduml
```

PlantUML sources: [light theme](LvcLatestCommitUndoTarget_decomposition_light.puml) · [dark theme](LvcLatestCommitUndoTarget_decomposition_dark.puml)

---

## Fields

- `commitId` (`String`) - Full 40-character SHA-1 of the commit that a reset would remove, taken from `RevCommit.getName()` of HEAD.
- `parentCommitId` (`String`) - Full SHA-1 of that commit's first parent, which is the ref a reset would point the branch at.
- `branchName` (`String`) - Short branch name of the current branch, with the `refs/heads/` prefix stripped from `Repository.getFullBranch()`.

---

## shortCommitId

### Signature
```java
public String shortCommitId()
```

### Description
Delegates to `shortCommit`, returning at most the first eight characters of `commitId` for display. It mirrors the accessor on `LvcLatestCommitUndoResult`; no in-tree caller reads it on a target at this revision.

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
Delegates to `shortCommit` for `parentCommitId`, giving the abbreviated form of the commit a reset would move the branch to. No in-tree caller reads it at this revision; the remote-delete path passes the full `parentCommitId()` instead.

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
Shared truncation helper for both accessors: `commitId.substring(0, Math.min(8, commitId.length()))`. Ids of eight or more characters are cut to eight, shorter ones - including the empty string - are returned unchanged, and no ellipsis or null check is applied, so a null component fails with `NullPointerException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Commit id to shorten; must be non-null. |

### Returns
`String` - the shortened commit id.

---

## See Also

- **Software Detailed Design:** [LvcLatestCommitUndoTarget_SDD.md](./LvcLatestCommitUndoTarget_SDD.md)
