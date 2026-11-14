# LvcBlockStateOnlyWorldReader — Software Detailed Design

> **API Documentation:** [LvcBlockStateOnlyWorldReader.md](./LvcBlockStateOnlyWorldReader.md)  
> **Source File:** [LvcBlockStateOnlyWorldReader.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcBlockStateOnlyWorldReader.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `canReadAt()`](#6-canreadat)
- [7. `blockStateAt()`](#7-blockstateat)


## Usage

`LvcWorldBackend.createReader` builds this reader for the `COMMANDS` backend  -  the fallback used for a remote server that has neither a singleplayer server nor a Servux server  -  and `LvcServuxWorldReader` constructs one internally and delegates all of its block-state reads to it. It is a thin adapter over the client `Level`, so it has no lifecycle of its own and no thread safety: it must be used from the client thread, for a level that is currently loaded. Its remaining interface hooks (`blockEntityNbtAt`, `entityRecordsInChunk`) are inherited defaults, which is why the `COMMANDS` backend reports itself as lossy.

---

## 1. Overview

The type exists to make the "block states only" case explicit. When Gitmatica can see a remote server's terrain but cannot request block-entity or entity data, capture must still produce tracked content  -  otherwise a player on such a server could not commit at all  -  and that content must use exactly the same block-state rendering as the direct reader, or the two backends would compute different hashes for the same world. This class provides the reads and delegates formatting to `LvcMinecraftWorldReader.blockStateString`, so the string format is defined once.

Collaborators are `Level` (state and loaded-chunk queries), `SectionPos`/`BlockPos` (coordinate conversion from `LvcIntPosition`), the static `LvcMinecraftWorldReader.blockStateString` renderer, and the per-instance `IdentityHashMap<BlockState, String>` cache that avoids rebuilding a string for every block of the same state. Invariants:

- **Read-only**  -  no method mutates the world; the only mutation is inserting into the local cache.
- **Identity-cached strings**  -  cache keys are `BlockState` instances, which the game interns, so a hit is always the same logical state with the same rendered value.
- **Column-level readability**  -  `canReadAt` checks only that the chunk column is loaded; vertical bounds are not considered, and reads outside them return air.
- **No optional data**  -  block entities and entities are deliberately not overridden, so the defaults (`null`, empty list) apply and callers must treat the capture as lossy.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBlockStateOnlyWorldReader.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcBlockStateOnlyWorldReader.java
skinparam packageStyle rectangle

rectangle "LvcBlockStateOnlyWorldReader.java" <<FileLevel>> as file_LvcBlockStateOnlyWorldReader {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcBlockStateOnlyWorldReader {
    component "LvcBlockStateOnlyWorldReader.java::<b>LvcBlockStateOnlyWorldReader()</b>" <<FunctionLevel>> as m_1
    component "LvcBlockStateOnlyWorldReader.java::<b>blockStateAt()</b>" <<FunctionLevel>> as m_2
    component "LvcBlockStateOnlyWorldReader.java::<b>canReadAt()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "blockStateString()" as ext_1
cloud "put()" as ext_2

m_2 --> ext_1
m_2 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcBlockStateOnlyWorldReader_decomposition_light.puml) · [dark theme](LvcBlockStateOnlyWorldReader_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.capture;
```

```java
import java.util.IdentityHashMap;
import java.util.Map;
import java.util.Objects;
import net.minecraft.core.BlockPos;
import net.minecraft.core.SectionPos;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.state.BlockState;
import me.arnavpmr.lvc.model.LvcIntPosition;
```

- `java.util.IdentityHashMap`, `java.util.Map`  -  the identity-keyed block-state string cache and its declared type.
- `java.util.Objects`  -  the `requireNonNull` guard in the constructor.
- `net.minecraft.core.BlockPos`, `net.minecraft.core.SectionPos`  -  converting an `LvcIntPosition` into a block position and a chunk-column coordinate.
- `net.minecraft.world.level.Level`, `net.minecraft.world.level.block.state.BlockState`  -  the world queried and the state type cached.
- `me.arnavpmr.lvc.model.LvcIntPosition`  -  the coordinate type of both interface methods.

`LvcMinecraftWorldReader` is referenced in the method body only, so it needs no import beyond the same package.

---

## 3. Class Declaration

```java
public final class LvcBlockStateOnlyWorldReader implements LvcWorldReader
{
```

`final` implementation of `LvcWorldReader` with no subclassing point. It implements only `canReadAt` and `blockStateAt`; the interface's `blockEntityNbtAt` and `entityRecordsInChunk` defaults remain, expressing that this backend captures block states alone.

---

## 4. Instance Fields

```java
private final Level world;
private final Map<BlockState, String> blockStateStringCache;
```

| Field | Type | Description |
|-------|------|-------------|
| `world` | `Level` | Level used for every state and loaded-chunk query; immutable reference, set once by the constructor. |
| `blockStateStringCache` | `Map<BlockState, String>` | `IdentityHashMap` from block-state instance to rendered string; written on cache misses only, never cleared, and not synchronized. |

---

## 5. Constructor

```java
public LvcBlockStateOnlyWorldReader(Level world)
```

Assigns the level after `Objects.requireNonNull(world, "world")` and leaves the cache map created at field initialization empty. No side effect touches the world, and no validation confirms that the level is loaded or that the caller will stay on the client thread; both are caller obligations.

---

## 6. `canReadAt()`

```java
public boolean canReadAt(LvcIntPosition worldPos)
```

Converts `worldPos.x()` and `worldPos.z()` with `SectionPos.blockToSectionCoord`, which maps a block coordinate to the chunk coordinate containing it (rounding negative coordinates down), and returns `world.hasChunk(sectionX, sectionZ)`. The Y coordinate is not consulted: the method answers "is this chunk column loaded", not "is this position inside the world". `LvcCaptureSession` uses the answer as its authoritative-readability gate, so a `false` result either raises `LvcUserActionException` with reason `TRACKED_CHUNK_UNREADABLE` or marks the chunk key unknown, depending on the session's `allowUnknownChunks` flag.

---

## 7. `blockStateAt()`

```java
public String blockStateAt(LvcIntPosition worldPos)
```

Builds `new BlockPos(x, y, z)`, fetches the state with `world.getBlockState`, and checks `blockStateStringCache`. On a miss it calls `LvcMinecraftWorldReader.blockStateString(state)`, stores the result in the map, and returns the new string; on a hit it returns the cached instance without touching the registry. The called renderer returns `"minecraft:air"` for air states and otherwise the block registry key plus sorted `property=value` pairs, so the output is stable across calls. The method throws no checked exception even though the interface declares `IOException`, and it never returns `null`  -  the caller's blank-state check in `LvcCaptureSession` is therefore only reachable through another implementation.
