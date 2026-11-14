# VerifierInventoryPreview

> **Software Detailed Documentation:** [VerifierInventoryPreview_SDD.md](./VerifierInventoryPreview_SDD.md)  
> **Source File:** [VerifierInventoryPreview.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryPreview.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [VerifierInventoryPreview (Constructor)](#verifierinventorypreview-constructor)
- [createSlotDiffs](#createslotdiffs)
- [getStack](#getstack)
- [classify](#classify)
- [pos](#pos)
- [expected](#expected)
- [found](#found)
- [hasDiffs](#hasdiffs)
- [slotDiff](#slotdiff)
- [expectedStack](#expectedstack)
- [renderColor](#rendercolor)
- [See Also](#see-also)


## Usage

`VerifierInventoryPreview` is an immutable snapshot that pairs the schematic-side ("expected") inventory with the world-side ("found") inventory for one block position and precomputes a per-slot classification. The `compareInventory` method of [`GitmaticaVerifierState`](GitmaticaVerifierState.md) builds one after it has loaded both block entities as containers of the same type and size, and skips the position entirely when `hasDiffs()` is `false`; [`VerifierInventoryOverlay`](VerifierInventoryOverlay.md) also builds previews for the container screen the player currently has open. Overlay and GUI code read the snapshot through `slotDiff(int)`, `expectedStack(int)`, `expected()`, and `found()`, while [`VerifierMismatchMetadata`](VerifierMismatchMetadata.md) keeps the preview associated with the Litematica `BlockMismatch` shown in the change viewer. Either side may be `null`, so consumers must tolerate a missing expected or found inventory, and because the classification array is computed once in the constructor a preview never reflects later slot changes.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierInventoryPreview.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryPreview.java
skinparam packageStyle rectangle

rectangle "VerifierInventoryPreview.java" <<FileLevel>> as file_VerifierInventoryPreview {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_VerifierInventoryPreview {
    component "VerifierInventoryPreview.java::<b>VerifierInventoryPreview()</b>" <<FunctionLevel>> as m_1
    component "VerifierInventoryPreview.java::<b>classify()</b>" <<FunctionLevel>> as m_2
    component "VerifierInventoryPreview.java::<b>createSlotDiffs()</b>" <<FunctionLevel>> as m_3
    component "VerifierInventoryPreview.java::<b>expected()</b>" <<FunctionLevel>> as m_4
    component "VerifierInventoryPreview.java::<b>expectedStack()</b>" <<FunctionLevel>> as m_5
    component "VerifierInventoryPreview.java::<b>found()</b>" <<FunctionLevel>> as m_6
    component "VerifierInventoryPreview.java::<b>getStack()</b>" <<FunctionLevel>> as m_7
    component "VerifierInventoryPreview.java::<b>hasDiffs()</b>" <<FunctionLevel>> as m_8
    component "VerifierInventoryPreview.java::<b>pos()</b>" <<FunctionLevel>> as m_9
    component "VerifierInventoryPreview.java::<b>renderColor()</b>" <<FunctionLevel>> as m_10
    component "VerifierInventoryPreview.java::<b>slotDiff()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "getRenderColor()" as ext_2
cloud "inventory()" as ext_1

m_1 <--> m_3
m_3 --> ext_1
m_3 <--> m_7
m_3 <--> m_2
m_5 <--> m_7
m_7 --> ext_1
m_10 --> ext_2
@enduml
```

PlantUML sources: [light theme](VerifierInventoryPreview_decomposition_light.puml) · [dark theme](VerifierInventoryPreview_decomposition_dark.puml)

---

## Fields

- `pos` (`BlockPos`)  -  Immutable copy of the previewed position, stored as `pos.immutable()` by the constructor.
- `expected` ([`VerifierInventorySide`](VerifierInventorySide.md), `@Nullable`)  -  The schematic side of the comparison; `null` when the caller could not resolve a schematic inventory.
- `found` ([`VerifierInventorySide`](VerifierInventorySide.md), `@Nullable`)  -  The world side of the comparison; `null` when no live or copied container was available.
- `slotDiffs` (`VerifierInventorySlotDiff[]`)  -  One precomputed classification per slot; the array length is the larger of the two container sizes, or `0` when both sides are `null`. Never mutated or handed out after construction.
- `hasDiffs` (`boolean`)  -  `true` when at least one entry of `slotDiffs` is not `VerifierInventorySlotDiff.MATCH`; derived once in the constructor with `Arrays.stream(...).anyMatch(...)`.

---

## VerifierInventoryPreview (Constructor)

### Signature
```java
public VerifierInventoryPreview(BlockPos pos, @Nullable VerifierInventorySide expected, @Nullable VerifierInventorySide found)
```

### Description
Stores an immutable copy of `pos`, keeps both nullable sides, builds the slot classification with `createSlotDiffs(expected, found)`, and derives `hasDiffs` by testing every entry against `VerifierInventorySlotDiff.MATCH`. Both sides may be `null`; the result is then a preview of a zero-length slot range with `hasDiffs` equal to `false`. No container is read after the constructor returns.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Position of the inventory mismatch; may be mutable at the call site because the constructor copies it. |
| `expected` | [`VerifierInventorySide`](VerifierInventorySide.md) | Schematic-side inventory, or `null` when unavailable. |
| `found` | [`VerifierInventorySide`](VerifierInventorySide.md) | World-side inventory, or `null` when unavailable. |

### Returns
`VerifierInventoryPreview` instance.

---

## createSlotDiffs

### Signature
```java
private static VerifierInventorySlotDiff[] createSlotDiffs(@Nullable VerifierInventorySide expected, @Nullable VerifierInventorySide found)
```

### Description
Sizes the result to `max(expectedSize, foundSize)`, reading each side's container size only when that side is non-`null`, then classifies every index with `getStack` and `classify`. A side with fewer slots therefore contributes `ItemStack.EMPTY` for the indices it does not have, so extra slots on the larger side are reported as `ADDED` or `REMOVED` rather than being dropped.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `expected` | [`VerifierInventorySide`](VerifierInventorySide.md) | Schematic side, or `null`; only its container size and item stacks are read. |
| `found` | [`VerifierInventorySide`](VerifierInventorySide.md) | World side, or `null`; only its container size and item stacks are read. |

### Returns
`VerifierInventorySlotDiff[]`  -  new array of classification entries, never `null`; length `0` when both sides are `null`.

---

## getStack

### Signature
```java
private static ItemStack getStack(@Nullable VerifierInventorySide side, int slot)
```

### Description
Bounds-checked slot access used by both `createSlotDiffs` and `expectedStack`. Returns `ItemStack.EMPTY` when the side is `null`, the index is negative, or the index is at or beyond `side.inventory().getContainerSize()`; otherwise it returns `side.inventory().getItem(slot)` without copying it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `side` | [`VerifierInventorySide`](VerifierInventorySide.md) | Side to read, or `null` for "no inventory". |
| `slot` | `int` | Slot index in that side's container; may be out of range. |

### Returns
`ItemStack`  -  the stack stored at `slot`, or `ItemStack.EMPTY` when the side or index cannot supply one. The stack is the container's own instance, not a defensive copy.

---

## classify

### Signature
```java
private static VerifierInventorySlotDiff classify(ItemStack expectedStack, ItemStack foundStack)
```

### Description
Classifies one slot pair: `ADDED` when the expected stack is empty and the found stack is not, `REMOVED` when the expected stack is non-empty and the found stack is empty, `CHANGED` when both are non-empty but `getItem()` differs by reference or `getCount()` differs, and `MATCH` otherwise, including the both-empty case. Item components (custom names, enchantments, container contents) are not examined, so two stacks of the same item and count always classify as `MATCH`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `expectedStack` | `ItemStack` | Schematic stack; must be non-`null`, `ItemStack.EMPTY` for an empty slot. |
| `foundStack` | `ItemStack` | World stack; must be non-`null`, `ItemStack.EMPTY` for an empty slot. |

### Returns
`VerifierInventorySlotDiff`  -  `ADDED`, `REMOVED`, `CHANGED`, or `MATCH` for the pair.

---

## pos

### Signature
```java
public BlockPos pos()
```

### Description
Returns the stored immutable position of the previewed block. The value is shared, not copied, and is safe to use as a map key because the constructor called `BlockPos.immutable()`.

### Parameters
None.

### Returns
`BlockPos`  -  immutable position of the previewed inventory.

---

## expected

### Signature
```java
@Nullable
public VerifierInventorySide expected()
```

### Description
Returns the schematic-side inventory the preview was built from, or `null` when the caller had none. The instance is the same object passed to the constructor; the preview does not copy or snapshot it.

### Parameters
None.

### Returns
[`VerifierInventorySide`](VerifierInventorySide.md), or `null` when no expected side exists.

---

## found

### Signature
```java
@Nullable
public VerifierInventorySide found()
```

### Description
Returns the world-side inventory the preview was built from, or `null` when the caller had none. For previews built from an open container screen this side wraps the live `Container` that is still being modified, while the slot classifications remain those computed at construction time.

### Parameters
None.

### Returns
[`VerifierInventorySide`](VerifierInventorySide.md), or `null` when no found side exists.

---

## hasDiffs

### Signature
```java
public boolean hasDiffs()
```

### Description
Reports whether any slot differs between the two sides. It is a stored boolean computed in the constructor, so it always agrees with `slotDiffs`; an empty range (both sides `null`, or two zero-sized containers) yields `false`.

### Parameters
None.

### Returns
`boolean`  -  `true` when at least one slot is not `VerifierInventorySlotDiff.MATCH`.

---

## slotDiff

### Signature
```java
public VerifierInventorySlotDiff slotDiff(int slot)
```

### Description
Returns the classification computed for one slot, which the overlay uses to pick the slot tint and to decide whether to substitute the expected stack for a missing one. Negative indices and indices at or beyond `slotDiffs.length` return `VerifierInventorySlotDiff.MATCH` instead of throwing.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `slot` | `int` | Slot index within the preview; out-of-range values are tolerated. |

### Returns
`VerifierInventorySlotDiff`  -  the stored classification, or `MATCH` for an out-of-range index.

---

## expectedStack

### Signature
```java
public ItemStack expectedStack(int slot)
```

### Description
Convenience accessor over the expected side, delegating to `getStack(this.expected, slot)`. The overlay uses it to draw the schematic item in a slot whose world stack is missing. Returns `ItemStack.EMPTY` when there is no expected side or the index is outside its container, and does not copy the returned stack.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `slot` | `int` | Slot index in the expected container; out-of-range values are tolerated. |

### Returns
`ItemStack`  -  expected stack at `slot`, or `ItemStack.EMPTY` when unavailable.

---

## renderColor

### Signature
```java
public Color4f renderColor()
```

### Description
Reduces the slot classifications to a single colour: a `REMOVED` slot returns its colour immediately, otherwise `CHANGED` wins over `ADDED`. The `Color4f` belongs to the winning `VerifierInventorySlotDiff` constant (`CHANGED` yellow, `REMOVED` red, `ADDED` green), so callers must not mutate it. An all-`MATCH` or empty preview falls through to the `CHANGED` colour because `MATCH` has no render colour.

### Parameters
None.

### Returns
`Color4f`  -  aggregate render colour for the preview.

---

## See Also

- **Software Detailed Design:** [VerifierInventoryPreview_SDD.md](./VerifierInventoryPreview_SDD.md)
