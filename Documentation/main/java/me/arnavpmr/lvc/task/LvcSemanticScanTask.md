# LvcSemanticScanTask

> **Software Detailed Documentation:** [LvcSemanticScanTask_SDD.md](./LvcSemanticScanTask_SDD.md)  
> **Source File:** [LvcSemanticScanTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticScanTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticScanTask (Constructor)](#lvcsemanticscantask-constructor)
- [LvcSemanticScanTask (Constructor, collectFurnaceXpCleanupCandidates)](#lvcsemanticscantask-constructor-collectfurnacexpcleanupcandidates)
- [init](#init)
- [step](#step)
- [result](#result)
- [shouldContinueWithinTick](#shouldcontinuewithintick)
- [activeProject](#activeproject)
- [scanResult](#scanresult)
- [furnaceXpCleanupCandidates](#furnacexpcleanupcandidates)
- [updateProgressHud](#updateprogresshud)
- [requireSession](#requiresession)
- [requireBackend](#requirebackend)
- [waitForServuxChunkIfNeeded](#waitforservuxchunkifneeded)
- [logMismatchSamples](#logmismatchsamples)
- [See Also](#see-also)


## Usage

`LvcSemanticScanTask` compares the live world against the tracked chunk hashes stored in a project's manifest, producing a [`LvcSemanticScanResult`](../semantic/LvcSemanticScanResult.md) without writing any repository objects. GUI workflows create it after acquiring an `LvcOperationHandle` from [`LvcTaskRegistry`](LvcTaskRegistry.md) — checkout preflight, merge, remote verifier start and the server phase of [`LvcAuthoritativeScanSync`](LvcAuthoritativeScanSync.md) — and schedule it with [`LvcTaskScheduling`](LvcTaskScheduling.md); the scheduler calls `init()` once and then advances `step()` on the client or server tick thread. The repository must be a semantic LVC project whose active project record supplies a site with at least one tracked region, and the supplied `Level` must be in the placement's dimension. Callers must keep the callbacks alive until the task stops, and the optional `collectFurnaceXpCleanupCandidates` flag asks the task to record furnace-like positions for a later remote-checkout XP cleanup.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticScanTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `MISMATCH_SAMPLE_LIMIT` (`int`)  -  Maximum number of block-level mismatch samples attached to a dirty result; exactly `8`, passed to `LvcSemanticScanMismatchSampler.sample`.
- `repositoryDirectory` (`Path`)  -  LVC repository root supplied by the caller, null-checked in the canonical constructor and passed unchanged to every repository read.
- `world` (`Level`)  -  World being scanned (client level, server level or integrated-server level), null-checked in the canonical constructor; it supplies the dimension check and backend resolution, and mismatch samples read block states from it directly.
- `collectFurnaceXpCleanupCandidates` (`boolean`)  -  Forwarded to `LvcCaptureSession`; when true, every tracked position whose block state is furnace, blast furnace or smoker is collected.
- `project` (`@Nullable LvcSemanticTaskContext.ActiveProject`)  -  Working-tree project snapshot (manifest, site id, site, placement) assigned early in `init()`; null before that assignment.
- `session` (`@Nullable LvcCaptureSession`)  -  Chunk-by-chunk capture session over the project's work plan; null until `init()` creates it.
- `scanResult` (`@Nullable LvcCaptureEngine.Result`)  -  Completed world-side capture returned by the session, retained for the authoritative scan hand-off; null until the session completes.
- `result` (`@Nullable LvcSemanticScanResult`)  -  Final comparison produced by `step()`; null until the task finishes successfully.
- `backend` (`@Nullable LvcWorldBackend`)  -  Resolved world backend (`DIRECT`, `SERVUX` or `COMMANDS`); null until `init()` resolves it.
- `servuxRequests` (`@Nullable LvcServuxBulkRequestPlanner`)  -  Servux bulk-column planner built only when the backend is `SERVUX`; null on every other backend.
- `waitingForServux` (`boolean`)  -  True while the current chunk's Servux columns are still outstanding; makes `shouldContinueWithinTick()` end the tick instead of spinning.

---

## LvcSemanticScanTask (Constructor)

### Signature
```java
public LvcSemanticScanTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                           LvcTaskCallbacks<LvcSemanticScanResult> callbacks,
                           boolean releaseLockOnSuccess)
```

### Description
Convenience constructor that delegates to the six-argument constructor with `collectFurnaceXpCleanupCandidates` set to `false`, so ordinary scans do not pay for furnace detection. It registers the task as `"LVC Scan Changes"` through `LvcChunkedTaskBase`, using the 50 ms `LITEMATICA_VERIFIER_BUDGET_NANOS` tick budget.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation lease acquired by the caller; non-null, enforced by the base task. |
| `repositoryDirectory` | `Path` | LVC repository root; non-null. |
| `world` | `Level` | World to scan; non-null and in the placement's dimension. |
| `callbacks` | `LvcTaskCallbacks<LvcSemanticScanResult>` | Success, failure and aborted callbacks, delivered on the client thread when the task stops. |
| `releaseLockOnSuccess` | `boolean` | Whether the base task releases the operation handle after a successful result; `false` lets a caller keep the lease across a follow-up task. |

### Returns
`LvcSemanticScanTask` instance that has not run `init()` yet.

---

## LvcSemanticScanTask (Constructor, collectFurnaceXpCleanupCandidates)

### Signature
```java
public LvcSemanticScanTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                           LvcTaskCallbacks<LvcSemanticScanResult> callbacks,
                           boolean releaseLockOnSuccess,
                           boolean collectFurnaceXpCleanupCandidates)
```

### Description
Canonical constructor. It passes the display name `"LVC Scan Changes"`, the callbacks, `releaseLockOnSuccess` and the verifier-sized budget to `LvcChunkedTaskBase`, then null-checks `repositoryDirectory` and `world` with `Objects.requireNonNull` and stores the furnace flag. No world access, manifest read or scheduling happens here; the task is inert until the scheduler calls `init()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation lease; non-null. |
| `repositoryDirectory` | `Path` | LVC repository root; non-null, otherwise `NullPointerException` with message `repositoryDirectory`. |
| `world` | `Level` | World to scan; non-null, otherwise `NullPointerException` with message `world`. |
| `callbacks` | `LvcTaskCallbacks<LvcSemanticScanResult>` | Task callbacks; non-null, enforced by the base task. |
| `releaseLockOnSuccess` | `boolean` | Release the operation handle when the task succeeds. |
| `collectFurnaceXpCleanupCandidates` | `boolean` | Record furnace-like tracked positions in the capture session for the remote-checkout cleanup preflight. |

### Returns
`LvcSemanticScanTask` instance that has not run `init()` yet.

---

## init

### Signature
```java
public void init()
```

### Description
Reads the active project from the working tree with `LvcSemanticTaskContext.readActiveProject`, validates that the placement's dimension matches `world`, resolves the [`LvcWorldBackend`](../world/LvcWorldBackend.md), builds a [`LvcSiteWorkPlan`](../capture/LvcSiteWorkPlan.md) and creates the capture [`LvcCaptureSession`](../capture/LvcCaptureSession.md) with a backend-specific reader, `allowUnknownChunks` true, `computeFullHashes` false and the stored furnace flag. On a `SERVUX` backend it also builds the bulk-column request planner. It logs the site, dimension, origin, chunk count, backend capabilities, Servux column count and budget, then refreshes the InfoHud. Any exception (unreadable manifest, missing placement, wrong dimension, empty region list) is caught and routed to `fail`, which finishes the task and delivers the failure callback on the client thread; `session` stays null in that case.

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
Advances the capture one chunk per call. While the session is incomplete it first gates on Servux data (`waitForServuxChunkIfNeeded`) and returns `false` without processing when the needed columns are not ready; otherwise it calls `processNextChunk()`. Once the session is complete it snapshots `session.result()`, computes the expected tracked hashes from the manifest's full chunk objects with `LvcSemanticRepository.computeTrackedHashesFromFullObjects` (including block entities only when the backend captures them), and compares them through `LvcSemanticScanResult.compare`. A dirty result with no unknown chunks is enriched with up to `MISMATCH_SAMPLE_LIMIT` samples from `LvcSemanticScanMismatchSampler.sample`; unknown chunks suppress sampling because their content cannot be compared. It logs the counters, block-entity read statistics, furnace candidate count and sample count, logs each sample at info level, and returns `true` only when `result` is complete. Any exception propagates to the base task, which fails the operation.

### Parameters
None.

### Returns
`true` when the scan is complete and `result` is available; `false` while chunks remain or while waiting for Servux bulk data.

---

## result

### Signature
```java
protected LvcSemanticScanResult result()
```

### Description
Returns the completed comparison via `Objects.requireNonNull(result, "result")`. The base task calls it only after `step()` returned `true`, so a null result indicates a programming error rather than a recoverable state.

### Parameters
None.

### Returns
[`LvcSemanticScanResult`](../semantic/LvcSemanticScanResult.md)  -  the final scan result; never null on the success path.

---

## shouldContinueWithinTick

### Signature
```java
protected boolean shouldContinueWithinTick()
```

### Description
Returns `!waitingForServux`. While the Servux backend is still waiting for the current chunk's bulk reply, `step()` returned `false` without work, so ending the tick here prevents the base loop from spinning on the same chunk and lets the client continue receiving the reply.

### Parameters
None.

### Returns
`true` to keep executing steps within the current tick; `false` while waiting for Servux data.

---

## activeProject

### Signature
```java
LvcSemanticTaskContext.ActiveProject activeProject()
```

### Description
Package-private accessor used by [`LvcAuthoritativeScanSync`](LvcAuthoritativeScanSync.md) after a successful server-side scan; it hands the resolved project to the client stale-scan phase so that phase does not re-read the manifest. It returns `Objects.requireNonNull(project, "project")` and therefore throws `NullPointerException` if called before `init()` completed.

### Parameters
None.

### Returns
`LvcSemanticTaskContext.ActiveProject`  -  manifest, site id, site and placement read by `init()`.

---

## scanResult

### Signature
```java
LvcCaptureEngine.Result scanResult()
```

### Description
Package-private accessor that exposes the world-side capture result saved by `step()`. `LvcAuthoritativeScanSync` passes it as the server scan to the client comparison. It returns `Objects.requireNonNull(scanResult, "scanResult")`; the field is only assigned once the capture session is complete, so earlier calls throw `NullPointerException`.

### Parameters
None.

### Returns
[`LvcCaptureEngine.Result`](../capture/LvcCaptureEngine.md)  -  tracked and unknown chunk hashes captured from the server world.

---

## furnaceXpCleanupCandidates

### Signature
```java
public List<BlockPos> furnaceXpCleanupCandidates()
```

### Description
Returns the capture session's immutable copy of furnace-like tracked block positions, in the order the session visited them. The list is empty unless the six-argument constructor set `collectFurnaceXpCleanupCandidates` to true. It throws `IllegalStateException("LVC scan task was not initialized")` when called before `init()` created the session.

### Parameters
None.

### Returns
`List<BlockPos>`  -  immutable snapshot of collected furnace positions; empty when collection was not requested.

---

## updateProgressHud

### Signature
```java
protected void updateProgressHud()
```

### Description
Clears the task's InfoHud lines and, once the session exists, adds a bold title line built from `getDisplayName()` and a translated chunk-progress line using `gitmatica.gui.label.lvc_project.task_chunks` with `processedChunks()` and `totalChunks()`. Before initialization it leaves only an empty line list, so a failed `init()` does not show a stale progress row.

### Parameters
None.

### Returns
`void`

---

## requireSession

### Signature
```java
private LvcCaptureSession requireSession()
```

### Description
Returns the initialized capture session or throws `IllegalStateException("LVC scan task was not initialized")`. It is called by `step`, `furnaceXpCleanupCandidates` and `waitForServuxChunkIfNeeded` to turn an initialization failure into a clear error instead of a null dereference.

### Parameters
None.

### Returns
[`LvcCaptureSession`](../capture/LvcCaptureSession.md)  -  the session created by `init()`.

---

## requireBackend

### Signature
```java
private LvcWorldBackend requireBackend()
```

### Description
Returns the resolved backend via `Objects.requireNonNull(backend, "backend")`. A missing backend means `init()` did not complete; callers in `step`, `init` diagnostics and the Servux gate assume it has been resolved.

### Parameters
None.

### Returns
[`LvcWorldBackend`](../world/LvcWorldBackend.md)  -  the backend selected for the scan.

---

## waitForServuxChunkIfNeeded

### Signature
```java
private boolean waitForServuxChunkIfNeeded(LvcCaptureSession currentSession)
```

### Description
Non-Servux backends clear `waitingForServux` and return `true` immediately, so reading can proceed. On `SERVUX` it requires the planner, calls `ensureReadyForCurrentChunk(currentSession, handle(), "semantic scan")`, stores the negated readiness in `waitingForServux` and returns readiness. The planner consumes completed columns and requests more (bounded per call) as a side effect, so a `false` result means “try again on a later tick”, not a failure.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentSession` | [`LvcCaptureSession`](../capture/LvcCaptureSession.md) | Session whose current chunk defines the required Servux columns; must not be complete. |

### Returns
`true` when the current chunk's real columns have all completed (or the backend does not need Servux); `false` while waiting.

---

## logMismatchSamples

### Signature
```java
private void logMismatchSamples()
```

### Description
Returns immediately when `result.samples()` is empty; otherwise logs one info line per sample through `LvcDiagnostics.info(handle(), "semantic scan mismatch sample: {}", sample.summary())`. It only reports diagnostics and does not mutate the result or change task state.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcSemanticScanTask_SDD.md](./LvcSemanticScanTask_SDD.md)
