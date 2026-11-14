# LvcSemanticProjectOperations — Software Detailed Design

> **API Documentation:** [LvcSemanticProjectOperations.md](./LvcSemanticProjectOperations.md)  
> **Source File:** [LvcSemanticProjectOperations.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectOperations.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `createProject()`](#6-createproject)
- [7. `createEmptyProject()`](#7-createemptyproject)
- [8. `gitCommit()`](#8-gitcommit)
- [9. `scanSemanticChanges()`](#9-scansemanticchanges)
- [10. `preflightSemanticCheckout()`](#10-preflightsemanticcheckout)
- [11. `preflightSemanticClearArea()`](#11-preflightsemanticcleararea)
- [12. `clearSemanticArea()`](#12-clearsemanticarea)
- [13. `readWorkingTreeChunk()`](#13-readworkingtreechunk)
- [14. `exportCommitToLitematic()`](#14-exportcommittolitematic)
- [15. `buildSemanticCommitSchematic()`](#15-buildsemanticcommitschematic)
- [16. `updateSemanticAreas()`](#16-updatesemanticareas)
- [17. `preflightSemanticActiveSite()`](#17-preflightsemanticactivesite)
- [18. `syncPreflightMismatches()`](#18-syncpreflightmismatches)
- [19. `readSemanticCommitSnapshot()`](#19-readsemanticcommitsnapshot)
- [20. `readSemanticCommitChunkObjects()`](#20-readsemanticcommitchunkobjects)
- [21. `readActiveSemanticProject()`](#21-readactivesemanticproject)
- [22. `validateSemanticSiteReady()`](#22-validatesemanticsiteready)
- [23. `validateSemanticPlacementDimension()`](#23-validatesemanticplacementdimension)
- [24. `ActiveSemanticProject` (Nested Record)](#24-activesemanticproject-nested-record)
- [25. `SemanticCommitSnapshot` (Nested Record)](#25-semanticcommitsnapshot-nested-record)


## Usage

`LvcSemanticProjectOperations` sits between the GUI/editor commands and the storage, capture, and world-restore layers. Every method is static and the class holds no state; each call creates a repository or works against an existing one, resolving the active site and its Litematica placement when the operation needs them, and then either reads Git objects or runs a capture/restore action. World-dependent work is marshalled through `LvcWorldAccess.runOnSemanticCaptureWorld`, which executes the action on the integrated server thread when the capture world is a `ServerLevel` and the caller is off-thread, and inline otherwise, so repository and JGit work happens on whichever thread runs the action. The class has no task or epoch guard of its own; calls are synchronous and `createProject`/`createEmptyProject` additionally create directories, so they are GUI or test entry points rather than tick-critical paths.

---

## 1. Overview

`LvcSemanticProjectOperations` is the static façade over the semantic LVC workflow. It owns no data and delegates every meaningful step: name and path handling to `LvcProjectPaths`, selection-to-region conversion to `LvcProjectSelectionStorage`, manifest and object storage to `LvcSemanticRepository`/`LvcChunkStore`, capture to `LvcCaptureEngine`, placement resolution to `LvcTrackingOverlayService`, world-authority dispatch to `LvcWorldAccess`, and the actual block rewrites to `LvcSemanticRestoreEngine`. For operations on an existing repository, the shared invariant is that the *active site* is resolved the same way every time — hydrated working-tree manifest, `LvcSemanticRepository.defaultSiteId`, and a loaded tracking placement — and that non-semantic directories, wrong dimensions, missing placements, and empty region lists are rejected before any world mutation is planned.

This class also reads versioned LVC data from a commit tree rather than the working tree: `readSemanticCommitSnapshot` resolves a commit with `LvcGitTreeReader.resolveCommit`, reads the manifest and chunk blobs from that commit's tree, and builds a Litematica schematic at origin `(0, 0, 0)`. Commit-returning methods preserve the delegate's `null` result when `LvcSemanticRepository` decided there was nothing to commit; only `createProject` treats a missing commit as an error, because its init path throws instead of returning a null commit.

Nested types:

- `ActiveSemanticProject` — private record bundling the hydrated manifest, selected site id, site record, and resolved `LvcSitePlacement`; produced by `readActiveSemanticProject`.
- `SemanticCommitSnapshot` — private record bundling a commit id, its hydrated manifest, selected site id, site record, and the schematic built from the commit's chunk objects.

Both are pure immutable carriers with implicit accessors and no validation of their own.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticProjectOperations.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectOperations.java
skinparam packageStyle rectangle

rectangle "LvcSemanticProjectOperations.java" <<FileLevel>> as file_LvcSemanticProjectOperations {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticProjectOperations {
    component "LvcSemanticProjectOperations.java::<b>ActiveSemanticProject()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticProjectOperations.java::<b>LvcSemanticProjectOperations()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticProjectOperations.java::<b>SemanticCommitSnapshot()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticProjectOperations.java::<b>buildSemanticCommitSchematic()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticProjectOperations.java::<b>clearSemanticArea()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticProjectOperations.java::<b>createEmptyProject()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticProjectOperations.java::<b>createProject()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticProjectOperations.java::<b>exportCommitToLitematic()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticProjectOperations.java::<b>gitCommit()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticProjectOperations.java::<b>preflightSemanticActiveSite()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticProjectOperations.java::<b>preflightSemanticCheckout()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticProjectOperations.java::<b>preflightSemanticClearArea()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticProjectOperations.java::<b>readActiveSemanticProject()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticProjectOperations.java::<b>readSemanticCommitChunkObjects()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticProjectOperations.java::<b>readSemanticCommitSnapshot()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticProjectOperations.java::<b>readWorkingTreeChunk()</b>" <<FunctionLevel>> as m_16
    component "LvcSemanticProjectOperations.java::<b>scanSemanticChanges()</b>" <<FunctionLevel>> as m_17
    component "LvcSemanticProjectOperations.java::<b>syncPreflightMismatches()</b>" <<FunctionLevel>> as m_18
    component "LvcSemanticProjectOperations.java::<b>updateSemanticAreas()</b>" <<FunctionLevel>> as m_19
    component "LvcSemanticProjectOperations.java::<b>validateSemanticPlacementDimension()</b>" <<FunctionLevel>> as m_20
    component "LvcSemanticProjectOperations.java::<b>validateSemanticSiteReady()</b>" <<FunctionLevel>> as m_21
  }
}

cloud "LvcEmptyProjectResult()" as ext_21
cloud "LvcExportResult()" as ext_34
cloud "LvcMinecraftWorldReader()" as ext_39
cloud "LvcProjectCreationResult()" as ext_31
cloud "LvcSemanticCheckoutPreflight()" as ext_45
cloud "LvcSemanticRestoreEngine()" as ext_7
cloud "LvcSemanticWorldClearResult()" as ext_12
cloud "LvcSitePlacement()" as ext_54
cloud "LvcUpdateAreasResult()" as ext_67
cloud "LvcUserActionException()" as ext_6
cloud "Site()" as ext_18
cloud "buildSchematic()" as ext_55
cloud "capturesBlockEntities()" as ext_60
cloud "changedChunks()" as ext_64
cloud "clean()" as ext_42
cloud "clear()" as ext_10
cloud "commit()" as ext_29
cloud "commitActiveSite()" as ext_37
cloud "commitBaseName()" as ext_32
cloud "compare()" as ext_41
cloud "computeTrackedHashesFromFullObjects()" as ext_40
cloud "countValidSelectionRegions()" as ext_22
cloud "createMainSiteFromSelection()" as ext_25
cloud "createReader()" as ext_59
cloud "createRegionsFromSelection()" as ext_65
cloud "createSitePlacement()" as ext_26
cloud "debug()" as ext_27
cloud "decode()" as ext_56
cloud "defaultSiteId()" as ext_47
cloud "dimensionId()" as ext_24
cloud "exists()" as ext_17
cloud "fromList()" as ext_8
cloud "info()" as ext_63
cloud "initEmptyProject()" as ext_20
cloud "initProject()" as ext_28
cloud "isSemanticProject()" as ext_1
cloud "mismatchedBlockStatePositions()" as ext_61
cloud "normalizeDisplayName()" as ext_14
cloud "objectRepositoryPath()" as ext_49
cloud "of()" as ext_19
cloud "origin()" as ext_9
cloud "path()" as ext_35
cloud "placement()" as ext_4
cloud "processNextStep()" as ext_11
cloud "put()" as ext_51
cloud "readActiveSite()" as ext_36
cloud "readCommitFile()" as ext_50
cloud "readCommitManifest()" as ext_53
cloud "readManifest()" as ext_46
cloud "readObject()" as ext_57
cloud "repositoryDirectory()" as ext_16
cloud "requireSitePlacement()" as ext_48
cloud "resolve()" as ext_58
cloud "resolveCommit()" as ext_52
cloud "resolveSemanticCaptureWorld()" as ext_23
cloud "resolveSemanticRestoreWorld()" as ext_2
cloud "restoredBlocks()" as ext_13
cloud "runOnSemanticCaptureWorld()" as ext_5
cloud "sample()" as ext_44
cloud "scanSite()" as ext_38
cloud "schedule()" as ext_62
cloud "seedTrackingOverlayOrigin()" as ext_30
cloud "site()" as ext_3
cloud "updateActiveSiteAreas()" as ext_66
cloud "validateProjectName()" as ext_15
cloud "withSamples()" as ext_43
cloud "writeDeterministic()" as ext_33

m_4 <--> m_15
m_5 --> ext_1
m_5 --> ext_2
m_5 <--> m_13
m_5 --> m_21
m_5 --> ext_3
m_5 --> m_20
m_5 --> ext_4
m_5 --> ext_5
m_5 --> ext_6
m_5 --> ext_7
m_5 --> ext_8
m_5 --> ext_9
m_5 <--> m_16
m_5 --> ext_10
m_5 --> ext_11
m_5 --> ext_12
m_5 --> ext_13
m_6 --> ext_14
m_6 --> ext_15
m_6 --> ext_16
m_6 --> ext_17
m_6 --> ext_18
m_6 --> ext_19
m_6 --> ext_20
m_6 --> ext_21
m_7 --> ext_14
m_7 --> ext_22
m_7 --> ext_16
m_7 --> ext_17
m_7 --> ext_23
m_7 --> ext_24
m_7 --> ext_25
m_7 --> ext_26
m_7 --> ext_27
m_7 --> ext_9
m_7 --> ext_28
m_7 --> ext_29
m_7 --> ext_30
m_7 --> ext_31
m_8 <--> m_15
m_8 --> ext_32
m_8 --> ext_33
m_8 --> ext_34
m_8 --> ext_35
m_9 --> ext_23
m_9 --> ext_36
m_9 --> ext_37
m_9 --> ext_29
m_10 --> ext_1
m_10 --> ext_2
m_10 <--> m_13
m_10 --> m_21
m_10 --> ext_3
m_10 --> m_20
m_10 --> ext_4
m_10 --> ext_5
m_10 --> ext_38
m_10 --> ext_39
m_10 --> ext_40
m_10 --> ext_41
m_10 --> ext_42
m_10 --> ext_43
m_10 --> ext_44
m_10 --> m_18
m_10 --> ext_45
m_11 <--> m_10
m_12 <--> m_10
m_13 --> ext_1
m_13 --> ext_46
m_13 --> ext_47
m_13 --> ext_3
m_13 --> ext_48
m_13 --> m_1
m_14 --> ext_49
m_14 --> ext_50
m_14 --> ext_51
m_15 --> ext_52
m_15 --> ext_53
m_15 --> ext_47
m_15 --> ext_3
m_15 --> ext_54
m_15 --> ext_19
m_15 <--> m_14
m_15 --> ext_55
m_15 --> m_3
m_16 --> ext_56
m_16 --> ext_57
m_17 --> ext_1
m_17 --> ext_23
m_17 --> ext_46
m_17 --> ext_47
m_17 --> ext_3
m_17 --> ext_48
m_17 --> ext_24
m_17 --> ext_6
m_17 --> ext_5
m_17 --> ext_58
m_17 --> ext_38
m_17 --> ext_59
m_17 --> ext_40
m_17 --> ext_60
m_17 --> ext_41
m_18 --> ext_61
m_18 --> ext_3
m_18 --> ext_4
m_18 --> ext_62
m_18 --> ext_63
m_18 --> ext_64
m_19 --> ext_1
m_19 --> ext_23
m_19 --> ext_36
m_19 --> ext_65
m_19 --> ext_9
m_19 --> ext_3
m_19 --> ext_66
m_19 --> ext_67
m_19 --> ext_29
m_20 --> ext_24
m_20 --> ext_6
@enduml
```

PlantUML sources: [light theme](LvcSemanticProjectOperations_decomposition_light.puml) · [dark theme](LvcSemanticProjectOperations_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.git.LvcGitTreeReader;
import me.arnavpmr.lvc.project.LvcProjectSelectionStorage;
import me.arnavpmr.lvc.project.LvcProjectPaths;
import java.io.IOException;
import java.nio.file.FileAlreadyExistsException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import javax.annotation.Nullable;
import it.unimi.dsi.fastutil.longs.LongOpenHashSet;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import net.minecraft.core.BlockPos;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.capture.LvcCaptureEngine;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.LvcPlayerIdentity;
import me.arnavpmr.lvc.LvcUserActionException;
import me.arnavpmr.lvc.project.LvcProjectPositions;
import me.arnavpmr.lvc.task.LvcAuthoritativeClientSyncTask;
import me.arnavpmr.lvc.task.LvcSemanticRestoreEngine;
import me.arnavpmr.lvc.task.LvcSemanticScanMismatchSampler;
import me.arnavpmr.lvc.world.LvcWorldAccess;
import me.arnavpmr.lvc.world.LvcWorldBackend;
import me.arnavpmr.lvc.util.LvcLitematicExportFiles;
import fi.dy.masa.litematica.schematic.LitematicaSchematic;
import fi.dy.masa.litematica.selection.AreaSelection;
```

- Repository and storage (`LvcSemanticRepository`, `LvcChunkStore`, `LvcChunkCodec`) — manifest hydration, object reads, and chunk decoding.
- Project metadata (`LvcProjectPaths`, `LvcProjectSelectionStorage`) — repository directory naming and selection-to-region conversion.
- Semantic model (`LvcManifest`, `LvcSitePlacement`, `LvcChunk`, `LvcIntPosition`) — site, placement, and chunk data passed between layers.
- Capture and world access (`LvcCaptureEngine`, `LvcMinecraftWorldReader`, `LvcWorldAccess`, `LvcWorldBackend`) — site scanning and authoritative-world dispatch.
- Tasks and overlay (`LvcSemanticRestoreEngine`, `LvcSemanticScanMismatchSampler`, `LvcAuthoritativeClientSyncTask`, `LvcTrackingOverlayService`) — block restoration, mismatch sampling, client sync, and placement lookup.
- Git (`Git`, `Repository`, `RevCommit`, `RevWalk`, `LvcGitTreeReader`) — commit resolution and tree reads for export/schematic builds.
- Minecraft and Litematica (`Level`, `ServerLevel`, `AreaSelection`, `LitematicaSchematic`) — world types and selection/schematic inputs.
- Export and utility (`LvcLitematicExportFiles`) — deterministic `.litematic` naming and writing.
- Position sets (`LongOpenHashSet`) — mismatch positions collected for the client sync task.
- Java (`IOException`, `FileAlreadyExistsException`, `Files`, `Path`, `HashMap`, `List`, `Map`, `Objects`, `Nullable`) — I/O, collections, and nullness.

`BlockPos` and `LvcProjectPositions` are imported but not referenced by the current implementation; position conversion here goes through `LvcIntPosition.fromList`.

---

## 3. Class Declaration

```java
public final class LvcSemanticProjectOperations
{
```

`final` plus a private constructor makes this a non-extensible static utility with no instances and no mutable state. The two private nested records at the end of the file are implementation details used only to bundle values between private methods.

---

## 4. Instance Fields

```java
private static final int PREFLIGHT_MISMATCH_SAMPLE_LIMIT;
```

| Field | Type | Description |
|-------|------|-------------|
| `PREFLIGHT_MISMATCH_SAMPLE_LIMIT` | `int` | Maximum number of mismatch samples attached to a preflight scan result; constant value `8`, used only by `preflightSemanticActiveSite`. |

---

## 5. Constructor

```java
private LvcSemanticProjectOperations()
```

Empty private constructor that prevents instantiation of the utility class. It initializes nothing and has no side effects.

---

## 6. `createProject()`

```java
public static LvcProjectCreationResult createProject(Path gameRunDirectory, String repositoryName, LvcPlayerIdentity player,
                                              Level world, AreaSelection selection) throws Exception
```

Validates the required parameters with `Objects.requireNonNull` (`repositoryName` is deliberately unchecked because a blank name is normalized), normalizes the name against `LvcProjectPaths.normalizeDisplayName`, and counts valid selection boxes through `LvcProjectSelectionStorage.countValidSelectionRegions`. A zero count aborts with `IllegalArgumentException` before any filesystem work. It then resolves the repository directory under `gitmatica-projects/`, which re-validates the name and confines it to a direct child of that root, throws `FileAlreadyExistsException` when the directory exists, and creates it with `Files.createDirectories`. It resolves the semantic capture world, derives the dimension id, builds the `main` site and placement from the selection, and calls `LvcCapturePublishCommitFlow.initProject`, which runs the initial capture through the capture-world dispatch and commits with the fixed message `Created Project`; the returned commit is guaranteed non-null because `LvcSemanticRepository.initProject` throws instead. Finally it seeds the tracking-overlay origin from the placement and returns the directory plus `commit.getName()`. If the delegated init fails, the already-created directory is left in place — there is no rollback.

---

## 7. `createEmptyProject()`

```java
public static LvcEmptyProjectResult createEmptyProject(Path gameRunDirectory, String repositoryName,
                                                               String dimensionId) throws Exception
```

Requires `gameRunDirectory` and `dimensionId`, normalizes the project name, and re-validates it with `LvcProjectSelectionStorage.validateProjectName`; a blank dimension id is rejected with `IllegalArgumentException`. The directory resolution and existence check mirror `createProject` (validation, `FileAlreadyExistsException`, `Files.createDirectories`). It builds a `main` site with the five-argument `LvcManifest.Site` constructor — no regions and empty full/tracked hash maps — and calls `LvcSemanticRepository.initEmptyProject`, which writes `lvc.json` and the empty hash index and initializes Git on branch `main` without an initial commit. No tracking-overlay origin is seeded because no selection or placement exists yet, and the returned `LvcEmptyProjectResult` carries the repository directory and the normalized project name rather than a commit id.

---

## 8. `gitCommit()`

```java
@Nullable
public static RevCommit gitCommit(Path repositoryDirectory, String projectName, LvcPlayerIdentity player, Level world,
                           @Nullable AreaSelection currentSelectionFallback, boolean ignoreEntities, String message) throws Exception
```

Checks the required parameters, resolves the semantic capture world, and calls `LvcCapturePublishCommitFlow.readActiveSite`, which re-reads and hydrates the working-tree manifest, selects the default site, requires the loaded tracking placement, and validates the placement dimension against the capture world. It then delegates to `commitActiveSite`: that flow trims and rejects a blank message, throws `IOException` when the site has no regions, captures the site through the capture-world dispatch, and returns a `CommitResult` whose commit is `null` when `LvcSemanticRepository.saveVersionHasNoCommitChanges` reports no diff. `projectName`, `currentSelectionFallback`, and `ignoreEntities` are accepted but never read, so the fallback may be `null` and `ignoreEntities` has no effect; the `@Nullable` annotation on the method reflects the possible null return.

---

## 9. `scanSemanticChanges()`

```java
public static LvcSemanticScanResult scanSemanticChanges(Path repositoryDirectory, Level world) throws Exception
```

Rejects non-semantic directories before touching the world, resolves the capture world, and loads the hydrated manifest, default site, and required placement. It compares the placement dimension with `LvcMinecraftWorldReader.dimensionId(captureWorld)` and throws `LvcUserActionException(WRONG_DIMENSION)` on mismatch. Inside `LvcWorldAccess.runOnSemanticCaptureWorld` it resolves the `LvcWorldBackend`, scans the site with a reader created by that backend, recomputes the expected tracked hashes from the stored full objects using `backend.capturesBlockEntities()`, and returns `LvcSemanticScanResult.compare(siteId, expectedTrackedHashes, scan)`. The result contains counts only; mismatch samples are attached exclusively by the preflight path.

---

## 10. `preflightSemanticCheckout()`

```java
public static LvcSemanticCheckoutPreflight preflightSemanticCheckout(Path repositoryDirectory, Level world) throws Exception
```

Thin public wrapper that calls `preflightSemanticActiveSite` with the checkout-specific non-semantic error message. All validation, scanning, sampling, and client-sync behavior lives in the shared private method.

---

## 11. `preflightSemanticClearArea()`

```java
public static LvcSemanticCheckoutPreflight preflightSemanticClearArea(Path repositoryDirectory, Level world) throws Exception
```

Thin public wrapper over the same private preflight, differing only in the `IOException` message used for non-semantic directories. The output is not clear-specific: it reports the site's current dirty/clean state and region count and may queue a client sync, even though no blocks are cleared until `clearSemanticArea` runs.

---

## 12. `clearSemanticArea()`

```java
public static LvcSemanticWorldClearResult clearSemanticArea(Path repositoryDirectory, Level world) throws Exception
```

Requires a semantic project, resolves the restore world (which demands integrated-server authority), loads the active project, rejects an empty region list, and validates the placement dimension. Inside the server-authoritative action it re-checks that the world is a `ServerLevel`, copies the site's `fullHashes()` entries as chunk references, and constructs a `LvcSemanticRestoreEngine` with `LvcIntPosition.fromList(placement.origin())`, `readWorkingTreeChunk` as the chunk reader, no-op mutation and position callbacks, and `LvcSemanticRestoreEngine.Options.clear()`. The `while (!engine.processNextStep())` loop drains the engine without consulting `shouldYieldAfterStep()`, so the clear and the engine's own client-sync scheduling complete in one server-thread action; the engine also clears live entities in the tracked area. The returned record reports `site.regions().size()` and `engine.restoredBlocks()`, the number of positions where `LvcSemanticWorldApplier.clearBlock` returned `true`.

---

## 13. `readWorkingTreeChunk()`

```java
private static LvcChunk readWorkingTreeChunk(Path repositoryDirectory, String objectId) throws IOException
```

One-line adapter used as the restore engine's chunk reader: it reads the blob for `objectId` from the repository working tree with `LvcChunkStore.readObject` and decodes it with `LvcChunkCodec.decode`. Missing objects surface as `IOException` from the store, and malformed payloads surface from the codec.

---

## 14. `exportCommitToLitematic()`

```java
public static LvcExportResult exportCommitToLitematic(Path repositoryDirectory, String commitId, Path outputDirectory) throws IOException
```

Validates its arguments, reads the commit snapshot, and derives the base file name with `LvcLitematicExportFiles.commitBaseName`, which trims the manifest name and commit id and keeps at most the first eight commit characters. `LvcLitematicExportFiles.writeDeterministic` sanitizes the name, appends `.litematic` when missing, creates the output directory, and overwrites any existing target; a failed write is rethrown as `IOException`. The method returns the resulting path and file name without re-reading the file.

---

## 15. `buildSemanticCommitSchematic()`

```java
public static LitematicaSchematic buildSemanticCommitSchematic(Path repositoryDirectory, String commitId) throws IOException
```

Reads the same commit snapshot as the export path but returns only its schematic, so no export file is written. The snapshot builder resolves the default site, preloads the commit's chunk blobs, and calls `LvcSemanticSchematicBuilder.buildSchematic` at origin `(0, 0, 0)`; a site without regions fails with the builder's `IOException` for an empty region list.

---

## 16. `updateSemanticAreas()`

```java
public static LvcUpdateAreasResult updateSemanticAreas(Path repositoryDirectory, LvcPlayerIdentity player,
                                                               Level world, AreaSelection selection, String message) throws Exception
```

Rejects non-semantic directories, resolves the capture world, and loads the active site and placement through `readActiveSite`. It converts the new selection into regions with `LvcProjectSelectionStorage.createRegionsFromSelection`, passing the active placement origin and the existing regions so that a region whose name and relative bounds match keeps its id, then delegates recapture and commit to `LvcCapturePublishCommitFlow.updateActiveSiteAreas`. That flow trims and validates the message, captures with the updated regions, writes the manifest and hash indexes, prunes unreferenced objects, and commits only when Git reports changes, so the result's commit may be `null` even though the manifest was rewritten. The region count is read back from `result.manifest().site(activeSite.siteId()).regions().size()`.

---

## 17. `preflightSemanticActiveSite()`

```java
private static LvcSemanticCheckoutPreflight preflightSemanticActiveSite(Path repositoryDirectory, Level world,
                                                                                       String nonSemanticError) throws Exception
```

Validates the project (throwing `IOException(nonSemanticError)` for a non-semantic directory), resolves the restore world, loads the active project, checks for regions and a matching dimension, then runs the comparison inside `runOnSemanticCaptureWorld`. The scan uses a new `LvcMinecraftWorldReader` directly instead of resolving an `LvcWorldBackend`, because the restore world is already guaranteed to be authoritative, and the expected hashes use the block-entity-including overload of `LvcSemanticRepository.computeTrackedHashesFromFullObjects`. When the result is dirty and `unknownChunks()` is zero, it samples up to `PREFLIGHT_MISMATCH_SAMPLE_LIMIT` mismatches, replaces the result with `withSamples(...)`, and calls `syncPreflightMismatches`; unknown chunks suppress sampling because the comparison cannot localize their differences reliably. The returned `LvcSemanticCheckoutPreflight` always carries the site's region count.

---

## 18. `syncPreflightMismatches()`

```java
private static void syncPreflightMismatches(Path repositoryDirectory, ActiveSemanticProject project, Level authoritativeWorld,
                                            Map<String, String> expectedTrackedHashes,
                                            LvcCaptureEngine.Result scan,
                                            LvcSemanticScanResult result) throws IOException
```

Returns immediately unless the authoritative world is a `ServerLevel`, since the sync task is scheduled through the integrated server. It calls `LvcSemanticScanMismatchSampler.mismatchedBlockStatePositions`, which only inspects chunks that exist on both sides and whose tracked hashes differ, and returns when the resulting position set is empty. Otherwise it schedules `LvcAuthoritativeClientSyncTask.schedule(serverWorld, positions)` to push the authoritative block states to the client and logs an info line with the site id, position count, and the changed/added/removed chunk counts from `result`. Sampler failures propagate as `IOException` to the preflight caller.

---

## 19. `readSemanticCommitSnapshot()`

```java
private static SemanticCommitSnapshot readSemanticCommitSnapshot(Path repositoryDirectory, String commitId) throws IOException
```

Opens the repository and a `RevWalk` in a try-with-resources block, resolves the commit, and reads the manifest from the commit tree with `LvcSemanticRepository.readCommitManifest`, which hydrates the hash indexes from that same tree. It selects the default site and creates a synthetic placement of `(site.dimension(), [0, 0, 0])`, so the built schematic is expressed relative to the site origin. It preloads the site's chunk blobs with `readSemanticCommitChunkObjects` and builds the schematic through `LvcSemanticSchematicBuilder.buildSchematic`, whose object reader looks up the preloaded map and throws `IOException` for an object id that was not referenced by `site.fullHashes()`. The `SemanticCommitSnapshot` is returned before the try-with-resources closes the repository and walk.

---

## 20. `readSemanticCommitChunkObjects()`

```java
private static Map<String, byte[]> readSemanticCommitChunkObjects(Repository repository, RevCommit commit,
                                                                  LvcManifest.Site site) throws IOException
```

Iterates the values of `site.fullHashes()` (chunk object ids), converts each id to a repository-relative object path with `LvcChunkStore.objectRepositoryPath`, and reads it from the commit tree with `LvcGitTreeReader.readCommitFile`. A `null` read means the object is absent from the commit and is converted into an `IOException` naming the commit and the object path. The collected map is wrapped with `Map.copyOf`; duplicate object ids across chunk keys simply overwrite with identical bytes.

---

## 21. `readActiveSemanticProject()`

```java
private static ActiveSemanticProject readActiveSemanticProject(Path repositoryDirectory) throws IOException
```

Checks that the directory is a semantic project (duplicating the callers' checks and supplying the message `Project editor currently supports semantic LVC projects only`), reads and hydrates the working-tree manifest, selects the default site, and resolves that site's placement from the loaded Litematica tracking placement. It returns an `ActiveSemanticProject`; the placement lookup throws `LvcUserActionException(MISSING_PLACEMENT)` when no Gitmatica schematic placement is loaded. The method does not validate the placement dimension, leaving that to its callers.

---

## 22. `validateSemanticSiteReady()`

```java
private static void validateSemanticSiteReady(LvcManifest.Site site) throws IOException
```

Single guard used by clear-area and preflight: throws `IOException("LVC project has no tracked sub-regions")` when `site.regions()` is empty. It does not inspect hashes or chunks, so a site with regions but no tracked chunks passes this check.

---

## 23. `validateSemanticPlacementDimension()`

```java
private static void validateSemanticPlacementDimension(LvcSitePlacement placement, Level world) throws IOException
```

Computes the dimension id of `world` with `LvcMinecraftWorldReader.dimensionId` and compares it to `placement.dimension()`. A mismatch throws `LvcUserActionException` with `Reason.WRONG_DIMENSION` and a message naming both dimensions; a match returns normally.

---

## 24. `ActiveSemanticProject` (Nested Record)

```java
private record ActiveSemanticProject(LvcManifest manifest, String siteId,
                                     LvcManifest.Site site, LvcSitePlacement placement)
```

Immutable four-component carrier used to pass the loaded project between private methods without re-reading the manifest or re-resolving the placement. `manifest` is the hydrated working-tree manifest, `siteId` is the default site id, `site` is the site record, and `placement` is the resolved `LvcSitePlacement`. The record declares no constructor body or extra methods, and its validation is implicit in the producing code; it is private, so it is an implementation detail of this class.

---

## 25. `SemanticCommitSnapshot` (Nested Record)

```java
private record SemanticCommitSnapshot(String commitId, LvcManifest manifest,
                                      String siteId, LvcManifest.Site site,
                                      LitematicaSchematic schematic)
```

Immutable five-component carrier for the commit-read path. `commitId` is the resolved full commit name, `manifest` is the commit manifest hydrated from that commit's tree, `siteId` and `site` identify the default site, and `schematic` is the Litematica schematic built from the commit's chunk objects. Both `exportCommitToLitematic` and `buildSemanticCommitSchematic` consume it, which keeps the JGit try-with-resources scope inside `readSemanticCommitSnapshot`. The record performs no validation or defensive copying itself.
