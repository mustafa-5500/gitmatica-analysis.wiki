# LvcVerifierDiffGroups

> **Software Detailed Documentation:** [LvcVerifierDiffGroups_SDD.md](./LvcVerifierDiffGroups_SDD.md)  
> **Source File:** [LvcVerifierDiffGroups.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/diff/LvcVerifierDiffGroups.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcVerifierDiffGroups (Constructor)](#lvcverifierdiffgroups-constructor)
- [build](#build)
- [positionedChange](#positionedchange)
- [aggregate](#aggregate)
- [emptyEntries](#emptyentries)
- [mismatchOverviewByKey](#mismatchoverviewbykey)
- [kindFor](#kindfor)
- [MismatchKey (Record)](#mismatchkey-record)
- [of](#of)
- [Entry (Record)](#entry-record)
- [PositionedMismatch (Record)](#positionedmismatch-record)
- [MismatchAggregate (class)](#mismatchaggregate-class)
- [MismatchAggregate (Constructor)](#mismatchaggregate-constructor)
- [addPosition](#addposition)
- [toEntry](#toentry)
- [See Also](#see-also)


## Usage

`LvcVerifierDiffGroups` turns Litematica's flat verifier mismatch maps into the grouped, sorted rows of the Gitmatica change viewer. [`GuiLvcChangeViewer`](../gui/GuiLvcChangeViewer.md) calls `build` on the client thread from `refreshSpatialGroups()` while rebuilding the screen, reading whatever verifier state Litematica currently holds. The class is never instantiated and holds no state: `build` snapshots both mismatch maps, classifies every row into a [`Kind`](./LvcSpatialDiffGroups.md), and delegates the spatial clustering to [`LvcSpatialDiffGroups.build`](./LvcSpatialDiffGroups.md). The one precondition is that the verifier carries the Gitmatica mixin; any other `SchematicVerifier` fails with `IllegalStateException` in `GitmaticaVerifiers.extension`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcVerifierDiffGroups.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/diff/LvcVerifierDiffGroups.java
skinparam packageStyle rectangle

rectangle "LvcVerifierDiffGroups.java" <<FileLevel>> as file_LvcVerifierDiffGroups {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcVerifierDiffGroups {
    component "LvcVerifierDiffGroups.java::<b>Entry()</b>" <<FunctionLevel>> as m_1
    component "LvcVerifierDiffGroups.java::<b>LvcVerifierDiffGroups()</b>" <<FunctionLevel>> as m_2
    component "LvcVerifierDiffGroups.java::<b>MismatchAggregate()</b>" <<FunctionLevel>> as m_3
    component "LvcVerifierDiffGroups.java::<b>MismatchKey()</b>" <<FunctionLevel>> as m_4
    component "LvcVerifierDiffGroups.java::<b>PositionedMismatch()</b>" <<FunctionLevel>> as m_5
    component "LvcVerifierDiffGroups.java::<b>addPosition()</b>" <<FunctionLevel>> as m_6
    component "LvcVerifierDiffGroups.java::<b>aggregate()</b>" <<FunctionLevel>> as m_7
    component "LvcVerifierDiffGroups.java::<b>build()</b>" <<FunctionLevel>> as m_8
    component "LvcVerifierDiffGroups.java::<b>emptyEntries()</b>" <<FunctionLevel>> as m_9
    component "LvcVerifierDiffGroups.java::<b>kindFor()</b>" <<FunctionLevel>> as m_10
    component "LvcVerifierDiffGroups.java::<b>mismatchOverviewByKey()</b>" <<FunctionLevel>> as m_11
    component "LvcVerifierDiffGroups.java::<b>of()</b>" <<FunctionLevel>> as m_12
    component "LvcVerifierDiffGroups.java::<b>positionedChange()</b>" <<FunctionLevel>> as m_13
    component "LvcVerifierDiffGroups.java::<b>toEntry()</b>" <<FunctionLevel>> as m_14
  }
}

cloud "compare()" as ext_5
cloud "copyWithCount()" as ext_12
cloud "count()" as ext_11
cloud "entries()" as ext_1
cloud "extension()" as ext_6
cloud "getBlockMismatchesByPosition()" as ext_7
cloud "getInventoryMismatchesByPosition()" as ext_8
cloud "getValue()" as ext_4
cloud "isInventoryMismatch()" as ext_10
cloud "mismatch()" as ext_2
cloud "position()" as ext_3
cloud "put()" as ext_9

m_4 <--> m_12
m_4 <--> m_4
m_7 <--> m_9
m_7 --> ext_1
m_7 --> m_1
m_7 --> ext_2
m_7 <--> m_12
m_7 --> ext_3
m_7 --> m_3
m_7 --> m_6
m_7 --> ext_4
m_7 <--> m_14
m_7 --> ext_5
m_8 --> ext_6
m_8 --> ext_7
m_8 <--> m_13
m_8 <--> m_10
m_8 --> ext_4
m_8 --> ext_8
m_8 <--> m_11
m_8 <--> m_8
m_8 <--> m_7
m_9 --> ext_9
m_10 --> ext_10
m_11 <--> m_12
m_11 --> ext_9
m_12 <--> m_4
m_13 --> m_5
m_14 --> ext_11
m_14 --> ext_12
m_14 --> m_1
@enduml
```

PlantUML sources: [light theme](LvcVerifierDiffGroups_decomposition_light.puml) · [dark theme](LvcVerifierDiffGroups_decomposition_dark.puml)

---

## LvcVerifierDiffGroups (Constructor)

### Signature
```java
private LvcVerifierDiffGroups()
```

### Description
Private no-op constructor that keeps this static grouping helper from being instantiated. All behavior is reached through the static `build` entry point.

### Parameters
None.

### Returns
`LvcVerifierDiffGroups` instance.

---

## build

### Signature
```java
public static List<Group<Entry>> build(SchematicVerifier verifier)
```

### Description
Resolves the Gitmatica extension of `verifier`, then collects one `PositionedChange` per entry of `gitmatica$getBlockMismatchesByPosition()` (classified with `kindFor`) and per entry of `gitmatica$getInventoryMismatchesByPosition()` (always `Kind.INVENTORIES_CHANGED`). The changes are grouped by `LvcSpatialDiffGroups.build`, each group is rewritten by `aggregate`, and the result is returned as an unmodifiable snapshot. A verifier without the Gitmatica mixin throws `IllegalStateException` from `GitmaticaVerifiers.extension`, and a `MismatchType` that `kindFor` does not handle throws `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `verifier` | `SchematicVerifier` | Litematica verifier to read; must be an instance of the mixin-added `GitmaticaVerifier`, otherwise `build` throws `IllegalStateException`. |

### Returns
`List<Group<Entry>>`  -  immutable list of groups ordered by anchor position; each group has an immutable anchor, immutable per-kind entry lists, and a list for every `Kind`.

---

## positionedChange

### Signature
```java
private static PositionedChange<PositionedMismatch> positionedChange(
            BlockPos position,
            Kind kind,
            BlockMismatch mismatch)
```

### Description
Wraps one verifier map entry for the generic `PositionedChange` pipeline, using a `PositionedMismatch` payload so the map key survives to `aggregate` even though `BlockMismatch` does not carry a position. Both records make the position immutable when they are constructed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Key of the verifier mismatch map; becomes the grouping coordinate. |
| `kind` | `Kind` | Initial subgroup classification from `kindFor`. |
| `mismatch` | `BlockMismatch` | Litematica mismatch row, stored by reference. |

### Returns
`PositionedChange<PositionedMismatch>`  -  positioned wrapper around the mismatch.

---

## aggregate

### Signature
```java
private static Group<Entry> aggregate(
            Group<PositionedMismatch> group,
            Map<MismatchKey, BlockMismatch> overviewByKey,
            VerifierResultSorter sorter)
```

### Description
Converts one spatial group of mismatches into `Entry` rows. Inventory mismatches become one row per position and are never merged, because each row owns distinct preview metadata in `VerifierMismatchMetadata`; every other kind is merged by `MismatchKey`, with `MismatchAggregate.toEntry` setting the row's `count()` to the number of positions in this group. Each kind's list is then sorted with `sorter.compare`, and the group is recreated so its lists and map are copied and frozen; kinds that received no rows keep an empty list.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `group` | `Group<PositionedMismatch>` | Spatial group produced by `LvcSpatialDiffGroups.build`. |
| `overviewByKey` | `Map<MismatchKey, BlockMismatch>` | Litematica overview rows indexed by mismatch key, used for counts. |
| `sorter` | `VerifierResultSorter` | Litematica sorter applied inside each subgroup. |

### Returns
`Group<Entry>`  -  immutable group of aggregated rows anchored at the original group's anchor.

---

## emptyEntries

### Signature
```java
private static EnumMap<Kind, List<Entry>> emptyEntries()
```

### Description
Builds the mutable per-kind accumulator used by `aggregate`: an `EnumMap` with a fresh `ArrayList` for every `Kind` constant, so a row can be appended without further initialization checks.

### Parameters
None.

### Returns
`EnumMap<Kind, List<Entry>>`  -  map with one empty list per kind.

---

## mismatchOverviewByKey

### Signature
```java
private static Map<MismatchKey, BlockMismatch> mismatchOverviewByKey(SchematicVerifier verifier)
```

### Description
Indexes Litematica's aggregated overview rows for the five block-level mismatch types (`EXTRA`, `MISSING`, `WRONG_BLOCK`, `DIFF_BLOCK`, `WRONG_STATE`) by `MismatchKey`. The count component is not part of the key, and a later row for the same key overwrites an earlier one; `toEntry` reuses a row when its count matches the group's local position count, which signals that the group already covers every occurrence.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `verifier` | `SchematicVerifier` | Verifier whose `getMismatchOverviewFor` is queried per type. |

### Returns
`Map<MismatchKey, BlockMismatch>`  -  overview rows keyed by type and state pair.

---

## kindFor

### Signature
```java
private static Kind kindFor(BlockMismatch mismatch)
```

### Description
Maps a verifier mismatch to the change viewer's subgroup. Mismatches registered as inventory mismatches in `VerifierMismatchMetadata` map to `Kind.INVENTORIES_CHANGED` first; otherwise `EXTRA` maps to `BLOCKS_ADDED`, `MISSING` to `BLOCKS_REMOVED`, `WRONG_BLOCK` and `DIFF_BLOCK` to `BLOCKS_CHANGED`, and `WRONG_STATE` to `BLOCKSTATE_CHANGED` when both states belong to the same `Block` instance (compared with `==`) or to `BLOCKS_CHANGED` otherwise. Any other `MismatchType` throws `IllegalArgumentException` with the message `"Unsupported block mismatch type: "` followed by the type.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatch` | `BlockMismatch` | Row to classify; `WRONG_STATE` rows must carry both expected and found states, which the block comparison dereferences. |

### Returns
`Kind`  -  subgroup the mismatch belongs to.

---

## MismatchKey (Record)

### Signature
```java
private record MismatchKey(MismatchType type, BlockState expected, BlockState found)
```

### Description
Private composite key that decides which per-position block mismatches are merged into one `Entry`. It omits the count on purpose: `count` is recalculated per spatial group, while the mismatch type and the expected/found state pair identify the row. `expected` and `found` may be null for mismatch types that do not carry both states, and the generated `equals`/`hashCode` handle those nulls, so the key works as a `HashMap` key.

| Component | Type | Description |
|-----------|------|-------------|
| `type` | `MismatchType` | Litematica mismatch type. |
| `expected` | `BlockState` | Schematic state; null for types without an expected state. |
| `found` | `BlockState` | World state; null for types without a found state. |

---

## of

### Signature
```java
static MismatchKey of(BlockMismatch mismatch)
```

### Description
Factory that copies `mismatchType()`, `stateExpected()` and `stateFound()` from a `BlockMismatch` into a key without touching its count. It is package-private to `me.arnavpmr.lvc.diff` and is used by `mismatchOverviewByKey` and `aggregate`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatch` | `BlockMismatch` | Row to derive a key from; states may be null. |

### Returns
`MismatchKey`  -  key identifying the row's type and state pair.

---

## Entry (Record)

### Signature
```java
public record Entry(BlockMismatch mismatch, List<BlockPos> positions)
```

### Description
Public row of the change viewer: one aggregated verifier row and every position in the spatial group that produced it. The compact constructor replaces `positions` with an unmodifiable list of immutable positions (`Stream.toList()` after `BlockPos::immutable`), while `mismatch` is stored as given. The GUI reads `mismatch().count()` for the row's block count and `positions()` for the coordinates behind it; rows built by `toEntry` always have `count() == positions.size()`.

| Component | Type | Description |
|-----------|------|-------------|
| `mismatch` | `BlockMismatch` | Representative verifier row, carrying type, states and count. |
| `positions` | `List<BlockPos>` | Immutable positions covered by this row within its group; non-null. |

---

## PositionedMismatch (Record)

### Signature
```java
private record PositionedMismatch(BlockPos position, BlockMismatch mismatch)
```

### Description
Private payload record that keeps the verifier map key attached to its mismatch while the change travels through the generic spatial grouping. The compact constructor stores `position.immutable()`; the mismatch is kept by reference.

| Component | Type | Description |
|-----------|------|-------------|
| `position` | `BlockPos` | Immutable grouping coordinate. |
| `mismatch` | `BlockMismatch` | Verifier row at that coordinate. |

---

## MismatchAggregate (class)

### Signature
```java
private static final class MismatchAggregate
```

### Description
Mutable accumulator for one `MismatchKey` inside one spatial group. It keeps the first row seen for the key and appends the positions that share it; `toEntry` then produces the single `Entry` for that key. It is private, used only inside `aggregate`, and never escapes the group being built.

| Field | Type | Description |
|-------|------|-------------|
| `source` | `BlockMismatch` | First mismatch seen for the key; supplies type and states for the synthesized row. |
| `positions` | `List<BlockPos>` | Mutable list of immutable positions accumulated with `addPosition`. |

---

## MismatchAggregate (Constructor)

### Signature
```java
private MismatchAggregate(BlockMismatch source)
```

### Description
Stores the representative mismatch; the position list is initialized empty by its field initializer. No validation is performed and a null `source` is not rejected here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `source` | `BlockMismatch` | First mismatch for the key. |

### Returns
`MismatchAggregate` instance.

---

## addPosition

### Signature
```java
private void addPosition(BlockPos position)
```

### Description
Appends `position.immutable()` to the accumulator's list. The insertion order follows `group.entries(kind)`, which the spatial grouping already sorted by position; the later `VerifierResultSorter` sort may reorder the resulting rows.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Position to add; copied to an immutable instance. |

### Returns
`void`

---

## toEntry

### Signature
```java
private Entry toEntry(BlockMismatch overview)
```

### Description
Builds the `Entry` for the accumulated key. If `overview` is non-null and `overview.count()` equals the number of accumulated positions, the overview row is reused as the representative; otherwise `VerifierMismatchMetadata.copyWithCount(source, positions.size())` creates a row with this group's count. The `Entry` compact constructor then copies the positions into an immutable list, detaching the published entry from the accumulator.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `overview` | `BlockMismatch` | Overview row for the same key, or null when Litematica has no overview row for it. |

### Returns
`Entry`  -  aggregated row for the key within its group.

---

## See Also

- **Software Detailed Design:** [LvcVerifierDiffGroups_SDD.md](./LvcVerifierDiffGroups_SDD.md)
