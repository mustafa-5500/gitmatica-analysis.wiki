# VerifierInventorySide

> **Software Detailed Documentation:** [VerifierInventorySide_SDD.md](./VerifierInventorySide_SDD.md)  
> **Source File:** [VerifierInventorySide.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventorySide.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [VerifierInventorySide (Constructor)](#verifierinventoryside-constructor)
- [ofBlockEntity](#ofblockentity)
- [ofContainer (InventoryOverlayType)](#ofcontainer-inventoryoverlaytype)
- [ofContainer (VerifierInventorySide)](#ofcontainer-verifierinventoryside)
- [copyInventory](#copyinventory)
- [getDisabledSlots](#getdisabledslots)
- [inventory](#inventory)
- [type](#type)
- [properties](#properties)
- [disabledSlots](#disabledslots)
- [See Also](#see-also)


## Usage

`VerifierInventorySide` describes one side of an inventory comparison: the container to read slots from, the Malilib `InventoryOverlayType` that decides how the overlay lays it out, the block-entity data needed for special inventories, and the set of slots the overlay must leave disabled. Three static factories cover the ways a side is obtained: `ofBlockEntity` snapshots a world or schematic block entity through NBT, `ofContainer(Container, InventoryOverlayType)` wraps a live container whose layout type is known, and `ofContainer(Container, VerifierInventorySide)` wraps a new container while reusing another side's layout metadata. [`GitmaticaVerifierState`](GitmaticaVerifierState.md) builds both sides of a comparison with `ofBlockEntity`, [`VerifierInventoryLookup`](VerifierInventoryLookup.md) uses the template overload to merge double chests, and [`VerifierInventoryOverlay`](VerifierInventoryOverlay.md) uses it for the container screen the player has open. The wrappers created by `ofContainer` are live views, so callers that need a stable comparison must use `ofBlockEntity` or copy the stacks first.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierInventorySide.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `inventory` (`Container`)  -  Container whose slots are compared and rendered; for `ofBlockEntity` this is the detached copy reloaded from NBT when that reload produced a container, otherwise a deep copy of the live container. Never `null` for instances built through the factories.
- `type` (`InventoryOverlayType`)  -  Malilib overlay layout type, either detected by `InventoryOverlay.getBestInventoryType` or supplied by the caller; drives background, slot count per row, and stack rendering.
- `data` (`CompoundData`)  -  Malilib data snapshot of the block entity. Empty for `ofContainer(Container, InventoryOverlayType)`, shared with the template for `ofContainer(Container, VerifierInventorySide)`, and the full `saveWithFullMetadata` payload for `ofBlockEntity`.
- `disabledSlots` (`Set<Integer>`)  -  Unmodifiable copy of the disabled slot indices, populated only for `InventoryOverlayType.CRAFTER`; empty for every other type. The copy is taken in the constructor, so later changes to the source set are not observed.

---

## VerifierInventorySide (Constructor)

### Signature
```java
private VerifierInventorySide(Container inventory, InventoryOverlayType type, CompoundData data, Set<Integer> disabledSlots)
```

### Description
Stores the container, type, and data by reference and defensively wraps the disabled-slot set with `Collections.unmodifiableSet(new HashSet<>(disabledSlots))`. The constructor is private so that every instance is created by a factory that knows whether the container should be copied; it performs no validation beyond that copy, so a `null` disabled-slot set fails immediately with a `NullPointerException` while a `null` container, type, or data only surfaces when the corresponding accessor is used.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `inventory` | `Container` | Container backing this side; stored as-is, not copied. |
| `type` | `InventoryOverlayType` | Overlay layout type; must be non-`null` for `properties()` and rendering. |
| `data` | `CompoundData` | Block-entity data used for disabled-slot resolution; the factories usually pass an empty instance rather than `null`. |
| `disabledSlots` | `Set<Integer>` | Slot indices to render disabled; copied and wrapped, must be non-`null`. |

### Returns
`VerifierInventorySide` instance.

---

## ofBlockEntity

### Signature
```java
@Nullable
public static VerifierInventorySide ofBlockEntity(BlockEntity blockEntity, RegistryAccess registryAccess)
```

### Description
Builds a point-in-time side from a block entity by saving it with full metadata, converting the tag to `CompoundData` via `DataConverterNbt.fromVanillaCompound`, and reloading a detached copy with `BlockEntity.loadStatic` at the same position, state, and registry access. The reloaded object is used when it is a `Container`; otherwise (including when `loadStatic` returns `null`) the method falls back to `copyInventory((Container) blockEntity)`. The overlay type is detected from the original block entity with `InventoryOverlay.getBestInventoryType`, and disabled slots are resolved afterwards with `getDisabledSlots`. Returns `null` immediately for a block entity that is not a `Container`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntity` | `BlockEntity` | Live block entity to snapshot; may be any type, but must be a `Container` for a side to be produced. |
| `registryAccess` | `RegistryAccess` | Registry access used both to save the full metadata and to reload the copy; must be non-`null`. |

### Returns
[`VerifierInventorySide`](VerifierInventorySide.md), or `null` when the block entity is not a container.

---

## ofContainer (InventoryOverlayType)

### Signature
```java
public static VerifierInventorySide ofContainer(Container inventory, InventoryOverlayType type)
```

### Description
Wraps a live container with an explicitly known layout type, an empty `CompoundData`, and no disabled slots. Nothing is copied, so the side observes every later slot change, and palette information that NBT would have carried is absent. It is the fallback used when an open container has neither a schematic counterpart nor a block-entity template to inherit metadata from.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `inventory` | `Container` | Container to wrap; stored by reference. |
| `type` | `InventoryOverlayType` | Layout type to render and measure the container with. |

### Returns
[`VerifierInventorySide`](VerifierInventorySide.md) instance.

---

## ofContainer (VerifierInventorySide)

### Signature
```java
public static VerifierInventorySide ofContainer(Container inventory, VerifierInventorySide template)
```

### Description
Wraps a new container while reusing the template's `type`, `data`, and `disabledSlots`, which is how a merged double chest or an open container screen keeps the layout and disabled-slot behaviour of the block entity it represents. The container is not copied and the template's `CompoundData` is shared, not cloned; the template's own container is untouched.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `inventory` | `Container` | Container to wrap; stored by reference. |
| `template` | [`VerifierInventorySide`](VerifierInventorySide.md) | Side whose layout metadata is reused; must be non-`null`. |

### Returns
[`VerifierInventorySide`](VerifierInventorySide.md) instance.

---

## copyInventory

### Signature
```java
private static Container copyInventory(Container inventory)
```

### Description
Deep-copies a container into a `SimpleContainer` of the same size, storing `inventory.getItem(i).copy()` for every slot. It is the fallback inside `ofBlockEntity` when the NBT reload does not yield a usable container, and it keeps the side detached from the live block entity so that later world changes cannot alter the comparison.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `inventory` | `Container` | Source container; read slot by slot, never written. |

### Returns
`Container`  -  a new `SimpleContainer` holding copied stacks.

---

## getDisabledSlots

### Signature
```java
private static Set<Integer> getDisabledSlots(Container inventory, CompoundData data, InventoryOverlayType type)
```

### Description
Resolves which slots the overlay must render as disabled. It returns `Set.of()` for every type other than `InventoryOverlayType.CRAFTER`; for a crafter it prefers `DataBlockUtils.getDisabledSlots(data)` when `data` is non-`null` and non-empty, falls back to `BlockUtils.getDisabledSlots(CrafterBlockEntity)` when the container itself is a `CrafterBlockEntity`, and otherwise returns `Set.of()`. Preferring the data snapshot is what lets a schematic-side crafter carry its disabled pattern without a live block entity.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `inventory` | `Container` | Container being described; consulted only for the live `CrafterBlockEntity` fallback. |
| `data` | `CompoundData` | Block-entity data, possibly `null` or empty; the preferred source for crafter disabled slots. |
| `type` | `InventoryOverlayType` | Detected or supplied layout type; anything but `CRAFTER` short-circuits to an empty set. |

### Returns
`Set<Integer>`  -  disabled slot indices, possibly empty; copied into an unmodifiable set by the constructor.

---

## inventory

### Signature
```java
public Container inventory()
```

### Description
Returns the backing container. For a side built by `ofBlockEntity` this is normally the reloaded copy, so reading it does not touch the live block entity; for sides built by either `ofContainer` overload it is the caller's container and changes made after construction are visible.

### Parameters
None.

### Returns
`Container`  -  the container backing this side; never `null` for factory-built instances.

---

## type

### Signature
```java
public InventoryOverlayType type()
```

### Description
Returns the Malilib overlay layout type for this side. The overlay uses it to pick the background texture and slot grid, and `properties()` uses it to compute geometry.

### Parameters
None.

### Returns
`InventoryOverlayType`  -  the layout type recorded at construction.

---

## properties

### Signature
```java
public InventoryProperties properties()
```

### Description
Asks Malilib for the inventory properties matching this side's type and current container size by calling `InventoryOverlay.getInventoryPropsTemp(this.type, this.inventory.getContainerSize())`. The call is made on every invocation and the result is not cached, because it depends on the container size; the `Temp` in the delegate's name means callers should copy the fields they need (as the overlay does) instead of retaining the instance.

### Parameters
None.

### Returns
`InventoryOverlay.InventoryProperties`  -  Malilib's temporary properties object for this type and size.

---

## disabledSlots

### Signature
```java
public Set<Integer> disabledSlots()
```

### Description
Returns the unmodifiable disabled-slot snapshot taken by the constructor, which the overlay passes straight to `InventoryOverlay.renderInventoryStacks` so that crafter slots show as locked. It is empty for every non-crafter side and for crafters whose data and container yielded no disabled slots.

### Parameters
None.

### Returns
`Set<Integer>`  -  unmodifiable set of disabled slot indices; never `null`.

---

## See Also

- **Software Detailed Design:** [VerifierInventorySide_SDD.md](./VerifierInventorySide_SDD.md)
