# LvcSemanticRepository — Software Detailed Design

> **API Documentation:** [LvcSemanticRepository.md](./LvcSemanticRepository.md)  
> **Source File:** [LvcSemanticRepository.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcSemanticRepository.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `isSemanticProject()`](#6-issemanticproject)
- [7. `initProject()`](#7-initproject)
- [8. `initProjectFromCapture()`](#8-initprojectfromcapture)
- [9. `initEmptyProject()`](#9-initemptyproject)
- [10. `commitSite()`](#10-commitsite)
- [11. `commitSiteFromCapture()`](#11-commitsitefromcapture)
- [12. `updateSiteAreas()`](#12-updatesiteareas)
- [13. `updateSiteAreasFromCapture()`](#13-updatesiteareasfromcapture)
- [14. `readManifest()`](#14-readmanifest)
- [15. `readCommitManifest()`](#15-readcommitmanifest)
- [16. `hydrateHashIndexes()`](#16-hydratehashindexes)
- [17. `computeTrackedHashesFromFullObjects()`](#17-computetrackedhashesfromfullobjects)
- [18. `computeTrackedHashesFromFullObjects()` (includeBlockEntities)](#18-computetrackedhashesfromfullobjects-includeblockentities)
- [19. `countBlockEntityRecords()`](#19-countblockentityrecords)
- [20. `saveVersionHasNoCommitChanges()`](#20-saveversionhasnocommitchanges)
- [21. `writeVersionedProjectFiles()`](#21-writeversionedprojectfiles)
- [22. `commitSemanticFiles()`](#22-commitsemanticfiles)
- [23. `hashIndexesLastModified()`](#23-hashindexeslastmodified)
- [24. `writeHashIndexes()`](#24-writehashindexes)
- [25. `totalHashRefs()`](#25-totalhashrefs)
- [26. `defaultSiteId()`](#26-defaultsiteid)
- [27. `logSerializedContentIgnored()`](#27-logserializedcontentignored)
- [28. `contentSummary()`](#28-contentsummary)
- [29. `resolveVersionedPath()`](#29-resolveversionedpath)
- [30. `initGitRepository()`](#30-initgitrepository)
- [31. `CommitResult()`](#31-commitresult)
- [32. `EmptyProjectResult()`](#32-emptyprojectresult)
- [33. `HashIndexReader()`](#33-hashindexreader)


## Usage

The class is the boundary between the semantic task layer and the repository primitives. `LvcSemanticInitProjectTask` calls `initProjectFromCapture` after its capture/publish phases, `LvcSemanticCommitTask` calls `saveVersionHasNoCommitChanges` and then `commitSiteFromCapture` or `updateSiteAreasFromCapture`, and project operations, the project catalog, the tracking overlay, and checkout/merge/export tasks call the readers and `defaultSiteId`. Every call is synchronous and blocking on the caller's thread: capture-side calls run inside a Litematica task `step()` on the client tick, while reads also run from GUI and catalog code. There is no internal scheduler, cache, or lock, so callers must not overlap two mutations of the same repository.

---

## 1. Overview

`LvcSemanticRepository` owns the semantic LVC repository layout. A project working tree contains `lvc.json` (project name, format tag, and site metadata), one `indexes/<site>.lvcidx` hash index per site, and content-addressed chunk objects under `objects/sha256/<prefix>/<digest>.lvcchunk`. The manifest JSON deliberately omits both the content-format block and all hash maps: the index files are the authoritative mapping from chunk coordinate to full-content and tracked-content object ids, and every manifest read is followed by `hydrateHashIndexes` to merge them back in. This split keeps `lvc.json` small and lets the hash index use a compact binary format.

A save is a single pipeline: capture the site, rewrite the manifest and index files, prune full-content objects that the previous manifest referenced but the new one does not, then commit `lvc.json`, `indexes`, and `objects` together. Pruning validates that every newly introduced object already exists on disk before deleting anything, so a broken capture cannot silently rewrite history to point at missing data. The no-op path avoids that pipeline entirely: a scan is compared against tracked hashes recomputed from stored full objects, and if both the tracked content and the Git work tree are unchanged, the method returns the original manifest with a `null` commit.

Invariants protected here are: every manifest-provided index path stays inside the repository; every site's full and tracked hash maps share the same coordinate key set; tracked hashes are derived from the stored full objects rather than trusted from JSON; commit messages are non-blank; and repository mutations are serialized by the callers. Two init paths exist because the GUI creation task captures in resumable phases and publishes objects from a staging store before committing, while `initProject` captures directly into the object store for simpler callers.

Nested types:

- `CommitResult` - manifest written by an init/commit/update operation plus the new commit, with `null` marking a no-op save.
- `EmptyProjectResult` - manifest written by `initEmptyProject`, for a project that deliberately has no commit yet.
- `HashIndexReader` - functional callback that supplies one site's encoded index bytes to `hydrateHashIndexes` from the working tree, a commit tree, or memory.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticRepository.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcSemanticRepository.java
skinparam packageStyle rectangle

rectangle "LvcSemanticRepository.java" <<FileLevel>> as file_LvcSemanticRepository {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticRepository {
    component "LvcSemanticRepository.java::<b>CommitResult()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticRepository.java::<b>EmptyProjectResult()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticRepository.java::<b>LvcSemanticRepository()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticRepository.java::<b>commitSemanticFiles()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticRepository.java::<b>commitSite()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticRepository.java::<b>commitSiteFromCapture()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticRepository.java::<b>computeTrackedHashesFromFullObjects()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticRepository.java::<b>contentSummary()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticRepository.java::<b>countBlockEntityRecords()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticRepository.java::<b>defaultSiteId()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticRepository.java::<b>hashIndexesLastModified()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticRepository.java::<b>hydrateHashIndexes()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticRepository.java::<b>initEmptyProject()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticRepository.java::<b>initGitRepository()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticRepository.java::<b>initProject()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticRepository.java::<b>initProjectFromCapture()</b>" <<FunctionLevel>> as m_16
    component "LvcSemanticRepository.java::<b>isSemanticProject()</b>" <<FunctionLevel>> as m_17
    component "LvcSemanticRepository.java::<b>logSerializedContentIgnored()</b>" <<FunctionLevel>> as m_18
    component "LvcSemanticRepository.java::<b>readCommitManifest()</b>" <<FunctionLevel>> as m_19
    component "LvcSemanticRepository.java::<b>readManifest()</b>" <<FunctionLevel>> as m_20
    component "LvcSemanticRepository.java::<b>resolveVersionedPath()</b>" <<FunctionLevel>> as m_21
    component "LvcSemanticRepository.java::<b>saveVersionHasNoCommitChanges()</b>" <<FunctionLevel>> as m_22
    component "LvcSemanticRepository.java::<b>totalHashRefs()</b>" <<FunctionLevel>> as m_23
    component "LvcSemanticRepository.java::<b>updateSiteAreas()</b>" <<FunctionLevel>> as m_24
    component "LvcSemanticRepository.java::<b>updateSiteAreasFromCapture()</b>" <<FunctionLevel>> as m_25
    component "LvcSemanticRepository.java::<b>writeHashIndexes()</b>" <<FunctionLevel>> as m_26
    component "LvcSemanticRepository.java::<b>writeVersionedProjectFiles()</b>" <<FunctionLevel>> as m_27
  }
}

cloud "LvcManifest()" as ext_21
cloud "blockEntities()" as ext_17
cloud "captureSite()" as ext_5
cloud "commitFilePatterns()" as ext_1
cloud "create()" as ext_23
cloud "debug()" as ext_16
cloud "decode()" as ext_9
cloud "encode()" as ext_36
cloud "encodeTrackedBlockStateContent()" as ext_12
cloud "encodeTrackedContent()" as ext_11
cloud "getValue()" as ext_8
cloud "hasLegacySerializedContent()" as ext_26
cloud "hasUncommittedChanges()" as ext_31
cloud "id()" as ext_18
cloud "init()" as ext_25
cloud "normalize()" as ext_30
cloud "objectId()" as ext_13
cloud "of()" as ext_2
cloud "pruneChangedObjects()" as ext_7
cloud "put()" as ext_14
cloud "read()" as ext_19
cloud "readCommitFile()" as ext_28
cloud "readCommitTextFile()" as ext_27
cloud "readObject()" as ext_10
cloud "readString()" as ext_29
cloud "resolve()" as ext_24
cloud "scanSite()" as ext_4
cloud "site()" as ext_3
cloud "trackedHashesForComparison()" as ext_15
cloud "validate()" as ext_22
cloud "withHashRefs()" as ext_20
cloud "withRegions()" as ext_32
cloud "withSite()" as ext_33
cloud "withSiteHashRefs()" as ext_6
cloud "write()" as ext_34
cloud "writeString()" as ext_35

m_4 --> ext_1
m_4 --> ext_2
m_5 --> ext_3
m_5 --> ext_4
m_5 <--> m_22
m_5 --> m_1
m_5 --> ext_5
m_5 <--> m_6
m_6 --> ext_6
m_6 --> m_27
m_6 --> ext_7
m_6 <--> m_4
m_6 --> m_1
m_7 --> ext_8
m_7 --> ext_9
m_7 --> ext_10
m_7 --> ext_11
m_7 --> ext_12
m_7 --> ext_13
m_7 --> ext_14
m_7 --> ext_15
m_7 --> ext_16
m_9 --> ext_9
m_9 --> ext_10
m_9 --> ext_17
m_10 --> ext_18
m_11 <--> m_21
m_12 --> ext_19
m_12 --> ext_9
m_12 --> ext_16
m_12 --> ext_20
m_12 --> ext_21
m_12 --> ext_22
m_13 --> ext_23
m_13 --> ext_2
m_13 --> m_27
m_13 --> m_14
m_13 --> m_2
m_14 --> ext_24
m_14 --> ext_25
m_15 --> ext_23
m_15 --> ext_2
m_15 --> ext_5
m_15 --> ext_6
m_15 --> ext_18
m_15 --> m_27
m_15 <--> m_4
m_15 --> m_1
m_16 --> ext_23
m_16 --> ext_2
m_16 --> ext_6
m_16 --> ext_18
m_16 --> m_27
m_16 <--> m_4
m_16 --> m_1
m_17 --> ext_24
m_18 --> ext_26
m_18 --> ext_16
m_19 --> ext_27
m_19 --> m_18
m_19 --> ext_9
m_19 <--> m_12
m_19 --> ext_28
m_19 --> ext_16
m_19 <--> m_23
m_19 <--> m_8
m_20 --> ext_29
m_20 --> ext_24
m_20 --> m_18
m_20 --> ext_9
m_20 <--> m_12
m_20 <--> m_21
m_20 --> ext_16
m_20 <--> m_23
m_20 <--> m_8
m_21 --> ext_30
m_21 --> ext_24
m_22 <--> m_7
m_22 --> ext_31
m_22 --> ext_16
m_22 --> ext_18
m_24 --> ext_3
m_24 --> ext_32
m_24 --> ext_5
m_24 <--> m_25
m_25 --> ext_3
m_25 --> ext_32
m_25 --> ext_33
m_25 --> ext_20
m_25 --> m_27
m_25 --> ext_7
m_25 <--> m_4
m_25 --> m_1
m_26 <--> m_21
m_26 --> ext_34
m_26 --> ext_15
m_26 --> ext_16
m_26 --> ext_18
m_27 --> m_26
m_27 --> ext_35
m_27 --> ext_24
m_27 --> ext_36
m_27 --> ext_16
m_27 <--> m_23
m_27 <--> m_8
@enduml
```

PlantUML sources: [light theme](LvcSemanticRepository_decomposition_light.puml) · [dark theme](LvcSemanticRepository_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.storage;
```

```java
import me.arnavpmr.lvc.git.LvcGitTreeReader;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import javax.annotation.Nullable;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.api.errors.GitAPIException;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.capture.LvcCaptureEngine;
import me.arnavpmr.lvc.capture.LvcWorldReader;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.LvcPlayerIdentity;
```

- JGit (`Git`, `GitAPIException`, `Repository`, `RevCommit`) - initializing a new repository and handling commit objects passed through `CommitResult`.
- `java.io.IOException` and `java.nio.charset.StandardCharsets` - manifest text encoding and I/O failure propagation.
- `java.nio.file` (`Files`, `Path`) - reading, writing, creating, and timestamping manifest, index, and object files.
- `java.util` (`HashMap`, `List`, `Map`, `Objects`) - the initial commit's fixed site list, the tracked-hash memo table, and argument guards.
- `javax.annotation.Nullable` - marks the nullable commit result and the nullable `HashIndexReader` payload.
- `LvcGitTreeReader`, `LvcGitBranchOps` - reading `lvc.json`/index blobs from a commit tree, checking whether the work tree has uncommitted changes, and supplying the default branch name for repository initialization.
- `LvcDiagnostics` - debug logging of manifests, indexes, pruning, and no-op decisions.
- `LvcCaptureEngine`, `LvcWorldReader`, `LvcSitePlacement` - site scanning and full capture against the authoritative world.
- `LvcChunk`, `LvcManifest` - chunk decoding and the manifest/site/region model.
- `LvcPlayerIdentity` - the Git author/committer identity passed to `LvcRepository`.
- Same-package types (`LvcChunkStore`, `LvcHashIndexCodec`, `LvcManifestJsonCodec`, `LvcRepository`, `LvcSemanticObjectPruner`) are used without imports; they implement object storage, index encoding, JSON encoding, commit creation, and pruning.

---

## 3. Class Declaration

```java
public final class LvcSemanticRepository
{
```

`final`, with only static members and a private constructor: a non-instantiable namespace that centralizes the semantic repository's read/write rules. It holds no state, so extension points and instance lifecycle are deliberately absent.

---

## 4. Instance Fields

```java
public static final String MANIFEST;
private static final String INITIAL_COMMIT_MESSAGE;
```

| Field | Type | Description |
|-------|------|-------------|
| `MANIFEST` | `String` | Literal `"lvc.json"`; the repository-relative manifest path used for reads, writes, commits, and existence checks. Public because other storage classes and the merge flow need the same pathspec. |
| `INITIAL_COMMIT_MESSAGE` | `String` | Literal `"Created Project"`; the fixed message of a new project's first commit. Private because only the two init methods use it. |

---

## 5. Constructor

```java
private LvcSemanticRepository()
```

An empty private constructor that suppresses the implicit public constructor of a static utility class. It performs no initialization and is never called; all behavior is reached through the static methods.

---

## 6. `isSemanticProject()`

```java
public static boolean isSemanticProject(Path repositoryDirectory)
```

Null-checks `repositoryDirectory`, then returns `Files.isRegularFile(repositoryDirectory.resolve(MANIFEST))`. The method intentionally avoids opening JGit or parsing the manifest because the project catalog probes arbitrary candidate directories with it; any missing path, permission problem, or non-regular `lvc.json` reports `false` rather than throwing.

---

## 7. `initProject()`

```java
public static CommitResult initProject(Path repositoryDirectory, String projectName, LvcManifest.Site site,
                                       LvcSitePlacement placement, LvcWorldReader worldReader,
                                       LvcPlayerIdentity player) throws IOException, GitAPIException
```

The method requires the repository directory, site, placement, world reader, and player to be non-null, then builds the initial manifest with `LvcManifest.create(projectName, List.of(site))`. `projectName` is not null-checked directly; `LvcManifest.validate` rejects a null or blank name with `IllegalArgumentException`. It then runs `LvcCaptureEngine.captureSite`, which walks the site's work plan through `LvcCaptureSession` and writes each chunk object with `LvcChunkStore.writeObjectIfMissing`; because capture disallows unknown chunks, an unreadable tracked position throws `LvcUserActionException` (`Reason.TRACKED_CHUNK_UNREADABLE`). The captured full and tracked maps are merged into the site with `withSiteHashRefs`.

After capture it calls `writeVersionedProjectFiles` to write the site index and `lvc.json`, then `commitSemanticFiles(..., INITIAL_COMMIT_MESSAGE, true)`. `allowEmpty=true` guarantees an initial commit even when staging sees no textual diff; if the call still returns `null` the method throws `IOException("Semantic LVC init unexpectedly had no changes")`. The returned `CommitResult` pairs the captured manifest with that commit. Placement is not persisted in the manifest: it is used only by the capture planner, while the tracking overlay seeds the site origin separately.

---

## 8. `initProjectFromCapture()`

```java
public static CommitResult initProjectFromCapture(Path repositoryDirectory, String projectName, LvcManifest.Site site,
                                                  LvcSitePlacement placement, LvcCaptureEngine.Result capture,
                                                  LvcPlayerIdentity player) throws IOException, GitAPIException
```

This variant follows the same manifest-and-commit sequence as `initProject` but takes the completed capture from the caller, which is how the resumable GUI creation task works: the task captures into a staging store, publishes each object in a per-tick phase, and only then enters its commit phase. Consequently the method does not write chunk objects and does not call the pruner or validate that the capture's objects exist; the caller must have published them, otherwise the commit would reference missing objects.

It requires the repository directory, site, placement, capture, and player to be non-null. Nothing is read from `placement`; the parameter is null-checked only to keep the two init signatures interchangeable. It builds the same initial manifest, merges the capture's full and tracked hashes with `withSiteHashRefs`, writes the index and `lvc.json`, and commits with `"Created Project"` and `allowEmpty=true`, converting an unexpected `null` commit into the same `IOException` as `initProject`.

---

## 9. `initEmptyProject()`

```java
public static EmptyProjectResult initEmptyProject(Path repositoryDirectory, String projectName, LvcManifest.Site site)
        throws IOException, GitAPIException
```

Creates a project with metadata but no captured content. After null-checking the directory and site, it builds `LvcManifest.create(projectName, List.of(site))`, writes the project files, and initializes Git. Because the site usually has empty region and hash maps, `writeHashIndexes` writes a valid header-only index, and the manifest is valid even with no chunks.

The order matters: `writeVersionedProjectFiles` runs before `initGitRepository`, so the files exist untracked when the repository is created, and `initGitRepository` leaves the branch unborn on `LvcGitBranchOps.DEFAULT_BRANCH` (`"main"`) by design. No commit is created, and `EmptyProjectResult` carries only the manifest; the first save is expected to create the initial commit through the normal `commitSite` path. `Git.init` failures propagate as `GitAPIException`, while filesystem failures propagate as `IOException`.

---

## 10. `commitSite()`

```java
public static CommitResult commitSite(Path repositoryDirectory, LvcManifest manifest, String siteId,
                                      LvcSitePlacement placement, LvcWorldReader worldReader,
                                      LvcPlayerIdentity player, String message) throws IOException, GitAPIException
```

The save entry point. It null-checks all seven arguments and rejects a blank message with `IllegalArgumentException("LVC commit message must not be blank")`, then resolves the site with `manifest.site(siteId)`, which throws `IllegalArgumentException("Unknown LVC site id: ...")` for an unknown id. It scans the world with `LvcCaptureEngine.scanSite`, which uses a capture session with no object-id resolver, `allowUnknownChunks=true`, and `computeFullHashes=false`: known chunks produce tracked hashes, unreadable chunks are only recorded in `unknownChunks`, and nothing is written to disk.

If `scan.unknownChunks()` is empty and `saveVersionHasNoCommitChanges(repositoryDirectory, site, scan.trackedHashes())` returns `true`, the method returns a `CommitResult` holding the original manifest and `null`, skipping the full capture and the commit. Otherwise it runs a full `captureSite` (writes objects and fails on unreadable tracked blocks) and delegates to `commitSiteFromCapture` with the original manifest and message. The two-pass read is deliberate: a scan is cheaper than publishing and committing, and it gives a precise no-op signal, but it means a changed save reads the world twice.

---

## 11. `commitSiteFromCapture()`

```java
public static CommitResult commitSiteFromCapture(Path repositoryDirectory, LvcManifest manifest,
                                                 String siteId, LvcCaptureEngine.Result capture,
                                                 LvcPlayerIdentity player, String message) throws IOException, GitAPIException
```

Applies an already completed capture. It requires the directory, manifest, site id, capture, player, and message to be non-null and rejects a blank message before touching disk. It builds `capturedManifest` with `manifest.withSiteHashRefs(siteId, capture.fullHashes(), capture.trackedHashes())`; that call throws `IllegalArgumentException` for an unknown site and rebuilds the site with the new full/tracked maps.

The write sequence is `writeVersionedProjectFiles` (index files, then `lvc.json`), `LvcSemanticObjectPruner.pruneChangedObjects(repositoryDirectory, manifest, capturedManifest, siteId)`, and `commitSemanticFiles(..., message.trim(), false)`. The pruner computes objects referenced by the old site but not the new one, verifies that every newly introduced full object is a regular file under `objects/`, deletes replaced objects that no other site references, and removes emptied prefix directories; a missing introduced object aborts with `IOException("Missing LVC object needed by resulting manifest: ...")` after the manifest and index have already been rewritten. The commit is created with `allowEmpty=false`, so `commit()` can be `null` when Git sees no staged change; the captured manifest is returned either way because the files were rewritten.

---

## 12. `updateSiteAreas()`

```java
public static CommitResult updateSiteAreas(Path repositoryDirectory, LvcManifest manifest, String siteId,
                                           LvcSitePlacement placement, List<LvcManifest.Region> regions,
                                           LvcWorldReader worldReader, LvcPlayerIdentity player, String message)
        throws IOException, GitAPIException
```

Region-edit entry point. It null-checks all arguments, rejects a blank message, resolves the site, and creates `updatedSite = site.withRegions(regions)`. `withRegions` only copies the new list; the region contents are validated later when the updated site is placed back into a manifest. It then runs a full `captureSite` against the updated site so the object store receives all chunks in the new region set, and delegates to `updateSiteAreasFromCapture` with `updatedSite.regions()`, the capture, and the message.

Capturing before the manifest is written means an invalid region set can fail either during plan construction/capture (`IllegalArgumentException` or `IOException`) or during the final manifest validation, and no manifest is rewritten until the capture completes. A failed update therefore leaves the previous manifest and index intact; only chunk objects written before the failure may remain on disk.

---

## 13. `updateSiteAreasFromCapture()`

```java
public static CommitResult updateSiteAreasFromCapture(Path repositoryDirectory, LvcManifest manifest,
                                                      String siteId, List<LvcManifest.Region> regions,
                                                      LvcCaptureEngine.Result capture, LvcPlayerIdentity player,
                                                      String message) throws IOException, GitAPIException
```

Capture-supplied variant used by `LvcSemanticCommitTask` in `UPDATE_AREAS` mode. After argument and blank-message guards it rebuilds the site with `manifest.site(siteId).withRegions(regions)`, attaches the capture hashes with `withHashRefs`, and replaces the site in the manifest with `manifest.withSite(siteId, ...)`. `withSite` enforces that the replacement keeps the same id and re-runs `LvcManifest.validate`, so duplicate region ids, blank region names, or malformed bounds now fail with `IllegalArgumentException`.

It then follows the same write/prune/commit sequence as `commitSiteFromCapture`: write the index and manifest, prune objects replaced by the new site state, and commit the LVC pathspecs with the trimmed message and `allowEmpty=false`. The return value always contains the updated manifest; `commit()` is `null` when Git found nothing new to record.

---

## 14. `readManifest()`

```java
public static LvcManifest readManifest(Path repositoryDirectory) throws IOException
```

Reads `repositoryDirectory/lvc.json` with `Files.readString(..., StandardCharsets.UTF_8)`, calls `logSerializedContentIgnored`, and decodes it with `LvcManifestJsonCodec.decode`. That decoder intentionally returns sites with empty hash maps and always supplies the default content block, so the second stage, `hydrateHashIndexes`, reads each site's index bytes through `Files.readAllBytes(resolveVersionedPath(repositoryDirectory, indexPath))` and replaces the site with one carrying both hash maps.

The path resolver keeps manifest-provided index paths lexically inside the repository root, throwing `IOException("LVC versioned path escapes repository: ...")` otherwise. A missing manifest or index raises the corresponding `IOException`; malformed JSON raises a Gson parsing exception, an empty JSON body raises `IllegalArgumentException("LVC manifest JSON is empty")`, and an inconsistent manifest or index fails model validation. On success it logs site count, total full-hash count, and content summary, then returns the hydrated, validated manifest.

---

## 15. `readCommitManifest()`

```java
public static LvcManifest readCommitManifest(Repository repository, RevCommit commit) throws IOException
```

Commit-tree counterpart of `readManifest`, used by checkout, merge, export, discard, overlay, remote-apply, and project-operation code that must see the manifest as of a specific commit rather than the current working tree. It null-checks both arguments, reads the `lvc.json` blob with `LvcGitTreeReader.readCommitTextFile`, and throws `IOException("Commit does not contain lvc.json: " + commit.getName())` when the tree has no manifest.

It then logs legacy serialized content, decodes the JSON, and hydrates through a second `HashIndexReader` lambda that calls `LvcGitTreeReader.readCommitFile(repository, commit, indexPath)`. Index blobs are read from the commit's tree, never from disk, so a caller can inspect a historical or merged state without checking it out. A missing index blob produces the usual `IOException("Missing LVC hash index: ...")` from `hydrateHashIndexes`; JGit object-read failures propagate as `IOException`.

---

## 16. `hydrateHashIndexes()`

```java
public static LvcManifest hydrateHashIndexes(LvcManifest manifest, HashIndexReader indexReader) throws IOException
```

Null-checks the manifest and reader, allocates a site list sized to the manifest, and iterates the sites in order. For each site it asks the callback for `site.hashIndex()`; a `null` result means the index is absent and throws `IOException("Missing LVC hash index: " + site.hashIndex())`. Otherwise it decodes the payload with `LvcHashIndexCodec.decode`, logs the byte length and chunk count, and adds `site.withHashRefs(refs.fullHashes(), refs.trackedHashes())` to the new list.

It finishes by rebuilding `new LvcManifest(manifest.format(), manifest.name(), manifest.content(), sites).validate()`. The rebuild preserves the manifest header and content block while replacing only site hashes; `validate` re-checks that decoded coordinate keys parse, that every hash carries the `sha256:` prefix, and that full/tracked key sets match. Because the callback is a functional interface, the same method serves working-tree reads, commit-tree reads, and tests that supply in-memory index bytes.

---

## 17. `computeTrackedHashesFromFullObjects()`

```java
public static Map<String, String> computeTrackedHashesFromFullObjects(Path repositoryDirectory, LvcManifest.Site site) throws IOException
```

Convenience overload that delegates to the three-argument variant with `includeBlockEntities=true`. It exists so ordinary callers get the same tracked hash definition used by a normal capture, which includes block-entity container payloads.

---

## 18. `computeTrackedHashesFromFullObjects()` (includeBlockEntities)

```java
public static Map<String, String> computeTrackedHashesFromFullObjects(Path repositoryDirectory, LvcManifest.Site site,
                                                                      boolean includeBlockEntities) throws IOException
```

Recomputes the tracked hash of every chunk from the stored full-content objects. It null-checks the directory and site, iterates `site.fullHashes()`, and uses a `HashMap` keyed by full object id so that an object shared by several coordinates is decoded and re-encoded only once. For each unique id it reads the `.lvcchunk` file with `LvcChunkStore.readObject`, decodes it with `LvcChunkCodec.decode`, re-encodes the tracked view with either `LvcChunkCodec.encodeTrackedContent` (block states plus tracked block-entity inventory items) or `LvcChunkCodec.encodeTrackedBlockStateContent` (block states only), and hashes that canonical byte array with `LvcChunkStore.objectId`.

The resulting value is a comparison digest, not the id of any stored object file, and `includeBlockEntities=false` deliberately ignores container contents so a lossy backend's capture can be compared with a richer one. If `site.fullHashes()` is empty the method returns `site.trackedHashesForComparison()` instead, which is also empty for a freshly created site. Otherwise it logs chunk, unique-object, and flag counts and returns `Map.copyOf(trackedHashes)`; the returned map is immutable and its iteration order is unspecified. A missing or corrupt object file aborts the whole computation with `IOException`.

---

## 19. `countBlockEntityRecords()`

```java
public static int countBlockEntityRecords(Path repositoryDirectory, LvcManifest.Site site) throws IOException
```

Diagnostics helper used by `LvcSemanticCommitTask` to report how much block-entity data a previous capture stored. It null-checks the directory and site, then loops over every value of `site.fullHashes()` (not the distinct object ids), reads and decodes each object, and adds `chunk.blockEntities().size()`. A shared object referenced by several coordinates is therefore counted several times, and the value is only meaningful as a rough payload indicator. Missing or malformed objects propagate as `IOException`.

---

## 20. `saveVersionHasNoCommitChanges()`

```java
public static boolean saveVersionHasNoCommitChanges(Path repositoryDirectory, LvcManifest.Site site,
                                                    Map<String, String> capturedTrackedHashes)
        throws IOException, GitAPIException
```

Implements the save-version no-op decision. It requires all three arguments, computes `expectedTrackedHashes = computeTrackedHashesFromFullObjects(repositoryDirectory, site)` (always with block entities), and compares the map with `Objects.equals(capturedTrackedHashes)`. It then calls `LvcGitBranchOps.hasUncommittedChanges(repositoryDirectory)`, which opens the repository and treats added, changed, conflicting, missing, modified, and removed paths as dirty; untracked files alone do not count as changes.

It logs the comparison result, Git cleanliness, and both map sizes, and returns `trackedMatches && !hasGitChanges`. The tracked comparison catches world edits that the capture already encoded, while the Git check catches index or manifest edits made outside the capture. `commitSite` calls this only when the scan reported no unknown chunks, because unknown chunks could hide changes; a missing `.git` or a JGit status failure propagates as `IOException`/`GitAPIException`.

---

## 21. `writeVersionedProjectFiles()`

```java
public static void writeVersionedProjectFiles(Path repositoryDirectory, LvcManifest manifest) throws IOException
```

Creates the repository directory, calls `writeHashIndexes`, and writes `lvc.json` with `Files.writeString(..., LvcManifestJsonCodec.encode(manifest), StandardCharsets.UTF_8)`. The JSON codec emits only `format`, `name`, and the site list with each site's `hash_index` path; it deliberately omits the manifest's content block and both hash maps, which is why the debug log records `manifestContentSerialized=false readmeGenerated=false`.

The method is the shared persistence primitive for this class, `LvcSemanticProjectEditor`, and `LvcBranchMergeOps`, so it must stay limited to manifest and index files. It does not call `manifest.validate()`, does not initialize Git, does not prune objects, and does not use an atomic temp-file swap: each index and the manifest are truncated and rewritten in place, so an interrupted call can leave a partially written file, and callers must serialize concurrent writers.

---

## 22. `commitSemanticFiles()`

```java
@Nullable
private static RevCommit commitSemanticFiles(Path repositoryDirectory, LvcPlayerIdentity player, String message, boolean allowEmpty) throws IOException, GitAPIException
```

Thin wrapper around the package-private `LvcRepository.commitFilePatterns`, passing the fixed pathspec list `MANIFEST`, `LvcHashIndexCodec.INDEXES_DIRECTORY`, and `LvcChunkStore.OBJECTS_DIRECTORY`. `LvcRepository` stages added files and updates tracked ones for those pathspecs, refuses to commit while `HEAD` is detached from a branch and already points at a commit, builds a commit with the LVC headers and the player identity, and advances the branch with a compare-and-set ref update.

The `@Nullable` return value is forwarded unchanged: `allowEmpty=false` yields `null` instead of a commit when Git sees no change, while the init methods pass `true` to force the first commit. Note that `LvcRepository` commits the repository's whole index, not a tree filtered by these patterns, so unrelated staged content would also land in the commit.

---

## 23. `hashIndexesLastModified()`

```java
public static long hashIndexesLastModified(Path repositoryDirectory, LvcManifest manifest) throws IOException
```

Iterates the manifest's sites, resolves each `hashIndex` through `resolveVersionedPath`, calls `Files.getLastModifiedTime(...).toMillis()`, and keeps the maximum in a `long` initialized to `0L`. A manifest with no sites therefore returns `0L`. `LvcTrackingOverlayService` compares the value, together with the manifest timestamp, against its cache file time to decide whether the cached tracking schematic is still fresh. A missing index file throws `IOException`; the method does not fall back to the manifest time.

---

## 24. `writeHashIndexes()`

```java
private static void writeHashIndexes(Path repositoryDirectory, LvcManifest manifest) throws IOException
```

For every site, resolves the site's `hashIndex` path inside the repository and calls `LvcHashIndexCodec.write(indexPath, site.fullHashes(), site.trackedHashesForComparison())`. `trackedHashesForComparison` returns the site's tracked map, or the full map when the tracked map is empty, so legacy sites are written with both index halves populated. Each write creates parent directories as needed and logs the site id, chunk count, resulting file size, and `LvcHashIndexCodec.STORAGE_MODE`. Writes are direct and non-atomic; the method is always called from `writeVersionedProjectFiles` before the manifest is written.

---

## 25. `totalHashRefs()`

```java
private static int totalHashRefs(LvcManifest manifest)
```

Sum of `site.fullHashes().size()` over all sites, used only as a debug-log field by `readManifest`, `readCommitManifest`, and `writeVersionedProjectFiles`. It performs no null check and is never persisted or compared.

---

## 26. `defaultSiteId()`

```java
public static String defaultSiteId(LvcManifest manifest)
```

Requires a non-null manifest and throws `IllegalArgumentException("LVC manifest has no sites")` when the site list is empty, since `LvcManifest.validate` does not require at least one site. It prefers a site whose id is exactly `"main"` and otherwise returns the first site's id. GUI, task, overlay, checkout, and export code use this to pick the active site of a project without asking the user.

---

## 27. `logSerializedContentIgnored()`

```java
private static void logSerializedContentIgnored(String source, String manifestJson)
```

Calls `LvcManifestJsonCodec.hasLegacySerializedContent(manifestJson)`, which parses the JSON and checks for a top-level `content` member, and emits `LvcDiagnostics.debug` naming `source` when it is present. Both readers call it before decoding so that older manifests which still serialized content metadata produce an explanatory log instead of silently dropping it. Because it parses before the decoder runs, malformed JSON fails here first with a Gson `JsonSyntaxException`.

---

## 28. `contentSummary()`

```java
private static String contentSummary(LvcManifest.Content content)
```

Builds the comma-separated diagnostic string `chunkFormat + ", " + hashIndexFormat + ", " + hash + ", " + chunkSize` from the manifest's content block. It assumes a non-null argument, which the model guarantees through `LvcManifest.Content.defaultContent`; the value is used only in debug logs and has no persistence role.

---

## 29. `resolveVersionedPath()`

```java
private static Path resolveVersionedPath(Path repositoryDirectory, String relativePath) throws IOException
```

Normalizes `repositoryDirectory.toAbsolutePath()` as the repository root, resolves `relativePath` against it, and normalizes the result. If the result does not start with the root, the manifest tried to escape the repository (typically via `..` or an absolute path outside it), and the method throws `IOException("LVC versioned path escapes repository: " + relativePath)`.

The returned `Path` is absolute and lexically contained by the root, but the method does not check that the target exists and does not resolve symbolic links, so a symlink inside the repository could still point outside it. All file access to index paths goes through this guard (`readManifest`, `writeHashIndexes`, and `hashIndexesLastModified`).

---

## 30. `initGitRepository()`

```java
private static void initGitRepository(Path repositoryDirectory) throws GitAPIException
```

Returns immediately when `repositoryDirectory/.git` is an existing directory; otherwise calls `Git.init().setDirectory(repositoryDirectory.toFile()).setInitialBranch(LvcGitBranchOps.DEFAULT_BRANCH).call()` inside try-with-resources. The empty body is intentional, as the comment records: the manual browser flow creates a repository without an initial commit, leaving `HEAD` unborn so the first save produces the root commit. No files are staged here, and JGit failures propagate as `GitAPIException`.

---

## 31. `CommitResult()`

```java
public record CommitResult(LvcManifest manifest, @Nullable RevCommit commit)
```

Public result of the init, save, and area-update methods. `manifest` represents repository state after the call: the newly captured manifest for a save that committed, or the unchanged input manifest for a no-op save. `commit` is the new `RevCommit`, or `null` when no commit was created because Git had nothing to record. It declares no compact constructor, so neither component is validated or copied; accessors are the implicit record accessors. `initProject` and `initProjectFromCapture` never return a `null` commit because they convert that case into an `IOException`.

---

## 32. `EmptyProjectResult()`

```java
public record EmptyProjectResult(LvcManifest manifest)
```

Public result of `initEmptyProject`. It carries the manifest written for a project with no chunks and no commit; there is deliberately no commit component because creation leaves `HEAD` unborn. It declares no compact constructor and adds no behavior beyond the implicit `manifest()` accessor.

---

## 33. `HashIndexReader()`

```java
@FunctionalInterface
public interface HashIndexReader
```

Functional callback consumed by `hydrateHashIndexes`. Its single abstract method is `@Nullable byte[] read(String indexPath) throws IOException`: it returns the encoded index payload for a manifest-supplied path, `null` when the index is absent, and may throw `IOException` for I/O or format-adjacent failures. The interface exists so hydration does not care whether bytes come from the working tree (`readManifest`), a commit blob (`readCommitManifest`), or an in-memory fixture. Being `@FunctionalInterface`, it can be implemented with a lambda or method reference, and implementations run synchronously on the hydration caller's thread.
