# LvcSemanticDiscardTask — Software Detailed Design

> **API Documentation:** [LvcSemanticDiscardTask.md](./LvcSemanticDiscardTask.md)  
> **Source File:** [LvcSemanticDiscardTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticDiscardTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `LvcSemanticDiscardTask()` (constructor)](#5-lvcsemanticdiscardtask-constructor)
- [6. `LvcSemanticDiscardTask()` (constructor: display name and journal operation)](#6-lvcsemanticdiscardtask-constructor-display-name-and-journal-operation)
- [7. `LvcSemanticDiscardTask()` (constructor: journal metadata)](#7-lvcsemanticdiscardtask-constructor-journal-metadata)
- [8. `init()`](#8-init)
- [9. `executionDeadlineNanos()`](#9-executiondeadlinenanos)
- [10. `shouldContinueWithinTick()`](#10-shouldcontinuewithintick)
- [11. `step()`](#11-step)
- [12. `result()`](#12-result)
- [13. `updateProgressHud()`](#13-updateprogresshud)
- [14. `stop()`](#14-stop)
- [15. `resetGitIfNeeded()`](#15-resetgitifneeded)
- [16. `markOperationWillDiscard()`](#16-markoperationwilldiscard)
- [17. `prepareWorldMutation()`](#17-prepareworldmutation)
- [18. `writeJournalIfNeeded()`](#18-writejournalifneeded)
- [19. `normalizeNullable()`](#19-normalizenullable)
- [20. `readChunk()`](#20-readchunk)
- [21. `markAffectedRegions()`](#21-markaffectedregions)
- [22. `resolveCommitId()`](#22-resolvecommitid)
- [23. `requireCommit()`](#23-requirecommit)
- [24. `requireChunkCache()`](#24-requirechunkcache)
- [25. `requireCommitId()`](#25-requirecommitid)
- [26. `requireSite()`](#26-requiresite)
- [27. `requireRestoreEngine()`](#27-requirerestoreengine)
- [28. `Result` (record)](#28-result-record)
- [29. `RegionBounds` (record)](#29-regionbounds-record)
- [30. `of()` (RegionBounds)](#30-of-regionbounds)
- [31. `contains()` (RegionBounds)](#31-contains-regionbounds)


## Usage

`LvcSemanticDiscardTask` sits at the end of every operation that rolls the live world back to a repository snapshot: "LVC Discard Changes", merge-branch restore and project recovery. `LvcAreaWorkflow`, `LvcMergeWorkflow` and `LvcProjectRecoveryWorkflow` construct it on the client thread with an `LvcOperationHandle` from the project coordinator and schedule it through `LvcTaskScheduling.scheduleForWorld`, so `init`, `step`, `result` and `stop` all run on the Litematica task scheduler's tick thread for that world (the integrated-server thread when the world is a `ServerLevel`). The task owns the `Git`, `RevWalk` and tick-freeze resources it acquires and releases them in `stop`; a task instance is single-use, and the operation lock is released by the inherited callback path only after the task finishes.

---

## 1. Overview

The task is a thin, stateful adapter between three subsystems: the committed repository snapshot, the semantic restore engine, and the server tick. `init` freezes the identity of the operation  -  repository, target commit, site, placement, chunk-ref list and region bounds  -  and builds a [`LvcSemanticRestoreEngine`](LvcSemanticRestoreEngine.md) configured with `Options.discard(commitId)`, which restores both block states and block-entity payloads and re-spawns stored entities. `step` drives that engine one unit at a time until it completes, then reconciles Git: if the working tree was dirty, it writes the operation journal and runs a hard reset to `HEAD`; if the site was already clean and the world matched the commit, it finishes without touching Git. `result` publishes the totals, writes the refresh marker that tells the overlay layer to re-read the repository, and removes the journal.

The ordering is the central invariant. Nothing irreversible happens until `markOperationWillDiscard` has written the journal  -  and the engine calls the mutation callback before its first block rewrite, so a crash mid-restore is always preceded by a journal entry. World restore happens before the Git reset, so an interrupted discard leaves a dirty working tree that recovery can still see rather than a clean tree with a half-restored world. For `Operation.DISCARD` the task additionally freezes the integrated server's tick rate for its lifetime and clears scheduled block/fluid ticks and block events inside the tracked regions, because a vanilla tick between two restore steps could re-trigger a block update the restore already handled.

Collaborators: `LvcSemanticRepository` (commit manifest and default site), `LvcTrackingOverlayService` (current or cached placement), `LvcGitTreeReader`/`LvcGitBranchOps`/`LvcRepository` (commit parsing, dirtiness, hard reset), `LvcCommitChunkCache` (commit-tree chunk decoding), [`LvcOperationJournal`](LvcOperationJournal.md) and `LvcRefreshMarker` (crash marker and refresh signal), and `LvcTickFreezeScope` (tick-state ownership).

Nested types:

- `Result`  -  `public record Result(String commitId, int restoredRegionCount, int restoredBlocks, int blockEntityRewrites, boolean discarded)`, the success payload.
- `RegionBounds`  -  `private record RegionBounds(String id, LvcIntPosition min, LvcIntPosition size)` with `of(LvcManifest.Region)` and `contains(LvcIntPosition)`, the project-space region index used to count touched regions.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticDiscardTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.git.LvcGitTreeReader;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import java.io.IOException;
import java.nio.file.Path;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import javax.annotation.Nullable;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcUserActionException;
import me.arnavpmr.lvc.capture.LvcSiteWorkPlan;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.storage.LvcRepository;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.util.StringUtils;
```

- JGit (`Git`, `ObjectId`, `Repository`, `RevCommit`, `RevWalk`)  -  opening the repository, resolving `HEAD`, reading the target commit's tree and closing the handles in `stop`.
- `java.io.IOException` and `java.nio.file.Path`  -  the checked failure type of journal, Git, manifest and chunk operations, and the repository working-tree path.
- `java.util` (`HashSet`, `List`, `Map`, `Objects`, `Set`)  -  the affected-region set, immutable chunk-ref/region snapshots, the `Map.Entry` chunk-ref type, argument guards and the restored-commit cache.
- `javax.annotation.Nullable`  -  every field or parameter that is absent before `init` or optional in the journal.
- Minecraft (`ServerLevel`, `Level`)  -  the server-authoritative world required for the restore and the general world type passed by callers.
- `LvcDiagnostics` and `LvcUserActionException`  -  structured debug logging and the user-facing `NO_AUTHORITATIVE_WORLD`/`MISSING_HEAD` failure reasons.
- `LvcSiteWorkPlan`, `LvcChunk`, `LvcIntPosition`, `LvcManifest`, `LvcSitePlacement`, `LvcRepository`  -  the tracking plan, decoded chunks, manifest/site/placement data and `HEAD` resolution.
- `LvcSemanticRepository`, `LvcTrackingOverlayService`, `LvcGitTreeReader`, `LvcGitBranchOps`  -  commit manifest reads, placement lookup, revision parsing, dirtiness detection and the hard reset.
- `GuiBase` and `StringUtils`  -  HUD color codes and translated HUD labels.

---

## 3. Class Declaration

```java
public final class LvcSemanticDiscardTask extends LvcChunkedTaskBase<LvcSemanticDiscardTask.Result>
{
```

`final` with a single result type: the task cannot be extended and its `execute` loop is inherited from `LvcChunkedTaskBase`, which calls `step()` repeatedly until the tick budget is exhausted, `step()` returns `true`, or `shouldContinueWithinTick()` returns `false`. Extending the chunked base rather than `LvcTaskBase` is what gives the task its per-tick deadline and its overridable `executionDeadlineNanos`/`shouldContinueWithinTick` hooks.

---

## 4. Instance Fields

```java
private static final String DISPLAY_NAME;
private final Path repositoryDirectory;
private final Level world;
private final LvcOperationJournal.Operation journalOperation;
@Nullable private final String journalTargetBranch;
@Nullable private final String journalSourceBranch;
@Nullable private final String journalPreviousHead;
@Nullable private String requestedCommitId;
@Nullable private Git git;
@Nullable private RevWalk revWalk;
@Nullable private RevCommit commit;
@Nullable private LvcManifest.Site site;
@Nullable private LvcSitePlacement placement;
@Nullable private LvcIntPosition origin;
@Nullable private LvcSiteWorkPlan workPlan;
@Nullable private LvcCommitChunkCache chunkCache;
private final Set<String> affectedRegionIds = new HashSet<>();
private List<Map.Entry<String, String>> chunkRefs = List.of();
private List<RegionBounds> regionBounds = List.of();
@Nullable private LvcSemanticRestoreEngine restoreEngine;
private boolean hasGitChanges;
private boolean journalWritten;
private boolean gitReset;
private boolean operationWillDiscard;
private boolean restoreComplete;
@Nullable private LvcTickFreezeScope tickFreezeScope;
```

| Field | Type | Description |
|-------|------|-------------|
| `DISPLAY_NAME` | `String` | Constant `"LVC Discard Changes"`, the default display name used by the two shorter constructors. |
| `repositoryDirectory` | `Path` | Final repository working tree; assigned from a `requireNonNull` guard. |
| `world` | `Level` | Final world reference; checked for `ServerLevel` at the start of `init`. |
| `journalOperation` | `LvcOperationJournal.Operation` | Final operation kind; drives the journal fields and the tick-freeze decision. |
| `journalTargetBranch` | `@Nullable String` | Final merge target branch; `null` unless supplied to the full constructor. |
| `journalSourceBranch` | `@Nullable String` | Final merge source branch; `null` unless supplied. |
| `journalPreviousHead` | `@Nullable String` | Final pre-merge `HEAD`; `null` unless supplied. |
| `requestedCommitId` | `@Nullable String` | Caller-requested revision; overwritten with the full resolved commit name in `init`. |
| `git` | `@Nullable Git` | JGit handle opened in `init` and closed in `stop`; `null` before initialization. |
| `revWalk` | `@Nullable RevWalk` | Rev walk sharing the `Git` repository; closed in `stop`. |
| `commit` | `@Nullable RevCommit` | Parsed target commit, the source of every chunk object. |
| `site` | `@Nullable LvcManifest.Site` | Site selected from the target commit's manifest. |
| `placement` | `@Nullable LvcSitePlacement` | Placement resolved from the live overlay or the cached overlay origin. |
| `origin` | `@Nullable LvcIntPosition` | Placement origin converted with `LvcIntPosition.fromList`. |
| `workPlan` | `@Nullable LvcSiteWorkPlan` | Tracking plan built from site and placement; only `blockCount()` is used, for the init log. |
| `chunkCache` | `@Nullable LvcCommitChunkCache` | Per-commit object cache handed to the restore engine; its `Stats` are logged in `result`. |
| `affectedRegionIds` | `Set<String>` | Mutable set filled by `markAffectedRegions`; region ids, not indices. |
| `chunkRefs` | `List<Map.Entry<String, String>>` | Immutable copy of `site.fullHashes().entrySet()`: chunk key to full object id. |
| `regionBounds` | `List<RegionBounds>` | Immutable list of project-space region bounds, one per site region. |
| `restoreEngine` | `@Nullable LvcSemanticRestoreEngine` | Restore state machine created in `init`; drives all world writes. |
| `hasGitChanges` | `boolean` | Snapshot of `LvcGitBranchOps.hasUncommittedChanges` taken in `init`; never refreshed. |
| `journalWritten` | `boolean` | Guards `writeJournalIfNeeded` so the journal is written exactly once. |
| `gitReset` | `boolean` | Guards `resetGitIfNeeded` so the hard reset runs at most once. |
| `operationWillDiscard` | `boolean` | Records that a mutation started; together with `hasGitChanges` it becomes `Result.discarded`. |
| `restoreComplete` | `boolean` | Latches `processNextStep()` completion so later `step` calls skip the engine. |
| `tickFreezeScope` | `@Nullable LvcTickFreezeScope` | Tick freeze acquired only for `Operation.DISCARD`; closed in `stop`. |

---

## 5. `LvcSemanticDiscardTask()` (constructor)

```java
public LvcSemanticDiscardTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                  @Nullable String commitId, LvcTaskCallbacks<Result> callbacks)
```

Convenience constructor that delegates to the seven-argument overload with `DISPLAY_NAME` and `LvcOperationJournal.Operation.DISCARD`, so the default discard path never has to name the operation explicitly.

---

## 6. `LvcSemanticDiscardTask()` (constructor: display name and journal operation)

```java
public LvcSemanticDiscardTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                  @Nullable String commitId, LvcTaskCallbacks<Result> callbacks,
                                  String displayName, LvcOperationJournal.Operation journalOperation)
```

Delegates to the full constructor with the three journal branch fields set to `null`; used when the caller wants a custom HUD name but no merge metadata, or wants to set the operation to something other than `DISCARD` while keeping the journal minimal.

---

## 7. `LvcSemanticDiscardTask()` (constructor: journal metadata)

```java
public LvcSemanticDiscardTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                  @Nullable String commitId, LvcTaskCallbacks<Result> callbacks,
                                  String displayName, LvcOperationJournal.Operation journalOperation,
                                  @Nullable String journalTargetBranch, @Nullable String journalSourceBranch,
                                  @Nullable String journalPreviousHead)
```

Calls `super(handle, displayName, callbacks, true, LITEMATICA_DIRECT_PASTE_BUDGET_NANOS)`  -  releasing the operation lock on success and reserving a 60 ms tick budget  -  then stores the operation metadata. `repositoryDirectory`, `world` and `journalOperation` must be non-null; the three optional journal strings go through `normalizeNullable` (blank becomes `null`), while `commitId` is stored unchanged so `resolveCommitId` can treat `null`/blank as `HEAD`. The constructor performs no I/O.

---

## 8. `init()`

```java
public void init()
```

The initialization sequence is deliberately front-loaded before any mutation: reject a world that is not a `ServerLevel` with `LvcUserActionException(Reason.NO_AUTHORITATIVE_WORLD)`; open `Git` and a `RevWalk` on the repository; create a `LvcCommitChunkCache`; resolve the commit id (requested, else `HEAD`); parse the commit; read its manifest and hash index through `LvcSemanticRepository.readCommitManifest`; pick the default site with `defaultSiteId`; and resolve the placement with `requireCurrentOrCachedSitePlacement`, which is the variant that falls back to the cached tracking-overlay origin because merge and recovery callers remove the overlay before scheduling. It then validates the placement dimension, converts the origin, builds the work plan, snapshots the chunk refs, precomputes `RegionBounds` for each region, samples Git dirtiness, and constructs the restore engine with callbacks into `readChunk`, `prepareWorldMutation` and `markAffectedRegions`. `Operation.DISCARD` additionally acquires the global tick freeze. Any exception is caught and passed to `fail`, which finishes the task with the failure callback; the partial `Git`/`RevWalk` handles are then closed by `stop`.

---

## 9. `executionDeadlineNanos()`

```java
protected long executionDeadlineNanos()
```

For a `ServerLevel` it returns `serverTickAwareDeadlineNanos(world, LITEMATICA_DIRECT_PASTE_BUDGET_NANOS)`: the current time plus `60 ms - (tick time of the current tick)`, clamped at zero, so a slow vanilla tick shrinks the discard's slice instead of overrunning it. Otherwise it delegates to the base implementation, which adds the 60 ms budget captured at construction. Since `init` rejects non-server worlds, the fallback is only reachable if initialization failed before the engine was built.

---

## 10. `shouldContinueWithinTick()`

```java
protected boolean shouldContinueWithinTick()
```

Returns `engine == null || !engine.shouldYieldAfterStep()`. `LvcSemanticRestoreEngine` clears `yieldAfterStep` at the start of each `processNextStep()` and currently never raises it, so this override effectively permits another `step()` until the deadline check in `execute` ends the tick slice.

---

## 11. `step()`

```java
protected boolean step() throws Exception
```

While `restoreComplete` is false it calls `requireRestoreEngine().processNextStep()` and latches the returned completion flag; an incomplete engine makes the method return `false`, which lets `LvcChunkedTaskBase.execute` re-check the deadline. Once the restore is done, a repository that was already clean and an operation that never mutated anything (`!hasGitChanges && !operationWillDiscard`) finishes immediately with `true`. Every other path calls `resetGitIfNeeded()` and then returns `true`, so the Git reset is always the last side effect of a successful discard.

---

## 12. `result()`

```java
protected Result result() throws Exception
```

Publishes completion state in a fixed order: `LvcRefreshMarker.write(repositoryDirectory, operationName.toLowerCase(Locale.ROOT), commitId)` so the overlay layer knows the repository changed; `LvcOperationJournal.delete` to retire the crash marker; then debug logging of the engine counters and `LvcCommitChunkCache.Stats`. The region count is `affectedRegionIds.size()` unless no block rewrite reported a position and entities did change  -  in that case all site regions are reported, because an entity-only restore touches every tracked chunk. It returns `new Result(commitId, regions, restoredBlocks, blockEntityRewrites, hasGitChanges || operationWillDiscard)` without re-reading Git status.

---

## 13. `updateProgressHud()`

```java
protected void updateProgressHud()
```

Clears and refills `infoHudLines` with six lines: the display name in white bold with `GuiBase.TXT_RST`, the translated phase label (`engine.phaseLabel()` or `"restore"` before the engine exists), the translated `currentProgress`/`currentTotal` chunk counter (or `0` and the chunk-ref count), then plain English lines for restored blocks, refreshed entities (`changedEntities() = cleared + spawned`) and changed subchunks. Called at the end of `init` and by `execute` whenever a tick slice ends without completing.

---

## 14. `stop()`

```java
public void stop()
```

Closes the tick-freeze scope first so the integrated server's frozen/stepping state is restored even if the callback path throws, then calls `super.stop()`, which schedules the success/failure/abort callback on the client executor and releases the operation lock there, and in a nested `finally` closes `revWalk` and `git`. The close order matters: the freeze scope's `close` may reschedule work on the server thread, while the JGit handles are only needed by the task itself.

---

## 15. `resetGitIfNeeded()`

```java
private void resetGitIfNeeded() throws Exception
```

If the task still owes a reset (`!gitReset && hasGitChanges`), it calls `markOperationWillDiscard()`  -  setting the discard flag and writing the journal  -  and then `LvcGitBranchOps.resetWorkingTreeToHead`, which opens its own `Git` handle and performs `ResetCommand.ResetType.HARD`. `gitReset` is set afterwards, so subsequent `step` calls cannot reset twice; a failure from either call propagates out of `step` and ends the task through `fail`.

---

## 16. `markOperationWillDiscard()`

```java
private void markOperationWillDiscard() throws Exception
```

Sets `operationWillDiscard = true` before doing anything that can fail, then calls `writeJournalIfNeeded()`. Setting the flag first means that even a journal write failure leaves the result flag consistent with the fact that the task intended to discard; the journal itself is the recovery record that lets `LvcProjectRecoveryWorkflow` recognize an interrupted restore.

---

## 17. `prepareWorldMutation()`

```java
private void prepareWorldMutation() throws Exception
```

This is the `LvcSemanticRestoreEngine.MutationCallback`. It marks the operation as discarding and then, only when `tickFreezeScope` is non-null (`Operation.DISCARD`), calls `clearScheduledActivity(site.regions(), origin)` to remove pending block ticks, fluid ticks and block events inside every tracked region. The engine invokes it before each real-chunk block rewrite batch, before clearing live entities, and before the first stored-entity spawn, and wraps any thrown exception in an `IOException` prefixed with `"LVC discard failed before <action>"`. For `MERGE` and other operations the method only marks the operation, because no freeze scope exists.

---

## 18. `writeJournalIfNeeded()`

```java
private void writeJournalIfNeeded() throws IOException
```

Writes the journal at most once. For `Operation.MERGE` it calls the full `LvcOperationJournal.write` overload with repository, operation, commit, target branch, source branch, previous head and phase `"restore"`; for every other operation it calls the shorter overload with repository, operation, commit and the lower-cased operation name (`"discard"`) as phase. `journalWritten` is set only after the write returns, so a failed write propagates with the flag still clear; the file is removed by `result()` on success only, not by `stop`.

---

## 19. `normalizeNullable()`

```java
private static String normalizeNullable(@Nullable String value)
```

Returns `null` for `null` or blank input and `value.trim()` otherwise. Used only by the full constructor, so the journal never records empty branch strings for the non-merge operations.

---

## 20. `readChunk()`

```java
private LvcChunk readChunk(String objectId) throws IOException
```

The `ChunkReader` callback given to the restore engine. It delegates to `requireChunkCache().read(requireCommit(), objectId)`, which first checks the per-commit/per-object LRU caches, then reads the object blob from the commit tree and decodes it with `LvcChunkCodec`. A missing blob fails with `IOException("Commit <id> is missing LVC object: <objectId>")`.

---

## 21. `markAffectedRegions()`

```java
private void markAffectedRegions(LvcIntPosition projectPos)
```

The `PositionCallback` given to the restore engine. It linearly scans `regionBounds` and adds `region.id()` for every box containing `projectPos`; region counts are small, so the linear scan avoids a spatial index. Because the engine only calls it from `markRewrittenTarget`, entity-only restores leave the set empty and `result` substitutes the full region count.

---

## 22. `resolveCommitId()`

```java
private String resolveCommitId() throws IOException
```

Returns `requestedCommitId` when it is non-null and non-blank; otherwise resolves `HEAD` with `LvcRepository.resolveHead` and throws `LvcUserActionException(Reason.MISSING_HEAD)` when the repository has no commit. `init` then parses the id with `LvcGitTreeReader.resolveCommit` and writes the full commit name back into `requestedCommitId`, so all later logging and journal writes use a canonical id.

---

## 23. `requireCommit()`

```java
private RevCommit requireCommit()
```

`Objects.requireNonNull(commit, "commit")`; a call before successful initialization is a programming error and fails with `NullPointerException`, which the base task converts into a failure callback.

---

## 24. `requireChunkCache()`

```java
private LvcCommitChunkCache requireChunkCache()
```

`Objects.requireNonNull(chunkCache, "chunkCache")`, guarding the cache created in `init`.

---

## 25. `requireCommitId()`

```java
private String requireCommitId()
```

`Objects.requireNonNull(requestedCommitId, "requestedCommitId")`, used by the journal and result paths after `init` has resolved the id.

---

## 26. `requireSite()`

```java
private LvcManifest.Site requireSite()
```

`Objects.requireNonNull(site, "site")`, guarding the site read from the commit manifest.

---

## 27. `requireRestoreEngine()`

```java
private LvcSemanticRestoreEngine requireRestoreEngine()
```

`Objects.requireNonNull(restoreEngine, "restoreEngine")`, guarding the engine built in `init`.

---

## 28. `Result` (record)

```java
public record Result(String commitId, int restoredRegionCount, int restoredBlocks, int blockEntityRewrites,
                         boolean discarded)
```

Success payload delivered by the inherited callback path. `discarded` is computed as `hasGitChanges || operationWillDiscard`: `true` when the hard reset ran or any world mutation began, which the area workflow uses to distinguish "nothing to discard" from a real rollback. The record has no validation or copying beyond the implicit canonical constructor.

---

## 29. `RegionBounds` (record)

```java
private record RegionBounds(String id, LvcIntPosition min, LvcIntPosition size)
```

Private project-space bounds cache used to map restored positions back to region ids without re-reading the manifest on every callback. The record is immutable; `min` and `size` are already converted from the manifest's integer lists, so `contains` is a pure integer comparison.

---

## 30. `of()` (RegionBounds)

```java
private static RegionBounds of(LvcManifest.Region region)
```

Builds bounds from a manifest region, converting `region.min()` and `region.size()` with `LvcIntPosition.fromList`; a list whose size is not three throws the `IllegalArgumentException` raised by that helper. Called once per region during `init` via `site.regions().stream().map(RegionBounds::of)`.

---

## 31. `contains()` (RegionBounds)

```java
private boolean contains(LvcIntPosition projectPos)
```

Half-open containment test on all three axes: `x >= min.x && x < min.x + size.x`, and likewise for `y` and `z`. The maximum face belongs to the next region (or to nothing), matching how the tracking plan iterates region blocks.
