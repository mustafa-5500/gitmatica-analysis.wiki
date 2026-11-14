# LvcVerifierHiddenMismatchIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcVerifierHiddenMismatchIntegrationTest.md](./LvcVerifierHiddenMismatchIntegrationTest.md)  
> **Source File:** [LvcVerifierHiddenMismatchIntegrationTest.java](../../../../../../../../../../src/integrationTest/java/fi/dy/masa/litematica/schematic/verifier/LvcVerifierHiddenMismatchIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `hiddenStateRestores()`](#6-hiddenstaterestores)
- [7. `inventoryMetadataUsesIdentity()`](#7-inventorymetadatausesidentity)
- [8. `inventoryPreviewsRequireInventorySubgroup()`](#8-inventorypreviewsrequireinventorysubgroup)
- [9. `removedContainersDiscardInventoryMismatches()`](#9-removedcontainersdiscardinventorymismatches)
- [10. `renderFiltersAreRevisioned()`](#10-renderfiltersarerevisioned)
- [11. `run()`](#11-run)
- [12. `assertEquals()`](#12-assertequals)
- [13. `assertTrue()`](#13-asserttrue)
- [14. `inventoryMismatches()`](#14-inventorymismatches)


## Usage

The suite is invoked from `LvcIntegrationTestSuite.runAll()`, where it also serves as the first suite in the process and therefore performs the Minecraft bootstrap that later suites rely on. It touches only the verifier sidecar and public Litematica data types, so it needs no schematic, world, or repository fixture. `runAll()` calls `SharedConstants.setVersion` and `Bootstrap.bootStrap()` directly, and every case runs synchronously on the calling thread.

---

## 1. Overview

`LvcVerifierHiddenMismatchIntegrationTest` exercises the Gitmatica-owned verifier state that sits beside Litematica's `SchematicVerifier`. The sidecar keeps two independent hidden categories (block mismatches and inventory mismatches), tracks which container position an inventory row belongs to without changing Litematica's `BlockMismatch` type, and publishes an immutable, revisioned render filter so the verifier can re-render only when the filter actually changes. The suite also covers the reporting path: `LvcVerifierDiffGroups.Entry` carries inventory rows, and `LvcChangeEntry.data(...)` must expose a `VerifierInventoryPreview` only for the `INVENTORIES_CHANGED` subgroup.

The class Javadoc states the constraint that shapes the test: "Exercises the addon-owned verifier sidecar without relying on fork-only constructors, enum constants, or package-private Litematica methods." It is placed in the Litematica verifier package but only constructs public `BlockMismatch` and `MismatchRenderPos` values and calls Gitmatica APIs. Hidden inventory rows are seeded through reflection because `GitmaticaVerifierState` has no public mutator for the visible map; all other state is driven through the public API.

Nested types:

- `ThrowingRunnable`  -  private functional interface with `void run() throws Exception`, so test lambdas can declare checked exceptions and `run` can rethrow them.

---

## Decomposition Diagram

Function-level call decomposition for `LvcVerifierHiddenMismatchIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/fi/dy/masa/litematica/schematic/verifier/LvcVerifierHiddenMismatchIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcVerifierHiddenMismatchIntegrationTest.java" <<FileLevel>> as file_LvcVerifierHiddenMismatchIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcVerifierHiddenMismatchIntegrationTest {
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>LvcVerifierHiddenMismatchIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>assertEquals()</b>" <<FunctionLevel>> as m_2
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>assertTrue()</b>" <<FunctionLevel>> as m_3
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>hiddenStateRestores()</b>" <<FunctionLevel>> as m_4
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>inventoryMetadataUsesIdentity()</b>" <<FunctionLevel>> as m_5
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>inventoryMismatches()</b>" <<FunctionLevel>> as m_6
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>inventoryPreviewsRequireInventorySubgroup()</b>" <<FunctionLevel>> as m_7
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>removedContainersDiscardInventoryMismatches()</b>" <<FunctionLevel>> as m_8
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>renderFiltersAreRevisioned()</b>" <<FunctionLevel>> as m_9
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>run()</b>" <<FunctionLevel>> as m_10
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "Entry()" as ext_13
cloud "VerifierInventoryPreview()" as ext_12
cloud "active()" as ext_23
cloud "build()" as ext_14
cloud "clearHiddenBlockMismatches()" as ext_6
cloud "clearRenderFilter()" as ext_25
cloud "copyWithCount()" as ext_9
cloud "data()" as ext_15
cloud "hasHiddenMismatches()" as ext_5
cloud "hasInventoryMismatch()" as ext_20
cloud "hideInventoryMismatch()" as ext_4
cloud "includes()" as ext_24
cloud "inventoryMismatch()" as ext_1
cloud "inventoryPosition()" as ext_11
cloud "inventoryPreview()" as ext_16
cloud "isInventoryMismatch()" as ext_10
cloud "of()" as ext_3
cloud "put()" as ext_18
cloud "rememberHiddenBlockMismatches()" as ext_2
cloud "remove()" as ext_8
cloud "removeInventoryMismatchIfContainerChanged()" as ext_19
cloud "renderFilter()" as ext_22
cloud "restoreHiddenInventoryMismatches()" as ext_7
cloud "setRenderFilter()" as ext_21
cloud "setValue()" as ext_17

m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_4 --> m_3
m_4 --> ext_5
m_4 --> ext_6
m_4 --> ext_7
m_4 --> ext_8
m_5 --> ext_1
m_5 --> ext_9
m_5 --> m_3
m_5 --> ext_10
m_5 --> m_2
m_5 --> ext_11
m_5 --> ext_8
m_7 --> ext_12
m_7 --> ext_1
m_7 --> ext_13
m_7 --> ext_3
m_7 --> ext_14
m_7 --> m_2
m_7 --> ext_15
m_7 --> ext_16
m_7 --> m_3
m_7 --> ext_8
m_8 --> ext_17
m_8 --> ext_1
m_8 <--> m_6
m_8 --> ext_18
m_8 --> ext_19
m_8 --> m_3
m_8 --> ext_20
m_8 --> ext_4
m_8 --> ext_7
m_8 --> ext_5
m_9 --> ext_3
m_9 --> m_3
m_9 --> ext_21
m_9 --> ext_22
m_9 --> ext_23
m_9 --> ext_24
m_9 --> m_2
m_9 --> ext_25
m_10 --> m_10
m_11 --> m_10
@enduml
```

PlantUML sources: [light theme](LvcVerifierHiddenMismatchIntegrationTest_decomposition_light.puml) · [dark theme](LvcVerifierHiddenMismatchIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package fi.dy.masa.litematica.schematic.verifier;
```

```java
import java.lang.reflect.Field;
import java.util.List;
import java.util.Map;

import net.minecraft.DetectedVersion;
import net.minecraft.SharedConstants;
import net.minecraft.core.BlockPos;
import net.minecraft.core.Direction;
import net.minecraft.server.Bootstrap;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.ChestBlock;
import net.minecraft.world.level.block.state.BlockState;

import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.BlockMismatch;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchRenderPos;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchType;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Group;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Kind;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.PositionedChange;
import me.arnavpmr.lvc.diff.LvcVerifierDiffGroups.Entry;
import me.arnavpmr.lvc.gui.widgets.LvcChangeEntry;
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifierState;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryPreview;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierMismatchMetadata;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierRenderFilter;
```

- `java.lang.reflect.Field`, `java.util.Map`  -  reflective access to the private inventory-mismatch map.
- `List`  -  block positions and render positions passed to the diff-group and filter APIs.
- `SharedConstants`, `DetectedVersion`, `Bootstrap`  -  one-time Minecraft registry bootstrap before block states are created.
- `BlockPos`, `Direction`, `Blocks`, `ChestBlock`, `BlockState`  -  chest mismatches, the rotated chest state, and the air state that removes a container.
- `BlockMismatch`, `MismatchRenderPos`, `MismatchType`  -  public Litematica verifier types used as row inputs.
- `LvcSpatialDiffGroups` and its `Group`/`Kind`/`PositionedChange` nested types  -  grouping a mismatch into a change-view row.
- `LvcVerifierDiffGroups.Entry`, `LvcChangeEntry`  -  the change-view entry and the projection whose inventory preview is asserted.
- `GitmaticaVerifierState`, `VerifierInventoryPreview`, `VerifierMismatchMetadata`, `VerifierRenderFilter`  -  the sidecar classes under test.

---

## 3. Class Declaration

```java
public final class LvcVerifierHiddenMismatchIntegrationTest
{
```

A `public final` class with only static members and a private constructor. The visibility differs from the other integration suites because `LvcIntegrationTestSuite`, which lives in `me.arnavpmr.lvc`, imports and calls this class across packages. Its source has a class Javadoc documenting the no-fork-only-API constraint.

---

## 4. Constructor

```java
private LvcVerifierHiddenMismatchIntegrationTest()
```

Empty private constructor that prevents instantiation of the static suite.

---

## 5. `runAll()`

```java
public static void runAll() throws Exception
```

Calls `SharedConstants.setVersion(DetectedVersion.BUILT_IN)` and `Bootstrap.bootStrap()` once, then runs the five cases in order through the local `run` helper, each with a human-readable display name. The bootstrap is required because the cases create `Blocks.CHEST`, `Blocks.AIR`, and `Blocks.FURNACE` block states, which need registered vanilla content.

---

## 6. `hiddenStateRestores()`

```java
private static void hiddenStateRestores()
```

Creates a fresh `GitmaticaVerifierState` and two `BlockPos` values, one for a block row and one for an inventory row. The block row is a `BlockMismatch(MismatchType.WRONG_BLOCK, null, null, 1)` remembered with `rememberHiddenBlockMismatches(Map.of(blockPosition, block))`; the inventory row is created with `VerifierMismatchMetadata.inventoryMismatch(null, null, inventoryPosition, null)` and hidden with `hideInventoryMismatch`. After both operations `hasHiddenMismatches()` must be true, which is what enables the `Reset Hidden` action. The test then calls `clearHiddenBlockMismatches()` and `restoreHiddenInventoryMismatches()` and requires `hasHiddenMismatches()` to become false, proving both categories are reset by the same action; it removes the inventory metadata afterwards to leave the sidecar clean.

---

## 7. `inventoryMetadataUsesIdentity()`

```java
private static void inventoryMetadataUsesIdentity()
```

Creates one inventory mismatch at `(7,8,9)` and derives two copies with `VerifierMismatchMetadata.copyWithCount`, count 1 and count 2. The source row must satisfy `isInventoryMismatch`, the count-1 copy must still report the same inventory position through `inventoryPosition`, and the count-2 aggregate must not report an inventory identity because it represents a merged row that can no longer point at a single container. Both the source and the singleton copy are removed at the end so the identity sidecar does not retain entries across cases.

---

## 8. `inventoryPreviewsRequireInventorySubgroup()`

```java
private static void inventoryPreviewsRequireInventorySubgroup()
```

Builds a chest mismatch at `(3,4,5)` with a `VerifierInventoryPreview` and wraps it in an `LvcVerifierDiffGroups.Entry` covering the same position. The entry is turned into a `Group` with `LvcSpatialDiffGroups.build(List.of(new PositionedChange<>(position, Kind.INVENTORIES_CHANGED, data))).getFirst()`. Projecting the group through `LvcChangeEntry.data(group, 1, Kind.INVENTORIES_CHANGED, data)` must return the original preview, while the same projection with `Kind.BLOCKS_REMOVED` must return `null`; this keeps container previews attached to inventory rows only.

---

## 9. `removedContainersDiscardInventoryMismatches()`

```java
private static void removedContainersDiscardInventoryMismatches() throws Exception
```

Seeds a visible inventory row directly into the state's private map with `inventoryMismatches(state).put(position, visible)` to simulate a row the verifier currently shows. Calling `removeInventoryMismatchIfContainerChanged(position, chest, rotatedChest)`, where the rotated state only changes `ChestBlock.FACING`, must keep the row because the container still exists. Calling it again with `Blocks.AIR.defaultBlockState()` must remove the row. The test then seeds a second row, hides it with `hideInventoryMismatch`, removes the container, and calls `restoreHiddenInventoryMismatches()`: neither `hasInventoryMismatch(position)` nor `hasHiddenMismatches()` may become true, so `Reset Hidden` cannot resurrect a mismatch for a container that no longer exists.

---

## 10. `renderFiltersAreRevisioned()`

```java
private static void renderFiltersAreRevisioned()
```

Creates a filter list containing `MismatchRenderPos(MismatchType.EXTRA, added)` and `MismatchRenderPos(MismatchType.WRONG_STATE, changed)`. `setRenderFilter(visible)` must return true, the stored filter must be active, `includes(EXTRA, added)` must pass, and `includes(MISSING, added)` must fail even though the position matches, because the filter is keyed by both type and position. Applying an equivalent filter must return false and leave `revision()` unchanged; applying a different filter must return true and advance the revision. `clearRenderFilter()` must then return true, leave the filter inactive, and make `includes` accept every mismatch.

---

## 11. `run()`

```java
private static void run(String name, ThrowingRunnable test) throws Exception
```

Runs the test body and prints `[PASS] ` plus the name on success. On a `Throwable` it prints `[FAIL] ` plus the name, rethrows the throwable unchanged when it is an `Exception`, and otherwise wraps it in a `RuntimeException`. It deliberately does not print a stack trace, unlike `IntegrationTestSupport.run`, so failing cases are reported by the outer suite runner.

---

## 12. `assertEquals()`

```java
private static void assertEquals(Object expected, Object actual, String message)
```

Compares with `expected.equals(actual)` and throws `AssertionError` with `message + " expected <" + expected + "> but was <" + actual + ">"` on mismatch. Because the call dereferences `expected`, a null expectation throws `NullPointerException`; all call sites pass concrete values such as `BlockPos` instances or revision numbers.

---

## 13. `assertTrue()`

```java
private static void assertTrue(boolean condition, String message)
```

Throws `AssertionError(message)` when the condition is false and otherwise returns immediately; it is the suite's minimal boolean assertion used for every non-equality check.

---

## 14. `inventoryMismatches()`

```java
@SuppressWarnings("unchecked")
private static Map<BlockPos, BlockMismatch> inventoryMismatches(GitmaticaVerifierState state) throws Exception
```

Obtains `GitmaticaVerifierState.class.getDeclaredField("inventoryMismatches")`, calls `setAccessible(true)`, and casts the field value to `Map<BlockPos, BlockMismatch>`. The unchecked cast is suppressed because the field's declared generic type is erased at runtime. This is the only reflection in the suite and it intentionally couples the test to the field name: a rename fails with `NoSuchFieldException`, which the declared `throws Exception` propagates so the case fails loudly instead of silently skipping coverage.
