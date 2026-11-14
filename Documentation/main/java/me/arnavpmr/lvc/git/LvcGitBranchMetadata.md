# LvcGitBranchMetadata

> **Software Detailed Documentation:** [LvcGitBranchMetadata_SDD.md](./LvcGitBranchMetadata_SDD.md)  
> **Source File:** [LvcGitBranchMetadata.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitBranchMetadata.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcGitBranchMetadata (Constructor)](#lvcgitbranchmetadata-constructor)
- [historyBranchRef](#historybranchref)
- [pushBranchRef](#pushbranchref)
- [configureRemoteTracking](#configureremotetracking)
- [rememberCurrentBranch](#remembercurrentbranch)
- [rememberBranchStart](#rememberbranchstart)
- [clearBranchStart](#clearbranchstart)
- [moveBranchMetadata](#movebranchmetadata)
- [branchStartCommit](#branchstartcommit)
- [rememberHistoryBranch](#rememberhistorybranch)
- [isLocalBranch](#islocalbranch)
- [See Also](#see-also)


## Usage

`LvcGitBranchMetadata` is the package-private owner of Gitmatica's branch bookkeeping inside `.git/config`: which branch currently owns the version history, and which commit each branch was created from. `LvcGitBranchOps` calls it after checkouts, branch creation, branch deletion and renames; `LvcGitHistoryOps` and `LvcGitRemoteOps` read the same keys; `LvcGitUndoOps` refreshes the history branch after resetting a branch. Every method takes an already-open JGit `Repository`, and the mutators write through `StoredConfig` and call `save()` themselves, so a caller must not cache a config object across calls. The class is not public and cannot be instantiated.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitBranchMetadata.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcGitBranchMetadata.java
skinparam packageStyle rectangle

rectangle "LvcGitBranchMetadata.java" <<FileLevel>> as file_LvcGitBranchMetadata {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGitBranchMetadata {
    component "LvcGitBranchMetadata.java::<b>LvcGitBranchMetadata()</b>" <<FunctionLevel>> as m_1
    component "LvcGitBranchMetadata.java::<b>branchStartCommit()</b>" <<FunctionLevel>> as m_2
    component "LvcGitBranchMetadata.java::<b>clearBranchStart()</b>" <<FunctionLevel>> as m_3
    component "LvcGitBranchMetadata.java::<b>configureRemoteTracking()</b>" <<FunctionLevel>> as m_4
    component "LvcGitBranchMetadata.java::<b>historyBranchRef()</b>" <<FunctionLevel>> as m_5
    component "LvcGitBranchMetadata.java::<b>isLocalBranch()</b>" <<FunctionLevel>> as m_6
    component "LvcGitBranchMetadata.java::<b>moveBranchMetadata()</b>" <<FunctionLevel>> as m_7
    component "LvcGitBranchMetadata.java::<b>pushBranchRef()</b>" <<FunctionLevel>> as m_8
    component "LvcGitBranchMetadata.java::<b>rememberBranchStart()</b>" <<FunctionLevel>> as m_9
    component "LvcGitBranchMetadata.java::<b>rememberCurrentBranch()</b>" <<FunctionLevel>> as m_10
    component "LvcGitBranchMetadata.java::<b>rememberHistoryBranch()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "resolve()" as ext_3
cloud "save()" as ext_1
cloud "setString()" as ext_2

m_3 --> ext_1
m_4 <--> m_5
m_4 <--> m_6
m_4 --> ext_2
m_5 <--> m_6
m_5 --> m_11
m_5 --> ext_3
m_7 <--> m_2
m_7 --> ext_2
m_7 --> ext_1
m_8 <--> m_5
m_8 <--> m_6
m_9 <--> m_2
m_9 --> ext_2
m_9 --> ext_1
m_10 <--> m_6
m_10 --> m_11
m_11 --> ext_2
m_11 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcGitBranchMetadata_decomposition_light.puml) · [dark theme](LvcGitBranchMetadata_decomposition_dark.puml)

---

## Fields

- `GIT_CONFIG_SECTION` (`String`)  -  Config section `"lvc"` for repository-wide Gitmatica settings; private to the class.
- `GIT_CONFIG_HISTORY_BRANCH_KEY` (`String`)  -  Key `"historyBranch"` in that section; normally holds a full ref name such as `refs/heads/main`, and `historyBranchRef` resolves whatever value is stored.
- `GIT_CONFIG_BRANCH_START_SECTION` (`String`)  -  Per-branch section `"lvcBranchStart"`; the short branch name is the subsection, giving `[lvcBranchStart "feature"]`.
- `GIT_CONFIG_BRANCH_START_KEY` (`String`)  -  Key `"commit"` inside the per-branch section; the value is `ObjectId.name()` of the commit the branch was created from.

---

## LvcGitBranchMetadata (Constructor)

### Signature
```java
private LvcGitBranchMetadata()
```

### Description
Empty private constructor that keeps this static helper class non-instantiable.

### Parameters
None.

### Returns
`LvcGitBranchMetadata` instance.

---

## historyBranchRef

### Signature
```java
static String historyBranchRef(Repository repository) throws IOException
```

### Description
Resolves the branch that owns the LVC version history, in order of preference: the local branch HEAD points at (also remembered), the configured `lvc.historyBranch` value when it is non-blank and resolvable, `refs/heads/main` when that ref exists, and finally the first ref returned by `getRefsByPrefix("refs/heads/")`. When none of those apply it returns the literal `Constants.HEAD`, which lets detached repositories degrade instead of failing. Reading the ref database or config can throw `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open repository whose HEAD, refs and config are inspected. |

### Returns
`String` - a full ref name (`refs/heads/...`) or `HEAD` when the repository has no local branch at all.

---

## pushBranchRef

### Signature
```java
static String pushBranchRef(Repository repository) throws IOException
```

### Description
Returns the local branch ref from `historyBranchRef` so it can be pushed. Detached repositories resolve to `HEAD`, which is not pushable, and that case throws `IOException("LVC repository has no local branch to push")` instead of pushing an ambiguous ref.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Repository whose history branch is resolved. |

### Returns
`String` - the full `refs/heads/...` ref that should be pushed.

---

## configureRemoteTracking

### Signature
```java
static void configureRemoteTracking(Repository repository, StoredConfig config) throws IOException
```

### Description
Adds `branch.<short>.remote = "origin"` and `branch.<short>.merge = "refs/heads/<short>"` for the history branch so a later `pull()` knows what to fast-forward. It writes into the supplied `StoredConfig` and never calls `save()`; `LvcGitRemoteOps.setRemote` saves afterwards. When the repository has no local branch the method returns without writing anything.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Repository used to resolve the current history branch. |
| `config` | `StoredConfig` | Config object that receives the two `branch` keys; the caller persists it. |

### Returns
`void`

---

## rememberCurrentBranch

### Signature
```java
static void rememberCurrentBranch(Repository repository) throws IOException
```

### Description
Reads `getFullBranch()` and forwards it to `rememberHistoryBranch` only when it names a local branch, so a detached HEAD leaves the recorded history branch untouched. `LvcGitBranchOps` calls it before checking out a raw commit id and after checking out a branch or resetting one to a commit; `LvcGitUndoOps` calls it after the undo reset.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Repository whose current branch should be recorded. |

### Returns
`void`

---

## rememberBranchStart

### Signature
```java
static void rememberBranchStart(Repository repository, String branchName, ObjectId startCommit) throws IOException
```

### Description
Records `startCommit.name()` under `[lvcBranchStart "<branchName>"] commit` when it differs from the stored value, then saves the config. The comparison keeps redundant config writes off the branch-creation path, and `save()` failing propagates as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Repository whose config is updated. |
| `branchName` | `String` | Short branch name used as the config subsection. |
| `startCommit` | `ObjectId` | Commit the branch was created from; stored as its hex name. |

### Returns
`void`

---

## clearBranchStart

### Signature
```java
static void clearBranchStart(Repository repository, String branchName) throws IOException
```

### Description
Removes the whole `[lvcBranchStart "<branchName>"]` section and saves, discarding the recorded start commit when a branch is deleted.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Repository whose config is updated. |
| `branchName` | `String` | Short branch name whose section is removed. |

### Returns
`void`

---

## moveBranchMetadata

### Signature
```java
static void moveBranchMetadata(Repository repository, String oldName, String newName) throws IOException
```

### Description
Migrates bookkeeping when a branch is renamed. It reads the old start commit, unsets the `lvcBranchStart` section for both the old and the new name, re-inserts the start commit under the new name when it was non-blank, rewrites `lvc.historyBranch` from `refs/heads/<oldName>` to `refs/heads/<newName>` when it pointed at the old branch, and saves once. Nothing else in the config is touched.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Repository whose config is updated. |
| `oldName` | `String` | Short name of the branch before the rename. |
| `newName` | `String` | Short name of the branch after the rename. |

### Returns
`void`

---

## branchStartCommit

### Signature
```java
@Nullable
static String branchStartCommit(Repository repository, String branchName)
```

### Description
Reads `[lvcBranchStart "<branchName>"] commit` from the config. It never writes and never normalizes the value, so a stale or malformed stored id is returned as-is; `LvcGitHistoryOps` resolves it and falls back when it no longer names an ancestor of the branch tip.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Repository whose config is read. |
| `branchName` | `String` | Short branch name whose start commit is requested. |

### Returns
`String` - the stored commit id, or `null` when no start commit was recorded.

---

## rememberHistoryBranch

### Signature
```java
static void rememberHistoryBranch(Repository repository, String fullBranch) throws IOException
```

### Description
Stores `fullBranch` in `lvc.historyBranch` and saves the config, but only when the stored value differs. Callers pass a full ref name such as `refs/heads/main`; the method does not validate or normalize it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Repository whose config is updated. |
| `fullBranch` | `String` | Full ref name to record as the history branch. |

### Returns
`void`

---

## isLocalBranch

### Signature
```java
private static boolean isLocalBranch(@Nullable String branch)
```

### Description
Null-safe prefix test for `Constants.R_HEADS`; `null`, a detached HEAD id or any other ref namespace returns `false`. It is the single gate used by `historyBranchRef`, `pushBranchRef`, `configureRemoteTracking` and `rememberCurrentBranch`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branch` | `String` | Ref name to test; `null` is allowed and returns `false`. |

### Returns
`boolean` - `true` when the value starts with `refs/heads/`.

---

## See Also

- **Software Detailed Design:** [LvcGitBranchMetadata_SDD.md](./LvcGitBranchMetadata_SDD.md)
