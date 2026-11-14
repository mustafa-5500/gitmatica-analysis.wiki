# LvcProjectPositions — Software Detailed Design

> **API Documentation:** [LvcProjectPositions.md](./LvcProjectPositions.md)  
> **Source File:** [LvcProjectPositions.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/project/LvcProjectPositions.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `blockPosToArray()`](#5-blockpostoarray)
- [6. `blockPosToList()`](#6-blockpostolist)
- [7. `blockPosFromList()`](#7-blockposfromlist)
- [8. `readBlockPosArray()`](#8-readblockposarray)


## Usage

The utility is used whenever project-package code crosses a position boundary: `LvcTrackingOverlayService` converts placement origins with `blockPosFromList`, `LvcRemoteServerApplyTask` and `LvcCapturePublishCommitFlow` rebuild region and site origins from manifest lists, and `LvcProjectSelectionStorage` writes region bounds with `blockPosToList`. All conversions are pure and allocation-only, so they may be called from any thread; they neither read nor write files and hold no caches.

---

## 1. Overview

The LVC data model stores positions as three-integer lists because those lists serialize cleanly into the manifest JSON, while most runtime APIs work with Minecraft's immutable `BlockPos`. `LvcProjectPositions` is the thin conversion layer between the two, plus a Gson array variant for JSON payloads that carry raw coordinate arrays.

The invariants are deliberately narrow: a position is exactly three integers in X, Y, Z order, and the list form is immutable. `blockPosFromList` enforces the length and rejects null, while `readBlockPosArray` treats any structural mismatch (missing member, non-array value, wrong length) as "absent" by returning `null`, leaving element-type errors to Gson. The class performs no range checks - `BlockPos` stores whatever ints it is given - so world-height or chunk-bound checks remain the responsibility of the capture and apply code.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectPositions.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/project/LvcProjectPositions.java
skinparam packageStyle rectangle

rectangle "LvcProjectPositions.java" <<FileLevel>> as file_LvcProjectPositions {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectPositions {
    component "LvcProjectPositions.java::<b>LvcProjectPositions()</b>" <<FunctionLevel>> as m_1
    component "LvcProjectPositions.java::<b>blockPosFromList()</b>" <<FunctionLevel>> as m_2
    component "LvcProjectPositions.java::<b>blockPosToArray()</b>" <<FunctionLevel>> as m_3
    component "LvcProjectPositions.java::<b>blockPosToList()</b>" <<FunctionLevel>> as m_4
    component "LvcProjectPositions.java::<b>readBlockPosArray()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "of()" as ext_1

m_4 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcProjectPositions_decomposition_light.puml) · [dark theme](LvcProjectPositions_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.project;
```

```java
import java.util.List;
import javax.annotation.Nullable;
import com.google.gson.JsonArray;
import com.google.gson.JsonObject;
import net.minecraft.core.BlockPos;
```

- `java.util.List`  -  the three-integer manifest representation.
- `javax.annotation.Nullable`  -  documents that `readBlockPosArray` may return `null`.
- `com.google.gson.JsonArray`, `com.google.gson.JsonObject`  -  JSON array encoding and keyed decoding.
- `net.minecraft.core.BlockPos`  -  the runtime position type converted to and from.

---

## 3. Class Declaration

```java
public final class LvcProjectPositions
{
```

`final` with a private constructor: a stateless conversion helper.

---

## 4. Constructor

```java
private LvcProjectPositions()
```

Private no-op constructor; the class has no instance state and is only used through its static methods.

---

## 5. `blockPosToArray()`

```java
public static JsonArray blockPosToArray(BlockPos pos)
```

Allocates a `JsonArray` and calls `add` with `getX()`, `getY()` and `getZ()` in order, producing JSON integers rather than strings. The result is mutable and independent of the source position; there is no null guard, so a null argument fails on the first accessor call.

---

## 6. `blockPosToList()`

```java
public static List<Integer> blockPosToList(BlockPos pos)
```

Wraps the three coordinates in `List.of`, whose iteration order is X, Y, Z and whose result rejects mutation and null elements. This is the exact representation consumed by `LvcManifest.Region` and `LvcSitePlacement`, so the method is the canonical way to persist a position into those records.

---

## 7. `blockPosFromList()`

```java
public static BlockPos blockPosFromList(List<Integer> values)
```

Checks `values == null || values.size() != 3` first and throws `IllegalArgumentException("LVC position must contain three coordinates")` for both cases, then constructs `new BlockPos(values.get(0), values.get(1), values.get(2))`. Auto-unboxing means a null element throws `NullPointerException`; values outside the world height or any other expected range are not checked and are stored as-is.

---

## 8. `readBlockPosArray()`

```java
@Nullable
public static BlockPos readBlockPosArray(JsonObject obj, String key)
```

Uses `obj.has(key)` and `isJsonArray()` to reject a missing or non-array member, then checks `arr.size() == 3`; each of those paths returns `null`. On a well-shaped array it reads the elements with `getAsInt()`, so a JSON null, object or non-numeric primitive throws Gson's `UnsupportedOperationException` or `NumberFormatException` rather than yielding `null`; the method provides no catch for those. `obj` is dereferenced without a null check.
