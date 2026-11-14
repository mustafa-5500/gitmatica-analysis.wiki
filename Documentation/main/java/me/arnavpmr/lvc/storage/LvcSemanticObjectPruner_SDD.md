# LvcSemanticObjectPruner — Software Detailed Design

> **API Documentation:** [LvcSemanticObjectPruner.md](./LvcSemanticObjectPruner.md)  
> **Source File:** [LvcSemanticObjectPruner.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcSemanticObjectPruner.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `pruneChangedObjects()` (all sites)](#5-prunechangedobjects-all-sites)
- [6. `pruneChangedObjects()` (single site)](#6-prunechangedobjects-single-site)
- [7. `pruneChangedObjects()` (site set)](#7-prunechangedobjects-site-set)
- [8. `pruneCandidates()`](#8-prunecandidates)
- [9. `validateIntroducedObjectsExist()`](#9-validateintroducedobjectsexist)
- [10. `stillLiveCandidates()`](#10-stilllivecandidates)
- [11. `allSiteIds()`](#11-allsiteids)
- [12. `sitesById()`](#12-sitesbyid)
- [13. `deleteDirectoryIfEmpty()`](#13-deletedirectoryifempty)
- [14. `Result()`](#14-result)


## Usage

[`LvcSemanticRepository`](./LvcSemanticRepository.md) calls the single-site overload after writing a captured manifest and before creating the semantic commit, and the merge path calls the all-sites overload before writing its merge commit. The pruner runs synchronously on the task thread as part of that commit flow, after capture has written all new objects and before Git records the new tree. It holds no state between calls and takes no locks; its only consistency guarantee is that it validates newly referenced objects before it deletes anything, so callers must still serialize it with other writers to the repository.

---

## 1. Overview

The LVC object store is content-addressed: `objects/sha256/<prefix>/<hash>.lvcchunk` files are written by capture and are referenced from the manifest's per-site hash maps. Re-capturing a site produces new files and orphans the old ones, so without a collector the repository would grow on every save. `LvcSemanticObjectPruner` implements that collection narrowly and conservatively: a previous object is a deletion candidate only when an affected site's reference at the same chunk coordinate changed or the site disappeared, and a candidate survives if any site in the resulting manifest still references it.

The pass is ordered for safety. It computes candidates from the manifests (pure in-memory work), then verifies that every object newly introduced by an affected site already exists on disk, and only then deletes candidates. A missing new object therefore aborts the operation before any deletion, and a failure during deletion can leave the store with fewer objects but never with a manifest that points at a missing object. The pass is not transactional, does not scan for unreferenced files that were never in the previous manifest, and only removes one empty directory level (the two-character shard directory) after each deletion.

Nested types:

- `Result` — immutable record of candidate, live, deleted, missing, and byte counters for one pass.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticObjectPruner.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcSemanticObjectPruner.java
skinparam packageStyle rectangle

rectangle "LvcSemanticObjectPruner.java" <<FileLevel>> as file_LvcSemanticObjectPruner {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticObjectPruner {
    component "LvcSemanticObjectPruner.java::<b>LvcSemanticObjectPruner()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticObjectPruner.java::<b>Result()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticObjectPruner.java::<b>allSiteIds()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticObjectPruner.java::<b>deleteDirectoryIfEmpty()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticObjectPruner.java::<b>pruneCandidates()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticObjectPruner.java::<b>pruneChangedObjects()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticObjectPruner.java::<b>sitesById()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticObjectPruner.java::<b>stillLiveCandidates()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticObjectPruner.java::<b>validateIntroducedObjectsExist()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "contains()" as ext_6
cloud "debug()" as ext_8
cloud "delete()" as ext_3
cloud "getValue()" as ext_5
cloud "hasNext()" as ext_2
cloud "id()" as ext_1
cloud "objectPath()" as ext_7
cloud "of()" as ext_4
cloud "put()" as ext_9

m_3 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_5 <--> m_7
m_5 --> ext_4
m_5 --> ext_5
m_6 <--> m_5
m_6 --> m_9
m_6 <--> m_8
m_6 --> ext_6
m_6 --> ext_7
m_6 --> ext_3
m_6 --> m_4
m_6 --> m_2
m_6 --> ext_8
m_7 --> ext_9
m_7 --> ext_1
m_8 --> ext_4
m_8 --> ext_6
m_9 <--> m_7
m_9 --> ext_4
m_9 --> ext_5
m_9 --> ext_7
@enduml
```

PlantUML sources: [light theme](LvcSemanticObjectPruner_decomposition_light.puml) · [dark theme](LvcSemanticObjectPruner_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.storage;
```

```java
import java.io.IOException;
import java.nio.file.DirectoryStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.TreeSet;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.model.LvcManifest;
```

- `java.io.IOException` — propagates filesystem failures and reports a missing introduced object.
- `java.nio.file` (`DirectoryStream`, `Files`, `Path`) — existence checks, sizes, deletion, and empty-directory cleanup.
- `java.util` (`HashMap`, `HashSet`, `Map`, `Objects`, `Set`, `TreeSet`) — site indexing, set membership, deterministic candidate ordering, and null guards.
- `LvcDiagnostics` — emits the debug summary for each pass; the class writes through Log4j at INFO only when debug logging is enabled.
- `LvcManifest` — supplies the before/after site maps and their coordinate-to-object-id references.

---

## 3. Class Declaration

```java
public final class LvcSemanticObjectPruner
{
```

`final` with only static methods and a private constructor: a stateless utility that cannot be subclassed or instantiated.

---

## 4. Constructor

```java
private LvcSemanticObjectPruner()
```

Empty private constructor; it prevents instantiation of the static utility and carries no initialization logic.

---

## 5. `pruneChangedObjects()` (all sites)

```java
public static Result pruneChangedObjects(Path repositoryDirectory, LvcManifest previousManifest,
                                         LvcManifest resultingManifest) throws IOException
```

Calls `allSiteIds(previousManifest, resultingManifest)` and delegates to the `Set<String>` overload. The union includes sites that exist only in the old manifest, so a removed site's objects are considered, and sites that exist only in the new manifest, although those have no previous references to compare and therefore contribute no candidates. The result is identical in shape to any other pass; this overload is the right choice when the caller does not know which sites changed, such as a merge that can touch several sites.

---

## 6. `pruneChangedObjects()` (single site)

```java
public static Result pruneChangedObjects(Path repositoryDirectory, LvcManifest previousManifest,
                                         LvcManifest resultingManifest, String affectedSiteId) throws IOException
```

Wraps the id in `Set.of(affectedSiteId)` and delegates to the set overload. `Set.of` rejects a null id with `NullPointerException` before the main routine's own null checks, and a duplicated id is impossible because a single value is supplied. This is the form used by semantic save and area-update flows, where exactly one site was captured.

---

## 7. `pruneChangedObjects()` (site set)

```java
public static Result pruneChangedObjects(Path repositoryDirectory, LvcManifest previousManifest,
                                         LvcManifest resultingManifest, Set<String> affectedSiteIds) throws IOException
```

This is the operational core and runs these steps in order:

1. Null-check the repository directory, both manifests, and the affected-site set.
2. Compute `candidates` with `pruneCandidates`.
3. Call `validateIntroducedObjectsExist`; an `IOException` here aborts before any deletion.
4. Compute `stillLiveCandidates` from the resulting manifest.
5. Iterate candidates in `TreeSet` order. Skip live ids; for each remaining id, resolve `LvcChunkStore.objectPath`, count and skip non-regular files as missing, otherwise read the size, delete the file, call `deleteDirectoryIfEmpty` on its parent, and add the size to the byte total.
6. Build a `Result` from the counters and emit the `LvcDiagnostics.debug` summary with the repository path and all counters.

Because candidates are a set and each non-live candidate is either deleted or counted missing, `deleted + missing + skippedLive == candidates` holds for a pass that completes. A deletion failure partway through leaves earlier deletions in place; those objects were already unreferenced by the resulting manifest.

---

## 8. `pruneCandidates()`

```java
private static Set<String> pruneCandidates(LvcManifest previousManifest, LvcManifest resultingManifest,
                                           Set<String> affectedSiteIds)
```

Indexes both manifests with `sitesById`, then iterates the affected ids. A site that is absent from the previous manifest is skipped because it has no old references to free. For each previous entry, the method looks up the resulting object id at the same coordinate; when the site was removed, the resulting reference map is `Map.of()`, so every previous object becomes a candidate. If the ids differ, the previous id is added to a `TreeSet`, which de-duplicates objects shared by several coordinates or sites and gives the deletion loop a stable order. Tracked hashes are deliberately not consulted: only full hashes name stored objects.

---

## 9. `validateIntroducedObjectsExist()`

```java
private static void validateIntroducedObjectsExist(Path repositoryDirectory, LvcManifest previousManifest,
                                                   LvcManifest resultingManifest, Set<String> affectedSiteIds) throws IOException
```

For every affected site that exists in the resulting manifest, the method compares each resulting full-hash entry with the previous id at the same coordinate. A changed or newly added reference must have a regular file at `LvcChunkStore.objectPath(repositoryDirectory, resultingObjectId)`; the first absence throws `IOException("Missing LVC object needed by resulting manifest: " + resultingObjectId)`. Unchanged references and sites outside the affected set are not re-checked, so the method validates exactly the objects this operation was supposed to produce. Running before the deletion loop is what keeps the store consistent when capture silently failed to write an object.

---

## 10. `stillLiveCandidates()`

```java
private static Set<String> stillLiveCandidates(LvcManifest resultingManifest, Set<String> candidates)
```

Returns `Set.of()` immediately when there are no candidates. Otherwise it scans every site in the resulting manifest and every value in that site's `fullHashes`, adding a value only if it is also in the candidate set. The result is a `HashSet` used purely for membership tests. This check protects an object that one site dropped but another site or coordinate still references; without it the pruner would delete shared objects and break unrelated sites.

---

## 11. `allSiteIds()`

```java
private static Set<String> allSiteIds(LvcManifest previousManifest, LvcManifest resultingManifest)
```

Collects site ids from both manifests into a `TreeSet`, so the union is sorted and duplicate ids collapse. This is the affected-site set used by the no-site overload, and it is what makes site removal and site addition visible to the candidate computation.

---

## 12. `sitesById()`

```java
private static Map<String, LvcManifest.Site> sitesById(LvcManifest manifest)
```

Builds a `HashMap` from site id to site by iterating `manifest.sites()`. The map is mutable and local to the pass. A duplicate id would silently overwrite the earlier site, but `LvcManifest.validate` rejects duplicates before a manifest reaches this code, so the map is a faithful index.

---

## 13. `deleteDirectoryIfEmpty()`

```java
private static void deleteDirectoryIfEmpty(Path directory) throws IOException
```

Returns if the argument is null or not a directory. It opens a `DirectoryStream` and checks whether the iterator has a first entry; if not, the directory is removed with `Files.delete`. The pruner calls it with the parent of each deleted object file, which is the two-character hex shard directory under `objects/sha256`; it never attempts to remove `objects`, `objects/sha256`, or any directory that still contains another object. A concurrent writer adding a file between the emptiness check and the delete could make `Files.delete` fail, which is one reason repository writers must be serialized.

---

## 14. `Result()`

```java
public record Result(int candidates, int skippedLive, int deleted, int missing, long deletedBytes)
```

Public immutable summary of one pass. `candidates` is the size of the candidate set, `skippedLive` is the number of candidates protected by a reference in the resulting manifest, `deleted` and `missing` count the remaining candidates by outcome, and `deletedBytes` is the sum of sizes read immediately before each successful delete. The record has no compact constructor and therefore accepts any component values, including negative counters if a caller constructs one directly; the pruner only builds it from non-negative counters.
