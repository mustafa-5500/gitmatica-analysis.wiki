# LvcAuthoritativeScanSync

> **Software Detailed Documentation:** [LvcAuthoritativeScanSync_SDD.md](./LvcAuthoritativeScanSync_SDD.md)  
> **Source File:** [LvcAuthoritativeScanSync.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcAuthoritativeScanSync.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcAuthoritativeScanSync (Constructor)](#lvcauthoritativescansync-constructor)
- [schedule](#schedule)
- [onServerScanComplete](#onserverscancomplete)
- [onClientStaleScanComplete](#onclientstalescancomplete)
- [finishOrScheduleSync](#finishorschedulesync)
- [Result (record)](#result-record)
- [See Also](#see-also)


## Usage

`LvcAuthoritativeScanSync` chains the three-way "start verification" preflight: a server-side scan of the commit's tracked content, a client-versus-server stale-column scan, a per-position exact sync plan, and finally a client chunk re-sync. `LvcVerifierStartWorkflow` calls `schedule(...)` with an already acquired operation handle and starts Litematica's `SchematicVerifier` only from the success callback, so the verifier never reads client chunks that are still out of date. The chain releases the `LvcTaskRegistry` lock itself exactly once, on success, failure or abort; callers must not release the handle on the paths that reach a callback.

---

## Decomposition Diagram

Function-level call decomposition for `LvcAuthoritativeScanSync.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcAuthoritativeScanSync.java
skinparam packageStyle rectangle

rectangle "LvcAuthoritativeScanSync.java" <<FileLevel>> as file_LvcAuthoritativeScanSync {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcAuthoritativeScanSync {
    component "LvcAuthoritativeScanSync.java::<b>ICompletionListener()</b>" <<FunctionLevel>> as m_1
    component "LvcAuthoritativeScanSync.java::<b>LvcAuthoritativeScanSync()</b>" <<FunctionLevel>> as m_2
    component "LvcAuthoritativeScanSync.java::<b>Result()</b>" <<FunctionLevel>> as m_3
    component "LvcAuthoritativeScanSync.java::<b>finishOrScheduleSync()</b>" <<FunctionLevel>> as m_4
    component "LvcAuthoritativeScanSync.java::<b>onClientStaleScanComplete()</b>" <<FunctionLevel>> as m_5
    component "LvcAuthoritativeScanSync.java::<b>onServerScanComplete()</b>" <<FunctionLevel>> as m_6
    component "LvcAuthoritativeScanSync.java::<b>onTaskAborted()</b>" <<FunctionLevel>> as m_7
    component "LvcAuthoritativeScanSync.java::<b>onTaskCompleted()</b>" <<FunctionLevel>> as m_8
    component "LvcAuthoritativeScanSync.java::<b>schedule()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "LvcSemanticScanTask()" as ext_17
cloud "accept()" as ext_3
cloud "activeProject()" as ext_11
cloud "changedChunks()" as ext_14
cloud "clientStates()" as ext_8
cloud "dirtyChunks()" as ext_13
cloud "info()" as ext_1
cloud "knownChunks()" as ext_12
cloud "of()" as ext_9
cloud "operationTag()" as ext_5
cloud "release()" as ext_2
cloud "run()" as ext_6
cloud "scanResult()" as ext_15
cloud "scheduleClient()" as ext_16
cloud "scheduleForWorld()" as ext_10
cloud "syncPositions()" as ext_7
cloud "warn()" as ext_4

m_1 --> m_8
m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
m_1 --> m_7
m_1 --> ext_4
m_1 --> ext_5
m_1 --> ext_6
m_4 --> ext_7
m_4 --> m_3
m_4 --> ext_8
m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> m_9
m_4 --> m_1
m_4 --> m_8
m_4 --> m_7
m_4 --> ext_4
m_4 --> ext_5
m_4 --> ext_6
m_5 --> ext_1
m_5 --> ext_8
m_5 --> ext_9
m_5 --> m_4
m_5 --> ext_10
m_6 --> ext_11
m_6 --> ext_1
m_6 --> ext_12
m_6 --> ext_13
m_6 --> ext_14
m_6 --> ext_15
m_6 --> ext_9
m_6 --> m_5
m_6 --> ext_16
m_7 --> ext_4
m_7 --> ext_5
m_7 --> ext_2
m_7 --> ext_6
m_8 --> ext_1
m_8 --> ext_2
m_8 --> ext_3
m_9 --> ext_17
m_9 --> ext_9
m_9 --> m_6
m_9 --> ext_10
@enduml
```

PlantUML sources: [light theme](LvcAuthoritativeScanSync_decomposition_light.puml) · [dark theme](LvcAuthoritativeScanSync_decomposition_dark.puml)

---

## LvcAuthoritativeScanSync (Constructor)

### Signature
```java
private LvcAuthoritativeScanSync()
```

### Description
Private no-op constructor: the class is a static orchestration helper with no instance state and is never instantiated.

### Parameters
None.

### Returns
`LvcAuthoritativeScanSync` instance.

---

## schedule

### Signature
```java
public static void schedule(LvcOperationHandle handle,
                                Path repositoryDirectory,
                                ServerLevel serverWorld,
                                ClientLevel clientWorld,
                                LvcTaskCallbacks<Result> callbacks)
```

### Description
Entry point of the chain. All five arguments are null-checked, then a `LvcSemanticScanTask` is created for the server world with `releaseLockOnSuccess` set to `false`; its success callback forwards to `onServerScanComplete` together with the task instance captured through a one-element array, while `callbacks.failure()` and `callbacks.aborted()` are passed through untouched. The task is scheduled with `LvcTaskScheduling.scheduleForWorld(serverWorld, serverTask)`, so the first phase runs on the server task scheduler.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle acquired by the caller from `LvcTaskRegistry`; the chain releases it when it ends. |
| `repositoryDirectory` | `Path` | Repository of the project being verified; forwarded to every phase for active-project resolution and diagnostics. |
| `serverWorld` | `ServerLevel` | Authoritative level whose tracked blocks are treated as truth; must already be resolved by the caller. |
| `clientWorld` | `ClientLevel` | Client level whose chunk data is compared against the server and later re-synced. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Success/failure/abort callbacks for the whole chain; success fires only after the client sync finished or was proven unnecessary. |

### Returns
`void`

---

## onServerScanComplete

### Signature
```java
private static void onServerScanComplete(LvcOperationHandle handle,
                                             Path repositoryDirectory,
                                             ServerLevel serverWorld,
                                             ClientLevel clientWorld,
                                             LvcSemanticScanTask serverTask,
                                             LvcSemanticScanResult serverResult,
                                             LvcTaskCallbacks<Result> callbacks)
```

### Description
Second phase. It reads `serverTask.activeProject()` so the client phase reuses the same manifest and placement, logs the server scan counters (`knownChunks`, `dirtyChunks`, `changedChunks`, `addedChunks`, `removedChunks`, `unknownChunks`), and starts an `LvcClientServerStaleScanTask` with the client world, the active project and `serverTask.scanResult()`. Success forwards to `onClientStaleScanComplete`; failure and abort are passed through. The new task is scheduled with `LvcTaskScheduling.scheduleClient(clientTask)` because it reads client chunks.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle for logging and eventual release. |
| `repositoryDirectory` | `Path` | Repository path used by diagnostics and by the client phase. |
| `serverWorld` | `ServerLevel` | Authoritative level, still needed by the later sync plan and sync task. |
| `clientWorld` | `ClientLevel` | Client level scanned in this phase. |
| `serverTask` | `LvcSemanticScanTask` | Completed server scan task; supplies `activeProject()` and `scanResult()`. |
| `serverResult` | `LvcSemanticScanResult` | Result of the server scan, kept for the final `Result`. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Chain callbacks, forwarded to the next phase. |

### Returns
`void`

---

## onClientStaleScanComplete

### Signature
```java
private static void onClientStaleScanComplete(LvcOperationHandle handle,
                                                  Path repositoryDirectory,
                                                  ServerLevel serverWorld,
                                                  LvcSemanticScanResult serverResult,
                                                  LvcClientServerStaleScanTask.Result staleResult,
                                                  LvcTaskCallbacks<Result> callbacks)
```

### Description
Third phase. It logs `staleChunks`, the number of candidate client positions and `unknownClientChunks`, then builds an `LvcServerClientSyncPlanTask` from the server world, the server result's `siteId()` and `staleResult.clientStates()`. That task compares the collected client states with the live server states position by position; its success forwards to `finishOrScheduleSync`, failure and abort are passed through. Scheduling uses `LvcTaskScheduling.scheduleForWorld(serverWorld, syncPlanTask)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle for logging and eventual release. |
| `repositoryDirectory` | `Path` | Repository path used by diagnostics. |
| `serverWorld` | `ServerLevel` | Authoritative level read by the sync plan. |
| `serverResult` | `LvcSemanticScanResult` | Server scan result; supplies `siteId()` and the final counters. |
| `staleResult` | `LvcClientServerStaleScanTask.Result` | Client phase result with the stale chunk count and the collected client states. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Chain callbacks, forwarded to the next phase. |

### Returns
`void`

---

## finishOrScheduleSync

### Signature
```java
private static void finishOrScheduleSync(LvcOperationHandle handle,
                                             Path repositoryDirectory,
                                             ServerLevel serverWorld,
                                             LvcSemanticScanResult serverResult,
                                             LvcClientServerStaleScanTask.Result staleResult,
                                             LvcServerClientSyncPlanTask.Result syncPlan,
                                             LvcTaskCallbacks<Result> callbacks)
```

### Description
Terminal phase. It builds the `Result` from the server scan, `staleResult.staleChunks()`, `staleResult.clientStates().size()` and `syncPositions.size()`. When `syncPositions` is empty it logs that no client sync is needed, releases the handle with `LvcTaskRegistry.release` and invokes `callbacks.success()`. Otherwise it logs the queued position count and calls `LvcAuthoritativeClientSyncTask.schedule(serverWorld, syncPositions, listener)` with an `ICompletionListener` whose `onTaskCompleted` logs, releases the handle and reports success, and whose `onTaskAborted` warns, releases the handle and runs `callbacks.aborted()`. Should `schedule` return `false` (it only does so for an empty position set), the method still releases the handle and reports success so the caller is never left holding the lock.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle released by this method or by the sync listener. |
| `repositoryDirectory` | `Path` | Repository path used by the diagnostics lines. |
| `serverWorld` | `ServerLevel` | Level the client sync task runs for. |
| `serverResult` | `LvcSemanticScanResult` | Server scan result carried into `Result`. |
| `staleResult` | `LvcClientServerStaleScanTask.Result` | Client scan result supplying the stale and candidate counts. |
| `syncPlan` | `LvcServerClientSyncPlanTask.Result` | Exact sync plan: packed positions to re-apply plus the number of checked positions. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Chain callbacks; exactly one terminal callback runs. |

### Returns
`void`

---

## Result (record)

### Signature
```java
public record Result(LvcSemanticScanResult scanResult,
                         int staleChunks,
                         int candidateClientPositions,
                         int syncedPositions,
                         int unknownClientChunks)
```

### Description
Aggregate outcome handed to the success callback. `scanResult` carries the commit-versus-server comparison (`clean()`, `dirtyChunks()`, samples and so on) and is what `LvcVerifierStartWorkflow` logs before starting the verifier; `staleChunks` is the number of chunk keys whose client tracked hash differed from the server; `candidateClientPositions` is how many client block positions were collected from those chunks; `syncedPositions` is the size of the exact sync plan — how many positions were handed to the client sync task, not a post-sync verification count; `unknownClientChunks` counts client chunks the client reader could not read.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `scanResult` | `LvcSemanticScanResult` | Server-versus-commit scan summary. |
| `staleChunks` | `int` | Chunks whose client and server tracked hashes differ. |
| `candidateClientPositions` | `int` | Client positions collected from the stale chunks. |
| `syncedPositions` | `int` | Positions selected by the exact sync plan. |
| `unknownClientChunks` | `int` | Client chunks that could not be read. |

### Returns
`Result` instance.

---

## See Also

- **Software Detailed Design:** [LvcAuthoritativeScanSync_SDD.md](./LvcAuthoritativeScanSync_SDD.md)
