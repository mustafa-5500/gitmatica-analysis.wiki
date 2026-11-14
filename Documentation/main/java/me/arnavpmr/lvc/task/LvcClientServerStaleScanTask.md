# LvcClientServerStaleScanTask

> **Software Detailed Documentation:** [LvcClientServerStaleScanTask_SDD.md](./LvcClientServerStaleScanTask_SDD.md)  
> **Source File:** [LvcClientServerStaleScanTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcClientServerStaleScanTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcClientServerStaleScanTask (Constructor)](#lvcclientserverstalescantask-constructor)
- [init](#init)
- [step](#step)
- [result](#result)
- [updateProgressHud](#updateprogresshud)
- [collectClientStates](#collectclientstates)
- [requireSession](#requiresession)
- [staleChunkKeys](#stalechunkkeys)
- [Result (record)](#result-record)
- [Result (Constructor)](#result-constructor)
- [clientStates](#clientstates)
- [See Also](#see-also)


## Usage

`LvcClientServerStaleScanTask` is the client half of the three-way authoritative scan. It is package-private and only [`LvcAuthoritativeScanSync`](LvcAuthoritativeScanSync.md) constructs it, after its server-side [`LvcSemanticScanTask`](LvcSemanticScanTask.md) has succeeded; the server scan result and the resolved `LvcSemanticTaskContext.ActiveProject` are passed in, and the task is scheduled on the client scheduler with [`LvcTaskScheduling.scheduleClient`](LvcTaskScheduling.md). It captures the client world's tracked hashes, diffs them against the server scan, and then reads the actual client block states only for chunks whose hashes differ, so the follow-up `LvcServerClientSyncPlanTask` can compare exact states. The client world must be in the project placement's dimension, and all of `repositoryDirectory`, `clientWorld`, `project`, `serverScan`, `callbacks` and the handle must be non-null; `repositoryDirectory` is used only in diagnostics, because every comparison input other than the live client world arrives pre-computed.

---

## Decomposition Diagram

Function-level call decomposition for `LvcClientServerStaleScanTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcClientServerStaleScanTask.java
skinparam packageStyle rectangle

rectangle "LvcClientServerStaleScanTask.java" <<FileLevel>> as file_LvcClientServerStaleScanTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcClientServerStaleScanTask {
    component "LvcClientServerStaleScanTask.java::<b>Result()</b>" <<FunctionLevel>> as m_1
    component "LvcClientServerStaleScanTask.java::<b>clientStates()</b>" <<FunctionLevel>> as m_2
    component "LvcClientServerStaleScanTask.java::<b>collectClientStates()</b>" <<FunctionLevel>> as m_3
    component "LvcClientServerStaleScanTask.java::<b>init()</b>" <<FunctionLevel>> as m_4
    component "LvcClientServerStaleScanTask.java::<b>requireSession()</b>" <<FunctionLevel>> as m_5
    component "LvcClientServerStaleScanTask.java::<b>result()</b>" <<FunctionLevel>> as m_6
    component "LvcClientServerStaleScanTask.java::<b>staleChunkKeys()</b>" <<FunctionLevel>> as m_7
    component "LvcClientServerStaleScanTask.java::<b>step()</b>" <<FunctionLevel>> as m_8
    component "LvcClientServerStaleScanTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "LvcCaptureSession()" as ext_10
cloud "LvcMinecraftWorldReader()" as ext_1
cloud "blockCount()" as ext_14
cloud "blockStateAt()" as ext_7
cloud "canReadAt()" as ext_4
cloud "chunkCount()" as ext_13
cloud "chunks()" as ext_18
cloud "clear()" as ext_21
cloud "contains()" as ext_19
cloud "debug()" as ext_11
cloud "fail()" as ext_15
cloud "getDisplayName()" as ext_22
cloud "handle()" as ext_12
cloud "isComplete()" as ext_16
cloud "key()" as ext_20
cloud "origin()" as ext_3
cloud "placement()" as ext_9
cloud "positions()" as ext_2
cloud "processNextChunk()" as ext_17
cloud "processedChunks()" as ext_23
cloud "put()" as ext_6
cloud "totalChunks()" as ext_24
cloud "validatePlacementDimension()" as ext_8
cloud "worldPos()" as ext_5

m_1 <--> m_2
m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_4 --> ext_8
m_4 --> ext_9
m_4 --> ext_10
m_4 --> ext_1
m_4 --> ext_11
m_4 --> ext_12
m_4 --> ext_13
m_4 --> ext_14
m_4 --> m_9
m_4 --> ext_15
m_8 <--> m_5
m_8 --> ext_16
m_8 --> ext_17
m_8 <--> m_6
m_8 <--> m_7
m_8 --> ext_11
m_8 --> ext_12
m_8 --> ext_18
m_8 --> ext_19
m_8 --> ext_20
m_8 --> m_3
m_8 <--> m_1
m_8 <--> m_2
m_9 --> ext_21
m_9 --> ext_22
m_9 --> ext_23
m_9 --> ext_24
m_9 --> ext_13
@enduml
```

PlantUML sources: [light theme](LvcClientServerStaleScanTask_decomposition_light.puml) · [dark theme](LvcClientServerStaleScanTask_decomposition_dark.puml)

---

## Fields

- `repositoryDirectory` (`Path`)  -  Repository root supplied for operation diagnostics; null-checked in the constructor and otherwise not read.
- `clientWorld` (`ClientLevel`)  -  Client world whose chunks supply the client-side hashes and states; null-checked in the constructor and validated against the placement dimension in `init()`.
- `project` (`LvcSemanticTaskContext.ActiveProject`)  -  Project snapshot received from the server scan; supplies the site and placement used to build `plan`.
- `serverScan` (`LvcCaptureEngine.Result`)  -  Server-side tracked hashes and unknown chunks; never mutated and compared against the client capture.
- `plan` (`LvcSiteWorkPlan`)  -  Work plan built in the constructor from `project.site()` and `project.placement()`; defines chunk order, masks and origin.
- `session` (`@Nullable LvcCaptureSession`)  -  Client capture session created by `init()`; null until that creation succeeds.
- `staleChunkKeys` (`@Nullable Set<String>`)  -  Sorted keys of chunks whose server and client tracked hashes differ; assigned after the client capture completes.
- `clientStates` (`Long2ObjectOpenHashMap<String>`)  -  Packed world position to canonical block-state string for tracked positions inside stale chunks; populated incrementally.
- `nextCollectChunkIndex` (`int`)  -  Index of the next plan chunk to inspect during state collection; also drives the HUD counter.
- `unknownClientChunks` (`int`)  -  Number of client chunks the capture session reported as unknown (unloaded/unreadable tracked positions).
- `result` (`@Nullable Result`)  -  Completed comparison result; null until the last step returns true.

---

## LvcClientServerStaleScanTask (Constructor)

### Signature
```java
LvcClientServerStaleScanTask(LvcOperationHandle handle,
                             Path repositoryDirectory,
                             ClientLevel clientWorld,
                             LvcSemanticTaskContext.ActiveProject project,
                             LvcCaptureEngine.Result serverScan,
                             LvcTaskCallbacks<Result> callbacks,
                             boolean releaseLockOnSuccess)
```

### Description
Package-private constructor. It registers the task with `LvcChunkedTaskBase` under the display name `"LVC Compare Client State"`, with the supplied `releaseLockOnSuccess` and the 50 ms `LITEMATICA_VERIFIER_BUDGET_NANOS` tick budget, then null-checks and stores `repositoryDirectory`, `clientWorld`, `project` and `serverScan` and builds the immutable `LvcSiteWorkPlan` from the project. No world access, dimension check or capture session creation happens here; those are deferred to `init()`, which the scheduler calls once before the first step.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation lease owned by the enclosing `LvcAuthoritativeScanSync` flow; non-null, enforced by the base task. |
| `repositoryDirectory` | `Path` | Repository root used in diagnostics; non-null. |
| `clientWorld` | `ClientLevel` | Client world to scan; non-null and expected in the placement dimension. |
| `project` | `LvcSemanticTaskContext.ActiveProject` | Manifest/site/placement snapshot from the completed server scan; non-null. |
| `serverScan` | `LvcCaptureEngine.Result` | Server-side tracked hashes and unknown chunks; non-null. |
| `callbacks` | `LvcTaskCallbacks<LvcClientServerStaleScanTask.Result>` | Success, failure and aborted callbacks delivered on the client thread when the task stops. |
| `releaseLockOnSuccess` | `boolean` | Whether to release the operation handle after success; the authoritative-sync flow passes `false` because later phases still own the lease. |

### Returns
`LvcClientServerStaleScanTask` instance that has not run `init()` yet.

---

## init

### Signature
```java
public void init()
```

### Description
Validates that the client world is in the project placement's dimension by calling `LvcSemanticTaskContext.validatePlacementDimension` (which throws `LvcUserActionException(WRONG_DIMENSION)` on a mismatch), then creates an `LvcCaptureSession` over the constructor-built plan with a new `LvcMinecraftWorldReader(clientWorld)`, a null object resolver, `allowUnknownChunks` true and `computeFullHashes` false. It logs the repository, site id, dimension, chunk count and tracked block count at debug level and refreshes the HUD. Any exception is caught and routed to `fail`, leaving `session` null; the scheduler then stops the task and delivers the failure callback.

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
The step has three stages. First it advances the client capture by one chunk (`processNextChunk`) while the session is incomplete and returns false if chunks remain. When the capture completes and `staleChunkKeys` is still null, it stores `clientScan.unknownChunks().size()` in `unknownClientChunks`, computes `staleChunkKeys(serverScan, clientScan)`, logs the counts and returns false — a deliberate one-tick yield before state collection. After that it walks the plan chunks from `nextCollectChunkIndex`; each chunk whose key is in `staleChunkKeys` is read by `collectClientStates`, the index advances, and the step returns false so at most one stale chunk is collected per call. When the walk ends it builds `new Result(project, serverScan, new Long2ObjectOpenHashMap<>(clientStates), staleChunkKeys.size(), unknownClientChunks)`, logs the summary and returns true.

### Parameters
None.

### Returns
`true` once the result is built; `false` while the client capture or stale-chunk state collection has remaining work, or while yielding after the hash comparison.

---

## result

### Signature
```java
protected Result result()
```

### Description
Returns `Objects.requireNonNull(result, "result")`. The base task calls it only after `step()` returned true, and the field is assigned in that final step, so a null value indicates the task contract was bypassed rather than a recoverable state.

### Parameters
None.

### Returns
`Result`  -  the completed client/server comparison, including a defensive copy of the collected states.

---

## updateProgressHud

### Signature
```java
protected void updateProgressHud()
```

### Description
Clears the HUD and adds the bold display-name line. Before the hash comparison it shows `gitmatica.gui.label.lvc_project.task_chunks` with the capture session's processed/total chunk counts; once `staleChunkKeys` exists it switches to `min(nextCollectChunkIndex, plan.chunkCount())` over `plan.chunkCount()` so the user sees stale-chunk collection progress. If `init()` failed and the session is null, only the title line is shown.

### Parameters
None.

### Returns
`void`

---

## collectClientStates

### Signature
```java
private void collectClientStates(LvcSiteWorkPlan.ChunkWork work)
```

### Description
Reads the client block states for one stale chunk. It creates a fresh `LvcMinecraftWorldReader` over `clientWorld` and iterates `LvcTrackedBlockCursor.positions(work.coordinate(), plan.origin(), work.mask(), 16, 16, 16)`. For every tracked position whose world chunk is loaded (`reader.canReadAt(tracked.worldPos())`), it stores `reader.blockStateAt(tracked.worldPos())` in `clientStates` under `tracked.blockPos().asLong()`; unreadable positions are skipped. The resulting map is therefore a sparse snapshot of only the stale chunks and only the readable tracked positions, keyed by packed world position.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `work` | `LvcSiteWorkPlan.ChunkWork` | Plan entry whose coordinate, mask and chunk key select the stale chunk to read. |

### Returns
`void`

---

## requireSession

### Signature
```java
private LvcCaptureSession requireSession()
```

### Description
Returns the initialized session or throws `IllegalStateException("LVC client stale scan task was not initialized")`. It guards the capture phase of `step()` and makes a missing `init()` produce a clear message instead of a null dereference.

### Parameters
None.

### Returns
[`LvcCaptureSession`](../capture/LvcCaptureSession.md)  -  the client-side capture session.

---

## staleChunkKeys

### Signature
```java
private static Set<String> staleChunkKeys(LvcCaptureEngine.Result serverScan, LvcCaptureEngine.Result clientScan)
```

### Description
Computes the chunk keys that need state-level comparison. It unions the key sets of both `trackedHashes()` maps into a `TreeSet`, removes every key present in either `unknownChunks()` set (an unreadable chunk cannot be compared reliably), and returns a second sorted set containing the keys whose hash values are not `Objects.equals`. A key present on only one side therefore counts as stale because the missing side yields `null`. The method only reads the two immutable results and performs no world or repository I/O.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `serverScan` | [`LvcCaptureEngine.Result`](../capture/LvcCaptureEngine.md) | Authoritative server-side hashes and unknown chunks. |
| `clientScan` | [`LvcCaptureEngine.Result`](../capture/LvcCaptureEngine.md) | Client-side hashes and unknown chunks produced by the completed session. |

### Returns
`Set<String>`  -  sorted, independent set of stale chunk keys; empty when the sides agree.

---

## Result (record)

### Signature
```java
record Result(LvcSemanticTaskContext.ActiveProject project,
              LvcCaptureEngine.Result serverScan,
              Long2ObjectOpenHashMap<String> clientStates,
              int staleChunks,
              int unknownClientChunks)
```

### Description
Package-private nested record returned to `LvcAuthoritativeScanSync`. It carries the project and server scan forward, the collected stale-chunk client states (packed world position to block-state string), the number of stale chunks and the number of unknown client chunks. The record is immutable by convention: the compact constructor replaces `clientStates` with a copy, and the explicit `clientStates()` accessor returns another copy, so callers cannot mutate the recorded map.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `project` | `LvcSemanticTaskContext.ActiveProject` | Project snapshot used for the scan; passed through unchanged. |
| `serverScan` | `LvcCaptureEngine.Result` | Server-side capture; passed through unchanged. |
| `clientStates` | `Long2ObjectOpenHashMap<String>` | Sparse client block states for stale chunks; copied by the constructor. |
| `staleChunks` | `int` | Count of stale chunk keys. |
| `unknownClientChunks` | `int` | Count of client chunks reported unknown by the capture. |

### Returns
`Result` instance.

---

## Result (Constructor)

### Signature
```java
Result
```

### Description
Compact canonical constructor for the nested record. It replaces `clientStates` with `new Long2ObjectOpenHashMap<>(clientStates)`, which throws `NullPointerException` for a null map and makes the record independent of the map passed by `step()`. The other four components are assigned directly by the compiler, and no validation is performed on their values.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `project` | `LvcSemanticTaskContext.ActiveProject` | Project snapshot; non-null by construction. |
| `serverScan` | `LvcCaptureEngine.Result` | Server scan; non-null by construction. |
| `clientStates` | `Long2ObjectOpenHashMap<String>` | Map to copy; non-null. |
| `staleChunks` | `int` | Stale chunk count; not validated. |
| `unknownClientChunks` | `int` | Unknown client chunk count; not validated. |

### Returns
`Result` instance.

---

## clientStates

### Signature
```java
public Long2ObjectOpenHashMap<String> clientStates()
```

### Description
Explicit override of the record's `clientStates` accessor. It returns `new Long2ObjectOpenHashMap<>(this.clientStates)` instead of the stored map, so each caller gets an independent copy and cannot mutate the record or affect another caller. The map keys are `BlockPos.asLong()` values of world positions; values are canonical block-state strings captured from `clientWorld`.

### Parameters
None.

### Returns
`Long2ObjectOpenHashMap<String>`  -  a new copy of the stale-chunk client states; empty when no stale chunk was readable.

---

## See Also

- **Software Detailed Design:** [LvcClientServerStaleScanTask_SDD.md](./LvcClientServerStaleScanTask_SDD.md)
