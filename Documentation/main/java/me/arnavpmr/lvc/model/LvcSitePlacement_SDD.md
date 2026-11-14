# LvcSitePlacement — Software Detailed Design

> **API Documentation:** [LvcSitePlacement.md](./LvcSitePlacement.md)  
> **Source File:** [LvcSitePlacement.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/model/LvcSitePlacement.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)


## Usage

A placement is built when an operation resolves where the active site lives: `LvcProjectSelectionStorage.createSitePlacement` converts a Litematica selection origin, `LvcTrackingOverlayService` derives one at the current player position or from a cached overlay origin, and `LvcSiteWorkPlan` wraps it for a capture run. It is then read by the capture planners (which offset chunk-local positions to world positions), by the schematic builder and by the world appliers. Placements are transient — they are not stored in the manifest or committed — and they are expected to be validated by the caller against the current world dimension before use.

---

## 1. Overview

`LvcSitePlacement` is the bridge between a site's local coordinate space and a concrete world. Site coordinates are relative to the site's own origin, while capture, verification and checkout operate on absolute block positions; adding the placement origin performs the conversion, and the dimension id determines which world the operation may run against. The type therefore pairs two pieces of data that must always travel together: a dimension and an origin.

The record protects only basic structural invariants: the dimension is neither null nor blank, and the origin is exactly three non-null integers. It deliberately does not check that the dimension exists, that the origin is loaded, or that the site fits within world bounds; those checks belong to the callers that compare `placement.dimension()` with `LvcMinecraftWorldReader.dimensionId(level)` and to the capture readers, which fail with a user-facing error when a position cannot be read. `LvcSiteWorkPlan` converts the list origin into an `LvcIntPosition` for offsetting, and the overlay service converts it into a `BlockPos` for rendering.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSitePlacement.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/model/LvcSitePlacement.java
skinparam packageStyle rectangle

rectangle "LvcSitePlacement.java" <<FileLevel>> as file_LvcSitePlacement {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSitePlacement {
    component "LvcSitePlacement.java::<b>LvcSitePlacement()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcSitePlacement_decomposition_light.puml) · [dark theme](LvcSitePlacement_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.model;
```

```java
import java.util.List;
import java.util.Objects;
```

- `java.util.List`  -  type of the `origin` component.
- `java.util.Objects`  -  `requireNonNull` guard on `origin` before the defensive copy.

The record has no Minecraft dependency; callers convert to and from `BlockPos`/`LvcIntPosition` at the boundary.

---

## 3. Class Declaration

```java
public record LvcSitePlacement(String dimension, List<Integer> origin)
{
```

A `public` record with two components and no interfaces. It is implicitly final, its components are final and exposed through `dimension()` and `origin()`, and the compact constructor below is the only declared member.

---

## 4. Instance Fields

```java
private final String dimension;
private final List<Integer> origin;
```

| Field | Type | Description |
|-------|------|-------------|
| `dimension` | `String` | Dimension id of the world the site is placed in; non-blank, immutable. |
| `origin` | `List<Integer>` | Unmodifiable three-integer world-space origin; the constructor copies the caller's list. |

The two fields are the private final fields generated for the record components; their accessors are implicit.

---

## 5. Constructor

```java
public LvcSitePlacement
```

Compact canonical constructor with a fixed check order: it first rejects a null or blank `dimension` with `IllegalArgumentException("LVC site placement dimension must not be blank")`, then assigns `origin = List.copyOf(Objects.requireNonNull(origin, "origin"))`, then requires `origin.size() == 3` and finally scans the elements for nulls. Because `List.copyOf` already throws `NullPointerException` for a null element, that last loop can never fire; it stays as documentation of the invariant. The copy is unmodifiable, so the implicit accessor cannot be used to move the placement later — callers that need a new origin construct a new record.
