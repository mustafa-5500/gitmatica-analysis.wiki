# LvcSemanticRestoreEngine — Software Detailed Design

> **API Documentation:** [LvcSemanticRestoreEngine.md](./LvcSemanticRestoreEngine.md)  
> **Source File:** [LvcSemanticRestoreEngine.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticRestoreEngine.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `processNextStep()`](#6-processnextstep)
- [7. `phaseLabel()`](#7-phaselabel)
- [8. `currentProgress()`](#8-currentprogress)
- [9. `currentTotal()`](#9-currenttotal)
- [10. `restoredBlocks()`](#10-restoredblocks)
- [11. `changedChunks()`](#11-changedchunks)
- [12. `blockEntityRewrites()`](#12-blockentityrewrites)
- [13. `clearedEntities()`](#13-clearedentities)
- [14. `spawnedEntities()`](#14-spawnedentities)
- [15. `changedEntities()`](#15-changedentities)
- [16. `shouldYieldAfterStep()`](#16-shouldyieldafterstep)
- [17. `processInitialScanStep()`](#17-processinitialscanstep)
- [18. `processInitialRewriteStep()`](#18-processinitialrewritestep)
- [19. `processEntityRestoreStep()`](#19-processentityrestorestep)
- [20. `processClientSyncStep()`](#20-processclientsyncstep)
- [21. `scanChunk()`](#21-scanchunk)
- [22. `addPendingRewriteTarget()`](#22-addpendingrewritetarget)
- [23. `rewriteTargets()`](#23-rewritetargets)
- [24. `rewriteTargetWithoutSuppression()`](#24-rewritetargetwithoutsuppression)
- [25. `markRewrittenTarget()`](#25-markrewrittentarget)
- [26. `targetFor()`](#26-targetfor)
- [27. `clearLiveEntities()`](#27-clearliveentities)
- [28. `notifyWorldMutation()`](#28-notifyworldmutation)
- [29. `restoreStoredEntities()`](#29-restorestoredentities)
- [30. `addMismatchSample()`](#30-addmismatchsample)
- [31. `withChunkContext()`](#31-withchunkcontext)
- [32. `withPasteUpdateSuppression()`](#32-withpasteupdatesuppression)
- [33. `realChunkKey()`](#33-realchunkkey)
- [34. `realChunkDescription()`](#34-realchunkdescription)
- [35. `ChunkReader` (interface)](#35-chunkreader-interface)
- [36. `MutationCallback` (interface)](#36-mutationcallback-interface)
- [37. `PositionCallback` (interface)](#37-positioncallback-interface)
- [38. `WorldMutation` (interface)](#38-worldmutation-interface)
- [39. `TargetMode` (enum)](#39-targetmode-enum)
- [40. `Options` (record)](#40-options-record)
- [41. `checkout()`](#41-checkout)
- [42. `discard()`](#42-discard)
- [43. `clear()`](#43-clear)
- [44. `Phase` (enum)](#44-phase-enum)
- [45. `RewriteTarget` (record)](#45-rewritetarget-record)


## Usage

The engine sits between a prepared commit and the live server world. `LvcSemanticCheckoutTask.Apply.init()` builds it from a `PreparedCheckout` (world, target site, origin, `targetSite.fullHashes().entrySet()`, a reader over `checkout.readChunk(...)`, its journal writer, and `Options.checkout(...)`), then `step()` calls `processNextStep()` until the engine reports completion; `LvcSemanticDiscardTask` and `LvcSemanticClearTask` do the same with their own readers and options. `LvcSemanticProjectOperations` drives an engine in a `while (!engine.processNextStep())` loop for its synchronous clear path, so the engine itself has no scheduler, tick hook, or thread: each step runs on whichever thread the caller uses, which is the server thread inside these tasks.

The lifecycle is one forward pass per instance. Construction freezes the chunk-reference list and options, the scan decides what differs, the rewrite applies it, the entity phase removes and optionally respawns entities, and the sync phase hands a packed position set to `LvcAuthoritativeClientSyncTask`. After that the instance is only useful for its counters and labels; there is no reset, no cancellation hook, and no further world access. All callbacks (chunk reader, mutation callback, position callback) are invoked on the stepping thread, so implementations must not block on the client thread or hand work to another thread.

---

## 1. Overview

`LvcSemanticRestoreEngine` performs the world-facing half of Git-backed version control: it turns a commit's stored chunk objects into an in-place edit of a `ServerLevel`. It exists because a semantic restore cannot simply paste every stored block: most positions already match, some LVC chunks share a real server chunk, and block updates must be suppressed while a server chunk is rewritten. The engine therefore splits the work into a read-only scan that compares each stored block against the world and groups mismatches by the actual server chunk (x/z), and a rewrite pass that applies one server-chunk group at a time under Litematica's block-update suppression. A third pass clears live entities and, for a restore, respawns the stored ones; a fourth asks [`LvcAuthoritativeClientSyncTask`](LvcAuthoritativeClientSyncTask.md) to re-send the touched positions to clients.

Its collaborators are all either callbacks or stateless helpers. [`LvcTrackedBlockCursor`](../semantic/LvcTrackedBlockCursor.md) enumerates the tracked mask in ascending index order and supplies mask index, tracked ordinal, project position, `BlockPos`, state string, and payload bytes. [`LvcSemanticWorldApplier`](../semantic/LvcSemanticWorldApplier.md) owns validation (`validateRestoreTarget`), state comparison (`isRestoredStateAcceptable`), parsing (`parseRestoreBlockState`), block writes (`restoreBlock`, `clearBlock`), and entity work (`clearLiveEntitiesInTrackedArea`, `spawnStoredEntitiesForChunk`). [`LvcTrackedBlockEntityPayload`](../semantic/LvcTrackedBlockEntityPayload.md) compares and describes block-entity payloads for the "inventory changed but block did not" case. `LvcAuthoritativeClientSyncTask` receives the accumulated positions. `ChunkReader`, `MutationCallback`, and `PositionCallback` decouple the engine from the repository, the operation journal, and the GUI.

The invariants the class protects:

- **Monotonic phase**  -  `phase` starts at `INITIAL_SCAN` and only advances; `COMPLETE` is terminal, and calling `processNextStep()` again simply returns `true`.
- **Bounded steps**  -  a scan step consumes exactly one LVC chunk reference and a rewrite step exactly one real server chunk, so a task can spread a large restore across ticks.
- **Server-chunk write grouping**  -  pending targets are keyed by the packed server chunk because block-update suppression is applied once per server chunk; the order of groups is first-mismatch order, not coordinate order.
- **Every valid target is resynced**  -  `authoritativeClientSyncPositions` receives a position during the scan even when the block already matches, so the final sync also covers positions that were validated but never rewritten.
- **Entities are cleared before they are respawned**  -  the rewrite phase and the entity phase each discard live entities in the tracked regions, and the second clear runs before any stored entity is spawned.
- **One-shot entity restore**  -  `storedEntitiesRestored` and `clientSyncScheduled` make their passes idempotent, independent of the phase cursor.
- **Snapshot inputs**  -  `chunkRefs` is a `List.copyOf` copy; neither the caller's list nor its entries can change what the engine scans.

Nested types:

- `ChunkReader`  -  `@FunctionalInterface` `LvcChunk read(String objectId) throws IOException`; loads a chunk object from wherever the caller prepared the commit.
- `MutationCallback`  -  `@FunctionalInterface` `void onWorldMutation() throws Exception`; pre-mutation journal hook.
- `PositionCallback`  -  `@FunctionalInterface` `void onRestoredPosition(LvcIntPosition projectPos)`; per-block restore notification.
- `WorldMutation`  -  private `@FunctionalInterface` `void run() throws IOException`; the unit of work wrapped by `withPasteUpdateSuppression`.
- `TargetMode`  -  public enum `RESTORE`, `CLEAR`; selects stored-state application versus air replacement.
- `Options`  -  public record `(operationName, commitId, targetMode, restoreBlockEntityOnlyChanges, restoreStoredEntities)` with factories `checkout`, `discard`, and `clear`.
- `Phase`  -  private enum `INITIAL_SCAN`, `INITIAL_REWRITE`, `RESTORE_ENTITIES`, `CLIENT_SYNC`, `COMPLETE`, each carrying a HUD label.
- `RewriteTarget`  -  private record describing one block to compare or write, including its pre-parsed `BlockState` and optional payload.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticRestoreEngine.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.io.IOException;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.UUID;
import javax.annotation.Nullable;
import it.unimi.dsi.fastutil.longs.LongOpenHashSet;
import net.minecraft.core.BlockPos;
import net.minecraft.core.SectionPos;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.level.ChunkPos;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.entity.BlockEntity;
import net.minecraft.world.level.block.state.BlockState;
import fi.dy.masa.litematica.util.WorldUtils;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.semantic.LvcSemanticWorldApplier;
import me.arnavpmr.lvc.semantic.LvcTrackedBlockEntityPayload;
import me.arnavpmr.lvc.semantic.LvcTrackedBlockCursor;
import me.arnavpmr.lvc.storage.LvcCanonicalNbt;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
```

- `java.io.IOException`  -  the checked failure surface of every phase and of the functional interfaces that can fail.
- `java.util.ArrayList`, `LinkedHashMap`, `List`, `Map`  -  the pending-rewrite groups and their insertion-ordered key list.
- `java.util.HashSet`, `Set`, `UUID`  -  the already-spawned entity UUID set and the set of changed LVC chunk keys.
- `java.util.Objects`  -  `requireNonNull` guards in the constructor.
- `javax.annotation.Nullable`  -  marks `RewriteTarget.blockEntityBytes` as nullable in the record header.
- `java.util.Arrays`  -  imported but not referenced by the current body.
- `it.unimi.dsi.fastutil.longs.LongOpenHashSet`  -  compact primitive set of packed `BlockPos.asLong()` values for the client sync.
- `net.minecraft.core.BlockPos`, `net.minecraft.core.SectionPos`, `net.minecraft.world.level.ChunkPos`  -  block positions and packing of a position's server chunk coordinates.
- `net.minecraft.nbt.CompoundTag`, `net.minecraft.world.level.block.Blocks`, `net.minecraft.world.level.block.state.BlockState`  -  decoded block-entity tag, the air state used by clear mode, and state comparison.
- `net.minecraft.server.level.ServerLevel`  -  the authoritative world type the engine mutates.
- `fi.dy.masa.litematica.util.WorldUtils`  -  reads and restores Litematica's block-update suppression flag.
- `me.arnavpmr.lvc.LvcDiagnostics`  -  `debug`/`info` progress and mismatch logging.
- `me.arnavpmr.lvc.model.LvcChunk`, `LvcChunkCoordinate`, `LvcIntPosition`, `LvcManifest`  -  chunk object, chunk key, origin, and site types.
- `me.arnavpmr.lvc.semantic.LvcSemanticWorldApplier`  -  validation, parsing, block writes, entity clearing/spawning, and position-context error wrapping.
- `me.arnavpmr.lvc.semantic.LvcTrackedBlockCursor`  -  enumeration of stored tracked blocks.
- `me.arnavpmr.lvc.semantic.LvcTrackedBlockEntityPayload`  -  payload comparison and mismatch description.
- `net.minecraft.world.level.Level`, `net.minecraft.world.level.block.entity.BlockEntity`, `me.arnavpmr.lvc.storage.LvcCanonicalNbt`, `LvcChunkCodec`, `LvcChunkStore`  -  declared but not referenced by the current body; the engine reaches object decoding and storage through its callbacks instead.

---

## 3. Class Declaration

```java
public final class LvcSemanticRestoreEngine
{
```

A `final`, stateful class with no superclass and no interfaces. It is not a `TaskBase`: the Litematica task owns scheduling, HUD, and failure reporting, while the engine owns only the phase cursor and counters, which makes the same logic usable from both a chunked task and `LvcSemanticProjectOperations`' synchronous loop.

---

## 4. Instance Fields

```java
private static final int MISMATCH_SAMPLE_LIMIT;
private final ServerLevel world;
private final LvcManifest.Site targetSite;
private final LvcIntPosition origin;
private final List<Map.Entry<String, String>> chunkRefs;
private final ChunkReader chunkReader;
private final MutationCallback mutationCallback;
private final PositionCallback restoredPositionCallback;
private final String operationName;
private final String commitId;
private final TargetMode targetMode;
private final boolean restoreBlockEntityOnlyChanges;
private final boolean restoreStoredEntities;
private final LongOpenHashSet authoritativeClientSyncPositions;
private final Set<UUID> restoredEntityUuids;
private final Set<String> rewrittenChunkKeys;
private final Map<Long, List<RewriteTarget>> pendingRewritesByRealChunk;
private final List<Long> pendingRewriteRealChunkKeys;
private final List<String> mismatchSamples;
private Phase phase;
private int scanChunkIndex;
private int rewriteIndex;
private int pendingRewriteCount;
private int restoredBlocks;
private int changedChunks;
private int blockEntityRewrites;
private int clearedEntities;
private int spawnedEntities;
private int latestScanOmittedSamples;
private boolean storedEntitiesRestored;
private boolean clientSyncScheduled;
private boolean yieldAfterStep;
```

| Field | Type | Description |
|-------|------|-------------|
| `MISMATCH_SAMPLE_LIMIT` | `int` | Constant `8`; maximum number of mismatch summaries kept for reporting. |
| `world` | `ServerLevel` | Authoritative level; the target of every read and write. |
| `targetSite` | `LvcManifest.Site` | Site whose regions bound the entity sweep; used only by `clearLiveEntities`. |
| `origin` | `LvcIntPosition` | Project origin added to project positions to form world positions. |
| `chunkRefs` | `List<Map.Entry<String, String>>` | Immutable chunk key to object id snapshot in scan order. |
| `chunkReader` | `ChunkReader` | Object loader invoked once per scan chunk and again for chunks with entities. |
| `mutationCallback` | `MutationCallback` | Journal/pre-mutation hook; invoked before each rewrite group, before spawning while nothing has spawned yet, and just before the first entity is discarded. |
| `restoredPositionCallback` | `PositionCallback` | Called with each rewritten target's project position; no-op in production. |
| `operationName` | `String` | Diagnostic prefix from `Options`. |
| `commitId` | `String` | Commit name from `Options`, used only in messages. |
| `targetMode` | `TargetMode` | Restore-versus-clear policy. |
| `restoreBlockEntityOnlyChanges` | `boolean` | Enables payload comparison for state-matching targets in restore mode. |
| `restoreStoredEntities` | `boolean` | Enables the spawn half of the entity phase. |
| `authoritativeClientSyncPositions` | `LongOpenHashSet` | Packed block positions to resync; appended during the scan and by `markRewrittenTarget`. |
| `restoredEntityUuids` | `Set<UUID>` | UUIDs already restored; mutated by the applier, not by this class. |
| `rewrittenChunkKeys` | `Set<String>` | LVC chunk keys with at least one applied write; drives `changedChunks`. |
| `pendingRewritesByRealChunk` | `Map<Long, List<RewriteTarget>>` | Server chunk key to ordered mismatch list. |
| `pendingRewriteRealChunkKeys` | `List<Long>` | First-mismatch order of the groups being rewritten. |
| `mismatchSamples` | `List<String>` | Retained summaries, capped at `MISMATCH_SAMPLE_LIMIT`; never printed in full. |
| `phase` | `Phase` | State-machine cursor, initialized to `INITIAL_SCAN`. |
| `scanChunkIndex` | `int` | Next chunk reference to scan. |
| `rewriteIndex` | `int` | Next group to rewrite; reset when entering `INITIAL_REWRITE`. |
| `pendingRewriteCount` | `int` | Total queued target count for the scan-completion log. |
| `restoredBlocks` | `int` | Applied block writes. |
| `changedChunks` | `int` | Cached size of `rewrittenChunkKeys`. |
| `blockEntityRewrites` | `int` | Restores that carried payload bytes. |
| `clearedEntities` | `int` | Entities discarded by both clear passes. |
| `spawnedEntities` | `int` | Stored entity roots spawned. |
| `latestScanOmittedSamples` | `int` | Mismatches seen after the sample cap was reached. |
| `storedEntitiesRestored` | `boolean` | Guard that makes the entity restore pass one-shot. |
| `clientSyncScheduled` | `boolean` | Guard that makes the sync scheduling one-shot. |
| `yieldAfterStep` | `boolean` | Per-step yield request; cleared every step and never set to `true`. |

---

## 5. Constructor

```java
public LvcSemanticRestoreEngine(ServerLevel world, LvcManifest.Site targetSite, LvcIntPosition origin,
                                List<Map.Entry<String, String>> chunkRefs, ChunkReader chunkReader,
                                MutationCallback mutationCallback, PositionCallback restoredPositionCallback,
                                Options options)
```

Assigns each collaborator after an `Objects.requireNonNull` check whose message is the parameter name, so a null `chunkReader` fails with `NullPointerException("chunkReader")`. `chunkRefs` goes through `List.copyOf(Objects.requireNonNull(chunkRefs, "chunkRefs"))`, which also rejects null entries; the copy fixes scan order and count for the whole run. `options` is null-checked once and then unpacked into `operationName`, `commitId`, `targetMode`, `restoreBlockEntityOnlyChanges`, and `restoreStoredEntities`; because `Options` has no validating constructor, those values are accepted verbatim and only the factory-created instances used in production are known-good. The collections start empty from their field initializers, `phase` starts at `INITIAL_SCAN`, and the constructor performs no I/O and no world access, so chunk keys and object ids are validated lazily by the first scan step.

---

## 6. `processNextStep()`

```java
public boolean processNextStep() throws IOException
```

The single public driving method. It first resets `yieldAfterStep` to `false`, then switches on `phase` and returns the handler's boolean: `processInitialScanStep`, `processInitialRewriteStep`, `processEntityRestoreStep`, or `processClientSyncStep`, with `COMPLETE` short-circuited to `true`. Each handler advances the phase before reporting completion, so a `true` return always means no further world work remains. `IOException` is not caught: it escapes to the task, which aborts the operation, leaving the engine in its current phase.

---

## 7. `phaseLabel()`

```java
public String phaseLabel()
```

Returns `phase.label`, the value stored by the enum constructor. The labels (`"scan"`, `"rewrite diffs"`, `"restore entities"`, `"sync client"`, `"complete"`) are UI text, not identifiers; `LvcSemanticCheckoutTask.Apply.updateProgressHud` and `LvcSemanticClearTask.updateProgressHud` pass the value as the `%s` argument of `gitmatica.gui.label.lvc_project.task_phase`.

---

## 8. `currentProgress()`

```java
public int currentProgress()
```

Switches on the phase: `scanChunkIndex` during `INITIAL_SCAN`, `rewriteIndex` during `INITIAL_REWRITE`, and `currentTotal()` during the entity, sync, and complete phases. In those last phases progress equals total, so the HUD's chunk counter reads "n of n" while entity restoration is still in progress.

---

## 9. `currentTotal()`

```java
public int currentTotal()
```

Returns the length of the phase's work list: `Math.max(pendingRewriteRealChunkKeys.size(), 1)` during `INITIAL_REWRITE`, and `chunkRefs.size()` for every other phase. The `Math.max(..., 1)` keeps the denominator non-zero even for an empty list; the entity and sync phases report chunk references rather than entity counts because they have no per-item progress.

---

## 10. `restoredBlocks()`

```java
public int restoredBlocks()
```

Returns `restoredBlocks`, incremented once per applied restore target and once per clear that found a non-air block. A clear target on air is a no-op and does not increment, so in `CLEAR` mode the value is the number of blocks actually removed; in `RESTORE` mode it is the number of `restoreBlock` calls, all of which came from the mismatch list.

---

## 11. `changedChunks()`

```java
public int changedChunks()
```

Returns the cached `changedChunks`, refreshed in `markRewrittenTarget` whenever a new LVC chunk key enters `rewrittenChunkKeys`. It counts LVC chunks (the 16x16x16 coordinates of the manifest), not real server chunks, and a chunk with several changed blocks contributes once.

---

## 12. `blockEntityRewrites()`

```java
public int blockEntityRewrites()
```

Returns `blockEntityRewrites`, incremented in restore mode only when a target carries stored payload bytes. A target whose block has no block entity still counts toward `restoredBlocks`; a target whose payload exists increments both counters.

---

## 13. `clearedEntities()`

```java
public int clearedEntities()
```

Returns the running total of entities discarded by `clearLiveEntities`. The applier de-duplicates UUIDs per call and skips players, removed entities, and entities outside the region bounds, so the number is the count of distinct non-player entities that were actually discarded, summed over the two passes.

---

## 14. `spawnedEntities()`

```java
public int spawnedEntities()
```

Returns the sum of the applier's per-chunk return values. `spawnStoredEntitiesForChunk` increments once per successfully spawned root entity (its passengers are spawned with it), and skips entities that fail to materialize, duplicate UUIDs already in `restoredEntityUuids`, stored players, and spawns that throw `IllegalStateException`, so the value can be lower than the number of stored entity records.

---

## 15. `changedEntities()`

```java
public int changedEntities()
```

Returns `clearedEntities + spawnedEntities`. It is a derived accessor with no field of its own and no reset; `LvcSemanticDiscardTask` reads it for its "Refreshed entities" HUD line and to infer that every region was touched when no position callback marked one.

---

## 16. `shouldYieldAfterStep()`

```java
public boolean shouldYieldAfterStep()
```

Returns `yieldAfterStep`, the flag tasks poll in `shouldContinueWithinTick()` to decide whether to keep stepping inside the same tick. The field is reset at the start of every `processNextStep()` and no assignment of `true` exists anywhere in the class, so the method always returns `false`; the yield mechanism is present but unused, and tasks rely on their own `executionDeadlineNanos` budgets.

---

## 17. `processInitialScanStep()`

```java
private boolean processInitialScanStep() throws IOException
```

If `scanChunkIndex` is below `chunkRefs.size()`, scans that one entry via `scanChunk(entry, scanChunkIndex)`, increments the index, and returns `false`, so a large site is compared one LVC chunk per call. When the index reaches the end, it logs one `LvcDiagnostics.debug` line with the operation, commit, chunk count, real-chunk count, pending target count, retained sample count, and omitted-sample count. It then leaves the phase: `COMPLETE` with a `true` return when `pendingRewriteRealChunkKeys` is empty, otherwise `INITIAL_REWRITE` with `rewriteIndex = 0` and a `false` return.

---

## 18. `processInitialRewriteStep()`

```java
private boolean processInitialRewriteStep() throws IOException
```

The first call is detected by `rewriteIndex == 0` and clears live entities with reason `"initial rewrite"` before any block write, so the rewrite starts from an area without live entities. If the index is still below `pendingRewriteRealChunkKeys.size()`, it fetches that key's targets with `getOrDefault(..., List.of())`, calls `rewriteTargets("diff", key, targets)`, increments the index, and returns `false`. Once all groups are rewritten it clears `pendingRewritesByRealChunk`, `pendingRewriteRealChunkKeys`, and `pendingRewriteCount`, moves to `RESTORE_ENTITIES`, and returns `false`. The clear guard is the index rather than a boolean, so a re-entry at index `0` would clear again; in practice an exception aborts the operation instead of retrying.

---

## 19. `processEntityRestoreStep()`

```java
private boolean processEntityRestoreStep() throws IOException
```

Clears live entities again with reason `"stored entity restore"`, then, only when `restoreStoredEntities` is set, calls `restoreStoredEntities()` to respawn the commit's entities. The phase becomes `CLIENT_SYNC` and the method returns `false`, so the entity pass occupies exactly one step regardless of how many chunks or entities it touches. In `CLEAR` mode the spawn is skipped but the second clear still runs, so the cleared area ends with no live entities in the tracked regions.

---

## 20. `processClientSyncStep()`

```java
private boolean processClientSyncStep()
```

If `clientSyncScheduled` is still false, sets it and calls `LvcAuthoritativeClientSyncTask.schedule(world, authoritativeClientSyncPositions)`; the task copies the set into a `long[]`, so later engine mutation cannot affect it. The method then sets the phase to `COMPLETE` and returns `true`. `schedule` returns `false` and registers nothing when the position set is empty (an empty site, or a scan that validated no targets), and that return value is intentionally ignored. The `clientSyncScheduled` guard is effectively redundant because the phase leaves `CLIENT_SYNC` in the same call.

---

## 21. `scanChunk()`

```java
private void scanChunk(Map.Entry<String, String> entry, int index) throws IOException
```

The comparison step for one LVC chunk object:

1. `chunkReader.read(entry.getValue())` loads the chunk and `LvcChunkCoordinate.parse(entry.getKey())` builds its coordinate; both run before the per-block loop.
2. `LvcTrackedBlockCursor.storedBlocks(coordinate, origin, chunk)` yields one `StoredBlock` per tracked position in ascending mask-index order.
3. `targetFor(block)` builds the expected target; in restore mode this parses the stored state string and can throw `IOException` for an unparseable state. That call sits outside the per-block `try`, so a parse failure reaches the outer handler and is wrapped only with chunk context.
4. Inside the per-block `try`, `LvcSemanticWorldApplier.validateRestoreTarget` rejects out-of-bounds positions (`OUT_OF_WORLD_BOUNDS`) and unloaded chunks (`TRACKED_CHUNK_UNLOADED`), then the current state is read and compared with `isRestoredStateAcceptable`.
5. When the state matches, the mode is `RESTORE`, and `restoreBlockEntityOnlyChanges` is set, `LvcTrackedBlockEntityPayload.matches` decides whether the stored payload still matches; a payload-only difference therefore counts as a mismatch.
6. The target's `blockPos().asLong()` is added to `authoritativeClientSyncPositions` before the mismatch decision, so every validated position is resynced, including ones that already match.
7. A mismatch records a sample via `addMismatchSample` and appends the target to the pending map; a match simply advances.
8. Any exception inside the per-block `try` is rethrown by `LvcSemanticWorldApplier.withPositionContext(operationName + " scan", ...)` with chunk coordinate, mask index, tracked ordinal, project/world position, state string, and payload presence. Because that throw happens inside the outer `try`, the outer catch wraps it once more with `withChunkContext("scan", entry, index, e)`, so the caller sees the chunk-level message with the per-position message as its cause. Failures from `targetFor`, which runs before the inner `try`, get only the chunk-level wrap.

---

## 22. `addPendingRewriteTarget()`

```java
private void addPendingRewriteTarget(RewriteTarget target)
```

Computes `realChunkKey(target.blockPos())` and looks the group up in `pendingRewritesByRealChunk`. On a miss it creates a new `ArrayList`, stores it, and appends the key to `pendingRewriteRealChunkKeys`, which is what fixes the rewrite order to first-mismatch order rather than chunk-coordinate order. It then appends the target and increments `pendingRewriteCount`. No world access and no I/O happen here.

---

## 23. `rewriteTargets()`

```java
private void rewriteTargets(String kind, long realChunkKey, List<RewriteTarget> targets) throws IOException
```

Wraps the application of one server-chunk group. It calls `notifyWorldMutation("rewrite " + kind + " real chunk")` first, so the journal is written before the first block changes, snapshots `restoredBlocks`, and runs all target writes inside `withPasteUpdateSuppression`. Afterwards it logs a debug line with the operation, `kind`, commit, `realChunkDescription(realChunkKey)`, target count, and the number of blocks written in this group. Every exception, including a failure from `notifyWorldMutation`, is caught and rethrown as `IOException("LVC <operation> failed during <kind> real chunk rewrite <x,z> (commit <id>): <message>")` with the original as cause.

---

## 24. `rewriteTargetWithoutSuppression()`

```java
private void rewriteTargetWithoutSuppression(RewriteTarget target) throws IOException
```

Performs the actual write for one target while suppression is already active. In `CLEAR` mode it calls `LvcSemanticWorldApplier.clearBlock`; only a `true` return increments `restoredBlocks` and calls `markRewrittenTarget`, so air positions are neither counted nor reported. In `RESTORE` mode it decodes the optional payload with `LvcSemanticWorldApplier.decodeBlockEntity` (which injects the target's `x`/`y`/`z`), calls `restoreBlock(world, pos, state, nbt, forceBlockEntityRefresh = bytes != null, forceClientSync = true)`, then unconditionally increments `restoredBlocks`, increments `blockEntityRewrites` when bytes were present, and calls `markRewrittenTarget`. The applier throws if the placed state is not acceptable, and that `IOException` propagates without being converted here.

---

## 25. `markRewrittenTarget()`

```java
private void markRewrittenTarget(RewriteTarget target)
```

Called exactly once for every applied write. It re-adds the packed world position to `authoritativeClientSyncPositions` (already present from the scan, and the set ignores duplicates), invokes `restoredPositionCallback.onRestoredPosition(target.projectPos())`, and adds `target.coordinate().key()` to `rewrittenChunkKeys`. When the key is new, it copies the set size into `changedChunks`; when the LVC chunk was already counted, the value is left untouched.

---

## 26. `targetFor()`

```java
private RewriteTarget targetFor(LvcTrackedBlockCursor.StoredBlock block) throws IOException
```

Builds the target for a cursor entry. In `CLEAR` mode it returns the entry's coordinate, mask index, tracked ordinal, project position, and world position but substitutes `"minecraft:air"`, a null payload, and `Blocks.AIR.defaultBlockState()`, so a clear never parses or applies the stored state. In `RESTORE` mode it keeps the stored state string and payload bytes and parses the state with `LvcSemanticWorldApplier.parseRestoreBlockState`, which maps an air-parsing state to `Blocks.AIR.defaultBlockState()` and throws `IOException` for any unparseable string. The parsed `BlockState` is cached in the target so the rewrite does not parse it twice.

---

## 27. `clearLiveEntities()`

```java
private int clearLiveEntities(String reason) throws IOException
```

Delegates to `LvcSemanticWorldApplier.clearLiveEntitiesInTrackedArea(targetSite, origin, world, callback)`, which walks the site regions, collects non-player entities with `EntityUtils.NOT_PLAYER`, skips removed entities and entities outside a region, and discards each distinct UUID once; the callback passed here is `() -> notifyWorldMutation("clear live entities")` and the applier fires it just before the first entity of the sweep is discarded, never when the sweep removes nothing. A non-zero result is added to `clearedEntities` and logged at info level; a zero result logs at debug level. Both lines include the method's `reason`, the removed count, and the running total, which is how the two clear passes are distinguished in a log.

---

## 28. `notifyWorldMutation()`

```java
private void notifyWorldMutation(String action) throws IOException
```

Calls `mutationCallback.onWorldMutation()`, converting any `Exception` into `IOException("LVC <operationName> failed before <action>")` with the original as cause. The indirection exists so the engine can fail before the world is half-edited: the checkout and clear tasks write the recovery journal from this callback, and the rewrite, clear-entity, and spawn paths all call it before their first mutation.

---

## 29. `restoreStoredEntities()`

```java
private void restoreStoredEntities() throws IOException
```

Guarded by `storedEntitiesRestored`, which is set before any work, so a second call returns immediately. It iterates `chunkRefs` in order and re-reads every referenced object through `chunkReader`; chunks whose `entities()` list is empty are skipped without notifying. Before the first chunk that needs spawning it calls `notifyWorldMutation("spawn stored entities")` when `spawnedEntities == 0`, then adds the applier's return value to `spawnedEntities` and counts the chunk. Because the notification condition tests the running counter rather than a boolean, it can fire again for a later chunk while nothing has spawned yet. A reader failure here propagates as the reader's own `IOException`, without the chunk-context wrapper the scan uses, and a closing debug line reports chunks with entities, the cleared total, and the spawned total.

---

## 30. `addMismatchSample()`

```java
private void addMismatchSample(String chunkKey, RewriteTarget target, BlockState currentState,
                               boolean stateMatches, boolean blockEntityMatches) throws IOException
```

First enforces the cap: once `mismatchSamples.size()` reaches `MISMATCH_SAMPLE_LIMIT`, it increments `latestScanOmittedSamples` and returns, which keeps the per-scan memory bounded on a heavily drifted world. Otherwise it classifies the mismatch as `"block-entity"` only when the state matched and the payload did not, and as `"block-state"` otherwise, then builds the summary `"<kind> chunk <chunkKey> at <x>,<y>,<z>: expected <expected>, server <actual>"`. For payload mismatches the two descriptions come from `LvcTrackedBlockEntityPayload.describeWorld`/`describeStored` (object ids or `<missing block entity>`/`<no tracked inventory>`); for state mismatches they are `currentState.toString()` and `target.blockState()`. The declared `IOException` comes from those description helpers. The retained strings are never logged: only their count appears in the scan-completion debug line.

---

## 31. `withChunkContext()`

```java
private IOException withChunkContext(String action, Map.Entry<String, String> entry, int index, Exception cause)
```

Builds the message `LVC <operationName> failed during <action> chunk <key> (<index+1>/<total>, object <objectId>, commit <commitId>)`, appending `": " + cause.getMessage()` when the cause has a non-blank message. It returns a new `IOException` carrying the original cause, so the outer task sees one failure per chunk with enough context to identify both the manifest key and the content-addressed object. It does not log; the task's error handling reports the exception.

---

## 32. `withPasteUpdateSuppression()`

```java
private void withPasteUpdateSuppression(WorldMutation mutation) throws IOException
```

Saves `WorldUtils.shouldPreventBlockUpdates(world)`, forces the flag to `true`, runs `mutation.run()`, and restores the saved value in a `finally` block so a failing block does not leave the world in permanent suppression. It reproduces the bracket that `LvcSemanticWorldApplier` uses internally, but at server-chunk granularity: one flag toggle covers every target in the group, and the nested `restoreBlock`/`clearBlock` calls do their own per-block work inside it. The `WorldMutation` functional interface exists solely to let this method accept a throwing lambda.

---

## 33. `realChunkKey()`

```java
private static long realChunkKey(BlockPos pos)
```

Packs the server chunk containing `pos` into a `long` with `ChunkPos.pack(SectionPos.blockToSectionCoord(pos.getX()), SectionPos.blockToSectionCoord(pos.getZ()))`. The y coordinate is ignored because the group key only needs the 16x16 column: several LVC (16x16x16) chunks can map to the same server chunk, and the pending map merges them into one rewrite group.

---

## 34. `realChunkDescription()`

```java
private static String realChunkDescription(long key)
```

Renders a packed key as `"<x>,<z>"` by casting the low 32 bits (`x`) and the high 32 bits (`z`) back to `int`. It is used in rewrite debug lines and in the rewrite failure message so a failing group can be located without decoding the packed value by hand.

---

## 35. `ChunkReader` (interface)

```java
@FunctionalInterface
public interface ChunkReader
{
    LvcChunk read(String objectId) throws IOException;
}
```

The engine never touches a repository or a `Path`; it asks this callback for a decoded `LvcChunk` by object id. Production bindings are `LvcSemanticClearTask::readChunk` and `LvcSemanticProjectOperations.readWorkingTreeChunk`, which read `LvcChunkStore.readObject` and decode with `LvcChunkCodec.decode`, and a lambda in `LvcSemanticCheckoutTask.Apply` that reads through `PreparedCheckout.readChunk` for the target commit. The callback runs on the stepping thread and may perform file I/O, which is acceptable because the owning task budgets the step; it is invoked once per reference during the scan and once per entity-bearing reference during the entity pass.

---

## 36. `MutationCallback` (interface)

```java
@FunctionalInterface
public interface MutationCallback
{
    void onWorldMutation() throws Exception;
}
```

A pre-mutation hook that lets the owner persist durable state before the world changes. The task bindings are `LvcSemanticCheckoutTask.Apply::markWorldMutation` (which writes the checkout journal once), `LvcSemanticClearTask::writeJournalIfNeeded`, and `LvcSemanticDiscardTask::prepareWorldMutation` (which writes its journal and clears the tick-freeze scope's scheduled activity); `LvcSemanticProjectOperations` passes a no-op lambda. The interface declares `throws Exception` to accommodate `prepareWorldMutation`, whose signature is broader than `IOException`, and `notifyWorldMutation` normalizes whatever is thrown into an `IOException`.

---

## 37. `PositionCallback` (interface)

```java
@FunctionalInterface
public interface PositionCallback
{
    void onRestoredPosition(LvcIntPosition projectPos);
}
```

Receives the project-space position of every block that was actually written, called from `markRewrittenTarget` after the write succeeded. `LvcSemanticDiscardTask` binds `markAffectedRegions`, which adds the containing region id to `affectedRegionIds`; the checkout, clear, and synchronous clear call sites supply `projectPos -> { }`. The hook keeps per-block region tracking possible without the engine depending on a GUI or manifest region type. It runs on the server thread inside the rewrite step.

---

## 38. `WorldMutation` (interface)

```java
@FunctionalInterface
private interface WorldMutation
{
    void run() throws IOException;
}
```

Private helper type used only as the parameter of `withPasteUpdateSuppression`, so the loop over one group's targets can be passed as a throwing lambda. It returns `void`; any `IOException` escapes the suppression bracket after the Litematica flag has been restored by the `finally` block.

---

## 39. `TargetMode` (enum)

```java
public enum TargetMode
```

Declares the two rewrite strategies and no constructor, fields, or methods. `RESTORE` is used by `Options.checkout` and `Options.discard`; `CLEAR` is used by `Options.clear`. The mode is consulted in `scanChunk` (to skip payload comparison), `targetFor` (to substitute air), and `rewriteTargetWithoutSuppression` (to choose `clearBlock` versus `restoreBlock`), so a new constant would have to be handled at each of those sites.

---

## 40. `Options` (record)

```java
public record Options(String operationName, String commitId, TargetMode targetMode,
                      boolean restoreBlockEntityOnlyChanges,
                      boolean restoreStoredEntities)
```

An immutable bundle for the constructor inputs that are policy rather than collaborators. It has no compact constructor, so it performs no null checks or normalization; every caller constructs it through a factory method, and all three factories supply a non-null `targetMode`. `operationName` and `commitId` flow only into diagnostics and exception messages, while `targetMode`, `restoreBlockEntityOnlyChanges`, and `restoreStoredEntities` are copied into engine fields at construction, so a retained `Options` instance cannot affect the running engine.

| Factory | `operationName` | `commitId` | `targetMode` | `restoreBlockEntityOnlyChanges` | `restoreStoredEntities` |
|---------|-----------------|------------|--------------|---------------------------------|--------------------------|
| `checkout` | `"checkout"` | argument | `RESTORE` | `true` | `true` |
| `discard` | `"discard"` | argument | `RESTORE` | `true` | `true` |
| `clear` | `"clear"` | `"<clear>"` | `CLEAR` | `false` | `false` |

---

## 41. `checkout()`

```java
public static Options checkout(String commitId)
```

Returns `new Options("checkout", commitId, TargetMode.RESTORE, true, true)`. `LvcSemanticCheckoutTask.Apply.init()` passes `checkout.targetCommit.getName()`, so the commit name appears in the engine's debug lines and in any chunk/rewrite failure message. The commit id is never used to load data; the engine's `ChunkReader` is already bound to that commit.

---

## 42. `discard()`

```java
public static Options discard(String commitId)
```

Returns `new Options("discard", commitId, TargetMode.RESTORE, true, true)`, identical to `checkout` except for the operation label. `LvcSemanticDiscardTask` uses it to restore the working area back to a commit while keeping the same payload comparison and entity respawn behavior as a checkout.

---

## 43. `clear()`

```java
public static Options clear()
```

Returns `new Options("clear", "<clear>", TargetMode.CLEAR, false, false)`. A clear has no target commit, so the literal `"<clear>"` stands in and makes clear runs obvious in logs. Both boolean flags are off, which is consistent with clear mode ignoring payloads and never spawning entities; `restoreBlockEntityOnlyChanges` would be unreachable anyway because `scanChunk` gates the payload comparison on `TargetMode.RESTORE`.

---

## 44. `Phase` (enum)

```java
private enum Phase
```

The state cursor. Each constant carries the label returned by `phaseLabel()`, assigned by the enum's private `Phase(String label)` constructor:

| Constant | Label | Meaning |
|----------|-------|---------|
| `INITIAL_SCAN` | `"scan"` | Comparing stored blocks with the world, one LVC chunk per step. |
| `INITIAL_REWRITE` | `"rewrite diffs"` | Applying mismatches, one real server chunk per step. |
| `RESTORE_ENTITIES` | `"restore entities"` | Second entity clear and optional stored-entity respawn. |
| `CLIENT_SYNC` | `"sync client"` | Scheduling `LvcAuthoritativeClientSyncTask`. |
| `COMPLETE` | `"complete"` | Terminal state; every later `processNextStep()` returns `true`. |

The enum has no methods; `processNextStep` and `currentProgress` switch over the constants exhaustively, so adding a phase breaks compilation there until it is handled. The declaration order documents the runtime order, but no code iterates `values()`.

---

## 45. `RewriteTarget` (record)

```java
private record RewriteTarget(LvcChunkCoordinate coordinate, int maskIndex, int trackedOrdinal,
                             LvcIntPosition projectPos, BlockPos blockPos, String blockState,
                             @Nullable byte[] blockEntityBytes, BlockState state)
```

One queued block comparison or write. `coordinate`, `maskIndex`, and `trackedOrdinal` are retained for error context, and `coordinate` is also what determines the owning LVC chunk for `changedChunks`; `projectPos` is what `PositionCallback` receives; `blockPos` is the actual world position used for reads and writes. `blockEntityBytes` is nullable, and its accessor clones the array on every call, so neither the cursor's payload nor a queued target can be mutated through the record. `state` is always pre-parsed: in restore mode by `parseRestoreBlockState`, in clear mode as `Blocks.AIR.defaultBlockState()`, which is what lets the rewrite path avoid parsing per target.
