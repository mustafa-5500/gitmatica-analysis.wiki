# LvcIntPosition — Software Detailed Design

> **API Documentation:** [LvcIntPosition.md](./LvcIntPosition.md)  
> **Source File:** [LvcIntPosition.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/model/LvcIntPosition.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `offset()`](#5-offset)
- [6. `fromList()`](#6-fromlist)


## Usage

Instances are created wherever Gitmatica needs an integer coordinate but must not hold a Minecraft `BlockPos`: manifest region vectors are converted with `fromList`, chunk-local offsets are built with the canonical constructor, and world positions are derived with `offset`. The type has no lifecycle and no mutable state, so it needs no tick-thread affinity and no epoch guard; instances are cheap, short-lived values passed between capture, storage, diff, and restore code. Both methods are pure, so the only caller obligation is to supply coordinates that are already within the ranges validated by the manifest and placement models.

---

## 1. Overview

`LvcIntPosition` is the shared arithmetic type for the coordinate math that spans capture planning, semantic diffing, and world restore. It exists so the `capture`, `semantic`, and `task` packages can add positions, compare them, and key maps by them without allocating mutable `BlockPos` instances or leaking Minecraft types into the pure-data `model` package. A typical flow is: `LvcCapturePlanner.projectPosition` returns a project-relative position, the caller adds the site origin with `origin.offset(projectPos)`, and the resulting world position is handed to a world reader or restore engine.

The record enforces no invariants itself: any `int` triple can be constructed, and coordinate ranges and positivity live upstream in `LvcManifest.validateVector` and the `LvcSitePlacement` compact constructor, while `fromList` adds only an element-count check. Value semantics come from the record's generated `equals`, `hashCode`, and `toString`; the latter renders as `LvcIntPosition[x=1,y=2,z=3]` and appears in reader diagnostics and error text, so the component names are effectively part of the log format.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcIntPosition.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/model/LvcIntPosition.java
skinparam packageStyle rectangle

rectangle "LvcIntPosition.java" <<FileLevel>> as file_LvcIntPosition {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcIntPosition {
    component "LvcIntPosition.java::<b>LvcIntPosition()</b>" <<FunctionLevel>> as m_1
    component "LvcIntPosition.java::<b>fromList()</b>" <<FunctionLevel>> as m_2
    component "LvcIntPosition.java::<b>offset()</b>" <<FunctionLevel>> as m_3
  }
}

m_1 <--> m_3
m_1 <--> m_1
m_1 <--> m_2
m_2 <--> m_1
m_3 <--> m_1
@enduml
```

PlantUML sources: [light theme](LvcIntPosition_decomposition_light.puml) · [dark theme](LvcIntPosition_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.model;
```

```java
import java.util.List;
```

- `java.util.List`  -  the manifest-style coordinate vector consumed by `fromList`.

The record is deliberately dependency-free: it imports nothing from Minecraft, JGit, or the rest of Gitmatica, which keeps it usable in storage and capture code without dragging in game classes.

---

## 3. Class Declaration

```java
public record LvcIntPosition(int x, int y, int z)
{
```

A `record` with exactly three `int` components: immutable, final, publicly constructible, and with no interfaces or superclass beyond `java.lang.Record`. There is no explicit canonical constructor, so construction is the compiler-generated one and no validation runs on the coordinates.

---

## 4. Instance Fields

```java
int x;
int y;
int z;
```

The three record components compile to private final fields with public accessors `x()`, `y()`, and `z()`; the record has no other state.

| Field | Type | Description |
|-------|------|-------------|
| `x` | `int` | First coordinate (east/west). Set only through the canonical constructor; read through `x()`. |
| `y` | `int` | Second coordinate (vertical). Set only through the canonical constructor; read through `y()`. |
| `z` | `int` | Third coordinate (north/south). Set only through the canonical constructor; read through `z()`. |

---

## 5. `offset()`

```java
public LvcIntPosition offset(LvcIntPosition other)
```

Reads the three components of both operands and returns `new LvcIntPosition(this.x + other.x, this.y + other.y, this.z + other.z)`; nothing is mutated and no validation or range check is applied. This is the translation used to convert chunk-local or project-relative coordinates into world coordinates, for example in `LvcTrackedBlockCursor.positions`, `LvcMinecraftWorldReader`, `LvcSemanticRestoreEngine`, and `LvcServuxWorldReader.chunkPosFor`. The addition is ordinary two's-complement `int` arithmetic, so extreme coordinates wrap silently rather than throwing. `other` is dereferenced directly and is not null-checked, so a `null` argument surfaces as a `NullPointerException`.

---

## 6. `fromList()`

```java
public static LvcIntPosition fromList(List<Integer> values)
```

Rejects `null` and any list whose `size()` is not exactly `3` by throwing `IllegalArgumentException("LVC position must contain three coordinates")`, then returns a position built from `get(0)`, `get(1)`, and `get(2)` as `x`, `y`, and `z`. It is the bridge from the Gson-backed manifest and placement models, where vectors are `List<Integer>`: callers include `LvcCapturePlanner.planSite`, `LvcSiteWorkPlan.create`, `LvcSemanticWorldApplier`, `LvcSemanticCheckoutTask`, and `LvcTickFreezeScope`. The method does not inspect element values, so a `null` element fails with `NullPointerException` on unboxing, and range rules (region sizes must be positive, for example) remain the responsibility of `LvcManifest.validateVector`, which has already run when the manifest is loaded.
