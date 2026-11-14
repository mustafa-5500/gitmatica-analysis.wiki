# LvcTrackingOverlayDescriptor — Software Detailed Design

> **API Documentation:** [LvcTrackingOverlayDescriptor.md](./LvcTrackingOverlayDescriptor.md)  
> **Source File:** [LvcTrackingOverlayDescriptor.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayDescriptor.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `matches()`](#5-matches)
- [6. `matchesPlacement()`](#6-matchesplacement)
- [7. `cacheFilePath()`](#7-cachefilepath)
- [8. `cacheDirectory()`](#8-cachedirectory)
- [9. `pathsEqual()`](#9-pathsequal)


## Usage

[`LvcTrackingOverlayService`](LvcTrackingOverlayService.md) creates a descriptor each time it attaches an overlay, stores it inside a `LvcTrackingOverlayEntry` and writes it through [`LvcTrackingOverlayDescriptorStore`](LvcTrackingOverlayDescriptorStore.md); on the next load, reuse or verifier refresh it compares the live target against the stored record with `matches`, and it recognizes the corresponding Litematica placement with `matchesPlacement`. The record is immutable and thread-safe once constructed, but the service reads and writes it only on the client thread. It is package-private: the type never appears in public API signatures.

---

## 1. Overview

The descriptor is the serializable identity of one rendered tracking overlay. It exists so Gitmatica can answer two questions without rebuilding anything: "is the overlay that is already loaded the one this repository/commit wants?", and "which Litematica placement belongs to this repository?". The first question is `matches`, used by `descriptorMatchesTarget` during verifier refresh; the second is `matchesPlacement`, used by `trackingOverlayRevision` and `descriptorForExistingPlacement`.

Invariants: the stored `cacheFile` must live under `<repo>/.git/lvc-cache` for `matchesPlacement` to accept it; paths are compared after `toAbsolutePath().normalize()` so separators and relative segments cannot cause false mismatches; `revision` is advisory metadata (`"current"`/`"parent"`) and is intentionally excluded from both comparisons. The record has no compact constructor, so it performs no validation itself: every component is trusted from the caller or from JSON, and the helper methods tolerate a `null` `cacheFile` rather than failing at construction.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayDescriptor.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayDescriptor.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayDescriptor.java" <<FileLevel>> as file_LvcTrackingOverlayDescriptor {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayDescriptor {
    component "LvcTrackingOverlayDescriptor.java::<b>LvcTrackingOverlayDescriptor()</b>" <<FunctionLevel>> as m_1
    component "LvcTrackingOverlayDescriptor.java::<b>cacheDirectory()</b>" <<FunctionLevel>> as m_2
    component "LvcTrackingOverlayDescriptor.java::<b>cacheFilePath()</b>" <<FunctionLevel>> as m_3
    component "LvcTrackingOverlayDescriptor.java::<b>matches()</b>" <<FunctionLevel>> as m_4
    component "LvcTrackingOverlayDescriptor.java::<b>matchesPlacement()</b>" <<FunctionLevel>> as m_5
    component "LvcTrackingOverlayDescriptor.java::<b>pathsEqual()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "normalize()" as ext_2
cloud "of()" as ext_1
cloud "resolve()" as ext_3

m_1 <--> m_4
m_1 <--> m_3
m_1 <--> m_6
m_1 <--> m_5
m_1 <--> m_2
m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
m_2 --> ext_2
m_2 --> ext_3
m_3 --> ext_1
m_3 --> ext_2
m_4 <--> m_3
m_4 <--> m_6
m_5 <--> m_3
m_5 <--> m_2
m_5 <--> m_6
m_6 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayDescriptor_decomposition_light.puml) · [dark theme](LvcTrackingOverlayDescriptor_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.overlay;
```

```java
import java.nio.file.Path;
import java.util.Objects;
import javax.annotation.Nullable;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
```

- `java.nio.file.Path`  -  parsed cache path and its comparison.
- `java.util.Objects`  -  `Objects.equals` comparisons in `matches` and `matchesPlacement`.
- `javax.annotation.Nullable`  -  nullable `revision` component and `cacheFilePath` result.
- `fi.dy.masa.litematica.schematic.placement.SchematicPlacement`  -  the Litematica placement inspected by `matchesPlacement`.

---

## 3. Class Declaration

```java
record LvcTrackingOverlayDescriptor(String commitId, String siteId, String dimension,
                                    String cacheFile, String overlayName, @Nullable String revision)
{
```

A package-private record: the header declares the six components and the compiler generates the canonical constructor and one accessor per component. The only declared behaviour is the two `matches` predicates and the path helpers, so the type stays a plain data carrier that Gson can serialize and deserialize.

---

## 4. Instance Fields

```java
private final String commitId;
private final String siteId;
private final String dimension;
private final String cacheFile;
private final String overlayName;
@Nullable private final String revision;
```

| Field | Type | Description |
|-------|------|-------------|
| `commitId` | `String` | Commit the overlay content came from; `ObjectId.getName()` for HEAD, or the parent id for a parent-revision overlay. |
| `siteId` | `String` | Default manifest site id the overlay renders. |
| `dimension` | `String` | Dimension id of the placement at build time. |
| `cacheFile` | `String` | Absolute normalized cache path as text; the only component that can be absent in practice, since JSON may omit it. |
| `overlayName` | `String` | Litematica placement name, also used as the containment/identity check for the placement. |
| `revision` | `String` | `"current"` or `"parent"` from `LvcTrackingOverlayRevision.serializedName`, or `null`; not compared. |

---

## 5. `matches()`

```java
boolean matches(String commitId, String siteId, String dimension, Path cacheFile, String overlayName)
```

Parses the stored path with `cacheFilePath()` and returns `false` immediately when it is `null`. Otherwise it evaluates a single `&&` chain: `Objects.equals` on commit id, site id, dimension and overlay name, followed by `pathsEqual(cacheFile, descriptorCacheFile)`. The live `cacheFile` argument must be non-null because `pathsEqual` normalizes it; `commitId`, `siteId`, `dimension` and `overlayName` may be `null` and then simply fail equality. `revision` is ignored so that the same commit and cache file still match when only the revision marker differs. The caller is `LvcTrackingOverlayService.descriptorMatchesTarget`.

---

## 6. `matchesPlacement()`

```java
boolean matchesPlacement(Path repositoryDirectory, SchematicPlacement placement)
```

Returns `false` when the stored cache path is `null`; otherwise it requires three conditions: `descriptorCacheFile.startsWith(cacheDirectory(repositoryDirectory))`, `Objects.equals(this.overlayName, placement.getName())`, and `pathsEqual(descriptorCacheFile, placement.getSchematicFile())`. The containment test is component-wise on normalized absolute paths, so a descriptor whose cache file points outside the repository's `.git/lvc-cache` can never match. The method ignores `commitId`, `siteId`, `dimension` and `revision`, which makes it usable for answering "is this placement ours?" even after HEAD moved. Both arguments must be non-null.

---

## 7. `cacheFilePath()`

```java
@Nullable
Path cacheFilePath()
```

Returns `null` for a `null` `cacheFile`, otherwise `Path.of(cacheFile).toAbsolutePath().normalize()`. The normalized form is what the `startsWith` containment test in `matchesPlacement` and the service's protected-cache list rely on; `pathsEqual` normalizes again before comparing. An invalid path string propagates `InvalidPathException`; nothing in the record catches it.

---

## 8. `cacheDirectory()`

```java
private static Path cacheDirectory(Path repositoryDirectory)
```

Builds `<repo>/.git/lvc-cache` by normalizing the repository root, resolving `".git"`, then `LvcTrackingOverlayDescriptorStore.CACHE_DIRECTORY`, then normalizing again. Sharing the constant with the store keeps the boundary used by `matchesPlacement` and the directory used for the descriptor and schematic caches identical.

---

## 9. `pathsEqual()`

```java
private static boolean pathsEqual(Path expected, @Nullable Path actual)
```

Returns `false` for a `null` `actual`; otherwise compares `expected.toAbsolutePath().normalize()` with `actual.toAbsolutePath().normalize()` using `Path.equals`. `expected` is dereferenced without a null check, so callers must pass a non-null path. The helper does not resolve symlinks or `..` across links; it only removes redundant `.`/`..` segments lexically.
