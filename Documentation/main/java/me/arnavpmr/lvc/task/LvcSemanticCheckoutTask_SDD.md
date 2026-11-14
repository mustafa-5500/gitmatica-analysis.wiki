# LvcSemanticCheckoutTask — Software Detailed Design

> **API Documentation:** [LvcSemanticCheckoutTask.md](./LvcSemanticCheckoutTask.md)  
> **Source File:** [LvcSemanticCheckoutTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticCheckoutTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `prepareLatestCommitDelete()`](#6-preparelatestcommitdelete)
- [7. `Preflight` (class)](#7-preflight-class)
- [8. `Preflight()` (constructor)](#8-preflight-constructor)
- [9. `init()` (Preflight)](#9-init-preflight)
- [10. `step()` (Preflight)](#10-step-preflight)
- [11. `result()` (Preflight)](#11-result-preflight)
- [12. `stop()` (Preflight)](#12-stop-preflight)
- [13. `updateProgressHud()` (Preflight)](#13-updateprogresshud-preflight)
- [14. `compareChunk()`](#14-comparechunk)
- [15. `logMismatchSamples()`](#15-logmismatchsamples)
- [16. `scheduleCurrentMismatchClientSync()`](#16-schedulecurrentmismatchclientsync)
- [17. `requirePrepared()`](#17-requireprepared)
- [18. `closePreparedIfOwned()`](#18-closepreparedifowned)
- [19. `Apply` (class)](#19-apply-class)
- [20. `Apply()` (constructor)](#20-apply-constructor)
- [21. `Apply()` (constructor: target branch)](#21-apply-constructor-target-branch)
- [22. `Apply()` (constructor: previous head and branch)](#22-apply-constructor-previous-head-and-branch)
- [23. `Apply()` (constructor: full)](#23-apply-constructor-full)
- [24. `init()` (Apply)](#24-init-apply)
- [25. `step()` (Apply)](#25-step-apply)
- [26. `executionDeadlineNanos()`](#26-executiondeadlinenanos)
- [27. `shouldContinueWithinTick()`](#27-shouldcontinuewithintick)
- [28. `result()` (Apply)](#28-result-apply)
- [29. `stop()` (Apply)](#29-stop-apply)
- [30. `updateProgressHud()` (Apply)](#30-updateprogresshud-apply)
- [31. `requireRestoreEngine()`](#31-requirerestoreengine)
- [32. `writeJournalAndMoveGit()`](#32-writejournalandmovegit)
- [33. `markWorldMutation()`](#33-markworldmutation)
- [34. `writeJournalIfNeeded()`](#34-writejournalifneeded)
- [35. `PreparedCheckout` (class)](#35-preparedcheckout-class)
- [36. `PreparedCheckout()` (constructor)](#36-preparedcheckout-constructor)
- [37. `close()`](#37-close)
- [38. `world()`](#38-world)
- [39. `targetCommitId()`](#39-targetcommitid)
- [40. `currentCommitId()`](#40-currentcommitid)
- [41. `currentBranchName()`](#41-currentbranchname)
- [42. `targetShortCommitId()`](#42-targetshortcommitid)
- [43. `regionCount()`](#43-regioncount)
- [44. `readChunk()`](#44-readchunk)
- [45. `chunkCacheStats()`](#45-chunkcachestats)
- [46. `worldPos()`](#46-worldpos)
- [47. `PreflightResult` (record)](#47-preflightresult-record)
- [48. `hasUncommittedChanges()`](#48-hasuncommittedchanges)
- [49. `DiffSummary` (record)](#49-diffsummary-record)
- [50. `changedBlocks()` (DiffSummary)](#50-changedblocks-diffsummary)
- [51. `clean()`](#51-clean)
- [52. `Result` (record)](#52-result-record)
- [53. `Phase` (enum)](#53-phase-enum)
- [54. `Phase()` (constructor)](#54-phase-constructor)
- [55. `DiffStats` (class)](#55-diffstats-class)
- [56. `changedBlocks()` (DiffStats)](#56-changedblocks-diffstats)
- [57. `toSummary()`](#57-tosummary)
- [58. `addSample()`](#58-addsample)
- [59. `addClientSyncPosition()`](#59-addclientsyncposition)
- [60. `PreflightMismatchSample` (record)](#60-preflightmismatchsample-record)
- [61. `summary()`](#61-summary)
- [62. `unionChunkKeys()`](#62-unionchunkkeys)
- [63. `withChunkContext()`](#63-withchunkcontext)
- [64. `localBranchName()`](#64-localbranchname)
- [65. `normalizeNullable()`](#65-normalizenullable)


## Usage

The file supplies the direct-world checkout path of the LVC task layer: `Preflight` resolves and compares, `Apply` journals and restores, and `prepareLatestCommitDelete` prepares the same state for a version delete without a scan. `LvcCheckoutWorkflow` builds a `Preflight` from the project GUI and schedules it with `LvcOperationCoordinator.scheduleStarted`, then constructs `Apply` and schedules it with `LvcTaskScheduling.scheduleForWorld(prepared.world(), task)` after the confirmation dialog; `LvcVersionDeleteWorkflow` calls `prepareLatestCommitDelete` synchronously on the client thread and schedules `Apply` the same way. Both tasks are tick-driven: `LvcChunkedTaskBase.execute` calls `step()` repeatedly until a time budget expires, so every JGit and world access happens on the server's tick thread (the client thread in single-player) and a task can span many ticks. Task lifecycle and lock release are inherited from `LvcTaskBase`, which captures a `LvcTaskEpoch` at construction, delivers callbacks on the client executor and drops stale tasks after a world unload.

---

## 1. Overview

`LvcSemanticCheckoutTask` is the semantic ("Git-backed, block-level") checkout engine. A checkout has two distinct halves that must not interleave: deciding whether the working tree and the live world are clean enough to discard, and then rewriting the world. `Preflight` covers the first half by reading `HEAD`, the target commit, both `lvc.json` manifests and every affected chunk, comparing stored block states and block-entity payloads against the live `ServerLevel`. `Apply` covers the second half by writing an `LvcOperationJournal` entry, moving or resetting the Git working tree, and running `LvcSemanticRestoreEngine` over the target site until it reports completion. `prepareLatestCommitDelete` is a shortcut that builds a `PreparedCheckout` directly from `HEAD` and its first parent, because a version delete has no target revision and always restores the parent.

The two halves are joined by `PreparedCheckout`, an ownership token that holds the open `Git` and `RevWalk` handles, both parsed commits, both site manifests, the placement and a `LvcCommitChunkCache`. `Preflight` builds it, hands it out through `PreflightResult`, and only closes it when the scan fails, the task is stopped before `result()`, or the caller rejects the checkout; otherwise the caller passes it to `Apply`, which closes it in `stop()`. That handoff is what keeps the preflight scan and the restore on the same snapshots: `Apply` never reopens the repository before the restore, and the JGit handles stay valid across the dialog and confirmation screens between the two tasks.

Invariants protected here:

- **Server-authoritative only**  -  both preparing paths reject a non-`ServerLevel` before opening Git, and the placement dimension must match the world dimension, so a client-side proxy world can never be mutated.
- **Manifest agreement**  -  both manifests are read from their own commit tree with hydrated hash indexes, the site id comes from the current manifest, and a target manifest missing that site is rejected by `LvcManifest.site` before any world or Git change.
- **Dirty means stop**  -  `PreflightResult.hasUncommittedChanges()` combines Git dirtiness with the current-commit diff only; the target diff never blocks a checkout.
- **Journal before mutation**  -  `Apply` writes the journal before the Git move and before the first block write, so `LvcProjectRecoveryWorkflow` can resume or reverse an interrupted checkout.
- **One owner per checkout**  -  `PreparedCheckout.close()` is idempotent and `Apply` always closes in `stop()`, so a failed, aborted or completed checkout releases its JGit handles exactly once.

Nested types:

- `Preflight`  -  chunked task that resolves the checkout and diffs the world against both commits; produces `PreflightResult`.
- `Apply`  -  chunked task that journals, moves Git and drives `LvcSemanticRestoreEngine`; produces `Result`.
- `PreparedCheckout`  -  `AutoCloseable` ownership token holding the resolved checkout inputs and JGit handles.
- `PreflightResult`  -  `record(PreparedCheckout prepared, DiffSummary currentDiff, DiffSummary targetDiff, boolean gitChanges)`.
- `DiffSummary`  -  `record(int scannedChunks, int changedChunks, int stateMismatches, int blockEntityMismatches)` with `changedBlocks()` and `clean()`.
- `Result`  -  `record(String commitId, int regionCount, int restoredBlocks, int blockEntityRewrites)`.
- `Phase`  -  private enum with constants `CHECKOUT("checkout")` and `RESTORE("restore")`, the pre-engine HUD label.
- `DiffStats`  -  private mutable accumulator with the four counters, a capped sample list and a `LongOpenHashSet` of client-sync positions.
- `PreflightMismatchSample`  -  private record describing one retained mismatch sample.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticCheckoutTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.TreeSet;
import javax.annotation.Nullable;
import it.unimi.dsi.fastutil.longs.LongOpenHashSet;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import net.minecraft.core.BlockPos;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.entity.BlockEntity;
import net.minecraft.world.level.block.state.BlockState;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcUserActionException;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.semantic.LvcSemanticWorldApplier;
import me.arnavpmr.lvc.semantic.LvcTrackedBlockEntityPayload;
import me.arnavpmr.lvc.semantic.LvcTrackedBlockCursor;
import me.arnavpmr.lvc.storage.LvcCanonicalNbt;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.storage.LvcRepository;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.util.StringUtils;
```

- JGit (`Git`, `Constants`, `ObjectId`, `Repository`, `RevCommit`, `RevWalk`)  -  opening the repository, resolving `HEAD`, parsing both commits, checking out the target, and recognizing the `refs/heads/` prefix.
- `java.io.IOException` and `java.nio.file.Path`  -  the failure type of chunk reads, journal writes and Git operations, and the repository working-tree path.
- `java.util` (`ArrayList`, `List`, `Map`, `Objects`, `TreeSet`)  -  the sample list and chunk-ref snapshots, argument guards and the sorted chunk-key union.
- `javax.annotation.Nullable`  -  the detached-`HEAD` branch name, the optional restore engine, the journal overrides and the two nullable helper parameters.
- `it.unimi.dsi.fastutil.longs.LongOpenHashSet`  -  compact storage for client-sync block positions keyed by `BlockPos.asLong()`.
- Minecraft (`BlockPos`, `ServerLevel`, `Level`, `BlockState`)  -  world access, restore-target validation and position formatting.
- `me.arnavpmr.lvc` model and semantic types  -  manifest/site/placement data, chunk decoding, tracked-block traversal, block-state parsing/acceptance checks, block-entity comparison and world-position conversion.
- `LvcSemanticRepository`, `LvcGitTreeReader`, `LvcGitBranchOps`, `LvcRepository`  -  manifest reads from a commit, revision resolution, dirty-tree detection, working-tree reset and checkout primitives.
- `LvcTrackingOverlayService` and `LvcMinecraftWorldReader`  -  requiring the loaded tracking placement and converting a live state back to its canonical string.
- `LvcDiagnostics`, `LvcUserActionException`  -  structured debug/info logging and the user-facing failure reasons.
- `GuiBase` and `StringUtils`  -  HUD color codes and translated HUD labels.
- `java.util.Arrays`, `BlockEntity`, `LvcCanonicalNbt`, `LvcChunkCodec` and `LvcChunkStore` are imported but not referenced anywhere in this compilation unit; chunk decoding and object-path handling reach this class through `LvcCommitChunkCache` instead.

---

## 3. Class Declaration

```java
public final class LvcSemanticCheckoutTask
{
```

`final` with a private constructor and no instance state: the class is a namespace for the two static entry points and for the nested task types that carry all mutable state. The nested types are `public static final` where callers instantiate them (`Preflight`, `Apply`, `PreparedCheckout`) and `private` where they are implementation detail (`Phase`, `DiffStats`, `PreflightMismatchSample`).

---

## 4. Instance Fields

```java
private static final int PREFLIGHT_MISMATCH_SAMPLE_LIMIT;
```

| Field | Type | Description |
|-------|------|-------------|
| `PREFLIGHT_MISMATCH_SAMPLE_LIMIT` | `int` | Constant `8`; upper bound on retained `PreflightMismatchSample` entries per diff side. `DiffStats.addSample` drops further samples while the counters keep incrementing, so the log stays bounded on large sites. |

The nested task types declare their own fields, documented in sections 7 (`Preflight`), 19 (`Apply`), 35 (`PreparedCheckout`), 53 (`Phase`), 55 (`DiffStats`) and 60 (`PreflightMismatchSample`).

---

## 5. Constructor

```java
private LvcSemanticCheckoutTask()
```

Empty private constructor that makes the utility namespace non-instantiable; it has no side effects.

---

## 6. `prepareLatestCommitDelete()`

```java
public static PreparedCheckout prepareLatestCommitDelete(LvcOperationHandle handle, Path repositoryDirectory,
                                                             Level world) throws Exception
```

Builds the checkout state for "delete the latest version, keep the changes", where the target is always the first parent of `HEAD`. It runs synchronously on the caller's thread and is the only preparing entry point that is not a scheduled task; `LvcVersionDeleteWorkflow` calls it directly, then inspects the returned branch name and schedules `Apply` with `resetTargetBranchToCommit=true` and `Operation.DELETE_VERSION`.

Order of operations:

1. Rejects a `world` that is not a `ServerLevel` with `LvcUserActionException(Reason.NO_AUTHORITATIVE_WORLD, "Semantic LVC delete version requires server-authoritative world access")`.
2. Opens `Git` and a `RevWalk`, resolves `HEAD` through `LvcRepository.resolveHead` and parses it; a null head fails with `LvcUserActionException(Reason.MISSING_HEAD, "LVC repository has no HEAD commit to delete")`.
3. Rejects a root commit (`getParentCount() == 0`) with `IOException("Cannot delete the only version")` and parses `currentCommit.getParent(0)` as the target.
4. Converts `repository.getFullBranch()` through `localBranchName`; a detached or non-local `HEAD` fails with `IOException("LVC repository is not on a local branch")`, because the delete needs a branch to reset.
5. Reads both manifests with `LvcSemanticRepository.readCommitManifest` (hydrating each site's hash index from its commit tree), takes the site id from `defaultSiteId(currentManifest)` and resolves the same site in both manifests; a missing target site surfaces as `IllegalArgumentException` from `LvcManifest.site`.
6. Requires the tracking placement (`LvcTrackingOverlayService.requireSitePlacement`, which throws `LvcUserActionException(MISSING_PLACEMENT)` when no overlay is loaded) and validates its dimension against the world (`WRONG_DIMENSION`).
7. Constructs the `PreparedCheckout` with `LvcIntPosition.fromList(placement.origin())`, clears its own handle variables so the catch block does not close them, logs the branch/commits/site/origin/chunk count and returns the checkout.

Failure handling is a single catch that closes the `RevWalk` and `Git` only when they were not handed to the checkout, then rethrows the original exception; the returned checkout owns both handles and the `LvcCommitChunkCache` over the repository.

---

## 7. `Preflight` (class)

```java
public static final class Preflight extends LvcChunkedTaskBase<PreflightResult>
{
```

```java
private final Path repositoryDirectory;
private final Level world;
private final String targetCommitId;
@Nullable private PreparedCheckout prepared;
private List<String> preflightChunkKeys;
private final DiffStats currentDiff;
private final DiffStats targetDiff;
private int nextChunkIndex;
private boolean hasGitChanges;
private boolean handoff;
```

| Field | Type | Description |
|-------|------|-------------|
| `repositoryDirectory` | `Path` | Repository to preflight; set once from the constructor. |
| `world` | `Level` | World to compare against; must be a `ServerLevel` for `init()` to succeed. |
| `targetCommitId` | `String` | Revision expression resolved in `init()`; not validated until then. |
| `prepared` | `PreparedCheckout` | Open checkout built by `init()`; nullable because construction may fail or the result may not be read. |
| `preflightChunkKeys` | `List<String>` | Immutable sorted union of both sites' chunk keys; replaced once in `init()`. |
| `currentDiff` | `DiffStats` | Accumulator for the current-commit comparison; supports state mismatches plus client sync. |
| `targetDiff` | `DiffStats` | Accumulator for the target-commit comparison; additionally detects block-entity-only differences. |
| `nextChunkIndex` | `int` | Index of the next key to process; monotonic, never reset. |
| `hasGitChanges` | `boolean` | Result of `LvcGitBranchOps.hasUncommittedChanges`; copied into the checkout as `gitChanges`. |
| `handoff` | `boolean` | Set by `result()`; suppresses `closePreparedIfOwned()` so the caller can consume `prepared`. |

The task exists to combine two questions in one pass over the site: "does the world differ from the commit we are on?" (blocks the checkout) and "how much would the target change?" (diagnostics only). Both sides are computed through the same `compareChunk` code with different flags, which keeps the mismatch accounting symmetric.

---

## 8. `Preflight()` (constructor)

```java
public Preflight(LvcOperationHandle handle, Path repositoryDirectory, Level world, String targetCommitId,
                 LvcTaskCallbacks<PreflightResult> callbacks)
```

Delegates to `LvcChunkedTaskBase(handle, "LVC Checkout Preflight", callbacks, false, LITEMATICA_VERIFIER_BUDGET_NANOS)`. The `releaseLockOnSuccess=false` is deliberate: the operation lock acquired by the GUI must stay held while the user reads the unsaved-changes notice or the confirmation dialog, and is released later either by `Apply` or by the workflow's `LvcTaskRegistry.release`. The 50 ms verifier budget matches other read-only comparison tasks. The constructor only null-checks `repositoryDirectory`, `world` and `targetCommitId`; the world/commit safety checks happen in `init()`, so an invalid world fails as a task failure with a callback instead of a constructor exception.

---

## 9. `init()` (Preflight)

```java
public void init()
```

Resolves everything the scan needs and builds the checkout. It rejects a non-`ServerLevel` (`NO_AUTHORITATIVE_WORLD`), opens `Git` plus `RevWalk`, resolves `HEAD` (`MISSING_HEAD` when absent), parses the current commit, resolves the target through `LvcGitTreeReader.resolveCommit` (blank or unknown revisions fail with `IOException`), computes `localBranchName(repository.getFullBranch())`, reads both manifests, resolves the default site and its placement, and validates the placement dimension.

It then constructs `PreparedCheckout`, computes `unionChunkKeys(currentSite, targetSite)` into the immutable `preflightChunkKeys`, records `LvcGitBranchOps.hasUncommittedChanges` in both `hasGitChanges` and `prepared.gitChanges`, logs the resolved ids, dimension, origin, chunk count, dirty flag and budget, and refreshes the HUD. `Preflight` accepts a detached `HEAD` here (the branch name is nullable), unlike `prepareLatestCommitDelete`. Any exception closes the still-owned JGit handles, closes a partially built checkout and calls `this.fail(e)`; it never escapes `init()`.

---

## 10. `step()` (Preflight)

```java
protected boolean step() throws Exception
```

One call handles exactly one chunk key, so the base loop can stop at the deadline between any two chunks. When `nextChunkIndex` has reached `preflightChunkKeys.size()`, the step finishes the scan: it logs the four diff counters plus `LvcCommitChunkCache.Stats` (`commitHits`, `objectHits`, `misses`, `commitEntries`, `objectEntries`), logs the retained samples for both labels, queues a client resync for the current-side mismatches and returns `true`.

Otherwise it takes the key at `nextChunkIndex`, looks up the current and target object ids from the two sites' `fullHashes` maps (either may be absent, which means the chunk exists on only one side), and for each present id reads the chunk from its own commit and calls `compareChunk`. The current call passes `label="current"`, `detectBlockEntityOnlyChanges=false`, `syncStateMismatches=true`; the target call passes `label="target"`, `detectBlockEntityOnlyChanges=true`, `syncStateMismatches=false`. The index is incremented last, so a failure leaves the task pointing at the chunk that failed.

---

## 11. `result()` (Preflight)

```java
protected PreflightResult result()
```

Requires the prepared checkout, sets `handoff = true` and returns `new PreflightResult(checkout, currentDiff.toSummary(), targetDiff.toSummary(), hasGitChanges)`. Setting the flag before returning is what transfers ownership: `stop()` runs after `complete(result())` in the base task and will no longer close the checkout, so the success callback is responsible for closing it or for constructing `Apply`.

---

## 12. `stop()` (Preflight)

```java
public void stop()
```

Wraps `super.stop()` in `try/finally` and calls `closePreparedIfOwned()` in the finally block. `super.stop()` delivers the success/failure/abort callback and releases the operation lock when appropriate, so closing afterwards is safe and guarantees that an aborted preflight does not leak its `Git`/`RevWalk` handles.

---

## 13. `updateProgressHud()` (Preflight)

```java
protected void updateProgressHud()
```

Clears `infoHudLines` and rebuilds it with two entries: the bold `getDisplayName()` line and `StringUtils.translate("gitmatica.gui.label.lvc_project.task_chunks", nextChunkIndex, preflightChunkKeys.size())`. The base `execute` calls this whenever the tick budget expires and after `init()`, so the HUD always reflects the last completed chunk.

---

## 14. `compareChunk()`

```java
private void compareChunk(PreparedCheckout checkout, RevCommit commit, String chunkKey, String objectId,
                          LvcChunk chunk, DiffStats stats, String label,
                          boolean detectBlockEntityOnlyChanges, boolean syncStateMismatches) throws IOException
```

Compares every stored tracked block of one chunk against the live world and accumulates the result in `stats`. For each `LvcTrackedBlockCursor.StoredBlock` it validates the restore target (`LvcSemanticWorldApplier.validateRestoreTarget`, which throws `OUT_OF_WORLD_BOUNDS` or `TRACKED_CHUNK_UNLOADED`), captures `block.blockState()`, parses it with `parseRestoreBlockState` and reads the live state from `checkout.world`.

If `isRestoredStateAcceptable(currentState, targetState)` is false, it increments `stateMismatches`, records a `"block-state"` sample whose expected value is the stored string and whose actual value is `LvcMinecraftWorldReader.blockStateString(currentState)`, optionally queues the position for client sync, and marks the chunk dirty. Otherwise, when `detectBlockEntityOnlyChanges` is set and `LvcTrackedBlockEntityPayload.matches` fails, it increments `blockEntityMismatches`, records a `"block-entity"` sample using `describeStored`/`describeWorld`, and marks the chunk dirty. Any per-block exception is rethrown as `LvcSemanticWorldApplier.withPositionContext("checkout preflight " + label, coordinate, maskIndex, trackedOrdinal, projectPos, blockPos, blockState, blockEntityBytes, e)`; any exception escaping the walk is wrapped by `withChunkContext("preflight " + label, chunkKey, objectId, commit.getName(), stats.scannedChunks, e)`. `scannedChunks` is incremented after the walk and `changedChunks` once per dirty chunk, so a chunk with both a state and a block-entity mismatch still counts once in `changedChunks` (and in practice only one of the two is recorded, because the state check is an `if`/`else if` chain).

---

## 15. `logMismatchSamples()`

```java
private void logMismatchSamples(String label, DiffStats stats)
```

No-op when no sample was retained. Otherwise it logs every sample at info level as `"semantic checkout preflight {} mismatch sample: {}"` with `sample.summary()`, then computes `omitted = stats.changedBlocks() - stats.samples.size()` and, when positive, logs `"semantic checkout preflight {} mismatch samples omitted={}"`. Because the list is capped at `PREFLIGHT_MISMATCH_SAMPLE_LIMIT`, `omitted` is exactly the number of mismatches that were counted but not retained.

---

## 16. `scheduleCurrentMismatchClientSync()`

```java
private void scheduleCurrentMismatchClientSync(PreparedCheckout checkout)
```

Returns immediately when `currentDiff.clientSyncPositions` is empty. Otherwise it schedules `LvcAuthoritativeClientSyncTask.schedule(checkout.world, positions)` to resend the mismatched blocks to the client, then logs the position count and `stateMismatches` at info level. Only state mismatches queue positions and only for the current manifest; the target side is informational, so its block-entity-only differences never trigger a resync.

---

## 17. `requirePrepared()`

```java
private PreparedCheckout requirePrepared()
```

Returns `this.prepared` after `Objects.requireNonNull(this.prepared, "prepared")`. It is used by `step()` and `result()` so a task that was stepped before `init()` succeeded fails with a `NullPointerException` instead of dereferencing `null` further down.

---

## 18. `closePreparedIfOwned()`

```java
private void closePreparedIfOwned()
```

Closes `prepared` and sets it to `null` when `handoff` is false. It is called from the `init()` failure path and from `stop()`, which makes the two paths idempotent and ensures a checkout is closed at most once by the preflight while still allowing `result()` to transfer it.

---

## 19. `Apply` (class)

```java
public static final class Apply extends LvcChunkedTaskBase<Result>
{
```

```java
private final PreparedCheckout checkout;
@Nullable private final String targetBranchName;
@Nullable private final String previousHeadOverride;
@Nullable private final String previousBranchOverride;
private final boolean resetTargetBranchToCommit;
private final LvcOperationJournal.Operation journalOperation;
private final List<Map.Entry<String, String>> chunkRefs;
private Phase phase;
@Nullable private LvcSemanticRestoreEngine restoreEngine;
private boolean journalWritten;
private boolean gitMoved;
```

| Field | Type | Description |
|-------|------|-------------|
| `checkout` | `PreparedCheckout` | Resolved checkout; closed by `stop()`. |
| `targetBranchName` | `String` | Trimmed branch to check out, or `null` for a detached commit checkout. |
| `previousHeadOverride` | `String` | Replacement for the journal's `previousHead`; `null` falls back to `checkout.currentCommitId()`. |
| `previousBranchOverride` | `String` | Replacement for the journal's `previousBranch`; `null` falls back to `checkout.currentBranchName()`. |
| `resetTargetBranchToCommit` | `boolean` | `true` performs `checkoutBranchAndResetToCommit` (version delete), `false` performs `checkoutBranchToWorkingTree`. |
| `journalOperation` | `LvcOperationJournal.Operation` | Operation written to the journal and used as the refresh-marker reason. |
| `chunkRefs` | `List<Map.Entry<String, String>>` | Immutable snapshot of the target site's `fullHashes` entries; handed to the engine and used as the HUD total. |
| `phase` | `Phase` | HUD label used before the engine exists; starts at `Phase.CHECKOUT`. |
| `restoreEngine` | `LvcSemanticRestoreEngine` | Engine created by `init()`; nullable only between construction and initialization. |
| `journalWritten` | `boolean` | Makes `writeJournalIfNeeded` write at most once. |
| `gitMoved` | `boolean` | Marks that the journal and Git move are done, so `step()` switches to the engine. |

`Apply` is intentionally two-phased: the Git move is a single blocking operation that must happen exactly once, while world restoration is chunked and can span many ticks. Keeping them in one task guarantees that the journal exists before Git and before the first block is touched, and that a failure in either half still runs `stop()` and closes the checkout.

---

## 20. `Apply()` (constructor)

```java
public Apply(LvcOperationHandle handle, PreparedCheckout checkout, LvcTaskCallbacks<Result> callbacks)
```

Delegates to the full constructor with `targetBranchName = null`, both overrides `null`, `resetTargetBranchToCommit = false`, `Operation.CHECKOUT` and display name `"LVC Checkout"`. The resulting task checks the target commit out detached and records a plain checkout journal entry. No call site in the current tree uses this overload; it is the detached-commit default.

---

## 21. `Apply()` (constructor: target branch)

```java
public Apply(LvcOperationHandle handle, PreparedCheckout checkout, @Nullable String targetBranchName,
             LvcTaskCallbacks<Result> callbacks)
```

Delegates to the full constructor with `null` overrides, `resetTargetBranchToCommit = false`, `Operation.CHECKOUT` and `"LVC Checkout"`. A non-blank branch name makes the first step check out that branch without moving its tip, which is the normal branch-switch case.

---

## 22. `Apply()` (constructor: previous head and branch)

```java
public Apply(LvcOperationHandle handle, PreparedCheckout checkout, @Nullable String targetBranchName,
             @Nullable String previousHeadOverride, @Nullable String previousBranchOverride,
             LvcTaskCallbacks<Result> callbacks)
```

Delegates to the full constructor with `resetTargetBranchToCommit = false`, `Operation.CHECKOUT` and `"LVC Checkout"`. The overrides only affect the journal's `previousHead`/`previousBranch`, which recovery uses to undo a partially applied checkout when the recorded `HEAD` is not the commit the checkout object was built from. No call site in the current tree uses this overload; the recovery workflow calls the full constructor directly.

---

## 23. `Apply()` (constructor: full)

```java
public Apply(LvcOperationHandle handle, PreparedCheckout checkout, @Nullable String targetBranchName,
             @Nullable String previousHeadOverride, @Nullable String previousBranchOverride,
             boolean resetTargetBranchToCommit, LvcOperationJournal.Operation journalOperation,
             String displayName, LvcTaskCallbacks<Result> callbacks)
```

Calls `super(handle, displayName, callbacks, true, LITEMATICA_DIRECT_PASTE_BUDGET_NANOS)`: the lock is released when the task stops successfully, and the budget is the 60 ms direct-paste window used by other world-writing tasks. It null-checks `checkout` and `journalOperation`, normalizes `targetBranchName` (blank becomes `null`, otherwise trimmed) and both overrides (through `normalizeNullable`), and snapshots `checkout.targetSite.fullHashes().entrySet()` into `chunkRefs` with `List.copyOf`. No Git or world access happens in the constructor, which lets the GUI build the task while a confirmation dialog is open.

---

## 24. `init()` (Apply)

```java
public void init()
```

Logs the target commit, branch (or `"<detached>"`), chunk count, region count and the fixed `blockEntityOnlyRestore=true` flag, then builds the restore engine: `new LvcSemanticRestoreEngine(checkout.world, checkout.targetSite, checkout.origin, chunkRefs, objectId -> checkout.readChunk(checkout.targetCommit, objectId), this::markWorldMutation, projectPos -> { }, LvcSemanticRestoreEngine.Options.checkout(checkout.targetCommit.getName()))`. `Options.checkout` selects `TargetMode.RESTORE` with block-entity-only restoration and stored-entity restoration enabled, and the restored-position callback is intentionally empty because this task does not update a GUI selection. The method ends with `updateProgressHud()`; it performs no Git or world mutation, so a constructed task can sit idle until scheduled.

---

## 25. `step()` (Apply)

```java
protected boolean step() throws Exception
```

Guards the one-shot Git phase with `gitMoved`. On the first call it runs `writeJournalAndMoveGit()`, sets `phase = Phase.RESTORE` and returns `false`, leaving the rest of the tick budget for the engine on the following iteration of the base loop. Every later call returns `restoreEngine.processNextStep()`, which walks the engine's phases (initial scan, diff rewrite, stored-entity restore, client sync) and returns `true` only at completion. Because the engine is chunked internally, a large site continues across ticks with the task's deadline recomputed each tick.

---

## 26. `executionDeadlineNanos()`

```java
protected long executionDeadlineNanos()
```

Returns `serverTickAwareDeadlineNanos(checkout.world, LITEMATICA_DIRECT_PASTE_BUDGET_NANOS)`, the base helper that subtracts the duration of the last vanilla tick (from `getTickTimesNanos()[getTickCount() % 100]`) from the 60 ms budget. On a busy server the task therefore gets little or no work done in that tick instead of pushing the tick further over budget.

---

## 27. `shouldContinueWithinTick()`

```java
protected boolean shouldContinueWithinTick()
```

Returns `true` unless a restore engine exists and `engine.shouldYieldAfterStep()` is set. The engine clears its `yieldAfterStep` flag at the start of every `processNextStep` and no code path in `LvcSemanticRestoreEngine` currently sets it, so the method returns `true` for every step of this task today; the override documents and preserves the engine's per-step yield contract for phases that may later need one step per tick.

---

## 28. `result()` (Apply)

```java
protected Result result() throws Exception
```

Finalizes a successful checkout in a fixed order: writes the refresh marker via `LvcRefreshMarker.write(checkout.repositoryDirectory, journalOperation.name().toLowerCase(Locale.ROOT), checkout.targetCommit.getName())` (reasons `"checkout"` or `"delete_version"`), deletes the journal with `LvcOperationJournal.delete`, logs the engine counters and chunk-cache statistics, and returns `new Result(targetCommit.getName(), targetSite.regions().size(), engine.restoredBlocks(), engine.blockEntityRewrites())`. If the marker write fails, the journal is still present and recovery can run; if the journal delete fails, the task fails even though the world and Git are already updated, and the refresh marker written in the previous step stays in place.

---

## 29. `stop()` (Apply)

```java
public void stop()
```

Calls `super.stop()` (callback delivery, lock release, info-HUD removal) inside `try` and `checkout.close()` in `finally`. Closing after the callback delivery is safe because the callback only reads the `Result`, and the `finally` guarantees that a failed or aborted apply releases the JGit handles as well.

---

## 30. `updateProgressHud()` (Apply)

```java
protected void updateProgressHud()
```

Rebuilds the HUD with four lines: the bold display name; a translated `gitmatica.gui.label.lvc_project.task_phase` line carrying the current phase label (`engine.phaseLabel()` when the engine exists, otherwise `phase.label`); a translated `gitmatica.gui.label.lvc_project.task_chunks` line with `engine.currentProgress()`/`engine.currentTotal()` (or `0`/`chunkRefs.size()` before initialization); and an untranslated `"Restored blocks: " + engine.restoredBlocks()` line that shows `0` before initialization. The last line is hard-coded English rather than a translation key.

---

## 31. `requireRestoreEngine()`

```java
private LvcSemanticRestoreEngine requireRestoreEngine()
```

Returns `restoreEngine` after `Objects.requireNonNull(..., "restoreEngine")`. It is used by `step()` after the Git phase and by `result()`, so a task that skipped `init()` fails immediately rather than halfway through a restore.

---

## 32. `writeJournalAndMoveGit()`

```java
private void writeJournalAndMoveGit() throws Exception
```

Performs the durable, one-shot half of the checkout:

1. `writeJournalIfNeeded("checkout")` persists the operation journal before anything is moved or written.
2. If `checkout.gitChanges` is set, `LvcGitBranchOps.resetWorkingTreeToHead` hard-resets the working tree before the checkout; only `Preflight.init()` sets that flag, so the reset runs on the checkout path and not on the version-delete path, where the hard reset performed by `checkoutBranchAndResetToCommit` discards local modifications anyway.
3. With a target branch, it calls `LvcGitBranchOps.checkoutBranchAndResetToCommit(directory, branch, targetCommitId)` when `resetTargetBranchToCommit` is set, otherwise `checkoutBranchToWorkingTree(directory, branch)`. Without a branch it calls `checkoutCommitToWorkingTree(directory, targetCommitId)`.
4. It sets `gitMoved = true` and logs the target, branch (or `"<detached>"`) and reset flag.

A JGit failure propagates out of `step()`, so the base task fails the operation and `stop()` closes the checkout; the journal written in step 1 remains on disk for `LvcProjectRecoveryWorkflow`, while `gitMoved` stays false.

---

## 33. `markWorldMutation()`

```java
private void markWorldMutation() throws IOException
```

The mutation callback passed to `LvcSemanticRestoreEngine`; the engine invokes it before its first block rewrite and before entity spawn/clear operations. It calls `writeJournalIfNeeded("restore")`. Because the same task already wrote the journal with phase `"checkout"` in `writeJournalAndMoveGit`, this call normally does nothing; it exists so a future flow that restores before moving Git still gets a journal entry before touching the world.

---

## 34. `writeJournalIfNeeded()`

```java
private void writeJournalIfNeeded(String phase) throws IOException
```

Writes the journal once per task. It resolves `previousHead` as `previousHeadOverride` when non-null, otherwise `checkout.currentCommitId()`, and `previousBranch` as `previousBranchOverride` when non-null, otherwise `checkout.currentBranchName()`; then it dispatches on `journalOperation`: `LvcOperationJournal.writeDeleteVersion(directory, targetCommitId, targetBranchName, previousHead, previousBranch, phase)` for `Operation.DELETE_VERSION`, and `LvcOperationJournal.writeCheckout(...)` for every other value. A successful write sets `journalWritten`, so subsequent calls with a different phase return without rewriting the file and the phase recorded is whichever call ran first (`"checkout"` in the current flow).

---

## 35. `PreparedCheckout` (class)

```java
public static final class PreparedCheckout implements AutoCloseable
{
```

```java
private final LvcOperationHandle handle;
private final Path repositoryDirectory;
private final ServerLevel world;
private final Git git;
private final RevWalk revWalk;
private final RevCommit currentCommit;
private final RevCommit targetCommit;
@Nullable private final String currentBranchName;
private final LvcManifest.Site currentSite;
private final LvcManifest.Site targetSite;
private final LvcSitePlacement placement;
private final LvcIntPosition origin;
private final LvcCommitChunkCache chunkCache;
private boolean gitChanges;
private boolean closed;
```

| Field | Type | Description |
|-------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation identity captured at preparation time; not read after construction and has no accessor. |
| `repositoryDirectory` | `Path` | Repository working tree used by `Apply` for the journal, Git move and refresh marker. |
| `world` | `ServerLevel` | Authoritative world; `Apply` mutates it and schedules client syncs on it. |
| `git` | `Git` | Open repository handle; closed by `close()`. |
| `revWalk` | `RevWalk` | Open walk used to parse the commits and read chunk objects; closed by `close()`. |
| `currentCommit` | `RevCommit` | Parsed `HEAD` at preparation time; becomes the journal's previous head by default. |
| `targetCommit` | `RevCommit` | Parsed commit to apply. |
| `currentBranchName` | `String` | Short local branch name, or `null` when `HEAD` was detached. |
| `currentSite` | `LvcManifest.Site` | Site manifest from `currentCommit`; supplies the chunk keys compared on the current side. |
| `targetSite` | `LvcManifest.Site` | Site manifest from `targetCommit`; supplies the chunk keys, object ids and region count to restore. |
| `placement` | `LvcSitePlacement` | Loaded tracking placement; its origin produced `origin` and its dimension was validated before construction. The field itself is not read after construction. |
| `origin` | `LvcIntPosition` | Placement origin; the offset between project and world coordinates. |
| `chunkCache` | `LvcCommitChunkCache` | Per-checkout LRU cache of decoded chunks; no close required. |
| `gitChanges` | `boolean` | Mutable dirty-tree flag filled by `Preflight.init()`; safe because both classes are nested in the same file. |
| `closed` | `boolean` | Idempotence guard for `close()`. |

The class is the unit of ownership in this design: both preparing paths allocate the JGit handles and immediately wrap them here, and every caller either closes the object or passes it to `Apply`, which closes it in `stop()`. Because the object is `AutoCloseable` and its `close()` is idempotent, a GUI can close it on the "cancel" branch of a dialog while a defensive close in `stop()` stays harmless.

---

## 36. `PreparedCheckout()` (constructor)

```java
private PreparedCheckout(LvcOperationHandle handle, Path repositoryDirectory, ServerLevel world, Git git, RevWalk revWalk,
                         RevCommit currentCommit, RevCommit targetCommit, @Nullable String currentBranchName,
                         LvcManifest.Site currentSite, LvcManifest.Site targetSite,
                         LvcSitePlacement placement, LvcIntPosition origin)
```

Assigns all fields in declaration order, applying `Objects.requireNonNull` to every argument except `currentBranchName`, then creates the chunk cache with `new LvcCommitChunkCache(git.getRepository())`. The constructor is private so only `prepareLatestCommitDelete` and `Preflight.init()` can create one, which is what keeps the single-owner rule enforceable. It performs no I/O beyond obtaining the repository reference.

---

## 37. `close()`

```java
public void close()
```

Returns immediately when `closed` is already set; otherwise it sets the flag first, then closes `revWalk` and `git` in that order. Closing the walk before the repository is safe because `RevWalk` releases its own object reader and never closes its repository, and the early flag means a second call never touches the closed handles.

---

## 38. `world()`

```java
public ServerLevel world()
```

Returns the stored `ServerLevel`. `LvcCheckoutWorkflow` passes it to `LvcTaskScheduling.scheduleForWorld` when it schedules `Apply`; `Apply` uses it for the deadline calculation and as the engine's world.

---

## 39. `targetCommitId()`

```java
public String targetCommitId()
```

Returns `targetCommit.getName()`, the full 40-character id of the commit being applied. It is the value used for the Git checkout, the journal's `targetCommit` and the refresh marker's target.

---

## 40. `currentCommitId()`

```java
public String currentCommitId()
```

Returns `currentCommit.getName()`, the full id of `HEAD` at preparation time. It is the default journal `previousHead` and the value `LvcVersionDeleteWorkflow` passes back as `previousHeadOverride` when it builds the delete task.

---

## 41. `currentBranchName()`

```java
@Nullable
public String currentBranchName()
```

Returns the short branch name computed by `localBranchName` during preparation, or `null` when `HEAD` was not on a local branch. `prepareLatestCommitDelete` refuses to build a checkout without a branch; `Preflight` allows `null`, and `Apply` falls back to `"<detached>"` in logs and diagnostics when it is absent.

---

## 42. `targetShortCommitId()`

```java
public String targetShortCommitId()
```

Returns `targetCommit.getName().substring(0, Math.min(8, id.length()))`, the eight-character abbreviation used in messages; `Math.min` keeps the substring valid for commit ids shorter than eight characters.

---

## 43. `regionCount()`

```java
public int regionCount()
```

Returns `targetSite.regions().size()`, the number of tracked sub-regions of the target manifest. It is exposed so a caller can report what was checked out without reaching into the site object.

---

## 44. `readChunk()`

```java
private LvcChunk readChunk(RevCommit commit, String objectId) throws IOException
```

Delegates to `chunkCache.read(commit, objectId)`. The cache keys first on the commit/object pair and then on the object id alone, reading `LvcChunkStore.objectRepositoryPath(objectId)` from the commit tree via `LvcGitTreeReader.readCommitFile` on a miss and decoding it with `LvcChunkCodec.decode`. A missing path throws `IOException("Commit <id> is missing LVC object: <objectId>")`, the failure produced when a commit tree lacks an object its manifest still references.

---

## 45. `chunkCacheStats()`

```java
private LvcCommitChunkCache.Stats chunkCacheStats()
```

Returns `chunkCache.stats()`: the hit counters (`commitHits` for a hit on the commit/object pair, `objectHits` for a hit on the object id after a tree read), `misses` for objects that had to be decoded, and the current `commitEntries`/`objectEntries` sizes of the two LRU maps. Both `Preflight` and `Apply` read it only when logging their completion line, so it has no side effect on the cache.

---

## 46. `worldPos()`

```java
private BlockPos worldPos(LvcIntPosition projectPos)
```

Computes the world position of a project-space block by adding the checkout origin and converting the resulting `LvcIntPosition` to `BlockPos`. The method has no call site in the current source: `Preflight` and `Apply` obtain world positions from `LvcTrackedBlockCursor`, which applies the same origin offset while iterating. It therefore duplicates the cursor's conversion and is not part of the live path.

---

## 47. `PreflightResult` (record)

```java
public record PreflightResult(PreparedCheckout prepared, DiffSummary currentDiff, DiffSummary targetDiff,
                              boolean gitChanges)
{
```

Immutable success value of `Preflight`. It exists to carry the open checkout out of the task together with enough comparison data for the GUI to decide whether to continue, so the caller does not need to re-read the repository or re-scan the world. The record declares no explicit constructor, so the canonical constructor is implicit; its components are exposed by the generated `prepared()`, `currentDiff()`, `targetDiff()` and `gitChanges()` accessors, and the only declared method is `hasUncommittedChanges()`.

Ownership rule: `prepared` is open and owned by the callback. `LvcCheckoutWorkflow` closes it and releases the lock when `hasUncommittedChanges()` is true; otherwise it opens the confirmation dialog and passes it to `Apply`. A callback that does neither leaks the handles.

---

## 48. `hasUncommittedChanges()`

```java
public boolean hasUncommittedChanges()
```

Returns `gitChanges || !currentDiff.clean()`. It deliberately ignores `targetDiff`, because differences between the world and the target commit are the changes the checkout is about to apply, while differences against the current commit are work the user would silently lose. A single mismatching block or one dirty Git file is enough to return `true`.

---

## 49. `DiffSummary` (record)

```java
public record DiffSummary(int scannedChunks, int changedChunks, int stateMismatches, int blockEntityMismatches)
{
```

Immutable snapshot of one `DiffStats`, created by `DiffStats.toSummary()` at the end of preflight. The two mismatch counters are per block, while `changedChunks` counts chunks: a chunk with several mismatching blocks still contributes `1` there. `PreflightResult` carries one instance per manifest side, and `hasUncommittedChanges` only reads `currentDiff`.

---

## 50. `changedBlocks()` (DiffSummary)

```java
public int changedBlocks()
```

Returns `stateMismatches + blockEntityMismatches`, the total number of blocks that differ on this side. `clean()` and the preflight logging use it as the single aggregate number.

---

## 51. `clean()`

```java
public boolean clean()
```

Returns `changedBlocks() == 0`. For the current side this means the world matches the commit's tracked content; for the target side it means the checkout would change nothing.

---

## 52. `Result` (record)

```java
public record Result(String commitId, int regionCount, int restoredBlocks, int blockEntityRewrites)
{
```

Success value of `Apply`, delivered to the task callback. It carries only scalar counters so it stays valid after `stop()` has closed the checkout and the engine has been discarded: the commit id is copied from the target commit, the region count from the target site, and the two counters from the engine's final state. The GUI uses `regionCount()` to phrase the success message and ignores the block counters, which are logged instead.

---

## 53. `Phase` (enum)

```java
private enum Phase
{
    CHECKOUT("checkout"),
    RESTORE("restore");
```

```java
private final String label;
```

| Field | Type | Description |
|-------|------|-------------|
| `label` | `String` | Unlocalized phase name passed to `gitmatica.gui.label.lvc_project.task_phase`. |

A two-value progress enum used only before the restore engine exists. `Apply` starts in `CHECKOUT` and switches to `RESTORE` right after `writeJournalAndMoveGit()`; once the engine is created, the HUD prefers `engine.phaseLabel()`, whose own phases are scan, rewrite diffs, restore entities, sync client and complete. The enum is private because no caller outside this file observes the pre-engine phase.

---

## 54. `Phase()` (constructor)

```java
Phase(String label)
```

Stores the label supplied by the constant declaration; as an enum constructor it is implicitly private. It is invoked only from the two enum constants `CHECKOUT("checkout")` and `RESTORE("restore")` and performs no validation.

---

## 55. `DiffStats` (class)

```java
private static final class DiffStats
{
```

```java
private final List<PreflightMismatchSample> samples;
private final LongOpenHashSet clientSyncPositions;
private int scannedChunks;
private int changedChunks;
private int stateMismatches;
private int blockEntityMismatches;
```

| Field | Type | Description |
|-------|------|-------------|
| `samples` | `List<PreflightMismatchSample>` | Retained diagnostics, capped by `PREFLIGHT_MISMATCH_SAMPLE_LIMIT`. |
| `clientSyncPositions` | `LongOpenHashSet` | `BlockPos.asLong()` values to resend; populated only when the caller asks for sync. |
| `scannedChunks` | `int` | Number of chunks walked. |
| `changedChunks` | `int` | Number of chunks with at least one mismatch. |
| `stateMismatches` | `int` | Block-state mismatches. |
| `blockEntityMismatches` | `int` | Block-entity mismatches where the state matched. |

The class is a deliberately simple mutable accumulator owned by one `Preflight` instance and touched only from its step loop, so it needs no synchronization. It exists to keep `Preflight`'s field list short and to give `compareChunk` a uniform way to record results for either side.

---

## 56. `changedBlocks()` (DiffStats)

```java
private int changedBlocks()
```

Returns `stateMismatches + blockEntityMismatches`, the total block-level mismatch count for this side. `Preflight.logMismatchSamples` subtracts the retained sample count from it to report how many mismatches were counted but omitted; `changedChunks` is not derived from it because a chunk can contain several mismatching blocks.

---

## 57. `toSummary()`

```java
private DiffSummary toSummary()
```

Builds `new DiffSummary(scannedChunks, changedChunks, stateMismatches, blockEntityMismatches)`. The sample list and client-sync positions are not copied, because the summary is handed to the GUI and the positions are consumed inside preflight.

---

## 58. `addSample()`

```java
private void addSample(PreflightMismatchSample sample)
```

Appends the sample only while `samples.size() < PREFLIGHT_MISMATCH_SAMPLE_LIMIT`; otherwise the call is silently ignored. The caller has already incremented the corresponding mismatch counter, so the summary remains exact while the log stays bounded.

---

## 59. `addClientSyncPosition()`

```java
private void addClientSyncPosition(BlockPos position)
```

Adds `position.asLong()` to `clientSyncPositions`. The set de-duplicates positions defensively and provides the long-keyed collection that `LvcAuthoritativeClientSyncTask` consumes.

---

## 60. `PreflightMismatchSample` (record)

```java
private record PreflightMismatchSample(String label, String kind, String chunkKey, BlockPos position,
                                       String expected, String actual)
{
```

One retained mismatch. It stores only strings and a position, so it can outlive the chunk it came from and be logged after the whole scan. `kind` is `"block-state"` or `"block-entity"` and is chosen by `compareChunk`; the record's single method, `summary()`, renders the log line.

---

## 61. `summary()`

```java
private String summary()
```

Builds `label + " " + kind + " chunk " + chunkKey + " at " + position.getX() + "," + position.getY() + "," + position.getZ() + ": expected " + expected + ", server " + actual`. The `"server"` wording reflects that `expected` is the stored value and `actual` is read from the live world.

---

## 62. `unionChunkKeys()`

```java
private static List<String> unionChunkKeys(LvcManifest.Site currentSite, LvcManifest.Site targetSite)
```

Inserts both sites' `fullHashes().keySet()` into a `TreeSet` and returns `List.copyOf` of it. The `TreeSet` gives a deterministic, lexicographic string order, which makes preflight logs and failures reproducible; it is not numeric coordinate order. A key present on one side only is still scanned so that added and removed chunks are compared against the world on the side where they exist.

---

## 63. `withChunkContext()`

```java
private static IOException withChunkContext(String action, String chunkKey, String objectId, String commitId,
                                            int index, Exception cause)
```

Builds the message `"LVC checkout failed during <action> chunk <chunkKey> (<index + 1>, object <objectId>, commit <commitId>)"` and appends `": " + cause.getMessage()` when the cause has a non-blank message, then returns `new IOException(message, cause)`. The number in parentheses is the count of chunks already scanned, so it is a position within the scan rather than a fraction of the union. The helper exists so both preflight labels produce identically shaped errors.

---

## 64. `localBranchName()`

```java
@Nullable
private static String localBranchName(@Nullable String fullBranch)
```

Returns `fullBranch.substring(Constants.R_HEADS.length())` when the value is non-null and starts with `refs/heads/`, and `null` otherwise. `Constants.R_HEADS` is `"refs/heads/"`, so `"refs/heads/main"` becomes `"main"`, a tag ref or a detached `HEAD` becomes `null`, and the callers can treat `null` as "not on a local branch". `prepareLatestCommitDelete` turns that `null` into a hard failure; `Preflight` passes it through to the checkout, where it only affects journaling and logs.

---

## 65. `normalizeNullable()`

```java
@Nullable
private static String normalizeNullable(@Nullable String value)
```

Returns `null` for `null` or blank input and `value.trim()` otherwise. It is applied to the two journal overrides so that a GUI passing `""` behaves exactly like passing `null`, which keeps `writeJournalIfNeeded`'s fallback logic to a simple null check.
