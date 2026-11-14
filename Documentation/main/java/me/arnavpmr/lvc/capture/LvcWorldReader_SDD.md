# LvcWorldReader — Software Detailed Design

> **API Documentation:** [LvcWorldReader.md](./LvcWorldReader.md)  
> **Source File:** [LvcWorldReader.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcWorldReader.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `canReadAt()`](#4-canreadat)
- [5. `blockStateAt()`](#5-blockstateat)
- [6. `blockEntityNbtAt()`](#6-blockentitynbtat)
- [7. `entityRecordsInChunk()`](#7-entityrecordsinchunk)


## Usage

`LvcWorldReader` is the seam between `LvcCaptureSession` and however Gitmatica is allowed to look at the world. `LvcWorldBackend.createReader` chooses an implementation per world and backend, tasks pass an instance into `LvcCaptureEngine.captureSite`/`scanSite`, and the session then reads every tracked position through it on the task's worker thread. Implementations are not required to be thread-safe: a reader is created for one operation, used until the session completes, and discarded, and the thread that drives the session is the thread that constructs it.

---

## 1. Overview

Capture has to work in three very different information environments: singleplayer or a local server where the client owns the level, a remote server with the Servux mod that can supply block-entity and entity data on request, and a remote server with neither, where only block states are observable. Rather than branching inside the capture loop, Gitmatica puts the differences behind this interface and keeps `LvcCaptureSession` uniform: it always asks whether a position is readable, always reads a block state, and always asks for optional data, with unsupported data expressed as `null` or an empty list.

The contract an implementor must satisfy is therefore small but strict:

- **`blockStateAt` is mandatory and canonical**  -  it must return the exact string form the rest of the storage layer expects (`minecraft:air`, or registry key plus sorted properties), because chunk hashes are derived from those strings.
- **`canReadAt` is a gate, not a guarantee**  -  it should be `false` whenever the implementation cannot produce an authoritative state, but the session still validates the returned string and fails on a blank value.
- **Optional data is opt-in**  -  a backend that cannot read block entities returns `null`; one that cannot read entities returns an empty list. `LvcWorldBackend` mirrors those choices in `capturesBlockEntities()`/`capturesEntities()`/`lossy()`, so no caller has to sniff the reader type.
- **Failures flow through `IOException`**  -  that is the only checked channel the session propagates, other than the `LvcUserActionException` subtype it raises itself for unreadable tracked positions.

Collaborators are `LvcChunk` (the record types returned), `LvcChunkCoordinate` and `LvcIntPosition` (coordinate space), and `LvcCapturePlanner.index` (the mask-index convention implementations must follow for entities). Implementations are `LvcMinecraftWorldReader`, `LvcServuxWorldReader`, and `LvcBlockStateOnlyWorldReader`, plus the integration-test fake used by the semantic suites.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcWorldReader.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcWorldReader.java
skinparam packageStyle rectangle

rectangle "LvcWorldReader.java" <<FileLevel>> as file_LvcWorldReader {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcWorldReader {
    component "LvcWorldReader.java::<b>blockEntityNbtAt()</b>" <<FunctionLevel>> as m_1
    component "LvcWorldReader.java::<b>canReadAt()</b>" <<FunctionLevel>> as m_2
    component "LvcWorldReader.java::<b>entityRecordsInChunk()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "of()" as ext_1

m_3 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcWorldReader_decomposition_light.puml) · [dark theme](LvcWorldReader_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.capture;
```

```java
import java.io.IOException;
import java.util.BitSet;
import java.util.List;
import javax.annotation.Nullable;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
```

- `java.io.IOException`  -  the checked failure channel of `blockStateAt`, `blockEntityNbtAt`, and `entityRecordsInChunk`.
- `java.util.BitSet`  -  the tracked mask passed to `entityRecordsInChunk`.
- `java.util.List`  -  the entity-record list returned by the default method.
- `javax.annotation.Nullable`  -  documents that `blockEntityNbtAt` may return `null` for "no block entity".
- `me.arnavpmr.lvc.model.LvcChunk`  -  supplies `EntityRecord`, the payload type of the optional entity hook.
- `me.arnavpmr.lvc.model.LvcChunkCoordinate`, `LvcIntPosition`  -  the chunk and world coordinate types used by the methods.

No Minecraft type appears in the interface, which is what lets integration-test fakes implement it without a `Level` and keeps the capture loop free of game classes.

---

## 3. Class Declaration

```java
public interface LvcWorldReader
{
```

A plain interface with one abstract method (`blockStateAt`) and three `default` methods, so a new backend only has to implement the block-state read and can opt into block entities or entities when it can serve them. There is no base class, no state, and no lifecycle method: construction and disposal belong to the factory and the task that owns the reader.

---

## 4. `canReadAt()`

```java
default boolean canReadAt(LvcIntPosition worldPos)
```

Returns `true` unconditionally. The default exists for readers that cannot observe chunk loading  -  a cache-backed or fixed test reader  -  and it makes readability an opt-in capability rather than a required check. The Minecraft implementations override it to query the level's loaded chunk columns, and `LvcServuxWorldReader` additionally requires a fresh Servux bulk reply when constructed in that mode. `LvcCaptureSession` calls it once per tracked position before reading, and on `false` either throws `LvcUserActionException` with `Reason.TRACKED_CHUNK_UNREADABLE` (full capture) or abandons the chunk and records its key (scan).

---

## 5. `blockStateAt()`

```java
String blockStateAt(LvcIntPosition worldPos) throws IOException
```

The only abstract member and the contract's core: return the canonical string for the block at a world position. Canonical means `minecraft:air` for air and, for everything else, the block registry key followed by `[` and comma-separated `property=value` pairs sorted by property name  -  exactly what `LvcMinecraftWorldReader.blockStateString` produces. `LvcCaptureSession` consumes the value positionally, in ascending mask-index order, and rejects `null` or blank strings with `IOException("LVC world reader returned a blank block state at " + worldPos)`; the reader is expected to have consulted `canReadAt` first and to throw `IOException` for transport failures (the Servux reader does).

---

## 6. `blockEntityNbtAt()`

```java
@Nullable
default byte[] blockEntityNbtAt(LvcIntPosition worldPos) throws IOException
```

Optional per-block block-entity read. The default returns `null`, meaning "this backend captures no block entities", and `LvcCaptureSession` simply records nothing for that position after counting the attempt in `blockEntityReadAttempts`. Implementations that support block entities return canonical NBT bytes (`LvcCanonicalNbt.encodeBlockEntity`) and the session wraps them in `LvcChunk.BlockEntityRecord(tracked.maskIndex(), bytes)`; that record clones the array on construction, so the reader keeps ownership of its buffer. `LvcMinecraftWorldReader` and `LvcServuxWorldReader` override it; `LvcBlockStateOnlyWorldReader` does not.

---

## 7. `entityRecordsInChunk()`

```java
default List<LvcChunk.EntityRecord> entityRecordsInChunk(LvcChunkCoordinate coordinate, LvcIntPosition origin,
                                                             BitSet mask, int sizeX, int sizeY, int sizeZ) throws IOException
```

Optional whole-chunk entity read, invoked by `LvcCaptureSession` only when `computeFullHashes` is set  -  a scan never asks for entities, so the same reader serves both modes without wasting work. The default returns `List.of()`. Implementations receive the cell's chunk coordinate, the site origin, the tracked mask, and the cell dimensions, and are expected to keep only entities whose floored local position indexes a set mask bit, converting with `LvcCapturePlanner.index(localX, localY, localZ, sizeX, sizeY)` so the returned records align with the chunk's mask convention. The direct reader applies that filter and additionally drops players and passengers and de-duplicates by UUID; the Servux reader builds the same records from its bulk cache. Returned order does not affect the hash, because `LvcChunk.copyEntities` sorts the records by their canonical NBT bytes before storing them.
