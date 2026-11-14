# LvcSemanticCheckoutTask

> **Software Detailed Documentation:** [LvcSemanticCheckoutTask_SDD.md](./LvcSemanticCheckoutTask_SDD.md)  
> **Source File:** [LvcSemanticCheckoutTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticCheckoutTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticCheckoutTask (Constructor)](#lvcsemanticcheckouttask-constructor)
- [prepareLatestCommitDelete](#preparelatestcommitdelete)
- [Preflight (class)](#preflight-class)
- [Preflight (Constructor)](#preflight-constructor)
- [init (Preflight)](#init-preflight)
- [step (Preflight)](#step-preflight)
- [result (Preflight)](#result-preflight)
- [stop (Preflight)](#stop-preflight)
- [updateProgressHud (Preflight)](#updateprogresshud-preflight)
- [compareChunk](#comparechunk)
- [logMismatchSamples](#logmismatchsamples)
- [scheduleCurrentMismatchClientSync](#schedulecurrentmismatchclientsync)
- [requirePrepared](#requireprepared)
- [closePreparedIfOwned](#closepreparedifowned)
- [Apply (class)](#apply-class)
- [Apply (Constructor)](#apply-constructor)
- [Apply (Constructor: target branch)](#apply-constructor-target-branch)
- [Apply (Constructor: previous head and branch)](#apply-constructor-previous-head-and-branch)
- [Apply (Constructor: full)](#apply-constructor-full)
- [init (Apply)](#init-apply)
- [step (Apply)](#step-apply)
- [executionDeadlineNanos](#executiondeadlinenanos)
- [shouldContinueWithinTick](#shouldcontinuewithintick)
- [result (Apply)](#result-apply)
- [stop (Apply)](#stop-apply)
- [updateProgressHud (Apply)](#updateprogresshud-apply)
- [requireRestoreEngine](#requirerestoreengine)
- [writeJournalAndMoveGit](#writejournalandmovegit)
- [markWorldMutation](#markworldmutation)
- [writeJournalIfNeeded](#writejournalifneeded)
- [PreparedCheckout (class)](#preparedcheckout-class)
- [PreparedCheckout (Constructor)](#preparedcheckout-constructor)
- [close](#close)
- [world](#world)
- [targetCommitId](#targetcommitid)
- [currentCommitId](#currentcommitid)
- [currentBranchName](#currentbranchname)
- [targetShortCommitId](#targetshortcommitid)
- [regionCount](#regioncount)
- [readChunk](#readchunk)
- [chunkCacheStats](#chunkcachestats)
- [worldPos](#worldpos)
- [PreflightResult (record)](#preflightresult-record)
- [hasUncommittedChanges](#hasuncommittedchanges)
- [DiffSummary (record)](#diffsummary-record)
- [changedBlocks (DiffSummary)](#changedblocks-diffsummary)
- [clean](#clean)
- [Result (record)](#result-record)
- [Phase (enum)](#phase-enum)
- [Phase (Constructor)](#phase-constructor)
- [DiffStats (class)](#diffstats-class)
- [changedBlocks (DiffStats)](#changedblocks-diffstats)
- [toSummary](#tosummary)
- [addSample](#addsample)
- [addClientSyncPosition](#addclientsyncposition)
- [PreflightMismatchSample (record)](#preflightmismatchsample-record)
- [summary](#summary)
- [unionChunkKeys](#unionchunkkeys)
- [withChunkContext](#withchunkcontext)
- [localBranchName](#localbranchname)
- [normalizeNullable](#normalizenullable)
- [See Also](#see-also)


## Usage

`LvcSemanticCheckoutTask` implements the direct-world LVC checkout: it opens a semantic repository, resolves the current `HEAD` and a target commit, compares the live server world against both manifests chunk by chunk, then moves the Git working tree and restores the target site's blocks. `LvcCheckoutWorkflow` schedules [`Preflight`](#preflight-class) first, inspects the returned [`PreflightResult`](#preflightresult-record), and hands the still-open [`PreparedCheckout`](#preparedcheckout-class) to [`Apply`](#apply-class) only when the world has no unsaved changes. `LvcVersionDeleteWorkflow` instead calls `prepareLatestCommitDelete` and an `Apply` configured with `LvcOperationJournal.Operation.DELETE_VERSION` to reset the current branch to the latest version's parent commit. Both task classes run on the server tick and require a `ServerLevel`; the caller owns every `PreparedCheckout` and must either close it or pass it to `Apply`, and no other repository mutation may run concurrently.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticCheckoutTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticCheckoutTask.java
skinparam packageStyle rectangle

rectangle "LvcSemanticCheckoutTask.java" <<FileLevel>> as file_LvcSemanticCheckoutTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticCheckoutTask {
    component "LvcSemanticCheckoutTask.java::<b>Apply()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticCheckoutTask.java::<b>DiffSummary()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticCheckoutTask.java::<b>LvcSemanticCheckoutTask()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticCheckoutTask.java::<b>Preflight()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticCheckoutTask.java::<b>PreflightMismatchSample()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticCheckoutTask.java::<b>PreflightResult()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticCheckoutTask.java::<b>PreparedCheckout()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticCheckoutTask.java::<b>Result()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticCheckoutTask.java::<b>addClientSyncPosition()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticCheckoutTask.java::<b>addSample()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticCheckoutTask.java::<b>changedBlocks()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticCheckoutTask.java::<b>chunkCacheStats()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticCheckoutTask.java::<b>clean()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticCheckoutTask.java::<b>close()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticCheckoutTask.java::<b>closePreparedIfOwned()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticCheckoutTask.java::<b>compareChunk()</b>" <<FunctionLevel>> as m_16
    component "LvcSemanticCheckoutTask.java::<b>currentBranchName()</b>" <<FunctionLevel>> as m_17
    component "LvcSemanticCheckoutTask.java::<b>currentCommitId()</b>" <<FunctionLevel>> as m_18
    component "LvcSemanticCheckoutTask.java::<b>executionDeadlineNanos()</b>" <<FunctionLevel>> as m_19
    component "LvcSemanticCheckoutTask.java::<b>hasUncommittedChanges()</b>" <<FunctionLevel>> as m_20
    component "LvcSemanticCheckoutTask.java::<b>init()</b>" <<FunctionLevel>> as m_21
    component "LvcSemanticCheckoutTask.java::<b>localBranchName()</b>" <<FunctionLevel>> as m_22
    component "LvcSemanticCheckoutTask.java::<b>logMismatchSamples()</b>" <<FunctionLevel>> as m_23
    component "LvcSemanticCheckoutTask.java::<b>markWorldMutation()</b>" <<FunctionLevel>> as m_24
    component "LvcSemanticCheckoutTask.java::<b>normalizeNullable()</b>" <<FunctionLevel>> as m_25
    component "LvcSemanticCheckoutTask.java::<b>prepareLatestCommitDelete()</b>" <<FunctionLevel>> as m_26
    component "LvcSemanticCheckoutTask.java::<b>readChunk()</b>" <<FunctionLevel>> as m_27
    component "LvcSemanticCheckoutTask.java::<b>regionCount()</b>" <<FunctionLevel>> as m_28
    component "LvcSemanticCheckoutTask.java::<b>requirePrepared()</b>" <<FunctionLevel>> as m_29
    component "LvcSemanticCheckoutTask.java::<b>requireRestoreEngine()</b>" <<FunctionLevel>> as m_30
    component "LvcSemanticCheckoutTask.java::<b>result()</b>" <<FunctionLevel>> as m_31
    component "LvcSemanticCheckoutTask.java::<b>scheduleCurrentMismatchClientSync()</b>" <<FunctionLevel>> as m_32
    component "LvcSemanticCheckoutTask.java::<b>shouldContinueWithinTick()</b>" <<FunctionLevel>> as m_33
    component "LvcSemanticCheckoutTask.java::<b>step()</b>" <<FunctionLevel>> as m_34
    component "LvcSemanticCheckoutTask.java::<b>stop()</b>" <<FunctionLevel>> as m_35
    component "LvcSemanticCheckoutTask.java::<b>summary()</b>" <<FunctionLevel>> as m_36
    component "LvcSemanticCheckoutTask.java::<b>targetCommitId()</b>" <<FunctionLevel>> as m_37
    component "LvcSemanticCheckoutTask.java::<b>targetShortCommitId()</b>" <<FunctionLevel>> as m_38
    component "LvcSemanticCheckoutTask.java::<b>toSummary()</b>" <<FunctionLevel>> as m_39
    component "LvcSemanticCheckoutTask.java::<b>unionChunkKeys()</b>" <<FunctionLevel>> as m_40
    component "LvcSemanticCheckoutTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_41
    component "LvcSemanticCheckoutTask.java::<b>withChunkContext()</b>" <<FunctionLevel>> as m_42
    component "LvcSemanticCheckoutTask.java::<b>world()</b>" <<FunctionLevel>> as m_43
    component "LvcSemanticCheckoutTask.java::<b>worldPos()</b>" <<FunctionLevel>> as m_44
    component "LvcSemanticCheckoutTask.java::<b>writeJournalAndMoveGit()</b>" <<FunctionLevel>> as m_45
    component "LvcSemanticCheckoutTask.java::<b>writeJournalIfNeeded()</b>" <<FunctionLevel>> as m_46
  }
}

cloud "LvcCommitChunkCache()" as ext_1
cloud "LvcSemanticRestoreEngine()" as ext_18
cloud "LvcUserActionException()" as ext_21
cloud "blockEntityBytes()" as ext_5
cloud "blockEntityRewrites()" as ext_35
cloud "blockState()" as ext_7
cloud "blockStateString()" as ext_10
cloud "changedChunks()" as ext_34
cloud "checkout()" as ext_19
cloud "checkoutBranchAndResetToCommit()" as ext_48
cloud "checkoutBranchToWorkingTree()" as ext_49
cloud "checkoutCommitToWorkingTree()" as ext_50
cloud "clear()" as ext_41
cloud "clearedEntities()" as ext_36
cloud "currentProgress()" as ext_44
cloud "currentTotal()" as ext_45
cloud "debug()" as ext_16
cloud "defaultSiteId()" as ext_24
cloud "delete()" as ext_32
cloud "describeStored()" as ext_12
cloud "describeWorld()" as ext_13
cloud "fromList()" as ext_28
cloud "getDisplayName()" as ext_42
cloud "handle()" as ext_17
cloud "info()" as ext_20
cloud "isRestoredStateAcceptable()" as ext_9
cloud "matches()" as ext_11
cloud "offset()" as ext_46
cloud "origin()" as ext_29
cloud "parse()" as ext_3
cloud "parseRestoreBlockState()" as ext_8
cloud "phaseLabel()" as ext_43
cloud "processNextStep()" as ext_40
cloud "read()" as ext_30
cloud "readCommitManifest()" as ext_23
cloud "requireSitePlacement()" as ext_26
cloud "resetWorkingTreeToHead()" as ext_47
cloud "resolveHead()" as ext_22
cloud "restoredBlocks()" as ext_33
cloud "schedule()" as ext_38
cloud "serverTickAwareDeadlineNanos()" as ext_15
cloud "shouldYieldAfterStep()" as ext_39
cloud "site()" as ext_25
cloud "spawnedEntities()" as ext_37
cloud "stats()" as ext_2
cloud "storedBlocks()" as ext_4
cloud "validatePlacementDimension()" as ext_27
cloud "validateRestoreTarget()" as ext_6
cloud "withPositionContext()" as ext_14
cloud "write()" as ext_31
cloud "writeCheckout()" as ext_52
cloud "writeDeleteVersion()" as ext_51

m_1 <--> m_25
m_2 <--> m_11
m_2 <--> m_13
m_5 <--> m_36
m_6 <--> m_20
m_6 <--> m_13
m_7 --> ext_1
m_12 --> ext_2
m_13 <--> m_11
m_14 --> m_14
m_15 --> m_14
m_16 --> ext_3
m_16 --> ext_4
m_16 --> ext_5
m_16 --> ext_6
m_16 --> ext_7
m_16 --> ext_8
m_16 --> ext_9
m_16 --> m_10
m_16 <--> m_5
m_16 --> ext_10
m_16 --> m_9
m_16 --> ext_11
m_16 --> ext_12
m_16 --> ext_13
m_16 --> ext_14
m_16 <--> m_42
m_19 --> ext_15
m_20 <--> m_13
m_21 --> ext_16
m_21 --> ext_17
m_21 --> ext_18
m_21 <--> m_27
m_21 --> ext_19
m_21 --> m_41
m_23 --> ext_20
m_23 --> ext_17
m_23 <--> m_36
m_23 <--> m_11
m_24 --> m_46
m_26 --> ext_21
m_26 --> ext_22
m_26 <--> m_22
m_26 --> ext_23
m_26 --> ext_24
m_26 --> ext_25
m_26 --> ext_26
m_26 --> ext_27
m_26 --> m_7
m_26 --> ext_28
m_26 --> ext_29
m_26 --> ext_16
m_26 <--> m_40
m_26 --> m_14
m_27 --> ext_30
m_31 --> ext_31
m_31 --> ext_32
m_31 <--> m_12
m_31 <--> m_30
m_31 --> ext_16
m_31 --> ext_17
m_31 --> ext_33
m_31 --> ext_34
m_31 --> ext_35
m_31 --> ext_36
m_31 --> ext_37
m_31 --> m_8
m_32 --> ext_38
m_32 --> ext_20
m_32 --> ext_17
m_33 --> ext_39
m_34 --> m_45
m_34 <--> m_30
m_34 --> ext_40
m_35 --> m_35
m_35 --> m_14
m_39 <--> m_2
m_41 --> ext_41
m_41 --> ext_42
m_41 --> ext_43
m_41 --> ext_44
m_41 --> ext_45
m_41 --> ext_33
m_44 --> ext_46
m_45 --> m_46
m_45 --> ext_16
m_45 --> ext_17
m_45 --> ext_47
m_45 --> ext_48
m_45 --> ext_49
m_45 --> ext_50
m_46 --> ext_51
m_46 --> ext_52
@enduml
```

PlantUML sources: [light theme](LvcSemanticCheckoutTask_decomposition_light.puml) · [dark theme](LvcSemanticCheckoutTask_decomposition_dark.puml)

---

## Fields

- `PREFLIGHT_MISMATCH_SAMPLE_LIMIT` (`int`)  -  Maximum number of mismatch samples kept per diff, `8`; mismatches beyond the limit still increment the counters but are not sampled.

---

## LvcSemanticCheckoutTask (Constructor)

### Signature
```java
private LvcSemanticCheckoutTask()
```

### Description
Private no-op constructor that keeps this holder of static helpers and nested task types non-instantiable.

### Parameters
None.

### Returns
`LvcSemanticCheckoutTask` instance.

---

## prepareLatestCommitDelete

### Signature
```java
public static PreparedCheckout prepareLatestCommitDelete(LvcOperationHandle handle, Path repositoryDirectory,
                                                             Level world) throws Exception
```

### Description
Opens the repository, resolves `HEAD` and its first parent, and reads both manifests so that a version delete can start from a fully resolved [`PreparedCheckout`](#preparedcheckout-class) instead of a preflight scan. It rejects a non-`ServerLevel` with `LvcUserActionException(NO_AUTHORITATIVE_WORLD)`, a missing `HEAD` with `LvcUserActionException(MISSING_HEAD)`, a root commit with `IOException("Cannot delete the only version")`, a detached or non-local `HEAD` with `IOException("LVC repository is not on a local branch")`, a target manifest that lacks the current site id with `IllegalArgumentException` from `LvcManifest.site`, and a site placed in another dimension with `LvcUserActionException(WRONG_DIMENSION)`. On any failure the opened `RevWalk` and `Git` handles are closed before the exception is rethrown; on success the caller takes ownership of the returned checkout.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle used for diagnostics and stored in the checkout; non-null. |
| `repositoryDirectory` | `Path` | Semantic repository working tree containing `.git`; non-null and openable by JGit. |
| `world` | `Level` | World that will receive the restore; must be a `ServerLevel` whose dimension matches the site placement. |

### Returns
`PreparedCheckout`  -  open checkout carrying the resolved `HEAD` and parent commits, their manifests, branch name, placement and origin; the caller must close it or pass it to `Apply`.

---

## Preflight (class)

### Signature
```java
public static final class Preflight extends LvcChunkedTaskBase<PreflightResult>
```

### Description
Nested chunked task that compares the live server world against both the current and the target manifest before anything is mutated. It owns the JGit handles through its nullable `prepared` field, accumulates per-side results in two [`DiffStats`](#diffstats-class) instances, and passes the [`PreparedCheckout`](#preparedcheckout-class) out through [`PreflightResult`](#preflightresult-record); its other state is `repositoryDirectory`, `world`, `targetCommitId`, the sorted `preflightChunkKeys` union, `nextChunkIndex`, `hasGitChanges` and the `handoff` flag that transfers checkout ownership.

### Parameters
None.

### Returns
`Preflight`  -  the nested preflight task type.

---

## Preflight (Constructor)

### Signature
```java
public Preflight(LvcOperationHandle handle, Path repositoryDirectory, Level world, String targetCommitId,
                 LvcTaskCallbacks<PreflightResult> callbacks)
```

### Description
Initializes the chunked base with the display name `"LVC Checkout Preflight"`, `releaseLockOnSuccess=false`  -  the operation lock must survive the handoff so that `Apply` or the caller releases it  -  and `LITEMATICA_VERIFIER_BUDGET_NANOS` (`50_000_000L`, a 50 ms tick window). It then null-checks `repositoryDirectory`, `world` and `targetCommitId` (the base constructor already checked `handle` and `callbacks`); nothing is opened, resolved or read until `init()` runs.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle for diagnostics and task registration; non-null. |
| `repositoryDirectory` | `Path` | Repository working tree to preflight; non-null. |
| `world` | `Level` | Target world; must be a `ServerLevel` by the time `init()` runs. |
| `targetCommitId` | `String` | Revision expression passed to `LvcGitTreeReader.resolveCommit`; non-null and resolved in `init()`. |
| `callbacks` | `LvcTaskCallbacks<PreflightResult>` | Success, failure and abort callbacks delivered on the client thread. |

### Returns
`Preflight` instance.

---

## init (Preflight)

### Signature
```java
public void init()
```

### Description
Opens `Git` and a `RevWalk`, resolves `HEAD` with `LvcRepository.resolveHead`, parses both commits (`LvcGitTreeReader.resolveCommit` for the target), reads both manifests with `LvcSemanticRepository.readCommitManifest`, takes the default site id, requires the tracking placement and validates its dimension. It then constructs the `PreparedCheckout`, computes the sorted union of both manifests' chunk keys, records `LvcGitBranchOps.hasUncommittedChanges` in `hasGitChanges` and in the checkout's `gitChanges` flag, logs the resolved coordinates and refreshes the HUD. Any exception closes the still-owned JGit handles, closes a partially built checkout and fails the task through `fail(Exception)` rather than propagating.

### Parameters
None.

### Returns
`void`

---

## step (Preflight)

### Signature
```java
protected boolean step() throws Exception
```

### Description
Processes one chunk key per call. If every key in `preflightChunkKeys` has been visited, it logs the diff totals and chunk-cache statistics, emits the collected mismatch samples, queues a client resync for the current-manifest mismatches and returns `true`; otherwise it reads the current site's chunk for that key (when present) with the `"current"` label and the target site's chunk with the `"target"` label, increments `nextChunkIndex` and returns `false`.

### Parameters
None.

### Returns
`boolean`  -  `true` once the preflight is complete, `false` while chunks remain.

---

## result (Preflight)

### Signature
```java
protected PreflightResult result()
```

### Description
Sets `handoff = true` and builds the `PreflightResult` from the prepared checkout, both diff summaries and `hasGitChanges`. Setting the flag is what stops `stop()` from closing the checkout, so the returned `prepared` component must be closed by the caller or consumed by `Apply`.

### Parameters
None.

### Returns
[`PreflightResult`](#preflightresult-record)  -  the open checkout plus the two diff summaries and the Git-dirty flag.

---

## stop (Preflight)

### Signature
```java
public void stop()
```

### Description
Calls the base implementation (callback delivery and lock release) and then closes the prepared checkout unless ownership was handed off in `result()`. A task that fails or is aborted therefore releases its JGit handles itself.

### Parameters
None.

### Returns
`void`

---

## updateProgressHud (Preflight)

### Signature
```java
protected void updateProgressHud()
```

### Description
Rebuilds the info HUD with a bold `getDisplayName()` title and one translated line, `gitmatica.gui.label.lvc_project.task_chunks`, showing the number of scanned chunk keys (`nextChunkIndex`) against the total.

### Parameters
None.

### Returns
`void`

---

## compareChunk

### Signature
```java
private void compareChunk(PreparedCheckout checkout, RevCommit commit, String chunkKey, String objectId,
                          LvcChunk chunk, DiffStats stats, String label,
                          boolean detectBlockEntityOnlyChanges, boolean syncStateMismatches) throws IOException
```

### Description
Walks the stored blocks of one chunk with `LvcTrackedBlockCursor.storedBlocks` and compares each against the live world. It validates the restore target, parses the stored block state, compares it with `LvcSemanticWorldApplier.isRestoredStateAcceptable`, and records a `"block-state"` sample on mismatch; when `detectBlockEntityOnlyChanges` is set and the state matches, it additionally compares the stored payload with `LvcTrackedBlockEntityPayload.matches` and records a `"block-entity"` sample. Mismatches increment `stateMismatches` or `blockEntityMismatches`, optionally queue the position for client sync, and mark the chunk dirty; block-level failures are wrapped by `LvcSemanticWorldApplier.withPositionContext` and chunk-level failures by `withChunkContext`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `checkout` | [`PreparedCheckout`](#preparedcheckout-class) | Checkout providing the world, origin and chunk reads; non-null. |
| `commit` | `RevCommit` | Commit whose chunk is being read; used for error context and passed to `readChunk`. |
| `chunkKey` | `String` | Chunk key in `x,y,z` form, parsed by `LvcChunkCoordinate.parse`. |
| `objectId` | `String` | Stored object id for this chunk in `commit`; used for error context. |
| `chunk` | [`LvcChunk`](../model/LvcChunk.md) | Decoded chunk content whose tracked mask defines the visited blocks. |
| `stats` | [`DiffStats`](#diffstats-class) | Accumulator for the side being compared; non-null. |
| `label` | `String` | Sample/diagnostic label, `"current"` or `"target"`. |
| `detectBlockEntityOnlyChanges` | `boolean` | Whether to compare block-entity payloads when the block state already matches. |
| `syncStateMismatches` | `boolean` | Whether state-mismatch positions are queued for an authoritative client resync. |

### Returns
`void`

---

## logMismatchSamples

### Signature
```java
private void logMismatchSamples(String label, DiffStats stats)
```

### Description
Returns immediately when no sample was collected. Otherwise it logs each retained sample at info level with `sample.summary()` (`"[label] [kind] chunk ... expected ..., server ..."`), then logs the count of changed blocks that were omitted because of `PREFLIGHT_MISMATCH_SAMPLE_LIMIT`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `label` | `String` | Log prefix identifying the manifest side, `"current"` or `"target"`. |
| `stats` | [`DiffStats`](#diffstats-class) | Diff accumulator holding the samples and counters; non-null. |

### Returns
`void`

---

## scheduleCurrentMismatchClientSync

### Signature
```java
private void scheduleCurrentMismatchClientSync(PreparedCheckout checkout)
```

### Description
Returns when the current diff queued no state-mismatch positions. Otherwise it calls `LvcAuthoritativeClientSyncTask.schedule(checkout.world, currentDiff.clientSyncPositions)` so the server resends the affected blocks, then logs the number of positions and state mismatches. Only the current manifest queues positions; the target diff is diagnostic.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `checkout` | [`PreparedCheckout`](#preparedcheckout-class) | Checkout supplying the `ServerLevel` for the sync task. |

### Returns
`void`

---

## requirePrepared

### Signature
```java
private PreparedCheckout requirePrepared()
```

### Description
Returns the prepared checkout or throws `NullPointerException("prepared")` when `init()` has not produced one.

### Parameters
None.

### Returns
[`PreparedCheckout`](#preparedcheckout-class)  -  the resolved checkout; never `null`.

---

## closePreparedIfOwned

### Signature
```java
private void closePreparedIfOwned()
```

### Description
Closes and clears the prepared checkout when the task did not hand it off through `result()`. The second guard (the null check) makes repeated calls safe, including from both `stop()` and the `init()` failure path.

### Parameters
None.

### Returns
`void`

---

## Apply (class)

### Signature
```java
public static final class Apply extends LvcChunkedTaskBase<Result>
```

### Description
Nested chunked task that performs the checkout itself: on its first step it writes the operation journal and moves the Git working tree, then delegates all block and entity restoration to a [`LvcSemanticRestoreEngine`](./LvcSemanticRestoreEngine.md). It holds the checkout, the optional target branch, two optional journal overrides, the reset/journal-operation flags, a snapshot of the target chunk refs and the phase label used before the engine exists; `journalWritten`, `gitMoved` and `restoreEngine` make the two-phase start idempotent.

### Parameters
None.

### Returns
`Apply`  -  the nested apply task type.

---

## Apply (Constructor)

### Signature
```java
public Apply(LvcOperationHandle handle, PreparedCheckout checkout, LvcTaskCallbacks<Result> callbacks)
```

### Description
Convenience constructor that delegates with a `null` target branch and no journal overrides, so the task checks out the target commit detached, records `LvcOperationJournal.Operation.CHECKOUT` and uses the display name `"LVC Checkout"`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle for diagnostics and lock management; non-null. |
| `checkout` | [`PreparedCheckout`](#preparedcheckout-class) | Resolved checkout whose target is applied; non-null and closed by this task. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Success, failure and abort callbacks delivered on the client thread. |

### Returns
`Apply` instance.

---

## Apply (Constructor: target branch)

### Signature
```java
public Apply(LvcOperationHandle handle, PreparedCheckout checkout, @Nullable String targetBranchName,
             LvcTaskCallbacks<Result> callbacks)
```

### Description
Delegates to the full constructor with no previous-head or previous-branch overrides, `resetTargetBranchToCommit=false`, `LvcOperationJournal.Operation.CHECKOUT` and the display name `"LVC Checkout"`. A non-blank `targetBranchName` selects a branch checkout instead of a detached commit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle for diagnostics and lock management; non-null. |
| `checkout` | [`PreparedCheckout`](#preparedcheckout-class) | Resolved checkout whose target is applied; non-null. |
| `targetBranchName` | `String` | Branch to check out, or `null`/blank to check out the commit detached. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Success, failure and abort callbacks. |

### Returns
`Apply` instance.

---

## Apply (Constructor: previous head and branch)

### Signature
```java
public Apply(LvcOperationHandle handle, PreparedCheckout checkout, @Nullable String targetBranchName,
             @Nullable String previousHeadOverride, @Nullable String previousBranchOverride,
             LvcTaskCallbacks<Result> callbacks)
```

### Description
Delegates to the full constructor with `resetTargetBranchToCommit=false`, `LvcOperationJournal.Operation.CHECKOUT` and the display name `"LVC Checkout"`. The two overrides replace the checkout's current commit id and branch name in the journal's `previousHead`/`previousBranch` fields.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle for diagnostics and lock management; non-null. |
| `checkout` | [`PreparedCheckout`](#preparedcheckout-class) | Resolved checkout whose target is applied; non-null. |
| `targetBranchName` | `String` | Branch to check out, or `null`/blank for a detached commit checkout. |
| `previousHeadOverride` | `String` | Journal `previousHead` value; blank is normalized to `null`, which falls back to the current commit id. |
| `previousBranchOverride` | `String` | Journal `previousBranch` value; blank is normalized to `null`, which falls back to the checkout's branch name. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Success, failure and abort callbacks. |

### Returns
`Apply` instance.

---

## Apply (Constructor: full)

### Signature
```java
public Apply(LvcOperationHandle handle, PreparedCheckout checkout, @Nullable String targetBranchName,
             @Nullable String previousHeadOverride, @Nullable String previousBranchOverride,
             boolean resetTargetBranchToCommit, LvcOperationJournal.Operation journalOperation,
             String displayName, LvcTaskCallbacks<Result> callbacks)
```

### Description
Initializes the base with `releaseLockOnSuccess=true` and the 60 ms `LITEMATICA_DIRECT_PASTE_BUDGET_NANOS` window, trims `targetBranchName` (blank becomes `null`), normalizes both overrides through `normalizeNullable`, and snapshots `checkout.targetSite.fullHashes()` entries into `chunkRefs`. It null-checks `checkout` and `journalOperation` and leaves the checkout open until `stop()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle for diagnostics and lock management; non-null. |
| `checkout` | [`PreparedCheckout`](#preparedcheckout-class) | Resolved checkout whose target is applied and closed on stop; non-null. |
| `targetBranchName` | `String` | Branch to check out; `null` or blank checks the target commit out detached. |
| `previousHeadOverride` | `String` | Journal `previousHead`; `null`/blank falls back to `checkout.currentCommitId()`. |
| `previousBranchOverride` | `String` | Journal `previousBranch`; `null`/blank falls back to `checkout.currentBranchName()`. |
| `resetTargetBranchToCommit` | `boolean` | When `true`, the target branch is checked out and hard-reset to the target commit; otherwise the branch is only checked out. |
| `journalOperation` | `LvcOperationJournal.Operation` | Operation recorded in the journal and used as the refresh-marker reason; non-null. |
| `displayName` | `String` | Task and HUD name, e.g. `"LVC Checkout"`. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Success, failure and abort callbacks. |

### Returns
`Apply` instance.

---

## init (Apply)

### Signature
```java
public void init()
```

### Description
Logs the target commit, branch, chunk and region counts, then constructs the restore engine over `checkout.world`, `checkout.targetSite`, `checkout.origin` and `chunkRefs`, with a chunk reader bound to `checkout.readChunk(targetCommit, objectId)`, `this::markWorldMutation` as the pre-mutation journal hook, a no-op restored-position callback and `LvcSemanticRestoreEngine.Options.checkout(targetCommitId)`. Finally it refreshes the HUD. No Git or world mutation happens here.

### Parameters
None.

### Returns
`void`

---

## step (Apply)

### Signature
```java
protected boolean step() throws Exception
```

### Description
The first call performs `writeJournalAndMoveGit()`, switches `phase` to `Phase.RESTORE` and returns `false`; every later call delegates to `restoreEngine.processNextStep()` and returns its completion flag. The engine walks its own phases (initial scan, diff rewrites, stored-entity restore, authoritative client sync) and signals completion only after those phases finish.

### Parameters
None.

### Returns
`boolean`  -  `true` when the restore engine reports completion, `false` otherwise.

---

## executionDeadlineNanos

### Signature
```java
protected long executionDeadlineNanos()
```

### Description
Returns `serverTickAwareDeadlineNanos(checkout.world, LITEMATICA_DIRECT_PASTE_BUDGET_NANOS)`, i.e. the current nanos plus `max(0, 60 ms - last vanilla tick time)`, so the task shortens its own tick window when the server tick already consumed time.

### Parameters
None.

### Returns
`long`  -  absolute nanosecond deadline for the current tick slice.

---

## shouldContinueWithinTick

### Signature
```java
protected boolean shouldContinueWithinTick()
```

### Description
Returns `false` only when a restore engine exists and reports `shouldYieldAfterStep()`, allowing a phase to stop after a single step. `LvcSemanticRestoreEngine` clears that flag at the start of every step and no code path currently sets it, so the method returns `true` in practice; the guard keeps the loop responsive if the engine ever throttles a phase.

### Parameters
None.

### Returns
`boolean`  -  `true` unless the engine asked to yield.

---

## result (Apply)

### Signature
```java
protected Result result() throws Exception
```

### Description
Writes the refresh marker with `journalOperation.name().toLowerCase(Locale.ROOT)` as the reason and the target commit id, deletes the operation journal, logs the engine's block and entity counters with the chunk-cache statistics, and returns a `Result` built from the target commit id, target region count, `restoredBlocks` and `blockEntityRewrites`. If writing the marker throws, the journal is left in place for recovery; if deleting the journal throws, the task fails even though the world and Git are already updated.

### Parameters
None.

### Returns
[`Result`](#result-record)  -  the completed checkout's commit id, region count and restore counters.

---

## stop (Apply)

### Signature
```java
public void stop()
```

### Description
Calls the base stop (callback delivery and lock release) and then `checkout.close()` in a `finally` block, so the JGit handles are released whether the task succeeded, failed or was aborted. `PreparedCheckout.close()` is idempotent, so a caller that already closed the checkout is unaffected.

### Parameters
None.

### Returns
`void`

---

## updateProgressHud (Apply)

### Signature
```java
protected void updateProgressHud()
```

### Description
Rebuilds the info HUD with the bold display name, the phase label (`Phase.CHECKOUT` or `Phase.RESTORE` before the engine exists, otherwise `engine.phaseLabel()`), a translated `gitmatica.gui.label.lvc_project.task_phase` line, a translated `gitmatica.gui.label.lvc_project.task_chunks` line using the engine's progress and total (or `0` and `chunkRefs.size()`), and an untranslated `"Restored blocks: "` counter.

### Parameters
None.

### Returns
`void`

---

## requireRestoreEngine

### Signature
```java
private LvcSemanticRestoreEngine requireRestoreEngine()
```

### Description
Returns the restore engine created by `init()` or throws `NullPointerException("restoreEngine")` if the task reached `step()` or `result()` without initialization.

### Parameters
None.

### Returns
[`LvcSemanticRestoreEngine`](./LvcSemanticRestoreEngine.md)  -  the initialized engine; never `null`.

---

## writeJournalAndMoveGit

### Signature
```java
private void writeJournalAndMoveGit() throws Exception
```

### Description
Writes the journal with phase `"checkout"` (via `writeJournalIfNeeded`), hard-resets a dirty working tree with `LvcGitBranchOps.resetWorkingTreeToHead` when `checkout.gitChanges` is set, and then moves the working tree: with a target branch it calls `checkoutBranchAndResetToCommit` (reset flag) or `checkoutBranchToWorkingTree`, and without one it calls `checkoutCommitToWorkingTree` on the target commit id. It sets `gitMoved = true`, logs the move and lets any JGit failure propagate, leaving the journal on disk for recovery.

### Parameters
None.

### Returns
`void`

---

## markWorldMutation

### Signature
```java
private void markWorldMutation() throws IOException
```

### Description
Mutation callback handed to the restore engine; it calls `writeJournalIfNeeded("restore")` so a journal exists before the first block is written. Because `writeJournalAndMoveGit` already wrote the journal with phase `"checkout"` on the first step, this call is normally a no-op and the recorded phase stays `"checkout"`.

### Parameters
None.

### Returns
`void`

---

## writeJournalIfNeeded

### Signature
```java
private void writeJournalIfNeeded(String phase) throws IOException
```

### Description
Writes the operation journal at most once per task. It resolves `previousHead` from `previousHeadOverride` or `checkout.currentCommitId()`, and `previousBranch` from `previousBranchOverride` or `checkout.currentBranchName()`, then calls `LvcOperationJournal.writeDeleteVersion` for `Operation.DELETE_VERSION` and `LvcOperationJournal.writeCheckout` for every other operation, with the target commit, target branch and the supplied phase. A successful write sets `journalWritten`, and later calls with a different phase return without rewriting.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `phase` | `String` | Journal phase label, `"checkout"` before the Git move or `"restore"` before the first world mutation. |

### Returns
`void`

---

## PreparedCheckout (class)

### Signature
```java
public static final class PreparedCheckout implements AutoCloseable
```

### Description
Checkout resolution snapshot holding everything a checkout needs after resolution: the operation handle, repository path, `ServerLevel`, open `Git` and `RevWalk`, both parsed commits, the current branch name, both site manifests, the placement and the placement origin, plus a `LvcCommitChunkCache` over the opened repository. Instances are built only by `prepareLatestCommitDelete` and `Preflight.init()`; ownership passes to the caller (or to `Apply`) and `close()` releases the JGit handles.

### Parameters
None.

### Returns
`PreparedCheckout`  -  the nested checkout snapshot type.

---

## PreparedCheckout (Constructor)

### Signature
```java
private PreparedCheckout(LvcOperationHandle handle, Path repositoryDirectory, ServerLevel world, Git git, RevWalk revWalk,
                         RevCommit currentCommit, RevCommit targetCommit, @Nullable String currentBranchName,
                         LvcManifest.Site currentSite, LvcManifest.Site targetSite,
                         LvcSitePlacement placement, LvcIntPosition origin)
```

### Description
Null-checks every argument except `currentBranchName` and assigns the fields in declaration order; as its only side effect it creates `new LvcCommitChunkCache(git.getRepository())`. The constructor is private so that only the two preparing entry points can build a checkout, which guarantees the handles stay owned by exactly one task.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle used for diagnostics. |
| `repositoryDirectory` | `Path` | Repository working tree to move and to journal. |
| `world` | `ServerLevel` | Authoritative world that receives the restore. |
| `git` | `Git` | Open repository handle owned by the checkout. |
| `revWalk` | `RevWalk` | Open revision walk bound to `git`'s repository. |
| `currentCommit` | `RevCommit` | Parsed `HEAD` commit. |
| `targetCommit` | `RevCommit` | Parsed commit to check out. |
| `currentBranchName` | `String` | Short local branch name of `HEAD`, or `null` when detached. |
| `currentSite` | [`LvcManifest.Site`](../model/LvcManifest.md) | Site metadata read from the current commit; non-null. |
| `targetSite` | [`LvcManifest.Site`](../model/LvcManifest.md) | Site metadata read from the target commit; non-null. |
| `placement` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Loaded tracking placement of the current site; non-null. |
| `origin` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Placement origin converted from the placement's coordinate list; non-null. |

### Returns
`PreparedCheckout` instance.

---

## close

### Signature
```java
public void close()
```

### Description
Closes the `RevWalk` and then the `Git` handle exactly once, guarded by the `closed` flag, so double calls from `Apply.stop()` and a workflow both succeed. The chunk cache needs no cleanup and is simply dropped.

### Parameters
None.

### Returns
`void`

---

## world

### Signature
```java
public ServerLevel world()
```

### Description
Returns the authoritative world the task will mutate; `Apply` and its callers use it to schedule the task and the client resync.

### Parameters
None.

### Returns
`ServerLevel`  -  the checkout's world, never `null`.

---

## targetCommitId

### Signature
```java
public String targetCommitId()
```

### Description
Returns the full hexadecimal id of the parsed target commit, `targetCommit.getName()`.

### Parameters
None.

### Returns
`String`  -  40-character commit id of the target commit.

---

## currentCommitId

### Signature
```java
public String currentCommitId()
```

### Description
Returns the full hexadecimal id of the `HEAD` commit captured when the checkout was prepared.

### Parameters
None.

### Returns
`String`  -  40-character commit id of the current commit.

---

## currentBranchName

### Signature
```java
@Nullable
public String currentBranchName()
```

### Description
Returns the short local branch name derived from `repository.getFullBranch()`, or `null` when `HEAD` was not on a local branch (detached or symbolic ref outside `refs/heads/`). `prepareLatestCommitDelete` rejects the `null` case before building a checkout, while `Preflight` accepts it.

### Parameters
None.

### Returns
`String`  -  short branch name such as `"main"`, or `null` when detached.

---

## targetShortCommitId

### Signature
```java
public String targetShortCommitId()
```

### Description
Returns the first eight characters of the target commit id, or the whole id when it is shorter than eight characters, for display in GUIs and messages.

### Parameters
None.

### Returns
`String`  -  abbreviated target commit id.

---

## regionCount

### Signature
```java
public int regionCount()
```

### Description
Returns the number of tracked sub-regions declared by the target site, `targetSite.regions().size()`.

### Parameters
None.

### Returns
`int`  -  number of regions in the target site.

---

## readChunk

### Signature
```java
private LvcChunk readChunk(RevCommit commit, String objectId) throws IOException
```

### Description
Reads and decodes one chunk object through the checkout's `LvcCommitChunkCache`, which memoizes by commit/object pair and by object id. It throws `IOException("Commit <id> is missing LVC object: <objectId>")` when the object path is absent from the commit tree.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `RevCommit` | Commit whose tree is read; current or target commit. |
| `objectId` | `String` | Object id as stored in the site's `fullHashes` map. |

### Returns
[`LvcChunk`](../model/LvcChunk.md)  -  decoded chunk.

---

## chunkCacheStats

### Signature
```java
private LvcCommitChunkCache.Stats chunkCacheStats()
```

### Description
Returns the checkout's `LvcCommitChunkCache.Stats` snapshot: `commitHits`, `objectHits`, `misses`, `commitEntries` and `objectEntries`. Preflight and `Apply` log these counters to show how many chunk decodes the per-checkout cache avoided.

### Parameters
None.

### Returns
`LvcCommitChunkCache.Stats`  -  immutable cache hit/miss counters plus the current entry counts.

---

## worldPos

### Signature
```java
private BlockPos worldPos(LvcIntPosition projectPos)
```

### Description
Converts a project-relative position into a `BlockPos` by adding the checkout origin, `origin.offset(projectPos)`. The helper has no call site in the current source; the restore engine resolves world positions itself through `LvcTrackedBlockCursor`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectPos` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Project-space block position; non-null. |

### Returns
`BlockPos`  -  world-space position at the checkout origin.

---

## PreflightResult (record)

### Signature
```java
public record PreflightResult(PreparedCheckout prepared, DiffSummary currentDiff, DiffSummary targetDiff,
                              boolean gitChanges)
```

### Description
Result delivered to the preflight success callback. `prepared` is an open checkout whose ownership transfers to the caller; `currentDiff` compares the world with the current commit, `targetDiff` with the target commit, and `gitChanges` records whether the working tree was already dirty. The implicit accessors `prepared()`, `currentDiff()`, `targetDiff()` and `gitChanges()` expose the components.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `prepared` | [`PreparedCheckout`](#preparedcheckout-class) | Open checkout to close or pass to `Apply`; non-null. |
| `currentDiff` | [`DiffSummary`](#diffsummary-record) | World-versus-current-commit counters. |
| `targetDiff` | [`DiffSummary`](#diffsummary-record) | World-versus-target-commit counters. |
| `gitChanges` | `boolean` | Whether `LvcGitBranchOps.hasUncommittedChanges` reported a dirty working tree. |

### Returns
`PreflightResult` instance.

---

## hasUncommittedChanges

### Signature
```java
public boolean hasUncommittedChanges()
```

### Description
Returns `gitChanges || !currentDiff.clean()`, i.e. whether the checkout would discard something: dirty Git state or any block that differs from the current commit. The target diff is deliberately ignored, because differences from the target are exactly what the checkout is meant to apply.

### Parameters
None.

### Returns
`boolean`  -  `true` when the caller should stop and show the unsaved-changes notice.

---

## DiffSummary (record)

### Signature
```java
public record DiffSummary(int scannedChunks, int changedChunks, int stateMismatches, int blockEntityMismatches)
```

### Description
Immutable per-side counter set produced from a `DiffStats` at the end of preflight. `scannedChunks` counts chunks scanned, `changedChunks` counts chunks with at least one mismatch, and the two mismatch counters count individual blocks; a block-entity mismatch is only recorded when the block state already matched.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `scannedChunks` | `int` | Chunks whose stored blocks were walked. |
| `changedChunks` | `int` | Chunks with at least one mismatch. |
| `stateMismatches` | `int` | Blocks whose live state differs from the stored state. |
| `blockEntityMismatches` | `int` | Blocks whose block-entity payload differs although the state matches. |

### Returns
`DiffSummary` instance.

---

## changedBlocks (DiffSummary)

### Signature
```java
public int changedBlocks()
```

### Description
Returns `stateMismatches + blockEntityMismatches`, the total number of mismatching blocks on this side.

### Parameters
None.

### Returns
`int`  -  total block-level mismatches.

---

## clean

### Signature
```java
public boolean clean()
```

### Description
Returns `changedBlocks() == 0`; used by [`hasUncommittedChanges`](#hasuncommittedchanges) to decide whether the world matches the current commit.

### Parameters
None.

### Returns
`boolean`  -  `true` when no block mismatch was recorded.

---

## Result (record)

### Signature
```java
public record Result(String commitId, int regionCount, int restoredBlocks, int blockEntityRewrites)
```

### Description
Result delivered to the `Apply` success callback. It reports the commit that was checked out, the number of regions in its site, how many blocks the restore engine rewrote and how many of those also rewrote a block-entity payload.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Full id of the checked-out target commit. |
| `regionCount` | `int` | Number of regions in the target site. |
| `restoredBlocks` | `int` | Blocks rewritten by the restore engine. |
| `blockEntityRewrites` | `int` | Rewritten blocks that also carried block-entity data. |

### Returns
`Result` instance.

---

## Phase (enum)

### Signature
```java
private enum Phase
```

### Description
Progress-phase label used by `Apply` before the restore engine exists. `CHECKOUT("checkout")` is the initial value and is displayed until the first step moves the Git working tree; `RESTORE("restore")` is set immediately afterwards. The single field `label` holds the unlocalized phase name that `updateProgressHud` passes through `gitmatica.gui.label.lvc_project.task_phase`.

### Parameters
None.

### Returns
`Phase`  -  the private progress enum.

---

## Phase (Constructor)

### Signature
```java
Phase(String label)
```

### Description
Enum constructor (implicitly private) that stores the display label for the constant; it is called only by the `CHECKOUT` and `RESTORE` constant declarations.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `label` | `String` | Unlocalized phase name, `"checkout"` or `"restore"`. |

### Returns
`Phase` instance.

---

## DiffStats (class)

### Signature
```java
private static final class DiffStats
```

### Description
Mutable accumulator used during preflight for one manifest side. It holds `scannedChunks`, `changedChunks`, `stateMismatches` and `blockEntityMismatches`, a bounded list of `PreflightMismatchSample` values and a `LongOpenHashSet` of `BlockPos.asLong()` positions that need an authoritative client resync; `toSummary()` freezes the counters into a [`DiffSummary`](#diffsummary-record).

### Parameters
None.

### Returns
`DiffStats`  -  the private diff accumulator type.

---

## changedBlocks (DiffStats)

### Signature
```java
private int changedBlocks()
```

### Description
Returns `stateMismatches + blockEntityMismatches` for the accumulated side; `logMismatchSamples` uses it to compute how many mismatches were omitted from the sample list.

### Parameters
None.

### Returns
`int`  -  total block-level mismatches accumulated so far.

---

## toSummary

### Signature
```java
private DiffSummary toSummary()
```

### Description
Creates the immutable `DiffSummary` snapshot from the four counters; the sample list and client-sync positions are not part of the summary.

### Parameters
None.

### Returns
[`DiffSummary`](#diffsummary-record)  -  snapshot of the current counters.

---

## addSample

### Signature
```java
private void addSample(PreflightMismatchSample sample)
```

### Description
Appends the sample while fewer than `PREFLIGHT_MISMATCH_SAMPLE_LIMIT` samples are stored and silently drops it afterwards; the mismatch counters are updated by the caller, so omitted samples are still counted.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sample` | [`PreflightMismatchSample`](#preflightmismatchsample-record) | Mismatch to retain; non-null. |

### Returns
`void`

---

## addClientSyncPosition

### Signature
```java
private void addClientSyncPosition(BlockPos position)
```

### Description
Records the position as a `long` in the client-sync set, which also de-duplicates repeated mismatches at the same block; the set is later handed to `LvcAuthoritativeClientSyncTask.schedule`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Mismatching block position; non-null. |

### Returns
`void`

---

## PreflightMismatchSample (record)

### Signature
```java
private record PreflightMismatchSample(String label, String kind, String chunkKey, BlockPos position,
                                       String expected, String actual)
```

### Description
One retained diagnostic mismatch: the manifest side (`"current"` or `"target"`), the kind (`"block-state"` or `"block-entity"`), the chunk key, the world position, and the stored versus live descriptions. Its `summary()` method renders the single log line used by `logMismatchSamples`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `label` | `String` | Manifest side, `"current"` or `"target"`. |
| `kind` | `String` | Mismatch kind, `"block-state"` or `"block-entity"`. |
| `chunkKey` | `String` | Chunk key in `x,y,z` form. |
| `position` | `BlockPos` | World position of the mismatching block. |
| `expected` | `String` | Stored block-state string or stored block-entity description. |
| `actual` | `String` | Live block-state string or live block-entity description. |

### Returns
`PreflightMismatchSample` instance.

---

## summary

### Signature
```java
private String summary()
```

### Description
Formats the sample as `"<label> <kind> chunk <chunkKey> at <x>,<y>,<z>: expected <expected>, server <actual>"` for information-level diagnostics.

### Parameters
None.

### Returns
`String`  -  one-line human-readable mismatch description.

---

## unionChunkKeys

### Signature
```java
private static List<String> unionChunkKeys(LvcManifest.Site currentSite, LvcManifest.Site targetSite)
```

### Description
Collects the key sets of both sites' `fullHashes` maps into a `TreeSet`, which sorts them lexicographically as strings, and returns an immutable `List.copyOf` snapshot. Preflight walks this union so chunks that exist on only one side are still compared on that side.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentSite` | [`LvcManifest.Site`](../model/LvcManifest.md) | Site read from the current commit; non-null. |
| `targetSite` | [`LvcManifest.Site`](../model/LvcManifest.md) | Site read from the target commit; non-null. |

### Returns
`List<String>`  -  sorted, immutable union of chunk keys.

---

## withChunkContext

### Signature
```java
private static IOException withChunkContext(String action, String chunkKey, String objectId, String commitId,
                                            int index, Exception cause)
```

### Description
Builds the `IOException` that reports a per-chunk preflight failure as `"LVC checkout failed during <action> chunk <chunkKey> (<index + 1>, object <objectId>, commit <commitId>)"`, appending `": " + cause.getMessage()` when the cause has a non-blank message. The 1-based number is the number of chunks already scanned, not a total, because the union size is not passed in.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `String` | Operation description, `"preflight current"` or `"preflight target"`. |
| `chunkKey` | `String` | Chunk key being processed. |
| `objectId` | `String` | Object id read for the chunk. |
| `commitId` | `String` | Commit whose tree was read. |
| `index` | `int` | Zero-based chunk index; the message shows `index + 1`. |
| `cause` | `Exception` | Underlying failure; its message is appended when present. |

### Returns
`IOException`  -  contextual wrapper with `cause` attached.

---

## localBranchName

### Signature
```java
@Nullable
private static String localBranchName(@Nullable String fullBranch)
```

### Description
Strips the `refs/heads/` prefix (`Constants.R_HEADS`) from a full branch ref and returns the short name; any other value, including `null`, yields `null`. That is how the tasks distinguish a normal branch checkout from a detached `HEAD`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fullBranch` | `String` | Value of `Repository.getFullBranch()`, e.g. `"refs/heads/main"`, or `null`. |

### Returns
`String`  -  short branch name, or `null` when the ref is not under `refs/heads/`.

---

## normalizeNullable

### Signature
```java
@Nullable
private static String normalizeNullable(@Nullable String value)
```

### Description
Returns `null` for `null` or blank input and `value.trim()` otherwise; used to turn blank journal overrides into absent ones.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `String` | Optional override string, possibly blank. |

### Returns
`String`  -  trimmed non-blank value, or `null`.

---

## See Also

- **Software Detailed Design:** [LvcSemanticCheckoutTask_SDD.md](./LvcSemanticCheckoutTask_SDD.md)
