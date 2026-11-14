# LvcCapturePlanner — Software Detailed Design

> **API Documentation:** [LvcCapturePlanner.md](./LvcCapturePlanner.md)  
> **Source File:** [LvcCapturePlanner.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcCapturePlanner.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `planSite()` (Site)](#5-plansite-site)
- [6. `planSite()` (Site, int, int, int)](#6-plansite-site-int-int-int)
- [7. `index()`](#7-index)
- [8. `projectPosition()`](#8-projectposition)
- [9. `setIntersectionBits()`](#9-setintersectionbits)


## Usage

Every capture-style task starts from a `LvcSiteWorkPlan`, and `LvcSiteWorkPlan.create` is the production caller of `planSite(site)`. Planning runs once per task, before any world access, on whatever worker thread the task occupies; the planner reads only the manifest's immutable region vectors, touches no Minecraft type, and keeps no state, so it needs no tick-thread affinity and no epoch guard. The masks it returns are then consumed one chunk at a time by `LvcCaptureSession`, which reads block states through a `LvcWorldReader` and derives the per-chunk hashes.

---

## 1. Overview

`LvcCapturePlanner` is the bridge between Litematica-style region geometry and Gitmatica's fixed chunk grid. A site is stored as a list of axis-aligned regions, each with a project-relative minimum corner and a size; the repository stores content per 16×16×16 chunk as a tracked mask plus one block-state string per set bit. The planner performs that split once so capture, scanning, staleness detection, and apply code all agree on which chunk coordinates exist, which bits are tracked, and which block order the mask implies.

Key collaborators are `LvcManifest.Site`/`LvcManifest.Region` (input geometry), `LvcIntPosition` (manifest vector conversion), `LvcChunk.DEFAULT_SIZE` (the default chunk edge), and `LvcChunkCoordinate` (the map key, whose `compareTo` orders the accumulating `TreeMap`). The invariants it protects are:

- **Cell mapping**  -  chunk `(cx, cy, cz)` owns project positions `[cx*sizeX, (cx+1)*sizeX)`, `[cy*sizeY, (cy+1)*sizeY)`, `[cz*sizeZ, (cz+1)*sizeZ)`. `Math.floorDiv` is used for both ends so negative coordinates are assigned to the correct negative chunk instead of truncating toward zero.
- **Bit order**  -  `index` makes X the fastest axis, so ascending bit order equals ascending `(z, y, x)` traversal, which is the order `LvcCaptureSession` reads states in and therefore the order in which tracked ordinals are recorded.
- **Coverage**  -  a mask contains exactly the in-region blocks of its chunk cell; overlapping regions are unioned, never duplicated.
- **Invertibility**  -  `projectPosition` is the inverse of `index` for every index in `[0, volume)`, which `LvcTrackedBlockCursor` depends on to map mask bits back to world positions.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCapturePlanner.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcCapturePlanner.java
skinparam packageStyle rectangle

rectangle "LvcCapturePlanner.java" <<FileLevel>> as file_LvcCapturePlanner {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCapturePlanner {
    component "LvcCapturePlanner.java::<b>LvcCapturePlanner()</b>" <<FunctionLevel>> as m_1
    component "LvcCapturePlanner.java::<b>index()</b>" <<FunctionLevel>> as m_2
    component "LvcCapturePlanner.java::<b>planSite()</b>" <<FunctionLevel>> as m_3
    component "LvcCapturePlanner.java::<b>projectPosition()</b>" <<FunctionLevel>> as m_4
    component "LvcCapturePlanner.java::<b>setIntersectionBits()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "LvcIntPosition()" as ext_2
cloud "fromList()" as ext_1

m_3 --> ext_1
m_3 --> m_5
m_4 --> ext_2
m_5 <--> m_2
@enduml
```

PlantUML sources: [light theme](LvcCapturePlanner_decomposition_light.puml) · [dark theme](LvcCapturePlanner_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.capture;
```

```java
import java.util.BitSet;
import java.util.Map;
import java.util.TreeMap;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
```

- `java.util.BitSet`, `Map`, `TreeMap`  -  mask storage, the declared return type, and the sorted accumulator used while planning.
- `me.arnavpmr.lvc.model.LvcChunk`  -  supplies `DEFAULT_SIZE` for the no-size overload.
- `me.arnavpmr.lvc.model.LvcChunkCoordinate`  -  the mask map key; its `Comparable` order drives the `TreeMap`.
- `me.arnavpmr.lvc.model.LvcIntPosition`  -  converts manifest `min`/`size` vectors and is the return type of `projectPosition`.
- `me.arnavpmr.lvc.model.LvcManifest`  -  `Site` and `Region` are the input geometry.

Nothing Minecraft-specific is imported: planning cannot read the world or depend on client state.

---

## 3. Class Declaration

```java
public final class LvcCapturePlanner
{
```

`final` with only static members and a private constructor: a non-instantiable utility that callers use as a namespace, not an object.

---

## 4. Constructor

```java
private LvcCapturePlanner()
```

Empty private constructor that prevents instantiation. There is no configuration and no cached state to initialize; all behavior lives in the static methods.

---

## 5. `planSite()` (Site)

```java
public static Map<LvcChunkCoordinate, BitSet> planSite(LvcManifest.Site site)
```

Delegates directly to `planSite(site, LvcChunk.DEFAULT_SIZE, LvcChunk.DEFAULT_SIZE, LvcChunk.DEFAULT_SIZE)`, so every production plan uses 16×16×16 chunks even if the manifest declares a different `content.chunkSize`. Keeping the default here means callers cannot accidentally mix chunk sizes within one pipeline. There is no null check before the delegation: a `null` site fails when the callee dereferences `site.regions()`.

---

## 6. `planSite()` (Site, int, int, int)

```java
public static Map<LvcChunkCoordinate, BitSet> planSite(LvcManifest.Site site, int sizeX, int sizeY, int sizeZ)
```

Creates a `TreeMap<LvcChunkCoordinate, BitSet>` and computes `volume = sizeX * sizeY * sizeZ`. For each region it reads `min()` and `size()` through `LvcIntPosition.fromList`, computes the inclusive maximum per axis as `min + size - 1`, and derives `minChunk`/`maxChunk` with `Math.floorDiv` for each axis. It then iterates the inclusive chunk box, obtains or creates a `BitSet(volume)` with `computeIfAbsent`, and calls `setIntersectionBits` for that region and chunk, which sets only the bits inside the region.

Because all regions write into the same map, a chunk touched by several regions keeps a single union mask. The method ends with `Map.copyOf(masks)`: the returned map is immutable and its iteration order is not specified (the `TreeMap` order is not preserved by contract), while the `BitSet` values remain mutable and are owned by the caller. A volume that overflows to a negative `int` fails in `new BitSet` with `NegativeArraySizeException`, a zero chunk dimension fails in `Math.floorDiv` with `ArithmeticException`, and a region vector that is not exactly three elements fails in `LvcIntPosition.fromList` with `IllegalArgumentException`.

---

## 7. `index()`

```java
public static int index(int x, int y, int z, int sizeX, int sizeY)
```

Returns `x + sizeX * (y + sizeY * z)`, the canonical chunk-local bit index: X varies fastest, then Y, then Z. This is the ordering contract that lets `LvcCaptureSession` append block states in ascending mask-index order and hand the list to `LvcChunk.fromTrackedContent`, where list position becomes the tracked ordinal. The formula is duplicated nowhere: `LvcMinecraftWorldReader`, `LvcServuxWorldReader` (twice), and `LvcSemanticSchematicBuilder` call this method, while `LvcTrackedBlockCursor` and `LvcSemanticScanMismatchSampler` use its inverse `projectPosition`. It performs no validation, so an out-of-range local coordinate aliases a different position rather than throwing.

---

## 8. `projectPosition()`

```java
public static LvcIntPosition projectPosition(LvcChunkCoordinate coordinate, int localIndex, int sizeX, int sizeY, int sizeZ)
```

Decomposes `localIndex` with `% sizeX`, `(localIndex / sizeX) % sizeY`, and `localIndex / (sizeX * sizeY)`, then returns `(coordinate.x() * sizeX + localX, coordinate.y() * sizeY + localY, coordinate.z() * sizeZ + localZ)`. This is the inverse of `index` on valid indices and is the conversion `LvcTrackedBlockCursor.positions` uses before adding the site origin. The index is not range-checked: a value at or beyond the chunk volume yields a Z coordinate outside the cell, and a negative value yields a negative local X, both of which are passed through silently. Division by zero occurs when `sizeX` or `sizeY` is zero, surfacing as `ArithmeticException`.

---

## 9. `setIntersectionBits()`

```java
private static void setIntersectionBits(BitSet mask, LvcIntPosition regionMin, int regionMaxX, int regionMaxY, int regionMaxZ,
                                            LvcChunkCoordinate coordinate, int sizeX, int sizeY, int sizeZ)
```

Computes the chunk's minimum corner as `coordinate * size` per axis, then clamps the region box against the chunk cell: `min = max(regionMin, chunkMin)` and `max = min(regionMax, chunkMin + size - 1)`. It walks the resulting box with Z outermost, then Y, then X innermost, converts each block to chunk-local coordinates by subtracting the chunk minimum, and sets the bit returned by `index(...)`; because X is the fastest axis, the bits end up set in ascending index order. The mask is mutated in place and is expected to have been allocated with the chunk volume; the method returns nothing and performs no capacity check.
