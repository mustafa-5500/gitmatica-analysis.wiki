# LvcSpatialDiffGroupsIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcSpatialDiffGroupsIntegrationTest.md](./LvcSpatialDiffGroupsIntegrationTest.md)  
> **Source File:** [LvcSpatialDiffGroupsIntegrationTest.java](../../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/diff/LvcSpatialDiffGroupsIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `sixDirectionConnectivity()`](#6-sixdirectionconnectivity)
- [7. `diagonalSeparationAndOrder()`](#7-diagonalseparationandorder)
- [8. `change()`](#8-change)
- [9. `filteredEntryProjection()`](#9-filteredentryprojection)
- [10. `run()`](#10-run)
- [11. `assertEquals()`](#11-assertequals)


## Usage

`LvcIntegrationTestSuite.runAll()` calls `runAll()` first, before any suite that needs Minecraft initialization. The scenarios construct immutable `LvcSpatialDiffGroups.PositionedChange` values in memory, call `LvcSpatialDiffGroups.build`, and inspect the returned `Group` objects; nothing touches the filesystem, the client world, or the task scheduler. The suite is synchronous and has no lifecycle, which is why it uses a local `run`/`assertEquals` pair instead of the repository-oriented `IntegrationTestSupport`.

---

## 1. Overview

`LvcSpatialDiffGroupsIntegrationTest` fixes the grouping rules used when diff entries are shown as spatial clusters. `LvcSpatialDiffGroups.build` must union changes that are face-adjacent along the six axis directions, keep diagonal-only changes in separate groups, order groups deterministically by their lowest coordinate, and attach every change to the group of its position even when two different change kinds share that position. The suite verifies all of that without depending on block-state parsing.

The second invariant is projection fidelity. A `Group` keeps its entries separated by `Kind`, and `entries(kind)` plus `allEntries(filter)`/`allEntries()` must return the payloads of exactly the requested subgroups while preserving a stable order. This matters for the diff UI, which shows or hides categories without recomputing connectivity, and for selection flows that combine block and inventory changes.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSpatialDiffGroupsIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/diff/LvcSpatialDiffGroupsIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcSpatialDiffGroupsIntegrationTest.java" <<FileLevel>> as file_LvcSpatialDiffGroupsIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSpatialDiffGroupsIntegrationTest {
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>LvcSpatialDiffGroupsIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>assertEquals()</b>" <<FunctionLevel>> as m_2
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>change()</b>" <<FunctionLevel>> as m_3
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>diagonalSeparationAndOrder()</b>" <<FunctionLevel>> as m_4
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>filteredEntryProjection()</b>" <<FunctionLevel>> as m_5
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>run()</b>" <<FunctionLevel>> as m_6
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_7
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>sixDirectionConnectivity()</b>" <<FunctionLevel>> as m_8
  }
}

cloud "allEntries()" as ext_4
cloud "build()" as ext_2
cloud "entries()" as ext_3
cloud "of()" as ext_1

m_4 --> ext_1
m_4 <--> m_3
m_4 --> ext_2
m_4 --> m_2
m_4 --> ext_3
m_5 --> ext_2
m_5 --> ext_1
m_5 --> m_2
m_5 --> ext_4
m_6 --> m_6
m_7 --> m_6
m_8 --> ext_1
m_8 --> ext_2
m_8 --> m_2
m_8 --> ext_3
@enduml
```

PlantUML sources: [light theme](LvcSpatialDiffGroupsIntegrationTest_decomposition_light.puml) · [dark theme](LvcSpatialDiffGroupsIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.diff;
```

```java
import java.util.ArrayList;
import java.util.List;
import net.minecraft.core.BlockPos;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Group;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Kind;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.PositionedChange;
```

- `ArrayList`, `List`  -  mutable change accumulation in `sixDirectionConnectivity` and immutable change lists in the other cases.
- `BlockPos`  -  positions for the synthetic changes and expected anchors.
- `LvcSpatialDiffGroups.Group`, `Kind`, `PositionedChange`  -  the nested types of the class under test: a connected cluster, the change category, and a position-plus-payload entry.

The explicit imports of the three nested types (instead of qualifying them) keep the assertions readable.

---

## 3. Class Declaration

```java
public final class LvcSpatialDiffGroupsIntegrationTest
{
```

`public final`, unlike the other integration suites in this package, because it lives in a different package (`me.arnavpmr.lvc.diff`) and its `runAll()` is called from `me.arnavpmr.lvc.LvcIntegrationTestSuite`; the class and the entry point must therefore be accessible across packages.

---

## 4. Constructor

```java
private LvcSpatialDiffGroupsIntegrationTest()
```

Empty private constructor that prevents instantiation of the static suite.

---

## 5. `runAll()`

```java
public static void runAll()
```

Calls `run` for the three scenarios in declaration order: six-direction connectivity, diagonal separation and ordering, and filtered entry projection. Each `run` prints a `[PASS]` or `[FAIL]` line and rethrows any failure, so one broken invariant stops the remaining cases. No checked exceptions escape, which is why `runAll` declares none.

---

## 6. `sixDirectionConnectivity()`

```java
private static void sixDirectionConnectivity()
```

Creates changes at `(0,0,0)` and at `center.east()`, `west()`, `above()`, `below()`, `north()`, and `south()`, each with `Kind.BLOCKS_ADDED` and the position's short string as payload; one extra `Kind.INVENTORIES_CHANGED` entry is added at the center. `build` must return one group, its `entries(BLOCKS_ADDED)` must hold all seven block payloads, its `entries(INVENTORIES_CHANGED)` must hold `["inventory"]`, and `entries(BLOCKS_REMOVED)` must be an empty list. This pins both the six-direction adjacency rule (diagonal neighbours are absent on purpose) and the rule that different kinds at one position share the same spatial group.

---

## 7. `diagonalSeparationAndOrder()`

```java
private static void diagonalSeparationAndOrder()
```

Builds four `Kind.BLOCKS_CHANGED` changes via `change`: `(10,0,0)`, `(10,0,1)`, `(2,2,2)`, and `(3,3,3)`. Only the first two are face-adjacent (they differ on Z by one), so `build` must return three groups. The anchors must be `(2,2,2)`, `(3,3,3)`, and `(10,0,0)` in that order, which establishes the lowest-coordinate ordering used by callers, and the last group must contain both adjacent changes. The case separates diagonal neighbourhoods, since `(2,2,2)` and `(3,3,3)` are diagonal and must not merge.

---

## 8. `change()`

```java
private static PositionedChange<String> change(BlockPos position)
```

Constructs `new PositionedChange<>(position, Kind.BLOCKS_CHANGED, position.toShortString())`, the fixture used by `diagonalSeparationAndOrder`. The payload is unique per position, so entry assertions double as position assertions.

---

## 9. `filteredEntryProjection()`

```java
private static void filteredEntryProjection()
```

Creates five changes at `BlockPos.ZERO`, one per `Kind` value in declaration order (`INVENTORIES_CHANGED`, `BLOCKS_ADDED`, `BLOCKS_REMOVED`, `BLOCKS_CHANGED`, `BLOCKSTATE_CHANGED`), and takes the single group produced by `build`. `allEntries(kind -> kind == Kind.BLOCKS_ADDED)` must return only `["added"]`; `allEntries(kind -> kind == Kind.BLOCKS_CHANGED || kind == Kind.BLOCKSTATE_CHANGED)` must return `["changed block", "changed state"]`; and the unfiltered `allEntries()` must return every payload in `Kind` declaration order. The case proves grouping does not lose entries and that `allEntries` is a pure projection over the stored subgroups.

---

## 10. `run()`

```java
private static void run(String name, Runnable test)
```

Runs `test.run()` and prints `[PASS] ` plus the case name to standard output. A `Throwable` from the body is caught, `[FAIL] ` plus the name is printed to standard error, and the throwable is rethrown so the suite stops. Because `Runnable.run()` declares no checked exceptions, the rethrow only ever carries unchecked failures; there is no stack-trace printing here, unlike `IntegrationTestSupport.run`.

---

## 11. `assertEquals()`

```java
private static void assertEquals(Object expected, Object actual, String message)
```

Compares `expected.equals(actual)` and throws `AssertionError` with the case message followed by ` expected <...> but was <...>` on mismatch. It is a minimal local assertion so this suite does not depend on `IntegrationTestSupport`; it is not null-safe, since a `null` expected value would throw `NullPointerException`, and the suite only passes non-null anchors, lists, and sizes.
