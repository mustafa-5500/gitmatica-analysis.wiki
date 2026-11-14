# VerifierRenderFilter

> **Software Detailed Documentation:** [VerifierRenderFilter_SDD.md](./VerifierRenderFilter_SDD.md)  
> **Source File:** [VerifierRenderFilter.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierRenderFilter.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [inactive](#inactive)
- [active](#active)
- [includes](#includes)
- [See Also](#see-also)


## Usage

`VerifierRenderFilter` is an immutable snapshot of the verifier mismatch positions Gitmatica wants Litematica to render through blocks, grouped by `MismatchType` and stamped with a revision. [`GitmaticaVerifierState`](./GitmaticaVerifierState.md) builds snapshots with the static factories and publishes them through [`GitmaticaVerifier`](./GitmaticaVerifier.md)'s `gitmatica$setRenderThroughMismatchFilter` and `gitmatica$clearRenderThroughMismatchFilter` methods. The record exposes its components through the implicit accessors `revision()`, `active()`, and `positions()`; `MixinWorldRendererSchematic` reads `active()`, and `GitmaticaVerifierState.sortedRenderFilterPositions` walks `positions()` to build its distance-sorted marker list. The factories copy the input into unmodifiable collections, so callers should treat them as the supported construction path; the canonical constructor is public and performs no copying.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierRenderFilter.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `revision` (`long`)  -  Opaque generation stamp supplied by the caller; [`GitmaticaVerifierState`](./GitmaticaVerifierState.md) increments it by one on each effective filter change, and the filter itself neither validates nor uses it for matching.
- `active` (`boolean`)  -  Whether the filter restricts rendering; `false` means every mismatch is included and `positions` is empty, as produced by `inactive`.
- `positions` (`Map<MismatchType, Set<BlockPos>>`)  -  Unmodifiable snapshot mapping each mismatch category to the immutable `BlockPos` values selected for it; only categories with at least one entry appear in the map.

---

## inactive

### Signature
```java
public static VerifierRenderFilter inactive(long revision)
```

### Description
Creates the pass-through snapshot used when no render-through filter is set: `active` is `false`, `positions` is `Map.of()`, and `revision` is stored unchanged. [`GitmaticaVerifierState`](./GitmaticaVerifierState.md)'s `clearRenderFilter` uses it with a bumped revision, and `includes` then accepts every type/position pair.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `revision` | `long` | Generation stamp to carry into the inactive snapshot; any value is accepted. |

### Returns
A new inactive `VerifierRenderFilter`.

---

## active

### Signature
```java
public static VerifierRenderFilter active(long revision, Collection<MismatchRenderPos> positions)
```

### Description
Groups the supplied mismatches by `MismatchRenderPos.type()` in an `EnumMap`, normalizes each position with `immutable()`, and deduplicates within a category in a `HashSet`, so repeated entries for the same type and coordinates collapse to one. Each set is then replaced with `Set.copyOf` and the map with `Map.copyOf`, making the result unmodifiable, and the record is returned with `active` set to `true`. An empty input still yields an active filter, whose empty map makes `includes` reject everything. The same position may appear under several categories because each category is a separate set; a null input or null element fails with `NullPointerException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `revision` | `long` | Generation stamp for the new snapshot; any value is accepted. |
| `positions` | `Collection<MismatchRenderPos>` | Mismatches selected for render-through; read once, not retained, and not modified. |

### Returns
A new active `VerifierRenderFilter` whose map and sets are unmodifiable copies.

---

## includes

### Signature
```java
public boolean includes(MismatchType type, BlockPos position)
```

### Description
Answers whether a mismatch of `type` at `position` survives the filter: an inactive filter accepts everything, while an active filter accepts only exact `BlockPos` matches recorded under that `MismatchType`, using coordinate equality rather than distance. A category missing from an active map is rejected, so an active filter with an empty map includes nothing. The render path itself reads `active()` and `positions()`; this query is for callers that need a per-position decision.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `MismatchType` | Mismatch category to test; categories absent from an active snapshot are rejected. |
| `position` | `BlockPos` | Block position to test; it must equal a recorded immutable position exactly. |

### Returns
`boolean`  -  `true` when the filter is inactive or the pair is present, otherwise `false`.

---

## See Also

- **Software Detailed Design:** [VerifierRenderFilter_SDD.md](./VerifierRenderFilter_SDD.md)
