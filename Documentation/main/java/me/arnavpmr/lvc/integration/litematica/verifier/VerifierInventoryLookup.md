# VerifierInventoryLookup

> **Software Detailed Documentation:** [VerifierInventoryLookup_SDD.md](./VerifierInventoryLookup_SDD.md)  
> **Source File:** [VerifierInventoryLookup.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryLookup.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [getSchematicInventory](#getschematicinventory)
- [getSchematicInventoryInternal](#getschematicinventoryinternal)
- [merge](#merge)
- [getChestType](#getchesttype)
- [getLocalPlacementPos](#getlocalplacementpos)
- [LocalPlacementPos (record)](#localplacementpos-record)
- [blockState](#blockstate)
- [See Also](#see-also)


## Usage

`VerifierInventoryLookup` answers one question for the inventory overlay: given a world block position and its state, what inventory does the schematic expect there? It is a stateless static helper; `VerifierInventoryOverlay.bindOpenContainer` calls `getSchematicInventory` when a container screen opens, and the returned [`VerifierInventorySide`](./VerifierInventorySide.md) becomes the expected side of the preview. The lookup reads Litematica's placement manager and the schematic's stored block-entity NBT, not the live block entity's contents, and it requires `Minecraft.getInstance().level` for registry access and for double-chest neighbor lookup. An empty `Optional` means the position is not covered by a placement, has no stored block entity, or does not resolve to a container block entity.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierInventoryLookup.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## getSchematicInventory

### Signature
```java
public static Optional<VerifierInventorySide> getSchematicInventory(BlockPos worldPos, BlockState worldState)
```

### Description
Resolves the expected inventory at a world position. When `getChestType(worldState)` returns `SINGLE` — a single chest or any non-chest block — the call is delegated directly to `getSchematicInventoryInternal`. For a chest, the method requires a client level, finds the connected half with `ChestBlock.getConnectedDirection(worldState)`, and resolves both halves; if both are missing it returns empty, otherwise each missing half is replaced by a `SimpleContainer(27)` so the merged container keeps a full double-chest slot layout. The two halves are merged in an order chosen by `ChestType` (`RIGHT` merges the clicked half first, otherwise the adjacent half first), the template is taken from the first side that resolved, and the merged copy is wrapped with `VerifierInventorySide.ofContainer(merged, template)`. The final `if (getChestType(adjacentState) != ChestType.SINGLE)` is redundant: both of its branches return the same `Optional.of(VerifierInventorySide.ofContainer(merged, template))`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `BlockPos` | Clicked block position in the client world. |
| `worldState` | `BlockState` | State at that position; controls the chest lookup and must be the state the caller read from the level. |

### Returns
`Optional<VerifierInventorySide>`  -  expected inventory side, empty when no placement or stored block entity resolves.

---

## getSchematicInventoryInternal

### Signature
```java
private static Optional<VerifierInventorySide> getSchematicInventoryInternal(BlockPos worldPos)
```

### Description
Maps the world position to a schematic-local position with `getLocalPlacementPos`, reads the region's block-entity map with `SchematicPlacement.getSchematic().getBlockEntityMapForRegion(region)`, and looks up the local position's `CompoundTag`. When the NBT and the client level exist, it reconstructs a detached block entity with `BlockEntity.loadStatic(localPos, blockState, nbt, level.registryAccess())` and converts it through `VerifierInventorySide.ofBlockEntity`. Every missing layer — placement, region block-entity map, NBT, level, deserialization result, or non-container block entity — collapses to `Optional.empty()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `BlockPos` | World position to resolve. |

### Returns
`Optional<VerifierInventorySide>`  -  expected side built from the schematic's stored block entity, or empty.

---

## merge

### Signature
```java
private static SimpleContainer merge(Container first, Container second)
```

### Description
Creates a `CompoundContainer` over the two containers, allocates a `SimpleContainer` of the combined size, and copies every stack with `getItem(i).copy()` into it. The returned container is therefore detached from both inputs: later mutations of either half do not affect it, and the copy carries full item components. `CompoundContainer` requires both arguments non-null, and the resulting slot order is `first`'s slots followed by `second`'s.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `first` | `Container` | Container whose slots are copied first in the concatenation. |
| `second` | `Container` | Container whose slots follow `first`. |

### Returns
`SimpleContainer`  -  mutable copy of the concatenated inventory.

---

## getChestType

### Signature
```java
private static ChestType getChestType(BlockState state)
```

### Description
Returns `ChestType.SINGLE` when the state's block is not a `ChestBlock`; otherwise it returns `state.getValue(ChestBlock.TYPE)`. This makes every non-chest container (barrels, shulker boxes, hoppers, and so on) take the single-inventory path, while both regular and trapped chests are read from their `TYPE` property.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `state` | `BlockState` | World block state being classified. |

### Returns
`ChestType`  -  the chest connection type, or `SINGLE` for non-chest blocks.

---

## getLocalPlacementPos

### Signature
```java
private static Optional<LocalPlacementPos> getLocalPlacementPos(BlockPos worldPos)
```

### Description
Finds the placement part covering `worldPos` and converts it to schematic coordinates. It sorts `getAllPlacementsTouchingChunk(worldPos)` so parts of the currently selected placement come first (the comparator key is `part.getPlacement() != selectedPlacement`, and the sort is stable), then takes the first part whose `getBox().contains(worldPos)` is true. For that part it resolves the sub-region name, the region's `LitematicaBlockStateContainer`, and the relative sub-region placement, and calls `SchematicUtils.getSchematicContainerPositionFromWorldPosition` to map the world position through the placement's rotation, mirror, and offset. The relative placement is wrapped in `Objects.requireNonNull(..., "Missing sub-region placement")`, so an inconsistent placement throws `NullPointerException` with that message instead of returning empty; no check is made on the returned container, and a `null` container would fail inside `SchematicUtils`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `BlockPos` | World position to localize. |

### Returns
`Optional<LocalPlacementPos>`  -  schematic-local position plus its region and placement, or empty when no part covers the position.

---

## LocalPlacementPos (record)

### Signature
```java
private record LocalPlacementPos(BlockPos pos, String region, SchematicPlacement placement)
```

### Description
Private carrier produced only by `getLocalPlacementPos`. It bundles the three values needed to read the schematic's block-state container: the schematic-local position, the sub-region name, and the owning placement. The record has no compact constructor, so the components are stored as given and not null-checked; `pos` is schematic-local, not a world coordinate.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Schematic-local position inside `region`. |
| `region` | `String` | Sub-region name used for container and block-entity lookups. |
| `placement` | `SchematicPlacement` | Placement that owns the region. |

### Returns
`LocalPlacementPos` instance.

---

## blockState

### Signature
```java
public BlockState blockState()
```

### Description
Reads the schematic block state at `pos` from `placement.getSchematic().getSubRegionContainer(region).get(pos.getX(), pos.getY(), pos.getZ())`. The result is the expected state stored in the schematic, not the world state, and it is used as the block state when reconstructing the block entity with `BlockEntity.loadStatic` in `getSchematicInventoryInternal`. A missing sub-region container would throw `NullPointerException`; the method itself performs no bounds or null checks.

### Parameters
None.

### Returns
`BlockState`  -  schematic state at the recorded local position.

---

## See Also

- **Software Detailed Design:** [VerifierInventoryLookup_SDD.md](./VerifierInventoryLookup_SDD.md)
