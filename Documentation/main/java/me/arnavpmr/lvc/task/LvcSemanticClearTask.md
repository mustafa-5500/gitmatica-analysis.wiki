# LvcSemanticClearTask

> **Software Detailed Documentation:** [LvcSemanticClearTask_SDD.md](./LvcSemanticClearTask_SDD.md)  
> **Source File:** [LvcSemanticClearTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticClearTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticClearTask (Constructor)](#lvcsemanticcleartask-constructor)
- [init](#init)
- [executionDeadlineNanos](#executiondeadlinenanos)
- [shouldContinueWithinTick](#shouldcontinuewithintick)
- [step](#step)
- [result](#result)
- [updateProgressHud](#updateprogresshud)
- [writeJournalIfNeeded](#writejournalifneeded)
- [readChunk](#readchunk)
- [requireRestoreEngine](#requirerestoreengine)
- [See Also](#see-also)


## Usage

`LvcSemanticClearTask` clears the tracked blocks of the active semantic LVC site out of the world, driving an [`LvcSemanticRestoreEngine`](LvcSemanticRestoreEngine.md) configured with `LvcSemanticRestoreEngine.Options.clear()` (target mode `CLEAR`, no block-entity-only restore, no stored-entity restore) and reporting the outcome as an [`LvcSemanticWorldClearResult`](../semantic/LvcSemanticWorldClearResult.md). `LvcAreaWorkflow.scheduleClear` constructs it from the handle reserved by `LvcOperationCoordinator`, the project's repository directory, and the server-authoritative world resolved by `LvcWorldAccess`, then schedules it with `LvcTaskScheduling.scheduleForWorld`; the inherited `LvcChunkedTaskBase.execute` loop then calls [`step`](#step) repeatedly across tick windows. Callers must pass a `ServerLevel`: `init()` fails the task with `LvcUserActionException.Reason.NO_AUTHORITATIVE_WORLD` for a client-only world, and also fails when the directory is not a semantic project, the site has no tracked regions, or the saved placement belongs to another dimension. The task never reads or writes Git history — it only reads chunk objects from the repository and writes the operation journal and refresh marker.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticClearTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticClearTask.java
skinparam packageStyle rectangle

rectangle "LvcSemanticClearTask.java" <<FileLevel>> as file_LvcSemanticClearTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticClearTask {
    component "LvcSemanticClearTask.java::<b>LvcSemanticClearTask()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticClearTask.java::<b>executionDeadlineNanos()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticClearTask.java::<b>init()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticClearTask.java::<b>readChunk()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticClearTask.java::<b>requireRestoreEngine()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticClearTask.java::<b>result()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticClearTask.java::<b>shouldContinueWithinTick()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticClearTask.java::<b>step()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticClearTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticClearTask.java::<b>writeJournalIfNeeded()</b>" <<FunctionLevel>> as m_10
  }
}

cloud "LvcSemanticRestoreEngine()" as ext_7
cloud "LvcSemanticWorldClearResult()" as ext_16
cloud "LvcUserActionException()" as ext_2
cloud "changedChunks()" as ext_20
cloud "clear()" as ext_10
cloud "clearedEntities()" as ext_19
cloud "currentProgress()" as ext_27
cloud "currentTotal()" as ext_28
cloud "debug()" as ext_11
cloud "decode()" as ext_14
cloud "delete()" as ext_22
cloud "fail()" as ext_13
cloud "fromList()" as ext_8
cloud "getDisplayName()" as ext_25
cloud "handle()" as ext_12
cloud "origin()" as ext_9
cloud "phaseLabel()" as ext_26
cloud "placement()" as ext_5
cloud "processNextStep()" as ext_24
cloud "readActiveProject()" as ext_3
cloud "readObject()" as ext_15
cloud "regionCount()" as ext_18
cloud "restoredBlocks()" as ext_17
cloud "serverTickAwareDeadlineNanos()" as ext_1
cloud "shouldYieldAfterStep()" as ext_23
cloud "site()" as ext_6
cloud "validatePlacementDimension()" as ext_4
cloud "write()" as ext_21

m_2 --> ext_1
m_2 <--> m_2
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
m_3 --> m_9
m_3 --> ext_13
m_4 --> ext_14
m_4 --> ext_15
m_6 <--> m_5
m_6 --> ext_16
m_6 --> ext_17
m_6 --> ext_11
m_6 --> ext_12
m_6 --> ext_18
m_6 --> ext_19
m_6 --> ext_20
m_6 --> ext_21
m_6 --> ext_22
m_7 --> ext_23
m_8 <--> m_5
m_8 --> ext_24
m_9 --> ext_10
m_9 --> ext_25
m_9 --> ext_26
m_9 --> ext_27
m_9 --> ext_28
m_9 --> ext_17
m_10 --> ext_21
@enduml
```

PlantUML sources: [light theme](LvcSemanticClearTask_decomposition_light.puml) · [dark theme](LvcSemanticClearTask_decomposition_dark.puml)

---

## Fields

- `repositoryDirectory` (`Path`)  -  Root directory of the LVC project. Used by [`readChunk`](#readchunk) to load chunk objects and by [`writeJournalIfNeeded`](#writejournalifneeded) and [`result`](#result) for the journal and refresh marker. Final and null-checked in the constructor.
- `world` (`Level`)  -  World the clear mutates. Held as `Level` so the task compiles against the generic API, but [`init`](#init) casts it to `ServerLevel` and fails if the cast does not apply. Final.
- `restoreEngine` (`@Nullable LvcSemanticRestoreEngine`)  -  Engine created by [`init`](#init) from the active site, the placement origin, and the site's chunk references. `null` before initialization and after a failed `init()`, non-null for the rest of a successful run.
- `regionCount` (`int`)  -  Number of tracked sub-regions in the site, captured by [`init`](#init) and copied into the result. `0` until initialization succeeds.
- `journalWritten` (`boolean`)  -  One-shot guard set by [`writeJournalIfNeeded`](#writejournalifneeded) after the `CLEAR` journal entry is written, so the journal records only the first world mutation of the task.
- `complete` (`boolean`)  -  Latch set when `LvcSemanticRestoreEngine.processNextStep()` first returns `true`. Once set, [`step`](#step) returns `true` without advancing the engine again.

---

## LvcSemanticClearTask (Constructor)

### Signature
```java
public LvcSemanticClearTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                            LvcTaskCallbacks<LvcSemanticWorldClearResult> callbacks)
```

### Description
Delegates to `LvcChunkedTaskBase` with the display name `"LVC Clear Area"`, `releaseLockOnSuccess = true`, and the `LITEMATICA_DIRECT_PASTE_BUDGET_NANOS` (60 ms) per-tick budget, so the operation lock is released as soon as a successful run stops. Stores the repository directory and world after `Objects.requireNonNull`, and performs no other validation: the world type, repository layout, and placement dimension are checked in [`init`](#init).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Handle previously reserved through `LvcTaskRegistry`; forwarded to the base class for diagnostics and later release. |
| `repositoryDirectory` | `Path` | Root of the LVC repository whose chunk objects are read; must not be `null`. |
| `world` | `Level` | World to clear; must be a `ServerLevel` by the time `init()` runs. |
| `callbacks` | `LvcTaskCallbacks<LvcSemanticWorldClearResult>` | Success, failure, and aborted sinks; the success consumer receives the `LvcSemanticWorldClearResult`. |

### Returns
`LvcSemanticClearTask` instance.

---

## init

### Signature
```java
public void init()
```

### Description
Validates the runtime environment and builds the restore engine. It requires a `ServerLevel`, loads the active project with `LvcSemanticTaskContext.readActiveProject` (which rejects non-semantic repositories and sites without tracked regions), checks the saved placement dimension against the world, snapshots `site.fullHashes()` entries and the region count, and constructs the engine with [`readChunk`](#readchunk) as its chunk reader, [`writeJournalIfNeeded`](#writejournalifneeded) as its mutation callback, a no-op position callback, and `Options.clear()`. Every exception — including `LvcUserActionException` and `IOException` from the context — is caught and passed to `fail(Exception)`, which finishes the task so the failure callback is delivered from `stop()`; the debug log and HUD refresh only run on success.

### Parameters
None.

### Returns
`void`

---

## executionDeadlineNanos

### Signature
```java
protected long executionDeadlineNanos()
```

### Description
Returns `serverTickAwareDeadlineNanos(serverWorld, LITEMATICA_DIRECT_PASTE_BUDGET_NANOS)`, i.e. `now + max(0, 60 ms - the duration of the server's most recent tick)`, so the clear never consumes more than a 60 ms share of a server tick. If the stored world is somehow not a `ServerLevel`, it falls back to the superclass budget of 25 ms.

### Parameters
None.

### Returns
`long` — absolute deadline on the `Util.getNanos()` clock, recomputed for every tick window.

---

## shouldContinueWithinTick

### Signature
```java
protected boolean shouldContinueWithinTick()
```

### Description
Allows the inherited `execute` loop to run further [`step`](#step) calls in the same tick unless the restore engine has raised its yield flag. The method is the task's opt-out hook: the loop still stops at the per-tick deadline, and this only decides whether it may continue past the current step. `LvcSemanticRestoreEngine` currently only clears `yieldAfterStep` (at the start of `processNextStep`) and never sets it, so with an initialized engine the method returns `true`; before initialization the field is `null` and it also returns `true`.

### Parameters
None.

### Returns
`boolean` — `true` when another `step()` may run within the current tick.

---

## step

### Signature
```java
protected boolean step() throws Exception
```

### Description
Advances `LvcSemanticRestoreEngine.processNextStep()` by exactly one step while `complete` is `false`, stores the returned completion flag in `complete`, and returns it. A finished task returns `true` on later calls without touching the engine, so the `execute` loop terminates deterministically on re-entry. Exceptions from the engine propagate out of `step` and are converted into `fail(Exception)` by `LvcChunkedTaskBase.execute`.

### Parameters
None.

### Returns
`boolean` — `true` when the engine reports that the clear is finished.

---

## result

### Signature
```java
protected LvcSemanticWorldClearResult result() throws Exception
```

### Description
Builds the result from the captured `regionCount` and `engine.restoredBlocks()` (the engine's counter of blocks actually cleared in `CLEAR` mode), and logs it together with the engine's cleared-entity and changed-chunk counters. It then writes the refresh marker with reason `"clear"` via [`LvcRefreshMarker`](LvcRefreshMarker.md) and deletes the operation journal via [`LvcOperationJournal`](LvcOperationJournal.md), so a marker/journal failure fails the task instead of reporting a partially recorded completion.

### Parameters
None.

### Returns
`LvcSemanticWorldClearResult` — region count plus the number of cleared blocks. Throws `IOException` if the refresh marker cannot be written or the journal cannot be deleted.

---

## updateProgressHud

### Signature
```java
protected void updateProgressHud()
```

### Description
Rebuilds the inherited `infoHudLines`. When `restoreEngine` is `null` the list is left empty; otherwise it holds the bold-white display name, the translated phase label (`gitmatica.gui.label.lvc_project.task_phase`), the translated chunk progress (`gitmatica.gui.label.lvc_project.task_chunks` with `currentProgress()` and `currentTotal()`), and the literal line `"Cleared blocks: " + restoredBlocks()`. Called at the end of [`init`](#init) and after every tick window by `LvcChunkedTaskBase.execute`.

### Parameters
None.

### Returns
`void`

---

## writeJournalIfNeeded

### Signature
```java
private void writeJournalIfNeeded() throws IOException
```

### Description
The mutation callback handed to the restore engine; the engine invokes it immediately before its first world mutation. The first call writes an [`LvcOperationJournal`](LvcOperationJournal.md) entry with `LvcOperationJournal.Operation.CLEAR`, no target commit, and phase `"clear"`, then sets `journalWritten`; subsequent calls do nothing. An `IOException` from the journal write aborts the engine step and therefore fails the task, keeping the "journal before mutation" ordering intact.

### Parameters
None.

### Returns
`void` — throws `IOException` if the journal entry cannot be persisted.

---

## readChunk

### Signature
```java
private LvcChunk readChunk(String objectId) throws IOException
```

### Description
The engine's `ChunkReader`: reads the raw object bytes with `LvcChunkStore.readObject(repositoryDirectory, objectId)` and decodes them with `LvcChunkCodec.decode`. A missing object file or a malformed payload throws `IOException`, which fails the task instead of silently clearing fewer blocks.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `objectId` | `String` | Chunk object id from the site's `fullHashes()` values (form `sha256:<hex>`); must name an object already present in this repository. |

### Returns
[`LvcChunk`](../model/LvcChunk.md) — the decoded chunk payload.

---

## requireRestoreEngine

### Signature
```java
private LvcSemanticRestoreEngine requireRestoreEngine()
```

### Description
Returns the initialized engine, or throws `IllegalStateException("LVC clear task was not initialized")` when `init()` failed before assigning the field. Used by [`step`](#step) and [`result`](#result) so the normal path needs no null checks.

### Parameters
None.

### Returns
[`LvcSemanticRestoreEngine`](LvcSemanticRestoreEngine.md) — the non-null engine.

---

## See Also

- **Software Detailed Design:** [LvcSemanticClearTask_SDD.md](./LvcSemanticClearTask_SDD.md)
