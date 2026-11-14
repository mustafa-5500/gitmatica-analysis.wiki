# LvcAuthoritativeScanSync — Software Detailed Design

> **API Documentation:** [LvcAuthoritativeScanSync.md](./LvcAuthoritativeScanSync.md)  
> **Source File:** [LvcAuthoritativeScanSync.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcAuthoritativeScanSync.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `schedule()`](#5-schedule)
- [6. `onServerScanComplete()`](#6-onserverscancomplete)
- [7. `onClientStaleScanComplete()`](#7-onclientstalescancomplete)
- [8. `finishOrScheduleSync()`](#8-finishorschedulesync)
- [9. `Result` (record)](#9-result-record)


## Usage

`LvcAuthoritativeScanSync` is the preflight used by "Start Verification": `LvcVerifierStartWorkflow` acquires an `LvcOperationHandle`, resolves the authoritative `ServerLevel`, then calls `schedule` and starts the verifier only inside the success callback. The chain spans four scheduler tasks — server scan, client stale scan, server sync plan, server-driven client sync — and ends with exactly one of the three callbacks. It must be entered from the client thread with a handle the caller has not released; from then on the chain owns the handle and releases it on every terminal path.

---

## 1. Overview

The class exists because a Litematica verifier compares the client's cached chunks against the schematic, while LVC's truth lives on the server. Starting verification without reconciling the two produces phantom mismatch rows every time the client's view is stale. This class therefore runs a three-way comparison — commit versus server, server versus client (per chunk hash), then server versus client (per exact block position) — and re-applies only the positions that actually differ before handing control back.

It is a pure static chain: each method builds the next task, installs a success callback that forwards to the following phase, and forwards `failure()` and `aborted()` unchanged so any phase can end the operation. All three `LvcTaskBase` phases are created with `releaseLockOnSuccess = false`, which is the key invariant: `LvcTaskBase.stop()` releases the registry lock by itself only when a task did not succeed, so a successful phase leaves the handle held and the chain releases it deliberately with `LvcTaskRegistry.release(handle)` when the whole pipeline is done. Threading follows the data source — the server scan and the sync plan touch server chunks and are scheduled with `LvcTaskScheduling.scheduleForWorld`, the client scan uses `scheduleClient`, and the final `LvcAuthoritativeClientSyncTask` is a server-scheduled task that only hands a render refresh to the client thread.

Nested types: `Result` — public record carrying the server scan summary plus the stale, candidate, synced and unknown counters.

---

## Decomposition Diagram

Function-level call decomposition for `LvcAuthoritativeScanSync.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import me.arnavpmr.lvc.semantic.LvcSemanticScanResult;
import java.nio.file.Path;
import java.util.Objects;
import it.unimi.dsi.fastutil.longs.LongOpenHashSet;
import net.minecraft.client.multiplayer.ClientLevel;
import net.minecraft.server.level.ServerLevel;
import me.arnavpmr.lvc.LvcDiagnostics;
import fi.dy.masa.malilib.interfaces.ICompletionListener;
```

- `me.arnavpmr.lvc.semantic.LvcSemanticScanResult`  -  the server scan summary stored in `Result`.
- `java.nio.file.Path`  -  repository path threaded through every phase for diagnostics.
- `java.util.Objects`  -  the five `requireNonNull` argument checks at the top of `schedule`.
- `it.unimi.dsi.fastutil.longs.LongOpenHashSet`  -  the packed sync positions produced by the plan and handed to the client sync task.
- `net.minecraft.client.multiplayer.ClientLevel`, `net.minecraft.server.level.ServerLevel`  -  the two worlds being compared.
- `me.arnavpmr.lvc.LvcDiagnostics`  -  phase logs and the abort warning.
- `fi.dy.masa.malilib.interfaces.ICompletionListener`  -  the pair of callbacks used to detect the client sync finishing or aborting.

Everything else the chain needs (`LvcSemanticScanTask`, `LvcClientServerStaleScanTask`, `LvcServerClientSyncPlanTask`, `LvcAuthoritativeClientSyncTask`, `LvcTaskScheduling`, `LvcTaskRegistry`, `LvcTaskCallbacks`) lives in the same package and needs no import.

---

## 3. Class Declaration

```java
public final class LvcAuthoritativeScanSync
{
```

`public final` with only static members and a private constructor: other packages call `schedule` and consume `Result`, but nothing can subclass the chain. There is no injectable state, which is why the phase hand-off has to be expressed entirely through closure callbacks.

---

## 4. Constructor

```java
private LvcAuthoritativeScanSync()
```

Empty private constructor that keeps the utility class non-instantiable. It is documented because the non-instantiable design is intentional, not an oversight.

---

## 5. `schedule()`

```java
public static void schedule(LvcOperationHandle handle,
                                Path repositoryDirectory,
                                ServerLevel serverWorld,
                                ClientLevel clientWorld,
                                LvcTaskCallbacks<Result> callbacks)
```

Validates all five arguments and starts phase one. The subtle part is `LvcSemanticScanTask[] serverTaskRef = new LvcSemanticScanTask[1]`: the scan's success callback needs the task instance to read `activeProject()` and `scanResult()`, but the task cannot be referenced before its constructor returns, so the callback closes over the array and the array is filled immediately after construction. The callback calls `onServerScanComplete` with `serverTaskRef[0]`, `callbacks.failure()` and `callbacks.aborted()` are forwarded as-is, and `releaseLockOnSuccess` is `false` so the handle survives a successful scan. Scheduling uses `LvcTaskScheduling.scheduleForWorld(serverWorld, serverTask)`, which picks the server task scheduler for a `ServerLevel`.

---

## 6. `onServerScanComplete()`

```java
private static void onServerScanComplete(LvcOperationHandle handle,
                                             Path repositoryDirectory,
                                             ServerLevel serverWorld,
                                             ClientLevel clientWorld,
                                             LvcSemanticScanTask serverTask,
                                             LvcSemanticScanResult serverResult,
                                             LvcTaskCallbacks<Result> callbacks)
```

Runs on the client thread because `LvcTaskBase.deliverCallback` dispatches every callback through `Minecraft.execute`. It extracts `serverTask.activeProject()` — a package-private accessor that throws if the scan never initialized — and logs the six server counters. It then creates `LvcClientServerStaleScanTask` with the client world, the project and `serverTask.scanResult()` (the raw capture result, not the compared summary) and schedules it with `LvcTaskScheduling.scheduleClient`, since that task reads client chunks and must run on the client scheduler. The new success callback is `onClientStaleScanComplete`; failure and abort are forwarded, and the handle is still not released.

---

## 7. `onClientStaleScanComplete()`

```java
private static void onClientStaleScanComplete(LvcOperationHandle handle,
                                                  Path repositoryDirectory,
                                                  ServerLevel serverWorld,
                                                  LvcSemanticScanResult serverResult,
                                                  LvcClientServerStaleScanTask.Result staleResult,
                                                  LvcTaskCallbacks<Result> callbacks)
```

Logs the stale chunk count, the number of candidate client positions and the unknown-client-chunk count, then creates `LvcServerClientSyncPlanTask` with the server world, `serverResult.siteId()` and `staleResult.clientStates()`. That task walks the collected client positions in sorted order and asks the server for each live state, keeping the ones that differ; it is scheduled with `LvcTaskScheduling.scheduleForWorld(serverWorld, syncPlanTask)` because it reads server chunks. Its success callback is `finishOrScheduleSync`, failure and abort are forwarded, and the handle is still held.

---

## 8. `finishOrScheduleSync()`

```java
private static void finishOrScheduleSync(LvcOperationHandle handle,
                                             Path repositoryDirectory,
                                             ServerLevel serverWorld,
                                             LvcSemanticScanResult serverResult,
                                             LvcClientServerStaleScanTask.Result staleResult,
                                             LvcServerClientSyncPlanTask.Result syncPlan,
                                             LvcTaskCallbacks<Result> callbacks)
```

Builds the final `Result` eagerly, so both branches report the same numbers. If `syncPlan.syncPositions()` is empty it logs `no client sync needed`, releases the handle and calls `callbacks.success().accept(result)` directly. Otherwise it logs the queued position count and calls `LvcAuthoritativeClientSyncTask.schedule(serverWorld, syncPositions, listener)`: `onTaskCompleted` logs the synced count, releases the handle and reports success, while `onTaskAborted` warns with `LvcDiagnostics.operationTag(handle)`, releases the handle and runs `callbacks.aborted()`. The boolean returned by `schedule` is checked so that the improbable `false` (only possible for an empty set) still releases and reports success.

Two details matter for correctness. First, `LvcAuthoritativeClientSyncTask` wraps the completion listener in `LvcTaskEpoch.guard`, so after a world unload neither callback fires — in that case `LvcTaskRegistry.abortActiveOperationForWorldUnload` has already dropped the handle, and firing a callback for a deleted world would be worse than silence. Second, the handle is released *before* the callback runs on every path, so callback code never observes its own operation still occupying the registry.

---

## 9. `Result` (record)

```java
public record Result(LvcSemanticScanResult scanResult,
                         int staleChunks,
                         int candidateClientPositions,
                         int syncedPositions,
                         int unknownClientChunks)
```

Nested public record consumed by `LvcVerifierStartWorkflow.startVerifierAfterSync`, which logs `scanResult().clean()`, `scanResult().dirtyChunks()`, `staleChunks()` and `syncedPositions()` before starting the verifier. It has no compact constructor, so the components are stored as supplied; it is assembled exactly once, in `finishOrScheduleSync`, from already-computed values. `syncedPositions` is the size of the exact sync plan at scheduling time — the number of positions the client sync task was asked to re-apply — not a verified post-sync count.
