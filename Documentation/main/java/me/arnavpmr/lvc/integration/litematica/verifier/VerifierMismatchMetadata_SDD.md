# VerifierMismatchMetadata — Software Detailed Design

> **API Documentation:** [VerifierMismatchMetadata.md](./VerifierMismatchMetadata.md)  
> **Source File:** [VerifierMismatchMetadata.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierMismatchMetadata.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `inventoryMismatch()`](#6-inventorymismatch)
- [7. `copyWithCount()`](#7-copywithcount)
- [8. `isInventoryMismatch()`](#8-isinventorymismatch)
- [9. `inventoryPosition()`](#9-inventoryposition)
- [10. `inventoryPreview()`](#10-inventorypreview)
- [11. `remove()`](#11-remove)


## Usage

`VerifierMismatchMetadata` is the bridge that lets Gitmatica's inventory mismatches travel inside Litematica's verifier collections, which only accept the mod's own `BlockMismatch` values. `GitmaticaVerifierState.compareInventory` creates each inventory mismatch through `inventoryMismatch` and stores the returned instance in its position-keyed maps; `MixinSchematicVerifier` re-checks `isInventoryMismatch` before delegating a hide operation, and `LvcVerifierDiffGroups` uses the same test to classify change-viewer entries. Lookups happen from verifier scan code, overlay rendering, and the change-viewer GUI, so every method is `synchronized`; the entries themselves are cleaned up explicitly with `remove` when `GitmaticaVerifierState` clears or replaces a position.

---

## 1. Overview

Litematica models a verifier result as an immutable `BlockMismatch` record and keeps its own mismatch bookkeeping. Gitmatica needs to hang extra data on a mismatch - the inventory's exact position and the precomputed [`VerifierInventoryPreview`](VerifierInventoryPreview.md) - but it must not modify, subclass, or replace Litematica's record, because the mod reads those values directly during its own overlay and count calculations. The chosen mechanism is a side table from mismatch instance to details, plus a small set of factory and lookup methods that enforce the association.

An `IdentityHashMap` is the critical choice. `BlockMismatch` is a value record: two different positions with the same mismatch type, expected state, and found state compare equal. An equality-keyed map would let metadata for one position leak onto an unrelated mismatch, and a lookup by a re-created record would silently succeed. Identity keys restrict the association to the one object handed out by `inventoryMismatch`, so a copied mismatch is never mistaken for an inventory mismatch. The cost is that the caller must retain that exact instance and must release it: the map holds strong keys, never evicts on its own, and relies on `remove` from `GitmaticaVerifierState.clear()` and `removeInventoryMismatch` to stay bounded.

Invariants: every stored position is immutable; a mismatch either has a complete `InventoryDetails` entry or none at all; `copyWithCount` never transfers details to a copy whose `count` is not `1`, so grouped entries cannot claim a single inventory; and all access is serialised on the class monitor.

Nested types:

- `InventoryDetails`  -  private record pairing the immutable `BlockPos position` with the `VerifierInventoryPreview preview`. It exists only as the map value, has no validation, and is never exposed: callers receive its components through `inventoryPosition`/`inventoryPreview`.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierMismatchMetadata.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierMismatchMetadata.java
skinparam packageStyle rectangle

rectangle "VerifierMismatchMetadata.java" <<FileLevel>> as file_VerifierMismatchMetadata {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_VerifierMismatchMetadata {
    component "VerifierMismatchMetadata.java::<b>InventoryDetails()</b>" <<FunctionLevel>> as m_1
    component "VerifierMismatchMetadata.java::<b>VerifierMismatchMetadata()</b>" <<FunctionLevel>> as m_2
    component "VerifierMismatchMetadata.java::<b>copyWithCount()</b>" <<FunctionLevel>> as m_3
    component "VerifierMismatchMetadata.java::<b>inventoryMismatch()</b>" <<FunctionLevel>> as m_4
    component "VerifierMismatchMetadata.java::<b>inventoryPosition()</b>" <<FunctionLevel>> as m_5
    component "VerifierMismatchMetadata.java::<b>inventoryPreview()</b>" <<FunctionLevel>> as m_6
    component "VerifierMismatchMetadata.java::<b>isInventoryMismatch()</b>" <<FunctionLevel>> as m_7
    component "VerifierMismatchMetadata.java::<b>remove()</b>" <<FunctionLevel>> as m_8
  }
}

cloud "position()" as ext_2
cloud "put()" as ext_1

m_3 --> ext_1
m_4 --> ext_1
m_4 --> m_1
m_5 --> ext_2
m_8 --> m_8
@enduml
```

PlantUML sources: [light theme](VerifierMismatchMetadata_decomposition_light.puml) · [dark theme](VerifierMismatchMetadata_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.verifier;
```

```java
import java.util.IdentityHashMap;
import java.util.Map;
import javax.annotation.Nullable;

import net.minecraft.core.BlockPos;
import net.minecraft.world.level.block.state.BlockState;

import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.BlockMismatch;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchType;
```

- `java.util.IdentityHashMap`, `java.util.Map`  -  the identity-keyed side table.
- `javax.annotation.Nullable`  -  marks the two lookup methods that return `null` for "not an inventory mismatch".
- `net.minecraft.core.BlockPos`  -  the recorded position and its immutable copy.
- `net.minecraft.world.level.block.state.BlockState`  -  the expected/found states passed into the new `BlockMismatch`.
- `SchematicVerifier.BlockMismatch`  -  the Litematica record used as the map key and the type of every method argument.
- `SchematicVerifier.MismatchType`  -  supplies `WRONG_STATE`, the only mismatch type Gitmatica creates for inventory differences.

The imports make this an integration-layer class with no independent state of its own beyond the map; it can only be used where Litematica's verifier types are on the classpath.

---

## 3. Class Declaration

```java
public final class VerifierMismatchMetadata
{
```

`final` with a private constructor and only static members: a non-instantiable side-table holder. It implements nothing and extends nothing; the only nested type is the private `InventoryDetails` record, which is an implementation detail rather than part of the contract.

---

## 4. Instance Fields

```java
private static final Map<BlockMismatch, InventoryDetails> INVENTORY_DETAILS;
```

| Field | Type | Description |
|-------|------|-------------|
| `INVENTORY_DETAILS` | `Map<BlockMismatch, InventoryDetails>` | Identity-keyed side table initialised to `new IdentityHashMap<>()`. Keys are strong references compared with `==`, so only the exact instances created by `inventoryMismatch` resolve; entries persist until `remove` is called. |

---

## 5. Constructor

```java
private VerifierMismatchMetadata()
```

The private no-op constructor only makes the class non-instantiable; the class has no instance state to initialise, since `INVENTORY_DETAILS` is a static initialiser field.

---

## 6. `inventoryMismatch()`

```java
public static synchronized BlockMismatch inventoryMismatch(
        BlockState expected,
        BlockState found,
        BlockPos position,
        VerifierInventoryPreview preview)
```

Creates `new BlockMismatch(MismatchType.WRONG_STATE, expected, found, 1)`, registers `new InventoryDetails(position.immutable(), preview)` under it, and returns it. `WRONG_STATE` is the type Gitmatica uses because the block itself matches and only the block entity's contents differ, and `count` is fixed at `1` because a single inventory corresponds to a single position; grouped counts are built later by `copyWithCount`. The method's result must be published into the verifier's own mismatch maps by the caller, or the metadata becomes unreachable while still occupying the identity map.

---

## 7. `copyWithCount()`

```java
public static synchronized BlockMismatch copyWithCount(BlockMismatch source, int count)
```

Rebuilds a mismatch from `source.mismatchType()`, `source.stateExpected()`, `source.stateFound()`, and the new `count`. It then looks up the source's details and copies them to the new instance only when the source had details **and** `count == 1`. The `count == 1` guard is the important one: `LvcVerifierDiffGroups` builds one representative entry for a group of equal mismatches across several positions, so a copy with a larger count stands for multiple inventories and must not claim the metadata of the one instance it was derived from. A source without metadata always yields a copy without metadata, and no entry is created for the copy in that case.

---

## 8. `isInventoryMismatch()`

```java
public static synchronized boolean isInventoryMismatch(BlockMismatch mismatch)
```

An identity-map `containsKey` test. It returns `false` for ordinary block mismatches, for content-equal copies, and for `null`. The two call sites depend on that strictness: `MixinSchematicVerifier.gitmatica$hideMismatch` separates inventory mismatches (hidden in `GitmaticaVerifierState`) from state mismatches (delegated to Litematica's `ignoreStateMismatch`), and `LvcVerifierDiffGroups.kindFor` maps metadata-carrying mismatches to `Kind.INVENTORIES_CHANGED`.

---

## 9. `inventoryPosition()`

```java
@Nullable
public static synchronized BlockPos inventoryPosition(BlockMismatch mismatch)
```

Fetches the details for the exact instance and returns their `position`, or `null` when no details are registered. The returned `BlockPos` was made immutable before storage, so it is safe to use as a key in the state maps; `GitmaticaVerifierState.hideInventoryMismatch` relies on this accessor to move the mismatch into its hidden map and to mark the corresponding chunk for an overlay rebuild.

---

## 10. `inventoryPreview()`

```java
@Nullable
public static synchronized VerifierInventoryPreview inventoryPreview(BlockMismatch mismatch)
```

Returns the stored preview for the exact instance, or `null`. This is the only path from a Litematica mismatch back to the slot-level detail: the change viewer calls it through `LvcChangeEntry.inventoryPreview()`, which then hands the preview to the overlay tooltip renderer. The preview is shared, not copied, and is treated as immutable by its readers.

---

## 11. `remove()`

```java
public static synchronized void remove(BlockMismatch mismatch)
```

Removes the identity-map entry for an instance and returns nothing; an unknown instance or `null` is a no-op. Because the map never evicts on its own and keys are strongly held, this is the only way entries disappear: `GitmaticaVerifierState.clear()` calls it for every visible and hidden inventory mismatch before clearing its maps, and `removeInventoryMismatch` calls it for the previous mismatch when a position is re-compared. Forgetting the call leaks the mismatch and its preview until the class loader is discarded.
