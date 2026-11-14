# LvcSemanticCommitTask — Software Detailed Design

> **API Documentation:** [LvcSemanticCommitTask.md](./LvcSemanticCommitTask.md)  
> **Source File:** [LvcSemanticCommitTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticCommitTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `LvcSemanticCommitTask()` (constructor)](#5-lvcsemanticcommittask-constructor)
- [6. `init()`](#6-init)
- [7. `step()`](#7-step)
- [8. `result()`](#8-result)
- [9. `shouldContinueWithinTick()`](#9-shouldcontinuewithintick)
- [10. `updateProgressHud()`](#10-updateprogresshud)
- [11. `stop()`](#11-stop)
- [12. `commitCapture()`](#12-commitcapture)
- [13. `requireCaptureSession()`](#13-requirecapturesession)
- [14. `requireBackend()`](#14-requirebackend)
- [15. `waitForServuxChunkIfNeeded()`](#15-waitforservuxchunkifneeded)
- [16. `logLossyBlockEntityCapture()`](#16-loglossyblockentitycapture)
- [17. `requireStagingStore()`](#17-requirestagingstore)
- [18. `logSaveVersionMismatchSamples()`](#18-logsaveversionmismatchsamples)
- [19. `captureSite()`](#19-capturesite)
- [20. `Mode` (enum)](#20-mode-enum)
- [21. `Mode()` (constructor)](#21-mode-constructor)
- [22. `Phase` (enum)](#22-phase-enum)
- [23. `Phase()` (constructor)](#23-phase-constructor)
- [24. `Result` (record)](#24-result-record)


## Usage

`LvcSemanticCommitTask` is the write path for project versions: it runs when the user presses Save Version or confirms new project areas, and it is constructed and scheduled on the client thread by `LvcVersionWorkflow` through `LvcOperationCoordinator.scheduleStarted`, which supplies the `LvcOperationHandle` that serializes repository mutations. The Litematica scheduler then calls `execute` on the world's tick thread, and `LvcChunkedTaskBase` repeatedly invokes `step` within a 25 ms per-tick budget, so a large site is captured, published and committed across many ticks. The task owns a private staging directory and a journal entry for its whole lifetime and releases both on success (`result`) or failure (`stop`); instances are single-use and the result callback runs on the client executor after `stop`.

---

## 1. Overview

The class turns a live world into a Git commit in three strictly ordered phases. First it captures: `LvcCaptureSession` walks the site's chunk work plan, asks the resolved `LvcWorldBackend` for block states, block-entity NBT and entity records, encodes each chunk with `LvcChunkCodec`, hashes it with `LvcChunkStore.objectId`, and streams the encoded object bytes into `LvcChunkStagingStore` under `git/lvc-staging/<operation id>` rather than into the repository's object store. Then it publishes: after the capture has completed without errors, every full object id is copied into `objects/`, skipping ids that already exist. Finally it commits: `LvcSemanticRepository` writes the versioned `lvc.json` and hash index, prunes objects no longer referenced, and creates the Git commit with the player identity and message.

Two checks protect the user's history. A `SAVE_VERSION` capture whose tracked hashes still match the committed site and whose working tree is clean is a no-op: it never publishes objects and returns a `Result` with a `null` commit, which the GUI renders as "nothing to commit". And because the session is created with `allowUnknownChunks = false`, a chunk the reader cannot authoritatively resolve aborts the whole task before any object reaches the repository  -  a partially readable world can never produce a commit. The staging area is what makes that guarantee possible: failed captures leave only disposable files behind.

Backend differences are explicit. `LvcWorldBackend.resolve` chooses `DIRECT` for server-side worlds and single-player, `SERVUX` when the Servux server is available and enabled, and `COMMANDS` otherwise. Only the Servux path needs flow control (`LvcServuxBulkRequestPlanner` + `waitingForServux`); only the commands path is lossy, so `logLossyBlockEntityCapture` warns when previous block-entity data would be dropped and `Result.lossyCapture` reports it to the GUI.

Invariants:

- **Journal before capture**  -  `init` writes an `lvc-operation.json` entry with phase `"capture"` before a single chunk is read, and `result`/`stop` remove it.
- **Publish only after complete capture**  -  `publishObjectIds` is filled solely from `captureResult` after `session.isComplete()`, so the repository object store is never touched by a partial capture.
- **One chunk per step**  -  `step` processes at most one chunk or copies at most one object per call, keeping the tick budget bounded regardless of site size.
- **No-op means no side effects**  -  the save-version no-op check runs before `PUBLISH`, so a redundant save writes neither objects nor a commit.
- **Staging is disposable**  -  `result` and the failure path in `stop` both call `stagingStore.cleanup()`, and cleanup errors never mask the operation's own error.

Nested types:

- `Mode`  -  public enum with constants `SAVE_VERSION("LVC Save Version", LvcOperationJournal.Operation.SAVE)` and `UPDATE_AREAS("LVC Update Areas", LvcOperationJournal.Operation.UPDATE_AREAS)`; fields `displayName` and `journalOperation`.
- `Phase`  -  private enum with constants `CAPTURE("capture subchunks")`, `PUBLISH("publish objects")`, `COMMIT("write commit")`, `DONE("done")`; field `label`.
- `Result`  -  `public record Result(@Nullable RevCommit commit, int regionCount, boolean lossyCapture)`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticCommitTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticCommitTask.java
skinparam packageStyle rectangle

rectangle "LvcSemanticCommitTask.java" <<FileLevel>> as file_LvcSemanticCommitTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticCommitTask {
    component "LvcSemanticCommitTask.java::<b>LvcSemanticCommitTask()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticCommitTask.java::<b>Result()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticCommitTask.java::<b>captureSite()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticCommitTask.java::<b>commitCapture()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticCommitTask.java::<b>init()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticCommitTask.java::<b>logLossyBlockEntityCapture()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticCommitTask.java::<b>logSaveVersionMismatchSamples()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticCommitTask.java::<b>requireBackend()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticCommitTask.java::<b>requireCaptureSession()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticCommitTask.java::<b>requireStagingStore()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticCommitTask.java::<b>result()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticCommitTask.java::<b>shouldContinueWithinTick()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticCommitTask.java::<b>step()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticCommitTask.java::<b>stop()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticCommitTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticCommitTask.java::<b>waitForServuxChunkIfNeeded()</b>" <<FunctionLevel>> as m_16
  }
}

cloud "LvcCaptureSession()" as ext_14
cloud "LvcChunkStagingStore()" as ext_10
cloud "blockEntityReadAttempts()" as ext_29
cloud "blockEntityRecords()" as ext_28
cloud "capturesBlockEntities()" as ext_22
cloud "capturesEntities()" as ext_23
cloud "changedChunks()" as ext_34
cloud "clean()" as ext_32
cloud "cleanup()" as ext_36
cloud "clear()" as ext_44
cloud "commit()" as ext_2
cloud "commitSiteFromCapture()" as ext_3
cloud "compare()" as ext_31
cloud "computeTrackedHashesFromFullObjects()" as ext_30
cloud "countBlockEntityRecords()" as ext_26
cloud "create()" as ext_13
cloud "createReader()" as ext_15
cloud "debug()" as ext_17
cloud "delete()" as ext_37
cloud "ensureReadyForCurrentChunk()" as ext_47
cloud "fail()" as ext_25
cloud "fullHashContentBytes()" as ext_40
cloud "getDisplayName()" as ext_45
cloud "handle()" as ext_12
cloud "id()" as ext_20
cloud "info()" as ext_27
cloud "isComplete()" as ext_38
cloud "lossy()" as ext_21
cloud "origin()" as ext_18
cloud "placement()" as ext_6
cloud "processNextChunk()" as ext_39
cloud "processedChunks()" as ext_46
cloud "publish()" as ext_43
cloud "readActiveProject()" as ext_4
cloud "resolve()" as ext_9
cloud "sample()" as ext_33
cloud "saveVersionHasNoCommitChanges()" as ext_42
cloud "site()" as ext_7
cloud "stagingDirectory()" as ext_11
cloud "storedObjectBytes()" as ext_41
cloud "summary()" as ext_35
cloud "totalChunks()" as ext_19
cloud "totalColumns()" as ext_24
cloud "updateSiteAreasFromCapture()" as ext_1
cloud "validatePlacementDimension()" as ext_5
cloud "withRegions()" as ext_8
cloud "write()" as ext_16

m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_5 --> ext_4
m_5 --> ext_5
m_5 --> ext_6
m_5 --> ext_7
m_5 --> ext_8
m_5 --> ext_9
m_5 --> ext_10
m_5 --> ext_11
m_5 --> ext_12
m_5 --> ext_13
m_5 --> ext_14
m_5 --> ext_15
m_5 --> ext_16
m_5 --> ext_17
m_5 --> ext_18
m_5 --> ext_19
m_5 --> ext_20
m_5 --> ext_21
m_5 --> ext_22
m_5 --> ext_23
m_5 --> ext_24
m_5 --> m_15
m_5 --> ext_25
m_6 <--> m_8
m_6 --> ext_22
m_6 --> ext_26
m_6 <--> m_3
m_6 --> ext_27
m_6 --> ext_12
m_6 --> ext_20
m_6 --> ext_28
m_6 --> ext_29
m_6 --> ext_17
m_7 --> ext_30
m_7 <--> m_3
m_7 --> ext_31
m_7 --> ext_32
m_7 --> ext_33
m_7 --> ext_6
m_7 --> ext_27
m_7 --> ext_12
m_7 --> ext_34
m_7 --> ext_35
m_11 <--> m_10
m_11 --> ext_36
m_11 --> ext_37
m_11 --> m_2
m_11 <--> m_3
m_11 <--> m_8
m_11 --> ext_21
m_13 <--> m_9
m_13 --> ext_38
m_13 <--> m_16
m_13 --> ext_39
m_13 <--> m_11
m_13 --> ext_17
m_13 --> ext_12
m_13 --> ext_19
m_13 --> ext_40
m_13 --> ext_41
m_13 --> ext_29
m_13 --> ext_28
m_13 --> m_6
m_13 --> m_7
m_13 --> ext_42
m_13 <--> m_3
m_13 <--> m_10
m_13 --> ext_43
m_13 <--> m_4
m_14 --> m_14
m_14 --> ext_36
m_14 --> ext_37
m_15 --> ext_44
m_15 --> ext_45
m_15 --> ext_46
m_15 --> ext_19
m_16 <--> m_8
m_16 --> ext_47
m_16 --> ext_12
@enduml
```

PlantUML sources: [light theme](LvcSemanticCommitTask_decomposition_light.puml) · [dark theme](LvcSemanticCommitTask_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.semantic.LvcSemanticScanResult;
import me.arnavpmr.lvc.semantic.LvcSemanticScanMismatch;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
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
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStagingStore;
import me.arnavpmr.lvc.world.LvcWorldBackend;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.util.StringUtils;
```

- `LvcSemanticRepository`  -  reads the active project and performs the two commit operations, including manifest writing and object pruning.
- `LvcSemanticScanResult` / `LvcSemanticScanMismatch`  -  compare the committed tracked hashes with the capture and describe mismatch samples.
- `java.nio.file.Path`, `java.util` (`ArrayList`, `List`, `Map`, `Objects`)  -  the repository path, the mutable publish list and immutable region copies, the tracked-hash map used for diagnostics, and argument guards.
- `javax.annotation.Nullable`  -  the nullable project/capture/commit fields and the nullable `commitCapture` return.
- `net.minecraft.world.level.Level`  -  the world passed to the task and to `LvcWorldBackend.resolve`.
- JGit `RevCommit`  -  the commit handed to the success callback.
- `LvcDiagnostics` and `LvcPlayerIdentity`  -  structured debug/info logging and the commit author.
- `LvcCaptureEngine`, `LvcCaptureSession`, `LvcSiteWorkPlan`, `LvcManifest`  -  the capture result, the incremental session, the per-chunk work plan and the site/region data.
- `LvcChunkCodec` and `LvcChunkStagingStore`  -  the storage-mode label in the completion log and the staging area for captured objects.
- `LvcWorldBackend`  -  backend selection plus the `id()`/`lossy()`/`capturesBlockEntities()` capability flags.
- `GuiBase` and `StringUtils`  -  HUD color codes and translated HUD labels.
- `LvcMinecraftWorldReader` is imported but not referenced in this compilation unit; the reader is obtained through `LvcWorldBackend.createReader`.

---

## 3. Class Declaration

```java
public final class LvcSemanticCommitTask extends LvcChunkedTaskBase<LvcSemanticCommitTask.Result>
{
```

`final`, with the chunked base supplying the tick-budgeted `execute` loop and the abstract `step`/`result` contract. Extending `LvcChunkedTaskBase` (rather than `LvcTaskBase`) is what lets the task process one chunk per call and optionally yield the rest of a tick through `shouldContinueWithinTick`, while the base measures the 25 ms default budget.

---

## 4. Instance Fields

```java
private static final int MISMATCH_SAMPLE_LIMIT;
private final Path repositoryDirectory;
private final Level world;
private final LvcPlayerIdentity player;
private final String message;
private final Mode mode;
private final List<LvcManifest.Region> updatedRegions;
@Nullable private LvcSemanticTaskContext.ActiveProject project;
@Nullable private LvcManifest.Site captureSite;
@Nullable private LvcChunkStagingStore stagingStore;
@Nullable private LvcCaptureSession captureSession;
@Nullable private LvcCaptureEngine.Result captureResult;
@Nullable private LvcWorldBackend backend;
@Nullable private LvcServuxBulkRequestPlanner servuxRequests;
private boolean waitingForServux;
private List<String> publishObjectIds = List.of();
private Phase phase = Phase.CAPTURE;
private int nextPublishIndex;
private boolean journalWritten;
private boolean cleanupStagingOnStop = true;
@Nullable private RevCommit commit;
```

| Field | Type | Description |
|-------|------|-------------|
| `MISMATCH_SAMPLE_LIMIT` | `int` | Constant `8`; caps the save-version mismatch samples passed to the sampler and logged. |
| `repositoryDirectory` | `Path` | Final semantic working tree; assigned from a `requireNonNull` guard. |
| `world` | `Level` | Final world being captured. |
| `player` | `LvcPlayerIdentity` | Final commit author. |
| `message` | `String` | Final commit message; blank is rejected later by the repository. |
| `mode` | `Mode` | Final behavior switch; supplies the display name and journal operation. |
| `updatedRegions` | `List<LvcManifest.Region>` | Final immutable copy of the new region list for `UPDATE_AREAS`. |
| `project` | `@Nullable LvcSemanticTaskContext.ActiveProject` | Manifest, site id, site and placement read in `init`. |
| `captureSite` | `@Nullable LvcManifest.Site` | The site actually captured; differs from `project.site()` only for `UPDATE_AREAS`. |
| `stagingStore` | `@Nullable LvcChunkStagingStore` | Per-operation staging store rooted inside the Git directory. |
| `captureSession` | `@Nullable LvcCaptureSession` | Incremental capture state machine; one chunk per `step`. |
| `captureResult` | `@Nullable LvcCaptureEngine.Result` | Frozen capture output used by publish, diagnostics and commit. |
| `backend` | `@Nullable LvcWorldBackend` | Resolved access mode; drives reader creation and Servux planning. |
| `servuxRequests` | `@Nullable LvcServuxBulkRequestPlanner` | Server-column request tracker, non-null only for `SERVUX`. |
| `waitingForServux` | `boolean` | True while the current chunk lacks its bulk data; read by `shouldContinueWithinTick`. |
| `publishObjectIds` | `List<String>` | Mutable `ArrayList` of full object ids, or the initial empty `List.of()`. |
| `phase` | `Phase` | State-machine phase, initialized to `CAPTURE`. |
| `nextPublishIndex` | `int` | Publish cursor and progress numerator. |
| `journalWritten` | `boolean` | Set after the `"capture"` journal write succeeds. |
| `cleanupStagingOnStop` | `boolean` | Starts `true`; `result` clears it so only failures clean up in `stop`. |
| `commit` | `@Nullable RevCommit` | Result of `commitCapture`; `null` when nothing was committed. |

---

## 5. `LvcSemanticCommitTask()` (constructor)

```java
public LvcSemanticCommitTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                 LvcPlayerIdentity player, String message, Mode mode,
                                 List<LvcManifest.Region> updatedRegions, LvcTaskCallbacks<Result> callbacks)
```

Passes `mode.displayName` as the base task name and requests lock release on success, then stores every input. `repositoryDirectory`, `world`, `player`, `message`, `mode` and `updatedRegions` are required (the region list is copied with `List.copyOf`, so later mutations by the caller cannot change the operation). Nothing is read, opened or validated beyond the null checks; the message is only validated when the repository commit runs.

---

## 6. `init()`

```java
public void init()
```

Reads the active project with `LvcSemanticTaskContext.readActiveProject`, which rejects a non-semantic repository (no `lvc.json`), a missing loaded placement, and a site with no regions; validates that the placement dimension equals the world dimension; and chooses the capture site  -  `project.site().withRegions(updatedRegions)` for `UPDATE_AREAS`, `project.site()` otherwise. It then resolves the backend (`DIRECT`, `SERVUX` or `COMMANDS`), creates the staging store at `LvcOperationJournal.stagingDirectory(repositoryDirectory, handle())`, builds the work plan from the capture site and placement, and opens the capture session with `allowUnknownChunks = false` and `computeFullHashes = true`, with `stagingStore::writeObject` as the object resolver and a fresh-bulk-reply reader when the backend is `SERVUX`. The Servux planner is created only for that backend. Finally the journal is written with the mode's operation, a `null` target commit and phase `"capture"`, and the init log records site, dimension, origin, chunk count, updated region count and backend capabilities. Exceptions are caught and passed to `fail`, leaving any staging files and journal for `stop` to clean.

---

## 7. `step()`

```java
protected boolean step() throws Exception
```

The method is a small explicit state machine keyed on `phase`. `CAPTURE`: if `session.isComplete()` is false, it first waits for Servux data (`waitForServuxChunkIfNeeded`), returning `false` without consuming a chunk when data is not ready, then calls `session.processNextChunk()` and returns `false`; once complete, it stores `session.result()`, emits the capture-completion debug line, runs the lossy-capture log and (for `SAVE_VERSION`) the mismatch-sample log, and either finishes as a no-op when `LvcSemanticRepository.saveVersionHasNoCommitChanges` returns true or fills `publishObjectIds` from `captureResult.fullHashes().values()` and switches to `PUBLISH`. `PUBLISH`: copies the object at `nextPublishIndex` with `stagingStore.publish`, increments the index and returns `false`; when the index reaches the list size it switches to `COMMIT`. `COMMIT`: sets `commit = commitCapture()`, switches to `DONE` and returns `true`, letting the base class call `result()` and complete. A `SAVE_VERSION` no-op takes the `DONE` path directly from `CAPTURE`.

---

## 8. `result()`

```java
protected Result result() throws Exception
```

Runs only on the success path. It cleans the staging directory, deletes the operation journal, clears `cleanupStagingOnStop`, and builds the `Result` from the commit (possibly `null`), the capture site's region count and `backend.lossy()`. Ordering matters: staging is removed before the journal, so a crash between the two leaves a journal that recovery can interpret rather than a stale staging tree with no marker.

---

## 9. `shouldContinueWithinTick()`

```java
protected boolean shouldContinueWithinTick()
```

Returns `!waitingForServux`. The flag is set only by `waitForServuxChunkIfNeeded`, so the task yields the tick while the Servux bulk request for the current chunk is still outstanding, avoiding a busy loop inside the tick budget; once the data arrives, the next `execute` call continues with the same chunk.

---

## 10. `updateProgressHud()`

```java
protected void updateProgressHud()
```

Rebuilds `infoHudLines` from scratch: the bold white display name, the translated phase label, and one phase-specific counter  -  `processedChunks()`/`totalChunks()` under `gitmatica.gui.label.lvc_project.task_chunks` during `CAPTURE`, or `nextPublishIndex`/`publishObjectIds.size()` under `gitmatica.gui.label.lvc_project.task_objects` during `PUBLISH`. `COMMIT` and `DONE` add nothing, and the server may call the method before any session exists.

---

## 11. `stop()`

```java
public void stop()
```

Calls `super.stop()` first, which schedules the callback (success, failure or abort) on the client executor and releases the operation lock there. It then, only when `cleanupStagingOnStop` is still set and the staging store exists, deletes the staging directory and  -  if this task wrote the journal  -  the journal. Both cleanup calls are wrapped in a `try`/`catch (Exception ignored)` so a cleanup failure cannot replace the real failure or break the callback path; after a successful `result()` the flag is already false and this block is skipped.

---

## 12. `commitCapture()`

```java
@Nullable private RevCommit commitCapture() throws Exception
```

Reads `project` and `captureResult` with `Objects.requireNonNull` and dispatches on `mode`. For `UPDATE_AREAS` it calls `LvcSemanticRepository.updateSiteAreasFromCapture(repositoryDirectory, project.manifest(), project.siteId(), updatedRegions, capture, player, message)`; otherwise `commitSiteFromCapture(repositoryDirectory, project.manifest(), project.siteId(), capture, player, message)`. Both write `lvc.json` plus the hash index, prune objects that are no longer referenced, and commit the `lvc.json`, `indexes` and `objects` paths with `allowEmpty = false`, so an empty change set yields a `null` commit. A blank message or a Git failure propagates out of `step` to `fail`.

---

## 13. `requireCaptureSession()`

```java
private LvcCaptureSession requireCaptureSession()
```

`Objects.requireNonNull(captureSession, "captureSession")`. The session only exists after a successful `init`; a `NullPointerException` here is converted by the base task into the failure callback.

---

## 14. `requireBackend()`

```java
private LvcWorldBackend requireBackend()
```

`Objects.requireNonNull(backend, "backend")`, guarding the backend resolved in `init`.

---

## 15. `waitForServuxChunkIfNeeded()`

```java
private boolean waitForServuxChunkIfNeeded(LvcCaptureSession session)
```

For any backend other than `SERVUX` it clears `waitingForServux` and returns `true`, so capture proceeds normally. For `SERVUX` it requires the planner created in `init` and calls `ensureReadyForCurrentChunk(session, handle(), "semantic commit")`, which consumes completed server columns, requests more and reports whether every real column overlapping the session's `currentChunkWork()` has completed. The negated result is stored in `waitingForServux` and returned, so `step` defers the chunk and `shouldContinueWithinTick` yields the tick.

---

## 16. `logLossyBlockEntityCapture()`

```java
private void logLossyBlockEntityCapture(LvcCaptureSession session) throws Exception
```

Returns immediately when the backend captures block entities (`DIRECT`, `SERVUX`). Otherwise (`COMMANDS`) it counts the block-entity records stored in the repository's current objects with `LvcSemanticRepository.countBlockEntityRecords` and logs an info line when the previous count is non-zero  -  making the data loss visible  -  or a debug line when there was nothing to lose. The counters come from the session (`blockEntityRecords()`, `blockEntityReadAttempts()`); the method performs no world access and does not alter the capture.

---

## 17. `requireStagingStore()`

```java
private LvcChunkStagingStore requireStagingStore()
```

`Objects.requireNonNull(stagingStore, "stagingStore")`, guarding the store created in `init`. Used by `step` when publishing and by `result` when cleaning.

---

## 18. `logSaveVersionMismatchSamples()`

```java
private void logSaveVersionMismatchSamples(LvcCaptureEngine.Result capture) throws Exception
```

Builds the expected tracked-hash map from the repository objects with `LvcSemanticRepository.computeTrackedHashesFromFullObjects` and diffs it against the capture with `LvcSemanticScanResult.compare`. A clean result or any unknown chunk returns without sampling, because unknown chunks make the comparison incomplete. Otherwise `LvcSemanticScanMismatchSampler.sample` produces up to `MISMATCH_SAMPLE_LIMIT` entries (changed chunks are compared block by block, added/removed chunks are summarized), and the method logs one aggregate info line plus one line per sample's `summary()`. It runs before the no-op decision and does not influence it.

---

## 19. `captureSite()`

```java
private LvcManifest.Site captureSite()
```

`Objects.requireNonNull(captureSite, "captureSite")`, guarding the site selected in `init`; used by the diagnostics helpers (block-entity counting and mismatch sampling) and by `result` for the region count.

---

## 20. `Mode` (enum)

```java
public enum Mode
```

The public behavior switch. `SAVE_VERSION` uses `LvcOperationJournal.Operation.SAVE` and `"LVC Save Version"`, enables the tracked-hash no-op check, and commits with `commitSiteFromCapture`; `UPDATE_AREAS` uses `Operation.UPDATE_AREAS` and `"LVC Update Areas"`, captures with `site.withRegions(updatedRegions)`, always attempts a commit and routes to `updateSiteAreasFromCapture`. The enum adds no methods; callers outside the package use the constants directly as constructor arguments.

---

## 21. `Mode()` (constructor)

```java
Mode(String displayName, LvcOperationJournal.Operation journalOperation)
```

Implicitly private enum constructor that stores the constant's display name (used as `this.mode.displayName` for the base task name) and its journal operation (written by `init`). It is invoked only by the two constant declarations.

---

## 22. `Phase` (enum)

```java
private enum Phase
```

The internal phase labels driving both `step` and the HUD: `CAPTURE("capture subchunks")`, `PUBLISH("publish objects")`, `COMMIT("write commit")`, `DONE("done")`. `phase` starts at `CAPTURE`; `DONE` is terminal and is what makes `step` return `true` so the base completes the task.

---

## 23. `Phase()` (constructor)

```java
Phase(String label)
```

Implicitly private enum constructor that stores the unlocalized label displayed through `gitmatica.gui.label.lvc_project.task_phase`. Invoked only by the four constant declarations.

---

## 24. `Result` (record)

```java
public record Result(@Nullable RevCommit commit, int regionCount, boolean lossyCapture)
```

The success payload. `commit` is nullable by design: both the save-version no-op and an empty update-areas commit produce `null`, which `LvcVersionWorkflow` maps to its "nothing to commit" message. `regionCount` is read from the capture site after the commit, so for `UPDATE_AREAS` it reflects the new region list; `lossyCapture` is `backend.lossy()` and drives the command-backend warning. The record performs no validation and copies nothing.
