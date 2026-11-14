# LvcSemanticCommitTask

> **Software Detailed Documentation:** [LvcSemanticCommitTask_SDD.md](./LvcSemanticCommitTask_SDD.md)  
> **Source File:** [LvcSemanticCommitTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticCommitTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticCommitTask (Constructor)](#lvcsemanticcommittask-constructor)
- [init](#init)
- [step](#step)
- [result](#result)
- [shouldContinueWithinTick](#shouldcontinuewithintick)
- [updateProgressHud](#updateprogresshud)
- [stop](#stop)
- [commitCapture](#commitcapture)
- [requireCaptureSession](#requirecapturesession)
- [requireBackend](#requirebackend)
- [waitForServuxChunkIfNeeded](#waitforservuxchunkifneeded)
- [logLossyBlockEntityCapture](#loglossyblockentitycapture)
- [requireStagingStore](#requirestagingstore)
- [logSaveVersionMismatchSamples](#logsaveversionmismatchsamples)
- [captureSite](#capturesite)
- [Mode (enum)](#mode-enum)
- [Mode (Constructor)](#mode-constructor)
- [Phase (enum)](#phase-enum)
- [Phase (Constructor)](#phase-constructor)
- [Result (record)](#result-record)
- [See Also](#see-also)


## Usage

`LvcSemanticCommitTask` is the tick-scheduled "capture the world and commit it" task behind LVC Save Version and LVC Update Areas. `LvcVersionWorkflow` constructs it with `Mode.SAVE_VERSION` and an empty region list for a normal save, or with `Mode.UPDATE_AREAS` and the regions produced by `LvcProjectSelectionStorage.createRegionsFromSelection` when the user redefines the project areas. The caller must pass a semantic repository (one containing `lvc.json`), a world in the site's dimension and an authoritative placement loaded in Litematica; the task then captures every tracked chunk, publishes the staged chunk objects and writes the Git commit. A `Result` with a `null` `commit()` means "nothing to commit", which both modes report instead of failing.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticCommitTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `MISMATCH_SAMPLE_LIMIT` (`int`)  -  Constant `8`, the maximum number of save-version mismatch samples logged.
- `repositoryDirectory` (`Path`)  -  Semantic repository working tree; non-null, asserted in the constructor.
- `world` (`Level`)  -  World to capture; must match the placement dimension and be readable by the resolved backend.
- `player` (`LvcPlayerIdentity`)  -  Commit author identity (name and UUID) stored in the Git commit; non-null.
- `message` (`String`)  -  Commit message supplied by the GUI; non-null, and `LvcSemanticRepository` rejects a blank message.
- `mode` (`Mode`)  -  Save-version or update-areas behavior; non-null, and also supplies the display name.
- `updatedRegions` (`List<LvcManifest.Region>`)  -  Immutable per-call region list; only used by `Mode.UPDATE_AREAS`.
- `project` (`@Nullable LvcSemanticTaskContext.ActiveProject`)  -  Manifest, site id, site and placement read in `init`.
- `captureSite` (`@Nullable LvcManifest.Site`)  -  Site being captured: the project site, or `site.withRegions(updatedRegions)` for update-areas.
- `stagingStore` (`@Nullable LvcChunkStagingStore`)  -  Staging area under `LvcOperationJournal.stagingDirectory`; created in `init`, cleaned in `result`/`stop`.
- `captureSession` (`@Nullable LvcCaptureSession`)  -  Incremental per-chunk capture state machine.
- `captureResult` (`@Nullable LvcCaptureEngine.Result`)  -  Complete full-hash/tracked-hash/unknown-chunk result of the capture.
- `backend` (`@Nullable LvcWorldBackend`)  -  Resolved world access mode: `DIRECT`, `SERVUX` or `COMMANDS`.
- `servuxRequests` (`@Nullable LvcServuxBulkRequestPlanner`)  -  Per-column bulk-data planner, non-null only for the `SERVUX` backend.
- `waitingForServux` (`boolean`)  -  Set while the current chunk waits for its Servux columns; makes the task yield the tick.
- `publishObjectIds` (`List<String>`)  -  Object ids to copy from staging into the repository, filled after capture.
- `phase` (`Phase`)  -  Current phase, initially `CAPTURE`.
- `nextPublishIndex` (`int`)  -  Index of the next object to publish; also the publish progress counter.
- `journalWritten` (`boolean`)  -  Set after the `"capture"` journal is written in `init`.
- `cleanupStagingOnStop` (`boolean`)  -  Initially `true`; cleared by `result` so `stop` only cleans up after a failure or abort.
- `commit` (`@Nullable RevCommit`)  -  Commit produced by `commitCapture`; `null` when nothing was committed.

---

## LvcSemanticCommitTask (Constructor)

### Signature
```java
public LvcSemanticCommitTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                 LvcPlayerIdentity player, String message, Mode mode,
                                 List<LvcManifest.Region> updatedRegions, LvcTaskCallbacks<Result> callbacks)
```

### Description
Calls `super(handle, mode.displayName, callbacks, true)`, so the HUD name comes from the mode and the operation lock is released on success, then stores the inputs and defensively copies `updatedRegions` with `List.copyOf`. All object arguments are checked with `Objects.requireNonNull`; no I/O, validation of the message or world access happens here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle forwarded to the base task for diagnostics, lock release and callbacks. |
| `repositoryDirectory` | `Path` | Semantic repository working tree; non-null. |
| `world` | `Level` | World to capture; must be in the placement's dimension. |
| `player` | `LvcPlayerIdentity` | Commit author; non-null and valid by its own constructor. |
| `message` | `String` | Commit message; non-null, must be non-blank by the time the repository commit runs. |
| `mode` | `LvcSemanticCommitTask.Mode` | `SAVE_VERSION` or `UPDATE_AREAS`; also selects the display name and journal operation. |
| `updatedRegions` | `List<LvcManifest.Region>` | New region list for `UPDATE_AREAS`; ignored for `SAVE_VERSION`; copied defensively. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Success, failure and abort callbacks delivered on the client executor. |

### Returns
`LvcSemanticCommitTask` instance.

---

## init

### Signature
```java
public void init()
```

### Description
Reads the active project with `LvcSemanticTaskContext.readActiveProject` (which requires `lvc.json`, a loaded placement and at least one tracked region), validates the placement dimension, and selects the capture site (`site.withRegions(updatedRegions)` for `UPDATE_AREAS`, the unchanged site otherwise). It resolves the world backend, creates a `LvcChunkStagingStore` rooted at `LvcOperationJournal.stagingDirectory(repositoryDirectory, handle())`, builds the `LvcSiteWorkPlan`, and opens an `LvcCaptureSession` that resolves object ids through `stagingStore::writeObject` with `allowUnknownChunks = false` and `computeFullHashes = true`, so every unreadable tracked position aborts the capture. For the `SERVUX` backend it also creates a `LvcServuxBulkRequestPlanner` and asks the reader for fresh bulk replies; finally it writes the operation journal with phase `"capture"` and logs the site, backend capability flags and column count. Any exception is routed to `fail`.

### Parameters
None.

### Returns
`void`

---

## step

### Signature
```java
protected boolean step() throws Exception
```

### Description
Runs the capture, publish and commit state machine. In `CAPTURE`, an incomplete session first calls `waitForServuxChunkIfNeeded` (returning `false` while waiting) and then processes exactly one chunk, returning `false`; when the session is complete it stores `captureResult`, logs capture statistics and lossy-capture warnings, and for `SAVE_VERSION` logs mismatch samples and short-circuits to `DONE` when `saveVersionHasNoCommitChanges` reports no tracked difference and a clean tree. Otherwise it fills `publishObjectIds` from the full hashes and moves to `PUBLISH`. `PUBLISH` copies one staged object per call with `stagingStore.publish`, returning `false`, and advances to `COMMIT` when the index is exhausted. `COMMIT` produces the commit with `commitCapture`, moves to `DONE` and returns `true`. Any other phase returns `true`.

### Parameters
None.

### Returns
`boolean`  -  `true` only when the commit is written (or the save was a no-op) and the task can complete.

---

## result

### Signature
```java
protected Result result() throws Exception
```

### Description
Cleans the staging directory, deletes the operation journal, clears `cleanupStagingOnStop` so `stop` does not repeat the cleanup, and returns `new Result(commit, captureSite().regions().size(), requireBackend().lossy())`. `commit` stays `null` for a save-version no-op; `lossyCapture` mirrors the backend (`true` only for `COMMANDS`).

### Parameters
None.

### Returns
`Result`  -  commit (nullable), final region count and lossiness flag.

---

## shouldContinueWithinTick

### Signature
```java
protected boolean shouldContinueWithinTick()
```

### Description
Returns `!waitingForServux`, so a `SERVUX` capture yields the rest of the tick while it waits for bulk chunk data and does not spin on an empty queue. Direct and command backends always allow another step.

### Parameters
None.

### Returns
`boolean`  -  `true` unless the task is waiting for a Servux reply.

---

## updateProgressHud

### Signature
```java
protected void updateProgressHud()
```

### Description
Rebuilds `infoHudLines`: the display name in white bold, the translated phase label (`gitmatica.gui.label.lvc_project.task_phase`), then a translated chunk counter (`processedChunks()`/`totalChunks()`) during `CAPTURE`, or an object counter (`nextPublishIndex`/`publishObjectIds.size()`) during `PUBLISH` under the `gitmatica.gui.label.lvc_project.task_objects` key. `COMMIT` and `DONE` show only the first two lines.

### Parameters
None.

### Returns
`void`

---

## stop

### Signature
```java
public void stop()
```

### Description
Calls `super.stop()` first, which schedules the callback on the client executor and releases the operation lock there; then, only while `cleanupStagingOnStop` is still set and a staging store exists, it deletes the staging directory and the journal. Cleanup exceptions are deliberately swallowed after `super.stop()`, so a failure while cleaning up cannot mask the real failure or abort; on success `result` has already cleaned and disabled this path.

### Parameters
None.

### Returns
`void`

---

## commitCapture

### Signature
```java
@Nullable private RevCommit commitCapture() throws Exception
```

### Description
Dispatches on `mode`: `UPDATE_AREAS` calls `LvcSemanticRepository.updateSiteAreasFromCapture` with the project manifest, site id, the new region list and the capture, while `SAVE_VERSION` calls `commitSiteFromCapture` with the project manifest, site id and capture. Both write the versioned manifest/hash index, prune changed objects, commit the semantic files and return a `CommitResult` whose `commit()` may be `null` when there was nothing to commit. A blank `message` is rejected inside the repository with `IllegalArgumentException`.

### Parameters
None.

### Returns
`@Nullable RevCommit`  -  the new commit, or `null` for an empty commit.

---

## requireCaptureSession

### Signature
```java
private LvcCaptureSession requireCaptureSession()
```

### Description
`Objects.requireNonNull(captureSession, "captureSession")`; only meaningful after a successful `init`.

### Parameters
None.

### Returns
`LvcCaptureSession`  -  the non-null capture session.

---

## requireBackend

### Signature
```java
private LvcWorldBackend requireBackend()
```

### Description
`Objects.requireNonNull(backend, "backend")`, guarding the backend resolved in `init`.

### Parameters
None.

### Returns
`LvcWorldBackend`  -  the non-null backend.

---

## waitForServuxChunkIfNeeded

### Signature
```java
private boolean waitForServuxChunkIfNeeded(LvcCaptureSession session)
```

### Description
Returns `true` immediately for non-`SERVUX` backends after clearing `waitingForServux`. For `SERVUX` it calls `servuxRequests.ensureReadyForCurrentChunk(session, handle(), "semantic commit")`, stores the negation in `waitingForServux` and returns the readiness flag; the capture step therefore re-checks the same chunk until all real columns covering it have completed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `session` | `LvcCaptureSession` | Incomplete capture session whose `currentChunkWork()` is being awaited. |

### Returns
`boolean`  -  `true` when the current chunk's Servux data is ready (or the backend is not Servux).

---

## logLossyBlockEntityCapture

### Signature
```java
private void logLossyBlockEntityCapture(LvcCaptureSession session) throws Exception
```

### Description
No-op when the backend captures block entities (`DIRECT` and `SERVUX`). For `COMMANDS` it counts the block-entity records already stored in the current repository objects with `LvcSemanticRepository.countBlockEntityRecords` and logs at info level when the previous count is non-zero  -  warning that the lossy capture will drop those payloads  -  otherwise at debug level. It reads repository objects, not the world, and never changes capture state.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `session` | `LvcCaptureSession` | Completed capture session supplying the new block-entity/read-attempt counters. |

### Returns
`void`

---

## requireStagingStore

### Signature
```java
private LvcChunkStagingStore requireStagingStore()
```

### Description
`Objects.requireNonNull(stagingStore, "stagingStore")`, guarding the staging store created in `init`.

### Parameters
None.

### Returns
`LvcChunkStagingStore`  -  the non-null staging store.

---

## logSaveVersionMismatchSamples

### Signature
```java
private void logSaveVersionMismatchSamples(LvcCaptureEngine.Result capture) throws Exception
```

### Description
Diagnostics for a save-version capture that differs from the committed site. It computes the expected tracked hashes from the repository's full objects (`computeTrackedHashesFromFullObjects`), compares them with the capture through `LvcSemanticScanResult.compare`, and returns without logging when the scan is clean or contains unknown chunks. Otherwise it samples up to `MISMATCH_SAMPLE_LIMIT` mismatches with `LvcSemanticScanMismatchSampler.sample` and logs one info line with changed/added/removed counts followed by each sample's `summary()`. It does not affect the commit decision, which is taken separately by `saveVersionHasNoCommitChanges`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `capture` | `LvcCaptureEngine.Result` | Completed capture whose tracked hashes are compared. |

### Returns
`void`

---

## captureSite

### Signature
```java
private LvcManifest.Site captureSite()
```

### Description
`Objects.requireNonNull(captureSite, "captureSite")`, guarding the site selected in `init`; used by the diagnostics helpers and by `result` for the region count.

### Parameters
None.

### Returns
`LvcManifest.Site`  -  the site being captured.

---

## Mode (enum)

### Signature
```java
public enum Mode
```

### Description
Selects the repository operation. `SAVE_VERSION("LVC Save Version", LvcOperationJournal.Operation.SAVE)` captures the current regions and commits a new version, with the no-op check enabled; `UPDATE_AREAS("LVC Update Areas", LvcOperationJournal.Operation.UPDATE_AREAS)` captures the site with the supplied `updatedRegions`, always attempts a commit and records the `UPDATE_AREAS` journal operation. Each constant stores a `displayName` used as the task/HUD name and a `journalOperation` used for the journal.

### Parameters
None.

### Returns
`Mode`  -  the mode enum.

---

## Mode (Constructor)

### Signature
```java
Mode(String displayName, LvcOperationJournal.Operation journalOperation)
```

### Description
Enum constructor (implicitly private) that stores the constant's display name and journal operation; called only by the two constant declarations.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `displayName` | `String` | HUD and logging name, `"LVC Save Version"` or `"LVC Update Areas"`. |
| `journalOperation` | `LvcOperationJournal.Operation` | Journal operation, `SAVE` or `UPDATE_AREAS`. |

### Returns
`Mode` instance.

---

## Phase (enum)

### Signature
```java
private enum Phase
```

### Description
Internal progress phases. `CAPTURE("capture subchunks")`, `PUBLISH("publish objects")`, `COMMIT("write commit")` and `DONE("done")` each carry the unlocalized `label` that `updateProgressHud` passes through `gitmatica.gui.label.lvc_project.task_phase`. The enum controls the `step` state machine and the HUD.

### Parameters
None.

### Returns
`Phase`  -  the private phase enum.

---

## Phase (Constructor)

### Signature
```java
Phase(String label)
```

### Description
Enum constructor (implicitly private) that stores the phase label; called only by the four constant declarations.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `label` | `String` | Unlocalized phase label shown in the HUD. |

### Returns
`Phase` instance.

---

## Result (record)

### Signature
```java
public record Result(@Nullable RevCommit commit, int regionCount, boolean lossyCapture)
```

### Description
Success payload delivered to the GUI. A `null` `commit` is the documented "nothing to commit" signal (save-version no-op, or an empty update-areas commit); `regionCount` is the number of regions in the captured site after the operation, and `lossyCapture` is the backend's `lossy()` flag, which the update-areas workflow uses to show the command-backend warning.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `@Nullable RevCommit` | The new commit, or `null` when nothing changed. |
| `regionCount` | `int` | Regions in the captured site. |
| `lossyCapture` | `boolean` | `true` when the capture backend cannot read block entities/entities (commands backend). |

### Returns
`Result` instance.

---

## See Also

- **Software Detailed Design:** [LvcSemanticCommitTask_SDD.md](./LvcSemanticCommitTask_SDD.md)
