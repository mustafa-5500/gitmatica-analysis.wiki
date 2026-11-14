# LvcContentFormat — Software Detailed Design

> **API Documentation:** [LvcContentFormat.md](./LvcContentFormat.md)  
> **Source File:** [LvcContentFormat.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/model/LvcContentFormat.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `defaultHashIndexPath()`](#6-defaulthashindexpath)


## Usage

Storage code references the constants statically when writing chunk objects and hash indexes, and repository setup calls `defaultHashIndexPath` to locate a site's index. `LvcChunkStore` aliases `HASH_ALGORITHM` for object ids and on-disk object directories, `LvcHashIndexCodec` aliases all three hash-index constants and delegates its `defaultIndexPath`, while `LvcManifest.Content.defaultContent()` and `LvcManifest.Site` validation compare decoded values against them. The class has no lifecycle, no mutable state and no thread affinity.

---

## 1. Overview

`LvcContentFormat` centralizes the repository content-format identifiers so that chunk/index writers and readers always agree on format tags and file locations. It also owns the single site-id validation rule used to build index file names, keeping path construction and validation in one place. The constants also name the content format recorded in the manifest: `LvcManifest.Content.defaultContent()` builds its descriptor from `CHUNK_FORMAT`, `HASH_INDEX_FORMAT` and `HASH_ALGORITHM`, and `LvcManifest.Content.validate()` compares decoded values against them. The binary containers themselves use their own magic headers (`LvcChunkCodec` and `LvcHashIndexCodec`), so these tags are format bookkeeping and diagnostics data rather than bytes written into every object.

The class does not read or write files itself; it only supplies names and one pure path-building function. That keeps the model package free of I/O and lets `LvcManifest` validate hash-index paths without depending on storage classes. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcContentFormat.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/model/LvcContentFormat.java
skinparam packageStyle rectangle

rectangle "LvcContentFormat.java" <<FileLevel>> as file_LvcContentFormat {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcContentFormat {
    component "LvcContentFormat.java::<b>LvcContentFormat()</b>" <<FunctionLevel>> as m_1
    component "LvcContentFormat.java::<b>defaultHashIndexPath()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "matches()" as ext_1

m_2 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcContentFormat_decomposition_light.puml) · [dark theme](LvcContentFormat_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.model;
```

```java
import java.util.Objects;
```

- `java.util.Objects`  -  `requireNonNull` guard in `defaultHashIndexPath`.

The class is deliberately dependency-free so codecs and manifest code can reference it without pulling in storage, Minecraft or JGit classes.

---

## 3. Class Declaration

```java
public final class LvcContentFormat
{
```

`public final` plus a private constructor: a pure constant holder with no extension point and no instances.

---

## 4. Instance Fields

```java
public static final String CHUNK_FORMAT;
public static final String HASH_INDEX_FORMAT;
public static final String HASH_ALGORITHM;
public static final String HASH_INDEX_DIRECTORY;
public static final String HASH_INDEX_EXTENSION;
```

| Field | Type | Description |
|-------|------|-------------|
| `CHUNK_FORMAT` | `String` | Chunk object format tag (`"lvcchunk-raw-v1"`); mirrored by `LvcManifest.CHUNK_FORMAT`. |
| `HASH_INDEX_FORMAT` | `String` | Hash-index format tag (`"lvchash-index-raw-v1"`); aliased by `LvcHashIndexCodec.FORMAT`. |
| `HASH_ALGORITHM` | `String` | Digest name (`"sha256"`), also the object-id prefix and object directory name. |
| `HASH_INDEX_DIRECTORY` | `String` | Directory (`"indexes"`) containing hash indexes; aliased by `LvcHashIndexCodec.INDEXES_DIRECTORY`. |
| `HASH_INDEX_EXTENSION` | `String` | Index file extension (`".lvcidx"`), required by `LvcManifest.normalizeHashIndexPath`. |

---

## 5. Constructor

```java
private LvcContentFormat()
```

Empty private constructor that makes the utility class non-instantiable. It performs no work and exists only to suppress the implicit public constructor.

---

## 6. `defaultHashIndexPath()`

```java
public static String defaultHashIndexPath(String siteId)
```

Null-checks the id with `Objects.requireNonNull(siteId, "siteId")`, trims it, and validates the trimmed value against `[A-Za-z0-9._-]+`; a mismatch throws `IllegalArgumentException` with the original (untrimmed) id in the message. It then concatenates `HASH_INDEX_DIRECTORY + "/" + cleanSiteId + HASH_INDEX_EXTENSION`, producing `indexes/<id>.lvcidx` with forward slashes on every platform. The result is derived from the same constants that `LvcHashIndexCodec` writes with, and `LvcManifest.Site` uses it whenever a site does not carry an explicit `hash_index`, after which `normalizeHashIndexPath` re-validates the composed path.
