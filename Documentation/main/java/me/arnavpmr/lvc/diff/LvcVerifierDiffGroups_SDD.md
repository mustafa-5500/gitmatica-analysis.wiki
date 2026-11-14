# LvcVerifierDiffGroups — Software Detailed Design

> **API Documentation:** [LvcVerifierDiffGroups.md](./LvcVerifierDiffGroups.md)  
> **Source File:** [LvcVerifierDiffGroups.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/diff/LvcVerifierDiffGroups.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `build()`](#5-build)
- [6. `positionedChange()`](#6-positionedchange)
- [7. `aggregate()`](#7-aggregate)
- [8. `emptyEntries()`](#8-emptyentries)
- [9. `mismatchOverviewByKey()`](#9-mismatchoverviewbykey)
- [10. `kindFor()`](#10-kindfor)
- [11. `MismatchKey` (record)](#11-mismatchkey-record)
- [12. `of()` (MismatchKey)](#12-of-mismatchkey)
- [13. `Entry` (record)](#13-entry-record)
- [14. `PositionedMismatch` (record)](#14-positionedmismatch-record)
- [15. `MismatchAggregate` (class)](#15-mismatchaggregate-class)
- [16. `MismatchAggregate()` (constructor)](#16-mismatchaggregate-constructor)
- [17. `addPosition()` (MismatchAggregate)](#17-addposition-mismatchaggregate)
- [18. `toEntry()` (MismatchAggregate)](#18-toentry-mismatchaggregate)


## Usage

The class has no lifecycle: [`GuiLvcChangeViewer`](../gui/GuiLvcChangeViewer.md) calls `build` from `refreshSpatialGroups()` on the client thread during `initGui`, once per GUI rebuild, and stores the returned immutable groups until the next rebuild. `build` reads the block and inventory mismatch map snapshots plus Litematica's per-type overview, and copies everything it needs into immutable groups, so no live verifier collection is retained. All work is single-threaded on the client thread, and the only shared state it touches is `VerifierMismatchMetadata`, whose identity registry is synchronized and owned by the verifier integration layer.

---

## 1. Overview

`LvcVerifierDiffGroups` is the bridge between Litematica's verifier and Gitmatica's change viewer. The verifier exposes a flat `BlockPos -> BlockMismatch` map plus a per-type overview of unique mismatches and their occurrence counts, while the viewer needs spatial clusters, one row per mismatched thing, and stable ordering. `build` therefore classifies each mismatch into a `Kind`, hands the positioned changes to `LvcSpatialDiffGroups.build`, and then rewrites each cluster: block mismatches with the same type and expected/found state pair are merged into one `Entry` whose `count()` is the number of positions in that cluster, while inventory mismatches stay one row per position so each keeps its own preview metadata.

Two invariants keep the viewer consistent. First, every group contains a list for every `Kind` and every `Entry.count()` equals the number of positions the row covers, so the GUI's header counts are the sum of the row counts. Second, the rows are ordered deterministically: the spatial stage orders groups by anchor and positions inside a group, and `VerifierResultSorter` orders the rows of each subgroup, with `List.sort` preserving position order for equal-comparing rows. Classification is total over supported `MismatchType` values; any new constant that reaches `kindFor` fails loudly instead of being dropped.

Nested types:

- `MismatchKey`  -  private record `(MismatchType type, BlockState expected, BlockState found)` used to merge block mismatches; the count is excluded on purpose.
- `Entry`  -  public record `(BlockMismatch mismatch, List<BlockPos> positions)` and the only row type the viewer consumes.
- `PositionedMismatch`  -  private record joining a verifier map key with its mismatch while it travels through spatial grouping.
- `MismatchAggregate`  -  private mutable accumulator that builds one `Entry` per key inside one spatial group.

---

## Decomposition Diagram

Function-level call decomposition for `LvcVerifierDiffGroups.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.diff;
```

```java
import java.util.ArrayList;
import java.util.EnumMap;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import net.minecraft.core.BlockPos;
import net.minecraft.world.level.block.state.BlockState;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.BlockMismatch;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchType;
import fi.dy.masa.litematica.schematic.verifier.VerifierResultSorter;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Group;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Kind;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.PositionedChange;
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifier;
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifiers;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierMismatchMetadata;
```

- `java.util` (`ArrayList`, `EnumMap`, `HashMap`, `LinkedHashMap`, `List`, `Map`)  -  the change list, per-kind output buckets, the overview index, per-key aggregates, and immutable result lists.
- `BlockPos` / `BlockState`  -  grouping coordinates and the expected/found pair that forms `MismatchKey`.
- Litematica (`SchematicVerifier` and its nested `BlockMismatch` and `MismatchType`, `VerifierResultSorter`)  -  the mismatch source, the row type, the classification vocabulary, and the sort order used by the verifier screen.
- Gitmatica diff (`Group`, `Kind`, `PositionedChange`)  -  the shared spatial-grouping pipeline this class feeds and reuses.
- Gitmatica verifier integration (`GitmaticaVerifier`, `GitmaticaVerifiers`, `VerifierMismatchMetadata`)  -  the mixin accessor that exposes the sidecar maps, the cast helper, and the identity-keyed inventory metadata used for classification and row copying.

---

## 3. Class Declaration

```java
public final class LvcVerifierDiffGroups
{
```

A `final` class with a single private constructor. It is a pure namespace of static functions, not a service object: nothing implements it, nothing extends it, and the private constructor suppresses the implicit public one.

---

## 4. Constructor

```java
private LvcVerifierDiffGroups()
```

Empty and private; it exists only to suppress the implicit public constructor. Because the class holds no instance fields, the constructor performs no initialization beyond object creation.

---

## 5. `build()`

```java
public static List<Group<Entry>> build(SchematicVerifier verifier)
```

The pipeline runs in a fixed order:

1. `GitmaticaVerifiers.extension(verifier)` casts the verifier to the mixin-added `GitmaticaVerifier` and throws `IllegalStateException("Gitmatica verifier mixin was not applied")` otherwise. A null argument takes this path too, because `null instanceof GitmaticaVerifier` is false.
2. It iterates `gitmatica$getBlockMismatchesByPosition()` and creates a `PositionedChange` for each map entry with `kindFor(mismatch)`. The accessor returns `Map.copyOf(blockMismatches)`, so the loop sees a snapshot rather than the verifier's live map.
3. It iterates `gitmatica$getInventoryMismatchesByPosition()` and adds each entry as `Kind.INVENTORIES_CHANGED`. Those rows come from `GitmaticaVerifierState.inventoryMismatches()`, are built with `MismatchType.WRONG_STATE` and `count == 1`, and carry their preview in `VerifierMismatchMetadata` by object identity.
4. `mismatchOverviewByKey` indexes the verifier's aggregated overview rows, and one `VerifierResultSorter` is created for the whole build.
5. `LvcSpatialDiffGroups.build(changes)` splits the changes into face-connected groups; each group is converted by `aggregate` with the same overview index and sorter.
6. The group list is wrapped in `List.copyOf`, so callers cannot add, remove or reorder groups.

The block and inventory loops read their maps once; a verification pass that mutates the verifier concurrently would only be observed through whichever snapshot each accessor returned. Any failure in steps 1, 2 or 5 propagates before a result list exists, so `build` never returns a partially classified list.

---

## 6. `positionedChange()`

```java
private static PositionedChange<PositionedMismatch> positionedChange(
            BlockPos position,
            Kind kind,
            BlockMismatch mismatch)
```

Creates `new PositionedChange<>(position, kind, new PositionedMismatch(position, mismatch))`. The nested `PositionedMismatch` exists because `BlockMismatch` carries no position: the verifier key is the only place the coordinate is known, and `aggregate` needs it when it turns a merged key back into an `Entry`. Immutability is enforced twice, once by `PositionedMismatch`'s compact constructor and once by `PositionedChange`'s, which is harmless because `BlockPos.immutable()` returns `this` for an already immutable position.

---

## 7. `aggregate()`

```java
private static Group<Entry> aggregate(
            Group<PositionedMismatch> group,
            Map<MismatchKey, BlockMismatch> overviewByKey,
            VerifierResultSorter sorter)
```

Rewrites one spatial group in five steps:

1. `emptyEntries()` creates an `EnumMap` with one `ArrayList` per `Kind`.
2. Every `PositionedMismatch` in `group.entries(Kind.INVENTORIES_CHANGED)` becomes `new Entry(mismatch, List.of(position))`. These rows are deliberately not merged: `VerifierMismatchMetadata` keys inventory previews by `BlockMismatch` identity, so a merged row could not name a single position's preview.
3. Every other `Kind` is folded through a `LinkedHashMap<MismatchKey, MismatchAggregate>`; the map preserves first-encounter order, but that order is only an input to the later sort. `MismatchKey.of` drops the count, so rows that differ only in count merge.
4. Each aggregate is converted with `toEntry(overviewByKey.get(key))`, which yields a row whose `count()` is the number of positions in this group.
5. The loop over `Kind.values()` sorts every bucket, inventory included, with `sorter.compare(first.mismatch(), second.mismatch())`. `List.sort` is stable, so rows the sorter considers equal keep their position order.

The method ends with `new Group<>(group.anchor(), entries)`; the record's compact constructor copies each list and freezes the map, so the mutable buckets created here never escape. The anchor is reused unchanged, which keeps GUI expansion state stable across rebuilds.

---

## 8. `emptyEntries()`

```java
private static EnumMap<Kind, List<Entry>> emptyEntries()
```

Creates an `EnumMap<Kind, List<Entry>>` and iterates `Kind.values()` to put a new `ArrayList` for every constant. Building the complete map up front means `aggregate` can append with `entries.get(kind).add(...)` without null checks, and the later `Group` constructor can copy every list even for kinds with no rows.

---

## 9. `mismatchOverviewByKey()`

```java
private static Map<MismatchKey, BlockMismatch> mismatchOverviewByKey(SchematicVerifier verifier)
```

Walks the fixed list `EXTRA`, `MISSING`, `WRONG_BLOCK`, `DIFF_BLOCK`, `WRONG_STATE`, calls `verifier.getMismatchOverviewFor(type)` for each, and puts every returned row into a `HashMap` under `MismatchKey.of(row)`. The overview rows are aggregated by Litematica across the entire verification, so their `count()` is the total number of occurrences of that type/state pair; the map is the only source of that global count. Count is not part of the key, and a duplicate key overwrites the earlier row, which is acceptable because `toEntry` only uses the row when its count matches the group's local position count.

---

## 10. `kindFor()`

```java
private static Kind kindFor(BlockMismatch mismatch)
```

Classification checks `VerifierMismatchMetadata.isInventoryMismatch(mismatch)` first and returns `Kind.INVENTORIES_CHANGED`, so a row registered as an inventory mismatch is classified by its sidecar metadata rather than by its `WRONG_STATE` type. Otherwise the switch maps `EXTRA` to `BLOCKS_ADDED`, `MISSING` to `BLOCKS_REMOVED`, `WRONG_BLOCK` and `DIFF_BLOCK` to `BLOCKS_CHANGED`, and `WRONG_STATE` to `BLOCKSTATE_CHANGED` or `BLOCKS_CHANGED` depending on whether `stateExpected().getBlock()` and `stateFound().getBlock()` are the same instance. A `WRONG_STATE` row with a null state fails with `NullPointerException` at that comparison; any type outside those five reaches the `default` branch and throws `IllegalArgumentException("Unsupported block mismatch type: " + mismatch.mismatchType())` rather than being skipped.

---

## 11. `MismatchKey` (record)

```java
private record MismatchKey(MismatchType type, BlockState expected, BlockState found)
```

Private record that identifies an aggregatable block mismatch. The generated `equals`/`hashCode` compare the type and both states, and because records accept null components, the key also works for rows that carry only one of the two states or neither. The record deliberately has no `count` component: the same mismatch key can appear in several spatial groups with different local counts, so the count is supplied per row by `MismatchAggregate.toEntry`. It is used only inside this file and is never exposed through `Entry`.

| Component | Type | Description |
|-----------|------|-------------|
| `type` | `MismatchType` | Litematica mismatch type, part of identity. |
| `expected` | `BlockState` | Schematic state, or null when the type has none. |
| `found` | `BlockState` | World state, or null when the type has none. |

---

## 12. `of()` (MismatchKey)

```java
static MismatchKey of(BlockMismatch mismatch)
```

Package-private factory that reads `mismatchType()`, `stateExpected()` and `stateFound()` from a `BlockMismatch` and returns a new key. It is called from `mismatchOverviewByKey` and from `aggregate` while folding positions, so overview rows and per-position rows produce the same key for the same mismatch. The count is ignored, and no validation is performed.

---

## 13. `Entry` (record)

```java
public record Entry(BlockMismatch mismatch, List<BlockPos> positions)
```

Public row type consumed by the change viewer. The compact constructor runs `positions = positions.stream().map(BlockPos::immutable).toList()`: each coordinate is replaced by its immutable form and the stream's `toList()` result is unmodifiable, so a caller cannot mutate the row through a position reference or the list. `mismatch` is stored as given; it is normally either Litematica's own row or the copy made by `VerifierMismatchMetadata.copyWithCount`, both immutable records. Neither component is null-checked, so a null `positions` fails with `NullPointerException` inside the stream, while a null `mismatch` is only rejected when a consumer dereferences it. `count()` is not a component: callers read it from `mismatch.count()`, and every row produced by `toEntry` has `count() == positions.size()`.

---

## 14. `PositionedMismatch` (record)

```java
private record PositionedMismatch(BlockPos position, BlockMismatch mismatch)
```

Private carrier that pairs the verifier map key with its mismatch for the generic spatial pipeline. `LvcSpatialDiffGroups.PositionedChange` already carries a position, but its payload type is arbitrary, so this record restores the position to `aggregate` without widening the generic stage. The compact constructor stores `position.immutable()` and keeps `mismatch` by reference; it is constructed only by `positionedChange`.

---

## 15. `MismatchAggregate` (class)

```java
private static final class MismatchAggregate
{
```

Mutable per-key accumulator used inside one `aggregate` call. It keeps the first `BlockMismatch` seen for the key as `source` and collects the positions that share the key; when the group is finished, `toEntry` turns it into exactly one `Entry`. The instance is local to `aggregate`, never published, and needs no synchronization.

```java
private final BlockMismatch source;
private final List<BlockPos> positions;
```

| Field | Type | Description |
|-------|------|-------------|
| `source` | `BlockMismatch` | First row seen for the key; supplies type and states when a new row must be synthesized. |
| `positions` | `List<BlockPos>` | Mutable `ArrayList` of immutable positions, appended by `addPosition`. |

---

## 16. `MismatchAggregate()` (constructor)

```java
private MismatchAggregate(BlockMismatch source)
```

Stores the argument in `source`; the `positions` field is initialized to a new `ArrayList` by its field initializer. There is no validation, and a null `source` is not rejected until `copyWithCount` or a component accessor dereferences it.

---

## 17. `addPosition()` (MismatchAggregate)

```java
private void addPosition(BlockPos position)
```

Appends `position.immutable()` to the accumulator's list. `aggregate` calls it for every positioned mismatch with the same key, in the order the positions arrive from `LvcSpatialDiffGroups` (position order inside the group). The copies make the accumulator independent of the `BlockPos` instances held by the verifier.

---

## 18. `toEntry()` (MismatchAggregate)

```java
private Entry toEntry(BlockMismatch overview)
```

Produces the group-local row for the key. When `overview` is non-null and `overview.count() == positions.size()`, every occurrence of the key in the whole verification is inside this group, so the overview row is reused as-is; otherwise `VerifierMismatchMetadata.copyWithCount(source, positions.size())` builds a row with the same type and states but the group's count. The fallback also covers a null overview, which happens when the key is not present in the five-type overview. The result is passed to `new Entry(representative, positions)`, whose compact constructor copies the accumulator's list, so later mutations of the aggregate cannot change a published row.
