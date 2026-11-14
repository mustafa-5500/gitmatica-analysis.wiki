# LvcSemanticScanMismatchSampler — Software Detailed Design

> **API Documentation:** [LvcSemanticScanMismatchSampler.md](./LvcSemanticScanMismatchSampler.md)  
> **Source File:** [LvcSemanticScanMismatchSampler.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticScanMismatchSampler.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `sample()`](#5-sample)
- [6. `mismatchedBlockStatePositions()`](#6-mismatchedblockstatepositions)
- [7. `dirtyKeys()`](#7-dirtykeys)
- [8. `sampleChangedChunk()`](#8-samplechangedchunk)
- [9. `collectChangedChunkPositions()`](#9-collectchangedchunkpositions)


## Usage

The sampler is invoked from three places: `LvcSemanticScanTask` and `LvcSemanticCommitTask` call `sample` with a limit of 8 to report mismatches (the scan task also stores the samples in `LvcSemanticScanResult.samples()`), and the `LvcSemanticProjectOperations` checkout preflight calls `sample` and then `mismatchedBlockStatePositions` to feed a `LvcAuthoritativeClientSyncTask`. Every caller holds a `LvcCaptureEngine.Result` for the site — a `LvcCaptureEngine.scanSite` scan or the task's own capture-session result — together with tracked hashes derived from HEAD objects by `LvcSemanticRepository.computeTrackedHashesFromFullObjects`. The class has no state, no lifecycle, and no thread affinity; it runs wherever the calling task or operation runs, which is normally the server thread during a tick.

---

## 1. Overview

A tracked-hash comparison tells the caller *which* chunks differ, but not *what* differs. `LvcSemanticScanMismatchSampler` bridges that gap without rescanning the world: it reads the chunk object that HEAD's manifest points at, decodes it with `LvcChunkCodec`, and compares the stored tracked block states with the live world states at the same coordinates. The output is human-readable evidence (chunk key, `"x,y,z"` position, expected, actual) for logs and preflight messages, or a packed position set for client re-sync.

The two public methods share the same pipeline: `dirtyKeys` derives the set of chunk keys whose tracked hashes differ, a `LvcSiteWorkPlan` supplies the site-relative chunk coordinates and masks, and per-chunk helpers project tracked indices into world positions using `LvcCapturePlanner.projectPosition` plus `placement.origin`. Block states are compared as strings, with the stored side passed through `LvcChunkCodec.canonicalTrackedBlockState` (which normalises `minecraft:cave_air` and `minecraft:void_air` to `minecraft:air`) and the live side through `LvcMinecraftWorldReader.blockStateString`.

Invariants: the sampler never mutates the world or the repository; it never reports a chunk listed in `scan.unknownChunks()`; `sample` returns at most `limit` entries; and every mismatch that cannot be localised to a block is still represented by a synthetic entry with position `"<chunk>"` instead of being silently dropped. A missing chunk object is reported as `"<missing full object ref>"`, and an object whose tracked content hash no longer matches the manifest is reported with that hash embedded in the expected column.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticScanMismatchSampler.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticScanMismatchSampler.java
skinparam packageStyle rectangle

rectangle "LvcSemanticScanMismatchSampler.java" <<FileLevel>> as file_LvcSemanticScanMismatchSampler {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticScanMismatchSampler {
    component "LvcSemanticScanMismatchSampler.java::<b>LvcSemanticScanMismatchSampler()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticScanMismatchSampler.java::<b>collectChangedChunkPositions()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticScanMismatchSampler.java::<b>dirtyKeys()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticScanMismatchSampler.java::<b>mismatchedBlockStatePositions()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticScanMismatchSampler.java::<b>sample()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticScanMismatchSampler.java::<b>sampleChangedChunk()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "LvcSemanticScanMismatch()" as ext_18
cloud "blockStateAtTrackedOrdinal()" as ext_11
cloud "blockStateString()" as ext_12
cloud "canonicalTrackedBlockState()" as ext_10
cloud "chunks()" as ext_14
cloud "contains()" as ext_15
cloud "create()" as ext_13
cloud "decode()" as ext_2
cloud "encodeTrackedContent()" as ext_20
cloud "key()" as ext_1
cloud "objectId()" as ext_19
cloud "of()" as ext_17
cloud "offset()" as ext_9
cloud "origin()" as ext_16
cloud "projectPosition()" as ext_5
cloud "readObject()" as ext_3
cloud "sizeX()" as ext_6
cloud "sizeY()" as ext_7
cloud "sizeZ()" as ext_8
cloud "trackedMask()" as ext_4

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_2 --> ext_9
m_2 --> ext_10
m_2 --> ext_11
m_2 --> ext_12
m_4 <--> m_3
m_4 --> ext_13
m_4 --> ext_14
m_4 --> ext_1
m_4 --> ext_15
m_4 --> m_2
m_4 --> ext_16
m_5 --> ext_17
m_5 <--> m_3
m_5 --> ext_13
m_5 --> ext_14
m_5 --> ext_1
m_5 --> ext_15
m_5 --> ext_18
m_5 --> m_6
m_5 --> ext_16
m_6 --> ext_1
m_6 --> ext_18
m_6 --> ext_2
m_6 --> ext_3
m_6 --> ext_4
m_6 --> ext_5
m_6 --> ext_6
m_6 --> ext_7
m_6 --> ext_8
m_6 --> ext_9
m_6 --> ext_10
m_6 --> ext_11
m_6 --> ext_12
m_6 --> ext_19
m_6 --> ext_20
@enduml
```

PlantUML sources: [light theme](LvcSemanticScanMismatchSampler_decomposition_light.puml) · [dark theme](LvcSemanticScanMismatchSampler_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import me.arnavpmr.lvc.semantic.LvcSemanticScanMismatch;
import java.io.IOException;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.BitSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.TreeSet;
import it.unimi.dsi.fastutil.longs.LongOpenHashSet;
import net.minecraft.core.BlockPos;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.capture.LvcCaptureEngine;
import me.arnavpmr.lvc.capture.LvcCapturePlanner;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.capture.LvcSiteWorkPlan;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
```

- Output and model types (`LvcSemanticScanMismatch`, `LvcChunk`, `LvcIntPosition`, `LvcManifest`, `LvcSitePlacement`)  -  the sample record and the chunk/site/placement values the comparison needs.
- Capture (`LvcCaptureEngine`, `LvcCapturePlanner`, `LvcMinecraftWorldReader`, `LvcSiteWorkPlan`)  -  the scan result shape, chunk-local index projection, canonical block-state strings, and the chunk/mask work list.
- Storage (`LvcChunkCodec`, `LvcChunkStore`)  -  decoding stored objects and the canonicalisation rule for tracked states.
- Java collections and I/O (`ArrayList`, `BitSet`, `List`, `Map`, `Set`, `TreeSet`, `Objects`, `Path`, `IOException`)  -  sample accumulation, mask traversal, sorted dirty-key discovery, null guards, and repository paths.
- `LongOpenHashSet`  -  deduplicated packed-position output for the client sync path.
- `BlockPos` and `Level`  -  world-coordinate construction and the live state lookup.

---

## 3. Class Declaration

```java
public final class LvcSemanticScanMismatchSampler
{
```

`final` with a private constructor: a pure static utility that owns no state and cannot be extended or instantiated. It has no fields, so there is no instance lifecycle to document; all behaviour is in the two public static entry points and three private static helpers.

---

## 4. Constructor

```java
private LvcSemanticScanMismatchSampler()
```

Empty private constructor that makes the utility class non-instantiable. It performs no work and exists only to suppress the implicit public constructor.

---

## 5. `sample()`

```java
public static List<LvcSemanticScanMismatch> sample(Path repositoryDirectory, LvcManifest.Site site,
                                                   LvcSitePlacement placement, Level world,
                                                   Map<String, String> expectedTrackedHashes,
                                                   LvcCaptureEngine.Result scan, int limit) throws IOException
```

The method starts with `Objects.requireNonNull` checks for the six reference parameters; the primitive `limit` is validated by an early `return List.of()` when it is `<= 0`, so no plan is built and no object is read for a disabled sample budget. It then calls `dirtyKeys(expectedTrackedHashes, scan)` and returns an empty list when no chunk is dirty, which means a clean scan costs only a couple of set operations.

For each `LvcSiteWorkPlan.ChunkWork` in `LvcSiteWorkPlan.create(site, placement).chunks()`, it skips chunks whose key is not dirty and looks up the expected hash from the caller's map and the actual hash from `scan.trackedHashes()`. When either lookup is `null`, it appends a synthetic `LvcSemanticScanMismatch(chunkKey, "<chunk>", ...)` using `"<not tracked in HEAD>"` or the expected hash and `"<not captured>"` or the actual hash, so a chunk that exists on only one side is still described. Otherwise it calls `sampleChangedChunk`, which does the object decode and per-block comparison.

The loop breaks as soon as `samples.size() >= limit`; `sampleChangedChunk` also stops mid-chunk at the limit, so the result never exceeds `limit`. The return value is `List.copyOf(samples)`, i.e. an immutable snapshot in work-plan chunk order. `IOException` from `LvcChunkStore.readObject` or `LvcChunkCodec.decode` propagates to the caller and aborts the whole sampling pass.

---

## 6. `mismatchedBlockStatePositions()`

```java
public static LongOpenHashSet mismatchedBlockStatePositions(Path repositoryDirectory, LvcManifest.Site site,
                                                            LvcSitePlacement placement, Level world,
                                                            Map<String, String> expectedTrackedHashes,
                                                            LvcCaptureEngine.Result scan) throws IOException
```

This is the unlimited, position-only sibling of `sample`. After the same null checks and `dirtyKeys` call, it allocates a `LongOpenHashSet` and returns it immediately when nothing is dirty. For every chunk in the work plan it skips non-dirty keys and, unlike `sample`, also skips chunks whose expected or captured hash is missing — without both hashes there is no block-level comparison to make.

For the remaining chunks it calls `collectChangedChunkPositions`, which appends packed `BlockPos.asLong()` values to the set. There is no limit and no synthetic entry: the returned set is exactly the positions whose live state differs from the stored tracked state, ready to be handed to `LvcAuthoritativeClientSyncTask.schedule`. The set is mutable and owned by the caller. `IOException` propagates as in `sample`.

---

## 7. `dirtyKeys()`

```java
private static Set<String> dirtyKeys(Map<String, String> expectedTrackedHashes, LvcCaptureEngine.Result scan)
```

Builds a `TreeSet` from `expectedTrackedHashes.keySet()` and `scan.trackedHashes().keySet()`, then removes all of `scan.unknownChunks()`. Removing unknown chunks is what keeps a chunk that the scan could not read from being reported as a difference: the hash maps and the unknown set are produced by the same scan, and an unreadable chunk has no meaningful actual hash.

It then walks the remaining sorted keys and adds those where `Objects.equals(expected, actual)` is false. Using a `TreeSet` for both the union and the result makes chunk ordering deterministic, so repeated runs over the same state produce identical sample lists and identical log output.

---

## 8. `sampleChangedChunk()`

```java
private static void sampleChangedChunk(Path repositoryDirectory, LvcManifest.Site site, LvcIntPosition origin,
                                       Level world, LvcSiteWorkPlan.ChunkWork work,
                                       List<LvcSemanticScanMismatch> samples, int limit) throws IOException
```

Resolves the stored object through `site.fullHashes().get(work.coordinate().key())`. A `null` object id means HEAD references the chunk in `trackedHashes` but the manifest has no full object — an inconsistent repository state — so the method appends a `"<missing full object ref>"` sample and returns without reading anything.

Otherwise it decodes the object with `LvcChunkCodec.decode(LvcChunkStore.readObject(repositoryDirectory, fullObjectId))`, takes `chunk.trackedMask()`, and iterates set bits in ascending index order. For each bit it computes the site-relative position with `LvcCapturePlanner.projectPosition(work.coordinate(), index, chunk.sizeX(), chunk.sizeY(), chunk.sizeZ())`, offsets by the placement origin, and compares the canonical stored state (looked up by tracked ordinal, not by mask index) with the live state string. A difference appends a `"x,y,z"` sample and returns early once `limit` is reached; `ordinal` increments once per set bit so stored states stay aligned with the mask.

After the loop, if the chunk produced no sample (`samples.size() == samplesBeforeChunk`) and the budget is not exhausted, the method appends a diagnostic entry whose expected column is `"<tracked hash " + LvcChunkStore.objectId(LvcChunkCodec.encodeTrackedContent(chunk)) + ">"` and whose actual column is `"<captured tracked hash differs but no block-state sample was found>"`. This covers the case where the tracked hash differs for reasons other than a block state (for example block-entity or entity content) and guarantees that the dirty chunk appears in the output at least once.

---

## 9. `collectChangedChunkPositions()`

```java
private static void collectChangedChunkPositions(Path repositoryDirectory, LvcManifest.Site site, LvcIntPosition origin,
                                                 Level world, LvcSiteWorkPlan.ChunkWork work,
                                                 LongOpenHashSet positions) throws IOException
```

The position-collecting twin of `sampleChangedChunk`: it returns silently when `site.fullHashes()` has no object id for the chunk, decodes the object otherwise, and walks the tracked mask exactly as the sampling path does. Instead of building strings it adds `blockPos.asLong()` for every differing block, so duplicates cannot occur even if two regions overlap, because the mask is per chunk and each set bit is visited once.

Because there is no limit, a chunk with many mismatched blocks contributes all of its positions; the caller decides whether the resulting sync is worth scheduling. No synthetic entry is added, so a hash mismatch that cannot be localised to a block produces no positions — that case is only visible through `sample`.

`IOException` from the object read or decode propagates and aborts the collection, leaving the caller's set partially filled; the callers treat the exception as a failed preflight rather than using the partial result.
