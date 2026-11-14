# LvcGitHeadSnapshot

> **Software Detailed Documentation:** [LvcGitHeadSnapshot_SDD.md](./LvcGitHeadSnapshot_SDD.md)  
> **Source File:** [LvcGitHeadSnapshot.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitHeadSnapshot.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [capture](#capture)
- [restore](#restore)
- [See Also](#see-also)


## Usage

`LvcGitHeadSnapshot` records where HEAD pointed before an operation so it can be put back afterwards: `capture` opens the repository, reads the full branch ref and the resolved `HEAD` commit, and returns only strings, so the snapshot outlives any JGit handle. `restore` replays the snapshot against the repository directory - checking out the branch when the captured ref was a local branch, or checking out the captured commit id (detached HEAD) otherwise. Both methods open and close their own `Git` instance, so no repository handle is shared with, or closed by, the caller. Both components are nullable because an unborn or unreadable HEAD produces no values; a snapshot with two `null` components restores nothing. No in-tree caller references the type at this revision.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitHeadSnapshot.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcGitHeadSnapshot.java
skinparam packageStyle rectangle

rectangle "LvcGitHeadSnapshot.java" <<FileLevel>> as file_LvcGitHeadSnapshot {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGitHeadSnapshot {
    component "LvcGitHeadSnapshot.java::<b>LvcGitHeadSnapshot()</b>" <<FunctionLevel>> as m_1
    component "LvcGitHeadSnapshot.java::<b>capture()</b>" <<FunctionLevel>> as m_2
    component "LvcGitHeadSnapshot.java::<b>restore()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "checkout()" as ext_2
cloud "resolve()" as ext_1

m_1 <--> m_2
m_1 --> ext_1
m_1 <--> m_1
m_1 --> m_3
m_1 --> ext_2
m_2 --> ext_1
m_2 <--> m_1
m_3 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcGitHeadSnapshot_decomposition_light.puml) · [dark theme](LvcGitHeadSnapshot_decomposition_dark.puml)

---

## Fields

- `fullBranch` (`@Nullable String`) - Value reported by `Repository.getFullBranch()`: `refs/heads/<name>` while HEAD is on a local branch, a commit id when HEAD is detached, `null` when JGit has no HEAD ref to report.
- `commitId` (`@Nullable String`) - Object name of the commit `HEAD` resolved to, as `ObjectId.getName()` (40 hex characters), or `null` when `Constants.HEAD` does not resolve, for example on an unborn branch.

---

## capture

### Signature
```java
public static LvcGitHeadSnapshot capture(Path repositoryDirectory) throws IOException
```

### Description
Opens the working tree at `repositoryDirectory` with `Git.open`, reads `getRepository().getFullBranch()` and resolves `Constants.HEAD`, then stores the object name through `ObjectId.getName()` or `null` when the resolution returned `null`. The `Git` instance is closed before the method returns, so the result holds no open resources; an unreadable directory or non-repository path fails with `IOException` from `Git.open`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Directory of the Git working tree (the folder containing `.git`, not `.git` itself); non-null, since `toFile()` is called on it. |

### Returns
`LvcGitHeadSnapshot` - an immutable snapshot; either component may be `null`.

---

## restore

### Signature
```java
public void restore(Path repositoryDirectory) throws GitAPIException, IOException
```

### Description
Reopens the repository and moves HEAD back to the captured position. If `fullBranch` is non-null and starts with `refs/heads/`, it checks out that branch by its short name (the ref prefix stripped) and returns; otherwise, if `commitId` is non-null, it checks out that commit id, which leaves HEAD detached. When both components are `null` the repository is opened and closed with no change. Checkout does not force, so locally modified files can fail the restore with `CheckoutConflictException`, and a branch that has since been renamed or deleted fails with `RefNotFoundException` - both are `GitAPIException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Directory of the Git working tree to restore; must still be a valid repository. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcGitHeadSnapshot_SDD.md](./LvcGitHeadSnapshot_SDD.md)
