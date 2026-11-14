# LvcSpatialDiffGroups

> **Software Detailed Documentation:** [LvcSpatialDiffGroups_SDD.md](./LvcSpatialDiffGroups_SDD.md)  
> **Source File:** [LvcSpatialDiffGroups.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/diff/LvcSpatialDiffGroups.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSpatialDiffGroups (Constructor)](#lvcspatialdiffgroups-constructor)
- [build](#build)
- [connectedComponents](#connectedcomponents)
- [emptyEntries](#emptyentries)
- [Kind (Enum)](#kind-enum)
- [PositionedChange (Record)](#positionedchange-record)
- [Group (Record)](#group-record)
- [entries](#entries)
- [allEntries](#allentries)
- [allEntries (Predicate<Kind>)](#allentries-predicatekind)
- [See Also](#see-also)


## Usage

`LvcSpatialDiffGroups` is the generic spatial-grouping stage shared by the change viewer and its tests: it turns a flat list of positioned changes into face-connected clusters, each carrying an anchor and per-[`Kind`](#kind-enum) payload lists. [`LvcVerifierDiffGroups.build`](./LvcVerifierDiffGroups.md) calls it with verifier mismatches, and [`GuiLvcChangeViewer`](../gui/GuiLvcChangeViewer.md) renders the resulting `Group` objects as collapsible sections keyed by `anchor()`. The class is stateless and never instantiated; `build` and the nested record types are public so other packages can create `PositionedChange` inputs and read groups, while `connectedComponents` stays package-private.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSpatialDiffGroups.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/diff/LvcSpatialDiffGroups.java
skinparam packageStyle rectangle

rectangle "LvcSpatialDiffGroups.java" <<FileLevel>> as file_LvcSpatialDiffGroups {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSpatialDiffGroups {
    component "LvcSpatialDiffGroups.java::<b>LvcSpatialDiffGroups()</b>" <<FunctionLevel>> as m_1
    component "LvcSpatialDiffGroups.java::<b>allEntries()</b>" <<FunctionLevel>> as m_2
    component "LvcSpatialDiffGroups.java::<b>build()</b>" <<FunctionLevel>> as m_3
    component "LvcSpatialDiffGroups.java::<b>connectedComponents()</b>" <<FunctionLevel>> as m_4
    component "LvcSpatialDiffGroups.java::<b>emptyEntries()</b>" <<FunctionLevel>> as m_5
    component "LvcSpatialDiffGroups.java::<b>entries()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "kind()" as ext_3
cloud "of()" as ext_2
cloud "position()" as ext_1
cloud "put()" as ext_5
cloud "remove()" as ext_4

m_2 <--> m_6
m_3 --> ext_1
m_3 <--> m_4
m_3 <--> m_5
m_3 --> ext_2
m_3 --> ext_3
m_4 --> ext_4
m_5 --> ext_5
m_6 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcSpatialDiffGroups_decomposition_light.puml) · [dark theme](LvcSpatialDiffGroups_decomposition_dark.puml)

---

## Fields

- `NEIGHBORS` (`Direction[]`)  -  Cached `Direction.values()`: the six face directions, in enum order, used as the BFS adjacency set. The array is private and never written after class initialization.
- `POSITION_ORDER` (`Comparator<BlockPos>`)  -  Ascending X, then Y, then Z. It orders the BFS seeds, the positions inside every component, and therefore each group's anchor.

---

## LvcSpatialDiffGroups (Constructor)

### Signature
```java
private LvcSpatialDiffGroups()
```

### Description
Private no-op constructor that keeps this static grouping utility from being instantiated; all functionality is static.

### Parameters
None.

### Returns
`LvcSpatialDiffGroups` instance.

---

## build

### Signature
```java
public static <T> List<Group<T>> build(List<PositionedChange<T>> changes)
```

### Description
Buckets every change by its position in a `HashMap`, then calls `connectedComponents` on the distinct positions. For each component it creates an `EnumMap` with all `Kind` lists, walks the component's positions in `POSITION_ORDER`, appends each change's `value()` to the list of its `kind()`, and creates a `Group` anchored at the component's first (lowest) position. Several changes at one position share a group, and the returned list is ordered by anchor because components are discovered from sorted seeds.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `changes` | `List<PositionedChange<T>>` | Positioned payloads to group; may be empty. Elements and their positions must be non-null; the list is read once and not retained. |

### Returns
`List<Group<T>>`  -  immutable list of immutable groups, ordered by anchor.

---

## connectedComponents

### Signature
```java
static List<List<BlockPos>> connectedComponents(Set<BlockPos> positions)
```

### Description
Breadth-first search over the six face neighbours of each position. Seeds are visited in `POSITION_ORDER`, so components are discovered in ascending anchor order, and each component is sorted by the same order before being copied out. Neighbours are produced with `BlockPos.relative`, so only positions one block apart along a single axis connect; diagonals never do. The input set is copied into a local `HashSet` and is not modified; the returned outer and inner lists are unmodifiable.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `positions` | `Set<BlockPos>` | Distinct positions to split; may be empty. Must not be modified while the method runs. |

### Returns
`List<List<BlockPos>>`  -  components in ascending anchor order, each sorted by `POSITION_ORDER`.

---

## emptyEntries

### Signature
```java
private static <T> EnumMap<Kind, List<T>> emptyEntries()
```

### Description
Builds the mutable per-kind accumulator used by `build`, with a fresh `ArrayList` for every `Kind` constant so appends need no initialization check.

### Parameters
None.

### Returns
`EnumMap<Kind, List<T>>`  -  map with one empty list per kind.

---

## Kind (Enum)

### Signature
```java
public enum Kind
```

### Description
Subgroup classification shared by the verifier mapping and the change viewer. Declaration order is the concatenation order used by `Group.allEntries()` and the display order in the GUI, so it must stay stable. `LvcChangeEntry` maps each constant to its translation key and color, and `INVENTORIES_CHANGED` is the only kind that carries inventory-preview metadata.

### Parameters
None.

### Returns
`Kind`  -  the enum type; one constant per diff category.

| Constant | Meaning |
|----------|---------|
| `INVENTORIES_CHANGED` | Container inventory differences; kept one row per position. |
| `BLOCKS_ADDED` | Blocks present in the world but not in the schematic (Litematica `EXTRA`). |
| `BLOCKS_REMOVED` | Blocks present in the schematic but missing in the world (`MISSING`). |
| `BLOCKS_CHANGED` | A different block at the position (`WRONG_BLOCK`, `DIFF_BLOCK`, or a `WRONG_STATE` across two different blocks). |
| `BLOCKSTATE_CHANGED` | The same block with a different state (`WRONG_STATE`). |

---

## PositionedChange (Record)

### Signature
```java
public record PositionedChange<T>(BlockPos position, Kind kind, T value)
```

### Description
Input row of the grouping pipeline: one payload at one position, classified into one subgroup. The compact constructor stores `position.immutable()`, so a caller's mutable position cannot change after construction; `kind` must be non-null because `build` uses it to index the per-kind map, and `value` may be null.

| Component | Type | Description |
|-----------|------|-------------|
| `position` | `BlockPos` | Coordinate used for connectivity; stored as an immutable copy. |
| `kind` | `Kind` | Subgroup the payload belongs to; non-null. |
| `value` | `T` | Payload returned unchanged by `Group.entries`; may be null. |

---

## Group (Record)

### Signature
```java
public record Group<T>(BlockPos anchor, Map<Kind, List<T>> entries)
```

### Description
One connected cluster of changes. `anchor` is the cluster's lowest position and acts as the group's identity in the GUI, where expansion and selection state are keyed by it. The compact constructor stores `anchor.immutable()`, copies every kind's list with `List.copyOf`, fills kinds missing from the input with `List.of()`, and freezes the map with `Map.copyOf`, so a group is deeply immutable and safe to keep across screen rebuilds.

| Component | Type | Description |
|-----------|------|-------------|
| `anchor` | `BlockPos` | Lowest position of the cluster; immutable and unique per group. |
| `entries` | `Map<Kind, List<T>>` | Immutable map holding one immutable list per `Kind`. |

---

## entries

### Signature
```java
public List<T> entries(Kind kind)
```

### Description
Reads one subgroup from the frozen map via `getOrDefault(kind, List.of())`. The compact constructor stores a list for every `Kind`, so a non-null kind normally returns the stored list directly; the returned list is already immutable and is not copied.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `kind` | `Kind` | Subgroup to read; must be non-null. |

### Returns
`List<T>`  -  entries of that kind; never null.

---

## allEntries

### Signature
```java
public List<T> allEntries()
```

### Description
Concatenates every subgroup in `Kind` declaration order (`INVENTORIES_CHANGED`, `BLOCKS_ADDED`, `BLOCKS_REMOVED`, `BLOCKS_CHANGED`, `BLOCKSTATE_CHANGED`) by delegating to `allEntries(kind -> true)`. The result is a new mutable `ArrayList`; it is grouped by kind rather than globally sorted by position.

### Parameters
None.

### Returns
`List<T>`  -  all payloads of the group, grouped by kind.

---

## allEntries (Predicate<Kind>)

### Signature
```java
public List<T> allEntries(Predicate<Kind> kindFilter)
```

### Description
Calls the predicate once per `Kind` constant in declaration order and appends the entries of each accepted subgroup to a fresh `ArrayList`. A null predicate fails with `NullPointerException` on the first `test` call, and an exception thrown by the predicate propagates without returning a partial list.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `kindFilter` | `Predicate<Kind>` | Filter applied to each kind; must be non-null and side-effect free. |

### Returns
`List<T>`  -  new mutable list of the accepted subgroups' payloads.

---

## See Also

- **Software Detailed Design:** [LvcSpatialDiffGroups_SDD.md](./LvcSpatialDiffGroups_SDD.md)
