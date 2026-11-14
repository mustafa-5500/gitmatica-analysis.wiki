# LvcSemanticDiscardTask

> **Software Detailed Documentation:** [LvcSemanticDiscardTask_SDD.md](./LvcSemanticDiscardTask_SDD.md)  
> **Source File:** [LvcSemanticDiscardTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticDiscardTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticDiscardTask (Constructor)](#lvcsemanticdiscardtask-constructor)
- [LvcSemanticDiscardTask (Constructor: display name and journal operation)](#lvcsemanticdiscardtask-constructor-display-name-and-journal-operation)
- [LvcSemanticDiscardTask (Constructor: journal metadata)](#lvcsemanticdiscardtask-constructor-journal-metadata)
- [init](#init)
- [executionDeadlineNanos](#executiondeadlinenanos)
- [shouldContinueWithinTick](#shouldcontinuewithintick)
- [step](#step)
- [result](#result)
- [updateProgressHud](#updateprogresshud)
- [stop](#stop)
- [resetGitIfNeeded](#resetgitifneeded)
- [markOperationWillDiscard](#markoperationwilldiscard)
- [prepareWorldMutation](#prepareworldmutation)
- [writeJournalIfNeeded](#writejournalifneeded)
- [normalizeNullable](#normalizenullable)
- [readChunk](#readchunk)
- [markAffectedRegions](#markaffectedregions)
- [resolveCommitId](#resolvecommitid)
- [requireCommit](#requirecommit)
- [requireChunkCache](#requirechunkcache)
- [requireCommitId](#requirecommitid)
- [requireSite](#requiresite)
- [requireRestoreEngine](#requirerestoreengine)
- [Result (record)](#result-record)
- [RegionBounds (record)](#regionbounds-record)
- [of (RegionBounds)](#of-regionbounds)
- [contains (RegionBounds)](#contains-regionbounds)
- [See Also](#see-also)


## Usage

`LvcSemanticDiscardTask` is the tick-scheduled discard engine: it restores the tracked site in the live world to the blocks and entities stored in a target commit, then hard-resets the Git working tree to `HEAD`. `LvcAreaWorkflow` schedules it for "LVC Discard Changes" with a `null` commit id, `LvcMergeWorkflow` schedules it to restore a completed merge, and `LvcProjectRecoveryWorkflow` reuses it to finish an interrupted operation  -  with `LvcOperationJournal.Operation.MERGE` when replaying a merge restore, or with the default `DISCARD` operation for a plain recovery rollback. The caller supplies the operation handle, the repository directory, a `ServerLevel` whose dimension matches the site placement and the success/failure/abort callbacks; a `null` or blank `commitId` means "restore `HEAD`". No other repository mutation may run while the task is scheduled.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticDiscardTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticDiscardTask.java
skinparam packageStyle rectangle

rectangle "LvcSemanticDiscardTask.java" <<FileLevel>> as file_LvcSemanticDiscardTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticDiscardTask {
    component "LvcSemanticDiscardTask.java::<b>LvcSemanticDiscardTask()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticDiscardTask.java::<b>RegionBounds()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticDiscardTask.java::<b>Result()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticDiscardTask.java::<b>contains()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticDiscardTask.java::<b>executionDeadlineNanos()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticDiscardTask.java::<b>init()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticDiscardTask.java::<b>markAffectedRegions()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticDiscardTask.java::<b>markOperationWillDiscard()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticDiscardTask.java::<b>normalizeNullable()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticDiscardTask.java::<b>of()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticDiscardTask.java::<b>prepareWorldMutation()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticDiscardTask.java::<b>readChunk()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticDiscardTask.java::<b>requireChunkCache()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticDiscardTask.java::<b>requireCommit()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticDiscardTask.java::<b>requireCommitId()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticDiscardTask.java::<b>requireRestoreEngine()</b>" <<FunctionLevel>> as m_16
    component "LvcSemanticDiscardTask.java::<b>requireSite()</b>" <<FunctionLevel>> as m_17
    component "LvcSemanticDiscardTask.java::<b>resetGitIfNeeded()</b>" <<FunctionLevel>> as m_18
    component "LvcSemanticDiscardTask.java::<b>resolveCommitId()</b>" <<FunctionLevel>> as m_19
    component "LvcSemanticDiscardTask.java::<b>result()</b>" <<FunctionLevel>> as m_20
    component "LvcSemanticDiscardTask.java::<b>shouldContinueWithinTick()</b>" <<FunctionLevel>> as m_21
    component "LvcSemanticDiscardTask.java::<b>step()</b>" <<FunctionLevel>> as m_22
    component "LvcSemanticDiscardTask.java::<b>stop()</b>" <<FunctionLevel>> as m_23
    component "LvcSemanticDiscardTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_24
    component "LvcSemanticDiscardTask.java::<b>writeJournalIfNeeded()</b>" <<FunctionLevel>> as m_25
  }
}

cloud "LvcCommitChunkCache()" as ext_5
cloud "LvcSemanticRestoreEngine()" as ext_15
cloud "LvcUserActionException()" as ext_4
cloud "acquire()" as ext_17
cloud "blockCount()" as ext_20
cloud "blockEntityRewrites()" as ext_32
cloud "changedChunks()" as ext_31
cloud "changedEntities()" as ext_29
cloud "clear()" as ext_38
cloud "clearScheduledActivity()" as ext_22
cloud "clearedEntities()" as ext_33
cloud "close()" as ext_37
cloud "create()" as ext_13
cloud "currentProgress()" as ext_41
cloud "currentTotal()" as ext_42
cloud "debug()" as ext_19
cloud "defaultSiteId()" as ext_8
cloud "delete()" as ext_27
cloud "discard()" as ext_16
cloud "fail()" as ext_21
cloud "fromList()" as ext_2
cloud "getDisplayName()" as ext_39
cloud "handle()" as ext_18
cloud "hasUncommittedChanges()" as ext_14
cloud "id()" as ext_1
cloud "origin()" as ext_12
cloud "phaseLabel()" as ext_40
cloud "processNextStep()" as ext_36
cloud "read()" as ext_23
cloud "readCommitManifest()" as ext_7
cloud "requireCurrentOrCachedSitePlacement()" as ext_10
cloud "resetWorkingTreeToHead()" as ext_24
cloud "resolveCommit()" as ext_6
cloud "resolveHead()" as ext_25
cloud "restoredBlocks()" as ext_30
cloud "serverTickAwareDeadlineNanos()" as ext_3
cloud "shouldYieldAfterStep()" as ext_35
cloud "site()" as ext_9
cloud "spawnedEntities()" as ext_34
cloud "stats()" as ext_28
cloud "validatePlacementDimension()" as ext_11
cloud "write()" as ext_26

m_1 <--> m_9
m_2 <--> m_10
m_2 <--> m_2
m_2 --> ext_1
m_2 --> ext_2
m_2 <--> m_4
m_5 --> ext_3
m_5 <--> m_5
m_6 --> ext_4
m_6 --> ext_5
m_6 <--> m_19
m_6 --> ext_6
m_6 --> ext_7
m_6 --> ext_8
m_6 --> ext_9
m_6 --> ext_10
m_6 --> ext_11
m_6 --> ext_2
m_6 --> ext_12
m_6 --> ext_13
m_6 --> ext_14
m_6 --> ext_15
m_6 --> ext_16
m_6 --> ext_17
m_6 --> ext_18
m_6 --> ext_19
m_6 --> ext_20
m_6 --> m_24
m_6 --> ext_21
m_7 <--> m_4
m_7 --> ext_1
m_8 --> m_25
m_10 <--> m_2
m_10 --> ext_1
m_10 --> ext_2
m_11 --> m_8
m_11 --> ext_22
m_11 <--> m_17
m_12 <--> m_13
m_12 --> ext_23
m_12 <--> m_14
m_18 --> m_8
m_18 --> ext_24
m_19 --> ext_25
m_19 --> ext_4
m_20 --> ext_26
m_20 <--> m_15
m_20 --> ext_27
m_20 <--> m_13
m_20 --> ext_28
m_20 <--> m_16
m_20 --> ext_29
m_20 <--> m_17
m_20 --> ext_19
m_20 --> ext_18
m_20 --> ext_30
m_20 --> ext_31
m_20 --> ext_32
m_20 --> ext_33
m_20 --> ext_34
m_20 --> m_3
m_21 --> ext_35
m_22 <--> m_16
m_22 --> ext_36
m_22 --> m_18
m_23 --> ext_37
m_23 --> m_23
m_24 --> ext_38
m_24 --> ext_39
m_24 --> ext_40
m_24 --> ext_41
m_24 --> ext_42
m_24 --> ext_30
m_24 --> ext_29
m_24 --> ext_31
m_25 --> ext_26
m_25 <--> m_15
@enduml
```

PlantUML sources: [light theme](LvcSemanticDiscardTask_decomposition_light.puml) · [dark theme](LvcSemanticDiscardTask_decomposition_dark.puml)

---

## Fields

- `DISPLAY_NAME` (`String`)  -  Default HUD/operation name `"LVC Discard Changes"`.
- `repositoryDirectory` (`Path`)  -  Semantic repository working tree; non-null, asserted in the constructor.
- `world` (`Level`)  -  World to restore; `init` requires it to be a `ServerLevel`.
- `journalOperation` (`LvcOperationJournal.Operation`)  -  Operation recorded in the journal and in the refresh marker; non-null.
- `journalTargetBranch` (`@Nullable String`)  -  Optional target branch recorded for a `MERGE` journal; normalized to `null` when blank.
- `journalSourceBranch` (`@Nullable String`)  -  Optional merge source branch; normalized to `null` when blank.
- `journalPreviousHead` (`@Nullable String`)  -  Optional pre-merge `HEAD` recorded in the journal; normalized to `null` when blank.
- `requestedCommitId` (`@Nullable String`)  -  Commit requested at construction; blank means `HEAD`; after `init` it holds the full resolved id.
- `git` (`@Nullable Git`)  -  JGit handle opened in `init`, closed in `stop`.
- `revWalk` (`@Nullable RevWalk`)  -  Rev walk used by `LvcGitTreeReader.resolveCommit`, closed in `stop`.
- `commit` (`@Nullable RevCommit`)  -  Parsed target commit read in `init`.
- `site` (`@Nullable LvcManifest.Site`)  -  Default site of the target commit's manifest, read in `init`.
- `placement` (`@Nullable LvcSitePlacement`)  -  Current or cached tracking placement of that site.
- `origin` (`@Nullable LvcIntPosition`)  -  Placement origin converted to a position, used by the restore engine and region bounds.
- `workPlan` (`@Nullable LvcSiteWorkPlan`)  -  Per-chunk tracking plan built in `init`; only its `blockCount()` is logged.
- `chunkCache` (`@Nullable LvcCommitChunkCache`)  -  Commit-tree object cache feeding `readChunk`; statistics are logged in `result`.
- `affectedRegionIds` (`Set<String>`)  -  Ids of regions touched by a restored block; filled by `markAffectedRegions`.
- `chunkRefs` (`List<Map.Entry<String, String>>`)  -  Immutable snapshot of the site's `fullHashes()` entries (chunk key to object id).
- `regionBounds` (`List<RegionBounds>`)  -  Project-space bounds of every site region, built in `init`.
- `restoreEngine` (`@Nullable LvcSemanticRestoreEngine`)  -  Restore state machine configured with `LvcSemanticRestoreEngine.Options.discard(commitId)`.
- `hasGitChanges` (`boolean`)  -  Result of `LvcGitBranchOps.hasUncommittedChanges` sampled in `init`.
- `journalWritten` (`boolean`)  -  Set once the operation journal has been written successfully.
- `gitReset` (`boolean`)  -  Set once the hard reset has run, making `resetGitIfNeeded` one-shot.
- `operationWillDiscard` (`boolean`)  -  Set as soon as an irreversible step (journal write, world mutation or Git reset) begins.
- `restoreComplete` (`boolean`)  -  Latches the restore engine's completion so later steps skip it.
- `tickFreezeScope` (`@Nullable LvcTickFreezeScope`)  -  Global tick freeze held only for `Operation.DISCARD`.

---

## LvcSemanticDiscardTask (Constructor)

### Signature
```java
public LvcSemanticDiscardTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                  @Nullable String commitId, LvcTaskCallbacks<Result> callbacks)
```

### Description
Convenience constructor for a plain discard: delegates to the seven-argument overload with `DISPLAY_NAME` and `LvcOperationJournal.Operation.DISCARD`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle forwarded to the base task for diagnostics, lock release and callbacks. |
| `repositoryDirectory` | `Path` | Semantic repository working tree; non-null. |
| `world` | `Level` | World to restore; must be a `ServerLevel` when `init` runs. |
| `commitId` | `@Nullable String` | Commit to restore from, or `null`/blank for `HEAD`. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Success, failure and abort callbacks delivered on the client executor. |

### Returns
`LvcSemanticDiscardTask` instance.

---

## LvcSemanticDiscardTask (Constructor: display name and journal operation)

### Signature
```java
public LvcSemanticDiscardTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                  @Nullable String commitId, LvcTaskCallbacks<Result> callbacks,
                                  String displayName, LvcOperationJournal.Operation journalOperation)
```

### Description
Delegates to the ten-argument constructor with no branch metadata, which is the normal path for a discard whose journal only needs the operation and the target commit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle forwarded to the base task. |
| `repositoryDirectory` | `Path` | Semantic repository working tree; non-null. |
| `world` | `Level` | World to restore. |
| `commitId` | `@Nullable String` | Commit to restore from, or `null`/blank for `HEAD`. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Success, failure and abort callbacks. |
| `displayName` | `String` | HUD and logging name; becomes the base task name. |
| `journalOperation` | `LvcOperationJournal.Operation` | Operation written to the journal and refresh marker; non-null. |

### Returns
`LvcSemanticDiscardTask` instance.

---

## LvcSemanticDiscardTask (Constructor: journal metadata)

### Signature
```java
public LvcSemanticDiscardTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                  @Nullable String commitId, LvcTaskCallbacks<Result> callbacks,
                                  String displayName, LvcOperationJournal.Operation journalOperation,
                                  @Nullable String journalTargetBranch, @Nullable String journalSourceBranch,
                                  @Nullable String journalPreviousHead)
```

### Description
Full constructor: calls `super(handle, displayName, callbacks, true, LITEMATICA_DIRECT_PASTE_BUDGET_NANOS)` so the operation lock is released on success, then stores the metadata without performing I/O. `repositoryDirectory`, `world` and `journalOperation` are required; the three journal branch/head strings pass through `normalizeNullable`, and `commitId` is retained verbatim because `resolveCommitId` treats blank as "use `HEAD`".

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle forwarded to the base task. |
| `repositoryDirectory` | `Path` | Semantic repository working tree; non-null. |
| `world` | `Level` | World to restore. |
| `commitId` | `@Nullable String` | Commit to restore from, or `null`/blank for `HEAD`. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Success, failure and abort callbacks. |
| `displayName` | `String` | HUD and logging name. |
| `journalOperation` | `LvcOperationJournal.Operation` | Journal operation; `MERGE` selects the merge-style journal write with branch metadata. |
| `journalTargetBranch` | `@Nullable String` | Merge target branch for the journal; blank becomes `null`. |
| `journalSourceBranch` | `@Nullable String` | Merge source branch for the journal; blank becomes `null`. |
| `journalPreviousHead` | `@Nullable String` | Pre-merge `HEAD` for the journal; blank becomes `null`. |

### Returns
`LvcSemanticDiscardTask` instance.

---

## init

### Signature
```java
public void init()
```

### Description
Resolves everything the restore needs: rejects a non-`ServerLevel` with `LvcUserActionException(NO_AUTHORITATIVE_WORLD)`, opens `Git` and a `RevWalk`, resolves the target commit (requested id or `HEAD`) through `LvcGitTreeReader.resolveCommit`, reads the commit's `lvc.json` and hash index with `LvcSemanticRepository.readCommitManifest`, selects the default site, and requires the current or cached tracking placement with `LvcTrackingOverlayService.requireCurrentOrCachedSitePlacement`. It then validates the placement dimension, builds the origin, work plan, chunk-ref snapshot and region bounds, samples Git dirtiness, and constructs `LvcSemanticRestoreEngine` with `Options.discard(commitId)`; for `Operation.DISCARD` it also acquires a global `LvcTickFreezeScope`. Any exception is routed to `fail`, so the task ends with the failure callback rather than throwing.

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
Returns `serverTickAwareDeadlineNanos(world, LITEMATICA_DIRECT_PASTE_BUDGET_NANOS)` when the world is a `ServerLevel`, reserving 60 ms of tick time minus what the current vanilla tick already consumed; otherwise it falls back to the base 60 ms budget. `init` requires a `ServerLevel`, so the fallback only applies when initialization failed.

### Parameters
None.

### Returns
`long`  -  absolute `Util.getNanos()` deadline for the current tick slice.

---

## shouldContinueWithinTick

### Signature
```java
protected boolean shouldContinueWithinTick()
```

### Description
Returns `true` while the restore engine does not ask to yield, so the base class may call `step()` again within the same tick. The engine exposes this yield hook but never raises it, so in practice the loop always runs until the tick deadline.

### Parameters
None.

### Returns
`boolean`  -  `true` when another `step()` is allowed in this tick.

---

## step

### Signature
```java
protected boolean step() throws Exception
```

### Description
Advances `LvcSemanticRestoreEngine.processNextStep()` until it reports completion, returning `false` after every partial step. Once the restore is complete it returns `true` immediately when the repository was already clean and no world mutation happened; otherwise it calls `resetGitIfNeeded()` (which may hard-reset the working tree) and then returns `true`.

### Parameters
None.

### Returns
`boolean`  -  `true` when the task is finished.

---

## result

### Signature
```java
protected Result result() throws Exception
```

### Description
Writes the `lvc-refresh-needed.json` marker with reason `journalOperation.name().toLowerCase(Locale.ROOT)` and the resolved commit id, deletes the operation journal, and logs the restore and chunk-cache statistics. It reports `affectedRegionIds.size()` regions, or all site regions when only entities changed (no block rewrite called `markAffectedRegions`), and returns the `Result` from the restore engine counters.

### Parameters
None.

### Returns
`Result`  -  commit id, restored region count, restored blocks, block-entity rewrites and whether anything was discarded.

---

## updateProgressHud

### Signature
```java
protected void updateProgressHud()
```

### Description
Rebuilds the Litematica info-HUD lines: the display name in bold white, the translated phase label (`gitmatica.gui.label.lvc_project.task_phase`), the translated chunk progress (`gitmatica.gui.label.lvc_project.task_chunks`), and plain lines for restored blocks, refreshed entities (`changedEntities()`) and changed subchunks. Before the engine exists it reports phase `"restore"`, progress `0` and the chunk-ref count.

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
Releases the tick-freeze scope first (restoring the server's previous frozen/step state), then calls `super.stop()`, which schedules the callback delivery on the client executor and releases the operation lock there, and finally closes the `RevWalk` and `Git` handles in a nested `finally`. The ordering guarantees the world tick state is restored before the caller reacts to success or failure.

### Parameters
None.

### Returns
`void`

---

## resetGitIfNeeded

### Signature
```java
private void resetGitIfNeeded() throws Exception
```

### Description
One-shot cleanup: when `init` detected uncommitted changes and the reset has not run yet, it marks the operation (writing the journal first) and calls `LvcGitBranchOps.resetWorkingTreeToHead`, a hard reset to `HEAD`. The dirty flag is not re-sampled, so the reset runs at most once per task.

### Parameters
None.

### Returns
`void`

---

## markOperationWillDiscard

### Signature
```java
private void markOperationWillDiscard() throws Exception
```

### Description
Sets `operationWillDiscard` and then ensures the journal exists by calling `writeJournalIfNeeded()`. It runs before the first world mutation and before the Git reset, so an interrupted discard still leaves the journal describing the operation.

### Parameters
None.

### Returns
`void`

---

## prepareWorldMutation

### Signature
```java
private void prepareWorldMutation() throws Exception
```

### Description
Mutation callback passed to the restore engine. It marks the operation, then, when a tick-freeze scope is held (only for `Operation.DISCARD`), calls `LvcTickFreezeScope.clearScheduledActivity` with the site regions and origin to drop pending block ticks, fluid ticks and block events inside the tracked bounds. A failure surfaces as an `IOException` from the engine, which prepends its operation name.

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
Writes the journal once. For `Operation.MERGE` it records the target commit, target branch, source branch, previous head and phase `"restore"`; every other operation writes only the commit with the lower-cased operation name as phase. `journalWritten` is set only after `LvcOperationJournal.write` returns, so a write failure propagates to the caller without marking the journal as written.

### Parameters
None.

### Returns
`void`

---

## normalizeNullable

### Signature
```java
private static String normalizeNullable(@Nullable String value)
```

### Description
Maps `null` or blank input to `null` and trims everything else; used for the optional journal branch and previous-head strings.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `@Nullable String` | Raw branch or previous-head label from the caller. |

### Returns
`@Nullable String`  -  trimmed value, or `null` when absent or blank.

---

## readChunk

### Signature
```java
private LvcChunk readChunk(String objectId) throws IOException
```

### Description
`LvcSemanticRestoreEngine.ChunkReader` adapter: decodes the chunk object `objectId` from the resolved commit tree through `LvcCommitChunkCache.read`. A missing object fails with `IOException("Commit <id> is missing LVC object: <objectId>")`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `objectId` | `String` | Full object hash (`sha256:...`) taken from the site's `fullHashes()` values. |

### Returns
`LvcChunk`  -  decoded chunk from the commit, never `null`.

---

## markAffectedRegions

### Signature
```java
private void markAffectedRegions(LvcIntPosition projectPos)
```

### Description
Restored-position callback: adds the id of every `RegionBounds` that contains `projectPos` to `affectedRegionIds`. The engine calls it only for rewritten blocks, which is why entity-only restores fall back to the full region count in `result`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectPos` | `LvcIntPosition` | Project-space position of a restored block, relative to the placement origin. |

### Returns
`void`

---

## resolveCommitId

### Signature
```java
private String resolveCommitId() throws IOException
```

### Description
Returns `requestedCommitId` when it is non-null and non-blank; otherwise resolves `HEAD` with `LvcRepository.resolveHead` and throws `LvcUserActionException(MISSING_HEAD)` when the repository has no commits. `init` stores the resolved commit's full name back into `requestedCommitId`.

### Parameters
None.

### Returns
`String`  -  non-blank commit id or full `HEAD` hash.

---

## requireCommit

### Signature
```java
private RevCommit requireCommit()
```

### Description
Returns the parsed commit, failing with a `NullPointerException` named `"commit"` if `init` did not complete.

### Parameters
None.

### Returns
`RevCommit`  -  the non-null target commit.

---

## requireChunkCache

### Signature
```java
private LvcCommitChunkCache requireChunkCache()
```

### Description
Returns the commit-tree chunk cache, failing with a `NullPointerException` named `"chunkCache"` if initialization did not complete.

### Parameters
None.

### Returns
`LvcCommitChunkCache`  -  the non-null cache.

---

## requireCommitId

### Signature
```java
private String requireCommitId()
```

### Description
Returns the resolved commit id, failing with a `NullPointerException` named `"requestedCommitId"` if it has not been resolved yet.

### Parameters
None.

### Returns
`String`  -  the non-null commit id.

---

## requireSite

### Signature
```java
private LvcManifest.Site requireSite()
```

### Description
Returns the target site, failing with a `NullPointerException` named `"site"` if the manifest was not read.

### Parameters
None.

### Returns
`LvcManifest.Site`  -  the non-null site.

---

## requireRestoreEngine

### Signature
```java
private LvcSemanticRestoreEngine requireRestoreEngine()
```

### Description
Returns the restore engine, failing with a `NullPointerException` named `"restoreEngine"` if initialization did not complete.

### Parameters
None.

### Returns
`LvcSemanticRestoreEngine`  -  the non-null engine.

---

## Result (record)

### Signature
```java
public record Result(String commitId, int restoredRegionCount, int restoredBlocks, int blockEntityRewrites,
                         boolean discarded)
```

### Description
Success payload of the task, consumed by the GUI workflows to choose the message and to refresh the overlay. `discarded` is `hasGitChanges || operationWillDiscard`, so it is `true` when either the Git reset ran or the restore mutated the world.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Full id of the commit that was restored. |
| `restoredRegionCount` | `int` | Regions touched by block rewrites, or all site regions for entity-only restores. |
| `restoredBlocks` | `int` | Blocks rewritten by the restore engine. |
| `blockEntityRewrites` | `int` | Rewritten blocks whose block-entity payload was also replaced. |
| `discarded` | `boolean` | Whether a Git reset or a world mutation actually discarded state. |

### Returns
`Result` instance.

---

## RegionBounds (record)

### Signature
```java
private record RegionBounds(String id, LvcIntPosition min, LvcIntPosition size)
```

### Description
Project-space axis-aligned bounds of one site region, cached in `regionBounds` so every restored position can be mapped to a region id without re-parsing manifest vectors. Bounds are half-open: `[min, min + size)` on each axis.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `id` | `String` | Manifest region id. |
| `min` | `LvcIntPosition` | Region minimum corner relative to the placement origin. |
| `size` | `LvcIntPosition` | Region size in blocks on each axis. |

### Returns
`RegionBounds` instance.

---

## of (RegionBounds)

### Signature
```java
private static RegionBounds of(LvcManifest.Region region)
```

### Description
Converts a manifest region into bounds by parsing its `min()` and `size()` vectors with `LvcIntPosition.fromList`; a vector that does not hold exactly three integers fails with `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `region` | `LvcManifest.Region` | Manifest region; `min` and `size` must be three-element lists. |

### Returns
`RegionBounds`  -  bounds for that region.

---

## contains (RegionBounds)

### Signature
```java
private boolean contains(LvcIntPosition projectPos)
```

### Description
Tests `projectPos` against the half-open box: each coordinate must be `>= min` and `< min + size`. Positions on the maximum face are outside, matching region iteration.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectPos` | `LvcIntPosition` | Project-space position to test. |

### Returns
`boolean`  -  `true` when the position lies inside the region.

---

## See Also

- **Software Detailed Design:** [LvcSemanticDiscardTask_SDD.md](./LvcSemanticDiscardTask_SDD.md)
