# LvcRemoteSparseTargetPlanner — Software Detailed Design

> **API Documentation:** [LvcRemoteSparseTargetPlanner.md](./LvcRemoteSparseTargetPlanner.md)  
> **Source File:** [LvcRemoteSparseTargetPlanner.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcRemoteSparseTargetPlanner.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `include()`](#6-include)
- [7. `blockEntityMatchesTrackedPayload()`](#7-blockentitymatchestrackedpayload)
- [8. `scannedBlocks()`](#8-scannedblocks)
- [9. `stateMismatches()`](#9-statemismatches)
- [10. `blockEntityMismatches()`](#10-blockentitymismatches)
- [11. `ignoredBlockEntityTargets()`](#11-ignoredblockentitytargets)
- [12. `furnaceXpCleanupCandidates()`](#12-furnacexpcleanupcandidates)
- [13. `affectedRegionIds()`](#13-affectedregionids)
- [14. `commandMutations()`](#14-commandmutations)
- [15. `addCommandMutationIfNeeded()`](#15-addcommandmutationifneeded)
- [16. `addFurnaceXpCleanupCandidateIfNeeded()`](#16-addfurnacexpcleanupcandidateifneeded)
- [17. `addAffectedRegions()`](#17-addaffectedregions)
- [18. `isFurnaceLikeBlockState()`](#18-isfurnacelikeblockstate)
- [19. `CommandMutation` (record)](#19-commandmutation-record)
- [20. `CommandMutation()` (constructor)](#20-commandmutation-constructor)


## Usage

`LvcRemoteSparseTargetPlanner` is created inside `LvcRemoteServerApplyTask.init()` for every mode except `CLEAR`, together with the sparse work plan and the backend's live reader, and it dies with that task. Its `include` method is consumed as a `LvcSemanticSchematicBuilder.BlockInclusionPredicate` while the target schematic is built on the Litematica task scheduler, and its accumulated lists are read afterwards when the task prepares command mutations and furnace cleanup. All work happens on the scheduler thread that steps the task, one block at a time, so the class holds no locks and no background state.

---

## 1. Overview

The class exists so that a remote apply does not paste a whole site when only a handful of blocks drifted. It is the diff stage between the commit's schematic (`LvcSemanticSchematicBuilder.TargetBlock`) and the live world (`LvcWorldReader`), and it answers one question per block: does this block differ, either in block state or in the verifier-visible block-entity inventory? Everything else is bookkeeping derived from that answer: the command-backend mutation list, the furnace XP cleanup candidates, the affected region ids and the counters logged by the task.

Its behaviour is deliberately backend-aware. `COMMANDS` can only write block states, so block-entity differences are counted as ignored rather than pasted, and every state difference also produces a `CommandMutation`. `DIRECT` and `SERVUX` can write block entities, so a matching block state falls through to a tracked-inventory comparison built on `LvcChunkCodec.encodeTrackedBlockEntityContent`; because that encoder drops everything outside `Items`/`components`, furnace burn and cook timers and custom names never cause a paste. An unreadable position is a hard failure (`IOException`), never a silent skip, and it fails before any counter is incremented so the counters always reflect comparisons that completed.

Nested types: `CommandMutation` — public record of one exact block write (`pos`, `targetState`) with an immutability-enforcing compact constructor.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRemoteSparseTargetPlanner.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcRemoteSparseTargetPlanner.java
skinparam packageStyle rectangle

rectangle "LvcRemoteSparseTargetPlanner.java" <<FileLevel>> as file_LvcRemoteSparseTargetPlanner {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRemoteSparseTargetPlanner {
    component "LvcRemoteSparseTargetPlanner.java::<b>CommandMutation()</b>" <<FunctionLevel>> as m_1
    component "LvcRemoteSparseTargetPlanner.java::<b>LvcRemoteSparseTargetPlanner()</b>" <<FunctionLevel>> as m_2
    component "LvcRemoteSparseTargetPlanner.java::<b>addAffectedRegions()</b>" <<FunctionLevel>> as m_3
    component "LvcRemoteSparseTargetPlanner.java::<b>addCommandMutationIfNeeded()</b>" <<FunctionLevel>> as m_4
    component "LvcRemoteSparseTargetPlanner.java::<b>addFurnaceXpCleanupCandidateIfNeeded()</b>" <<FunctionLevel>> as m_5
    component "LvcRemoteSparseTargetPlanner.java::<b>affectedRegionIds()</b>" <<FunctionLevel>> as m_6
    component "LvcRemoteSparseTargetPlanner.java::<b>blockEntityMatchesTrackedPayload()</b>" <<FunctionLevel>> as m_7
    component "LvcRemoteSparseTargetPlanner.java::<b>blockEntityMismatches()</b>" <<FunctionLevel>> as m_8
    component "LvcRemoteSparseTargetPlanner.java::<b>commandMutations()</b>" <<FunctionLevel>> as m_9
    component "LvcRemoteSparseTargetPlanner.java::<b>furnaceXpCleanupCandidates()</b>" <<FunctionLevel>> as m_10
    component "LvcRemoteSparseTargetPlanner.java::<b>ignoredBlockEntityTargets()</b>" <<FunctionLevel>> as m_11
    component "LvcRemoteSparseTargetPlanner.java::<b>include()</b>" <<FunctionLevel>> as m_12
    component "LvcRemoteSparseTargetPlanner.java::<b>isFurnaceLikeBlockState()</b>" <<FunctionLevel>> as m_13
    component "LvcRemoteSparseTargetPlanner.java::<b>scannedBlocks()</b>" <<FunctionLevel>> as m_14
    component "LvcRemoteSparseTargetPlanner.java::<b>stateMismatches()</b>" <<FunctionLevel>> as m_15
  }
}

cloud "blockEntityBytes()" as ext_11
cloud "blockEntityNbtAt()" as ext_4
cloud "blockState()" as ext_10
cloud "blockStateAt()" as ext_9
cloud "canReadAt()" as ext_6
cloud "canonicalTrackedBlockState()" as ext_8
cloud "encodeTrackedBlockEntityContent()" as ext_3
cloud "fromList()" as ext_1
cloud "id()" as ext_2
cloud "pos()" as ext_5
cloud "worldPos()" as ext_7

m_3 --> ext_1
m_3 --> ext_2
m_4 --> m_1
m_5 <--> m_13
m_7 --> ext_3
m_7 --> ext_4
m_9 --> ext_5
m_12 --> ext_6
m_12 --> ext_7
m_12 --> ext_8
m_12 --> ext_9
m_12 --> ext_10
m_12 --> m_4
m_12 --> m_5
m_12 --> m_3
m_12 --> ext_11
m_12 <--> m_7
@enduml
```

PlantUML sources: [light theme](LvcRemoteSparseTargetPlanner_decomposition_light.puml) · [dark theme](LvcRemoteSparseTargetPlanner_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.io.IOException;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.Comparator;
import java.util.HashSet;
import java.util.List;
import java.util.Objects;
import java.util.Set;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import net.minecraft.world.level.block.state.BlockState;
import me.arnavpmr.lvc.capture.LvcWorldReader;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.semantic.LvcSemanticSchematicBuilder;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.world.LvcWorldBackend;
```

- `java.io.IOException`  -  the declared failure mode of `include` and `blockEntityMatchesTrackedPayload`.
- `java.util.ArrayList`, `java.util.List`  -  the two result lists and the sorted copy returned by `commandMutations`.
- `java.util.Arrays`  -  `Arrays.equals` on the two encoded tracked-inventory payloads.
- `java.util.Collections`  -  `unmodifiableList`/`unmodifiableSet` wrappers for the live views.
- `java.util.Comparator`  -  the X/Y/Z ordering applied to the `commandMutations` copy.
- `java.util.HashSet`, `java.util.Set`  -  deduplicated affected region ids.
- `java.util.Objects`  -  null guards in the constructor and in `include`.
- `javax.annotation.Nullable`  -  marks the optional target block-entity payload.
- `net.minecraft.core.BlockPos`, `net.minecraft.world.level.block.state.BlockState`  -  positions and parsed target states carried by `CommandMutation`.
- `me.arnavpmr.lvc.world.LvcWorldBackend`  -  the backend switch that decides whether block entities are compared or ignored.
- `me.arnavpmr.lvc.capture.LvcWorldReader`  -  live block-state and block-entity reads.
- `me.arnavpmr.lvc.model.LvcManifest`  -  `LvcManifest.Site` and `LvcManifest.Region` for region attribution.
- `me.arnavpmr.lvc.model.LvcIntPosition`  -  project/world positions and the `fromList` decoding of region bounds.
- `me.arnavpmr.lvc.semantic.LvcSemanticSchematicBuilder`  -  the `TargetBlock` argument type; the method reference matches its `BlockInclusionPredicate` interface.
- `me.arnavpmr.lvc.storage.LvcChunkCodec`  -  `canonicalTrackedBlockState` and `encodeTrackedBlockEntityContent`, which define what "same" means.

No Git or repository type is imported: the planner only sees the manifest site and the live world.

---

## 3. Class Declaration

```java
public final class LvcRemoteSparseTargetPlanner
{
```

`public final` with no superclass and no interface: it is constructed by `LvcRemoteServerApplyTask` in the same package and by integration tests in `me.arnavpmr.lvc`, but its accumulation policy is not meant to be extended. It is used structurally as a `LvcSemanticSchematicBuilder.BlockInclusionPredicate` through the method reference `planner::include`, not by declaring `implements`.

---

## 4. Instance Fields

```java
private final LvcWorldBackend backend;
private final LvcWorldReader reader;
private final LvcManifest.Site site;
private final List<BlockPos> furnaceXpCleanupCandidates;
private final List<CommandMutation> commandMutations;
private final Set<String> affectedRegionIds;
private int scannedBlocks;
private int stateMismatches;
private int blockEntityMismatches;
private int ignoredBlockEntityTargets;
```

| Field | Type | Description |
|-------|------|-------------|
| `backend` | `LvcWorldBackend` | Fixed at construction; the only branch condition in `include` and `addCommandMutationIfNeeded`. |
| `reader` | `LvcWorldReader` | Fixed at construction; every read goes through it, so the reader determines whether fresh Servux data is required. |
| `site` | `LvcManifest.Site` | Fixed at construction; `regions()` is iterated for each differing block. |
| `furnaceXpCleanupCandidates` | `List<BlockPos>` | Append-only during the build; exposed read-only through `furnaceXpCleanupCandidates()`. |
| `commandMutations` | `List<CommandMutation>` | Append-only on the `COMMANDS` backend; exposed as a sorted copy. |
| `affectedRegionIds` | `Set<String>` | Append-only; exposed read-only through `affectedRegionIds()`. |
| `scannedBlocks` | `int` | Incremented once per readable target block. |
| `stateMismatches` | `int` | Incremented on a canonical block-state difference. |
| `blockEntityMismatches` | `int` | Incremented on a tracked-inventory difference (never on `COMMANDS`). |
| `ignoredBlockEntityTargets` | `int` | Incremented on `COMMANDS` when a state-matching block still had block-entity bytes. |

The three counters and three collections are the whole mutable state; nothing is reset, so a planner instance describes exactly one build pass.

---

## 5. Constructor

```java
public LvcRemoteSparseTargetPlanner(LvcWorldBackend backend, LvcWorldReader reader, LvcManifest.Site site)
```

Assigns the three final fields in declaration order, each behind `Objects.requireNonNull` with the field name as message, so a null reader or site fails at construction with a clear message rather than at the first `include`. It allocates the two empty lists and the empty set and leaves all four counters at zero. No world access, no manifest decoding and no I/O occur, which makes it safe to call from `init()` before the task knows whether the build will proceed.

---

## 6. `include()`

```java
public boolean include(LvcSemanticSchematicBuilder.TargetBlock block, BlockState targetState) throws IOException
```

Rejects a null `block` first, then checks `reader.canReadAt(block.worldPos())` and throws `IOException("LVC remote sparse target diff cannot read tracked block at " + block.blockPos())` when the position is unreadable — this happens before `scannedBlocks` is incremented, so the counters stay consistent with completed work. It canonicalises the live state (`reader.blockStateAt`) and the target state (`block.blockState()`) through `LvcChunkCodec.canonicalTrackedBlockState`, which folds `minecraft:cave_air` and `minecraft:void_air` into `minecraft:air`, and compares them with `Objects.equals`. A difference increments `stateMismatches`, calls `addCommandMutationIfNeeded`, calls `addFurnaceXpCleanupCandidateIfNeeded` with the live state string, calls `addAffectedRegions` with `block.projectPos()` and returns `true`. A match on the `COMMANDS` backend increments `ignoredBlockEntityTargets` when `block.blockEntityBytes()` is non-null and returns `false`; on the other backends it returns `true` only if `blockEntityMatchesTrackedPayload` reports a difference, in which case it increments `blockEntityMismatches` and repeats the furnace-candidate and region bookkeeping.

---

## 7. `blockEntityMatchesTrackedPayload()`

```java
private boolean blockEntityMatchesTrackedPayload(LvcIntPosition worldPos, @Nullable byte[] targetBlockEntity) throws IOException
```

Reduces both sides to verifier-visible content and compares byte arrays. The target payload is `null`-checked before encoding, `reader.blockEntityNbtAt(worldPos)` supplies the live payload, and each non-null payload goes through `LvcChunkCodec.encodeTrackedBlockEntityContent`, which decodes the canonical NBT, projects the container inventory into `{slot,id,count}` entries and re-encodes — returning `null` when there are no items. `Arrays.equals` therefore treats "no target items" and "live block entity not visible" as equal, which is exactly the behaviour `LvcRemoteSparsePlannerIntegrationTest` pins: after a reconnect without an authoritative inventory the block is indistinguishable from an empty target and stays out of the paste. `IOException` from either read or from NBT decoding propagates to the caller.

---

## 8. `scannedBlocks()`

```java
public int scannedBlocks()
```

Returns the `scannedBlocks` counter. It is incremented only after a successful readability check, so `LvcRemoteServerApplyTask`'s log line and the integration tests can distinguish "the diff finished and scanned N blocks" from "the diff aborted before touching the world".

---

## 9. `stateMismatches()`

```java
public int stateMismatches()
```

Returns the `stateMismatches` counter. On `COMMANDS` it equals `commandMutations().size()` because every state difference appends exactly one mutation; on the other backends it counts state differences only and is disjoint from `blockEntityMismatches()`.

---

## 10. `blockEntityMismatches()`

```java
public int blockEntityMismatches()
```

Returns the `blockEntityMismatches` counter, which counts blocks whose state matched but whose tracked inventory payload differed. The value is always zero on `COMMANDS`, since that path returns before the comparison; the sparse-paste log and the integration tests rely on that.

---

## 11. `ignoredBlockEntityTargets()`

```java
public int ignoredBlockEntityTargets()
```

Returns the `ignoredBlockEntityTargets` counter: blocks whose state already matched on the `COMMANDS` backend but which carried block-entity bytes the command path cannot reproduce. It is reported as `ignoredBlockEntityTargets` in the task log and exists so a command apply that leaves container contents stale can be recognized from diagnostics instead of being mistaken for a clean run.

---

## 12. `furnaceXpCleanupCandidates()`

```java
public List<BlockPos> furnaceXpCleanupCandidates()
```

Returns `Collections.unmodifiableList(furnaceXpCleanupCandidates)` — a live view, not a copy, so it must be read after the build completes. `LvcRemoteServerApplyTask` uses it as the preflight candidate set for `data remove block ... RecipesUsed`; when the planner is absent the task scans for furnace-like blocks with a work plan instead.

---

## 13. `affectedRegionIds()`

```java
public Set<String> affectedRegionIds()
```

Returns `Collections.unmodifiableSet(affectedRegionIds)`, again a live view. The task reports `size()` when it logs how many regions changed; storing ids in a set is what makes that count meaningful, because any number of changed blocks inside one region collapses to a single id.

---

## 14. `commandMutations()`

```java
public List<CommandMutation> commandMutations()
```

Copies `commandMutations` into a mutable list, sorts it with `Comparator.comparingInt` on X, `thenComparingInt` on Y and then Z, and returns `Collections.unmodifiableList` of that copy. Sorting makes the emitted `/setblock`/WorldEdit sequence independent of the order in which regions and chunks happened to be visited, which keeps command output and tests reproducible. The copy also means a caller that reads the list while the build is still running cannot observe a partially filled list.

---

## 15. `addCommandMutationIfNeeded()`

```java
private void addCommandMutationIfNeeded(BlockPos pos, BlockState targetState)
```

No-op unless `backend == LvcWorldBackend.COMMANDS`. When it does act it stores `new CommandMutation(pos.immutable(), targetState)`. The defensive `immutable()` is cheap — `BlockPos.immutable()` returns `this` when the position is already immutable, which is what the schematic builder produces, and a snapshot when it is mutable — so it removes any chance that a queued mutation follows later reuse of the caller's position.

---

## 16. `addFurnaceXpCleanupCandidateIfNeeded()`

```java
private void addFurnaceXpCleanupCandidateIfNeeded(String currentBlockState, BlockPos pos)
```

Appends `pos` to `furnaceXpCleanupCandidates` when `isFurnaceLikeBlockState(currentBlockState)` is true. Only the two mismatch paths call it, so a furnace whose state and inventory already match the commit is never queued; the string passed is the canonical *live* state, which is the block that may still hold stored experience.

---

## 17. `addAffectedRegions()`

```java
private void addAffectedRegions(LvcIntPosition projectPos)
```

Iterates every `LvcManifest.Region` of the site, decodes `region.min()` and `region.size()` with `LvcIntPosition.fromList`, and adds `region.id()` when the project position lies in the half-open box `[min, min + size)` on all three axes. The loop is linear in the region count and runs per differing block, which is acceptable because sites have few regions; membership is deduplicated by the set.

---

## 18. `isFurnaceLikeBlockState()`

```java
private static boolean isFurnaceLikeBlockState(String blockState)
```

Matches `minecraft:furnace`, `minecraft:blast_furnace` and `minecraft:smoker` either exactly or with a `[` property suffix, so both plain and property-bearing forms are recognised without parsing the state. It is static and depends on nothing else; the same predicate is duplicated in `LvcCaptureSession`, so the two furnace sets must be kept in sync by hand.

---

## 19. `CommandMutation` (record)

```java
public record CommandMutation(BlockPos pos, BlockState targetState)
```

Nested record representing one exact block write for the command backend: the immutable target position and the parsed target state that `LvcRemoteServerApplyTask.enqueueCommandMutation` serialises with `BlockStateParser.serialize` into either a WorldEdit `/set` or a configured setblock command. It is public so code outside `me.arnavpmr.lvc.task` — notably `LvcRemoteSparsePlannerIntegrationTest` — can construct expected mutation lists.

---

## 20. `CommandMutation()` (constructor)

```java
public CommandMutation
```

Compact canonical constructor: `pos = Objects.requireNonNull(pos, "pos").immutable()` normalises any `BlockPos` (including a mutable one) to an immutable value, and `Objects.requireNonNull(targetState, "targetState")` rejects a null state. No further validation is performed — the state is trusted to be the parsed target state, and no deduplication or sorting happens here; `commandMutations()` sorts only the copy it returns.
