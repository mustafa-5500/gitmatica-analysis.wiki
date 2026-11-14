# LvcGitUndoOps

> **Software Detailed Documentation:** [LvcGitUndoOps_SDD.md](./LvcGitUndoOps_SDD.md)  
> **Source File:** [LvcGitUndoOps.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitUndoOps.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcGitUndoOps (Constructor)](#lvcgitundoops-constructor)
- [latestCommitUndoTarget (Path)](#latestcommitundotarget-path)
- [undoLatestCommitKeepChanges](#undolatestcommitkeepchanges)
- [undoLatestCommitDeleteChanges](#undolatestcommitdeletechanges)
- [undoLatestCommit](#undolatestcommit)
- [latestCommitUndoTarget (Repository)](#latestcommitundotarget-repository)
- [See Also](#see-also)


## Usage

`LvcGitUndoOps` implements Gitmatica's "delete latest version": it reads the newest commit on the current branch and resets the branch to that commit's first parent, either keeping the removed files in the working tree (`MIXED`) or discarding them (`HARD`). `LvcVersionDeleteWorkflow` calls `latestCommitUndoTarget` to learn the commit and parent it is about to act on, and calls `undoLatestCommitKeepChanges` for the keep-changes action; the delete-changes variant is the direct Git-only counterpart exercised by the integration tests. Both variants require a local branch with at least two commits — undoing the only version fails with `IOException` — and both leave the repository on the branch they reset. The returned records carry the removed commit, its parent and the branch, so the GUI can show short ids.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitUndoOps.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcGitUndoOps.java
skinparam packageStyle rectangle

rectangle "LvcGitUndoOps.java" <<FileLevel>> as file_LvcGitUndoOps {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGitUndoOps {
    component "LvcGitUndoOps.java::<b>LvcGitUndoOps()</b>" <<FunctionLevel>> as m_1
    component "LvcGitUndoOps.java::<b>latestCommitUndoTarget()</b>" <<FunctionLevel>> as m_2
    component "LvcGitUndoOps.java::<b>undoLatestCommit()</b>" <<FunctionLevel>> as m_3
    component "LvcGitUndoOps.java::<b>undoLatestCommitDeleteChanges()</b>" <<FunctionLevel>> as m_4
    component "LvcGitUndoOps.java::<b>undoLatestCommitKeepChanges()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "LvcLatestCommitUndoResult()" as ext_7
cloud "LvcLatestCommitUndoTarget()" as ext_3
cloud "currentBranch()" as ext_1
cloud "debug()" as ext_4
cloud "rememberCurrentBranch()" as ext_6
cloud "reset()" as ext_5
cloud "resolveHeadCommitId()" as ext_2

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_3 <--> m_2
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_4 <--> m_3
m_5 <--> m_3
@enduml
```

PlantUML sources: [light theme](LvcGitUndoOps_decomposition_light.puml) · [dark theme](LvcGitUndoOps_decomposition_dark.puml)

---

## LvcGitUndoOps (Constructor)

### Signature
```java
private LvcGitUndoOps()
```

### Description
Empty private constructor that keeps the class non-instantiable; all operations are static.

### Parameters
None.

### Returns
`LvcGitUndoOps` instance.

---

## latestCommitUndoTarget (Path)

### Signature
```java
public static LvcLatestCommitUndoTarget latestCommitUndoTarget(Path repositoryDirectory) throws IOException
```

### Description
Read-only probe that opens the repository and a `RevWalk` and delegates to the package-private overload. It throws `IOException` when the repository cannot be opened, when HEAD is not on a local branch, when the branch has no commit yet, or when the newest commit is a root commit with no parent.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC working directory containing the Git repository; must not be null. |

### Returns
`LvcLatestCommitUndoTarget` - the newest commit id, its first parent's id, and the short branch name.

---

## undoLatestCommitKeepChanges

### Signature
```java
public static LvcLatestCommitUndoResult undoLatestCommitKeepChanges(Path repositoryDirectory)
        throws GitAPIException, IOException
```

### Description
Resets the branch to the parent of its newest commit with `ResetCommand.ResetType.MIXED`, so the removed version's files stay in the working tree as uncommitted changes. It delegates to `undoLatestCommit` with operation description `"keep changes"`, which is what appears in the debug log. The same preconditions and `IOException`s as `latestCommitUndoTarget` apply, plus JGit failures from the reset.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC working directory containing the Git repository; must not be null. |

### Returns
`LvcLatestCommitUndoResult` - the removed commit id, its parent id and the branch that was reset.

---

## undoLatestCommitDeleteChanges

### Signature
```java
public static LvcLatestCommitUndoResult undoLatestCommitDeleteChanges(Path repositoryDirectory)
        throws GitAPIException, IOException
```

### Description
Same flow as `undoLatestCommitKeepChanges` but with `ResetCommand.ResetType.HARD`, so the working tree is also rewound and the content of the deleted version is lost. The operation description passed to the shared implementation is `"delete changes"`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC working directory containing the Git repository; must not be null. |

### Returns
`LvcLatestCommitUndoResult` - the removed commit id, its parent id and the branch that was reset.

---

## undoLatestCommit

### Signature
```java
private static LvcLatestCommitUndoResult undoLatestCommit(Path repositoryDirectory,
                                                          ResetCommand.ResetType resetType,
                                                          String operationDescription)
        throws GitAPIException, IOException
```

### Description
Shared implementation of both undo variants. It null-checks the directory, opens `Git` and a `RevWalk` in one try-with-resources, computes the target through the package-private `latestCommitUndoTarget`, logs the operation, resets to `target.parentCommitId()` with the requested `ResetType`, and calls `LvcGitBranchMetadata.rememberCurrentBranch` so the history-branch bookkeeping still points at the reset branch. The result record is built from the target, not re-read from the repository.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC working directory containing the Git repository; must not be null. |
| `resetType` | `ResetCommand.ResetType` | Git reset mode: `MIXED` keeps the files, `HARD` discards them. |
| `operationDescription` | `String` | Wording used in the debug log, e.g. `keep changes` or `delete changes`. |

### Returns
`LvcLatestCommitUndoResult` - the removed commit id, its parent id and the branch that was reset.

---

## latestCommitUndoTarget (Repository)

### Signature
```java
private static LvcLatestCommitUndoTarget latestCommitUndoTarget(Repository repository, RevWalk revWalk)
        throws IOException
```

### Description
Computes the undo target on an already-open repository: `LvcGitBranchOps.currentBranch` rejects a detached HEAD with `IOException("LVC repository is not on a local branch")`, the `refs/heads/` prefix is stripped for the branch name, and `LvcGitBranchOps.resolveHeadCommitId` supplies the tip. A missing tip throws `IOException("Create the first version before deleting a version")`; a tip with zero parents throws `IOException("Cannot delete the only version")`. Otherwise the parent commit is parsed and both full ids plus the branch name are returned.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open repository whose HEAD and refs are inspected. |
| `revWalk` | `RevWalk` | Walk reused to parse the tip and its parent. |

### Returns
`LvcLatestCommitUndoTarget` - the newest commit id, its first parent's id, and the short branch name.

---

## See Also

- **Software Detailed Design:** [LvcGitUndoOps_SDD.md](./LvcGitUndoOps_SDD.md)
