# LvcSemanticInitProjectTask

> **Software Detailed Documentation:** [LvcSemanticInitProjectTask_SDD.md](./LvcSemanticInitProjectTask_SDD.md)  
> **Source File:** [LvcSemanticInitProjectTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticInitProjectTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticInitProjectTask (Constructor)](#lvcsemanticinitprojecttask-constructor)
- [init](#init)
- [step](#step)
- [result](#result)
- [shouldContinueWithinTick](#shouldcontinuewithintick)
- [updateProgressHud](#updateprogresshud)
- [stop](#stop)
- [cleanupUncommittedRepository](#cleanupuncommittedrepository)
- [cleanupInterruptedInitDirectory](#cleanupinterruptedinitdirectory)
- [requireCaptureSession](#requirecapturesession)
- [requireBackend](#requirebackend)
- [waitForServuxChunkIfNeeded](#waitforservuxchunkifneeded)
- [requireStagingStore](#requirestagingstore)
- [requireRepositoryDirectory](#requirerepositorydirectory)
- [requireSite](#requiresite)
- [requirePlacement](#requireplacement)
- [See Also](#see-also)


## Usage

`LvcSemanticInitProjectTask` is the tick-scheduled job behind the Create Project action: it turns the current Litematica selection into a new Gitmatica repository, captures the selected chunks into staged LVC objects, publishes those objects, and writes the initial commit with the generated manifest. `LvcCreateProjectAction` acquires an `LvcOperationHandle`, builds the task with a `LvcTaskCallbacks<LvcProjectCreationResult>` triple, and hands it to `LvcTaskScheduling.scheduleForWorld`, so the instance always runs on the server task scheduler. The constructor only stores its dependencies; all validation (project name, repository directory, selection regions) happens in `init()`, which reports failures through the failure callback. The selection must contain at least one valid box, and the project name must resolve directly under `<gameRunDirectory>/gitmatica-projects`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticInitProjectTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `gameRunDirectory` (`Path`)  -  Game run directory whose `gitmatica-projects` subdirectory receives the new repository; non-null and fixed for the task's lifetime.
- `repositoryName` (`String`)  -  Raw project name supplied by the caller; normalized and validated inside `init()`, so a blank value becomes a generated name.
- `player` (`LvcPlayerIdentity`)  -  Author identity recorded in the initial commit.
- `world` (`Level`)  -  Level being captured; `init()` resolves the matching `LvcWorldBackend` from it.
- `selection` (`AreaSelection`)  -  Litematica selection that supplies the valid boxes and the effective origin for the site.
- `repositoryDirectory` (`Path`, `@Nullable`)  -  Resolved repository directory under `gitmatica-projects`; `null` until `init()` succeeds.
- `site` (`LvcManifest.Site`, `@Nullable`)  -  The `main` site built from the selection; `null` until `init()` succeeds.
- `placement` (`LvcSitePlacement`, `@Nullable`)  -  Dimension id and absolute origin recorded for the site; `null` until `init()` succeeds.
- `stagingStore` (`LvcChunkStagingStore`, `@Nullable`)  -  Staging area that receives captured objects before they are published into the repository's `objects/` tree.
- `captureSession` (`LvcCaptureSession`, `@Nullable`)  -  Incremental capture session driven one chunk per `step()`.
- `captureResult` (`LvcCaptureEngine.Result`, `@Nullable`)  -  Full and tracked hash maps produced when capture completes.
- `backend` (`LvcWorldBackend`, `@Nullable`)  -  Resolved world data source (`DIRECT`, `SERVUX`, or `COMMANDS`).
- `servuxRequests` (`LvcServuxBulkRequestPlanner`, `@Nullable`)  -  Servux bulk-data planner; non-null only when the backend is `SERVUX`.
- `waitingForServux` (`boolean`)  -  `true` while the bulk reply for the current chunk is still outstanding.
- `publishObjectIds` (`List<String>`)  -  Object ids from `captureResult.fullHashes().values()`, one entry per captured chunk (duplicates are possible when chunks share an object); empty until capture completes.
- `phase` (`Phase`)  -  Current pipeline phase; starts at `Phase.CAPTURE` and ends at `Phase.DONE`.
- `nextPublishIndex` (`int`)  -  Position in `publishObjectIds` of the next object to publish.
- `repositoryCreated` (`boolean`)  -  `true` once the repository directory exists; gates the abort deletion.
- `committed` (`boolean`)  -  `true` once the initial commit exists; suppresses abort cleanup.
- `commit` (`RevCommit`, `@Nullable`)  -  Initial commit returned by `initProjectFromCapture`; its name becomes the result commit id.

---

## LvcSemanticInitProjectTask (Constructor)

### Signature
```java
public LvcSemanticInitProjectTask(LvcOperationHandle handle, Path gameRunDirectory, String repositoryName,
                                      LvcPlayerIdentity player, Level world, AreaSelection selection,
                                      LvcTaskCallbacks<LvcProjectCreationResult> callbacks)
```

### Description
Creates the task, delegating to `LvcChunkedTaskBase` with the display name `"LVC Create Project"` and `releaseLockOnSuccess` set to `true`, so the operation lock is released on success, failure, or abort. The handle and callbacks are validated by the base constructor, and the five task inputs are stored after their own `Objects.requireNonNull` checks; no directory is touched here, because repository creation, name normalization, and selection validation are deferred to `init()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Handle acquired from `LvcTaskRegistry`; it identifies the operation and names the per-operation journal staging directory. |
| `gameRunDirectory` | `Path` | Game run directory containing `gitmatica-projects`; must already exist. |
| `repositoryName` | `String` | Requested project name; blank values are replaced by a generated `lvc-project-<epochMillis>` name. |
| `player` | `LvcPlayerIdentity` | Commit author used for the initial commit. |
| `world` | `Level` | Level to capture; the backend is derived from it in `init()`. |
| `selection` | `AreaSelection` | Litematica selection with at least one valid box; its effective origin becomes the site origin. |
| `callbacks` | `LvcTaskCallbacks<LvcProjectCreationResult>` | Success/failure/abort callbacks delivered on the client thread by the task base. |

### Returns
`LvcSemanticInitProjectTask` instance.

---

## init

### Signature
```java
public void init()
```

### Description
Prepares the repository and the capture pipeline. It normalizes the project name, requires at least one valid selection box, creates `<gameRunDirectory>/gitmatica-projects/<displayName>` (first deleting a directory left behind by an interrupted `INIT`), resolves the world backend, builds the `main` site and its placement, opens the staging store, creates a `LvcCaptureSession` with full-hash computation enabled, plans Servux bulk requests for the `SERVUX` backend, and writes the `INIT` journal entry in phase `capture`. Every exception is routed to `fail` and surfaces through the failure callback.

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
Advances the pipeline by one unit of work. `Phase.CAPTURE` waits for any required Servux data and captures one chunk; when capture is complete it stores `captureResult`, copies `fullHashes().values()` into `publishObjectIds`, and switches to `PUBLISH`. `Phase.PUBLISH` publishes the object at `nextPublishIndex` through `LvcChunkStagingStore.publish` and switches to `COMMIT` once the list is exhausted; `COMMIT` calls `LvcSemanticRepository.initProjectFromCapture`, stores the commit, sets `committed`, moves to `DONE`, and returns `true`.

### Parameters
None.

### Returns
`boolean`  -  `true` only after the initial commit has been written, which makes the base class complete with `result()`; `false` while any phase still has work.

---

## result

### Signature
```java
protected LvcProjectCreationResult result() throws Exception
```

### Description
Completion hook invoked by the task base after `step()` reports success. It deletes the staging directory, removes the operation journal, seeds the tracking-overlay origin for the new repository via `LvcTrackingOverlayService.seedTrackingOverlayOrigin`, and returns a `LvcProjectCreationResult` built from the repository directory and `commit.getName()`. Cleanup failures or a missing commit surface as exceptions and turn completion into a failure.

### Parameters
None.

### Returns
`LvcProjectCreationResult`  -  repository directory and commit id of the new project.

---

## shouldContinueWithinTick

### Signature
```java
protected boolean shouldContinueWithinTick()
```

### Description
Returns `!waitingForServux`, so the base class stops stepping inside the current tick while a Servux bulk reply is outstanding and resumes the pipeline on a later tick.

### Parameters
None.

### Returns
`boolean`  -  `true` when more steps may run in this tick.

---

## updateProgressHud

### Signature
```java
protected void updateProgressHud()
```

### Description
Rebuilds `infoHudLines` with the bold task name, the translated phase label (`gitmatica.gui.label.lvc_project.task_phase`), and a phase-specific counter: chunk progress (`gitmatica.gui.label.lvc_project.task_chunks`) during capture and object progress (`gitmatica.gui.label.lvc_project.task_objects`) during publish. `COMMIT` and `DONE` show only the name and the phase label.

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
Calls `super.stop()` (delivering the callback and removing the InfoHud renderer) and, when the initial commit was never written, deletes the partial repository. The cleanup runs in a `finally` block, so it happens even if the base implementation throws.

### Parameters
None.

### Returns
`void`

---

## cleanupUncommittedRepository

### Signature
```java
private void cleanupUncommittedRepository()
```

### Description
Best-effort abort cleanup. It deletes the staging directory when `stagingStore` exists and, when `repositoryCreated` is set and `repositoryDirectory` is known, deletes the operation journal and the whole repository directory. All failures are swallowed because the task is already terminating.

### Parameters
None.

### Returns
`void`

---

## cleanupInterruptedInitDirectory

### Signature
```java
private boolean cleanupInterruptedInitDirectory(Path directory) throws Exception
```

### Description
Reads the journal in `directory` and returns `true` when it records an `INIT` operation, after deleting the directory recursively so `init()` can recreate it. It returns `false` for a missing journal or a journal from any other operation, leaving that directory untouched.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `directory` | `Path` | Existing candidate repository directory; must be the directory that would be created for this project. |

### Returns
`boolean`  -  `true` when an interrupted init directory was removed and may be recreated.

---

## requireCaptureSession

### Signature
```java
private LvcCaptureSession requireCaptureSession()
```

### Description
Returns `captureSession`, failing fast with `Objects.requireNonNull` ("captureSession") if `init()` never reached capture setup.

### Parameters
None.

### Returns
`LvcCaptureSession`  -  the session created by `init()`.

---

## requireBackend

### Signature
```java
private LvcWorldBackend requireBackend()
```

### Description
Returns `backend`, failing fast with `Objects.requireNonNull` ("backend") if the backend was never resolved.

### Parameters
None.

### Returns
`LvcWorldBackend`  -  the resolved world backend.

---

## waitForServuxChunkIfNeeded

### Signature
```java
private boolean waitForServuxChunkIfNeeded(LvcCaptureSession session)
```

### Description
Gates chunk capture on Servux bulk data. Non-`SERVUX` backends clear `waitingForServux` and return `true` immediately; for `SERVUX` it requires the planner created in `init()` and calls `LvcServuxBulkRequestPlanner.ensureReadyForCurrentChunk(session, handle(), "semantic init")`, storing the inverse of the answer in `waitingForServux`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `session` | `LvcCaptureSession` | Active capture session whose current chunk needs entity data before it is captured. |

### Returns
`boolean`  -  `true` when the current chunk's Servux columns are complete, or when the backend needs none.

---

## requireStagingStore

### Signature
```java
private LvcChunkStagingStore requireStagingStore()
```

### Description
Returns `stagingStore`, failing fast with `Objects.requireNonNull` ("stagingStore") when the store was not created.

### Parameters
None.

### Returns
`LvcChunkStagingStore`  -  the staging store created by `init()`.

---

## requireRepositoryDirectory

### Signature
```java
private Path requireRepositoryDirectory()
```

### Description
Returns `repositoryDirectory`, failing fast with `Objects.requireNonNull` ("repositoryDirectory") before the directory is resolved.

### Parameters
None.

### Returns
`Path`  -  the resolved repository directory.

---

## requireSite

### Signature
```java
private LvcManifest.Site requireSite()
```

### Description
Returns `site`, failing fast with `Objects.requireNonNull` ("site") before the site is built.

### Parameters
None.

### Returns
`LvcManifest.Site`  -  the `main` site created from the selection.

---

## requirePlacement

### Signature
```java
private LvcSitePlacement requirePlacement()
```

### Description
Returns `placement`, failing fast with `Objects.requireNonNull` ("placement") before the placement is built.

### Parameters
None.

### Returns
`LvcSitePlacement`  -  the site placement created from the selection origin.

---

## See Also

- **Software Detailed Design:** [LvcSemanticInitProjectTask_SDD.md](./LvcSemanticInitProjectTask_SDD.md)
