# VerifierMismatchMetadata

> **Software Detailed Documentation:** [VerifierMismatchMetadata_SDD.md](./VerifierMismatchMetadata_SDD.md)  
> **Source File:** [VerifierMismatchMetadata.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierMismatchMetadata.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [VerifierMismatchMetadata (Constructor)](#verifiermismatchmetadata-constructor)
- [inventoryMismatch](#inventorymismatch)
- [copyWithCount](#copywithcount)
- [isInventoryMismatch](#isinventorymismatch)
- [inventoryPosition](#inventoryposition)
- [inventoryPreview](#inventorypreview)
- [remove](#remove)
- [See Also](#see-also)


## Usage

`VerifierMismatchMetadata` attaches Gitmatica-only inventory details to a Litematica `BlockMismatch` without modifying or subclassing that immutable record. Litematica's verifier keeps its own mismatch maps and Gitmatica's state keeps position-keyed maps of the same instances, so this class adds a side table keyed by object identity: `inventoryMismatch` creates the mismatch and registers its position and [`VerifierInventoryPreview`](VerifierInventoryPreview.md), and the readers `isInventoryMismatch`, `inventoryPosition`, and `inventoryPreview` answer questions about the exact instance that came back from that call. [`GitmaticaVerifierState`](GitmaticaVerifierState.md) owns the lifetime of the entries and calls `remove` when a mismatch is replaced or the verifier resets; every method is `synchronized` on the class monitor because the verifier, render, and GUI paths can touch the map from different times in the frame. A metadata-carrying mismatch is only recognised by identity, so code that clones or re-creates a `BlockMismatch` loses the association.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierMismatchMetadata.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `INVENTORY_DETAILS` (`Map<BlockMismatch, InventoryDetails>`)  -  Private static final `IdentityHashMap` mapping each metadata-carrying mismatch instance to its `InventoryDetails` record. Keys are compared by reference, so an equal-but-distinct `BlockMismatch` never resolves; entries hold strong references and are only dropped by `remove`.

---

## VerifierMismatchMetadata (Constructor)

### Signature
```java
private VerifierMismatchMetadata()
```

### Description
Private no-op constructor that prevents instantiation of this static side-table holder.

### Parameters
None.

### Returns
`VerifierMismatchMetadata` instance.

---

## inventoryMismatch

### Signature
```java
public static synchronized BlockMismatch inventoryMismatch(
        BlockState expected,
        BlockState found,
        BlockPos position,
        VerifierInventoryPreview preview)
```

### Description
Creates the Litematica record that represents an inventory mismatch, always with `MismatchType.WRONG_STATE`, the given expected and found states, and `count` `1`, then registers an `InventoryDetails` entry holding `position.immutable()` and the preview under that new instance. The method returns the mismatch so the caller can store it in the verifier's own maps; only that exact instance resolves in the other metadata accessors, and if the caller drops it without calling `remove` the entry stays until the class is unloaded.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `expected` | `BlockState` | Schematic block state recorded in the mismatch; must be non-`null`. |
| `found` | `BlockState` | World block state recorded in the mismatch; must be non-`null`. |
| `position` | `BlockPos` | Position of the inventory; copied to an immutable form before storage. |
| `preview` | [`VerifierInventoryPreview`](VerifierInventoryPreview.md) | Slot-by-slot comparison to keep associated with the mismatch; must be non-`null`. |

### Returns
`BlockMismatch`  -  a new `WRONG_STATE` mismatch with `count` `1`, registered as an inventory mismatch.

---

## copyWithCount

### Signature
```java
public static synchronized BlockMismatch copyWithCount(BlockMismatch source, int count)
```

### Description
Rebuilds a mismatch with the source's `mismatchType`, `stateExpected`, and `stateFound` but a new `count`, which the change-viewer grouping needs when several positions share one mismatch. Inventory details are transferred only when the source has details **and** `count` is `1`, because a mismatch representing more than one position can no longer be attributed to a single inventory; in every other case the copy is created without metadata and `isInventoryMismatch` reports `false` for it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `source` | `BlockMismatch` | Mismatch to copy states and type from; may or may not carry inventory details. |
| `count` | `int` | Count stored on the copy; only `1` preserves inventory details. |

### Returns
`BlockMismatch`  -  a new mismatch instance, carrying the source's inventory details only when the source had them and `count` equals `1`.

---

## isInventoryMismatch

### Signature
```java
public static synchronized boolean isInventoryMismatch(BlockMismatch mismatch)
```

### Description
Tests whether the given instance was registered by `inventoryMismatch`. The check is an identity-map `containsKey`, so a content-equal `BlockMismatch` created elsewhere is not an inventory mismatch. [`LvcVerifierDiffGroups`](../../../diff/LvcVerifierDiffGroups.md) uses it to classify a mismatch as `INVENTORIES_CHANGED` before falling back to the block-state categories.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatch` | `BlockMismatch` | Instance to test; `null` is not a key and simply yields `false`. |

### Returns
`boolean`  -  `true` when metadata is registered for this exact instance.

---

## inventoryPosition

### Signature
```java
@Nullable
public static synchronized BlockPos inventoryPosition(BlockMismatch mismatch)
```

### Description
Returns the immutable position recorded for a metadata-carrying mismatch, or `null` when the instance has no metadata. The position, rather than the mismatch, is what identifies the inventory across verifier passes, so `GitmaticaVerifierState.hideInventoryMismatch` uses this accessor to move the mismatch into its hidden map and to mark the right chunk for rebuild.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatch` | `BlockMismatch` | Instance to look up; may be an ordinary block mismatch. |

### Returns
`BlockPos`  -  immutable position of the inventory, or `null` when no metadata is registered for the instance.

---

## inventoryPreview

### Signature
```java
@Nullable
public static synchronized VerifierInventoryPreview inventoryPreview(BlockMismatch mismatch)
```

### Description
Returns the [`VerifierInventoryPreview`](VerifierInventoryPreview.md) registered for a metadata-carrying mismatch, or `null`. The change viewer calls it through `LvcChangeEntry.inventoryPreview()` to draw the expected/found tooltip for an `INVENTORIES_CHANGED` entry.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatch` | `BlockMismatch` | Instance to look up; may be an ordinary block mismatch. |

### Returns
[`VerifierInventoryPreview`](VerifierInventoryPreview.md), or `null` when no metadata is registered for the instance.

---

## remove

### Signature
```java
public static synchronized void remove(BlockMismatch mismatch)
```

### Description
Drops the metadata entry for an instance, if any. Because the identity map holds strong keys and never evicts on its own, this call is what keeps it bounded: `GitmaticaVerifierState` invokes it from `clear()` for every stored and hidden inventory mismatch, and from `removeInventoryMismatch` whenever a position is re-compared or hidden. Removing an unknown instance is a no-op.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatch` | `BlockMismatch` | Instance whose metadata should be discarded; `null` is ignored. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [VerifierMismatchMetadata_SDD.md](./VerifierMismatchMetadata_SDD.md)
