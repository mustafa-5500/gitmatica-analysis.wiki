# LvcCaptureSession — Software Detailed Design

> **API Documentation:** [LvcCaptureSession.md](./LvcCaptureSession.md)  
> **Source File:** [LvcCaptureSession.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcCaptureSession.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. Constructor (furnace candidates)](#6-constructor-furnace-candidates)
- [7. `isComplete()`](#7-iscomplete)
- [8. `processedChunks()`](#8-processedchunks)
- [9. `totalChunks()`](#9-totalchunks)
- [10. `fullHashContentBytes()`](#10-fullhashcontentbytes)
- [11. `storedObjectBytes()`](#11-storedobjectbytes)
- [12. `blockEntityReadAttempts()`](#12-blockentityreadattempts)
- [13. `blockEntityRecords()`](#13-blockentityrecords)
- [14. `furnaceXpCleanupCandidates()`](#14-furnacexpcleanupcandidates)
- [15. `origin()`](#15-origin)
- [16. `currentChunkWork()`](#16-currentchunkwork)
- [17. `processNextChunk()`](#17-processnextchunk)
- [18. `result()`](#18-result)
- [19. `captureChunk()`](#19-capturechunk)
- [20. `isFurnaceLikeBlockState()`](#20-isfurnacelikeblockstate)
- [21. `ObjectIdResolver()`](#21-objectidresolver)


## Usage

The session is the capture phase of every commit, init, scan and stale-scan task. Each scheduled task builds a `LvcSiteWorkPlan`, constructs a session in `init()` on the client thread, and then calls `processNextChunk()` once per step while checking `isComplete()`; Servux-backed tasks additionally wait for the current chunk's bulk columns between steps. The session itself has no threads and no timers: it touches the `Level` directly through the [`LvcWorldReader`](LvcWorldReader.md), so every call must happen on the client thread, and it never schedules follow-up work. Its lifecycle is a single forward pass — the index only grows — followed by one `result()` call that freezes the hashes.

---

## 1. Overview

`LvcCaptureSession` converts a work plan into two parallel hashes per chunk. The tracked-content encoding (`LvcChunkCodec.encodeTrackedContent`) covers the tracked block states and block entities only, and is what scan mode compares against the repository to decide whether a chunk is dirty. The full encoding (`LvcChunkCodec.encodeHashContent`, then `encodeStorageBytes`) covers block states, block entities and entities, and is what full mode writes as a content-addressed object through the [`ObjectIdResolver`](#21-objectidresolver). Keeping both in one pass means a commit does not read the world twice, and it is why the class owns the byte counters that the tasks log.

Collaborators: [`LvcSiteWorkPlan`](LvcSiteWorkPlan.md) supplies the ordered chunk list and origin; [`LvcWorldReader`](LvcWorldReader.md) answers block states, block entities and entities; [`LvcTrackedBlockCursor`](../semantic/LvcTrackedBlockCursor.md) enumerates the tracked mask in ascending index order and hands back mask indices, project positions and `BlockPos`; [`LvcChunk`](../model/LvcChunk.md) assembles and validates the chunk; `LvcChunkCodec` and `LvcChunkStore` encode and hash it; `LvcUserActionException` carries the one user-action failure.

The invariants are: `nextChunkIndex` never exceeds the plan size; a chunk either contributes both a tracked hash and (in full mode) a full hash, or is recorded as unknown; and nothing is stored for an unknown chunk. Determinism matters as much: positions are visited in ascending mask index, so the palette built by `LvcChunk.fromTrackedContent` has first-seen order and the same world content always yields the same bytes and therefore the same hash.

Nested types:

- `ObjectIdResolver`  -  `@FunctionalInterface` with `String resolve(String objectId, byte[] bytes) throws IOException`; abstracts the object store so the same session serves direct repository writes, the staging store and the in-memory engine helpers.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCaptureSession.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcCaptureSession.java
skinparam packageStyle rectangle

rectangle "LvcCaptureSession.java" <<FileLevel>> as file_LvcCaptureSession {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCaptureSession {
    component "LvcCaptureSession.java::<b>LvcCaptureSession()</b>" <<FunctionLevel>> as m_1
    component "LvcCaptureSession.java::<b>blockEntityReadAttempts()</b>" <<FunctionLevel>> as m_2
    component "LvcCaptureSession.java::<b>blockEntityRecords()</b>" <<FunctionLevel>> as m_3
    component "LvcCaptureSession.java::<b>captureChunk()</b>" <<FunctionLevel>> as m_4
    component "LvcCaptureSession.java::<b>currentChunkWork()</b>" <<FunctionLevel>> as m_5
    component "LvcCaptureSession.java::<b>fullHashContentBytes()</b>" <<FunctionLevel>> as m_6
    component "LvcCaptureSession.java::<b>furnaceXpCleanupCandidates()</b>" <<FunctionLevel>> as m_7
    component "LvcCaptureSession.java::<b>isComplete()</b>" <<FunctionLevel>> as m_8
    component "LvcCaptureSession.java::<b>isFurnaceLikeBlockState()</b>" <<FunctionLevel>> as m_9
    component "LvcCaptureSession.java::<b>origin()</b>" <<FunctionLevel>> as m_10
    component "LvcCaptureSession.java::<b>processNextChunk()</b>" <<FunctionLevel>> as m_11
    component "LvcCaptureSession.java::<b>processedChunks()</b>" <<FunctionLevel>> as m_12
    component "LvcCaptureSession.java::<b>result()</b>" <<FunctionLevel>> as m_13
    component "LvcCaptureSession.java::<b>storedObjectBytes()</b>" <<FunctionLevel>> as m_14
    component "LvcCaptureSession.java::<b>totalChunks()</b>" <<FunctionLevel>> as m_15
  }
}

cloud "BlockEntityRecord()" as ext_9
cloud "LvcUserActionException()" as ext_6
cloud "Result()" as ext_19
cloud "blockEntityNbtAt()" as ext_8
cloud "blockStateAt()" as ext_7
cloud "canReadAt()" as ext_5
cloud "chunkCount()" as ext_20
cloud "chunks()" as ext_18
cloud "encodeHashContent()" as ext_15
cloud "encodeStorageBytes()" as ext_16
cloud "encodeTrackedContent()" as ext_13
cloud "entityRecordsInChunk()" as ext_10
cloud "fromTrackedContent()" as ext_11
cloud "key()" as ext_1
cloud "objectId()" as ext_12
cloud "of()" as ext_2
cloud "positions()" as ext_3
cloud "put()" as ext_14
cloud "resolve()" as ext_17
cloud "worldPos()" as ext_4

m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 <--> m_10
m_4 --> ext_4
m_4 --> ext_5
m_4 --> ext_6
m_4 --> ext_7
m_4 <--> m_9
m_4 --> ext_8
m_4 --> ext_9
m_4 --> ext_10
m_4 --> ext_11
m_4 --> ext_12
m_4 --> ext_13
m_4 --> ext_14
m_4 --> ext_15
m_4 --> ext_16
m_4 --> ext_17
m_5 <--> m_8
m_5 --> ext_18
m_8 --> ext_18
m_10 <--> m_10
m_11 <--> m_8
m_11 --> ext_18
m_11 --> m_4
m_13 <--> m_8
m_13 --> ext_19
m_15 --> ext_20
@enduml
```

PlantUML sources: [light theme](LvcCaptureSession_decomposition_light.puml) · [dark theme](LvcCaptureSession_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.capture;
```

```java
import java.io.IOException;
import java.util.ArrayList;
import java.util.BitSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.TreeMap;
import java.util.TreeSet;
import net.minecraft.core.BlockPos;
import me.arnavpmr.lvc.LvcUserActionException;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.semantic.LvcTrackedBlockCursor;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
```

- `java.io.IOException`  -  declared by `processNextChunk`/`captureChunk` and thrown for blank states and resolver mismatches.
- `java.util.ArrayList`, `List`  -  per-chunk block-state and block-entity accumulation and the furnace candidate list.
- `java.util.BitSet`  -  the tracked mask taken from the work item.
- `java.util.Map`, `TreeMap`  -  the two hash maps, sorted so `result()` iteration and diagnostics are stable.
- `java.util.Set`, `TreeSet`  -  the unknown-chunk key set, sorted.
- `java.util.Objects`  -  `requireNonNull` guards for the plan and reader.
- `net.minecraft.core.BlockPos`  -  the furnace candidate positions, taken from the cursor's `blockPos()`.
- `me.arnavpmr.lvc.LvcUserActionException`  -  raised with `Reason.TRACKED_CHUNK_UNREADABLE` when an unreadable chunk is not tolerated.
- `me.arnavpmr.lvc.model.LvcChunk`, `LvcIntPosition`  -  the chunk record built per work item and the origin type.
- `me.arnavpmr.lvc.semantic.LvcTrackedBlockCursor`  -  enumerates tracked positions with mask index, project position and world `BlockPos`.
- `me.arnavpmr.lvc.storage.LvcChunkCodec`, `LvcChunkStore`  -  tracked/full/storage encoding and object id computation.

---

## 3. Class Declaration

```java
public final class LvcCaptureSession
{
```

`final`, with no interface and no superclass. The session is stateful by design and is deliberately not an `LvcWorldReader`; keeping it a plain class with one public mutator (`processNextChunk`) makes the tick-per-chunk contract explicit and prevents readers from being shared across sessions.

---

## 4. Instance Fields

```java
private final LvcSiteWorkPlan plan;
private final LvcWorldReader worldReader;
private final ObjectIdResolver objectIdResolver;
private final boolean allowUnknownChunks;
private final boolean computeFullHashes;
private final boolean collectFurnaceXpCleanupCandidates;
private final Map<String, String> fullHashes;
private final Map<String, String> trackedHashes;
private final Set<String> unknownChunks;
private final List<BlockPos> furnaceXpCleanupCandidates;
private int nextChunkIndex;
private long fullHashContentBytes;
private long storedObjectBytes;
private long blockEntityReadAttempts;
private long blockEntityRecords;
```

| Field | Type | Description |
|-------|------|-------------|
| `plan` | `LvcSiteWorkPlan` | Immutable work list; supplies chunk order, count and origin. |
| `worldReader` | `LvcWorldReader` | Backend adapter; called once per tracked position for block states and block entities and once per chunk for entities. |
| `objectIdResolver` | `ObjectIdResolver` | Object writer used in full mode; null is legal only when `computeFullHashes` is false. |
| `allowUnknownChunks` | `boolean` | Converts an unreadable tracked position from an exception into an unknown-chunk entry. |
| `computeFullHashes` | `boolean` | Enables entity capture, hash-content encoding, byte accounting and the resolver call. |
| `collectFurnaceXpCleanupCandidates` | `boolean` | Enables the furnace-like scan that feeds the remote XP cleanup preflight. |
| `fullHashes` | `Map<String, String>` | Accumulated chunk key to full object id; `TreeMap`, mutated only by `captureChunk`. |
| `trackedHashes` | `Map<String, String>` | Accumulated chunk key to tracked-content object id; `TreeMap`, mutated only by `captureChunk`. |
| `unknownChunks` | `Set<String>` | Chunk keys skipped for unreadability; `TreeSet`, mutated only by `captureChunk`. |
| `furnaceXpCleanupCandidates` | `List<BlockPos>` | Append-only candidate positions; handed out only as a `List.copyOf` copy. |
| `nextChunkIndex` | `int` | Cursor into `plan.chunks()`; incremented after a successful `captureChunk`. |
| `fullHashContentBytes` | `long` | Sum of `encodeHashContent` array lengths. |
| `storedObjectBytes` | `long` | Sum of `encodeStorageBytes` array lengths. |
| `blockEntityReadAttempts` | `long` | Incremented before every `blockEntityNbtAt` call. |
| `blockEntityRecords` | `long` | Incremented for every non-null block-entity payload recorded. |

---

## 5. Constructor

```java
public LvcCaptureSession(LvcSiteWorkPlan plan, LvcWorldReader worldReader, ObjectIdResolver objectIdResolver,
                         boolean allowUnknownChunks, boolean computeFullHashes)
```

Chains to the six-argument constructor with `collectFurnaceXpCleanupCandidates = false`. `LvcCaptureEngine.captureSite` and `LvcSemanticCommitTask` use this overload, so commit and init never collect furnace candidates; only the scan tasks that feed the checkout preflight use the longer one.

---

## 6. Constructor (furnace candidates)

```java
public LvcCaptureSession(LvcSiteWorkPlan plan, LvcWorldReader worldReader, ObjectIdResolver objectIdResolver,
                         boolean allowUnknownChunks, boolean computeFullHashes,
                         boolean collectFurnaceXpCleanupCandidates)
```

Assigns `plan` and `worldReader` through `Objects.requireNonNull` (messages `plan`, `worldReader`), then stores the resolver and the three flags unchanged; the resolver is intentionally not null-checked there. The final guard rejects `computeFullHashes && objectIdResolver == null` with `IllegalArgumentException("LVC full capture requires an object id resolver")`, which is the only combination the rest of the class cannot tolerate: `captureChunk` dereferences the resolver unconditionally inside its full-hash branch. The collections are created empty by their field initializers, not here, so the constructor does no allocation beyond the instance itself.

---

## 7. `isComplete()`

```java
public boolean isComplete()
```

Compares `nextChunkIndex` with `plan.chunks().size()`. It is the loop condition used by `LvcCaptureEngine.captureSite` and by every task's `step()`, and it also gates `result()` and `currentChunkWork()`. Because the index only advances after a successful capture, a session with a failing chunk stays incomplete and the task's error path handles the exception instead of the loop terminating early.

---

## 8. `processedChunks()`

```java
public int processedChunks()
```

Returns `nextChunkIndex` directly. It is used exclusively for progress reporting (task HUD lines and debug logs) and is equal to the number of work items whose capture returned normally.

---

## 9. `totalChunks()`

```java
public int totalChunks()
```

Delegates to `plan.chunkCount()`, which is the size of the immutable chunk list. The value never changes, so callers may cache it, and it is the denominator in the progress messages.

---

## 10. `fullHashContentBytes()`

```java
public long fullHashContentBytes()
```

Returns the running sum of `hashContentBytes.length` accumulated in `captureChunk`'s full-hash branch. It excludes the storage encoding overhead and therefore describes the logical content size, which the commit and init tasks log next to `storedObjectBytes()`.

---

## 11. `storedObjectBytes()`

```java
public long storedObjectBytes()
```

Returns the running sum of `objectBytes.length`, where `objectBytes` is the result of `LvcChunkCodec.encodeStorageBytes(hashContentBytes)`. That is the byte count the resolver is asked to persist, so it is the figure that reflects actual disk usage.

---

## 12. `blockEntityReadAttempts()`

```java
public long blockEntityReadAttempts()
```

Returns the counter that `captureChunk` increments immediately before each `worldReader.blockEntityNbtAt(worldPos)` call, including positions with no block entity. The scan task logs it beside `blockEntityRecords()` so a lossy backend that returns `null` for everything is visible in the log rather than inferred.

---

## 13. `blockEntityRecords()`

```java
public long blockEntityRecords()
```

Returns the counter incremented whenever `blockEntityNbtAt` returns a non-null payload, i.e. whenever a `LvcChunk.BlockEntityRecord` was appended to the chunk under construction. Because it is not decremented if the chunk later fails, it counts payloads read rather than payloads committed.

---

## 14. `furnaceXpCleanupCandidates()`

```java
public List<BlockPos> furnaceXpCleanupCandidates()
```

Returns `List.copyOf(this.furnaceXpCleanupCandidates)`, an immutable snapshot. `LvcSemanticScanTask` forwards it to the checkout workflow so the remote apply can plan experience cleanup around furnaces whose contents will be lost. The underlying list keeps growing while the session runs, which is why the copy is made per call rather than exposing the field.

---

## 15. `origin()`

```java
public LvcIntPosition origin()
```

Delegates to `plan.origin()`. The cursor and the reader both need the same origin, so routing it through the session guarantees that `captureChunk` uses the plan's origin for position mapping rather than a caller-supplied one.

---

## 16. `currentChunkWork()`

```java
public LvcSiteWorkPlan.ChunkWork currentChunkWork()
```

Guards with `isComplete()` and throws `IllegalStateException("LVC capture session is complete")` when there is nothing left, then returns `plan.chunks().get(nextChunkIndex)` without advancing. `LvcServuxBulkRequestPlanner.ensureReadyForCurrentChunk` calls it before each step to derive the columns that must be complete, which is why the method must be callable repeatedly without side effects.

---

## 17. `processNextChunk()`

```java
public void processNextChunk() throws IOException
```

Returns immediately if `isComplete()`, otherwise calls `captureChunk(plan.chunks().get(nextChunkIndex))` and increments the index only after it returns. The order is the retry contract: any `IOException` or unchecked failure leaves the cursor on the same chunk, so the next scheduler step repeats it rather than skipping the chunk. The side effect is that instance-level accounting already performed during the failed attempt (block-entity counters, furnace candidates) survives the retry and can be double-counted; the hash maps cannot, because a chunk only writes them after its read loop finished successfully.

---

## 18. `result()`

```java
public LvcCaptureEngine.Result result()
```

Throws `IllegalStateException("LVC capture session is not complete")` when unfinished, so a partially captured site can never be published as a scan or commit result. Otherwise it constructs `new LvcCaptureEngine.Result(fullHashes, trackedHashes, unknownChunks)`; that record's compact constructor copies each collection (`Map.copyOf`, `Set.copyOf`) and rejects a non-empty `fullHashes` whose key set differs from `trackedHashes`' key set. This session always satisfies the check by construction, since both maps receive their entry for a chunk in the same `captureChunk` call. Unknown chunks are carried separately and never appear in either map.

---

## 19. `captureChunk()`

```java
private void captureChunk(LvcSiteWorkPlan.ChunkWork work) throws IOException
```

The only method that reads the world, in this order:

1. `chunkKey = work.coordinate().key()`, `mask = work.mask()`; `blockStates` is allocated with `mask.cardinality()` capacity, `blockEntities` empty, `entities` set to `List.of()` and `unknown` to `false`.
2. `LvcTrackedBlockCursor.positions` yields tracked positions in ascending mask index. For each, `canReadAt` is tested first: without `allowUnknownChunks` a `false` throws `LvcUserActionException(TRACKED_CHUNK_UNREADABLE, "LVC world reader cannot read an authoritative block state at " + worldPos)`; with it, `unknown` is set and the loop breaks, discarding everything read so far for the chunk.
3. `blockStateAt` must return a non-null, non-blank string, otherwise `IOException("LVC world reader returned a blank block state at " + worldPos)`. The state is appended to `blockStates` in cursor order, which fixes palette order later.
4. When enabled, `isFurnaceLikeBlockState` adds `tracked.blockPos()` — the world position, not the project position — to the candidate list.
5. `blockEntityReadAttempts` is incremented, then `blockEntityNbtAt`; a non-null payload becomes `new LvcChunk.BlockEntityRecord(tracked.maskIndex(), bytes)` and increments `blockEntityRecords`.
6. If `unknown` was set, the chunk key is added to `unknownChunks` and the method returns before any hashing, so the chunk gets no tracked hash and no object.
7. Otherwise, in full mode only, `entityRecordsInChunk` supplies the entity list; scan mode passes the empty list it initialized.
8. `LvcChunk.fromTrackedContent(DEFAULT_SIZE, DEFAULT_SIZE, DEFAULT_SIZE, mask, blockStates, blockEntities, entities)` builds the chunk. Its validation requires `blockStates.size() == mask.cardinality()`, rejects blank palette entries, and rejects block-entity indices that are not tracked or appear twice.
9. `trackedHashes.put(chunkKey, LvcChunkStore.objectId(LvcChunkCodec.encodeTrackedContent(chunk)))` runs in both modes.
10. In full mode, `encodeHashContent` produces `hashContentBytes`, its id is computed with `LvcChunkStore.objectId`, `encodeStorageBytes` produces the bytes to persist, both lengths are added to the byte counters, and `objectIdResolver.resolve(objectId, objectBytes)` is called. A returned id that does not equal the computed one throws `IOException("LVC object id resolver returned mismatched id: " + resolvedObjectId + " expected " + objectId)`; only after the check does `fullHashes.put(chunkKey, objectId)` run, so a failed write leaves the chunk absent from the full-hash map.

---

## 20. `isFurnaceLikeBlockState()`

```java
private static boolean isFurnaceLikeBlockState(String blockState)
```

Matches `minecraft:furnace`, `minecraft:furnace[...]`, `minecraft:blast_furnace`, `minecraft:blast_furnace[...]`, `minecraft:smoker` and `minecraft:smoker[...]` via six explicit `equals`/`startsWith` tests. The bracket form is required because a placed furnace carries `facing` and `lit` properties, so the bare id only matches the block's default state string; both forms are listed because the containment check must work for a furnace in any orientation. The comparison is on the canonical string the reader produces, so it is exact and case-sensitive.

---

## 21. `ObjectIdResolver()`

```java
@FunctionalInterface
public interface ObjectIdResolver
{
    String resolve(String objectId, byte[] bytes) throws IOException;
}
```

Declares the single abstract method that receives an already-computed object id and its storage bytes and returns the id under which the object now exists. The contract that matters is identity: `captureChunk` compares the return value with the input and treats any difference — including `null` — as a repository/staging inconsistency and fails the chunk. Implementations used today are `LvcChunkStore.writeObjectIfMissing` (whose write-if-absent behaviour keeps repeated captures cheap) and a staging-store method reference in `LvcSemanticCommitTask`; both return the id unchanged, and both are called on the client thread inside the capture step.
