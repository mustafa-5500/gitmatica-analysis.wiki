# VerifierInventoryLookup — Software Detailed Design

> **API Documentation:** [VerifierInventoryLookup.md](./VerifierInventoryLookup.md)  
> **Source File:** [VerifierInventoryLookup.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryLookup.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `getSchematicInventory()`](#4-getschematicinventory)
- [5. `getSchematicInventoryInternal()`](#5-getschematicinventoryinternal)
- [6. `merge()`](#6-merge)
- [7. `getChestType()`](#7-getchesttype)
- [8. `getLocalPlacementPos()`](#8-getlocalplacementpos)
- [9. `LocalPlacementPos` (record)](#9-localplacementpos-record)
- [10. `blockState()`](#10-blockstate)


## Usage

The class is called from `VerifierInventoryOverlay.bindOpenContainer` when a container screen opens on a block that was just clicked. `getSchematicInventory` runs once per binding attempt on the client thread, reads Litematica's placement manager (preferring the selected placement) and the schematic's block-entity NBT, and returns the expected side that the overlay keeps as `boundExpected`. Nothing is cached: every call re-walks the placement manager, re-reads the region block-entity map, and re-deserializes the block entity, so the result always reflects the current placement selection and schematic contents. The class holds no state, has no lifecycle, and touches neither the live block entity nor the schematic data structures.

---

## 1. Overview

The overlay needs two inventories for a diff: the live container behind the open menu and the inventory the schematic says should be there. The live one comes from `Container` slots; the expected one has to be reconstructed from Litematica's schematic, which stores block entities as `CompoundTag` per sub-region. `VerifierInventoryLookup` performs that reconstruction. It resolves which placement part covers the clicked world position, maps the position into the region's local coordinates through the placement transform, loads a detached `BlockEntity` from the stored tag, and wraps it as a [`VerifierInventorySide`](./VerifierInventorySide.md) so it can be compared and rendered with the same code path as the live container.

Double chests complicate this because a Minecraft double chest is two block entities with 27 slots each, while the overlay shows one 54-slot inventory. `getSchematicInventory` therefore resolves both halves, substitutes an empty 27-slot container for a half whose schematic block entity is missing, and merges them in an order driven by the clicked half's `ChestType`. The invariants are: the result is either empty or a fully formed side; the returned inventory is either a reloaded copy or a merged `SimpleContainer`, never the schematic's own structure; and no method mutates the placement, the schematic, or the world. The final `if` in `getSchematicInventory` is a leftover with identical branches and does not affect behavior.

Nested types: `LocalPlacementPos`  -  private record `(BlockPos pos, String region, SchematicPlacement placement)` that carries the schematic-local coordinates and region identity needed to read the block state and block-entity tag; its only extra method is `blockState()`.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierInventoryLookup.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryLookup.java
skinparam packageStyle rectangle

rectangle "VerifierInventoryLookup.java" <<FileLevel>> as file_VerifierInventoryLookup {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_VerifierInventoryLookup {
    component "VerifierInventoryLookup.java::<b>LocalPlacementPos()</b>" <<FunctionLevel>> as m_1
    component "VerifierInventoryLookup.java::<b>blockState()</b>" <<FunctionLevel>> as m_2
    component "VerifierInventoryLookup.java::<b>getChestType()</b>" <<FunctionLevel>> as m_3
    component "VerifierInventoryLookup.java::<b>getLocalPlacementPos()</b>" <<FunctionLevel>> as m_4
    component "VerifierInventoryLookup.java::<b>getSchematicInventory()</b>" <<FunctionLevel>> as m_5
    component "VerifierInventoryLookup.java::<b>getSchematicInventoryInternal()</b>" <<FunctionLevel>> as m_6
    component "VerifierInventoryLookup.java::<b>merge()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "contains()" as ext_3
cloud "empty()" as ext_5
cloud "getInstance()" as ext_6
cloud "getPlacement()" as ext_2
cloud "getValue()" as ext_1
cloud "of()" as ext_4
cloud "ofBlockEntity()" as ext_10
cloud "ofContainer()" as ext_7
cloud "placement()" as ext_8
cloud "pos()" as ext_9

m_1 <--> m_2
m_3 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_4 <--> m_1
m_4 --> ext_5
m_5 <--> m_3
m_5 <--> m_6
m_5 --> ext_6
m_5 --> ext_5
m_5 <--> m_7
m_5 --> ext_4
m_5 --> ext_7
m_6 <--> m_4
m_6 --> ext_5
m_6 --> ext_8
m_6 --> ext_9
m_6 --> ext_6
m_6 <--> m_2
m_6 --> ext_10
@enduml
```

PlantUML sources: [light theme](VerifierInventoryLookup_decomposition_light.puml) · [dark theme](VerifierInventoryLookup_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.verifier;
```

```java
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Optional;
import javax.annotation.Nullable;
import net.minecraft.client.Minecraft;
import net.minecraft.core.BlockPos;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.world.CompoundContainer;
import net.minecraft.world.Container;
import net.minecraft.world.SimpleContainer;
import net.minecraft.world.level.block.ChestBlock;
import net.minecraft.world.level.block.entity.BlockEntity;
import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.level.block.state.properties.ChestType;
import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.schematic.container.LitematicaBlockStateContainer;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacementManager;
import fi.dy.masa.litematica.util.PositionUtils;
import fi.dy.masa.litematica.util.SchematicUtils;
```

- `Comparator`, `List`, `Map`  -  ordering the candidate placement parts and holding the schematic's per-position block-entity map.
- `Objects`  -  the `requireNonNull` guard on the relative sub-region placement.
- `Optional`  -  the public failure channel, used instead of exceptions for missing placement/NBT/block-entity data.
- `Minecraft`  -  the client level for `getBlockState`, registry access, and the double-chest neighbor check.
- `BlockPos`, `CompoundTag`, `BlockState`, `ChestType`, `BlockEntity`, `Container`, `SimpleContainer`, `CompoundContainer`, `ChestBlock`  -  coordinate math, stored block-entity tags, chest classification, detached block-entity loading, and the merged inventory.
- Litematica (`DataManager`, `SchematicPlacementManager`, `SchematicPlacement`, `LitematicaBlockStateContainer`, `SchematicUtils`)  -  the placement manager, its `PlacementPart` candidate list, region containers, and the world-to-schematic position transform.
- `javax.annotation.Nullable` and `PositionUtils` are imported but never used: no member in this file carries `@Nullable`, and `PositionUtils` has no call site. They are harmless leftovers, not part of the design.

---

## 3. Class Declaration

```java
public class VerifierInventoryLookup
{
```

An ordinary public class with only static methods and no fields, so it is a pure namespace; the implicit public constructor is not used and not documented. It is not `final`, but nothing extends it and no instance state exists to share. Because the methods are static, they can be called from the render path without constructing or caching a lookup object.

---

## 4. `getSchematicInventory()`

```java
public static Optional<VerifierInventorySide> getSchematicInventory(BlockPos worldPos, BlockState worldState)
```

The method is the public entry point and the only place that knows about double chests:

1. `getChestType(worldState)` classifies the clicked block. `SINGLE` (including every non-chest block) delegates straight to `getSchematicInventoryInternal(worldPos)` and returns its result.
2. For a double chest, a missing client level makes the method return `Optional.empty()`, because both the neighbor state and the registry access would be unavailable.
3. `worldPos.relative(ChestBlock.getConnectedDirection(worldState))` finds the other half, and `Minecraft.getInstance().level.getBlockState(adjacent)` reads its state.
4. Both halves are resolved independently with `getSchematicInventoryInternal`. If both are empty the method returns empty.
5. `first.or(...)` and `second.or(...)` substitute a `new SimpleContainer(27)` for each unresolvable half, so the merged container always has 54 slots and slot indices match the opened menu.
6. `merge` is called with the clicked half first when `type == ChestType.RIGHT` and with the adjacent half first otherwise, so the concatenation order is driven by the clicked half's chest type rather than a fixed left/right rule.
7. `first.or(() -> second).orElse(null)` picks the template side, and the merged copy is wrapped by `VerifierInventorySide.ofContainer(merged, template)`.

The `if (getChestType(adjacentState) != ChestType.SINGLE)` block at the end has two identical `return Optional.of(...)` branches, so the adjacent state check is dead code. The template carries the overlay type, compound data, and disabled-slot set of the first resolvable half; the merged inventory supplies only the contents.

---

## 5. `getSchematicInventoryInternal()`

```java
private static Optional<VerifierInventorySide> getSchematicInventoryInternal(BlockPos worldPos)
```

The resolution chain is deliberately layered so each missing piece yields `Optional.empty()` rather than an exception:

1. `getLocalPlacementPos(worldPos)` returns the covering placement part; empty if none.
2. `placement.getSchematic().getBlockEntityMapForRegion(region)` returns the region's `BlockPos -> CompoundTag` map; a `null` map is treated as empty.
3. The tag at the schematic-local position must exist, and `Minecraft.getInstance().level` must be non-null for registry access.
4. `BlockEntity.loadStatic(localPos, placementPos.blockState(), nbt, level.registryAccess())` rebuilds a detached block entity; a `null` result (unknown or invalid block-entity id) is treated as empty.
5. `VerifierInventorySide.ofBlockEntity(blockEntity, level.registryAccess())` returns `null` for a non-container block entity; `Optional.ofNullable` converts that to empty.

The `blockState()` supplied to `loadStatic` is the schematic's stored state, not the world state, so the reconstructed block entity uses the schematic's properties rather than whatever the current world block reports. The reloaded block entity is disconnected from the placement, so the caller cannot mutate the schematic through it.

---

## 6. `merge()`

```java
private static SimpleContainer merge(Container first, Container second)
```

Builds a `CompoundContainer` over the two inputs purely to obtain the combined size and a uniform `getItem` view over both, then allocates a `SimpleContainer` of that size and copies each stack with `.copy()`. Copying is the important part: `CompoundContainer` is a live view, while the overlay expects a stable inventory it can compare against the open menu without the schematic changing underneath it. The method assumes both arguments are non-null (`CompoundContainer` rejects null), and the copy preserves item components because `ItemStack.copy()` is a full copy. The concatenated order is `first` then `second`, which is why the caller controls argument order by chest type.

---

## 7. `getChestType()`

```java
private static ChestType getChestType(BlockState state)
```

Returns `ChestType.SINGLE` for any block that is not a `ChestBlock`, and otherwise reads the state's `ChestBlock.TYPE` property. `ChestBlock` covers both the normal and trapped chest classes, and `TYPE` is always present on those blocks, so `getValue` cannot fail for a state produced by a real chest. The helper is called twice in the double-chest path: once on the clicked state and once on the adjacent state (the latter only for the dead branch).

---

## 8. `getLocalPlacementPos()`

```java
private static Optional<LocalPlacementPos> getLocalPlacementPos(BlockPos worldPos)
```

Selects the placement part and maps the coordinate:

1. `DataManager.getSchematicPlacementManager()` supplies the manager; `getSelectedSchematicPlacement()` is the user's current selection, which may be `null`.
2. `getAllPlacementsTouchingChunk(worldPos)` is streamed and sorted with `Comparator.comparing(part -> part.getPlacement() != selectedPlacement)`. The boolean key puts parts of the selected placement first (`false` before `true`), and the stable sort preserves the manager's order inside each group.
3. The first part whose `part.getBox().contains(worldPos)` is true is chosen; parts are skipped otherwise, and the loop ends with `Optional.empty()` when nothing covers the position.
4. The part's placement, sub-region name, and sub-region container are read, and `placement.getRelativeSubRegionPlacement(region)` is passed through `Objects.requireNonNull(..., "Missing sub-region placement")`.
5. `SchematicUtils.getSchematicContainerPositionFromWorldPosition(worldPos, schematic, region, placement, relativePlacement, container)` performs the actual world-to-schematic transform (rotation, mirror, and offset) and its result becomes the record's `pos`.

No null check is performed on `getSubRegionContainer(region)`; a region name that no longer exists would surface as a `NullPointerException` inside `SchematicUtils` rather than as `Optional.empty()`. The selected-placement preference is a heuristic: when two overlapping placements cover the same block, the one the user is editing wins.

---

## 9. `LocalPlacementPos` (record)

```java
private record LocalPlacementPos(BlockPos pos, String region, SchematicPlacement placement)
```

A private tuple that exists so the nested helpers do not have to pass three parameters or recompute the placement transform. It stores the schematic-local `pos` exactly as returned by `SchematicUtils`, the region name used for both the block-state container and the block-entity map, and the owning placement. There is no compact constructor, so a caller could store a `null` component, but the only producer is `getLocalPlacementPos`, which fills all three. Record equality is generated from the components, and the record is never used as a map key.

| Component | Type | Description |
|-----------|------|-------------|
| `pos` | `BlockPos` | Schematic-local position inside the region. |
| `region` | `String` | Sub-region name for container and block-entity lookups. |
| `placement` | `SchematicPlacement` | Placement that owns the region. |

---

## 10. `blockState()`

```java
public BlockState blockState()
```

Reads `placement.getSchematic().getSubRegionContainer(region)` and indexes it with the record's local coordinates. The method is used only by `getSchematicInventoryInternal` as the state argument of `BlockEntity.loadStatic`; it returns the schematic's state and performs no bounds checking or null handling. A region whose container is absent, or a coordinate outside the region bounds, therefore fails with a `NullPointerException`/indexing error instead of being reported as a missing block entity; the caller's outer layers only guard the NBT and block-entity layers, not this read.
