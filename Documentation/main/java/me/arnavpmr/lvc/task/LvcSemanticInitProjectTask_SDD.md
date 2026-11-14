# LvcSemanticInitProjectTask — Software Detailed Design

> **API Documentation:** [LvcSemanticInitProjectTask.md](./LvcSemanticInitProjectTask.md)  
> **Source File:** [LvcSemanticInitProjectTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticInitProjectTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `init()`](#6-init)
- [7. `step()`](#7-step)
- [8. `result()`](#8-result)
- [9. `shouldContinueWithinTick()`](#9-shouldcontinuewithintick)
- [10. `updateProgressHud()`](#10-updateprogresshud)
- [11. `stop()`](#11-stop)
- [12. `cleanupUncommittedRepository()`](#12-cleanupuncommittedrepository)
- [13. `cleanupInterruptedInitDirectory()`](#13-cleanupinterruptedinitdirectory)
- [14. `requireCaptureSession()`](#14-requirecapturesession)
- [15. `requireBackend()`](#15-requirebackend)
- [16. `waitForServuxChunkIfNeeded()`](#16-waitforservuxchunkifneeded)
- [17. `requireStagingStore()`](#17-requirestagingstore)
- [18. `requireRepositoryDirectory()`](#18-requirerepositorydirectory)
- [19. `requireSite()`](#19-requiresite)
- [20. `requirePlacement()`](#20-requireplacement)


## Usage

`LvcSemanticInitProjectTask` is created by `LvcCreateProjectAction` after it acquires the single active `LvcOperationHandle`, and is scheduled with `LvcTaskScheduling.scheduleForWorld`, so it runs on the server task scheduler and therefore on the server thread. Its lifecycle is bound to that one call: `init()` prepares directories and a capture session, repeated `step()` calls capture, publish, and commit, and `result()` performs teardown. The base class also registers it as an InfoHud renderer, delivers callbacks on the client thread, captures the world epoch for stale-callback suppression, and aborts the operation when the world unloads.

---

## 1. Overview

The task owns the full create-project pipeline for the semantic (Git-backed) repository format. It translates a Litematica `AreaSelection` into an `LvcManifest.Site` (id `"main"`) plus an `LvcSitePlacement`, then streams the site through an incremental `LvcCaptureSession` whose object resolver writes to a `LvcChunkStagingStore`. Only after every chunk has been captured are staged objects published into the repository's content-addressed `objects/` tree, and only then is the manifest committed by `LvcSemanticRepository.initProjectFromCapture`, which writes `lvc.json` and creates the initial `"Created Project"` commit.

The split into capture, publish, and commit phases exists so that a single tick never performs both the expensive world reads and the file copies, and so the operation journal can mark the directory as unfinished during capture. Two invariants keep the repository consistent: the directory is deleted on abort only when this task created it and no commit exists, and the `INIT` journal entry is removed only after a successful commit. A third invariant is that capture always computes full hashes (`allowUnknownChunks = false`, `computeFullHashes = true`), so every selected chunk either yields an object id or fails the task.

Nested types: `Phase` — the private pipeline phase enum; `CAPTURE` ("capture subchunks"), `PUBLISH` ("publish objects"), `COMMIT` ("write commit"), and `DONE` ("done"). Each constant carries the `label` shown in the translated HUD line.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticInitProjectTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticInitProjectTask.java
skinparam packageStyle rectangle

rectangle "LvcSemanticInitProjectTask.java" <<FileLevel>> as file_LvcSemanticInitProjectTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticInitProjectTask {
    component "LvcSemanticInitProjectTask.java::<b>LvcSemanticInitProjectTask()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticInitProjectTask.java::<b>cleanupInterruptedInitDirectory()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticInitProjectTask.java::<b>cleanupUncommittedRepository()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticInitProjectTask.java::<b>init()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticInitProjectTask.java::<b>requireBackend()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticInitProjectTask.java::<b>requireCaptureSession()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticInitProjectTask.java::<b>requirePlacement()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticInitProjectTask.java::<b>requireRepositoryDirectory()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticInitProjectTask.java::<b>requireSite()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticInitProjectTask.java::<b>requireStagingStore()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticInitProjectTask.java::<b>result()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticInitProjectTask.java::<b>shouldContinueWithinTick()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticInitProjectTask.java::<b>step()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticInitProjectTask.java::<b>stop()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticInitProjectTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticInitProjectTask.java::<b>waitForServuxChunkIfNeeded()</b>" <<FunctionLevel>> as m_16
  }
}

cloud "LvcCaptureSession()" as ext_24
cloud "LvcChunkStagingStore()" as ext_21
cloud "LvcProjectCreationResult()" as ext_31
cloud "blockEntityReadAttempts()" as ext_36
cloud "blockEntityRecords()" as ext_37
cloud "capturesBlockEntities()" as ext_19
cloud "capturesEntities()" as ext_20
cloud "cleanup()" as ext_4
cloud "clear()" as ext_41
cloud "commit()" as ext_40
cloud "countValidSelectionRegions()" as ext_7
cloud "create()" as ext_23
cloud "createMainSiteFromSelection()" as ext_11
cloud "createReader()" as ext_25
cloud "createSitePlacement()" as ext_12
cloud "debug()" as ext_14
cloud "delete()" as ext_5
cloud "deleteRecursivelyIfExists()" as ext_3
cloud "dimensionId()" as ext_10
cloud "ensureReadyForCurrentChunk()" as ext_44
cloud "exists()" as ext_9
cloud "fail()" as ext_29
cloud "fullHashContentBytes()" as ext_34
cloud "getDisplayName()" as ext_42
cloud "handle()" as ext_15
cloud "id()" as ext_17
cloud "initProjectFromCapture()" as ext_39
cloud "isComplete()" as ext_32
cloud "lossy()" as ext_18
cloud "normalizeDisplayName()" as ext_6
cloud "operation()" as ext_2
cloud "origin()" as ext_16
cloud "processNextChunk()" as ext_33
cloud "processedChunks()" as ext_43
cloud "publish()" as ext_38
cloud "read()" as ext_1
cloud "repositoryDirectory()" as ext_8
cloud "resolve()" as ext_13
cloud "seedTrackingOverlayOrigin()" as ext_30
cloud "stagingDirectory()" as ext_22
cloud "storedObjectBytes()" as ext_35
cloud "totalChunks()" as ext_26
cloud "totalColumns()" as ext_27
cloud "write()" as ext_28

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_3
m_4 --> ext_6
m_4 --> ext_7
m_4 --> ext_8
m_4 --> ext_9
m_4 <--> m_2
m_4 --> ext_10
m_4 --> ext_11
m_4 --> ext_12
m_4 --> ext_13
m_4 --> ext_14
m_4 --> ext_15
m_4 --> ext_16
m_4 --> ext_17
m_4 --> ext_18
m_4 --> ext_19
m_4 --> ext_20
m_4 --> ext_21
m_4 --> ext_22
m_4 --> ext_23
m_4 --> ext_24
m_4 --> ext_25
m_4 --> ext_26
m_4 --> ext_27
m_4 --> ext_28
m_4 --> m_15
m_4 --> ext_29
m_11 <--> m_10
m_11 --> ext_4
m_11 --> ext_5
m_11 <--> m_8
m_11 --> ext_30
m_11 <--> m_7
m_11 --> ext_31
m_13 <--> m_6
m_13 --> ext_32
m_13 <--> m_16
m_13 --> ext_33
m_13 <--> m_11
m_13 --> ext_14
m_13 --> ext_15
m_13 --> ext_26
m_13 --> ext_34
m_13 --> ext_35
m_13 --> ext_36
m_13 --> ext_37
m_13 <--> m_10
m_13 --> ext_38
m_13 --> ext_39
m_13 <--> m_8
m_13 <--> m_9
m_13 <--> m_7
m_13 --> ext_40
m_14 --> m_14
m_14 --> m_3
m_15 --> ext_41
m_15 --> ext_42
m_15 --> ext_43
m_15 --> ext_26
m_16 <--> m_5
m_16 --> ext_44
m_16 --> ext_15
@enduml
```

PlantUML sources: [light theme](LvcSemanticInitProjectTask_decomposition_light.puml) · [dark theme](LvcSemanticInitProjectTask_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.semantic.LvcProjectCreationResult;
import me.arnavpmr.lvc.project.LvcProjectSelectionStorage;
import me.arnavpmr.lvc.project.LvcProjectPaths;
import java.nio.file.FileAlreadyExistsException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;
import javax.annotation.Nullable;
import net.minecraft.world.level.Level;
import org.eclipse.jgit.revwalk.RevCommit;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcPlayerIdentity;
import me.arnavpmr.lvc.capture.LvcCaptureEngine;
import me.arnavpmr.lvc.capture.LvcCaptureSession;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.capture.LvcSiteWorkPlan;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStagingStore;
import me.arnavpmr.lvc.world.LvcWorldBackend;
import fi.dy.masa.litematica.selection.AreaSelection;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.util.StringUtils;
```

- Repository and storage (`LvcSemanticRepository`, `LvcChunkStagingStore`, `LvcChunkCodec`)  -  commit creation, staging of captured objects, and the `STORAGE_MODE` value logged with capture statistics.
- Project layout (`LvcProjectPaths`, `LvcProjectSelectionStorage`, `FileAlreadyExistsException`, `Files`, `Path`)  -  name normalization, repository directory resolution, site/placement construction, and directory creation.
- Capture pipeline (`LvcCaptureEngine`, `LvcCaptureSession`, `LvcMinecraftWorldReader`, `LvcSiteWorkPlan`, `LvcWorldBackend`)  -  selection of the world reader, chunk-by-chunk capture, and the work plan shared with the Servux planner.
- Model and result types (`LvcManifest`, `LvcSitePlacement`, `LvcProjectCreationResult`, `LvcPlayerIdentity`, `RevCommit`)  -  site/placement values, the success payload, the commit author, and the resulting commit object.
- Overlay and diagnostics (`LvcTrackingOverlayService`, `LvcDiagnostics`, `Nullable`)  -  seeding the placement origin after success and structured debug logging.
- Collections and utilities (`ArrayList`, `List`, `Objects`)  -  the publish list, field typing, and null guards.
- HUD and Litematica/Malilib (`Level`, `AreaSelection`, `GuiBase`, `StringUtils`)  -  level/selection inputs and the formatted InfoHud text.
- Same-package types (`LvcOperationJournal`, `LvcServuxBulkRequestPlanner`, `LvcChunkedTaskBase`) are referenced without imports.

---

## 3. Class Declaration

```java
public final class LvcSemanticInitProjectTask extends LvcChunkedTaskBase<LvcProjectCreationResult>
{
```

`final` because the phase machine is not an extension point. The base class `LvcChunkedTaskBase<LvcProjectCreationResult>` supplies the per-tick step loop (a 25 ms budget, because this task writes to the world repository), `complete`/`fail` handling, InfoHud registration, and epoch-guarded callback delivery; the call to `super` in the constructor passes the display name `"LVC Create Project"` and `releaseLockOnSuccess = true`.

---

## 4. Instance Fields

```java
private final Path gameRunDirectory;
private final String repositoryName;
private final LvcPlayerIdentity player;
private final Level world;
private final AreaSelection selection;
@Nullable private Path repositoryDirectory;
@Nullable private LvcManifest.Site site;
@Nullable private LvcSitePlacement placement;
@Nullable private LvcChunkStagingStore stagingStore;
@Nullable private LvcCaptureSession captureSession;
@Nullable private LvcCaptureEngine.Result captureResult;
@Nullable private LvcWorldBackend backend;
@Nullable private LvcServuxBulkRequestPlanner servuxRequests;
private boolean waitingForServux;
private List<String> publishObjectIds;
private Phase phase;
private int nextPublishIndex;
private boolean repositoryCreated;
private boolean committed;
@Nullable private RevCommit commit;
```

| Field | Type | Description |
|-------|------|-------------|
| `gameRunDirectory` | `Path` | Root under which `gitmatica-projects` is resolved; immutable input. |
| `repositoryName` | `String` | Raw project name; only `init()` normalizes/validates it. |
| `player` | `LvcPlayerIdentity` | Commit author handed to the initial commit. |
| `world` | `Level` | Level captured; never mutated by the task. |
| `selection` | `AreaSelection` | Source of region boxes and the effective origin; read only in `init()`. |
| `repositoryDirectory` | `Path` | Set once in `init()` after the directory exists; gates force-unwrap helpers. |
| `site` | `LvcManifest.Site` | `main` site, set in `init()` and consumed by `step()` and `result()`. |
| `placement` | `LvcSitePlacement` | Site origin/dimension, set in `init()`; also seeded into the overlay registry. |
| `stagingStore` | `LvcChunkStagingStore` | Owns the per-operation staging directory; cleaned in `result()` and on abort. |
| `captureSession` | `LvcCaptureSession` | Advanced one chunk per `step()`; its `result()` must only be read when complete. |
| `captureResult` | `LvcCaptureEngine.Result` | Set when capture finishes; consumed by the commit step. |
| `backend` | `LvcWorldBackend` | Drives reader selection and the Servux gate. |
| `servuxRequests` | `LvcServuxBulkRequestPlanner` | Created only for `SERVUX`; used by `waitForServuxChunkIfNeeded`. |
| `waitingForServux` | `boolean` | Set on every capture step; also controls `shouldContinueWithinTick`. |
| `publishObjectIds` | `List<String>` | Snapshot of `fullHashes().values()`, one entry per chunk; may contain duplicates. |
| `phase` | `Phase` | Monotonic phase state; only `step()` advances it. |
| `nextPublishIndex` | `int` | Publish cursor; never reset. |
| `repositoryCreated` | `boolean` | Set after `createDirectories` succeeds; authorizes deletion on abort. |
| `committed` | `boolean` | Set immediately after the commit is returned; suppresses abort deletion. |
| `commit` | `RevCommit` | Non-null after a successful commit step; read by `result()`. |

---

## 5. Constructor

```java
public LvcSemanticInitProjectTask(LvcOperationHandle handle, Path gameRunDirectory, String repositoryName,
                                  LvcPlayerIdentity player, Level world, AreaSelection selection,
                                  LvcTaskCallbacks<LvcProjectCreationResult> callbacks)
```

The constructor delegates to `LvcChunkedTaskBase(handle, "LVC Create Project", callbacks, true)`, which captures the world epoch, registers the task with the InfoHud, and records diagnostics. It then stores the five task inputs after `Objects.requireNonNull` checks and leaves every derived field at its default (`repositoryDirectory`, `site`, `placement`, `stagingStore`, `captureSession`, `captureResult`, `backend`, `servuxRequests`, `commit` null; `phase` `CAPTURE`; `publishObjectIds` empty). No I/O, validation, or world access happens here, so constructing the task cannot fail for user-facing reasons.

---

## 6. `init()`

```java
public void init()
```

`init()` prepares the repository and the entire capture pipeline inside one `try`, routing any failure to `fail(e)` instead of letting it escape the scheduler. It first normalizes the requested name with `LvcProjectPaths.normalizeDisplayName` (blank input becomes `lvc-project-<epochMillis>`) and counts valid boxes with `LvcProjectSelectionStorage.countValidSelectionRegions`; zero boxes throw `IllegalArgumentException("LVC project requires at least one valid selection box")`. It resolves the target with `LvcProjectPaths.repositoryDirectory`, which also enforces that the display name stays a single path element.

Directory handling is the abort-safety core: when the target exists, `cleanupInterruptedInitDirectory` deletes it only if the journal proves an interrupted `INIT`, and the directory is then recreated; otherwise the task throws `FileAlreadyExistsException` so the GUI can report a name collision. When the target does not exist it is created directly, and a final `Files.isDirectory` check guards against a file at that path. Only after that does `repositoryCreated` become `true`.

The rest of the method builds the semantic inputs: the dimension id from `LvcMinecraftWorldReader.dimensionId`, the `main` site from the selection, the placement from `selection.getEffectiveOrigin()`, the `LvcWorldBackend`, and a debug log line with repository, project, dimension, region count, origin, backend flags, and lossy mode. It then opens `LvcChunkStagingStore` on `LvcOperationJournal.stagingDirectory(repositoryDirectory, handle)` (so staging lives under `.git/lvc-staging/<handle id>` once `.git` exists), creates `LvcSiteWorkPlan.create(site, placement)`, and constructs `LvcCaptureSession(plan, backend.createReader(world), stagingStore::writeObject, false, true)` — unknown chunks are fatal and full hashes are computed. For `SERVUX` it also creates the bulk planner, logs planned chunk and column counts, writes the `INIT` journal entry with phase `"capture"`, and refreshes the HUD.

---

## 7. `step()`

```java
protected boolean step() throws Exception
```

`step()` is the phase machine and always does at most one unit of work per call, which keeps a tick responsive even for large sites. In `CAPTURE` it unwraps the session with `requireCaptureSession()`; while the session is incomplete it calls `waitForServuxChunkIfNeeded` (returning `false` without capturing when a reply is pending) and then `processNextChunk()`. When the session reports complete it stores `session.result()`, builds `publishObjectIds` from `fullHashes().values()` with `ArrayList`, logs capture statistics (chunks, object count, canonical/stored bytes, block-entity read attempts and records, `LvcManifest.CHUNK_FORMAT`, `LvcChunkCodec.STORAGE_MODE`, and `scheduledTicksStored=false`), and moves to `PUBLISH`.

In `PUBLISH` it checks `nextPublishIndex < publishObjectIds.size()`, calls `requireStagingStore().publish(id)`, increments the cursor, and returns `false`; when the list is exhausted it moves to `COMMIT`. In `COMMIT` it calls `LvcSemanticRepository.initProjectFromCapture(repositoryDirectory, site.name(), site, placement, captureResult, player)`, stores `result.commit()`, sets `committed = true`, moves to `DONE`, and returns `true`; the remaining fall-through return is also `true` for the already-`DONE` state. Because the base class loops while time remains, several chunks, objects, or the commit may be processed within a single tick.

---

## 8. `result()`

```java
protected LvcProjectCreationResult result() throws Exception
```

`result()` runs exactly once, after `step()` returned `true`, and performs the success teardown. It calls `requireStagingStore().cleanup()` to delete the operation's staging directory, `LvcOperationJournal.delete` to remove the journal and all backups/temp files, and `LvcTrackingOverlayService.seedTrackingOverlayOrigin` so the tracking overlay knows where the new project sits before the manager GUI opens. It returns `new LvcProjectCreationResult(repositoryDirectory, commit.getName())`; a staging or journal I/O failure, or a null commit, propagates out of `result()` and is converted to a task failure by the base class.

---

## 9. `shouldContinueWithinTick()`

```java
protected boolean shouldContinueWithinTick()
```

Overrides the base class's always-`true` default to return `!waitingForServux`. This is what prevents the per-tick loop from busy-spinning when `waitForServuxChunkIfNeeded` reports that the current chunk's bulk reply has not arrived: the tick ends, and the task is re-executed on the next scheduler tick with the same phase and position.

---

## 10. `updateProgressHud()`

```java
protected void updateProgressHud()
```

Rebuilds `infoHudLines` from scratch: a white, bold task name followed by the reset code, then the translated phase label for `phase.label` (`gitmatica.gui.label.lvc_project.task_phase`). During `CAPTURE` with a live session it adds a chunk counter (`gitmatica.gui.label.lvc_project.task_chunks`, processed/total); during `PUBLISH` it adds an object counter (`gitmatica.gui.label.lvc_project.task_objects`, `nextPublishIndex`/size). `COMMIT` and `DONE` render just the two header lines.

---

## 11. `stop()`

```java
public void stop()
```

Calls `super.stop()`, which delivers the pending callback and removes the InfoHud renderer, and then guarantees in a `finally` block that `cleanupUncommittedRepository()` runs whenever `committed` is still `false`. This makes cancellation, world unload, and failures after directory creation converge on the same cleanup path, while a task that already committed never deletes its repository.

---

## 12. `cleanupUncommittedRepository()`

```java
private void cleanupUncommittedRepository()
```

Best-effort abort cleanup. It first calls `stagingStore.cleanup()` when a store exists, then, only if `repositoryCreated` is `true` and `repositoryDirectory` is non-null, deletes the operation journal and calls `LvcChunkStagingStore.deleteRecursivelyIfExists` on the repository directory. The entire body is wrapped in `catch (Exception ignored)`: the task is terminating anyway, and failing to delete a locked or partially removed directory must not mask the original abort.

---

## 13. `cleanupInterruptedInitDirectory()`

```java
private boolean cleanupInterruptedInitDirectory(Path directory) throws Exception
```

Reads the journal with `LvcOperationJournal.read`. A `null` entry means the directory has no journal, and an entry whose `operation()` is not `INIT` means it belongs to something else; both return `false`, leaving the directory untouched so the caller can raise `FileAlreadyExistsException`. An `INIT` journal proves the previous create never committed, so the method deletes the directory tree with `LvcChunkStagingStore.deleteRecursivelyIfExists` and returns `true`. Journal read and delete failures propagate, and `init()` turns them into a task failure.

---

## 14. `requireCaptureSession()`

```java
private LvcCaptureSession requireCaptureSession()
```

Force-unwraps `captureSession` with `Objects.requireNonNull(..., "captureSession")`. It documents the ordering assumption between `init()` and `step()`: reaching capture logic without a session is a programming error, so it fails like one rather than producing a user-facing error.

---

## 15. `requireBackend()`

```java
private LvcWorldBackend requireBackend()
```

Force-unwraps `backend` with `Objects.requireNonNull(..., "backend")`. Used by the Servux gate, which must not treat a missing backend as a non-Servux world.

---

## 16. `waitForServuxChunkIfNeeded()`

```java
private boolean waitForServuxChunkIfNeeded(LvcCaptureSession session)
```

For every backend other than `SERVUX` it clears `waitingForServux` and returns `true`, so the capture loop never blocks. For `SERVUX` it force-unwraps the planner created in `init()` and calls `ensureReadyForCurrentChunk(session, handle(), "semantic init")`, which consumes completed Servux columns, requests more within its own limits, and reports whether every real column of `session.currentChunkWork()` is complete. The result is inverted into `waitingForServux` so `shouldContinueWithinTick` can end the tick, and the value is also the method's return value.

---

## 17. `requireStagingStore()`

```java
private LvcChunkStagingStore requireStagingStore()
```

Force-unwraps `stagingStore` with `Objects.requireNonNull(..., "stagingStore")`. `result()`, the publish phase, and abort cleanup all depend on the store existing; a missing store indicates the pipeline was stepped without a successful `init()`.

---

## 18. `requireRepositoryDirectory()`

```java
private Path requireRepositoryDirectory()
```

Force-unwraps `repositoryDirectory` with `Objects.requireNonNull(..., "repositoryDirectory")`. Callers are the commit phase and `result()`, which must never fall back to a guessed path when `init()` failed before resolving the directory.

---

## 19. `requireSite()`

```java
private LvcManifest.Site requireSite()
```

Force-unwraps `site` with `Objects.requireNonNull(..., "site")`. The commit step passes both the site and its name, so an unset site must fail the task rather than commit an incomplete manifest.

---

## 20. `requirePlacement()`

```java
private LvcSitePlacement requirePlacement()
```

Force-unwraps `placement` with `Objects.requireNonNull(..., "placement")`. Used by the commit step and by `result()` when seeding the tracking overlay origin, both of which require the exact origin the capture used.
