# LvcTrackedBlockCursor — Software Detailed Design

> **API Documentation:** [LvcTrackedBlockCursor.md](./LvcTrackedBlockCursor.md)  
> **Source File:** [LvcTrackedBlockCursor.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcTrackedBlockCursor.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `positions()`](#5-positions)
- [6. `storedBlocks()`](#6-storedblocks)
- [7. `blockEntitiesByIndex()`](#7-blockentitiesbyindex)
- [8. `Position` (record)](#8-position-record)
- [9. `StoredBlock` (record)](#9-storedblock-record)
- [10. `blockEntityBytes()`](#10-blockentitybytes)


## Usage

Capture, scan and apply code creates these cursors while walking an already-decoded `LvcChunk`: `LvcCaptureSession` and the stale-scan/remote-apply tasks call `positions` to read world blocks, while the applier, restore engine and checkout task call `storedBlocks` to write or compare them. Iteration happens on whatever thread already owns the chunk and its surrounding task step  -  no world access, no scheduling and no shared mutable state are introduced here  -  and the returned `Iterable`s can be iterated more than once because every `iterator()` starts from a fresh index over an immutable mask clone.

---

## 1. Overview

A decoded `LvcChunk` stores its blocks as a tracked `BitSet`, a palette plus per-block state indices in tracked-ordinal order, and a list of block-entity records keyed by mask index. Nothing in that representation is directly addressable as a world position, so this class supplies the inverse mapping: it turns each set bit into a `Position` (chunk cell, mask index, tracked ordinal, project position, world position and `BlockPos`) and, when stored content is needed, into a `StoredBlock` that also carries the palette block-state string and the canonical block-entity NBT.

The key collaborator is `LvcCapturePlanner.projectPosition`, the inverse of the planner's `index`, which converts a bit index and chunk cell into project coordinates. The class protects three invariants: the bit order is ascending, so `trackedOrdinal` matches the order block states were captured and `LvcChunk.blockStateAtTrackedOrdinal` indexes the right entry; `maskIndex` (the raw bit index) and `trackedOrdinal` (its rank) are kept distinct because block entities are keyed by the former while block states are keyed by the latter; and the input mask is never exposed, so callers cannot mutate chunk state through the cursor.

Nested types:

- `Position`  -  public record for one tracked block without stored content.
- `StoredBlock`  -  public record adding the stored block state and optional block-entity payload.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackedBlockCursor.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcTrackedBlockCursor.java
skinparam packageStyle rectangle

rectangle "LvcTrackedBlockCursor.java" <<FileLevel>> as file_LvcTrackedBlockCursor {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackedBlockCursor {
    component "LvcTrackedBlockCursor.java::<b>LvcTrackedBlockCursor()</b>" <<FunctionLevel>> as m_1
    component "LvcTrackedBlockCursor.java::<b>Position()</b>" <<FunctionLevel>> as m_2
    component "LvcTrackedBlockCursor.java::<b>StoredBlock()</b>" <<FunctionLevel>> as m_3
    component "LvcTrackedBlockCursor.java::<b>blockEntitiesByIndex()</b>" <<FunctionLevel>> as m_4
    component "LvcTrackedBlockCursor.java::<b>blockEntityBytes()</b>" <<FunctionLevel>> as m_5
    component "LvcTrackedBlockCursor.java::<b>hasNext()</b>" <<FunctionLevel>> as m_6
    component "LvcTrackedBlockCursor.java::<b>next()</b>" <<FunctionLevel>> as m_7
    component "LvcTrackedBlockCursor.java::<b>positions()</b>" <<FunctionLevel>> as m_8
    component "LvcTrackedBlockCursor.java::<b>storedBlocks()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "blockEntities()" as ext_1
cloud "blockStateAtTrackedOrdinal()" as ext_6
cloud "canonicalNbt()" as ext_4
cloud "index()" as ext_3
cloud "offset()" as ext_8
cloud "projectPosition()" as ext_7
cloud "put()" as ext_2
cloud "sizeX()" as ext_10
cloud "sizeY()" as ext_11
cloud "sizeZ()" as ext_12
cloud "trackedMask()" as ext_9
cloud "worldPos()" as ext_5

m_3 <--> m_5
m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_6 <--> m_6
m_7 <--> m_7
m_7 <--> m_3
m_7 --> ext_5
m_7 --> ext_6
m_8 <--> m_6
m_8 <--> m_7
m_8 --> ext_7
m_8 --> ext_8
m_8 --> m_2
m_9 <--> m_4
m_9 <--> m_8
m_9 --> ext_9
m_9 --> ext_10
m_9 --> ext_11
m_9 --> ext_12
m_9 <--> m_6
m_9 <--> m_7
m_9 <--> m_3
m_9 --> ext_5
m_9 --> ext_6
@enduml
```

PlantUML sources: [light theme](LvcTrackedBlockCursor_decomposition_light.puml) · [dark theme](LvcTrackedBlockCursor_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import java.util.BitSet;
import java.util.HashMap;
import java.util.Iterator;
import java.util.Map;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import me.arnavpmr.lvc.capture.LvcCapturePlanner;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
```

- `java.util.BitSet`, `Iterator`  -  mask traversal and the anonymous iterator implementations.
- `java.util.HashMap`, `Map`  -  mask-index to block-entity payload index.
- `javax.annotation.Nullable`  -  marks the optional block-entity component of `StoredBlock`.
- `net.minecraft.core.BlockPos`  -  Minecraft-space position carried in both records.
- `me.arnavpmr.lvc.capture.LvcCapturePlanner`  -  `projectPosition`, the bit-index to coordinate mapping.
- `me.arnavpmr.lvc.model.LvcChunk`  -  source of mask, sizes, palette and block entities.
- `me.arnavpmr.lvc.model.LvcChunkCoordinate`, `LvcIntPosition`  -  chunk cell key and integer positions.

---

## 3. Class Declaration

```java
public final class LvcTrackedBlockCursor
{
```

`final` with only static factories and a private constructor: the class is a namespace, not an object. The two public records are nested because they are the cursor's output types and are consumed across task layers.

---

## 4. Constructor

```java
private LvcTrackedBlockCursor()
```

Empty private constructor that prevents instantiation; there is no configuration and no cached state.

---

## 5. `positions()`

```java
public static Iterable<Position> positions(LvcChunkCoordinate coordinate, LvcIntPosition origin, BitSet mask,
                                           int sizeX, int sizeY, int sizeZ)
```

The method clones `mask` immediately (defensively, even though `LvcChunk.trackedMask()` already clones) and returns a lambda-backed `Iterable` whose anonymous `Iterator` precomputes `nextIndex = cursorMask.nextSetBit(0)` and exposes `hasNext()` as `nextIndex >= 0`. `next()` captures `maskIndex` and `trackedOrdinal`, calls `LvcCapturePlanner.projectPosition(coordinate, maskIndex, sizeX, sizeY, sizeZ)`, offsets the result with `origin.offset(projectPos)`, advances `nextIndex` via `nextSetBit(maskIndex + 1)`, increments the ordinal, and constructs `Position` with a derived `BlockPos`. The ordinal starts at zero and counts set bits, so it is exactly the index into the chunk's block-state list. There is no range check on mask bits beyond `sizeX * sizeY * sizeZ` and no `NoSuchElementException`: callers must honour `hasNext()`.

---

## 6. `storedBlocks()`

```java
public static Iterable<StoredBlock> storedBlocks(LvcChunkCoordinate coordinate, LvcIntPosition origin, LvcChunk chunk)
```

It builds the block-entity index eagerly with `blockEntitiesByIndex(chunk)`, then returns an `Iterable` whose iterator delegates to `positions(coordinate, origin, chunk.trackedMask(), chunk.sizeX(), chunk.sizeY(), chunk.sizeZ())`. For each yielded `Position`, `next()` reads the palette entry through `chunk.blockStateAtTrackedOrdinal(position.trackedOrdinal())` and the payload through `blockEntities.get(position.maskIndex())`, then copies all position components into the richer `StoredBlock`. The chunk supplies its own validated sizes and mask, so the cursor cannot be pointed at a mask/volume mismatch through this factory. The block-entity map is built once per `Iterable`, not once per element.

---

## 7. `blockEntitiesByIndex()`

```java
public static Map<Integer, byte[]> blockEntitiesByIndex(LvcChunk chunk)
```

Allocates a `HashMap`, iterates `chunk.blockEntities()` and inserts `record.index()` mapped to `record.canonicalNbt()`. The record accessor returns a clone, so the map holds copies rather than the chunk's internal arrays; the map itself is mutable and returned as-is, and `LvcSemanticWorldApplier` reads it without modification. `LvcChunk.validate()` already rejects duplicate or untracked block-entity indices, so the insertion order cannot change the result.

---

## 8. `Position` (record)

```java
public record Position(LvcChunkCoordinate coordinate, int maskIndex, int trackedOrdinal,
                       LvcIntPosition projectPos, LvcIntPosition worldPos, BlockPos blockPos)
```

Immutable output of `positions`, declared public because capture, scan and apply code in other packages consumes it. `maskIndex` is the raw `BitSet` index and `trackedOrdinal` ranks it among set bits; both are needed because block entities are keyed by mask index and block states by ordinal. `projectPos` is site-relative and `worldPos`/`blockPos` add the placement origin, so consumers can log either coordinate space. There is no compact constructor, no validation and no derived caching; the record is built only inside the iterator.

---

## 9. `StoredBlock` (record)

```java
public record StoredBlock(LvcChunkCoordinate coordinate, int maskIndex, int trackedOrdinal,
                          LvcIntPosition projectPos, LvcIntPosition worldPos, BlockPos blockPos,
                          String blockState, @Nullable byte[] blockEntityBytes)
```

Extends the position tuple with the stored palette string and the canonical block-entity NBT. The component is annotated `@Nullable` because most tracked blocks are not block entities; the array is stored by reference and there is no compact constructor, so the record does not copy it on construction. The overridden accessor below is therefore the only boundary that prevents a consumer from mutating the payload shared with `blockEntitiesByIndex`. Instances are created exclusively by `storedBlocks`.

---

## 10. `blockEntityBytes()`

```java
public byte[] blockEntityBytes()
```

Overrides the implicit accessor to return `this.blockEntityBytes == null ? null : this.blockEntityBytes.clone()`. Cloning on every read keeps `StoredBlock` safe to hand to code that might reuse or modify NBT buffers, at the cost of one array copy per access. Because construction does no cloning, this is also the only place where the optional payload is guarded.
