# LvcSpatialDiffGroups — Software Detailed Design

> **API Documentation:** [LvcSpatialDiffGroups.md](./LvcSpatialDiffGroups.md)  
> **Source File:** [LvcSpatialDiffGroups.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/diff/LvcSpatialDiffGroups.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `build()`](#6-build)
- [7. `connectedComponents()`](#7-connectedcomponents)
- [8. `emptyEntries()`](#8-emptyentries)
- [9. `Kind` (enum)](#9-kind-enum)
- [10. `PositionedChange` (record)](#10-positionedchange-record)
- [11. `Group` (record)](#11-group-record)
- [12. `entries()` (Group)](#12-entries-group)
- [13. `allEntries()` (Group)](#13-allentries-group)
- [14. `allEntries()` (Predicate<Kind>)](#14-allentries-predicatekind)


## Usage

`LvcSpatialDiffGroups` is a stateless utility layer: `build` is called by [`LvcVerifierDiffGroups.build`](./LvcVerifierDiffGroups.md) for every change-viewer rebuild, on the client thread, and directly by the integration tests that pin its ordering and connectivity rules. It has no lifecycle and no mutable state; the list it returns is a fully immutable snapshot, so the viewer can keep it across frames and compare anchors. The class is generic over the payload, which lets tests exercise grouping with `String` values while production groups verifier mismatches.

---

## 1. Overview

The class answers one question: which changes belong to the same place? Litematica reports mismatches as independent positions, but a player fixes a build in local clusters, and the change viewer exposes those clusters as collapsible groups. `LvcSpatialDiffGroups` therefore performs a six-direction flood fill over the set of changed positions, then projects each connected component into a `Group` carrying the component's lowest position as its anchor and one homogeneous list of payloads per `Kind`.

The design favours determinism and immutability over flexibility. Seeds are consumed in `POSITION_ORDER` (X, then Y, then Z), so components are discovered in anchor order and anchors never depend on hash iteration; each component is sorted again after the BFS because queue order follows the six neighbour directions, not coordinate order. `PositionedChange` and `Group` store immutable position copies, `Group` copies every list, and `Group` fills the missing kinds with `List.of()`, so no caller can observe a group change after it is built. Grouping is by position, not by kind: several changes of different kinds at one coordinate always land in the same group.

Nested types:

- `Kind`  -  public enum of the five diff categories, in display/concatenation order: `INVENTORIES_CHANGED`, `BLOCKS_ADDED`, `BLOCKS_REMOVED`, `BLOCKS_CHANGED`, `BLOCKSTATE_CHANGED`.
- `PositionedChange<T>`  -  public input record `(BlockPos position, Kind kind, T value)` with an immutability-enforcing compact constructor.
- `Group<T>`  -  public result record `(BlockPos anchor, Map<Kind, List<T>> entries)` with a compact constructor that copies and freezes everything, plus `entries`, `allEntries()` and `allEntries(Predicate)`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSpatialDiffGroups.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.diff;
```

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.EnumMap;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.function.Predicate;
import net.minecraft.core.BlockPos;
import net.minecraft.core.Direction;
```

- `java.util` collections (`ArrayDeque`, `ArrayList`, `HashMap`, `HashSet`, `List`, `Map`, `Set`)  -  position bucketing, the BFS queue and visited set, and the immutable result copies.
- `Comparator`  -  the shared X/Y/Z position order.
- `EnumMap`  -  the per-kind payload map, both mutable while grouping and copied into `Group`.
- `Predicate`  -  the kind filter of `Group.allEntries(Predicate)`.
- `BlockPos` / `Direction`  -  immutable coordinates and the six face directions used as BFS edges.

---

## 3. Class Declaration

```java
public final class LvcSpatialDiffGroups
{
```

A `final` utility class with a private constructor and only static members. It has no superclass, implements no interface, and is not designed for subclassing; `final` documents that the two constants and the algorithms below are not extension points.

---

## 4. Instance Fields

```java
private static final Direction[] NEIGHBORS;
private static final Comparator<BlockPos> POSITION_ORDER;
```

| Field | Type | Description |
|-------|------|-------------|
| `NEIGHBORS` | `Direction[]` | `Direction.values()` cached at class initialization: the six face directions in enum order. Treated as read-only; the array itself is never exposed or replaced. |
| `POSITION_ORDER` | `Comparator<BlockPos>` | Ascending X, then Y, then Z. Used to sort seeds, component positions and therefore anchors. |

---

## 5. Constructor

```java
private LvcSpatialDiffGroups()
```

Empty and private, so the class cannot be instantiated. The only initialization in the class is the assignment of the two static constants; the constructor itself needs to do nothing.

---

## 6. `build()`

```java
public static <T> List<Group<T>> build(List<PositionedChange<T>> changes)
```

The algorithm is a bucket-and-flood-fill:

1. Iterate `changes` once and append each change to `changesByPosition.computeIfAbsent(change.position(), ...)`. The outer map is a `HashMap`, the bucket lists are `ArrayList`s, and insertion order inside a bucket is the caller's input order.
2. Call `connectedComponents(changesByPosition.keySet())`; the key set is the set of distinct positions, so duplicate positions collapse before the BFS.
3. For each component, allocate `emptyEntries()` and walk the component's positions in ascending `POSITION_ORDER`; for each position take its bucket and append `change.value()` to `entries.get(change.kind())`. A null `kind` therefore fails with `NullPointerException` here.
4. Create `new Group<>(positions.get(0), entries)`; the component is already sorted, so index 0 is the anchor, and the record copies the lists and freezes the map.
5. Return `List.copyOf(groups)`.

The method never mutates the input list or its elements, and it retains no reference to the caller's `BlockPos` instances: positions were copied when each `PositionedChange` was constructed. An empty input yields an empty list; duplicate positions yield one group containing all their payloads.

---

## 7. `connectedComponents()`

```java
static List<List<BlockPos>> connectedComponents(Set<BlockPos> positions)
```

Implements an iterative breadth-first flood fill over the six face neighbours:

1. Copy `positions` into an `ArrayList` and sort it with `POSITION_ORDER`; copy the set into an `unvisited` `HashSet`.
2. Iterate the sorted seeds. A seed already removed from `unvisited` is skipped, so only the lowest position of each component starts a component.
3. Push the seed onto an `ArrayDeque`, pop positions from the front, append each to the current component, and for every direction in `NEIGHBORS` compute `position.relative(direction)`; a neighbour that is present in `unvisited` is removed and appended to the queue. Removing on enqueue, rather than on dequeue, guarantees each position enters the queue at most once.
4. When the queue drains, sort the component with `POSITION_ORDER`, wrap it with `List.copyOf`, and continue with the next unvisited seed.
5. Wrap the component list with `List.copyOf` before returning.

Because only face neighbours are generated, positions that touch diagonally belong to different components, which is what the change viewer expects: a diagonal step is not a shared block face. The flood fill is linear in the number of positions (six hash lookups per position), with an O(n log n) sort of the seeds and of each component; the input set is copied first and never modified.

---

## 8. `emptyEntries()`

```java
private static <T> EnumMap<Kind, List<T>> emptyEntries()
```

Creates an `EnumMap<Kind, List<T>>` and inserts a new `ArrayList` for every `Kind` constant. `build` can then append with a plain `get(...).add(...)`, and the `Group` compact constructor can copy a list for every kind even when a group has no entries of that kind.

---

## 9. `Kind` (enum)

```java
public enum Kind
{
    INVENTORIES_CHANGED,
    BLOCKS_ADDED,
    BLOCKS_REMOVED,
    BLOCKS_CHANGED,
    BLOCKSTATE_CHANGED
}
```

The shared diff vocabulary. The declaration order is significant twice: `Group.allEntries()` concatenates in this order, and `LvcChangeEntry` switches over the constants to choose a translation key and a color, ignoring order. `LvcVerifierDiffGroups.kindFor` is the production producer of these values; it maps Litematica's `EXTRA` to `BLOCKS_ADDED`, `MISSING` to `BLOCKS_REMOVED`, `WRONG_BLOCK`/`DIFF_BLOCK` to `BLOCKS_CHANGED`, and `WRONG_STATE` to either `BLOCKSTATE_CHANGED` or `BLOCKS_CHANGED` depending on whether the block changed. The enum declares no constructor, fields or methods, and `INVENTORIES_CHANGED` is the only constant whose rows carry extra inventory-preview metadata.

---

## 10. `PositionedChange` (record)

```java
public record PositionedChange<T>(BlockPos position, Kind kind, T value)
{
```

Public input record of the grouping stage. Its compact constructor runs `position = position.immutable()`, which matters because a caller may pass a `MutableBlockPos`; without the copy, later mutation could make the change's coordinate disagree with the map key derived from it. `kind` and `value` are stored as given: `kind` must be non-null for `build` to index the per-kind map, while `value` is opaque to this class and may be null. The generated `position()`, `kind()` and `value()` accessors are the only readers.

---

## 11. `Group` (record)

```java
public record Group<T>(BlockPos anchor, Map<Kind, List<T>> entries)
{
```

Public result record describing one connected cluster. Its compact constructor enforces the immutability that the viewer relies on:

1. `anchor = anchor.immutable()`, so the group's identity cannot change after construction.
2. A new `EnumMap<Kind, List<T>> copy` is filled by iterating `Kind.values()` and putting `List.copyOf(entries.getOrDefault(kind, List.of()))`. A kind missing from the input becomes an empty immutable list; a null list stored under a kind fails with `NullPointerException` in `List.copyOf`.
3. `entries = Map.copyOf(copy)`, replacing the mutable map with an immutable one. `Map.copyOf` does not promise iteration order, so consumers must read by `Kind` (`entries(kind)` or `allEntries`) rather than iterating the map. A null `entries` argument fails at step 2.

The constructor does not validate that the anchor is a member of any particular component; `build` is the only production caller and always passes the component's first sorted position. The generated `anchor()` and `entries()` accessors expose the components without copying.

---

## 12. `entries()` (Group)

```java
public List<T> entries(Kind kind)
```

Returns `this.entries.getOrDefault(kind, List.of())`. The compact constructor stores a list for every `Kind`, so a non-null argument returns the stored list directly and the `List.of()` fallback only guarantees a non-null result for an absent key. The returned list is the already-immutable `List.copyOf` result, so no defensive copy is made and callers must not expect to mutate it.

---

## 13. `allEntries()` (Group)

```java
public List<T> allEntries()
```

Delegates to `allEntries(kind -> true)`. The result is a new mutable `ArrayList` containing every subgroup in `Kind` declaration order, not a globally position-sorted list: entries inside each subgroup are position-ordered by `build`, but the concatenation restarts at each kind.

---

## 14. `allEntries()` (Predicate<Kind>)

```java
public List<T> allEntries(Predicate<Kind> kindFilter)
```

Iterates `Kind.values()` in declaration order, calls `kindFilter.test(kind)` once per constant, and appends `entries(kind)` for accepted kinds to a fresh `ArrayList`. The predicate is not cached, so a stateful predicate sees one call per constant per invocation; a null predicate fails with `NullPointerException` on the first test, and an exception from the predicate propagates to the caller with no result. The returned list is modifiable and independent of the group's internal storage.
