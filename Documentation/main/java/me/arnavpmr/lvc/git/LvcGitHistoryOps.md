# LvcGitHistoryOps

> **Software Detailed Documentation:** [LvcGitHistoryOps_SDD.md](./LvcGitHistoryOps_SDD.md)  
> **Source File:** [LvcGitHistoryOps.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitHistoryOps.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcGitHistoryOps (Constructor)](#lvcgithistoryops-constructor)
- [listCommits](#listcommits)
- [formatCommitTime](#formatcommittime)
- [countCommitsAcrossLocalBranches](#countcommitsacrosslocalbranches)
- [localBranchRefsSnapshot](#localbranchrefssnapshot)
- [branchHistoryFloor](#branchhistoryfloor)
- [configuredBranchStart](#configuredbranchstart)
- [mergeBaseWithDefaultBranch](#mergebasewithdefaultbranch)
- [isAncestor](#isancestor)
- [commitDescription](#commitdescription)
- [countSubRegionsAtCommit](#countsubregionsatcommit)
- [countSemanticSubRegions](#countsemanticsubregions)
- [See Also](#see-also)


## Usage

`LvcGitHistoryOps` projects a repository's Git history into the `LvcCommitInfo` records that the history GUI renders, and supplies two lightweight repository statistics used by the project catalog. The history refresh path (`GuiLvcProjectManager.refreshHistory`, the version-delete flow) and `LvcProjectCatalog.summarize`/`summarySnapshot` call it with the repository's working-tree directory; it opens and closes its own JGit `Git` handle per call and caches nothing. All methods block on repository I/O and are invoked synchronously on the client thread, so the caller must not hold another repository mutation open at the same time. The history shown is not the raw `git log`: for a non-`main` branch it is truncated at the branch's start point, so each branch displays only the versions created on it.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitHistoryOps.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcGitHistoryOps.java
skinparam packageStyle rectangle

rectangle "LvcGitHistoryOps.java" <<FileLevel>> as file_LvcGitHistoryOps {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGitHistoryOps {
    component "LvcGitHistoryOps.java::<b>LvcGitHistoryOps()</b>" <<FunctionLevel>> as m_1
    component "LvcGitHistoryOps.java::<b>branchHistoryFloor()</b>" <<FunctionLevel>> as m_2
    component "LvcGitHistoryOps.java::<b>commitDescription()</b>" <<FunctionLevel>> as m_3
    component "LvcGitHistoryOps.java::<b>configuredBranchStart()</b>" <<FunctionLevel>> as m_4
    component "LvcGitHistoryOps.java::<b>countCommitsAcrossLocalBranches()</b>" <<FunctionLevel>> as m_5
    component "LvcGitHistoryOps.java::<b>countSemanticSubRegions()</b>" <<FunctionLevel>> as m_6
    component "LvcGitHistoryOps.java::<b>countSubRegionsAtCommit()</b>" <<FunctionLevel>> as m_7
    component "LvcGitHistoryOps.java::<b>formatCommitTime()</b>" <<FunctionLevel>> as m_8
    component "LvcGitHistoryOps.java::<b>isAncestor()</b>" <<FunctionLevel>> as m_9
    component "LvcGitHistoryOps.java::<b>listCommits()</b>" <<FunctionLevel>> as m_10
    component "LvcGitHistoryOps.java::<b>localBranchRefsSnapshot()</b>" <<FunctionLevel>> as m_11
    component "LvcGitHistoryOps.java::<b>mergeBaseWithDefaultBranch()</b>" <<FunctionLevel>> as m_12
  }
}

cloud "LvcCommitInfo()" as ext_8
cloud "branchStartCommit()" as ext_1
cloud "debug()" as ext_3
cloud "historyBranchRef()" as ext_6
cloud "next()" as ext_4
cloud "of()" as ext_7
cloud "put()" as ext_9
cloud "readCommitTextFile()" as ext_5
cloud "resolve()" as ext_2

m_2 <--> m_4
m_2 <--> m_12
m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 <--> m_9
m_5 --> ext_2
m_5 --> ext_4
m_5 --> ext_3
m_7 --> ext_5
m_7 <--> m_6
m_7 --> ext_3
m_10 --> ext_6
m_10 --> ext_2
m_10 --> ext_7
m_10 <--> m_2
m_10 --> ext_8
m_10 <--> m_3
m_10 <--> m_8
m_10 <--> m_7
m_10 --> ext_3
m_11 --> ext_2
m_11 --> ext_9
m_12 --> ext_2
m_12 --> ext_4
@enduml
```

PlantUML sources: [light theme](LvcGitHistoryOps_decomposition_light.puml) · [dark theme](LvcGitHistoryOps_decomposition_dark.puml)

---

## Fields

- `COMMIT_TIME_FORMAT` (`DateTimeFormatter`)  -  Shared formatter with pattern `"yyyy-MM-dd HH:mm:ss"` and `ZoneId.systemDefault()`; used by `formatCommitTime` for commit rows and recovery-dialog timestamps, so displayed times follow the JVM's local zone.

---

## LvcGitHistoryOps (Constructor)

### Signature
```java
private LvcGitHistoryOps()
```

### Description
Private no-op constructor that keeps this static utility class non-instantiable.

### Parameters
None.

### Returns
`LvcGitHistoryOps` instance.

---

## listCommits

### Signature
```java
public static List<LvcCommitInfo> listCommits(Path repositoryDirectory) throws IOException, GitAPIException
```

### Description
Walks the commits reachable from the LVC history branch tip (as returned by `LvcGitBranchMetadata.historyBranchRef`) and maps each one to an `LvcCommitInfo` carrying full and 8-character ids, subject, body description, author name, formatted author time, sub-region count and an empty `changes` field. The walk stops after the branch's floor commit: for a non-`main` branch that is the configured `lvcBranchStart` commit or, failing that, the merge base with `refs/heads/main`. It returns an immutable list, empty when the history branch has no commit; `subRegionCount` is `-1` when the commit's `lvc.json` is missing or unparseable.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |

### Returns
`List<LvcCommitInfo>`  -  immutable commit list, newest first, truncated at the branch floor.

---

## formatCommitTime

### Signature
```java
public static String formatCommitTime(Instant instant)
```

### Description
Formats the instant with the shared `yyyy-MM-dd HH:mm:ss` formatter in the JVM's default time zone. It supplies the `time` text of every `LvcCommitInfo` row built by `listCommits` and is also used by `GuiLvcRecoveryDialog` to render persisted operation timestamps, so all LVC timestamps share one format.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `instant` | `Instant` | Timestamp to render; must not be null. |

### Returns
`String`  -  formatted local timestamp such as `2026-11-13 21:40:07`.

---

## countCommitsAcrossLocalBranches

### Signature
```java
public static int countCommitsAcrossLocalBranches(Path repositoryDirectory) throws IOException, GitAPIException
```

### Description
Marks every local branch tip as a start of one `RevWalk`, then counts the commits the walk yields, so history shared by several branches is counted once. Branches whose tip cannot be resolved are skipped and do not contribute a start point. `LvcProjectCatalog.summarize` stores the count as `LvcProjectSummary.versionCount` for the project browser.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |

### Returns
`int`  -  number of distinct commits reachable from at least one local branch tip; `0` when no tip resolves.

---

## localBranchRefsSnapshot

### Signature
```java
public static Map<String, String> localBranchRefsSnapshot(Path repositoryDirectory) throws IOException, GitAPIException
```

### Description
Builds a map from each local branch's full ref name (`refs/heads/...`) to its full commit id, skipping branches whose tip does not resolve. `LvcProjectCatalog` stores the map in its project-summary cache key, so moving any branch invalidates the cached commit count. The returned map is immutable and, because it is produced with `Map.copyOf`, has unspecified iteration order.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |

### Returns
`Map<String, String>`  -  immutable ref-name to commit-id snapshot.

---

## branchHistoryFloor

### Signature
```java
@Nullable
private static ObjectId branchHistoryFloor(Repository repository, String historyBranch, ObjectId historyStart) throws IOException
```

### Description
Decides where the visible history of the current branch starts. It returns `null` for non-local refs and for `refs/heads/main` (show the whole history), otherwise it prefers `configuredBranchStart` and falls back to `mergeBaseWithDefaultBranch`. A `null` result tells `listCommits` not to truncate the walk.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open repository being read. |
| `historyBranch` | `String` | Full history-branch ref name resolved by `LvcGitBranchMetadata`. |
| `historyStart` | `ObjectId` | Commit id of that branch's tip, used for ancestor and merge-base checks. |

### Returns
`ObjectId`  -  floor commit id, or `null` when no truncation applies.

---

## configuredBranchStart

### Signature
```java
@Nullable
private static ObjectId configuredBranchStart(Repository repository, String branchName, ObjectId historyStart) throws IOException
```

### Description
Reads `lvcBranchStart.<branch>.commit` through `LvcGitBranchMetadata.branchStartCommit` and resolves it to a commit id. A missing or blank value returns `null`; a stored id that no longer resolves, or that is not an ancestor of the branch tip, is logged with `LvcDiagnostics.debug` and ignored so a stale config entry cannot hide real history.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open repository whose config is read. |
| `branchName` | `String` | Short branch name whose start entry is looked up. |
| `historyStart` | `ObjectId` | Current branch tip that the stored start must be an ancestor of. |

### Returns
`ObjectId`  -  validated configured start commit, or `null`.

---

## mergeBaseWithDefaultBranch

### Signature
```java
@Nullable
private static ObjectId mergeBaseWithDefaultBranch(Repository repository, ObjectId historyStart, String historyBranch) throws IOException
```

### Description
Resolves `refs/heads/main` and computes the merge base between the branch tip and the default branch using a `RevWalk` with `RevFilter.MERGE_BASE`. It returns `null` when `main` has no commit, when the history branch is already `main`, or when the walk finds no common ancestor.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open repository to walk. |
| `historyStart` | `ObjectId` | Commit id of the history branch tip. |
| `historyBranch` | `String` | Full history-branch ref name, compared against `refs/heads/main`. |

### Returns
`ObjectId`  -  merge-base commit id, or `null`.

---

## isAncestor

### Signature
```java
private static boolean isAncestor(Repository repository, ObjectId ancestor, ObjectId tip) throws IOException
```

### Description
Parses both ids in a `RevWalk` and delegates to `RevWalk.isMergedInto`, answering whether `ancestor` is reachable from `tip`. It is used only to vet a configured branch start before it is allowed to truncate history.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open repository to walk. |
| `ancestor` | `ObjectId` | Commit that must be reachable. |
| `tip` | `ObjectId` | Commit from which reachability is tested. |

### Returns
`boolean`  -  `true` when `ancestor` is reachable from `tip`.

---

## commitDescription

### Signature
```java
private static String commitDescription(String fullMessage, String shortMessage)
```

### Description
Derives the body text shown below a commit subject. A null or blank full message yields `""`; when the short message is present and the full message starts with it, the remainder is stripped and returned; otherwise the trimmed full message is returned.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fullMessage` | `String` | Complete commit message from `RevCommit.getFullMessage()`; may be null. |
| `shortMessage` | `String` | First-paragraph subject from `RevCommit.getShortMessage()`; may be null. |

### Returns
`String`  -  description remainder, or an empty string when there is none.

---

## countSubRegionsAtCommit

### Signature
```java
private static int countSubRegionsAtCommit(Repository repository, RevCommit commit)
```

### Description
Reads `lvc.json` from the commit's tree with `LvcGitTreeReader.readCommitTextFile` and delegates to `countSemanticSubRegions` when the file exists. It returns `-1` when the manifest is absent, and catches `IOException` and any runtime parse failure, logs the message with `LvcDiagnostics.debug`, and returns `-1` so a single malformed commit cannot break the history list.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open repository that owns the commit. |
| `commit` | `RevCommit` | Commit whose manifest is read; not null. |

### Returns
`int`  -  summed sub-region count, or `-1` when unavailable.

---

## countSemanticSubRegions

### Signature
```java
private static int countSemanticSubRegions(String manifestJson)
```

### Description
Parses the manifest JSON and requires a top-level `sites` array; a missing or non-array `sites` field returns `-1`. For each site object it adds the size of the site's `regions` array when present; sites that are not objects, or that have no `regions` array, contribute zero. Parse errors are not caught here and propagate to `countSubRegionsAtCommit`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifestJson` | `String` | Raw `lvc.json` text from a commit; must not be null. |

### Returns
`int`  -  total number of region entries across all sites, or `-1` when the `sites` array is absent.

---

## See Also

- **Software Detailed Design:** [LvcGitHistoryOps_SDD.md](./LvcGitHistoryOps_SDD.md)
