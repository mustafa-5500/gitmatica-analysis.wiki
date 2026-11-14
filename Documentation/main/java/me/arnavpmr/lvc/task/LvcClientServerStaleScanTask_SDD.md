# LvcClientServerStaleScanTask — Software Detailed Design

> **API Documentation:** [LvcClientServerStaleScanTask.md](./LvcClientServerStaleScanTask.md)  
> **Source File:** [LvcClientServerStaleScanTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcClientServerStaleScanTask.java)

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
- [9. `updateProgressHud()`](#9-updateprogresshud)
- [10. `collectClientStates()`](#10-collectclientstates)
- [11. `requireSession()`](#11-requiresession)
- [12. `staleChunkKeys()`](#12-stalechunkkeys)
- [13. `Result` (record)](#13-result-record)
- [14. `Result()` (constructor)](#14-result-constructor)
- [15. `clientStates()`](#15-clientstates)


## Usage

`LvcClientServerStaleScanTask` is an internal phase of `LvcAuthoritativeScanSync`: it never reaches the GUI directly and is constructed only from the same package. After the server-side `LvcSemanticScanTask` completes, `LvcAuthoritativeScanSync.onServerScanComplete` builds this task with the operation handle, the client world, the server task's `activeProject()` and `scanResult()`, and callbacks that continue the chain; it then calls `LvcTaskScheduling.scheduleClient`, so `init()` and all steps run on the client tick thread. The task reads the client world directly (never through Servux) and yields a `Result` whose sparse `clientStates` map feeds `LvcServerClientSyncPlanTask`. The client capture is read-only, tolerates unloaded chunks by recording them as unknown, and never reads or writes the repository; the `repositoryDirectory` it receives exists only for diagnostic tags in the log lines.

---

## 1. Overview

The three-way scan compares three sources: the commit (manifest hash expectations, handled by the server phase), the authoritative server world (the `serverScan` passed in) and the client world (captured here). This task contributes the last leg. It first reuses `LvcCaptureSession` with `LvcMinecraftWorldReader` and `allowUnknownChunks = true` to hash every tracked chunk of the site from the client world, then unions the server and client hash maps, drops keys that either side reported as unknown, and keeps the keys whose tracked hashes differ. Only those stale chunks need a state-level comparison, so the task walks them one per step and records the client's canonical block-state strings for every tracked position it can read.

The design keeps the expensive work proportional to the divergence instead of the site size: the hash pass is cheap and chunked, and `clientStates` contains only stale chunks and only loaded positions. The invariants are that `staleChunkKeys` is computed exactly once, after the client capture completes and before any state collection; that `nextCollectChunkIndex` only moves forward; and that the recorded map is copied twice (in the constructor and in the accessor) so neither the caller nor the record can mutate the other's data. Unknown chunks are deliberately excluded from `staleChunkKeys` rather than treated as stale, because a missing client chunk has no authoritative state to compare and the sync planner only checks server-loaded positions.

Nested types: `Result`  -  package-private record `(ActiveProject project, LvcCaptureEngine.Result serverScan, Long2ObjectOpenHashMap<String> clientStates, int staleChunks, int unknownClientChunks)` with a map-copying compact constructor and an accessor that returns a defensive copy.

---

## Decomposition Diagram

Function-level call decomposition for `LvcClientServerStaleScanTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.nio.file.Path;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.TreeSet;
import javax.annotation.Nullable;
import it.unimi.dsi.fastutil.longs.Long2ObjectOpenHashMap;
import net.minecraft.client.multiplayer.ClientLevel;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.capture.LvcCaptureEngine;
import me.arnavpmr.lvc.capture.LvcCaptureSession;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.capture.LvcSiteWorkPlan;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.semantic.LvcTrackedBlockCursor;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.util.StringUtils;
```

- Java (`Path`, `Map`, `Objects`, `Set`, `TreeSet`, `javax.annotation.Nullable`)  -  repository path, sorted key sets, null guards and nullable session/result state. `Map` is imported but not referenced by the current source.
- fastutil (`Long2ObjectOpenHashMap`)  -  compact map from packed `BlockPos` longs to block-state strings.
- Minecraft (`ClientLevel`)  -  the client world captured by the session and the state reader.
- Capture (`LvcCaptureEngine`, `LvcCaptureSession`, `LvcMinecraftWorldReader`, `LvcSiteWorkPlan`)  -  the chunk hash/result types, the resumable capture, the direct world reader and the work plan.
- Model/semantic (`LvcChunk`, `LvcTrackedBlockCursor`)  -  the 16×16×16 chunk size constant and tracked-position iteration for a mask.
- Diagnostics (`LvcDiagnostics`)  -  operation-tagged debug logging at every phase transition.
- Litematica/MaLiLib (`GuiBase`, `StringUtils`)  -  InfoHud colour codes and translated progress labels.
- Same package (no imports)  -  `LvcChunkedTaskBase`, `LvcOperationHandle`, `LvcSemanticTaskContext`, `LvcTaskCallbacks` and `LvcTaskRegistry`.

---

## 3. Class Declaration

```java
final class LvcClientServerStaleScanTask extends LvcChunkedTaskBase<LvcClientServerStaleScanTask.Result>
{
```

Package-private and `final`: the class is an implementation detail of `LvcAuthoritativeScanSync`, not a GUI-facing task, and has no extension point. Extending `LvcChunkedTaskBase<LvcClientServerStaleScanTask.Result>` supplies the per-tick execution loop, the 50 ms verifier budget used by the constructor, the `step()`/`result()` contract and `updateProgressHud()`. The nested `Result` record is the only public-ish surface, and even that stays package-private.

---

## 4. Instance Fields

```java
private final Path repositoryDirectory;
private final ClientLevel clientWorld;
private final LvcSemanticTaskContext.ActiveProject project;
private final LvcCaptureEngine.Result serverScan;
private final LvcSiteWorkPlan plan;
@Nullable private LvcCaptureSession session;
@Nullable private Set<String> staleChunkKeys;
private final Long2ObjectOpenHashMap<String> clientStates;
private int nextCollectChunkIndex;
private int unknownClientChunks;
@Nullable private Result result;
```

| Field | Type | Description |
|-------|------|-------------|
| `repositoryDirectory` | `Path` | Diagnostic-only repository path; final, null-checked, never read for I/O. |
| `clientWorld` | `ClientLevel` | Final client world; source of all captured hashes and states. |
| `project` | `LvcSemanticTaskContext.ActiveProject` | Final project snapshot received from the server phase. |
| `serverScan` | `LvcCaptureEngine.Result` | Final server-side hashes; used by the stale-key computation and copied into the result. |
| `plan` | `LvcSiteWorkPlan` | Final chunk plan built from `project.site()`/`project.placement()` in the constructor. |
| `session` | `LvcCaptureSession` | Created in `init()`; advanced by `step()` and protected by `requireSession()`. |
| `staleChunkKeys` | `Set<String>` | Sorted stale keys; null until the client capture completes, which also drives the HUD mode. |
| `clientStates` | `Long2ObjectOpenHashMap<String>` | Mutable map filled during state collection; copied into the result. |
| `nextCollectChunkIndex` | `int` | Cursor into `plan.chunks()`, increments before any possible return so no chunk is retried. |
| `unknownClientChunks` | `int` | Snapshot of the client capture's unknown-chunk count. |
| `result` | `Result` | Final result, assigned in the terminal step. |

---

## 5. Constructor

```java
LvcClientServerStaleScanTask(LvcOperationHandle handle,
                             Path repositoryDirectory,
                             ClientLevel clientWorld,
                             LvcSemanticTaskContext.ActiveProject project,
                             LvcCaptureEngine.Result serverScan,
                             LvcTaskCallbacks<Result> callbacks,
                             boolean releaseLockOnSuccess)
```

The `super(...)` call registers `"LVC Compare Client State"` with the 50 ms verifier budget, and then the constructor null-checks its four data arguments with `Objects.requireNonNull` and builds `LvcSiteWorkPlan.create(project.site(), project.placement())`. The plan is built eagerly so `step()` and the HUD can rely on a stable chunk list and origin; the session, by contrast, is deliberately deferred to `init()` because creating the reader and validating the dimension must happen on the scheduler thread. No checks are made against `repositoryDirectory`, and the server scan is trusted as already validated by its producing task.

---

## 6. `init()`

```java
public void init()
```

The method calls `LvcSemanticTaskContext.validatePlacementDimension(project.placement(), clientWorld)`, which compares the project dimension string with `LvcMinecraftWorldReader.dimensionId(clientWorld)` and throws `LvcUserActionException(WRONG_DIMENSION)` when they differ. It then constructs `new LvcCaptureSession(plan, new LvcMinecraftWorldReader(clientWorld), null, true, false)`: the null resolver is valid because full hashes are not computed, `allowUnknownChunks` is true so unloaded client chunks are recorded rather than failing the scan, and `computeFullHashes` is false so only tracked hashes are produced. A debug line reports repository, site, dimension, chunk count and tracked block count, and the HUD is refreshed. Any exception is caught and passed to `fail`, so the session stays null and the failure callback reports the cause.

---

## 7. `step()`

```java
protected boolean step() throws Exception
```

Stage one advances the client hash capture by one chunk and returns false while the session remains incomplete. Stage two runs exactly once when the capture completes: it reads `session.result()`, stores `clientScan.unknownChunks().size()` in `unknownClientChunks`, computes `staleChunkKeys(serverScan, clientScan)`, logs the stale and unknown counts and returns false, which yields the rest of the tick before state collection.

Stage three walks `plan.chunks()` from `nextCollectChunkIndex`. For each entry it increments the cursor first and checks `staleChunkKeys.contains(work.coordinate().key())`; non-stale chunks are skipped in the same step, while the first stale chunk is passed to `collectClientStates` and the step returns false. The loop therefore advances over arbitrarily many stale-free chunks per tick but collects at most one stale chunk per tick. When the cursor reaches the end, the method constructs `new Result(project, serverScan, new Long2ObjectOpenHashMap<>(clientStates), staleChunkKeys.size(), unknownClientChunks)`, logs the complete summary and returns true.

---

## 8. `result()`

```java
protected Result result()
```

Returns `Objects.requireNonNull(result, "result")`. Since the terminal step assigns the field before returning true, the guard is an assertion of the base-class contract; the value is the nested `Result` whose accessor copies the client-state map.

---

## 9. `updateProgressHud()`

```java
protected void updateProgressHud()
```

Clears the HUD and writes the bold display-name line. While `session` is non-null and `staleChunkKeys` is still null, the second line reports the client hash capture with `session.processedChunks()`/`session.totalChunks()`. Once the stale set exists it reports `min(nextCollectChunkIndex, plan.chunkCount())`/`plan.chunkCount()`, which counts chunks inspected rather than chunks actually collected. If `init()` failed, neither counter exists and only the title line appears.

---

## 10. `collectClientStates()`

```java
private void collectClientStates(LvcSiteWorkPlan.ChunkWork work)
```

Creates a fresh `LvcMinecraftWorldReader(clientWorld)` for the chunk and iterates `LvcTrackedBlockCursor.positions(work.coordinate(), plan.origin(), work.mask(), LvcChunk.DEFAULT_SIZE, LvcChunk.DEFAULT_SIZE, LvcChunk.DEFAULT_SIZE)`. For every tracked position the reader can read (`canReadAt` checks client chunk presence via `SectionPos`), the canonical state string from `blockStateAt` is put into `clientStates` under `tracked.blockPos().asLong()`. Positions in unloaded chunks are silently skipped, so the map is sparse and only meaningful for positions the calling sync planner can also see on the server side; a new reader per chunk means the reader's identity-based block-state cache does not persist across chunks.

---

## 11. `requireSession()`

```java
private LvcCaptureSession requireSession()
```

Returns `session` or throws `IllegalStateException("LVC client stale scan task was not initialized")`. The message is specific to this task so a scheduler misordering or a swallowed `init()` failure is easy to identify in logs. The method performs no lazy creation or recovery.

---

## 12. `staleChunkKeys()`

```java
private static Set<String> staleChunkKeys(LvcCaptureEngine.Result serverScan, LvcCaptureEngine.Result clientScan)
```

Builds a `TreeSet` union of `serverScan.trackedHashes().keySet()` and `clientScan.trackedHashes().keySet()`, then removes all keys from both `unknownChunks()` sets. It iterates the remaining sorted keys and adds each one whose `trackedHashes()` values are not `Objects.equals` to a second `TreeSet`. Removing unknown keys before comparing is what prevents an unloaded client chunk from being treated as a deletion; a key present in only one hash map remains in the union and compares unequal because the other lookup returns null. The method is pure and operates on immutable result records.

---

## 13. `Result` (record)

```java
record Result(LvcSemanticTaskContext.ActiveProject project,
              LvcCaptureEngine.Result serverScan,
              Long2ObjectOpenHashMap<String> clientStates,
              int staleChunks,
              int unknownClientChunks)
```

Package-private result record consumed by `LvcAuthoritativeScanSync.onClientStaleScanComplete`, which forwards `clientStates()` to `LvcServerClientSyncPlanTask` and the counters into the final `LvcAuthoritativeScanSync.Result`. The project and server scan are carried through for the same hand-off. Immutability is enforced for the map by the compact constructor's copy and again by the explicit accessor; the other components are immutable records, so the whole result is safe to pass across the callback boundary.

---

## 14. `Result()` (constructor)

```java
Result
```

Compact canonical constructor. It replaces `clientStates` with `new Long2ObjectOpenHashMap<>(clientStates)`, so a null map fails with `NullPointerException` and the record cannot observe later mutations of the map held by the task. No null checks or range checks are applied to the remaining components, and `staleChunks`/`unknownClientChunks` are trusted to match the sets and scan they came from.

---

## 15. `clientStates()`

```java
public Long2ObjectOpenHashMap<String> clientStates()
```

Explicit accessor override that returns `new Long2ObjectOpenHashMap<>(this.clientStates)` rather than the stored field. Each invocation allocates an independent copy, so callers can iterate or modify their map without affecting the record; the cost is acceptable because the map contains only stale chunks and the sync planner immediately converts its keys to a sorted long array. The keys are `BlockPos.asLong()` values of world positions and the values are canonical block-state strings.
