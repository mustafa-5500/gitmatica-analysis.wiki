# LvcProjectCatalog

> **Software Detailed Documentation:** [LvcProjectCatalog_SDD.md](./LvcProjectCatalog_SDD.md)  
> **Source File:** [LvcProjectCatalog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/project/LvcProjectCatalog.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcProjectCatalog (Constructor)](#lvcprojectcatalog-constructor)
- [listProjects](#listprojects)
- [deleteProject](#deleteproject)
- [summarize](#summarize)
- [isProjectRepository](#isprojectrepository)
- [summarySnapshot](#summarysnapshot)
- [deleteRecursively](#deleterecursively)
- [visitFile](#visitfile)
- [postVisitDirectory](#postvisitdirectory)
- [closeTrackingOverlay](#closetrackingoverlay)
- [deletePathWithRetries](#deletepathwithretries)
- [makePathDeletable](#makepathdeletable)
- [flushJGitFileCache](#flushjgitfilecache)
- [sleepBeforeDeleteRetry](#sleepbeforedeleteretry)
- [ProjectSummarySnapshot (record)](#projectsummarysnapshot-record)
- [CachedProjectSummary (record)](#cachedprojectsummary-record)
- [See Also](#see-also)


## Usage

`LvcProjectCatalog` is the static catalog for the Git repositories Gitmatica creates under `<gameDirectory>/gitmatica-projects`. The project browser checks each directory with `isProjectRepository` and calls `summarize` when the selection changes, the browser's delete action calls `deleteProject`, and `listProjects` enumerates the whole catalog for callers such as the repository integration test. Every method is static and takes the Minecraft game directory explicitly, so callers must pass the run directory that contains the projects root. A path counts as a project only when it has both a `.git` directory and a regular `lvc.json` manifest and JGit can open it, and deletion is confined to paths strictly below the projects root.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectCatalog.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/project/LvcProjectCatalog.java
skinparam packageStyle rectangle

rectangle "LvcProjectCatalog.java" <<FileLevel>> as file_LvcProjectCatalog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectCatalog {
    component "LvcProjectCatalog.java::<b>CachedProjectSummary()</b>" <<FunctionLevel>> as m_1
    component "LvcProjectCatalog.java::<b>LvcProjectCatalog()</b>" <<FunctionLevel>> as m_2
    component "LvcProjectCatalog.java::<b>ProjectSummarySnapshot()</b>" <<FunctionLevel>> as m_3
    component "LvcProjectCatalog.java::<b>closeTrackingOverlay()</b>" <<FunctionLevel>> as m_4
    component "LvcProjectCatalog.java::<b>deletePathWithRetries()</b>" <<FunctionLevel>> as m_5
    component "LvcProjectCatalog.java::<b>deleteProject()</b>" <<FunctionLevel>> as m_6
    component "LvcProjectCatalog.java::<b>deleteRecursively()</b>" <<FunctionLevel>> as m_7
    component "LvcProjectCatalog.java::<b>flushJGitFileCache()</b>" <<FunctionLevel>> as m_8
    component "LvcProjectCatalog.java::<b>isProjectRepository()</b>" <<FunctionLevel>> as m_9
    component "LvcProjectCatalog.java::<b>listProjects()</b>" <<FunctionLevel>> as m_10
    component "LvcProjectCatalog.java::<b>makePathDeletable()</b>" <<FunctionLevel>> as m_11
    component "LvcProjectCatalog.java::<b>postVisitDirectory()</b>" <<FunctionLevel>> as m_12
    component "LvcProjectCatalog.java::<b>sleepBeforeDeleteRetry()</b>" <<FunctionLevel>> as m_13
    component "LvcProjectCatalog.java::<b>summarize()</b>" <<FunctionLevel>> as m_14
    component "LvcProjectCatalog.java::<b>summarySnapshot()</b>" <<FunctionLevel>> as m_15
    component "LvcProjectCatalog.java::<b>visitFile()</b>" <<FunctionLevel>> as m_16
  }
}

cloud "LvcProject()" as ext_11
cloud "LvcProjectSummary()" as ext_15
cloud "countCommitsAcrossLocalBranches()" as ext_16
cloud "debug()" as ext_3
cloud "delete()" as ext_2
cloud "info()" as ext_6
cloud "isSemanticProject()" as ext_9
cloud "localBranchRefsSnapshot()" as ext_18
cloud "normalize()" as ext_5
cloud "of()" as ext_10
cloud "put()" as ext_17
cloud "readManifest()" as ext_14
cloud "remove()" as ext_7
cloud "reposDirectory()" as ext_4
cloud "resolve()" as ext_8
cloud "summary()" as ext_13
cloud "trackingOverlayOrigin()" as ext_12
cloud "warn()" as ext_1

m_4 --> m_4
m_4 --> ext_1
m_5 --> m_11
m_5 --> ext_2
m_5 --> ext_3
m_5 --> m_8
m_5 --> m_13
m_6 --> ext_4
m_6 --> ext_5
m_6 <--> m_9
m_6 --> ext_6
m_6 --> ext_7
m_6 --> m_4
m_6 --> m_8
m_6 <--> m_7
m_7 <--> m_16
m_7 --> m_5
m_7 <--> m_12
m_8 --> ext_3
m_9 --> ext_8
m_9 --> ext_9
m_9 --> ext_3
m_10 --> ext_4
m_10 --> ext_10
m_10 <--> m_9
m_10 --> ext_11
m_11 --> ext_3
m_12 --> m_5
m_14 --> ext_5
m_14 --> ext_12
m_14 <--> m_15
m_14 --> ext_13
m_14 --> ext_14
m_14 --> ext_15
m_14 --> ext_16
m_14 --> ext_17
m_14 --> m_1
m_15 --> ext_8
m_15 --> m_3
m_15 --> ext_18
m_16 --> m_5
@enduml
```

PlantUML sources: [light theme](LvcProjectCatalog_decomposition_light.puml) · [dark theme](LvcProjectCatalog_decomposition_dark.puml)

---

## Fields

- `DELETE_RETRY_ATTEMPTS` (`int`)  -  Maximum number of `Files.delete` attempts per path during recursive deletion; literal value `6`.
- `DELETE_RETRY_DELAY_MILLIS` (`long`)  -  Pause in milliseconds between delete attempts; literal value `25L`.
- `PROJECT_SUMMARY_CACHE` (`ConcurrentMap<Path, CachedProjectSummary>`)  -  Process-wide cache of computed summaries keyed by the absolute normalized repository directory; filled by `summarize` and cleared per directory by `deleteProject`.

---

## LvcProjectCatalog (Constructor)

### Signature
```java
private LvcProjectCatalog()
```

### Description
Private no-op constructor that prevents instantiation; the catalog is used only through its static methods and its state lives in the static cache.

### Parameters
None.

### Returns
`LvcProjectCatalog` instance.

---

## listProjects

### Signature
```java
public static List<LvcProject> listProjects(Path gameRunDirectory) throws IOException
```

### Description
Resolves the projects root through `LvcProjectPaths.reposDirectory` and returns an empty immutable list when it is not a directory. Otherwise it lists one directory level, sorts entries by file name, keeps the paths accepted by `isProjectRepository`, and wraps each as `new LvcProject(fileName, candidate)`. Failures from `Files.list` propagate as `IOException`; a rejected candidate is simply omitted.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gameRunDirectory` | `Path` | Game run directory containing the projects root; non-null. |

### Returns
`List<LvcProject>`  -  immutable list of recognized projects in file-name order.

---

## deleteProject

### Signature
```java
public static void deleteProject(Path gameRunDirectory, Path repositoryDirectory) throws IOException
```

### Description
Deletes one project repository after checking that both arguments are non-null (a null fails with `NullPointerException`), that the absolute normalized target is strictly below the absolute projects root, and that `isProjectRepository` accepts it; either path check throws `IOException` and nothing is deleted. On success it removes the cached summary entry, detaches the repository's tracking overlay (failures are logged, not propagated), flushes JGit's file cache, and deletes the tree recursively with per-path retries. The operation is not transactional: a failure part-way leaves a partially deleted directory, and the summary cache entry has already been dropped.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gameRunDirectory` | `Path` | Game run directory whose projects root must contain the target; non-null. |
| `repositoryDirectory` | `Path` | Repository to delete; may be relative, is normalized before the containment check. |

### Returns
`void`

---

## summarize

### Signature
```java
public static LvcProjectSummary summarize(LvcProject project) throws IOException, GitAPIException
```

### Description
Builds or reuses the summary shown for a project, using only `project.directory()` - the project name component is ignored in favour of the manifest's name. It resolves the current tracking overlay origin, computes a `ProjectSummarySnapshot`, and returns the cached summary when the snapshot equals the cached one; otherwise it reads the manifest with `LvcSemanticRepository.readManifest`, counts commits with `LvcGitHistoryOps.countCommitsAcrossLocalBranches`, caches and returns the result. `IOException` and `GitAPIException` from the stat, manifest read or history walk propagate to the caller.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `project` | `LvcProject` | Project whose `directory()` points at the repository; non-null. |

### Returns
[`LvcProjectSummary`](./LvcProjectSummary.md)  -  manifest name, commit count across local branches, and the nullable tracking origin.

---

## isProjectRepository

### Signature
```java
public static boolean isProjectRepository(Path candidate)
```

### Description
Reports whether `candidate` is an LVC project repository by requiring a `.git` directory, a regular `lvc.json` file (`LvcSemanticRepository.isSemanticProject`) and a successful JGit `Git.open` plus `getRepository()` call. Any exception from those steps is caught, logged with `LvcDiagnostics.debug` and converted to `false`, so the predicate never throws for a non-null invalid path. It does not require the path to be inside the projects root.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `candidate` | `Path` | Directory to test; non-null but need not exist. |

### Returns
`boolean`  -  `true` only for a structurally valid, openable LVC repository.

---

## summarySnapshot

### Signature
```java
private static ProjectSummarySnapshot summarySnapshot(Path repositoryDirectory, @Nullable BlockPos origin) throws IOException, GitAPIException
```

### Description
Builds the cache key used by `summarize`: the last-modified time of `<repository>/lvc.json` in milliseconds, the provided nullable tracking origin, and `LvcGitHistoryOps.localBranchRefsSnapshot(repositoryDirectory)`. The manifest is stat'ed directly, so a missing manifest throws `IOException` (for example `NoSuchFileException`) instead of yielding a snapshot.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Absolute normalized repository directory. |
| `origin` | `@Nullable BlockPos` | Current tracking overlay origin, or `null` when no placement is attached. |

### Returns
`ProjectSummarySnapshot`  -  immutable snapshot for cache comparison.

---

## deleteRecursively

### Signature
```java
private static void deleteRecursively(Path directory) throws IOException
```

### Description
Walks the tree with `Files.walkFileTree` and an anonymous `SimpleFileVisitor` that deletes each file on visit and each directory after its children. The visitor rethrows the `IOException` passed to `postVisitDirectory` when a directory could not be listed, so deletion stops at the first unreadable directory; every individual delete goes through `deletePathWithRetries`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `directory` | `Path` | Root of the tree to delete; must be an existing directory. |

### Returns
`void`

---

## visitFile

### Signature
```java
public FileVisitResult visitFile(Path file, BasicFileAttributes attrs) throws IOException
```

### Description
Anonymous visitor hook: deletes `file` with `deletePathWithRetries` and returns `FileVisitResult.CONTINUE`. The attributes are ignored and links are not followed, so a symlink is deleted as a file entry rather than traversed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `file` | `Path` | File being visited. |
| `attrs` | `BasicFileAttributes` | Attributes supplied by the walk; unused. |

### Returns
`FileVisitResult`  -  always `CONTINUE`.

---

## postVisitDirectory

### Signature
```java
public FileVisitResult postVisitDirectory(Path dir, IOException exc) throws IOException
```

### Description
Anonymous visitor hook: when `exc` is non-null it is rethrown, otherwise `dir` is deleted with `deletePathWithRetries` and the walk continues. Post-order deletion is what removes non-empty directory trees bottom-up.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `dir` | `Path` | Directory whose children have been visited. |
| `exc` | `IOException` | Listing failure from the walk, or null when traversal succeeded. |

### Returns
`FileVisitResult`  -  always `CONTINUE`.

---

## closeTrackingOverlay

### Signature
```java
private static void closeTrackingOverlay(Path target)
```

### Description
Calls `LvcTrackingOverlayService.closeTrackingOverlay(target)`, which detaches the repository's registered tracking placement and forgets its origin cache without writing a refresh marker. `RuntimeException` and `LinkageError` are caught and logged as a warning so that deletion still proceeds when Litematica state or classes are unavailable.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `target` | `Path` | Absolute normalized repository directory whose overlay is detached. |

### Returns
`void`

---

## deletePathWithRetries

### Signature
```java
private static void deletePathWithRetries(Path path) throws IOException
```

### Description
Calls `makePathDeletable` and then `Files.delete` up to `DELETE_RETRY_ATTEMPTS` (6) times. `AccessDeniedException` and `DirectoryNotEmptyException` are treated as transient: the failure is recorded, JGit's window cache is flushed, and the method sleeps `DELETE_RETRY_DELAY_MILLIS` (25 ms) before retrying; any other `IOException` propagates immediately. After the final failed attempt the last recorded exception is thrown, and a retry that succeeds is logged at debug.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | File or directory to delete. |

### Returns
`void`

---

## makePathDeletable

### Signature
```java
private static void makePathDeletable(Path path)
```

### Description
Best-effort removal of read-only protection: clears the DOS read-only attribute when a `DosFileAttributeView` is available, then calls `File.setWritable(true, false)` to make the path writable for all users. Both steps swallow `IOException`/`UnsupportedOperationException` (and a failed `setWritable`) and log at debug, so failures surface later as a `Files.delete` error rather than here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Path about to be deleted. |

### Returns
`void`

---

## flushJGitFileCache

### Signature
```java
private static void flushJGitFileCache(Path path)
```

### Description
Installs a fresh default `WindowCacheConfig`, resetting JGit's process-wide pack-window cache and releasing cached file handles that can keep repository files open on Windows. Any `RuntimeException` from JGit is caught and logged at debug; the method has no return value and never aborts a deletion.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Path being deleted, used only for the debug message. |

### Returns
`void`

---

## sleepBeforeDeleteRetry

### Signature
```java
private static void sleepBeforeDeleteRetry(Path path) throws IOException
```

### Description
Sleeps for `DELETE_RETRY_DELAY_MILLIS` (25 ms) before the next delete attempt. If the thread is interrupted, it restores the interrupt flag and throws `IOException("Interrupted while retrying LVC project delete: " + path)`, aborting the deletion.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Path being deleted, used in the interruption message. |

### Returns
`void`

---

## ProjectSummarySnapshot (record)

### Signature
```java
private record ProjectSummarySnapshot(long manifestModified, @Nullable BlockPos origin, Map<String, String> localBranchRefs)
```

### Description
Private immutable cache key capturing everything `summarize` uses to decide whether a cached summary is still current. The generated `equals` compares all three components, with `Map.equals` comparing the branch-ref entries; `localBranchRefsSnapshot` returns an unmodifiable map, so the snapshot cannot be mutated after construction. There is no compact constructor, so no validation or copying happens beyond what the producing methods already did.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifestModified` | `long` | `lvc.json` last-modified time in epoch milliseconds. |
| `origin` | `@Nullable BlockPos` | Tracking overlay origin at snapshot time, or `null`. |
| `localBranchRefs` | `Map<String, String>` | Local branch ref name to tip object id, as returned by `LvcGitHistoryOps.localBranchRefsSnapshot`. |

### Returns
`ProjectSummarySnapshot` record instance.

---

## CachedProjectSummary (record)

### Signature
```java
private record CachedProjectSummary(ProjectSummarySnapshot snapshot, LvcProjectSummary summary)
```

### Description
Private cache entry pairing the snapshot that produced a summary with that summary. It is created only by `summarize` and stored in `PROJECT_SUMMARY_CACHE`; the component accessors are implicit and no validation is performed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `snapshot` | `ProjectSummarySnapshot` | State of the repository when the summary was computed. |
| `summary` | [`LvcProjectSummary`](./LvcProjectSummary.md) | Cached summary returned on matching snapshots. |

### Returns
`CachedProjectSummary` record instance.

---

## See Also

- **Software Detailed Design:** [LvcProjectCatalog_SDD.md](./LvcProjectCatalog_SDD.md)
