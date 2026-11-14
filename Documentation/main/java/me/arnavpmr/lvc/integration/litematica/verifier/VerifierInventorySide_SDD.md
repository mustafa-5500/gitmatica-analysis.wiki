# VerifierInventorySide — Software Detailed Design

> **API Documentation:** [VerifierInventorySide.md](./VerifierInventorySide.md)  
> **Source File:** [VerifierInventorySide.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventorySide.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `ofBlockEntity()`](#6-ofblockentity)
- [7. `ofContainer()` (InventoryOverlayType)](#7-ofcontainer-inventoryoverlaytype)
- [8. `ofContainer()` (VerifierInventorySide)](#8-ofcontainer-verifierinventoryside)
- [9. `copyInventory()`](#9-copyinventory)
- [10. `getDisabledSlots()`](#10-getdisabledslots)
- [11. `inventory()`](#11-inventory)
- [12. `type()`](#12-type)
- [13. `properties()`](#13-properties)
- [14. `disabledSlots()`](#14-disabledslots)


## Usage

`VerifierInventorySide` is the per-side adapter between the two worlds an inventory mismatch touches: schematic block-entity NBT or a live world block entity on one side, and Malilib's inventory overlay renderer on the other. `GitmaticaVerifierState.compareInventory` creates both sides with `ofBlockEntity` during a verifier scan, `VerifierInventoryLookup` creates the schematic side and merges double chests through the template overload, and `VerifierInventoryOverlay` wraps the open container screen the same way. The object has no lifecycle or cleanup; it is created on the client thread, read immediately by `VerifierInventoryPreview` and the renderer, and discarded with the mismatch that owns it. Only `ofBlockEntity` isolates itself from later world changes; the `ofContainer` factories deliberately keep a live view for the screen overlay.

---

## 1. Overview

An inventory mismatch has to be compared and drawn, and those two jobs want different things from a container. Comparison wants a frozen set of stacks that will not change while the verifier walks a placement; drawing wants the real container, the Malilib type that decides the overlay geometry, and the disabled-slot mask that some blocks (crafters) carry. `VerifierInventorySide` bundles all four pieces so that a single object can be handed to the comparison, the tooltip renderer, and the slot overlay without each of them re-deriving metadata from a `BlockEntity`.

The key design decision is the private constructor plus three factories: the factory, not the caller, decides whether the container is snapshotted. `ofBlockEntity` builds the snapshot path: it saves the block entity with full metadata, converts the tag to Malilib's `CompoundData`, and reloads a detached `BlockEntity` via `BlockEntity.loadStatic`, using that reloaded container when possible and a `SimpleContainer` deep copy otherwise. The two `ofContainer` overloads skip the snapshot and wrap a live container, inheriting layout metadata either from an explicit type or from a template side. Invariants: the disabled-slot set is always unmodifiable and copied; `data` is never `null` for factory-built instances; and `type` is whatever detection or the caller produced, so it may differ from what a strict NBT re-read would yield.

Collaborators: `InventoryOverlay` and `InventoryOverlayType` for layout and type detection, `DataBlockUtils` and `BlockUtils` for crafter disabled slots, `DataConverterNbt` for the vanilla-to-Malilib tag conversion, and `VerifierInventoryPreview`, which consumes `inventory()` and the slot stacks.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierInventorySide.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventorySide.java
skinparam packageStyle rectangle

rectangle "VerifierInventorySide.java" <<FileLevel>> as file_VerifierInventorySide {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_VerifierInventorySide {
    component "VerifierInventorySide.java::<b>VerifierInventorySide()</b>" <<FunctionLevel>> as m_1
    component "VerifierInventorySide.java::<b>copyInventory()</b>" <<FunctionLevel>> as m_2
    component "VerifierInventorySide.java::<b>disabledSlots()</b>" <<FunctionLevel>> as m_3
    component "VerifierInventorySide.java::<b>getDisabledSlots()</b>" <<FunctionLevel>> as m_4
    component "VerifierInventorySide.java::<b>inventory()</b>" <<FunctionLevel>> as m_5
    component "VerifierInventorySide.java::<b>ofBlockEntity()</b>" <<FunctionLevel>> as m_6
    component "VerifierInventorySide.java::<b>ofContainer()</b>" <<FunctionLevel>> as m_7
    component "VerifierInventorySide.java::<b>properties()</b>" <<FunctionLevel>> as m_8
    component "VerifierInventorySide.java::<b>type()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "of()" as ext_1

m_4 --> ext_1
m_4 <--> m_4
m_6 <--> m_2
m_6 --> m_1
m_6 <--> m_4
m_7 --> m_1
@enduml
```

PlantUML sources: [light theme](VerifierInventorySide_decomposition_light.puml) · [dark theme](VerifierInventorySide_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.verifier;
```

```java
import java.util.Collections;
import java.util.HashSet;
import java.util.Set;
import javax.annotation.Nullable;
import net.minecraft.core.RegistryAccess;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.world.Container;
import net.minecraft.world.SimpleContainer;
import net.minecraft.world.level.block.entity.BlockEntity;
import net.minecraft.world.level.block.entity.CrafterBlockEntity;
import fi.dy.masa.malilib.render.InventoryOverlay;
import fi.dy.masa.malilib.render.InventoryOverlay.InventoryProperties;
import fi.dy.masa.malilib.render.InventoryOverlayType;
import fi.dy.masa.malilib.util.data.DataBlockUtils;
import fi.dy.masa.malilib.util.data.tag.CompoundData;
import fi.dy.masa.malilib.util.data.tag.converter.DataConverterNbt;
import fi.dy.masa.malilib.util.game.BlockUtils;
```

- `java.util.Collections`, `java.util.HashSet`, `java.util.Set`  -  defensive, unmodifiable copy of the disabled-slot indices.
- `javax.annotation.Nullable`  -  marks `ofBlockEntity`, the only factory that can fail to produce a side.
- `net.minecraft.core.RegistryAccess`  -  required by both `saveWithFullMetadata` and `BlockEntity.loadStatic`.
- `net.minecraft.nbt.CompoundTag`  -  the full-metadata snapshot that is converted to Malilib data.
- `net.minecraft.world.Container`, `SimpleContainer`  -  the slot contract and the fallback deep-copy container.
- `net.minecraft.world.level.block.entity.BlockEntity`, `CrafterBlockEntity`  -  the snapshot source, the static reload, and the live crafter fallback for disabled slots.
- `fi.dy.masa.malilib.render.InventoryOverlay`, `InventoryOverlay.InventoryProperties`, `InventoryOverlayType`  -  type detection, the property lookup used by `properties()`, and the layout type stored on the side.
- `fi.dy.masa.malilib.util.data.DataBlockUtils`  -  reads disabled slots from `CompoundData`.
- `fi.dy.masa.malilib.util.data.tag.CompoundData`  -  the Malilib data snapshot stored in `data`.
- `fi.dy.masa.malilib.util.data.tag.converter.DataConverterNbt`  -  converts the vanilla tag into `CompoundData`.
- `fi.dy.masa.malilib.util.game.BlockUtils`  -  reads disabled slots directly from a live `CrafterBlockEntity`.

Both Minecraft and Malilib types appear in the class, so this is deliberately a client/integration-layer type rather than a storage-layer abstraction.

---

## 3. Class Declaration

```java
public class VerifierInventorySide
{
```

A plain, non-`final` class with a private constructor and four final fields, so the only way to obtain an instance is one of the three static factories. It implements no interface and has no lifecycle method: the ownership of the wrapped `Container` stays with the caller, and the side never closes or clears it.

---

## 4. Instance Fields

```java
private final Container inventory;
private final InventoryOverlayType type;
private final CompoundData data;
private final Set<Integer> disabledSlots;
```

| Field | Type | Description |
|-------|------|-------------|
| `inventory` | `Container` | Slot source; a detached copy for the `ofBlockEntity` path, or the caller's live container for the `ofContainer` paths. |
| `type` | `InventoryOverlayType` | Layout type used by `properties()` and by the overlay renderer; never re-detected after construction. |
| `data` | `CompoundData` | Block-entity data for disabled-slot resolution; empty, shared with a template, or a full metadata snapshot. |
| `disabledSlots` | `Set<Integer>` | Unmodifiable copy of the disabled indices; empty unless the side is a crafter with disabled slots. |

---

## 5. Constructor

```java
private VerifierInventorySide(Container inventory, InventoryOverlayType type, CompoundData data, Set<Integer> disabledSlots)
```

Assigns the container, type, and data directly, then replaces the caller's disabled-slot set with `Collections.unmodifiableSet(new HashSet<>(disabledSlots))`. The copy makes the field independent of the set returned by `DataBlockUtils`/`BlockUtils` and prevents the overlay from modifying it; it is also the only argument that can fail in the constructor, since `new HashSet<>(null)` throws `NullPointerException`. No other validation, normalisation, or side effect occurs; in particular the constructor never copies the container, because that decision belongs to the factory.

---

## 6. `ofBlockEntity()`

```java
@Nullable
public static VerifierInventorySide ofBlockEntity(BlockEntity blockEntity, RegistryAccess registryAccess)
```

The snapshot path, in order: reject anything that is not a `Container` with `null`; call `blockEntity.saveWithFullMetadata(registryAccess)` to obtain a `CompoundTag` that includes the block-entity id and position; convert it with `DataConverterNbt.fromVanillaCompound(tag)`; reload a detached instance with `BlockEntity.loadStatic(blockEntity.getBlockPos(), blockEntity.getBlockState(), tag, registryAccess)`. If the reloaded object is a `Container` it becomes the side's inventory, otherwise the code falls back to `copyInventory((Container) blockEntity)`; this also covers a `null` return from `loadStatic`. The overlay type is then detected from the original block entity via `InventoryOverlay.getBestInventoryType((Container) blockEntity, data)`, and `getDisabledSlots(inventory, data, type)` resolves the disabled set. Because both the data and the reloaded inventory come from the same tag, the result is a consistent point-in-time view; if `loadStatic` fails, the inventory is a copy of live state while `data` still reflects the saved tag.

---

## 7. `ofContainer()` (InventoryOverlayType)

```java
public static VerifierInventorySide ofContainer(Container inventory, InventoryOverlayType type)
```

The minimal factory: stores the caller's container, the given type, a fresh empty `CompoundData`, and `Set.of()`. Nothing is validated or copied, so the side is a live view whose `data` carries no block-entity information; `getDisabledSlots` is never consulted, which means a crafter wrapped this way loses its disabled-slot mask. `VerifierInventoryOverlay` uses it only when neither a schematic side nor a block-entity template is available to supply better metadata.

---

## 8. `ofContainer()` (VerifierInventorySide)

```java
public static VerifierInventorySide ofContainer(Container inventory, VerifierInventorySide template)
```

The metadata-inheriting factory: builds a side over `inventory` using `template.type`, `template.data`, and `template.disabledSlots`. The template's own container is not touched, and the template's `CompoundData` instance is shared rather than cloned, which is safe because `CompoundData` is only read here. This is how a merged double chest keeps the layout and disabled slots of one of its halves, and how an open container screen keeps the type and mask of the block entity it matches.

---

## 9. `copyInventory()`

```java
private static Container copyInventory(Container inventory)
```

Allocates a `SimpleContainer` with the source's container size and copies every slot with `inventory.getItem(i).copy()`, returning the result as a `Container`. The per-stack `copy()` matters: `SimpleContainer` would otherwise keep the same `ItemStack` instances, so later changes to the live stack could alter the reported comparison. The method is used only by `ofBlockEntity`, both when the NBT reload yields a non-container and when it yields `null`.

---

## 10. `getDisabledSlots()`

```java
private static Set<Integer> getDisabledSlots(Container inventory, CompoundData data, InventoryOverlayType type)
```

Guards on the layout type first: anything other than `InventoryOverlayType.CRAFTER` returns `Set.of()`, so the common chest/barrel/shulker case never touches data. For a crafter it prefers `DataBlockUtils.getDisabledSlots(data)` when `data` is non-`null` and not empty, because that copy works for both a schematic-side crafter (which exists only in NBT) and a saved world block entity. If the data is empty it tries the live container: a `CrafterBlockEntity` is passed to `BlockUtils.getDisabledSlots(cbe)`, which reads the block entity's own state. Anything else returns `Set.of()`, which makes the method total and keeps the constructor's unmodifiable copy simple.

---

## 11. `inventory()`

```java
public Container inventory()
```

Returns the recorded container. Callers that need a snapshot must recognise which factory produced the side: an `ofBlockEntity` side yields the reloaded or deep-copied container, while an `ofContainer` side yields the live container and every `getItem` observes current state. The accessor itself performs no copying, so the returned reference should be treated as read-only by consumers such as `VerifierInventoryPreview`.

---

## 12. `type()`

```java
public InventoryOverlayType type()
```

Returns the stored layout type without re-detecting it. The overlay uses it both for the background/slot grid and to obtain `properties()`, and `getDisabledSlots` already consumed it at construction, so changing the container after construction cannot change the type reported here.

---

## 13. `properties()`

```java
public InventoryProperties properties()
```

Calls `InventoryOverlay.getInventoryPropsTemp(this.type, this.inventory.getContainerSize())` on every invocation, so the geometry always matches the current container size and the stored type. The delegate is Malilib's temporary-properties accessor, meant to be consumed immediately rather than retained; callers such as the overlay's `SideMetrics.of` copy `width`, `height`, `slotsPerRow`, `slotOffsetX`, `slotOffsetY`, and `totalSlots` into their own record at once. The method has no caching and no side effects of its own.

---

## 14. `disabledSlots()`

```java
public Set<Integer> disabledSlots()
```

Returns the unmodifiable set created by the constructor. The overlay forwards it to `InventoryOverlay.renderInventoryStacks` so that disabled crafter slots are drawn as locked, and reads it even when it is empty. Because the constructor copied the set, the returned value is stable for the lifetime of the side and cannot be mutated by callers.
