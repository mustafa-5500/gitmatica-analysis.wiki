# LvcCaptureSession

> **Software Detailed Documentation:** [LvcCaptureSession_SDD.md](./LvcCaptureSession_SDD.md)  
> **Source File:** [LvcCaptureSession.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcCaptureSession.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcCaptureSession (Constructor)](#lvccapturesession-constructor)
- [LvcCaptureSession (Constructor, furnace candidates)](#lvccapturesession-constructor-furnace-candidates)
- [isComplete](#iscomplete)
- [processedChunks](#processedchunks)
- [totalChunks](#totalchunks)
- [fullHashContentBytes](#fullhashcontentbytes)
- [storedObjectBytes](#storedobjectbytes)
- [blockEntityReadAttempts](#blockentityreadattempts)
- [blockEntityRecords](#blockentityrecords)
- [furnaceXpCleanupCandidates](#furnacexpcleanupcandidates)
- [origin](#origin)
- [currentChunkWork](#currentchunkwork)
- [processNextChunk](#processnextchunk)
- [result](#result)
- [captureChunk](#capturechunk)
- [isFurnaceLikeBlockState](#isfurnacelikeblockstate)
- [ObjectIdResolver (Interface)](#objectidresolver-interface)
- [See Also](#see-also)


## Usage

`LvcCaptureSession` is the resumable state machine that turns a [`LvcSiteWorkPlan`](LvcSiteWorkPlan.md) into chunk hashes. It is constructed by the scheduled tasks (`LvcSemanticCommitTask`, `LvcSemanticInitProjectTask`, `LvcSemanticScanTask`, `LvcClientServerStaleScanTask`) and by the synchronous helpers of `LvcCaptureEngine`, then advanced one chunk per `processNextChunk()` call from the client thread. Because each call reads the world and encodes at most one 16x16x16 chunk, a large site spreads over many ticks instead of blocking the client. In full mode (`computeFullHashes` with a non-null `ObjectIdResolver`) the session also writes every chunk object and returns full object ids; in scan mode it only returns tracked-content hashes and tolerates unreadable chunks.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCaptureSession.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `plan` (`LvcSiteWorkPlan`)  -  Immutable work list and origin; non-null, validated by the constructor, and the only source of chunk order and total count.
- `worldReader` (`LvcWorldReader`)  -  Backend adapter read for block states, block entities and entities; non-null, validated by the constructor.
- `objectIdResolver` (`ObjectIdResolver`)  -  Object writer invoked for every chunk in full mode; may be null in scan mode, and must be non-null when `computeFullHashes` is set.
- `allowUnknownChunks` (`boolean`)  -  When `true`, an unreadable tracked position marks the whole chunk unknown instead of throwing.
- `computeFullHashes` (`boolean`)  -  When `true`, entities are captured, hash content is encoded and the object is published; when `false` only tracked-content hashes are produced.
- `collectFurnaceXpCleanupCandidates` (`boolean`)  -  When `true`, positions whose block state is furnace-like are appended to `furnaceXpCleanupCandidates`.
- `fullHashes` (`Map<String, String>`)  -  Chunk key to full object id (`sha256:<hex>`), filled only in full mode; a `TreeMap`, so iteration is sorted by key.
- `trackedHashes` (`Map<String, String>`)  -  Chunk key to tracked-content object id for every chunk that was captured successfully; a `TreeMap`.
- `unknownChunks` (`Set<String>`)  -  Keys of chunks skipped because a tracked position was unreadable; a `TreeSet`, disjoint from `trackedHashes`.
- `furnaceXpCleanupCandidates` (`List<BlockPos>`)  -  World positions of furnace-like blocks seen so far, in visit order; exposed only as an immutable copy.
- `nextChunkIndex` (`int`)  -  Index of the next work item to capture; equal to the number of processed chunks and never exceeds `plan.chunkCount()`.
- `fullHashContentBytes` (`long`)  -  Cumulative length of the hash-content byte arrays encoded for full objects; stays `0` in scan mode.
- `storedObjectBytes` (`long`)  -  Cumulative length of the stored (encoded) object byte arrays; stays `0` in scan mode.
- `blockEntityReadAttempts` (`long`)  -  Number of `blockEntityNbtAt` calls, incremented once per tracked position before the read.
- `blockEntityRecords` (`long`)  -  Number of non-null block-entity payloads added to chunk records.

---

## LvcCaptureSession (Constructor)

### Signature
```java
public LvcCaptureSession(LvcSiteWorkPlan plan, LvcWorldReader worldReader, ObjectIdResolver objectIdResolver,
                         boolean allowUnknownChunks, boolean computeFullHashes)
```

### Description
Delegates to the six-argument constructor with `collectFurnaceXpCleanupCandidates` set to `false`, so the common commit and init paths do not pay for furnace scanning. It inherits that constructor's validation, including the requirement that a full-hash session has an object id resolver.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `plan` | `LvcSiteWorkPlan` | Work list to capture; non-null. |
| `worldReader` | `LvcWorldReader` | Reader used for every world access; non-null. |
| `objectIdResolver` | `ObjectIdResolver` | Object writer for full mode; may be null only when `computeFullHashes` is false. |
| `allowUnknownChunks` | `boolean` | `true` to record unreadable chunks as unknown instead of failing. |
| `computeFullHashes` | `boolean` | `true` to encode and publish full chunk objects. |

### Returns
`LvcCaptureSession` instance.

---

## LvcCaptureSession (Constructor, furnace candidates)

### Signature
```java
public LvcCaptureSession(LvcSiteWorkPlan plan, LvcWorldReader worldReader, ObjectIdResolver objectIdResolver,
                         boolean allowUnknownChunks, boolean computeFullHashes,
                         boolean collectFurnaceXpCleanupCandidates)
```

### Description
Validates `plan` and `worldReader` with `Objects.requireNonNull` (messages `plan` and `worldReader`), stores the resolver and the three flags, and then rejects the inconsistent combination `computeFullHashes == true` with a null resolver by throwing `IllegalArgumentException("LVC full capture requires an object id resolver")`. The check runs after the fields are assigned, so a rejected instance is never returned; no world access or I/O happens here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `plan` | `LvcSiteWorkPlan` | Work list to capture; non-null. |
| `worldReader` | `LvcWorldReader` | Reader used for every world access; non-null. |
| `objectIdResolver` | `ObjectIdResolver` | Object writer for full mode; required when `computeFullHashes` is true. |
| `allowUnknownChunks` | `boolean` | `true` to record unreadable chunks as unknown instead of failing. |
| `computeFullHashes` | `boolean` | `true` to encode and publish full chunk objects. |
| `collectFurnaceXpCleanupCandidates` | `boolean` | `true` to collect furnace-like block positions for the remote XP cleanup preflight. |

### Returns
`LvcCaptureSession` instance.

---

## isComplete

### Signature
```java
public boolean isComplete()
```

### Description
Returns `nextChunkIndex >= plan.chunks().size()`. A plan with no chunks is complete before the first call, so callers that loop on this method fall straight through to `result()` and receive empty maps.

### Parameters
None.

### Returns
`true` when every work item has been processed.

---

## processedChunks

### Signature
```java
public int processedChunks()
```

### Description
Returns `nextChunkIndex`, the count of chunks whose capture returned normally. It is the progress value that task HUD lines display next to `totalChunks()`.

### Parameters
None.

### Returns
Number of chunks processed so far, from `0` to `totalChunks()`.

---

## totalChunks

### Signature
```java
public int totalChunks()
```

### Description
Returns `plan.chunkCount()`. The value is fixed for the lifetime of the session because the plan's chunk list is immutable.

### Parameters
None.

### Returns
Number of chunks in the work plan.

---

## fullHashContentBytes

### Signature
```java
public long fullHashContentBytes()
```

### Description
Returns the accumulated length of the byte arrays produced by `LvcChunkCodec.encodeHashContent`, added once per chunk in full mode. It stays `0` in scan mode and is logged together with `storedObjectBytes()` to show the compression achieved.

### Parameters
None.

### Returns
Total hash-content bytes encoded by this session.

---

## storedObjectBytes

### Signature
```java
public long storedObjectBytes()
```

### Description
Returns the accumulated length of the byte arrays produced by `LvcChunkCodec.encodeStorageBytes`, which is what the object resolver actually writes. The difference against `fullHashContentBytes()` is the storage encoding's saving.

### Parameters
None.

### Returns
Total stored object bytes written by this session.

---

## blockEntityReadAttempts

### Signature
```java
public long blockEntityReadAttempts()
```

### Description
Returns the number of tracked positions for which `blockEntityNbtAt` was called, incremented before the call. Positions without a block entity are included, so the ratio against `blockEntityRecords()` shows how often the reader answered `null`.

### Parameters
None.

### Returns
Count of block-entity read attempts across all processed chunks.

---

## blockEntityRecords

### Signature
```java
public long blockEntityRecords()
```

### Description
Returns the number of non-null block-entity payloads that were added to chunk records. A payload can be counted here and still be discarded by a later failure of the same chunk, because the counter is bumped as soon as the read succeeds.

### Parameters
None.

### Returns
Count of recorded block entities across all processed chunks.

---

## furnaceXpCleanupCandidates

### Signature
```java
public List<BlockPos> furnaceXpCleanupCandidates()
```

### Description
Returns an immutable copy (`List.copyOf`) of the collected positions, so later capture steps cannot change a list already handed to a caller. The list is only filled when the session was constructed with `collectFurnaceXpCleanupCandidates`, and positions are added in mask-index order as chunks are visited.

### Parameters
None.

### Returns
World positions of furnace, blast furnace and smoker blocks seen so far; empty when collection is disabled.

---

## origin

### Signature
```java
public LvcIntPosition origin()
```

### Description
Returns `plan.origin()`, the world position that project coordinate `(0, 0, 0)` maps to. Every world position the session reads is derived by offsetting a project position with this origin.

### Parameters
None.

### Returns
The plan origin; never null.

---

## currentChunkWork

### Signature
```java
public LvcSiteWorkPlan.ChunkWork currentChunkWork()
```

### Description
Returns `plan.chunks().get(nextChunkIndex)` without consuming it, so a caller can inspect the chunk that the next `processNextChunk()` would capture. Throws `IllegalStateException("LVC capture session is complete")` once the index has reached the end, which makes it unsafe to call from the completion branch of a task loop. `LvcServuxBulkRequestPlanner.ensureReadyForCurrentChunk` uses it to learn which columns must have bulk replies before the step is allowed to proceed.

### Parameters
None.

### Returns
The next unconsumed `LvcSiteWorkPlan.ChunkWork`.

---

## processNextChunk

### Signature
```java
public void processNextChunk() throws IOException
```

### Description
No-op when the session is already complete. Otherwise it captures `plan.chunks().get(nextChunkIndex)` and only then increments `nextChunkIndex`, so an `IOException` or unchecked exception from the reader or codec leaves the index pointing at the same chunk and the next step retries it. Instance state that was already updated during the failed attempt — the block-entity counters and the furnace candidate list — is not rolled back, so a retried chunk can count those positions twice.

### Parameters
None.

### Returns
`void`

---

## result

### Signature
```java
public LvcCaptureEngine.Result result()
```

### Description
Throws `IllegalStateException("LVC capture session is not complete")` while `isComplete()` is false. Otherwise it builds `new LvcCaptureEngine.Result(fullHashes, trackedHashes, unknownChunks)`, whose compact constructor copies the three collections to immutable ones and rejects a state where `fullHashes` is non-empty but its key set differs from `trackedHashes`' key set. Chunks recorded as unknown appear only in `unknownChunks`; they never get a hash entry.

### Parameters
None.

### Returns
Immutable `LvcCaptureEngine.Result` holding the full-hash map, the tracked-hash map and the unknown-chunk keys.

---

## captureChunk

### Signature
```java
private void captureChunk(LvcSiteWorkPlan.ChunkWork work) throws IOException
```

### Description
Captures one chunk: it walks the tracked positions with `LvcTrackedBlockCursor.positions`, reading a block state and attempting a block entity at each one, then builds an `LvcChunk` from the collected lists and hashes it. An unreadable position either throws `LvcUserActionException(Reason.TRACKED_CHUNK_UNREADABLE, "LVC world reader cannot read an authoritative block state at " + worldPos)` when `allowUnknownChunks` is false, or sets `unknown = true` and breaks out of the loop; in that case the chunk key is added to `unknownChunks` and nothing is stored for it. A blank or null block state always throws `IOException("LVC world reader returned a blank block state at " + worldPos)`, and in full mode a resolver that returns an id other than the computed one throws `IOException("LVC object id resolver returned mismatched id: " + resolvedObjectId + " expected " + objectId)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `work` | `LvcSiteWorkPlan.ChunkWork` | The chunk coordinate and tracked mask to capture; its mask is cloned by the record, so the session cannot mutate it. |

### Returns
`void`

---

## isFurnaceLikeBlockState

### Signature
```java
private static boolean isFurnaceLikeBlockState(String blockState)
```

### Description
Matches the three container blocks whose removal drops stored experience: a state counts when it equals or starts with `minecraft:furnace[`, `minecraft:blast_furnace[`, or `minecraft:smoker[`, tags included. The prefix test is what catches states with properties such as `minecraft:furnace[facing=north,lit=false]`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockState` | `String` | Canonical block-state string produced by the world reader; non-null. |

### Returns
`true` for furnace, blast furnace and smoker states, `false` otherwise.

---

## ObjectIdResolver (Interface)

### Signature
```java
@FunctionalInterface
public interface ObjectIdResolver
{
    String resolve(String objectId, byte[] bytes) throws IOException;
}
```

### Description
Nested functional interface that hides where a chunk object is written. In full mode the session calls `resolve` with the id it computed from `LvcChunkStore.objectId` and the encoded storage bytes, and treats any returned id that differs from the input as a hard `IOException`; implementations are therefore expected to persist the bytes under the given id and return it. `LvcCaptureEngine` binds `LvcChunkStore.writeObjectIfMissing` for repository writes, and `LvcSemanticCommitTask` binds a staging store, which is why the session never touches a `Path` itself.

### Parameters
None.

### Returns
`ObjectIdResolver`  -  the nested functional interface type.

---

## See Also

- **Software Detailed Design:** [LvcCaptureSession_SDD.md](./LvcCaptureSession_SDD.md)
