# LvcSemanticScanTask — Software Detailed Design

> **API Documentation:** [LvcSemanticScanTask.md](./LvcSemanticScanTask.md)  
> **Source File:** [LvcSemanticScanTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticScanTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. Constructor (collectFurnaceXpCleanupCandidates)](#6-constructor-collectfurnacexpcleanupcandidates)
- [7. `init()`](#7-init)
- [8. `step()`](#8-step)
- [9. `result()`](#9-result)
- [10. `shouldContinueWithinTick()`](#10-shouldcontinuewithintick)
- [11. `activeProject()`](#11-activeproject)
- [12. `scanResult()`](#12-scanresult)
- [13. `furnaceXpCleanupCandidates()`](#13-furnacexpcleanupcandidates)
- [14. `updateProgressHud()`](#14-updateprogresshud)
- [15. `requireSession()`](#15-requiresession)
- [16. `requireBackend()`](#16-requirebackend)
- [17. `waitForServuxChunkIfNeeded()`](#17-waitforservuxchunkifneeded)
- [18. `logMismatchSamples()`](#18-logmismatchsamples)


## Usage

`LvcSemanticScanTask` is the read-only “what changed?” task of the semantic workflow. The GUI creates it after `LvcTaskRegistry.tryAcquire` succeeds and schedules it with `LvcTaskScheduling.scheduleForWorld` or `scheduleClient`, so `init()` and every `step()` run on the tick thread of the supplied world. `LvcAuthoritativeScanSync` uses it twice: first for the server world, then it reuses `activeProject()` and `scanResult()` to drive `LvcClientServerStaleScanTask`. Because the task computes full-hash expectations from the working-tree manifest and captures only tracked hashes, it never writes chunk objects; it only reads the manifest, the object store and the world. Lifecycle: `init()` resolves all nullable state, each `step()` advances at most one chunk or finishes the comparison, and the base task delivers the callbacks and releases the operation handle after `stop()`.

---

## 1. Overview

The task answers whether the world still matches the tracked content recorded at `HEAD`. It snapshots the active project (manifest, default site id, site and placement), validates the dimension, resolves a [`LvcWorldBackend`](../world/LvcWorldBackend.md) and builds a [`LvcSiteWorkPlan`](../capture/LvcSiteWorkPlan.md) from the site's regions. A [`LvcCaptureSession`](../capture/LvcCaptureSession.md) then reads tracked block states (and block entities) through the backend's reader, while `LvcSemanticRepository.computeTrackedHashesFromFullObjects` reconstructs the expected tracked hashes by decoding the manifest's full chunk objects; the `capturesBlockEntities()` capability of the backend selects the matching hash encoding. `LvcSemanticScanResult.compare` classifies every chunk as unchanged, changed, added, removed or unknown.

Two invariants shape the implementation. First, unknown chunks are never sampled: when `unknownChunks() > 0` the comparison still reports a dirty result but block-level sampling is skipped, because the missing chunk's data cannot be compared. Second, the Servux path is demand-driven: before each chunk the task asks `LvcServuxBulkRequestPlanner` to request and consume the pre-generated bulk columns, and when they are not ready it sets `waitingForServux` so the base task ends the tick instead of retrying in a busy loop. Sampling is bounded to `MISMATCH_SAMPLE_LIMIT` entries so a badly diverged site cannot flood the log or the GUI.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticScanTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticScanTask.java
skinparam packageStyle rectangle

rectangle "LvcSemanticScanTask.java" <<FileLevel>> as file_LvcSemanticScanTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticScanTask {
    component "LvcSemanticScanTask.java::<b>LvcSemanticScanTask()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticScanTask.java::<b>activeProject()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticScanTask.java::<b>furnaceXpCleanupCandidates()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticScanTask.java::<b>init()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticScanTask.java::<b>logMismatchSamples()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticScanTask.java::<b>requireBackend()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticScanTask.java::<b>requireSession()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticScanTask.java::<b>result()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticScanTask.java::<b>scanResult()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticScanTask.java::<b>shouldContinueWithinTick()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticScanTask.java::<b>step()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticScanTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticScanTask.java::<b>waitForServuxChunkIfNeeded()</b>" <<FunctionLevel>> as m_13
  }
}

cloud "LvcCaptureSession()" as ext_7
cloud "blockEntityReadAttempts()" as ext_31
cloud "blockEntityRecords()" as ext_32
cloud "capturesBlockEntities()" as ext_15
cloud "capturesEntities()" as ext_16
cloud "changedChunks()" as ext_30
cloud "clean()" as ext_25
cloud "clear()" as ext_33
cloud "compare()" as ext_24
cloud "computeTrackedHashesFromFullObjects()" as ext_23
cloud "create()" as ext_5
cloud "createReader()" as ext_8
cloud "debug()" as ext_9
cloud "dirtyChunks()" as ext_29
cloud "ensureReadyForCurrentChunk()" as ext_36
cloud "fail()" as ext_18
cloud "getDisplayName()" as ext_34
cloud "handle()" as ext_10
cloud "id()" as ext_13
cloud "info()" as ext_19
cloud "isComplete()" as ext_21
cloud "knownChunks()" as ext_28
cloud "lossy()" as ext_14
cloud "origin()" as ext_11
cloud "placement()" as ext_3
cloud "processNextChunk()" as ext_22
cloud "processedChunks()" as ext_35
cloud "readActiveProject()" as ext_1
cloud "resolve()" as ext_4
cloud "sample()" as ext_27
cloud "site()" as ext_6
cloud "summary()" as ext_20
cloud "totalChunks()" as ext_12
cloud "totalColumns()" as ext_17
cloud "validatePlacementDimension()" as ext_2
cloud "withSamples()" as ext_26

m_3 <--> m_7
m_3 <--> m_3
m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_4 --> ext_5
m_4 --> ext_6
m_4 --> ext_7
m_4 --> ext_8
m_4 --> ext_9
m_4 --> ext_10
m_4 --> ext_11
m_4 --> ext_12
m_4 --> ext_13
m_4 --> ext_14
m_4 --> ext_15
m_4 --> ext_16
m_4 --> ext_17
m_4 --> m_12
m_4 --> ext_18
m_5 --> ext_19
m_5 --> ext_10
m_5 --> ext_20
m_11 <--> m_7
m_11 --> ext_21
m_11 <--> m_13
m_11 --> ext_22
m_11 <--> m_8
m_11 --> ext_23
m_11 --> ext_6
m_11 <--> m_6
m_11 --> ext_15
m_11 --> ext_24
m_11 --> ext_25
m_11 --> ext_26
m_11 --> ext_27
m_11 --> ext_3
m_11 --> ext_9
m_11 --> ext_10
m_11 --> ext_28
m_11 --> ext_29
m_11 --> ext_30
m_11 --> ext_31
m_11 --> ext_32
m_11 <--> m_3
m_11 --> m_5
m_12 --> ext_33
m_12 --> ext_34
m_12 --> ext_35
m_12 --> ext_12
m_13 <--> m_6
m_13 --> ext_36
m_13 --> ext_10
@enduml
```

PlantUML sources: [light theme](LvcSemanticScanTask_decomposition_light.puml) · [dark theme](LvcSemanticScanTask_decomposition_dark.puml)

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
import java.util.List;
import java.util.Map;
import java.util.Objects;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.capture.LvcCaptureEngine;
import me.arnavpmr.lvc.capture.LvcCaptureSession;
import me.arnavpmr.lvc.capture.LvcSiteWorkPlan;
import me.arnavpmr.lvc.world.LvcWorldBackend;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.util.StringUtils;
```

- Storage and semantic model (`LvcSemanticRepository`, `LvcSemanticScanResult`, `LvcSemanticScanMismatch`)  -  expected hashes from manifest objects, the comparison record, and per-block mismatch summaries.
- Capture and world (`LvcCaptureEngine`, `LvcCaptureSession`, `LvcSiteWorkPlan`, `LvcWorldBackend`)  -  worker plan, chunk capture, result type and backend resolution/reader selection.
- Minecraft (`BlockPos`, `Level`)  -  furnace position type and the world being scanned.
- Diagnostics (`LvcDiagnostics`)  -  operation-tagged debug/info logging.
- Java (`Path`, `List`, `Map`, `Objects`, `javax.annotation.Nullable`)  -  repository path, collections, null guards and nullable phase state.
- Litematica/MaLiLib (`GuiBase`, `StringUtils`)  -  InfoHud colour codes and the translated progress label.
- Same package (no imports)  -  `LvcChunkedTaskBase`, `LvcOperationHandle`, `LvcTaskCallbacks`, `LvcSemanticTaskContext`, `LvcServuxBulkRequestPlanner` and `LvcTaskRegistry`.

---

## 3. Class Declaration

```java
public final class LvcSemanticScanTask extends LvcChunkedTaskBase<LvcSemanticScanResult>
{
```

`final` and public: the comparison pipeline is fixed, so there is no extension point. `LvcChunkedTaskBase<LvcSemanticScanResult>` supplies the per-tick `execute(ProfilerFiller)` loop, the abstract `step()`/`result()` contract, `updateProgressHud()` and the 50 ms verifier budget passed by the constructor; the task only implements the chunked work and the Servux yield hook.

---

## 4. Instance Fields

```java
private static final int MISMATCH_SAMPLE_LIMIT;
private final Path repositoryDirectory;
private final Level world;
private final boolean collectFurnaceXpCleanupCandidates;
@Nullable private LvcSemanticTaskContext.ActiveProject project;
@Nullable private LvcCaptureSession session;
@Nullable private LvcCaptureEngine.Result scanResult;
@Nullable private LvcSemanticScanResult result;
@Nullable private LvcWorldBackend backend;
@Nullable private LvcServuxBulkRequestPlanner servuxRequests;
private boolean waitingForServux;
```

| Field | Type | Description |
|-------|------|-------------|
| `MISMATCH_SAMPLE_LIMIT` | `int` | Constant `8`; upper bound for samples passed to the mismatch sampler. |
| `repositoryDirectory` | `Path` | Repository root; final, null-checked in the constructor, read by every manifest/object access. |
| `world` | `Level` | World under comparison; final, null-checked, used for backend resolution, reader creation and mismatch sampling. |
| `collectFurnaceXpCleanupCandidates` | `boolean` | Final flag forwarded to the capture session; enables furnace candidate collection. |
| `project` | `LvcSemanticTaskContext.ActiveProject` | Set by `init()`; read by `step()` and `activeProject()`. |
| `session` | `LvcCaptureSession` | Created by `init()`; advanced by `step()` and queried by the HUD and furnace accessor. |
| `scanResult` | `LvcCaptureEngine.Result` | Snapshot of `session.result()` after completion, used by the authoritative-sync hand-off. |
| `result` | `LvcSemanticScanResult` | Final comparison assigned in the last `step()`; exposed only through `result()`. |
| `backend` | `LvcWorldBackend` | Resolved in `init()`; chooses the reader, the tracked-hash mode and the Servux gate. |
| `servuxRequests` | `LvcServuxBulkRequestPlanner` | Non-null only on the `SERVUX` backend; drives request/consume of bulk columns. |
| `waitingForServux` | `boolean` | Mutated by the Servux gate for the HUD tick loop; initially false. |

---

## 5. Constructor

```java
public LvcSemanticScanTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                           LvcTaskCallbacks<LvcSemanticScanResult> callbacks,
                           boolean releaseLockOnSuccess)
```

Delegates to the six-argument constructor with `collectFurnaceXpCleanupCandidates` set to `false`. It exists for the scan paths that do not need furnace cleanup data — the merge preflight, the remote verifier start and the server phase of `LvcAuthoritativeScanSync` — so they avoid the extra block-state classification work.

---

## 6. Constructor (collectFurnaceXpCleanupCandidates)

```java
public LvcSemanticScanTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                           LvcTaskCallbacks<LvcSemanticScanResult> callbacks,
                           boolean releaseLockOnSuccess,
                           boolean collectFurnaceXpCleanupCandidates)
```

Initialization order: the `super(...)` call registers the task with `LvcChunkedTaskBase` as `"LVC Scan Changes"` with `LITEMATICA_VERIFIER_BUDGET_NANOS`, then the constructor null-checks `repositoryDirectory` and `world` and assigns the furnace flag. Every other field remains null or false until `init()`. The constructor performs no I/O and does not acquire the operation handle; ownership stays with the caller until the task stops.

---

## 7. `init()`

```java
public void init()
```

The method performs the entire setup in a single try block: `LvcSemanticTaskContext.readActiveProject` verifies that the repository is a semantic project, decodes `lvc.json`, hydrates its hash indexes, picks the default site and requires a tracking placement with at least one region; `validatePlacementDimension` compares `LvcMinecraftWorldReader.dimensionId(world)` with the placement dimension and throws `LvcUserActionException(WRONG_DIMENSION)` on a mismatch; `LvcWorldBackend.resolve(world)` selects the backend; `LvcSiteWorkPlan.create` builds the chunk list; and a new `LvcCaptureSession` is created with `allowUnknownChunks = true`, `computeFullHashes = false`, no object resolver and the stored furnace flag. On `SERVUX` the task also builds `LvcServuxBulkRequestPlanner.create(plan)` and passes `requireFreshServuxBulkReply = true` to the reader.

After setup it emits a debug line covering site id, dimension, origin, total chunks, backend id/lossy/block-entity/entity capabilities, Servux column count and the budget, and refreshes the HUD. Any exception is caught and passed to `fail`, so the scheduler removes the task and the failure callback receives the exception; partially created collaborators are simply abandoned (the session holds no open resources).

---

## 8. `step()`

```java
protected boolean step() throws Exception
```

The step is a small state machine over the session's completion. If the session is incomplete, `waitForServuxChunkIfNeeded` is consulted first; a false return aborts the step without consuming a chunk. Otherwise exactly one chunk is read with `processNextChunk()`, and if the session is still incomplete the step returns false so the base loop can continue within the budget or the next tick starts.

When the session completes, the method copies `project` and `session.result()` into fields, computes the expected tracked hashes for `site.fullHashes()` with `computeTrackedHashesFromFullObjects(repositoryDirectory, site, backend.capturesBlockEntities())`, and calls `LvcSemanticScanResult.compare`. If the result is dirty but contains no unknown chunks, `LvcSemanticScanMismatchSampler.sample` is called with the repository, site, placement, world, expected hashes, scan result and `MISMATCH_SAMPLE_LIMIT`; the returned immutable list replaces the result through `withSamples`. The final debug line reports known, dirty, changed, added, removed and unknown counts plus block-entity read stats, furnace candidate count and sample count, and `logMismatchSamples` writes one info line per sample before returning true.

---

## 9. `result()`

```java
protected LvcSemanticScanResult result()
```

Returns `Objects.requireNonNull(result, "result")`. The base class only calls it after `step()` returns true, so the guard documents the task contract; a null value would throw inside the base execution loop and be converted into a task failure rather than returning an empty result.

---

## 10. `shouldContinueWithinTick()`

```java
protected boolean shouldContinueWithinTick()
```

Returns the negation of `waitingForServux`. The flag is only set by the Servux gate: when the current chunk's columns are not yet available, `step()` performed no work and returned false, so stopping the per-tick loop prevents a hot spin over the same chunk. On direct and command backends the flag stays false and the base loop may process multiple chunks until the 50 ms budget is exhausted.

---

## 11. `activeProject()`

```java
LvcSemanticTaskContext.ActiveProject activeProject()
```

Package-private hand-off accessor used by `LvcAuthoritativeScanSync` after the server-side scan succeeds. It returns `Objects.requireNonNull(project, "project")`, which throws if the task never initialized; callers must also ensure the task has finished successfully. The returned record is the immutable snapshot read in `init()`, so the client phase does not re-read the manifest and cannot observe a manifest changed between the two phases.

---

## 12. `scanResult()`

```java
LvcCaptureEngine.Result scanResult()
```

Package-private accessor returning `Objects.requireNonNull(scanResult, "scanResult")`. The field is assigned in the same final `step()` that builds the comparison, so it is available exactly when `result()` is. `LvcAuthoritativeScanSync` passes the value as the server side of the client/server hash comparison.

---

## 13. `furnaceXpCleanupCandidates()`

```java
public List<BlockPos> furnaceXpCleanupCandidates()
```

Delegates to `requireSession().furnaceXpCleanupCandidates()`, which returns an immutable copy of the session's visit-ordered list. The list is filled during capture whenever the flag is true and a tracked block state equals `minecraft:furnace`, `minecraft:blast_furnace` or `minecraft:smoker` (with or without properties). `LvcCheckoutWorkflow` reads it from the success callback and forwards it to the remote checkout request, so calling this before `init()` or after a failed init throws `IllegalStateException` from `requireSession`.

---

## 14. `updateProgressHud()`

```java
protected void updateProgressHud()
```

Clears `infoHudLines` and, when `session` is non-null, rebuilds two lines: the bold white display name and `StringUtils.translate("gitmatica.gui.label.lvc_project.task_chunks", session.processedChunks(), session.totalChunks())`. The guard means a task whose `init()` failed shows no progress line, and each call fully replaces the previous content instead of appending.

---

## 15. `requireSession()`

```java
private LvcCaptureSession requireSession()
```

Returns `session` or throws `IllegalStateException("LVC scan task was not initialized")`. It is the single guard used by `step`, `furnaceXpCleanupCandidates` and the Servux gate, so a missing session always produces the same actionable message. No lazy initialization happens here.

---

## 16. `requireBackend()`

```java
private LvcWorldBackend requireBackend()
```

Returns `Objects.requireNonNull(backend, "backend")`. The backend is resolved once in `init()` and never changes; `step()` uses it for the tracked-hash block-entity mode, and the Servux gate uses it to decide whether bulk requests are needed.

---

## 17. `waitForServuxChunkIfNeeded()`

```java
private boolean waitForServuxChunkIfNeeded(LvcCaptureSession currentSession)
```

For every backend except `SERVUX` it resets `waitingForServux` to false and returns true. On `SERVUX` it requires `servuxRequests` (throwing `NullPointerException` with message `servuxRequests` if initialization was inconsistent) and calls `ensureReadyForCurrentChunk` with the current session, the operation handle and the phase name `"semantic scan"`. The planner consumes completed columns, requests up to its per-call limit of new columns, and returns whether every real column overlapping the chunk has completed. The result is stored negated in `waitingForServux` and returned, so the caller can distinguish “wait” from “read”.

---

## 18. `logMismatchSamples()`

```java
private void logMismatchSamples()
```

Returns without logging when `result.samples()` is empty. Otherwise it iterates the immutable sample list and logs `"semantic scan mismatch sample: {}"` with `sample.summary()` through `LvcDiagnostics.info(handle(), ...)`. The method only emits diagnostics; it does not modify counters, samples or task state, and samples were already bounded by `MISMATCH_SAMPLE_LIMIT`.
