# LvcProjectCatalog — Software Detailed Design

> **API Documentation:** [LvcProjectCatalog.md](./LvcProjectCatalog.md)  
> **Source File:** [LvcProjectCatalog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/project/LvcProjectCatalog.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `listProjects()`](#6-listprojects)
- [7. `deleteProject()`](#7-deleteproject)
- [8. `summarize()`](#8-summarize)
- [9. `isProjectRepository()`](#9-isprojectrepository)
- [10. `summarySnapshot()`](#10-summarysnapshot)
- [11. `deleteRecursively()`](#11-deleterecursively)
- [12. `visitFile()`](#12-visitfile)
- [13. `postVisitDirectory()`](#13-postvisitdirectory)
- [14. `closeTrackingOverlay()`](#14-closetrackingoverlay)
- [15. `deletePathWithRetries()`](#15-deletepathwithretries)
- [16. `makePathDeletable()`](#16-makepathdeletable)
- [17. `flushJGitFileCache()`](#17-flushjgitfilecache)
- [18. `sleepBeforeDeleteRetry()`](#18-sleepbeforedeleteretry)
- [19. `ProjectSummarySnapshot` (record)](#19-projectsummarysnapshot-record)
- [20. `CachedProjectSummary` (record)](#20-cachedprojectsummary-record)


## Usage

`LvcProjectCatalog` sits between the GUI or test code and the repository directories on disk: the repository-browser widget calls `isProjectRepository` and `summarize` while refreshing its list and selection, and `GuiLvcProjectBrowser` calls `deleteProject` from its delete action. All work happens synchronously on the calling thread - no task scheduler or executor is involved - so `summarize` performs blocking manifest and JGit reads during GUI event handling, and `deleteProject` blocks until the tree is gone. The only state is the static `PROJECT_SUMMARY_CACHE`, which lives for the process lifetime and is shared by every caller; the methods themselves are stateless. The integration tests call `listProjects`, `summarize` and `deleteProject` directly against temporary run directories.

---

## 1. Overview

The class owns two jobs. The first is discovery and summarization: a directory counts as an LVC project only if it contains both `.git` and a regular `lvc.json`, and the project's display data (manifest name, version count, tracking origin) is derived from the working tree and the local branch refs. Because summarizing decodes JSON and walks history, `summarize` caches the result behind a snapshot of everything that can change it - the manifest's modification time, the loaded tracking overlay origin, and the map of local branch names to tip object ids - so repeated GUI refreshes usually avoid the expensive part.

The second job is destructive maintenance. `deleteProject` validates that the target is strictly inside the projects root, detaches any tracking overlay that holds the repository open, resets JGit's window cache, and then walks the tree deleting files and directories with retries while clearing read-only attributes. This exists because Windows refuses to delete files that JGit pack windows or Litematica placements still reference, and because a project must never be able to delete anything outside the projects root.

Invariants kept by the class: only structurally valid, openable repositories are listed or accepted for deletion; deletion targets are lexically confined to paths strictly below `<gameRoot>/gitmatica-projects`; cache keys are absolute normalized paths; and `deleteProject` evicts a repository's cache entry before removing its files. The cache has no size bound and no expiry, which is acceptable because entries are proportional to the projects a user has opened in one session.

Nested types:

- `ProjectSummarySnapshot`  -  private record used as the cache key; holds the manifest mtime, the nullable overlay origin and the local branch ref map.
- `CachedProjectSummary`  -  private record used as the cache value; pairs a snapshot with the summary computed from it.
- anonymous `SimpleFileVisitor<Path>`  -  declared inside `deleteRecursively`; its `visitFile` and `postVisitDirectory` overrides implement the recursive delete.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectCatalog.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.project;
```

```java
import java.io.IOException;
import java.nio.file.AccessDeniedException;
import java.nio.file.DirectoryNotEmptyException;
import java.nio.file.FileVisitResult;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.SimpleFileVisitor;
import java.nio.file.attribute.BasicFileAttributes;
import java.nio.file.attribute.DosFileAttributeView;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.api.errors.GitAPIException;
import org.eclipse.jgit.storage.file.WindowCacheConfig;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.git.LvcGitHistoryOps;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
```

- `java.io.IOException`  -  declared by list, delete and summary paths, and rethrown by the visitor.
- `java.nio.file` (`AccessDeniedException`, `DirectoryNotEmptyException`, `FileVisitResult`, `Files`, `Path`, `SimpleFileVisitor`, `BasicFileAttributes`, `DosFileAttributeView`)  -  directory enumeration, recursive deletion, retry classification and read-only attribute clearing.
- `java.util` (`ArrayList`, `Comparator`, `List`, `Map`, `Objects`)  -  project collection, name sorting, nullable returns and null guards.
- `java.util.concurrent` (`ConcurrentHashMap`, `ConcurrentMap`)  -  the process-wide summary cache; the map type is concurrent, the compound summarize operation is not.
- `javax.annotation.Nullable`  -  the tracking origin in `summarize`/`summarySnapshot` and the snapshot record.
- `net.minecraft.core.BlockPos`  -  type of the tracking overlay origin.
- JGit (`Git`, `GitAPIException`, `WindowCacheConfig`)  -  repository opening/validation, history and ref queries, and the global pack-window cache reset.
- Gitmatica types (`LvcDiagnostics`, `LvcGitHistoryOps`, `LvcManifest`, `LvcTrackingOverlayService`, `LvcSemanticRepository`)  -  logging, branch/commit queries, manifest name, overlay origin/detach and repository recognition.

---

## 3. Class Declaration

```java
public final class LvcProjectCatalog
{
```

`final` with a private constructor and only static members: a utility facade over the projects directory. It implements no interfaces and has no extension point; its mutability is hidden in the static concurrent cache.

---

## 4. Instance Fields

```java
private static final int DELETE_RETRY_ATTEMPTS;
private static final long DELETE_RETRY_DELAY_MILLIS;
private static final ConcurrentMap<Path, CachedProjectSummary> PROJECT_SUMMARY_CACHE;
```

| Field | Type | Description |
|-------|------|-------------|
| `DELETE_RETRY_ATTEMPTS` | `int` | Fixed at `6`; upper bound on `Files.delete` attempts per path. |
| `DELETE_RETRY_DELAY_MILLIS` | `long` | Fixed at `25L`; pause between delete attempts. |
| `PROJECT_SUMMARY_CACHE` | `ConcurrentMap<Path, CachedProjectSummary>` | Static cache keyed by the absolute normalized repository path; written by `summarize`, removed per directory by `deleteProject`, never otherwise evicted. |

---

## 5. Constructor

```java
private LvcProjectCatalog()
```

Private no-op constructor that makes the catalog non-instantiable. It initializes nothing; the only state is the static cache, which is created with the class.

---

## 6. `listProjects()`

```java
public static List<LvcProject> listProjects(Path gameRunDirectory) throws IOException
```

Resolves the projects root with `LvcProjectPaths.reposDirectory(gameRunDirectory)` and returns `List.of()` when `Files.isDirectory` is false, so a first run with no projects is not an error. Otherwise it opens one `Files.list` stream in a try-with-resources, sorts the entries by `path.getFileName().toString()` (lexicographic, case-sensitive), materializes the list, and keeps only entries accepted by `isProjectRepository`, wrapping each as `new LvcProject(fileName, path)`. The returned `List.copyOf` is immutable and its order is the sorted directory listing; the paths are whatever `Files.list` produced and are not absolutized or normalized. Listing failures such as an unreadable directory propagate as `IOException`, while an entry rejected by the predicate is silently skipped.

---

## 7. `deleteProject()`

```java
public static void deleteProject(Path gameRunDirectory, Path repositoryDirectory) throws IOException
```

Null-checks both arguments, then computes the absolute normalized `reposRoot` and `target`. The safety check rejects `!target.startsWith(reposRoot)` and `target.equals(reposRoot)` with `IOException("LVC project must be under " + reposRoot)`, and a target that fails `isProjectRepository` is rejected with `IOException("Not a valid LVC project repository: " + target)`, so the method never recursively deletes an unrelated directory. It then removes the cache entry, detaches the tracking overlay, flushes the JGit window cache, deletes the tree recursively and logs success at info.

The containment test is lexical after `normalize()`, not canonical: it does not call `toRealPath` and does not resolve symlinks, so a symlinked entry inside the root passes the check. The subsequent walk does not follow links, so such a link is removed as an entry rather than its external target. Because the cache entry is removed before the file operations, a failed deletion still invalidates the summary, and because the whole sequence is unsynchronized, a concurrent `summarize` can observe a partially deleted repository and fail with `IOException`.

---

## 8. `summarize()`

```java
public static LvcProjectSummary summarize(LvcProject project) throws IOException, GitAPIException
```

The method uses only `project.directory()`, ignoring the record's `name` component, and starts by making it absolute and normalized. It resolves the current tracking overlay origin with `LvcTrackingOverlayService.trackingOverlayOrigin` (`null` when no placement is loaded) and builds a snapshot with the manifest mtime, that origin and `LvcGitHistoryOps.localBranchRefsSnapshot`. If the cache holds an entry for the same path with an equal snapshot, the cached summary is returned immediately - the manifest is not decoded and history is not walked, although the repository is still opened for the refs snapshot.

On a miss it reads the working-tree manifest through `LvcSemanticRepository.readManifest`, counts commits across local branches with `LvcGitHistoryOps.countCommitsAcrossLocalBranches`, constructs `new LvcProjectSummary(manifest.name(), count, origin)` and stores it before returning. A manifest rewrite, a new commit that moves any local branch tip, or a changed overlay origin all change the snapshot and force recomputation; an edit that preserved both the manifest mtime and every ref tip would be served stale. Exceptions from the stat, manifest decode or Git calls propagate unchanged.

---

## 9. `isProjectRepository()`

```java
public static boolean isProjectRepository(Path candidate)
```

Checks, in order, `Files.isDirectory(candidate.resolve(".git"))` and `LvcSemanticRepository.isSemanticProject(candidate)` (which tests `Files.isRegularFile(<candidate>/lvc.json)`), then opens the repository with `Git.open(candidate.toFile())` and calls `git.getRepository()` inside a try-with-resources block. A successful open returns `true`; any `Exception` - including JGit runtime failures from a corrupt repository - is caught, logged at debug with `e.getMessage()`, and reported as `false`.

The method is intentionally tolerant: it is called for every entry while browsing arbitrary directories, so a non-null invalid or unreadable candidate must not abort the listing; only a null argument fails, in `Objects.requireNonNull`. It validates structure and openability only - the manifest contents, refs and object database are not inspected - and it does not require `candidate` to be inside the projects root.

---

## 10. `summarySnapshot()`

```java
private static ProjectSummarySnapshot summarySnapshot(Path repositoryDirectory, @Nullable BlockPos origin) throws IOException, GitAPIException
```

Stats `<repositoryDirectory>/lvc.json` with `Files.getLastModifiedTime(...).toMillis()` and combines the result with the caller-supplied origin and `LvcGitHistoryOps.localBranchRefsSnapshot(repositoryDirectory)`, which returns an unmodifiable map of local branch name to tip object id. A missing or unreadable manifest throws `IOException` here, before any cache comparison, so `summarize` cannot return a cached summary for a repository whose manifest disappeared.

This method is called on every `summarize` invocation, including cache hits, because the snapshot itself is the cache lookup key; the cache therefore saves JSON decoding and commit walking but not the stat and repository-open work.

---

## 11. `deleteRecursively()`

```java
private static void deleteRecursively(Path directory) throws IOException
```

Invokes `Files.walkFileTree(directory, visitor)` with an anonymous `SimpleFileVisitor<Path>` configured as `visitFile` for files and `postVisitDirectory` for directories. Files are deleted during the visit and directories only after their children, producing a bottom-up removal that can handle non-empty trees; the default walk options are used, so symbolic links are not followed. An `IOException` from either hook aborts the walk and propagates to `deleteProject`.

---

## 12. `visitFile()`

```java
public FileVisitResult visitFile(Path file, BasicFileAttributes attrs) throws IOException
```

Anonymous visitor hook that deletes the visited file through `deletePathWithRetries` and returns `FileVisitResult.CONTINUE`. The `BasicFileAttributes` are unused and links are not followed (the walk was started without `FOLLOW_LINKS`), so a symbolic link is treated as a file and its link entry is deleted.

---

## 13. `postVisitDirectory()`

```java
public FileVisitResult postVisitDirectory(Path dir, IOException exc) throws IOException
```

Anonymous visitor hook: when `exc` is non-null, the directory could not be listed, so the exception is rethrown and the walk stops rather than deleting a directory whose contents were not removed. Otherwise the now-empty directory is deleted through `deletePathWithRetries` and the walk continues. This post-order hook is what makes a single walk sufficient regardless of nesting depth.

---

## 14. `closeTrackingOverlay()`

```java
private static void closeTrackingOverlay(Path target)
```

Calls `LvcTrackingOverlayService.closeTrackingOverlay(target)`, the variant that detaches the repository's registered tracking placement, removes its semantic cache overlay and forgets its origin cache without writing the refresh marker used by the normal removal path. Both `RuntimeException` and `LinkageError` are caught and logged as a warning rather than propagated, because overlay teardown is best-effort cleanup before deletion: if Litematica's placement manager is unavailable or the game is shutting down, the repository files must still be deletable.

---

## 15. `deletePathWithRetries()`

```java
private static void deletePathWithRetries(Path path) throws IOException
```

Runs at most `DELETE_RETRY_ATTEMPTS` (6) attempts. Each attempt first calls `makePathDeletable`, then `Files.delete(path)`; a success on a retry (attempt greater than 1) logs the attempt number at debug and returns. `AccessDeniedException` and `DirectoryNotEmptyException` are the only retryable failures: the exception is stored in `failure`, JGit's file cache is flushed, and if attempts remain the thread sleeps through `sleepBeforeDeleteRetry` before trying again. Any other `IOException` - for example the path vanishing - escapes immediately, and after the last attempt the stored failure is thrown. The fallback `IOException("Failed to delete " + path)` is defensive because the loop cannot complete without having caught a retryable failure.

---

## 16. `makePathDeletable()`

```java
private static void makePathDeletable(Path path)
```

Best-effort preparation that runs before every delete attempt. It asks for a `DosFileAttributeView` and, when the view exists, calls `setReadOnly(false)`; the whole block tolerates `IOException` and `UnsupportedOperationException` (a non-Windows file system has no DOS view) by logging at debug. It then calls `path.toFile().setWritable(true, false)`, which makes the path writable for all users (`ownerOnly` is `false`), logging at debug if the call returns false. Neither failure is fatal: the subsequent `Files.delete` produces the authoritative error, and clearing attributes again on the next attempt is harmless.

---

## 17. `flushJGitFileCache()`

```java
private static void flushJGitFileCache(Path path)
```

Calls `new WindowCacheConfig().install()`, which reconfigures JGit's process-wide `WindowCache` with default settings and drops cached pack windows that may hold repository files open. It is invoked once before the recursive walk and again after each retryable delete failure, addressing the Windows case where a stale handle makes `Files.delete` fail with `AccessDeniedException`. The effect is global to the JVM rather than scoped to `path`; the path is used only in debug logging, and any `RuntimeException` from JGit is caught so the cache reset can never block deletion.

---

## 18. `sleepBeforeDeleteRetry()`

```java
private static void sleepBeforeDeleteRetry(Path path) throws IOException
```

Sleeps for `DELETE_RETRY_DELAY_MILLIS` (25 ms) between delete attempts, giving the operating system and other components time to release handles. An `InterruptedException` restores the thread's interrupt flag and is converted into `IOException("Interrupted while retrying LVC project delete: " + path)`, so an abort during shutdown surfaces as a normal deletion failure instead of being swallowed.

---

## 19. `ProjectSummarySnapshot` (record)

```java
private record ProjectSummarySnapshot(long manifestModified, @Nullable BlockPos origin, Map<String, String> localBranchRefs)
```

Immutable cache key produced only by `summarySnapshot`. Its three components are the manifest's last-modified time in epoch milliseconds, the nullable tracking origin, and the unmodifiable local-branch ref map; the generated `equals` and `hashCode` make two snapshots equal exactly when all three match, which is the test `summarize` uses for a cache hit. The record has no compact constructor, so it performs no validation, copying or normalization - `localBranchRefs` is already a `Map.copyOf` result and `BlockPos` is immutable. A snapshot is never stored outside `CachedProjectSummary`.

---

## 20. `CachedProjectSummary` (record)

```java
private record CachedProjectSummary(ProjectSummarySnapshot snapshot, LvcProjectSummary summary)
```

Immutable cache value pairing the snapshot that triggered a computation with the summary that computation produced. It is created only in `summarize` and read only from `PROJECT_SUMMARY_CACHE`; the components' accessors are implicit and no validation is applied, because both producers guarantee non-null values. An entry stays until a later summarized snapshot replaces it or `deleteProject` removes it by key.
