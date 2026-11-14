# LvcSemanticRestoreEngine

> **Software Detailed Documentation:** [LvcSemanticRestoreEngine_SDD.md](./LvcSemanticRestoreEngine_SDD.md)  
> **Source File:** [LvcSemanticRestoreEngine.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticRestoreEngine.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticRestoreEngine (Constructor)](#lvcsemanticrestoreengine-constructor)
- [processNextStep](#processnextstep)
- [phaseLabel](#phaselabel)
- [currentProgress](#currentprogress)
- [currentTotal](#currenttotal)
- [restoredBlocks](#restoredblocks)
- [changedChunks](#changedchunks)
- [blockEntityRewrites](#blockentityrewrites)
- [clearedEntities](#clearedentities)
- [spawnedEntities](#spawnedentities)
- [changedEntities](#changedentities)
- [shouldYieldAfterStep](#shouldyieldafterstep)
- [processInitialScanStep](#processinitialscanstep)
- [processInitialRewriteStep](#processinitialrewritestep)
- [processEntityRestoreStep](#processentityrestorestep)
- [processClientSyncStep](#processclientsyncstep)
- [scanChunk](#scanchunk)
- [addPendingRewriteTarget](#addpendingrewritetarget)
- [rewriteTargets](#rewritetargets)
- [rewriteTargetWithoutSuppression](#rewritetargetwithoutsuppression)
- [markRewrittenTarget](#markrewrittentarget)
- [targetFor](#targetfor)
- [clearLiveEntities](#clearliveentities)
- [notifyWorldMutation](#notifyworldmutation)
- [restoreStoredEntities](#restorestoredentities)
- [addMismatchSample](#addmismatchsample)
- [withChunkContext](#withchunkcontext)
- [withPasteUpdateSuppression](#withpasteupdatesuppression)
- [realChunkKey](#realchunkkey)
- [realChunkDescription](#realchunkdescription)
- [ChunkReader (Interface)](#chunkreader-interface)
- [MutationCallback (Interface)](#mutationcallback-interface)
- [PositionCallback (Interface)](#positioncallback-interface)
- [WorldMutation (Interface)](#worldmutation-interface)
- [TargetMode (Enum)](#targetmode-enum)
- [Options (record)](#options-record)
- [checkout](#checkout)
- [discard](#discard)
- [clear](#clear)
- [Phase (Enum)](#phase-enum)
- [RewriteTarget (record)](#rewritetarget-record)
- [See Also](#see-also)


## Usage

`LvcSemanticRestoreEngine` is a single-use, step-driven engine that makes a server-authoritative world match a commit's stored chunk objects (`TargetMode.RESTORE`) or strips the tracked area back to air (`TargetMode.CLEAR`). Scheduled tasks construct it in `init()` - `LvcSemanticCheckoutTask.Apply`, `LvcSemanticClearTask`, and `LvcSemanticDiscardTask` - and `LvcSemanticProjectOperations` builds one for its synchronous clear path; the task's `step()` then calls `processNextStep()` once per invocation until it returns `true`, while `phaseLabel()`, `currentProgress()`, and `currentTotal()` feed the progress HUD. Construction requires a `ServerLevel`, the manifest site and origin, the commit's chunk references, a `ChunkReader` bound to that commit, a mutation callback, a position callback, and an `Options` bundle. Every world read and mutation happens on the calling thread, so the engine must be advanced from the server thread; it is not thread-safe and must not be reused after it reports completion.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticRestoreEngine.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticRestoreEngine.java
skinparam packageStyle rectangle

rectangle "LvcSemanticRestoreEngine.java" <<FileLevel>> as file_LvcSemanticRestoreEngine {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticRestoreEngine {
    component "LvcSemanticRestoreEngine.java::<b>LvcSemanticRestoreEngine()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticRestoreEngine.java::<b>Options()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticRestoreEngine.java::<b>RewriteTarget()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticRestoreEngine.java::<b>addMismatchSample()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticRestoreEngine.java::<b>addPendingRewriteTarget()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticRestoreEngine.java::<b>blockEntityRewrites()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticRestoreEngine.java::<b>changedChunks()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticRestoreEngine.java::<b>changedEntities()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticRestoreEngine.java::<b>checkout()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticRestoreEngine.java::<b>clear()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticRestoreEngine.java::<b>clearLiveEntities()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticRestoreEngine.java::<b>clearedEntities()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticRestoreEngine.java::<b>currentProgress()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticRestoreEngine.java::<b>currentTotal()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticRestoreEngine.java::<b>discard()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticRestoreEngine.java::<b>markRewrittenTarget()</b>" <<FunctionLevel>> as m_16
    component "LvcSemanticRestoreEngine.java::<b>notifyWorldMutation()</b>" <<FunctionLevel>> as m_17
    component "LvcSemanticRestoreEngine.java::<b>phaseLabel()</b>" <<FunctionLevel>> as m_18
    component "LvcSemanticRestoreEngine.java::<b>processClientSyncStep()</b>" <<FunctionLevel>> as m_19
    component "LvcSemanticRestoreEngine.java::<b>processEntityRestoreStep()</b>" <<FunctionLevel>> as m_20
    component "LvcSemanticRestoreEngine.java::<b>processInitialRewriteStep()</b>" <<FunctionLevel>> as m_21
    component "LvcSemanticRestoreEngine.java::<b>processInitialScanStep()</b>" <<FunctionLevel>> as m_22
    component "LvcSemanticRestoreEngine.java::<b>processNextStep()</b>" <<FunctionLevel>> as m_23
    component "LvcSemanticRestoreEngine.java::<b>realChunkDescription()</b>" <<FunctionLevel>> as m_24
    component "LvcSemanticRestoreEngine.java::<b>realChunkKey()</b>" <<FunctionLevel>> as m_25
    component "LvcSemanticRestoreEngine.java::<b>restoreStoredEntities()</b>" <<FunctionLevel>> as m_26
    component "LvcSemanticRestoreEngine.java::<b>restoredBlocks()</b>" <<FunctionLevel>> as m_27
    component "LvcSemanticRestoreEngine.java::<b>rewriteTargetWithoutSuppression()</b>" <<FunctionLevel>> as m_28
    component "LvcSemanticRestoreEngine.java::<b>rewriteTargets()</b>" <<FunctionLevel>> as m_29
    component "LvcSemanticRestoreEngine.java::<b>scanChunk()</b>" <<FunctionLevel>> as m_30
    component "LvcSemanticRestoreEngine.java::<b>shouldYieldAfterStep()</b>" <<FunctionLevel>> as m_31
    component "LvcSemanticRestoreEngine.java::<b>spawnedEntities()</b>" <<FunctionLevel>> as m_32
    component "LvcSemanticRestoreEngine.java::<b>targetFor()</b>" <<FunctionLevel>> as m_33
    component "LvcSemanticRestoreEngine.java::<b>withChunkContext()</b>" <<FunctionLevel>> as m_34
    component "LvcSemanticRestoreEngine.java::<b>withPasteUpdateSuppression()</b>" <<FunctionLevel>> as m_35
  }
}

cloud "blockEntityBytes()" as ext_3
cloud "blockState()" as ext_4
cloud "clearBlock()" as ext_16
cloud "clearLiveEntitiesInTrackedArea()" as ext_6
cloud "debug()" as ext_8
cloud "decodeBlockEntity()" as ext_17
cloud "describeStored()" as ext_2
cloud "describeWorld()" as ext_1
cloud "entities()" as ext_14
cloud "getValue()" as ext_13
cloud "info()" as ext_7
cloud "isRestoredStateAcceptable()" as ext_22
cloud "key()" as ext_9
cloud "matches()" as ext_23
cloud "of()" as ext_11
cloud "parse()" as ext_19
cloud "parseRestoreBlockState()" as ext_25
cloud "put()" as ext_5
cloud "read()" as ext_12
cloud "restoreBlock()" as ext_18
cloud "run()" as ext_26
cloud "schedule()" as ext_10
cloud "spawnStoredEntitiesForChunk()" as ext_15
cloud "storedBlocks()" as ext_20
cloud "validateRestoreTarget()" as ext_21
cloud "withPositionContext()" as ext_24

m_1 --> m_26
m_2 <--> m_9
m_2 <--> m_2
m_2 <--> m_15
m_2 <--> m_10
m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_5 <--> m_25
m_5 --> ext_5
m_9 <--> m_2
m_10 <--> m_2
m_11 --> ext_6
m_11 --> m_17
m_11 --> ext_7
m_11 --> ext_8
m_13 <--> m_14
m_15 <--> m_2
m_16 --> ext_9
m_19 --> ext_10
m_20 <--> m_11
m_20 --> m_26
m_21 <--> m_11
m_21 --> ext_11
m_21 --> m_29
m_21 <--> m_10
m_22 --> m_30
m_22 --> ext_8
m_23 <--> m_22
m_23 <--> m_21
m_23 <--> m_20
m_23 <--> m_19
m_26 --> ext_12
m_26 --> ext_13
m_26 --> ext_14
m_26 --> m_17
m_26 --> ext_15
m_26 --> ext_8
m_28 --> ext_16
m_28 --> m_16
m_28 --> ext_17
m_28 --> ext_3
m_28 --> ext_18
m_29 --> m_17
m_29 --> m_35
m_29 --> m_28
m_29 --> ext_8
m_29 <--> m_24
m_30 --> ext_12
m_30 --> ext_13
m_30 --> ext_19
m_30 --> ext_20
m_30 <--> m_33
m_30 --> ext_21
m_30 --> ext_22
m_30 --> ext_23
m_30 --> ext_3
m_30 --> m_4
m_30 --> m_5
m_30 --> ext_24
m_30 --> ext_4
m_30 <--> m_34
m_33 --> m_3
m_33 --> ext_4
m_33 --> ext_3
m_33 --> ext_25
m_34 --> ext_13
m_35 --> ext_26
@enduml
```

PlantUML sources: [light theme](LvcSemanticRestoreEngine_decomposition_light.puml) · [dark theme](LvcSemanticRestoreEngine_decomposition_dark.puml)

---

## Fields

- `MISMATCH_SAMPLE_LIMIT` (`int`)  -  Cap of 8 on the human-readable mismatch summaries retained during the scan; mismatches beyond the cap only increment `latestScanOmittedSamples`.
- `world` (`ServerLevel`)  -  Target world; every validation, state read, and mutation goes through it, so it must be the authoritative server level for the site's dimension.
- `targetSite` (`LvcManifest.Site`)  -  Site whose `regions()` define the tracked area; read only by `clearLiveEntities`, which bounds the entity sweep.
- `origin` (`LvcIntPosition`)  -  Project origin added to each project position to obtain the world position.
- `chunkRefs` (`List<Map.Entry<String, String>>`)  -  Immutable copy of chunk key (`x,y,z`) to chunk object id, in the order the scan visits them.
- `chunkReader` (`ChunkReader`)  -  Callback that loads and decodes the chunk object for an object id; called once per chunk in the scan and again per chunk during entity restore.
- `mutationCallback` (`MutationCallback`)  -  Pre-mutation hook; called before each rewrite group, before spawning while nothing has spawned, and just before the first entity is discarded, so the task can persist the operation journal first.
- `restoredPositionCallback` (`PositionCallback`)  -  Receives the project position of each block actually rewritten; `LvcSemanticDiscardTask` uses it to mark affected regions, while the other callers pass a no-op lambda.
- `operationName` (`String`)  -  Message and diagnostic prefix: `"checkout"`, `"discard"`, or `"clear"`.
- `commitId` (`String`)  -  Commit identifier used only in diagnostics and exception text; `"<clear>"` for a clear run.
- `targetMode` (`TargetMode`)  -  `RESTORE` applies stored block states and block entities, `CLEAR` replaces each tracked position with `Blocks.AIR`.
- `restoreBlockEntityOnlyChanges` (`boolean`)  -  In `RESTORE`, enables the block-entity payload comparison when the block state already matches, so inventory-only drift still triggers a rewrite.
- `restoreStoredEntities` (`boolean`)  -  Enables respawning the commit's stored entities during `RESTORE_ENTITIES`.
- `authoritativeClientSyncPositions` (`LongOpenHashSet`)  -  Packed `BlockPos.asLong()` values to re-sync to clients at the end; every validated scan target is added, plus every rewritten position.
- `restoredEntityUuids` (`Set<UUID>`)  -  UUIDs already spawned, passengers included; passed to the applier so duplicate stored entities are skipped across chunk objects.
- `rewrittenChunkKeys` (`Set<String>`)  -  LVC chunk keys (`x,y,z`) that had at least one block rewritten; its size is exposed as `changedChunks()`.
- `pendingRewritesByRealChunk` (`Map<Long, List<RewriteTarget>>`)  -  Mismatches grouped by packed server-chunk key (x/z); a `LinkedHashMap`, so groups keep first-mismatch order.
- `pendingRewriteRealChunkKeys` (`List<Long>`)  -  Server-chunk keys in first-mismatch order; one entry is rewritten per `INITIAL_REWRITE` step.
- `mismatchSamples` (`List<String>`)  -  Up to `MISMATCH_SAMPLE_LIMIT` mismatch summaries built during the scan; only its size is logged.
- `phase` (`Phase`)  -  Current state-machine phase; initialized to `INITIAL_SCAN` and only moved forward.
- `scanChunkIndex` (`int`)  -  Index of the next chunk reference to scan, from `0` to `chunkRefs.size()`.
- `rewriteIndex` (`int`)  -  Index of the next server chunk to rewrite; reset to `0` when `INITIAL_REWRITE` is entered.
- `pendingRewriteCount` (`int`)  -  Total queued mismatch targets; logged at scan completion and reset once rewrites finish.
- `restoredBlocks` (`int`)  -  Blocks written: every applied restore target, and every clear that found a non-air block.
- `changedChunks` (`int`)  -  Mirrors `rewrittenChunkKeys.size()`, so it counts LVC chunks rather than server chunks.
- `blockEntityRewrites` (`int`)  -  Restore applications that carried stored block-entity bytes.
- `clearedEntities` (`int`)  -  Live entities discarded by the clear passes in `INITIAL_REWRITE` and `RESTORE_ENTITIES`.
- `spawnedEntities` (`int`)  -  Stored entity roots spawned, summed from the applier's return value.
- `latestScanOmittedSamples` (`int`)  -  Number of mismatches seen after `mismatchSamples` reached its limit.
- `storedEntitiesRestored` (`boolean`)  -  One-shot guard so `restoreStoredEntities` cannot run twice.
- `clientSyncScheduled` (`boolean`)  -  One-shot guard for scheduling `LvcAuthoritativeClientSyncTask`.
- `yieldAfterStep` (`boolean`)  -  Per-step yield request read by `shouldYieldAfterStep`; cleared at the start of every `processNextStep()` and never set to `true` in this class.

---

## LvcSemanticRestoreEngine (Constructor)

### Signature
```java
public LvcSemanticRestoreEngine(ServerLevel world, LvcManifest.Site targetSite, LvcIntPosition origin,
                                List<Map.Entry<String, String>> chunkRefs, ChunkReader chunkReader,
                                MutationCallback mutationCallback, PositionCallback restoredPositionCallback,
                                Options options)
```

### Description
Validates `world`, `targetSite`, `origin`, `chunkRefs`, `chunkReader`, `mutationCallback`, `restoredPositionCallback`, and `options` with `Objects.requireNonNull`, copies `chunkRefs` through `List.copyOf` so later caller edits cannot change the scan order, and copies the five `Options` components into fields. The mutable work collections are created by their field initializers and `phase` starts at `INITIAL_SCAN`; no chunk is read and no block is touched here, so a malformed chunk key or an unreadable object only surfaces on the first `processNextStep()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `ServerLevel` | Authoritative server level to read and mutate; non-null. |
| `targetSite` | `LvcManifest.Site` | Site supplying the tracked regions for the entity sweep; non-null. |
| `origin` | `LvcIntPosition` | World position of the project origin; non-null. |
| `chunkRefs` | `List<Map.Entry<String, String>>` | Chunk key to chunk object id, in scan order; non-null and null-free, and copied defensively. |
| `chunkReader` | `ChunkReader` | Loader for the commit's chunk objects; non-null. |
| `mutationCallback` | `MutationCallback` | Pre-mutation hook, normally the journal writer; non-null. |
| `restoredPositionCallback` | `PositionCallback` | Per-block restore notification; non-null. |
| `options` | `Options` | Mode and behavior flags; non-null, typically built with `Options.checkout`, `Options.discard`, or `Options.clear`. |

### Returns
`LvcSemanticRestoreEngine` instance.

---

## processNextStep

### Signature
```java
public boolean processNextStep() throws IOException
```

### Description
Clears `yieldAfterStep` and dispatches to the handler for the current phase, returning that handler's completion flag: `INITIAL_SCAN` scans at most one LVC chunk, `INITIAL_REWRITE` rewrites at most one server chunk, `RESTORE_ENTITIES` runs the single entity pass, `CLIENT_SYNC` schedules the client resync, and `COMPLETE` returns `true` immediately. An `IOException` from the chunk reader, the world applier, or the mutation callback propagates to the caller, which is expected to fail the surrounding task.

### Parameters
None.

### Returns
`true` once the engine is in `COMPLETE`, `false` while work remains.

---

## phaseLabel

### Signature
```java
public String phaseLabel()
```

### Description
Returns the display label of the current phase: `"scan"`, `"rewrite diffs"`, `"restore entities"`, `"sync client"`, or `"complete"`. Tasks pass it to the `gitmatica.gui.label.lvc_project.task_phase` HUD line.

### Parameters
None.

### Returns
Current phase label; never null.

---

## currentProgress

### Signature
```java
public int currentProgress()
```

### Description
Returns the phase-appropriate progress counter: `scanChunkIndex` during `INITIAL_SCAN`, `rewriteIndex` during `INITIAL_REWRITE`, and `currentTotal()` for `RESTORE_ENTITIES`, `CLIENT_SYNC`, and `COMPLETE`. The HUD therefore shows a full bar once the rewrite is over, even while entities are still being restored.

### Parameters
None.

### Returns
Completed work units for the current phase.

---

## currentTotal

### Signature
```java
public int currentTotal()
```

### Description
Returns the size of the current phase's work list: the number of server chunks queued for rewrite during `INITIAL_REWRITE` (at least `1`, to keep the denominator valid when the list has just been cleared), and the chunk-reference count for every other phase. It pairs with `currentProgress()` for the HUD's chunk line.

### Parameters
None.

### Returns
Total work units for the current phase; always at least `1` during `INITIAL_REWRITE`.

---

## restoredBlocks

### Signature
```java
public int restoredBlocks()
```

### Description
Returns the number of block writes applied so far. A restore target counts even if the applier had to reassert an already matching state, while a clear target counts only when `LvcSemanticWorldApplier.clearBlock` found a non-air block.

### Parameters
None.

### Returns
Applied block writes; `0` before the first rewrite step.

---

## changedChunks

### Signature
```java
public int changedChunks()
```

### Description
Returns `rewrittenChunkKeys.size()`, the number of LVC chunk coordinates that had at least one block rewritten. This is not the count of server chunks rewritten, because several LVC chunks can share one server chunk.

### Parameters
None.

### Returns
LVC chunks with at least one changed block.

---

## blockEntityRewrites

### Signature
```java
public int blockEntityRewrites()
```

### Description
Returns how many restore applications carried stored block-entity bytes. A target without payload bytes still restores its block state and increments `restoredBlocks`, but not this counter.

### Parameters
None.

### Returns
Block-entity payload restorations; `0` in `CLEAR` mode.

---

## clearedEntities

### Signature
```java
public int clearedEntities()
```

### Description
Returns the number of live non-player entities discarded by `clearLiveEntities`, accumulated across the calls made in `INITIAL_REWRITE` and `RESTORE_ENTITIES`. The applier counts each entity once per call even when regions overlap.

### Parameters
None.

### Returns
Entities removed from the tracked area.

---

## spawnedEntities

### Signature
```java
public int spawnedEntities()
```

### Description
Returns the number of stored entity roots successfully spawned by `LvcSemanticWorldApplier.spawnStoredEntitiesForChunk`; passengers of a spawned entity are not counted separately. Duplicate UUIDs, stored players, and failed entity creation are skipped by the applier and do not increment it.

### Parameters
None.

### Returns
Spawned entity roots.

---

## changedEntities

### Signature
```java
public int changedEntities()
```

### Description
Returns `clearedEntities + spawnedEntities`, the combined entity churn reported after a restore.

### Parameters
None.

### Returns
Total cleared plus spawned entity count.

---

## shouldYieldAfterStep

### Signature
```java
public boolean shouldYieldAfterStep()
```

### Description
Returns the `yieldAfterStep` flag, which a phase could set to make its task stop scheduling steps for the current tick. `processNextStep()` resets the flag to `false` at entry and no code path in this class ever assigns `true`, so the method currently always returns `false` and tasks fall back on their own time budgets.

### Parameters
None.

### Returns
`false` in the current implementation.

---

## processInitialScanStep

### Signature
```java
private boolean processInitialScanStep() throws IOException
```

### Description
While `scanChunkIndex < chunkRefs.size()`, scans the entry at that index, advances the index, and returns `false`. Once every reference has been scanned it logs one aggregate debug line (operation, commit, chunks, real chunks, diff blocks, sample count, omitted-sample count) and either transitions straight to `COMPLETE` and returns `true` when no mismatch was queued, or enters `INITIAL_REWRITE` with `rewriteIndex` reset to `0` and returns `false`.

### Parameters
None.

### Returns
`true` only when the scan found no block to rewrite.

---

## processInitialRewriteStep

### Signature
```java
private boolean processInitialRewriteStep() throws IOException
```

### Description
On the first call (`rewriteIndex == 0`) it clears live entities in the tracked area with reason `"initial rewrite"` before any block is touched. It then rewrites the server chunk at `rewriteIndex` from `pendingRewritesByRealChunk`, advances the index, and returns `false`; when the list is exhausted it clears the pending maps and count, moves to `RESTORE_ENTITIES`, and returns `false`.

### Parameters
None.

### Returns
Always `false`, since the entity and sync phases still have to run.

---

## processEntityRestoreStep

### Signature
```java
private boolean processEntityRestoreStep() throws IOException
```

### Description
Clears live entities in the tracked area again with reason `"stored entity restore"`, so nothing that appeared during the block rewrite survives, then calls `restoreStoredEntities()` when `restoreStoredEntities` is set. It moves the phase to `CLIENT_SYNC` and returns `false`.

### Parameters
None.

### Returns
Always `false`; the client-sync phase follows.

---

## processClientSyncStep

### Signature
```java
private boolean processClientSyncStep()
```

### Description
Schedules one `LvcAuthoritativeClientSyncTask` for the accumulated `authoritativeClientSyncPositions` (guarded by `clientSyncScheduled`, which the phase transition already makes unreachable a second time), sets the phase to `COMPLETE`, and returns `true`. Empty positions make `LvcAuthoritativeClientSyncTask.schedule` return `false` without registering a task, which the engine ignores.

### Parameters
None.

### Returns
`true`, signalling that the operation is complete.

---

## scanChunk

### Signature
```java
private void scanChunk(Map.Entry<String, String> entry, int index) throws IOException
```

### Description
Reads the chunk object through `chunkReader`, parses its coordinate from the key, and walks `LvcTrackedBlockCursor.storedBlocks` in mask-index order. For each stored block it builds a `RewriteTarget`, validates the world position with `LvcSemanticWorldApplier.validateRestoreTarget`, reads the current state, and compares it with `isRestoredStateAcceptable`; when the state already matches, `TargetMode.RESTORE`, and `restoreBlockEntityOnlyChanges` is set, it also compares the block-entity payload through `LvcTrackedBlockEntityPayload.matches`. Every validated position is added to `authoritativeClientSyncPositions`, mismatches get a sample and a pending rewrite target, and failures are wrapped: a per-position failure gets `withPositionContext` and is then wrapped again by `withChunkContext`, while a `targetFor` parse failure is wrapped only by `withChunkContext`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `Map.Entry<String, String>` | Chunk key to object id; the key must parse as `x,y,z` and the id is handed to the reader unchanged. |
| `index` | `int` | Zero-based position in `chunkRefs`, used only for the `(n/total)` part of failure messages. |

### Returns
`void`

---

## addPendingRewriteTarget

### Signature
```java
private void addPendingRewriteTarget(RewriteTarget target)
```

### Description
Groups a mismatch by the server chunk containing `target.blockPos()` using `realChunkKey`, creating and registering a new group on first use so `pendingRewriteRealChunkKeys` preserves first-mismatch order. It appends the target to the group and increments `pendingRewriteCount`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `target` | `RewriteTarget` | Scan result to queue; non-null. |

### Returns
`void`

---

## rewriteTargets

### Signature
```java
private void rewriteTargets(String kind, long realChunkKey, List<RewriteTarget> targets) throws IOException
```

### Description
Notifies the mutation callback (`"rewrite diff real chunk"`), then applies every target inside `withPasteUpdateSuppression` and logs a debug line with the chunk description, target count, and number of blocks written. Any exception, including one from the notification itself, is wrapped in an `IOException` naming the operation, `kind`, the server chunk, and the commit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `kind` | `String` | Label for diagnostics and messages; the only value used today is `"diff"`. |
| `realChunkKey` | `long` | Packed server-chunk key from `realChunkKey(BlockPos)`. |
| `targets` | `List<RewriteTarget>` | Targets grouped for that server chunk; never null because the caller substitutes `List.of()`. |

### Returns
`void`

---

## rewriteTargetWithoutSuppression

### Signature
```java
private void rewriteTargetWithoutSuppression(RewriteTarget target) throws IOException
```

### Description
The per-block write, called only with block-update suppression active. In `CLEAR` mode it calls `LvcSemanticWorldApplier.clearBlock` and counts and marks the target only when that returns `true`; in `RESTORE` mode it decodes the payload with `decodeBlockEntity`, calls `restoreBlock` with `forceBlockEntityRefresh` set to whether bytes exist and `forceClientSync` set to `true`, then always increments `restoredBlocks` and increments `blockEntityRewrites` when payload bytes were present.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `target` | `RewriteTarget` | Block to write; its `state` is already parsed and its payload may be null. |

### Returns
`void`

---

## markRewrittenTarget

### Signature
```java
private void markRewrittenTarget(RewriteTarget target)
```

### Description
Records a written block: adds the packed world position to `authoritativeClientSyncPositions` (idempotent, since the scan already added it), calls `restoredPositionCallback.onRestoredPosition` with the project position, and inserts `target.coordinate().key()` into `rewrittenChunkKeys`, refreshing `changedChunks` from the set size when the key is new.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `target` | `RewriteTarget` | Target whose block was just written. |

### Returns
`void`

---

## targetFor

### Signature
```java
private RewriteTarget targetFor(LvcTrackedBlockCursor.StoredBlock block) throws IOException
```

### Description
Converts a cursor entry into a `RewriteTarget`. In `CLEAR` mode it returns the position with state string `"minecraft:air"`, no payload, and `Blocks.AIR.defaultBlockState()`, ignoring the stored state entirely; in `RESTORE` mode it keeps the stored state string and payload bytes and pre-parses the state with `LvcSemanticWorldApplier.parseRestoreBlockState`, which throws `IOException` for an unparseable state.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `block` | `LvcTrackedBlockCursor.StoredBlock` | Cursor entry carrying coordinate, indices, positions, state string, and optional payload. |

### Returns
`RewriteTarget` ready for comparison or rewriting.

---

## clearLiveEntities

### Signature
```java
private int clearLiveEntities(String reason) throws IOException
```

### Description
Delegates to `LvcSemanticWorldApplier.clearLiveEntitiesInTrackedArea` for the site's regions around `origin`, passing a notifier that calls `notifyWorldMutation("clear live entities")`. When entities were removed it adds them to `clearedEntities` and logs at info level; otherwise it logs at debug level. Both lines include the reason and the running total.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `reason` | `String` | Call-site label for the log line: `"initial rewrite"` or `"stored entity restore"`. |

### Returns
Number of unique non-player entities discarded by this call.

---

## notifyWorldMutation

### Signature
```java
private void notifyWorldMutation(String action) throws IOException
```

### Description
Invokes `mutationCallback.onWorldMutation()` so the owning task can persist the operation journal before the world changes. Any exception is wrapped in an `IOException` with the message `LVC <operation> failed before <action>`, preserving the original as the cause.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `String` | Short description of the impending mutation, such as `"rewrite diff real chunk"` or `"spawn stored entities"`. |

### Returns
`void`

---

## restoreStoredEntities

### Signature
```java
private void restoreStoredEntities() throws IOException
```

### Description
One-shot pass that re-reads every chunk reference and spawns its stored entities. It returns immediately if `storedEntitiesRestored` is already set, marks the guard before doing any work, skips chunks whose `entities()` list is empty, and calls the mutation callback before the spawn call while `spawnedEntities` is still `0`. It accumulates `LvcSemanticWorldApplier.spawnStoredEntitiesForChunk` results into `spawnedEntities`, and a final debug line reports chunks with entities, cleared count, and spawned count.

### Parameters
None.

### Returns
`void`

---

## addMismatchSample

### Signature
```java
private void addMismatchSample(String chunkKey, RewriteTarget target, BlockState currentState,
                               boolean stateMatches, boolean blockEntityMatches) throws IOException
```

### Description
Stops at `MISMATCH_SAMPLE_LIMIT` entries and counts later mismatches in `latestScanOmittedSamples`. Otherwise it classifies the mismatch as `"block-entity"` when only the payload differs and `"block-state"` otherwise, describes the server and stored side through `LvcTrackedBlockEntityPayload.describeWorld`/`describeStored` for payload mismatches or the state strings for state mismatches, and appends a one-line summary. The samples themselves are never logged; the scan-completion debug line prints only their count.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkKey` | `String` | LVC chunk key of the mismatch, included in the summary. |
| `target` | `RewriteTarget` | Expected state and position. |
| `currentState` | `BlockState` | State currently in the world. |
| `stateMatches` | `boolean` | Whether `isRestoredStateAcceptable` accepted the current state. |
| `blockEntityMatches` | `boolean` | Whether the tracked payload matched; only evaluated for a matching state in restore mode. |

### Returns
`void`

---

## withChunkContext

### Signature
```java
private IOException withChunkContext(String action, Map.Entry<String, String> entry, int index, Exception cause)
```

### Description
Builds the chunk-level failure message `LVC <operation> failed during <action> chunk <key> (<n>/<total>, object <id>, commit <commitId>)` and appends the cause message when it is non-blank. The returned `IOException` keeps `cause` as its cause so the original failure stays in the stack trace.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `String` | Operation label, `"scan"` in the current call site. |
| `entry` | `Map.Entry<String, String>` | Chunk reference being processed. |
| `index` | `int` | Zero-based index of the entry; the message reports `index + 1`. |
| `cause` | `Exception` | Failure to wrap. |

### Returns
`IOException` carrying the chunk context and the original cause.

---

## withPasteUpdateSuppression

### Signature
```java
private void withPasteUpdateSuppression(WorldMutation mutation) throws IOException
```

### Description
Reads Litematica's current `WorldUtils.shouldPreventBlockUpdates` flag, forces it to `true` for the duration of `mutation.run()`, and restores the previous value in a `finally` block. This wraps a whole server-chunk rewrite so block updates stay suppressed across all of its targets while the engine keeps its update suppression to one flag toggle per chunk.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mutation` | `WorldMutation` | Block of writes to run with suppression enabled; its `IOException` propagates unchanged. |

### Returns
`void`

---

## realChunkKey

### Signature
```java
private static long realChunkKey(BlockPos pos)
```

### Description
Converts a world position to the packed key of the server chunk that contains it, using `ChunkPos.pack` over the block's section coordinates. The engine uses this to group LVC-chunk mismatches by actual server chunk, which is the unit of update suppression.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | World position to map; non-null. |

### Returns
Packed server-chunk key (`x` in the low 32 bits, `z` in the high 32 bits).

---

## realChunkDescription

### Signature
```java
private static String realChunkDescription(long key)
```

### Description
Renders a packed server-chunk key as `x,z` for log and exception messages by narrowing the low and high halves back to `int`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `key` | `long` | Packed key produced by `realChunkKey`. |

### Returns
Human-readable `x,z` chunk description.

---

## ChunkReader (Interface)

### Signature
```java
@FunctionalInterface
public interface ChunkReader
{
    LvcChunk read(String objectId) throws IOException;
}
```

### Description
Nested functional interface that hides how a chunk object is obtained. The engine passes the object id from a `chunkRefs` entry, and implementations decode it from the prepared commit: `LvcSemanticClearTask`, `LvcSemanticDiscardTask`, and `LvcSemanticProjectOperations` read it from the repository or chunk cache, while `LvcSemanticCheckoutTask.Apply` reads it through its prepared checkout. The reader is called once per chunk in the scan and again per chunk that has entities in `restoreStoredEntities`, so a successful run reads some objects twice.

### Parameters
None.

### Returns
`ChunkReader`  -  the nested functional interface type.

---

## MutationCallback (Interface)

### Signature
```java
@FunctionalInterface
public interface MutationCallback
{
    void onWorldMutation() throws Exception;
}
```

### Description
Nested hook invoked before an impending world mutation so the owner can write the operation journal. `LvcSemanticCheckoutTask.Apply` and `LvcSemanticClearTask` bind their journal writers, `LvcSemanticDiscardTask` binds `prepareWorldMutation`, and `LvcSemanticProjectOperations` binds an empty lambda. It is called once per rewrite group, before a spawn call while `spawnedEntities` is still `0`, and just before the first entity of a sweep is discarded when that sweep finds anything to remove.

### Parameters
None.

### Returns
`MutationCallback`  -  the nested functional interface type.

---

## PositionCallback (Interface)

### Signature
```java
@FunctionalInterface
public interface PositionCallback
{
    void onRestoredPosition(LvcIntPosition projectPos);
}
```

### Description
Nested notification called once per written block with the project-space position. `LvcSemanticDiscardTask` binds `markAffectedRegions`, which adds the region containing the position to its affected-region set; the checkout, clear, and synchronous clear call sites pass `projectPos -> { }`. The hook lets a caller react to individual restored positions without the engine knowing about regions or a GUI.

### Parameters
None.

### Returns
`PositionCallback`  -  the nested functional interface type.

---

## WorldMutation (Interface)

### Signature
```java
@FunctionalInterface
private interface WorldMutation
{
    void run() throws IOException;
}
```

### Description
Private functional interface used only to pass the per-server-chunk write loop into `withPasteUpdateSuppression`. It may throw `IOException`, which the suppression wrapper lets propagate after restoring Litematica's flag.

### Parameters
None.

### Returns
`WorldMutation`  -  the private nested functional interface type.

---

## TargetMode (Enum)

### Signature
```java
public enum TargetMode
```

### Description
Nested enum choosing what a rewrite writes. It has no constructor and no methods; `scanChunk`, `targetFor`, and `rewriteTargetWithoutSuppression` branch on it.

| Constant | Meaning |
|----------|---------|
| `RESTORE` | Write the stored block state and block-entity payload for each queued mismatch. |
| `CLEAR` | Replace each queued tracked position with `minecraft:air` and ignore stored states and payloads. |

### Parameters
None.

### Returns
`TargetMode`  -  the enum type; one constant per rewrite strategy.

---

## Options (record)

### Signature
```java
public record Options(String operationName, String commitId, TargetMode targetMode,
                      boolean restoreBlockEntityOnlyChanges,
                      boolean restoreStoredEntities)
```

### Description
Nested record bundling the five constructor inputs that are not collaborators. It has no compact constructor and no validation, so the components are stored exactly as passed; the factory methods below are the intended construction path. `operationName` and `commitId` affect only messages and diagnostics, while `targetMode`, `restoreBlockEntityOnlyChanges`, and `restoreStoredEntities` drive behavior.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `operationName` | `String` | Diagnostic prefix, e.g. `"checkout"`. |
| `commitId` | `String` | Commit identifier used in log and error text. |
| `targetMode` | `TargetMode` | `RESTORE` or `CLEAR`. |
| `restoreBlockEntityOnlyChanges` | `boolean` | Enables payload comparison when the block state matches. |
| `restoreStoredEntities` | `boolean` | Enables respawning stored entities. |

### Returns
`Options` instance.

---

## checkout

### Signature
```java
public static Options checkout(String commitId)
```

### Description
Returns the restore options used by `LvcSemanticCheckoutTask.Apply`: operation name `"checkout"`, `TargetMode.RESTORE`, payload comparison enabled, and stored-entity restore enabled. The commit id is copied into the record unchanged and is used only for diagnostics.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Target commit name; usually `checkout.targetCommit.getName()`. |

### Returns
`Options` configured for a checkout restore.

---

## discard

### Signature
```java
public static Options discard(String commitId)
```

### Description
Returns the restore options used by `LvcSemanticDiscardTask`; the configuration is identical to `checkout(commitId)` except that the operation name is `"discard"`. It therefore restores blocks, compares payloads when the state already matches, and respawns stored entities.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Commit being restored; used only in messages. |

### Returns
`Options` configured for a discard restore.

---

## clear

### Signature
```java
public static Options clear()
```

### Description
Returns the clear options: operation name `"clear"`, commit id `"<clear>"`, `TargetMode.CLEAR`, and both entity/payload flags off. The flags are moot because a clear ignores stored states and never spawns entities, but they document that a clear is not a restore.

### Parameters
None.

### Returns
`Options` configured for a clear.

---

## Phase (Enum)

### Signature
```java
private enum Phase
```

### Description
Private enum holding the state machine's cursor and the HUD label returned by `phaseLabel()`. Its constructor stores the label and the declaration order matches the runtime order; `processNextStep()` and `currentProgress()` switch over the constants, so adding a phase requires extending those switches.

| Constant | Label | Role |
|----------|-------|------|
| `INITIAL_SCAN` | `"scan"` | Compares stored blocks with the world, one LVC chunk per step. |
| `INITIAL_REWRITE` | `"rewrite diffs"` | Applies queued mismatches, one server chunk per step. |
| `RESTORE_ENTITIES` | `"restore entities"` | Clears entities again and optionally respawns stored ones. |
| `CLIENT_SYNC` | `"sync client"` | Schedules the authoritative client resync. |
| `COMPLETE` | `"complete"` | Terminal state; `processNextStep()` returns `true`. |

### Parameters
None.

### Returns
`Phase`  -  the private enum type used as the state cursor.

---

## RewriteTarget (record)

### Signature
```java
private record RewriteTarget(LvcChunkCoordinate coordinate, int maskIndex, int trackedOrdinal,
                             LvcIntPosition projectPos, BlockPos blockPos, String blockState,
                             @Nullable byte[] blockEntityBytes, BlockState state)
```

### Description
Private record describing one block to compare or write. `blockEntityBytes` is nullable and the record's accessor returns a clone of the stored array, so callers cannot mutate the queued payload; `state` is the pre-parsed target state (`Blocks.AIR.defaultBlockState()` in clear mode), and `coordinate`, `maskIndex`, and `trackedOrdinal` are retained for diagnostics and failure context.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | LVC chunk that contained the block. |
| `maskIndex` | `int` | Index in the chunk's tracked mask. |
| `trackedOrdinal` | `int` | Ordinal among tracked positions, used to look up the palette entry. |
| `projectPos` | `LvcIntPosition` | Project-space position passed to the position callback. |
| `blockPos` | `BlockPos` | World position to read or write. |
| `blockState` | `String` | Canonical stored state string, `"minecraft:air"` in clear mode. |
| `blockEntityBytes` | `byte[]` | Stored canonical block-entity payload, or `null` when the block has none. |
| `state` | `BlockState` | Parsed target state. |

### Returns
`RewriteTarget` instance.

---

## See Also

- **Software Detailed Design:** [LvcSemanticRestoreEngine_SDD.md](./LvcSemanticRestoreEngine_SDD.md)
