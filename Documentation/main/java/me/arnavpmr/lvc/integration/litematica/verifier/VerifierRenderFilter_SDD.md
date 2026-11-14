# VerifierRenderFilter — Software Detailed Design

> **API Documentation:** [VerifierRenderFilter.md](./VerifierRenderFilter.md)  
> **Source File:** [VerifierRenderFilter.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierRenderFilter.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `inactive()`](#5-inactive)
- [6. `active()`](#6-active)
- [7. `includes()`](#7-includes)


## Usage

`VerifierRenderFilter` is produced by [`GitmaticaVerifierState`](./GitmaticaVerifierState.md) from the `setRenderFilter` and `clearRenderFilter` methods when the change viewer applies or clears a mismatch-category filter, and it is read by `MixinWorldRendererSchematic` through [`GitmaticaVerifier`](./GitmaticaVerifier.md)'s `gitmatica$getRenderThroughMismatchFilter()` accessor. The state replaces the snapshot instead of mutating an existing one, and its `synchronized` mutation methods serialize filter changes while the unsynchronized `renderFilter()` accessor hands out the current immutable value. The value is short-lived and replaced on each effective filter change, with the revision carried forward as a generation stamp.

---

## 1. Overview

`VerifierRenderFilter` decouples Gitmatica's verifier bookkeeping from Litematica's rendering path. The verifier state owns mutable mismatch maps that change constantly during verification, but the renderer only needs a stable answer to two questions: whether a render-through filter is active and which `(MismatchType, BlockPos)` pairs it contains. This record packages that answer as one immutable value so the mixin boundary can expose a single getter instead of the state object's mutable collections.

The value has three parts: `revision` for change detection, `active` as the pass-through switch, and the category-to-position map. The factories are the supported construction path because they defensively copy the input; the canonical constructor is public and does not copy, so a directly constructed record can expose a caller's mutable map and can violate the implicit `active == false` implies empty `positions` invariant. Copying also normalizes positions with `BlockPos.immutable()`, which keeps set membership stable when Litematica reuses mutable position objects. The generated `equals` includes `revision`, so content-equal snapshots with different revisions are not equal; `GitmaticaVerifierState` compares `positions()` explicitly when deciding whether a filter actually changed.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierRenderFilter.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierRenderFilter.java
skinparam packageStyle rectangle

rectangle "VerifierRenderFilter.java" <<FileLevel>> as file_VerifierRenderFilter {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_VerifierRenderFilter {
    component "VerifierRenderFilter.java::<b>VerifierRenderFilter()</b>" <<FunctionLevel>> as m_1
    component "VerifierRenderFilter.java::<b>active()</b>" <<FunctionLevel>> as m_2
    component "VerifierRenderFilter.java::<b>inactive()</b>" <<FunctionLevel>> as m_3
    component "VerifierRenderFilter.java::<b>includes()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "contains()" as ext_4
cloud "of()" as ext_1
cloud "pos()" as ext_3
cloud "type()" as ext_2

m_1 <--> m_3
m_1 <--> m_1
m_1 --> ext_1
m_1 <--> m_2
m_1 --> ext_2
m_1 --> ext_3
m_1 <--> m_4
m_1 --> ext_4
m_2 --> ext_2
m_2 --> ext_3
m_2 <--> m_1
m_3 <--> m_1
m_3 --> ext_1
m_4 --> ext_1
m_4 --> ext_4
@enduml
```

PlantUML sources: [light theme](VerifierRenderFilter_decomposition_light.puml) · [dark theme](VerifierRenderFilter_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.verifier;
```

```java
import java.util.Collection;
import java.util.EnumMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;

import net.minecraft.core.BlockPos;

import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchRenderPos;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchType;
```

- `java.util.Collection`, `Map`, `Set`  -  the factory input and the published snapshot types.
- `java.util.EnumMap`, `HashSet`  -  the temporary grouping structure used while building an active filter.
- `net.minecraft.core.BlockPos`  -  the position key stored in each category set.
- `SchematicVerifier.MismatchRenderPos` and `SchematicVerifier.MismatchType`  -  Litematica's mismatch entry and category types, which are the filter's input and lookup keys.

---

## 3. Class Declaration

```java
public record VerifierRenderFilter(
        long revision,
        boolean active,
        Map<MismatchType, Set<BlockPos>> positions)
{
```

A `record` with three components, so it is implicitly final, has a public canonical constructor, and derives `equals`, `hashCode`, and `toString` from all components. There is no explicit canonical constructor, so no validation runs on `revision` or on the contents of `positions` when the record is constructed directly.

---

## 4. Instance Fields

```java
long revision;
boolean active;
Map<MismatchType, Set<BlockPos>> positions;
```

The components compile to private final fields with public accessors `revision()`, `active()`, and `positions()`; the record declares no other instance state.

| Field | Type | Description |
|-------|------|-------------|
| `revision` | `long` | Caller-supplied generation stamp, incremented by `GitmaticaVerifierState` on each effective change; never interpreted by the record. |
| `active` | `boolean` | Filter switch; `false` marks a pass-through snapshot, while `true` restricts rendering to `positions`. |
| `positions` | `Map<MismatchType, Set<BlockPos>>` | Category-to-position lookup; unmodifiable only when built through `active` or `inactive`, empty for inactive snapshots. |

---

## 5. `inactive()`

```java
public static VerifierRenderFilter inactive(long revision)
```

Returns `new VerifierRenderFilter(revision, false, Map.of())`, the pass-through state in which `includes` short-circuits to `true` for every query. `GitmaticaVerifierState.clearRenderFilter` calls it with `revision + 1` when the filter is active, and `GitmaticaVerifierState.clear` calls it with the same bump after resetting its mismatch maps; no copying or validation is needed because `Map.of()` is already immutable.

---

## 6. `active()`

```java
public static VerifierRenderFilter active(long revision, Collection<MismatchRenderPos> positions)
```

Builds an `EnumMap<MismatchType, Set<BlockPos>>` and, for each `MismatchRenderPos`, appends `pos().immutable()` to the set for `type()`, creating a `HashSet` on first use. It then replaces every set with `Set.copyOf` and wraps the map with `Map.copyOf`, yielding an unmodifiable snapshot with `active` set to `true`. The method reads the input once and never retains it, but it does not guard against null: a null collection fails at the first iteration and a null element fails when `type()` is called. An empty collection produces an active filter with an empty map, which is a valid but fully restrictive state.

---

## 7. `includes()`

```java
public boolean includes(MismatchType type, BlockPos position)
```

Implements the filter query as `!this.active || this.positions.getOrDefault(type, Set.of()).contains(position)`. When the filter is inactive the right side is not evaluated at all, so every mismatch is included and the map contents are irrelevant. When it is active, a category that was not in the source collection resolves to `Set.of()` and therefore rejects the position, matching by `BlockPos` coordinate equality rather than by proximity. The query is read-only and safe to call from any thread on a factory-built snapshot.
