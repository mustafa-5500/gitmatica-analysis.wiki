# VerifierInventoryPreview — Software Detailed Design

> **API Documentation:** [VerifierInventoryPreview.md](./VerifierInventoryPreview.md)  
> **Source File:** [VerifierInventoryPreview.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryPreview.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `createSlotDiffs()`](#6-createslotdiffs)
- [7. `getStack()`](#7-getstack)
- [8. `classify()`](#8-classify)
- [9. `pos()`](#9-pos)
- [10. `expected()`](#10-expected)
- [11. `found()`](#11-found)
- [12. `hasDiffs()`](#12-hasdiffs)
- [13. `slotDiff()`](#13-slotdiff)
- [14. `expectedStack()`](#14-expectedstack)
- [15. `renderColor()`](#15-rendercolor)


## Usage

`VerifierInventoryPreview` sits between the verifier's inventory comparison and everything that displays an inventory difference: the schematic overlay, the container screen overlay, tooltips, and the change-viewer GUI. `GitmaticaVerifierState.compareInventory` constructs it once per candidate position while the verifier scans a placement, and `VerifierInventoryOverlay.createOpenContainerPreview` constructs it when the player opens a container that matches a schematic block entity. The instance is then treated as read-only by the render thread and the GUI thread; it holds no live game resources of its own and performs no synchronization, relying instead on the fact that its only mutable inputs are plain `ItemStack` references that the render path copies before use.

---

## 1. Overview

An inventory comparison answers three questions for every slot of a container: is the slot empty on either side, is the item type different, and is the count different. Answering them repeatedly during rendering would re-read two containers per overlay frame, so this class performs the work once, at the moment the verifier decides a container mismatch is worth keeping, and freezes the answer into a `VerifierInventorySlotDiff[]`. It also normalises the two sides to a common slot range so that a partially filled or differently sized side cannot produce an index error in the render code.

The class protects four invariants: `slotDiffs.length` equals the larger container size (never smaller than either side), every index has exactly one classification, `hasDiffs` is exactly the `anyMatch` result over that array, and `pos` is immutable. The collaborators are [`VerifierInventorySide`](VerifierInventorySide.md), which supplies the containers and slot stacks, [`VerifierInventorySlotDiff`](VerifierInventorySlotDiff.md), which defines the four classifications and their colours, and [`VerifierMismatchMetadata`](VerifierMismatchMetadata.md), which keeps the preview attached to the Litematica mismatch that represents it in the change viewer. Readers are [`VerifierInventoryOverlay`](VerifierInventoryOverlay.md) and the change-viewer widgets.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierInventoryPreview.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.verifier;
```

```java
import java.util.Arrays;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import net.minecraft.world.Container;
import net.minecraft.world.item.ItemStack;
import fi.dy.masa.malilib.util.data.Color4f;
```

- `java.util.Arrays`  -  the stream scan that derives `hasDiffs` in the constructor.
- `javax.annotation.Nullable`  -  marks the `expected`/`found` fields and parameters that may legitimately be absent.
- `net.minecraft.core.BlockPos`  -  the previewed position and the immutable copy stored in `pos`.
- `net.minecraft.world.Container`  -  currently unused by this file; slot access goes through `VerifierInventorySide.inventory()` without naming the container type.
- `net.minecraft.world.item.ItemStack`  -  the per-slot unit of comparison and the return type of `getStack`/`expectedStack`.
- `fi.dy.masa.malilib.util.data.Color4f`  -  return type of `renderColor`.

---

## 3. Class Declaration

```java
public class VerifierInventoryPreview
{
```

A plain, non-`final` class with five final fields, a public constructor, and three private static helpers. Immutability is by convention rather than enforcement: the fields cannot be reassigned, but the `slotDiffs` array is stored as-is and only handed out element by element through `slotDiff`, so no caller can mutate the classification. There is no interface, no base class, and no lifecycle beyond garbage collection.

---

## 4. Instance Fields

```java
private final BlockPos pos;
@Nullable private final VerifierInventorySide expected;
@Nullable private final VerifierInventorySide found;
private final VerifierInventorySlotDiff[] slotDiffs;
private final boolean hasDiffs;
```

| Field | Type | Description |
|-------|------|-------------|
| `pos` | `BlockPos` | Immutable position of the compared inventory; assigned from `pos.immutable()`. |
| `expected` | `VerifierInventorySide` | Schematic side, possibly `null`; only read during construction by `createSlotDiffs` and afterwards by `expected()` and `expectedStack()`. |
| `found` | `VerifierInventorySide` | World side, possibly `null`; used the same way as `expected`. |
| `slotDiffs` | `VerifierInventorySlotDiff[]` | Classification per slot, length `max(expected size, found size)`; written only in the constructor. |
| `hasDiffs` | `boolean` | Derived flag; `true` iff some entry is not `VerifierInventorySlotDiff.MATCH`. |

---

## 5. Constructor

```java
public VerifierInventoryPreview(BlockPos pos, @Nullable VerifierInventorySide expected, @Nullable VerifierInventorySide found)
```

Initialisation is a fixed order: copy the position with `pos.immutable()`, store both sides without copying, build the classification array, then derive `hasDiffs` with `Arrays.stream(this.slotDiffs).anyMatch(diff -> diff != VerifierInventorySlotDiff.MATCH)`. There is no validation, no null check, and no exception path; `null` sides are the supported representation of "this side is unavailable" and simply contribute zero-size containers. The constructor reads container state through the two sides, but it never writes to them, so constructing a preview is safe while a container screen is open.

---

## 6. `createSlotDiffs()`

```java
private static VerifierInventorySlotDiff[] createSlotDiffs(@Nullable VerifierInventorySide expected, @Nullable VerifierInventorySide found)
```

Computes `size` as `Math.max` of the two container sizes, treating a `null` side as size `0`, allocates the array, then loops `0..size-1`, reading both stacks through `getStack` and classifying them with `classify`. The method is pure: it reads `inventory().getContainerSize()` and `inventory().getItem(i)` and allocates only the result array. Its asymmetry handling is what makes `renderColor` and the overlay safe when one side has fewer slots: the missing indices become `ItemStack.EMPTY`, which classifies as `ADDED` when the other side has an item and as `MATCH` when it does not.

---

## 7. `getStack()`

```java
private static ItemStack getStack(@Nullable VerifierInventorySide side, int slot)
```

The single bounds-checked access path for both sides. A `null` side, a negative index, or an index at or beyond the side's container size yields `ItemStack.EMPTY`; otherwise the container's own stack is returned with no `copy()`. The choice not to copy is deliberate for construction-time reads (the classification only inspects item identity and count), but it means `expectedStack(int)` exposes a live container stack for sides created with `VerifierInventorySide.ofContainer`, so callers that place the result into a slot or a render pipeline must copy it themselves.

---

## 8. `classify()`

```java
private static VerifierInventorySlotDiff classify(ItemStack expectedStack, ItemStack foundStack)
```

A total function over the four-state enum, evaluated in a fixed order: expected empty with found non-empty gives `ADDED`; expected non-empty with found empty gives `REMOVED`; both non-empty with a different `Item` reference or a different `getCount()` gives `CHANGED`; every other combination, including both empty, gives `MATCH`. The item test is reference inequality on `getItem()`, which works because vanilla item instances are registry singletons; data components, custom names, damage, and enchantments are ignored, so a renamed or enchanted stack of the same item and count is reported as matching. There is no exception path and both arguments are expected non-`null` (the callers always pass `ItemStack.EMPTY` rather than `null`).

---

## 9. `pos()`

```java
public BlockPos pos()
```

Returns the stored immutable position directly. Because the constructor already called `BlockPos.immutable()`, the value can be used as a hash key and retained by callers; no copy is made per call.

---

## 10. `expected()`

```java
@Nullable
public VerifierInventorySide expected()
```

Returns the schematic-side inventory exactly as supplied to the constructor, or `null` when the comparison had no schematic side. The preview does not snapshot that side, so a side created with `VerifierInventorySide.ofBlockEntity` stays a point-in-time view while one created with `ofContainer` still wraps the live container.

---

## 11. `found()`

```java
@Nullable
public VerifierInventorySide found()
```

Returns the world-side inventory, or `null` when it was unavailable. The overlay's tooltip path treats `null` on either side by substituting the other side's metrics, so this accessor is expected to be called together with `expected()`.

---

## 12. `hasDiffs()`

```java
public boolean hasDiffs()
```

Returns the precomputed flag. `GitmaticaVerifierState.compareInventory` uses it as the gate that decides whether a container mismatch is reported at all, which is why the flag is stored instead of recomputed: the same answer is consulted on the scan path and later by readers that only have the preview. It is always consistent with `slotDiffs` because both are produced in the constructor and neither is mutated afterwards.

---

## 13. `slotDiff()`

```java
public VerifierInventorySlotDiff slotDiff(int slot)
```

Returns `slotDiffs[slot]` when `slot` is within `[0, slotDiffs.length)` and `VerifierInventorySlotDiff.MATCH` otherwise. The bounds check exists because overlay code asks for a classification using a slot index taken from a screen's `Slot`, which need not fall inside the compared range for a container whose size changed after the preview was built. The method never throws and never mutates state.

---

## 14. `expectedStack()`

```java
public ItemStack expectedStack(int slot)
```

Delegates to `getStack(this.expected, slot)`, so it inherits the same bounds and null handling as the constructor-time reads. The overlay calls it for a slot classified as `REMOVED` in order to draw the schematic item as a ghost, and copies the result before use; callers that do not copy must treat the returned stack as read-only container state.

---

## 15. `renderColor()`

```java
public Color4f renderColor()
```

Scans the classification array once and applies a fixed precedence: the first `REMOVED` entry returns `VerifierInventorySlotDiff.REMOVED.getRenderColor()` immediately; otherwise `CHANGED` and `ADDED` are remembered and, after the loop, `CHANGED` is preferred over `ADDED`. If neither was seen (all slots match, or the array is empty), the method still returns the `CHANGED` colour, because `VerifierInventorySlotDiff.MATCH` stores a `null` colour and cannot be returned. The `Color4f` is the enum constant's shared instance, not a copy.
