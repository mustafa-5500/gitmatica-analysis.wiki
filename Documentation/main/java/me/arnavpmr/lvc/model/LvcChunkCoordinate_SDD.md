# LvcChunkCoordinate — Software Detailed Design

> **API Documentation:** [LvcChunkCoordinate.md](./LvcChunkCoordinate.md)  
> **Source File:** [LvcChunkCoordinate.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/model/LvcChunkCoordinate.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `parse()`](#5-parse)
- [6. `key()`](#6-key)
- [7. `compareTo()`](#7-compareto)


## Usage

Chunk coordinates are produced by `LvcCapturePlanner` while expanding site regions into chunks, used as map keys during capture (`LvcCaptureSession` stores each result under `coordinate.key()`), and re-parsed by hash-index, restore, checkout and schematic code when a chunk key arrives as a string. The record is a short-lived value with no lifecycle beyond construction and comparison, and it is created and consumed on whichever task thread is doing the repository work, so it must stay immutable and free of shared state.

---

## 1. Overview

`LvcChunkCoordinate` is the identity of a sub-chunk inside a site. Two representations coexist: the record itself, used when code needs coordinates as numbers (planning, projection, hash-index delta encoding), and its `"x,y,z"` string form, used wherever chunk keys are stored in `Map<String, String>` collections or passed through APIs that predate the record. `parse` and `key` are exact inverses for values within the `int` range, and validation of malformed keys is concentrated in `parse` so that manifest and hash-index decoding report one consistent error.

The type deliberately does no range validation: chunk coordinates may be negative because a site's origin can be anywhere and `LvcCapturePlanner` uses `Math.floorDiv` when converting block bounds. Its `Comparable` ordering (X, then Y, then Z) is what makes `TreeMap` iteration deterministic, which in turn stabilizes the hash-index binary layout and capture result ordering. Equality and hashing come from the record itself and agree with the ordering.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChunkCoordinate.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/model/LvcChunkCoordinate.java
skinparam packageStyle rectangle

rectangle "LvcChunkCoordinate.java" <<FileLevel>> as file_LvcChunkCoordinate {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcChunkCoordinate {
    component "LvcChunkCoordinate.java::<b>compareTo()</b>" <<FunctionLevel>> as m_1
    component "LvcChunkCoordinate.java::<b>key()</b>" <<FunctionLevel>> as m_2
    component "LvcChunkCoordinate.java::<b>parse()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "compare()" as ext_1

m_1 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcChunkCoordinate_decomposition_light.puml) · [dark theme](LvcChunkCoordinate_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.model;
```

```java
import java.util.Objects;
```

- `java.util.Objects`  -  null guard on the `key` argument in `parse`.

The record has no other dependencies, so it can be used by storage codecs without pulling in game or JGit classes.

---

## 3. Class Declaration

```java
public record LvcChunkCoordinate(int x, int y, int z) implements Comparable<LvcChunkCoordinate>
{
```

A `public` record implementing `Comparable<LvcChunkCoordinate>`. The interface is what allows the type to be a `TreeMap` key and to be sorted by `LvcHashIndexCodec`; the record form supplies final components, accessors, `equals`, `hashCode` and `toString` without any explicit field or constructor declarations.

---

## 4. Instance Fields

```java
private final int x;
private final int y;
private final int z;
```

| Field | Type | Description |
|-------|------|-------------|
| `x` | `int` | Chunk-space X; any integer, negative allowed. |
| `y` | `int` | Chunk-space Y; any integer, negative allowed. |
| `z` | `int` | Chunk-space Z; any integer, negative allowed. |

The three fields are the private final fields generated for the record components; their accessors `x()`, `y()` and `z()` are implicit.

---

## 5. `parse()`

```java
public static LvcChunkCoordinate parse(String key)
```

Null-checks `key` with `Objects.requireNonNull(key, "key")`, then calls `key.split(",", -1)` with a negative limit so that trailing empty segments are kept and produce a parse failure instead of being silently dropped. A part count other than three throws `IllegalArgumentException` with the offending key appended; four or more parts therefore fail on count, while `1,2,` fails on the empty third part. `Integer.parseInt` is then applied to each part without trimming, and its `NumberFormatException` is wrapped in an `IllegalArgumentException` carrying the original cause, so callers see one exception type for every malformed key. The method is the single entry point for converting stored chunk keys back into coordinates.

---

## 6. `key()`

```java
public String key()
```

Builds the canonical string with plain concatenation (`x + "," + y + "," + z`), which matches the format `parse` expects. It is called when capture records a chunk result, when `LvcHashIndexCodec` decodes binary entries into the `Map<String, String>` views used by the manifest, and by diagnostics that need to identify a chunk. Because the record is immutable the string always reflects the same coordinates, so it is safe to cache by callers if they choose to.

---

## 7. `compareTo()`

```java
public int compareTo(LvcChunkCoordinate other)
```

Compares `x` first, then `y`, then `z`, returning the first non-zero result and zero when all three match. Each comparison uses `Integer.compare`, so the ordering is total and consistent with `equals` — a requirement for correct `TreeMap` behaviour, which both the planner's chunk map and the hash index's `sortRefs` depend on. No null check is performed; a null argument fails with `NullPointerException` when `other.x` is read.
