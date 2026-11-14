# LvcSemanticOverlayTask — Software Detailed Design

> **API Documentation:** [LvcSemanticOverlayTask.md](./LvcSemanticOverlayTask.md)  
> **Source File:** [LvcSemanticOverlayTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticOverlayTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. Constructor (forceRebuild)](#6-constructor-forcerebuild)
- [7. Constructor (requestedRevision)](#7-constructor-requestedrevision)
- [8. Constructor (forceRebuild, requestedRevision)](#8-constructor-forcerebuild-requestedrevision)
- [9. `isForRepository()`](#9-isforrepository)
- [10. `init()`](#10-init)
- [11. `step()`](#11-step)
- [12. `shouldContinueWithinTick()`](#12-shouldcontinuewithintick)
- [13. `result()`](#13-result)
- [14. `stop()`](#14-stop)
- [15. `updateProgressHud()`](#15-updateprogresshud)
- [16. `requireBuildSession()`](#16-requirebuildsession)
- [17. `requireManifest()`](#17-requiremanifest)
- [18. `requirePlacementState()`](#18-requireplacementstate)
- [19. `requireCachedSchematic()`](#19-requirecachedschematic)
- [20. `requireCacheFile()`](#20-requirecachefile)
- [21. `requireSiteId()`](#21-requiresiteid)
- [22. `requireOverlayName()`](#22-requireoverlayname)
- [23. `shouldUseCommittedHeadSource()`](#23-shouldusecommittedheadsource)
- [24. `readCommittedManifest()`](#24-readcommittedmanifest)
- [25. `requireRevisionTarget()`](#25-requirerevisiontarget)
- [26. `overlaySourceDescription()`](#26-overlaysourcedescription)
- [27. `validateRevisionHead()`](#27-validaterevisionhead)
- [28. `readSourceObject()`](#28-readsourceobject)
- [29. `elapsedMillis()`](#29-elapsedmillis)
- [30. `requireRepository()`](#30-requirerepository)
- [31. `requireSourceCommit()`](#31-requiresourcecommit)


## Usage

`LvcSemanticOverlayTask` is the load side of the overlay feature. `GuiLvcProjectController` creates it after `LvcTaskRegistry.tryAcquireBackground` returns a handle, and `GuiLvcChangeViewer` creates it to toggle between the current-commit and parent-commit views; both call `LvcTaskScheduling.scheduleForWorld`, which puts the task on Litematica's client `TaskScheduler`. The scheduler calls `init()` once and then `execute(...)` once per client tick until the task finishes or fails, and everything the task does — JGit tree reads, chunk decoding, schematic file writing and placement creation — runs on the client tick thread. There is no worker thread: the only throttles are the 6 ms per-tick budget and the forced yields that spread the Litematica-touching phases over separate ticks. The task owns the `Git` and `RevWalk` handles it opens and closes them in `stop()`; the caller owns only the operation handle and the callbacks.

---

## 1. Overview

The task turns one project manifest into one Litematica overlay placement. It first decides where the data comes from — a commit tree for revision views or for a repository with uncommitted changes, the working-tree object store otherwise — then resolves the site, its placement, the commit-qualified display name and an optional loot-preview world. From there it either loads the existing `.git/lvc-cache` schematic or builds a new one chunk by chunk with `LvcSemanticSchematicBuilder`, writes and reloads the cache file through `LvcTrackingOverlayService` so Litematica owns real file-backed schematics, and finally hands the schematic to `addSemanticTrackingOverlay`/`addSemanticTrackingOverlayForRevision`, which also records the overlay descriptor that later loads use to decide whether the cache is current.

The private `Phase` enum is what keeps the work tick-bounded: `BUILD` advances exactly one chunk per call, and the steps that touch Litematica or the GUI set `yieldAfterStep` so the base loop stops after them even when budget remains. The invariants protected by the require-guards are that `manifest`, `siteId` and `placementState` are assigned together in `init()` before any phase reads them, that `buildSession` exists only on the build path (the air path and the cache path leave it null), that `cachedSchematic` is populated before `Phase.ADD_OVERLAY`, and that `revisionTarget` is non-null exactly when `requestedRevision` was supplied. `projectName` is the one field that carries no behavior: it is stored and null-checked, but every name is derived from `manifest.name()`.

Nested types: `Phase` — private enum of the pipeline states, with labels `"load cache"` (`LOAD_CACHE`), `"build overlay"` (`BUILD`), `"write cache"` (`WRITE_CACHE`), `"reload cache"` (`RELOAD_CACHE`), `"add overlay"` (`ADD_OVERLAY`) and `"done"` (`DONE`); the label is the text shown in the InfoHud, and `DONE` is terminal because `step()` returns `true` from it.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticOverlayTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticOverlayTask.java
skinparam packageStyle rectangle

rectangle "LvcSemanticOverlayTask.java" <<FileLevel>> as file_LvcSemanticOverlayTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticOverlayTask {
    component "LvcSemanticOverlayTask.java::<b>LvcSemanticOverlayTask()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticOverlayTask.java::<b>elapsedMillis()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticOverlayTask.java::<b>init()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticOverlayTask.java::<b>isForRepository()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticOverlayTask.java::<b>overlaySourceDescription()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticOverlayTask.java::<b>readCommittedManifest()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticOverlayTask.java::<b>readSourceObject()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticOverlayTask.java::<b>requireBuildSession()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticOverlayTask.java::<b>requireCacheFile()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticOverlayTask.java::<b>requireCachedSchematic()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticOverlayTask.java::<b>requireManifest()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticOverlayTask.java::<b>requireOverlayName()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticOverlayTask.java::<b>requirePlacementState()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticOverlayTask.java::<b>requireRepository()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticOverlayTask.java::<b>requireRevisionTarget()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticOverlayTask.java::<b>requireSiteId()</b>" <<FunctionLevel>> as m_16
    component "LvcSemanticOverlayTask.java::<b>requireSourceCommit()</b>" <<FunctionLevel>> as m_17
    component "LvcSemanticOverlayTask.java::<b>result()</b>" <<FunctionLevel>> as m_18
    component "LvcSemanticOverlayTask.java::<b>shouldContinueWithinTick()</b>" <<FunctionLevel>> as m_19
    component "LvcSemanticOverlayTask.java::<b>shouldUseCommittedHeadSource()</b>" <<FunctionLevel>> as m_20
    component "LvcSemanticOverlayTask.java::<b>step()</b>" <<FunctionLevel>> as m_21
    component "LvcSemanticOverlayTask.java::<b>stop()</b>" <<FunctionLevel>> as m_22
    component "LvcSemanticOverlayTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_23
    component "LvcSemanticOverlayTask.java::<b>validateRevisionHead()</b>" <<FunctionLevel>> as m_24
  }
}

cloud "addSemanticTrackingOverlay()" as ext_31
cloud "addSemanticTrackingOverlayForRevision()" as ext_30
cloud "beginSchematicBuild()" as ext_11
cloud "buildAirSchematic()" as ext_9
cloud "clear()" as ext_33
cloud "close()" as ext_32
cloud "debug()" as ext_12
cloud "defaultSiteId()" as ext_3
cloud "displayName()" as ext_6
cloud "fail()" as ext_15
cloud "getDisplayName()" as ext_34
cloud "handle()" as ext_13
cloud "hasUncommittedChanges()" as ext_22
cloud "isComplete()" as ext_27
cloud "isSemanticTrackingCacheCurrent()" as ext_10
cloud "normalize()" as ext_16
cloud "objectRepositoryPath()" as ext_21
cloud "processNextChunk()" as ext_28
cloud "processedChunks()" as ext_35
cloud "readCommitFile()" as ext_20
cloud "readCommitManifest()" as ext_18
cloud "readManifest()" as ext_2
cloud "readObject()" as ext_19
cloud "reloadLitematicaSchematic()" as ext_25
cloud "removeTrackingOverlay()" as ext_24
cloud "resolve()" as ext_1
cloud "resolveCommit()" as ext_17
cloud "resolveHead()" as ext_23
cloud "resolveLootPreviewWorld()" as ext_8
cloud "resolveSitePlacementForTrackingOverlay()" as ext_4
cloud "semanticTrackingCachePath()" as ext_26
cloud "site()" as ext_5
cloud "totalChunks()" as ext_14
cloud "trackingOverlayDisplayName()" as ext_7
cloud "writeSemanticTrackingCacheFile()" as ext_29

m_3 --> ext_1
m_3 <--> m_6
m_3 <--> m_20
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_9
m_3 --> ext_10
m_3 --> ext_11
m_3 --> ext_12
m_3 --> ext_13
m_3 <--> m_5
m_3 --> ext_14
m_3 --> m_23
m_3 --> ext_15
m_4 --> ext_16
m_6 --> ext_17
m_6 --> ext_18
m_7 --> ext_19
m_7 --> ext_20
m_7 <--> m_14
m_7 <--> m_17
m_7 --> ext_21
m_20 --> ext_22
m_20 --> ext_23
m_21 --> ext_24
m_21 --> ext_25
m_21 --> ext_26
m_21 --> ext_11
m_21 <--> m_11
m_21 <--> m_16
m_21 <--> m_13
m_21 <--> m_12
m_21 --> ext_12
m_21 --> ext_13
m_21 <--> m_2
m_21 <--> m_8
m_21 --> ext_27
m_21 --> ext_28
m_21 --> m_24
m_21 <--> m_18
m_21 <--> m_10
m_21 --> ext_29
m_21 <--> m_9
m_21 <--> m_15
m_21 --> ext_30
m_21 --> ext_31
m_22 --> m_22
m_22 --> ext_32
m_23 --> ext_33
m_23 --> ext_34
m_23 --> ext_35
m_23 --> ext_14
m_24 --> ext_23
@enduml
```

PlantUML sources: [light theme](LvcSemanticOverlayTask_decomposition_light.puml) · [dark theme](LvcSemanticOverlayTask_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlay;
import me.arnavpmr.lvc.git.LvcGitTreeReader;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import java.io.IOException;
import java.nio.file.Path;
import java.util.Objects;
import javax.annotation.Nullable;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import net.minecraft.client.multiplayer.ClientLevel;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.util.Util;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayRevision;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayRevisionResolver;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayRevisionTarget;
import me.arnavpmr.lvc.semantic.LvcSemanticSchematicBuilder;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.storage.LvcRepository;
import fi.dy.masa.litematica.schematic.LitematicaSchematic;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.interfaces.ICompletionListener;
import fi.dy.masa.malilib.util.StringUtils;
```

- Storage (`LvcSemanticRepository`, `LvcChunkStore`, `LvcRepository`)  -  reading the working-tree or commit manifest, mapping object ids to stored chunk files, resolving `HEAD`.
- Overlay (`LvcTrackingOverlayService`, `LvcTrackingOverlay`, `LvcTrackingOverlayRevision`, `LvcTrackingOverlayRevisionResolver`, `LvcTrackingOverlayRevisionTarget`)  -  placement/verifier creation, cache file location and writing, display names, and revision-to-commit resolution.
- Git (`LvcGitTreeReader`, `LvcGitBranchOps`)  -  commit and blob lookup inside a commit tree, and the dirty-worktree check that selects the committed source.
- Model (`LvcManifest`, `LvcSitePlacement`)  -  the manifest whose site is loaded and the dimension/origin pair used for placement.
- Semantic (`LvcSemanticSchematicBuilder`)  -  incremental chunk-to-schematic builder and the air schematic factory.
- JGit (`Git`, `Constants`, `ObjectId`, `Repository`, `RevCommit`, `RevWalk`)  -  the lazily opened repository handle, the `HEAD` constant, the head-id comparison in `validateRevisionHead`, and commit resolution.
- Minecraft (`ClientLevel`, `ServerLevel`, `Util`)  -  the client level used for previews and verifier start, the server level type of the loot-preview world, and the monotonic clock used for budgets and diagnostics.
- Litematica/MaLiLib (`LitematicaSchematic`, `GuiBase`, `ICompletionListener`, `StringUtils`)  -  the schematic being built and reloaded, HUD colour codes, the verifier completion listener and translations.
- Java (`IOException`, `Path`, `Objects`, `javax.annotation.Nullable`)  -  checked failures, the repository path, null guards and the explicitly nullable state.

---

## 3. Class Declaration

```java
public final class LvcSemanticOverlayTask extends LvcChunkedTaskBase<LvcTrackingOverlay>
{
```

`final`, extending `LvcChunkedTaskBase<LvcTrackingOverlay>`, which supplies the `execute(ProfilerFiller)` loop, the per-tick budget (`budgetNanos`, passed as `OVERLAY_BUILD_BUDGET_NANOS`), the `step()`/`result()` contract and the `shouldContinueWithinTick()` hook. The class is final because the phase machine and its require-guards encode one fixed pipeline; there is no intended extension point. It overrides `init()` from Litematica's `TaskBase`, which is the scheduler hook called before the first tick.

---

## 4. Instance Fields

```java
private static final long OVERLAY_BUILD_BUDGET_NANOS;
private final Path repositoryDirectory;
private final String projectName;
@Nullable private final ClientLevel clientLevel;
@Nullable private final ICompletionListener completionListener;
private final boolean startVerifier;
private final boolean forceRebuild;
@Nullable private final LvcTrackingOverlayRevision requestedRevision;
@Nullable private LvcTrackingOverlayRevisionTarget revisionTarget;
@Nullable private LvcManifest manifest;
@Nullable private LvcSitePlacement placementState;
@Nullable private String siteId;
@Nullable private String overlayName;
@Nullable private ServerLevel lootPreviewWorld;
@Nullable private LvcSemanticSchematicBuilder.BuildSession buildSession;
@Nullable private LvcTrackingOverlay overlay;
@Nullable private LitematicaSchematic cachedSchematic;
@Nullable private Path cacheFile;
@Nullable private Git git;
@Nullable private RevWalk revWalk;
@Nullable private RevCommit sourceCommit;
private boolean committedHeadSource;
private boolean yieldAfterStep;
private Phase phase;
```

| Field | Type | Description |
|-------|------|-------------|
| `OVERLAY_BUILD_BUDGET_NANOS` | `long` | `6_000_000L` ns per tick, passed to the base constructor; well below the base 25 ms default, keeping each tick's overlay work short for a task whose steps mutate Litematica placement/verifier state. |
| `repositoryDirectory` | `Path` | Repository root; immutable, used unchanged by every collaborator call. |
| `projectName` | `String` | Stored and null-checked, then never read; naming uses `manifest.name()`. |
| `clientLevel` | `@Nullable ClientLevel` | Level for loot previews and verifier start; null is legal. |
| `completionListener` | `@Nullable ICompletionListener` | Passed to the verifier; null means no completion notification. |
| `startVerifier` | `boolean` | Enables `verifier.startVerification(...)` after the placement is added. |
| `forceRebuild` | `boolean` | Skips the `isSemanticTrackingCacheCurrent` shortcut. |
| `requestedRevision` | `@Nullable LvcTrackingOverlayRevision` | Revision view requested by the caller; null for a normal load. |
| `revisionTarget` | `@Nullable LvcTrackingOverlayRevisionTarget` | Head/source commit pair; written once by `init()`, read by `displayName`, the descriptor id and `validateRevisionHead`. |
| `manifest` | `@Nullable LvcManifest` | Working-tree or commit manifest; written once by `init()`. |
| `placementState` | `@Nullable LvcSitePlacement` | Resolved site placement; written once by `init()`. |
| `siteId` | `@Nullable String` | Default site id from the manifest; written once by `init()`. |
| `overlayName` | `@Nullable String` | Placement and metadata name; written once by `init()`. |
| `lootPreviewWorld` | `@Nullable ServerLevel` | Server level for container loot materialisation; null when unavailable. |
| `buildSession` | `@Nullable LvcSemanticSchematicBuilder.BuildSession` | Chunk-by-chunk builder; null for cache loads and the air schematic. |
| `overlay` | `@Nullable LvcTrackingOverlay` | Result of the last phase; written by `Phase.ADD_OVERLAY` only. |
| `cachedSchematic` | `@Nullable LitematicaSchematic` | Schematic ready to place; written by `init()` (air), `Phase.LOAD_CACHE` or `Phase.RELOAD_CACHE`. |
| `cacheFile` | `@Nullable Path` | File returned by `writeSemanticTrackingCacheFile`; consumed by `Phase.RELOAD_CACHE`. |
| `git` | `@Nullable Git` | JGit handle; opened once by `readCommittedManifest`, closed by `stop()`. |
| `revWalk` | `@Nullable RevWalk` | Walk bound to the handle; created by `readCommittedManifest`, closed by `stop()`. |
| `sourceCommit` | `@Nullable RevCommit` | Commit the manifest and objects are read from on the committed source. |
| `committedHeadSource` | `boolean` | Selects commit-tree reads over the working-tree object store; set by `init()`. |
| `yieldAfterStep` | `boolean` | Per-step flag that ends the tick; reset at the top of every `step()`. |
| `phase` | `Phase` | State cursor, initially `Phase.BUILD`. |

---

## 5. Constructor

```java
public LvcSemanticOverlayTask(LvcOperationHandle handle, Path repositoryDirectory, String projectName,
                              @Nullable ClientLevel clientLevel, @Nullable ICompletionListener completionListener,
                              boolean startVerifier,
                              LvcTaskCallbacks<LvcTrackingOverlay> callbacks)
```

The plain-load overload. It forwards to the canonical constructor with `forceRebuild` false and `requestedRevision` null, so `init()` is allowed to take the cache shortcut. No in-tree caller uses this shortest overload at this revision: `GuiLvcProjectController.scheduleSemanticTrackingOverlay(forceReload, startVerifier, softLoadedCommitId)` always passes an explicit reload flag through the `forceRebuild` overload, and `GuiLvcChangeViewer` uses the revision overload.

---

## 6. Constructor (forceRebuild)

```java
public LvcSemanticOverlayTask(LvcOperationHandle handle, Path repositoryDirectory, String projectName,
                              @Nullable ClientLevel clientLevel, @Nullable ICompletionListener completionListener,
                              boolean startVerifier, boolean forceRebuild,
                              LvcTaskCallbacks<LvcTrackingOverlay> callbacks)
```

Forwards to the canonical constructor with `requestedRevision` null and the caller's `forceRebuild`. Passing `true` forces a rebuild from chunk objects even when `LvcTrackingOverlayService.isSemanticTrackingCacheCurrent` reports the cache as current; `GuiLvcProjectController` passes the reload flag it receives from the GUI here.

---

## 7. Constructor (requestedRevision)

```java
public LvcSemanticOverlayTask(LvcOperationHandle handle, Path repositoryDirectory, String projectName,
                              @Nullable ClientLevel clientLevel, @Nullable ICompletionListener completionListener,
                              boolean startVerifier, LvcTrackingOverlayRevision requestedRevision,
                              LvcTaskCallbacks<LvcTrackingOverlay> callbacks)
```

The revision-switch overload used by `GuiLvcChangeViewer.switchOverlayRevision`. It always delegates with `forceRebuild` true, so a revision view is rebuilt from its commit instead of reusing the current cache, and it rejects a null revision inside the delegate with `Objects.requireNonNull(requestedRevision, "requestedRevision")` before any super call completes.

---

## 8. Constructor (forceRebuild, requestedRevision)

```java
private LvcSemanticOverlayTask(LvcOperationHandle handle, Path repositoryDirectory, String projectName,
                               @Nullable ClientLevel clientLevel, @Nullable ICompletionListener completionListener,
                               boolean startVerifier, boolean forceRebuild,
                               @Nullable LvcTrackingOverlayRevision requestedRevision,
                               LvcTaskCallbacks<LvcTrackingOverlay> callbacks)
```

The canonical constructor. Initialization order: call `super(handle, "LVC Load Overlay", callbacks, true, OVERLAY_BUILD_BUDGET_NANOS)`, which registers the InfoHud renderer, captures the task epoch and enforces non-null `handle`/`callbacks`; then `Objects.requireNonNull` on `repositoryDirectory` and `projectName`; then assign the remaining six parameters. No I/O and no rendering happen here — `phase` starts as `Phase.BUILD` and every other phase field is left null so that `init()` owns all resolution, and callers can construct the task off the scheduler without side effects.

---

## 9. `isForRepository()`

```java
public boolean isForRepository(Path repositoryDirectory)
```

Compares the normalized absolute paths of the task's repository and the argument. Both sides go through `toAbsolutePath().normalize()`, so relative and absolute spellings of the same directory match; no code in the current source tree calls it. The argument is null-checked first, so a null path throws `NullPointerException` rather than returning false.

---

## 10. `init()`

```java
public void init()
```

The whole method is one `try` block whose `catch (Exception e)` calls `fail(...)`, so every resolution failure becomes a task failure reported through the failure callback instead of a broken scheduler tick. Ordered work: if `requestedRevision` is set, `LvcTrackingOverlayRevisionResolver.resolve` produces `revisionTarget`, `committedHeadSource` becomes true, and the manifest is read from `sourceCommitId` or, for the air case, from `headCommitId`; otherwise `shouldUseCommittedHeadSource()` chooses between `readCommittedManifest(Constants.HEAD)` and `LvcSemanticRepository.readManifest`. It then takes `LvcSemanticRepository.defaultSiteId`, resolves the placement with `resolveSitePlacementForTrackingOverlay` (active placement, cached origin, or the player position), computes `overlayName` from the revision resolver or `trackingOverlayDisplayName`, and resolves `lootPreviewWorld` from the client level and placement dimension. The branch that follows fixes the entry phase: an air target builds `buildAirSchematic` and jumps to `Phase.WRITE_CACHE`; a non-forced load whose source is the working tree, with a cache that `isSemanticTrackingCacheCurrent` accepts, jumps to `Phase.LOAD_CACHE`; everything else opens a `BuildSession` over `this::readSourceObject` in `Phase.BUILD`. It ends with a `LvcDiagnostics.debug` line naming the source and a first `updateProgressHud()`.

---

## 11. `step()`

```java
protected boolean step() throws Exception
```

Each invocation resets `yieldAfterStep` and then executes exactly one phase branch, returning `false` for `LOAD_CACHE`, `BUILD`, `WRITE_CACHE` and `RELOAD_CACHE`, and `true` from `ADD_OVERLAY` and from the terminal `DONE` (which is only reached after `ADD_OVERLAY` already returned `true`). `LOAD_CACHE` removes the live overlay, reloads `semanticTrackingCachePath(repositoryDirectory)`, sets the metadata name and moves to `ADD_OVERLAY`; if the reload yields `null` it instead opens a fresh build session and returns to `BUILD`. `BUILD` calls `processNextChunk()` once and returns; when the session reports completion the phase moves to `WRITE_CACHE` and the step yields.

`WRITE_CACHE` validates the revision head, takes `buildSession.result()` when a session exists or the cached air schematic otherwise, sets the metadata name, writes a new cache file into `.git/lvc-cache`, and moves to `RELOAD_CACHE`. `RELOAD_CACHE` validates again, removes the overlay, reloads the freshly written file and throws `IllegalStateException("Failed to reload LVC tracking schematic cache: " + file)` when Litematica cannot load it. `ADD_OVERLAY` validates once more and creates the placement through `addSemanticTrackingOverlayForRevision` (with the descriptor commit id taken from `sourceCommitId` or, for air, `headCommitId`) or through `addSemanticTrackingOverlay` for a normal load, stores the returned `LvcTrackingOverlay` and moves to `DONE`. The steps that mutate Litematica/GUI state — cache load, build completion, cache write, cache reload — set `yieldAfterStep`, and the cache-load, write, reload and add steps each record an `LvcDiagnostics.debug` timing line through `elapsedMillis`; exceptions are left to the base class, which fails the task.

---

## 12. `shouldContinueWithinTick()`

```java
protected boolean shouldContinueWithinTick()
```

Returns the negated `yieldAfterStep`, which is the task's only way to stop the base `execute` loop early. The loop condition is `Util.getNanos() < deadline && shouldContinueWithinTick()`, so a yielding step ends the tick immediately and the next phase or build chunk runs on the following tick; a non-yielding `BUILD` step lets the loop consume more chunks within the 6 ms window.

---

## 13. `result()`

```java
protected LvcTrackingOverlay result()
```

Returns the overlay produced in `Phase.ADD_OVERLAY`, guarded by `Objects.requireNonNull(this.overlay, "overlay")`. The base class calls it only after `step()` returns `true`, and `step()` returns `true` only after `overlay` is assigned, so the guard exists to catch future phase-machine changes rather than a reachable runtime state.

---

## 14. `stop()`

```java
public void stop()
```

Delegates to `super.stop()`, which requests the callback delivery (success, failure or aborted), releases the operation handle and removes the InfoHud renderer, and then closes the JGit resources in a `finally` block: `revWalk` first, then `git`, each only if non-null. Using `finally` guarantees the handles are released even when callback delivery throws, and the handles are not nulled afterwards because `stop()` is the only place that closes them.

---

## 15. `updateProgressHud()`

```java
protected void updateProgressHud()
```

Rebuilds the inherited `infoHudLines` from scratch: a white, bold `getDisplayName()` header followed by `GuiBase.TXT_RST`, then `StringUtils.translate("gitmatica.gui.label.lvc_project.task_phase", this.phase.label)`. While the phase is `BUILD` and a session exists it appends the `gitmatica.gui.label.lvc_project.task_chunks` line with `processedChunks()` and `totalChunks()`, which is the only per-tick progress feedback while chunks are being decoded. It is called from `init()` and from the base `execute` loop whenever the tick budget runs out.

---

## 16. `requireBuildSession()`

```java
private LvcSemanticSchematicBuilder.BuildSession requireBuildSession()
```

Returns `buildSession` or throws `NullPointerException("buildSession")`. `Phase.BUILD` calls it on entry, so a phase that was reached without a session — for example after an unexpected transition — fails the task through the base catch block rather than skipping the build and writing an empty schematic.

---

## 17. `requireManifest()`

```java
private LvcManifest requireManifest()
```

Returns `manifest` or throws `NullPointerException("manifest")`. It is used by the `LOAD_CACHE` fallback, which rebuilds the build session after the cached file failed to load and therefore needs the manifest that `init()` resolved.

---

## 18. `requirePlacementState()`

```java
private LvcSitePlacement requirePlacementState()
```

Returns `placementState` or throws `NullPointerException("placementState")`. The cache fallback passes it to `beginSchematicBuild`, and `Phase.ADD_OVERLAY` passes it to the overlay service, so the same resolved origin is used for the rebuild and for the placement.

---

## 19. `requireCachedSchematic()`

```java
private LitematicaSchematic requireCachedSchematic()
```

Returns `cachedSchematic` or throws `NullPointerException("cachedSchematic")`. It serves the two paths where no build session exists: the air schematic prepared in `init()` and written in `Phase.WRITE_CACHE`, and the reloaded cache file used by `Phase.ADD_OVERLAY`.

---

## 20. `requireCacheFile()`

```java
private Path requireCacheFile()
```

Returns `cacheFile` or throws `NullPointerException("cacheFile")`. `Phase.RELOAD_CACHE` reloads exactly the file returned by `writeSemanticTrackingCacheFile` in the previous phase, so a missing path is a phase-order bug and is treated as one.

---

## 21. `requireSiteId()`

```java
private String requireSiteId()
```

Returns `siteId` or throws `NullPointerException("siteId")`. It is called by the cache fallback and by `Phase.ADD_OVERLAY`, which both need the site whose regions the schematic represents; the id itself is chosen once in `init()`.

---

## 22. `requireOverlayName()`

```java
private String requireOverlayName()
```

Returns `overlayName` or throws `NullPointerException("overlayName")`. Every path that materialises the schematic — cache load, cache write, cache reload and placement — stamps this name into the metadata so the reloaded file and the placement descriptor agree on the overlay identity.

---

## 23. `shouldUseCommittedHeadSource()`

```java
private boolean shouldUseCommittedHeadSource()
```

Evaluates `LvcGitBranchOps.hasUncommittedChanges(repositoryDirectory)` and short-circuits on false, then checks `LvcRepository.resolveHead(repositoryDirectory) != null`. The combined rule is "dirty repository with a commit": chunk objects for staged or edited content may exist only in the working tree, so the safe source is the committed tree; a clean repository can read its working-tree manifest and object store directly, and an unborn repository has no commit to read. Both calls open the repository through JGit, and their `GitAPIException`/`IOException` propagate to `init()`.

---

## 24. `readCommittedManifest()`

```java
private LvcManifest readCommittedManifest(String commitId) throws Exception
```

Opens `git` with `Git.open(repositoryDirectory.toFile())` only on the first call, reuses the field thereafter, and creates a fresh `RevWalk` over the repository, replacing `revWalk`. It resolves `commitId` through `LvcGitTreeReader.resolveCommit` (which trims the id, rejects blank input, appends `^{commit}` and falls back to a plain resolve) and stores the result in `sourceCommit`. The manifest comes from `LvcSemanticRepository.readCommitManifest`, which reads `lvc.json` and the site hash indexes from that commit's tree; a commit without `lvc.json` raises `IOException("Commit does not contain lvc.json: " + name)` from the repository helper.

---

## 25. `requireRevisionTarget()`

```java
private LvcTrackingOverlayRevisionTarget requireRevisionTarget()
```

Returns `revisionTarget` or throws `NullPointerException("revisionTarget")`. `Phase.ADD_OVERLAY` calls it only inside the `requestedRevision != null` branch, where `init()` has already resolved the target, to derive the descriptor commit id.

---

## 26. `overlaySourceDescription()`

```java
private String overlaySourceDescription()
```

Maps the internal source selection to a fixed diagnostic token: with a revision target it returns `parent-air` when `airSchematic()` is true, otherwise `current-commit` when `requestedRevision == LvcTrackingOverlayRevision.CURRENT` and `parent-commit` for `PARENT`; without a target it returns `committed-head` or `working-tree` from `committedHeadSource`. Only the `init()` debug line consumes it, which is why it can be a pure function of already-resolved fields.

---

## 27. `validateRevisionHead()`

```java
private void validateRevisionHead() throws IOException
```

Returns immediately when no revision was requested, so normal loads pay nothing. For a revision view it re-resolves `HEAD` with `LvcRepository.resolveHead` and throws `IOException("The project commit changed while switching the diff overlay")` if the ref is unborn or its name no longer equals `revisionTarget.headCommitId()`. The check runs before the cache write, before the reload and before the placement, so a commit or checkout that lands while the multi-tick switch is in flight aborts it instead of producing an overlay labelled as the parent of a commit that is no longer `HEAD`.

---

## 28. `readSourceObject()`

```java
private byte[] readSourceObject(String objectId) throws java.io.IOException
```

The `ChunkObjectReader` bound into every `beginSchematicBuild` call. On the working-tree source it delegates to `LvcChunkStore.readObject`, which reads `objects/sha256/<2>/<hex>.lvcchunk`. On the committed source it maps the id with `LvcChunkStore.objectRepositoryPath` and reads that path from `sourceCommit`'s tree with `LvcGitTreeReader.readCommitFile`, throwing `IOException("Commit " + name + " is missing LVC object: " + objectId)` when the blob is absent. The committed branch calls `requireRepository()`, so it raises `IllegalStateException("LVC overlay task has no open Git repository")` rather than an `IOException` if the handle were somehow not open.

---

## 29. `elapsedMillis()`

```java
private static long elapsedMillis(long startedNanos)
```

Computes `(Util.getNanos() - startedNanos) / 1_000_000L`, converting a monotonic start stamp into whole milliseconds. `Util.getNanos()` is `System.nanoTime`-based, so the diagnostic durations are immune to wall-clock adjustments; the helper is static and used only by the per-phase debug lines.

---

## 30. `requireRepository()`

```java
private Repository requireRepository()
```

Returns `git.getRepository()` when the commit-backed source has opened the handle, and otherwise throws `IllegalStateException("LVC overlay task has no open Git repository")`. The state is unreachable in the normal flow because `init()` calls `readCommittedManifest` — which opens `git` — before it returns on every path that sets `committedHeadSource`, but the explicit exception turns a future ordering mistake into a clear message instead of a `NullPointerException` two frames deeper.

---

## 31. `requireSourceCommit()`

```java
private RevCommit requireSourceCommit()
```

Returns `sourceCommit` or throws `NullPointerException("sourceCommit")`. `readSourceObject` calls it on the committed path, once for the tree lookup and a second time only when it has to build the missing-object message, which is why that message always names the commit being read.
