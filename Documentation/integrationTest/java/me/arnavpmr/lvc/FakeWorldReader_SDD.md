# FakeWorldReader — Software Detailed Design

> **API Documentation:** [FakeWorldReader.md](./FakeWorldReader.md)  
> **Source File:** [FakeWorldReader.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/FakeWorldReader.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `setBlock()`](#6-setblock)
- [7. `setBlockEntity()`](#7-setblockentity)
- [8. `setEntities()`](#8-setentities)
- [9. `setUnavailable()`](#9-setunavailable)
- [10. `blockEntityReadCount()`](#10-blockentityreadcount)
- [11. `resetBlockEntityReadCount()`](#11-resetblockentityreadcount)
- [12. `entityReadCount()`](#12-entityreadcount)
- [13. `resetEntityReadCount()`](#13-resetentityreadcount)
- [14. `canReadAt()`](#14-canreadat)
- [15. `blockStateAt()`](#15-blockstateat)
- [16. `blockEntityNbtAt()`](#16-blockentitynbtat)
- [17. `entityRecordsInChunk()`](#17-entityrecordsinchunk)


## Usage

Integration suites construct `FakeWorldReader` with a fallback block state and pass it to every `LvcSemanticRepository` capture call, either directly or through `LvcRepositoryTestSupport` helpers. The repository captures synchronously on the calling thread, so the reader is used only on the integration-test thread; it has no synchronization and its collections are plain `HashMap`/`HashSet` instances. The instance lives for the duration of one scenario, is mutated by both the test and the capture code (position recording and read counters), and is never closed or reset as a whole.

---

## 1. Overview

`FakeWorldReader` is the test double for `LvcWorldReader`. Production capture code reads four things from the world: whether a position can be read, its block state, its block-entity NBT, and the entity records of a chunk. The fake implements exactly those four operations over in-memory maps, with a configurable default block so a test only has to declare the positions that matter. `setUnavailable` models unloaded chunks, which lets recovery and capture tests check how missing world reads are handled.

The reader also instruments itself. `requestedPositions` records every block-state query, and the two counters record block-entity and entity reads, so tests can assert that capture did not touch more of the world than intended and can measure a second capture phase after `resetBlockEntityReadCount`/`resetEntityReadCount`. The fake never validates inputs: positions and tags are stored as given, and `blockEntityNbtAt` returns `null` when a position has no block entity, matching the interface's optional contract. Reads do not mutate the content maps, so repeated captures return identical data.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `FakeWorldReader.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/FakeWorldReader.java
skinparam packageStyle rectangle

rectangle "FakeWorldReader.java" <<FileLevel>> as file_FakeWorldReader {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_FakeWorldReader {
    component "FakeWorldReader.java::<b>blockEntityNbtAt()</b>" <<FunctionLevel>> as m_1
    component "FakeWorldReader.java::<b>blockEntityReadCount()</b>" <<FunctionLevel>> as m_2
    component "FakeWorldReader.java::<b>blockStateAt()</b>" <<FunctionLevel>> as m_3
    component "FakeWorldReader.java::<b>canReadAt()</b>" <<FunctionLevel>> as m_4
    component "FakeWorldReader.java::<b>entityReadCount()</b>" <<FunctionLevel>> as m_5
    component "FakeWorldReader.java::<b>entityRecordsInChunk()</b>" <<FunctionLevel>> as m_6
    component "FakeWorldReader.java::<b>resetBlockEntityReadCount()</b>" <<FunctionLevel>> as m_7
    component "FakeWorldReader.java::<b>resetEntityReadCount()</b>" <<FunctionLevel>> as m_8
    component "FakeWorldReader.java::<b>setBlock()</b>" <<FunctionLevel>> as m_9
    component "FakeWorldReader.java::<b>setBlockEntity()</b>" <<FunctionLevel>> as m_10
    component "FakeWorldReader.java::<b>setEntities()</b>" <<FunctionLevel>> as m_11
    component "FakeWorldReader.java::<b>setUnavailable()</b>" <<FunctionLevel>> as m_12
  }
}

cloud "contains()" as ext_2
cloud "encodeBlockEntity()" as ext_1
cloud "of()" as ext_3
cloud "put()" as ext_4

m_1 --> ext_1
m_4 --> ext_2
m_6 --> ext_3
m_9 --> ext_4
m_10 --> ext_4
m_11 --> ext_4
@enduml
```

PlantUML sources: [light theme](FakeWorldReader_decomposition_light.puml) · [dark theme](FakeWorldReader_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import java.io.IOException;
import java.util.BitSet;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import net.minecraft.nbt.CompoundTag;
import me.arnavpmr.lvc.capture.LvcWorldReader;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.storage.LvcCanonicalNbt;
```

- `IOException`  -  part of the `blockEntityNbtAt` interface signature.
- `BitSet`, `List`  -  the chunk mask and entity-record list parameters of `entityRecordsInChunk`.
- `HashMap`, `HashSet`, `Map`, `Set`  -  the backing collections for overrides, block entities, entity records, unavailable positions, and recorded reads.
- `CompoundTag`  -  the block-entity payload type stored and encoded.
- `LvcWorldReader`  -  the production interface implemented by this fake.
- `LvcChunk`, `LvcChunkCoordinate`, `LvcIntPosition`  -  entity records, chunk keys, and position keys.
- `LvcCanonicalNbt`  -  canonical encoding applied to stored tags before returning them as bytes.

---

## 3. Class Declaration

```java
final class FakeWorldReader implements LvcWorldReader
{
```

A package-private final test double that implements the capture-facing `LvcWorldReader` interface. The class is mutable and intentionally package-private, so only the integration-test sources in `me.arnavpmr.lvc` can construct or configure it.

---

## 4. Instance Fields

```java
final Set<LvcIntPosition> requestedPositions;
private final String defaultBlock;
private final Map<LvcIntPosition, String> blocks;
private final Map<LvcIntPosition, CompoundTag> blockEntities;
private final Map<LvcChunkCoordinate, List<LvcChunk.EntityRecord>> entities;
private final Set<LvcIntPosition> unavailablePositions;
private int blockEntityReadCount;
private int entityReadCount;
```

| Field | Type | Description |
|-------|------|-------------|
| `requestedPositions` | `Set<LvcIntPosition>` | Package-private read log populated by `blockStateAt`; tests inspect it directly and it is never cleared. |
| `defaultBlock` | `String` | Fallback block state for positions without an override; assigned once in the constructor. |
| `blocks` | `Map<LvcIntPosition, String>` | Block-state overrides written by `setBlock`. |
| `blockEntities` | `Map<LvcIntPosition, CompoundTag>` | Block-entity tags written by `setBlockEntity`; encoded on read. |
| `entities` | `Map<LvcChunkCoordinate, List<LvcChunk.EntityRecord>>` | Copied entity-record lists per chunk coordinate. |
| `unavailablePositions` | `Set<LvcIntPosition>` | Positions reported as unreadable, written by `setUnavailable`. |
| `blockEntityReadCount` | `int` | Mutable counter incremented by every `blockEntityNbtAt` call. |
| `entityReadCount` | `int` | Mutable counter incremented by every `entityRecordsInChunk` call. |

---

## 5. Constructor

```java
FakeWorldReader(String defaultBlock)
```

Stores `defaultBlock` in the field of the same name and leaves all maps, sets, and counters at their empty/zero defaults. The constructor performs no validation and does not bootstrap Minecraft, so tests that need block-state parsing must call `LvcIntegrationFixtures.bootstrapMinecraft()` before capture.

---

## 6. `setBlock()`

```java
void setBlock(LvcIntPosition pos, String blockState)
```

Puts `blockState` into `blocks`, replacing any earlier value for `pos`. This is the only way to make the fake return a state different from `defaultBlock`; the method does not touch `requestedPositions` or the read counters.

---

## 7. `setBlockEntity()`

```java
void setBlockEntity(LvcIntPosition pos, CompoundTag blockEntity)
```

Associates `blockEntity` with `pos` in `blockEntities`, replacing any earlier tag. The tag is stored by reference, so later mutation by the test is visible to subsequent reads; encoding is deferred to `blockEntityNbtAt` so each read produces fresh canonical bytes.

---

## 8. `setEntities()`

```java
void setEntities(LvcChunkCoordinate coordinate, List<LvcChunk.EntityRecord> records)
```

Stores `List.copyOf(records)` under `coordinate`, which detaches the fixture from subsequent changes to the caller's list and rejects `null` records with `NullPointerException`. The entity read counter is not touched.

---

## 9. `setUnavailable()`

```java
void setUnavailable(LvcIntPosition pos)
```

Adds `pos` to `unavailablePositions`. `canReadAt` consults that set, while block and block-entity overrides remain in place if they were configured, so a test can model a position that exists in the fixture data but cannot currently be read.

---

## 10. `blockEntityReadCount()`

```java
int blockEntityReadCount()
```

Returns the current `blockEntityReadCount`. The counter is incremented at the start of every `blockEntityNbtAt` call, so missed and successful reads are counted alike.

---

## 11. `resetBlockEntityReadCount()`

```java
void resetBlockEntityReadCount()
```

Assigns `0` to `blockEntityReadCount`, allowing a test to measure reads for a later capture phase independently of the setup captures.

---

## 12. `entityReadCount()`

```java
int entityReadCount()
```

Returns the current `entityReadCount`, incremented on every `entityRecordsInChunk` invocation regardless of whether the coordinate had records.

---

## 13. `resetEntityReadCount()`

```java
void resetEntityReadCount()
```

Assigns `0` to `entityReadCount`.

---

## 14. `canReadAt()`

```java
public boolean canReadAt(LvcIntPosition worldPos)
```

Returns the negation of `unavailablePositions.contains(worldPos)`, so every position is readable unless `setUnavailable` marked it. The method has no side effects and cannot fail.

---

## 15. `blockStateAt()`

```java
public String blockStateAt(LvcIntPosition worldPos)
```

Adds `worldPos` to `requestedPositions`, then returns `blocks.getOrDefault(worldPos, defaultBlock)`. Recording happens before the lookup, so even positions resolved by the default appear in the log. The method never returns `null` unless the configured default is `null`.

---

## 16. `blockEntityNbtAt()`

```java
public byte[] blockEntityNbtAt(LvcIntPosition worldPos) throws IOException
```

Increments `blockEntityReadCount`, looks up the tag in `blockEntities`, and returns `null` when absent. When present, it returns `LvcCanonicalNbt.encodeBlockEntity(blockEntity)`, the same canonical byte form production storage writes. `IOException` is declared only to satisfy `LvcWorldReader`; the body has no throwing branch.

---

## 17. `entityRecordsInChunk()`

```java
public List<LvcChunk.EntityRecord> entityRecordsInChunk(LvcChunkCoordinate coordinate, LvcIntPosition origin, BitSet mask, int sizeX, int sizeY, int sizeZ)
```

Increments `entityReadCount` and returns `entities.getOrDefault(coordinate, List.of())`. The `origin`, `mask`, and size parameters are accepted because the interface requires them but are ignored: the fake returns the whole list configured for the chunk. Because `setEntities` stores an immutable copy, callers cannot modify the returned list, and repeated calls return equal lists.
