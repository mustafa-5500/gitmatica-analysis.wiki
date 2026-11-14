# LvcGitHistoryOps — Software Detailed Design

> **API Documentation:** [LvcGitHistoryOps.md](./LvcGitHistoryOps.md)  
> **Source File:** [LvcGitHistoryOps.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitHistoryOps.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `listCommits()`](#6-listcommits)
- [7. `formatCommitTime()`](#7-formatcommittime)
- [8. `countCommitsAcrossLocalBranches()`](#8-countcommitsacrosslocalbranches)
- [9. `localBranchRefsSnapshot()`](#9-localbranchrefssnapshot)
- [10. `branchHistoryFloor()`](#10-branchhistoryfloor)
- [11. `configuredBranchStart()`](#11-configuredbranchstart)
- [12. `mergeBaseWithDefaultBranch()`](#12-mergebasewithdefaultbranch)
- [13. `isAncestor()`](#13-isancestor)
- [14. `commitDescription()`](#14-commitdescription)
- [15. `countSubRegionsAtCommit()`](#15-countsubregionsatcommit)
- [16. `countSemanticSubRegions()`](#16-countsemanticsubregions)


## Usage

The history GUI and the project catalog call this class on the client thread: `GuiLvcProjectManager.refreshHistory` and the version-delete flow rebuild the commit list, while `LvcProjectCatalog.summarize` and `summarySnapshot` use the count and ref-snapshot helpers for the browser. Each call opens its own JGit `Git` handle (and sometimes a `RevWalk`) against the repository working tree and closes it in try-with-resources; no state survives the call. The operations are blocking repository work, so callers run them synchronously and should not interleave another repository mutation.

---

## 1. Overview

`LvcGitHistoryOps` turns a repository's commit graph into the flat view the history panel needs, and provides the two cheap statistics the project browser caches. Its central concept is the *history floor*: the history branch comes from `LvcGitBranchMetadata.historyBranchRef`, and for any branch other than `main` the commit walk stops after the branch's start commit - either the `lvcBranchStart.<branch>.commit` recorded when the branch was created or, when that is missing or stale, the merge base with `refs/heads/main`. That makes each branch display only the versions created on it instead of all shared history, while `main` always shows everything. The other responsibilities are projection details: short ids, subject/body splitting, author and timestamp text, and a sub-region count read directly from each commit's `lvc.json` with [`LvcGitTreeReader`](./LvcGitTreeReader.md), degrading to `-1` when a commit has no usable manifest. Results are always immutable copies, and the class holds no mutable static state apart from the shared `DateTimeFormatter`.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitHistoryOps.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import java.io.IOException;
import java.nio.file.Path;
import java.time.Instant;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.TreeMap;
import javax.annotation.Nullable;
import com.google.gson.JsonElement;
import com.google.gson.JsonObject;
import com.google.gson.JsonParser;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.api.errors.GitAPIException;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Ref;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import org.eclipse.jgit.revwalk.filter.RevFilter;
import me.arnavpmr.lvc.LvcDiagnostics;
```

- [`LvcSemanticRepository`](../storage/LvcSemanticRepository.md)  -  supplies `MANIFEST` (`"lvc.json"`), the per-commit file the sub-region count reads.
- `java.io.IOException`, `java.nio.file.Path`  -  repository location and the checked I/O failures surfaced to callers.
- `java.time.Instant`, `ZoneId`, `DateTimeFormatter`  -  one shared formatter and the system-zone conversion for commit timestamps.
- `java.util.ArrayList`, `List`, `Map`, `Objects`, `TreeMap`  -  commit accumulation, immutable results, argument guards, and the sorted ref snapshot.
- `javax.annotation.Nullable`  -  documents the `ObjectId` helpers that may return no floor, start or merge base.
- Gson (`JsonElement`, `JsonObject`, `JsonParser`)  -  parsing `lvc.json` for the region count.
- JGit API (`Git`, `GitAPIException`)  -  opening the repository and the log/branch-list commands.
- JGit model (`Constants`, `ObjectId`, `Ref`, `Repository`)  -  ref prefixes, ids, branch refs and config access.
- JGit revwalk (`RevCommit`, `RevWalk`, `RevFilter`)  -  commit traversal and the `MERGE_BASE` computation.
- `LvcDiagnostics`  -  debug logging for listing, counting and ignored stale branch starts.

---

## 3. Class Declaration

```java
public final class LvcGitHistoryOps
{
```

`final` with only a private constructor: a static utility with no instances, no extension point and no mutable state beyond the constant formatter.

---

## 4. Instance Fields

```java
private static final DateTimeFormatter COMMIT_TIME_FORMAT;
```

| Field | Type | Description |
|-------|------|-------------|
| `COMMIT_TIME_FORMAT` | `DateTimeFormatter` | Shared `"yyyy-MM-dd HH:mm:ss"` formatter bound to `ZoneId.systemDefault()` at class initialization. Immutable and thread-safe; changing the JVM default zone after class load does not change it. |

---

## 5. Constructor

```java
private LvcGitHistoryOps()
```

Empty private constructor that prevents instantiation of the utility class; it performs no work.

---

## 6. `listCommits()`

```java
public static List<LvcCommitInfo> listCommits(Path repositoryDirectory) throws IOException, GitAPIException
```

Inside one `Git.open(...)` block the method asks `LvcGitBranchMetadata.historyBranchRef` for the branch to display; that helper may persist a fallback selection into `lvc.historyBranch`, so listing history is not strictly read-only on a repository whose config is unset. It resolves the branch ref and returns `List.of()` when the branch has no commit yet. Next it computes the floor and iterates `git.log().add(historyStart).call()`, building one `LvcCommitInfo` per commit: full id, first 8 id characters, short message, `commitDescription(...)`, author name, `formatCommitTime(getWhenAsInstant())`, `countSubRegionsAtCommit(...)`, and an empty `changes` string because diff statistics are not computed here. After adding the commit equal to the floor it breaks, so no commits older than the branch start are listed, then it logs the branch, count and floor and returns `List.copyOf(commits)`. A commit with no readable `lvc.json` still appears in the list, with `-1` as its region count.

---

## 7. `formatCommitTime()`

```java
public static String formatCommitTime(Instant instant)
```

The method is a single delegated format call on the shared `COMMIT_TIME_FORMAT`, which applies the pattern `"yyyy-MM-dd HH:mm:ss"` in the system-default zone captured at class initialization. It performs no null check, so a null instant fails inside the formatter with `NullPointerException`. Both the commit list and the recovery dialog use it, which keeps every displayed LVC timestamp consistent.

---

## 8. `countCommitsAcrossLocalBranches()`

```java
public static int countCommitsAcrossLocalBranches(Path repositoryDirectory) throws IOException, GitAPIException
```

The method opens the repository and one `RevWalk` for the whole computation. For each entry from `git.branchList()` it resolves the branch's `^{commit}` tip and, when the tip exists, calls `revWalk.markStart(revWalk.parseCommit(tip))` and increments the local branch counter; branches with unresolvable tips are silently skipped. A single `while (revWalk.next() != null)` loop then drains the walk, counting each reachable commit exactly once because `RevWalk` de-duplicates. The branch and commit counts are logged and the commit count is returned for the project summary.

---

## 9. `localBranchRefsSnapshot()`

```java
public static Map<String, String> localBranchRefsSnapshot(Path repositoryDirectory) throws IOException, GitAPIException
```

The snapshot is built into a `TreeMap` keyed by full ref name: for each branch from `git.branchList()` the method resolves the peeled tip and stores `branch.getName() -> tip.name()`, skipping branches that do not resolve. It then returns `Map.copyOf(refs)`, which makes the result immutable but discards the `TreeMap` iteration order, so callers must not rely on key ordering. `LvcProjectCatalog` uses this map only for equality in its summary cache key, which is why ordering does not matter.

---

## 10. `branchHistoryFloor()`

```java
@Nullable
private static ObjectId branchHistoryFloor(Repository repository, String historyBranch, ObjectId historyStart) throws IOException
```

The method first rejects non-local refs and `refs/heads/main`, returning `null` so the default branch shows its full history. For other branches it extracts the short name and tries `configuredBranchStart`; if that yields a commit, that commit is the floor. Otherwise it falls back to `mergeBaseWithDefaultBranch(repository, historyStart, historyBranch)`, and a `null` merge base (for example a branch with no shared ancestor with `main`) means no truncation.

---

## 11. `configuredBranchStart()`

```java
@Nullable
private static ObjectId configuredBranchStart(Repository repository, String branchName, ObjectId historyStart) throws IOException
```

The method reads `LvcGitBranchMetadata.branchStartCommit(repository, branchName)` and returns `null` when the entry is missing or blank. It resolves the stored id with `^{commit}`; a `null` resolution is logged as an ignored missing start and returns `null`. It then calls `isAncestor(repository, startCommit, historyStart)` and, when the stored commit is not an ancestor of the current tip, logs the rejection and returns `null`; only a resolvable ancestor is accepted as the floor.

---

## 12. `mergeBaseWithDefaultBranch()`

```java
@Nullable
private static ObjectId mergeBaseWithDefaultBranch(Repository repository, ObjectId historyStart, String historyBranch) throws IOException
```

The method resolves `refs/heads/main^{commit}` and returns `null` when that branch has no commit or when the supplied history branch already is `refs/heads/main`. It opens a `RevWalk`, parses both commits, sets `RevFilter.MERGE_BASE`, marks both as starts and takes the first result. A `null` result means the histories share no ancestor, which the caller treats as "no floor".

---

## 13. `isAncestor()`

```java
private static boolean isAncestor(Repository repository, ObjectId ancestor, ObjectId tip) throws IOException
```

The helper opens a `RevWalk`, parses both ids, and returns `RevWalk.isMergedInto(ancestor, tip)`. It is used only by `configuredBranchStart` to avoid truncating a branch's history at a commit that is not actually on its history, and it closes the walk in try-with-resources.

---

## 14. `commitDescription()`

```java
private static String commitDescription(String fullMessage, String shortMessage)
```

A null or blank full message returns `""`. When the short message is present and the full message starts with it, the method returns the remainder after `shortMessage.length()` (bounded by `Math.min` as a defensive guard) with surrounding whitespace stripped. Otherwise it returns `fullMessage.trim()`, covering messages whose first paragraph is not a prefix of the full text.

---

## 15. `countSubRegionsAtCommit()`

```java
private static int countSubRegionsAtCommit(Repository repository, RevCommit commit)
```

The method calls `LvcGitTreeReader.readCommitTextFile(repository, commit, LvcSemanticRepository.MANIFEST)` to read `lvc.json` from the commit tree. A `null` result (file absent in that commit) returns `-1`; otherwise the text is passed to `countSemanticSubRegions`. Both `IOException` and any `RuntimeException` from reading or parsing are caught together, logged with `LvcDiagnostics.debug` and converted to `-1`, so one damaged commit never prevents the rest of the history from rendering.

---

## 16. `countSemanticSubRegions()`

```java
private static int countSemanticSubRegions(String manifestJson)
```

The manifest is parsed with `JsonParser.parseString(...).getAsJsonObject()`. The method requires a top-level `sites` array and returns `-1` when the field is absent or not an array. It then iterates the array: each entry that is a JSON object and owns a `regions` array contributes that array's size, while non-object entries and sites without `regions` contribute zero. The total is returned, and any parse or shape exception is left to propagate to `countSubRegionsAtCommit`, which owns the fallback behavior.
