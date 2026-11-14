# GitmaticaVerifierState — Software Detailed Design

> **API Documentation:** [GitmaticaVerifierState.md](./GitmaticaVerifierState.md)  
> **Source File:** [GitmaticaVerifierState.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifierState.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `clear()`](#5-clear)
- [6. `compareInventory()`](#6-compareinventory)
- [7. `removeInventoryMismatchIfContainerChanged()`](#7-removeinventorymismatchifcontainerchanged)
- [8. `inventoryMismatches()`](#8-inventorymismatches)
- [9. `hiddenBlockMismatches()`](#9-hiddenblockmismatches)
- [10. `rememberHiddenBlockMismatches()`](#10-rememberhiddenblockmismatches)
- [11. `hideInventoryMismatch()`](#11-hideinventorymismatch)
- [12. `restoreHiddenInventoryMismatches()`](#12-restorehiddeninventorymismatches)
- [13. `clearHiddenBlockMismatches()`](#13-clearhiddenblockmismatches)
- [14. `hasHiddenMismatches()`](#14-hashiddenmismatches)
- [15. `setChangeInfoHud()`](#15-setchangeinfohud)
- [16. `changeInfoHud()`](#16-changeinfohud)
- [17. `setExplicitSelection()`](#17-setexplicitselection)
- [18. `explicitSelectionEnabled()`](#18-explicitselectionenabled)
- [19. `sortedExplicitSelection()`](#19-sortedexplicitselection)
- [20. `setRenderFilter()`](#20-setrenderfilter)
- [21. `clearRenderFilter()`](#21-clearrenderfilter)
- [22. `renderFilter()`](#22-renderfilter)
- [23. `sortedRenderFilterPositions()`](#23-sortedrenderfilterpositions)
- [24. `hasInventoryMismatch()`](#24-hasinventorymismatch)
- [25. `removeInventoryMismatch()`](#25-removeinventorymismatch)


## Usage

`GitmaticaVerifierState` is instantiated once per Litematica verifier by `MixinSchematicVerifier` (`private final GitmaticaVerifierState gitmatica$state = new GitmaticaVerifierState()`) and lives exactly as long as that verifier. It is written during the verification scan (`compareInventory` from the `verifyChunk` redirect), during user actions on the verifier screen (hide, reset, selection, filter), and during `clearData`; it is read while the verifier builds its overlay render lists and by the change viewer through `GitmaticaVerifier` accessors. Everything except the synchronized filter methods runs on the client thread; the state keeps live maps internally but only hands out immutable snapshots, so verifier rendering never iterates a map that the GUI is mutating.

---

## 1. Overview

Litematica models a verifier mismatch as an immutable `BlockMismatch` record plus a position-keyed map, and it has no notion of "the chest contents differ". Gitmatica adds that dimension without patching Litematica's data model: `GitmaticaVerifierState` keeps its own position-keyed inventory rows, attaches the slot-level preview through [`VerifierMismatchMetadata`](./VerifierMismatchMetadata.md) by object identity, and implements hide/restore bookkeeping that Litematica's own `ignoredMismatches` cannot express. The same object also stores presentation state that belongs to one verifier session but not to the schematic: the change-HUD toggle, the explicit position selection used for error highlighting, and the immutable strong render filter with its revision counter.

The data flow has three directions. Verification enters through `compareInventory`, which removes the previous row, compares block entities/templates, and files the result under the visible or hidden map. User actions enter through `hideInventoryMismatch`, `restoreHiddenInventoryMismatches`, `rememberHiddenBlockMismatches`, `clearHiddenBlockMismatches`, and the filter/selection setters. Rendering reads `inventoryMismatches`, `hiddenBlockMismatches`, `sortedExplicitSelection`, `sortedRenderFilterPositions`, `renderFilter`, and `changeInfoHud`. Invariants: a visible and a hidden row for the same position never coexist; removing a row always removes its metadata; ignored positions outlive individual rows and are cleared only by restore, `clear`, or a container-block change; `renderFilter.revision()` only advances on an accepted change; and every returned collection is a copy.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaVerifierState.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifierState.java
skinparam packageStyle rectangle

rectangle "GitmaticaVerifierState.java" <<FileLevel>> as file_GitmaticaVerifierState {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaVerifierState {
    component "GitmaticaVerifierState.java::<b>changeInfoHud()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaVerifierState.java::<b>clear()</b>" <<FunctionLevel>> as m_2
    component "GitmaticaVerifierState.java::<b>clearHiddenBlockMismatches()</b>" <<FunctionLevel>> as m_3
    component "GitmaticaVerifierState.java::<b>clearRenderFilter()</b>" <<FunctionLevel>> as m_4
    component "GitmaticaVerifierState.java::<b>compareInventory()</b>" <<FunctionLevel>> as m_5
    component "GitmaticaVerifierState.java::<b>explicitSelectionEnabled()</b>" <<FunctionLevel>> as m_6
    component "GitmaticaVerifierState.java::<b>hasHiddenMismatches()</b>" <<FunctionLevel>> as m_7
    component "GitmaticaVerifierState.java::<b>hasInventoryMismatch()</b>" <<FunctionLevel>> as m_8
    component "GitmaticaVerifierState.java::<b>hiddenBlockMismatches()</b>" <<FunctionLevel>> as m_9
    component "GitmaticaVerifierState.java::<b>hideInventoryMismatch()</b>" <<FunctionLevel>> as m_10
    component "GitmaticaVerifierState.java::<b>inventoryMismatches()</b>" <<FunctionLevel>> as m_11
    component "GitmaticaVerifierState.java::<b>rememberHiddenBlockMismatches()</b>" <<FunctionLevel>> as m_12
    component "GitmaticaVerifierState.java::<b>removeInventoryMismatch()</b>" <<FunctionLevel>> as m_13
    component "GitmaticaVerifierState.java::<b>removeInventoryMismatchIfContainerChanged()</b>" <<FunctionLevel>> as m_14
    component "GitmaticaVerifierState.java::<b>renderFilter()</b>" <<FunctionLevel>> as m_15
    component "GitmaticaVerifierState.java::<b>restoreHiddenInventoryMismatches()</b>" <<FunctionLevel>> as m_16
    component "GitmaticaVerifierState.java::<b>setChangeInfoHud()</b>" <<FunctionLevel>> as m_17
    component "GitmaticaVerifierState.java::<b>setExplicitSelection()</b>" <<FunctionLevel>> as m_18
    component "GitmaticaVerifierState.java::<b>setRenderFilter()</b>" <<FunctionLevel>> as m_19
    component "GitmaticaVerifierState.java::<b>sortedExplicitSelection()</b>" <<FunctionLevel>> as m_20
    component "GitmaticaVerifierState.java::<b>sortedRenderFilterPositions()</b>" <<FunctionLevel>> as m_21
  }
}

cloud "VerifierInventoryPreview()" as ext_6
cloud "active()" as ext_3
cloud "compare()" as ext_14
cloud "contains()" as ext_9
cloud "getValue()" as ext_16
cloud "hasDiffs()" as ext_7
cloud "inactive()" as ext_2
cloud "inventory()" as ext_5
cloud "inventoryMismatch()" as ext_8
cloud "inventoryPosition()" as ext_11
cloud "of()" as ext_1
cloud "ofBlockEntity()" as ext_4
cloud "pos()" as ext_15
cloud "positions()" as ext_13
cloud "put()" as ext_10
cloud "remove()" as ext_12

m_2 --> m_2
m_2 --> ext_1
m_2 --> ext_2
m_3 --> m_2
m_4 --> ext_3
m_4 --> ext_2
m_5 --> m_13
m_5 --> ext_4
m_5 --> ext_5
m_5 --> ext_6
m_5 --> ext_7
m_5 --> ext_8
m_5 --> ext_9
m_5 --> ext_10
m_10 --> ext_11
m_10 --> ext_12
m_10 --> ext_10
m_13 --> ext_12
m_14 --> m_13
m_14 --> ext_12
m_16 --> m_2
m_19 --> ext_3
m_19 --> ext_13
m_20 --> ext_14
m_20 --> ext_15
m_21 --> ext_13
m_21 --> ext_16
m_21 --> ext_14
m_21 --> ext_15
@enduml
```

PlantUML sources: [light theme](GitmaticaVerifierState_decomposition_light.puml) · [dark theme](GitmaticaVerifierState_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.verifier;
```

```java
import java.util.ArrayList;
import java.util.Collection;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;

import net.minecraft.core.BlockPos;
import net.minecraft.world.Container;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.entity.BlockEntity;
import net.minecraft.world.level.chunk.ChunkAccess;
import net.minecraft.world.level.block.state.BlockState;

import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.BlockMismatch;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchRenderPos;
import fi.dy.masa.litematica.world.WorldSchematic;
```

- `ArrayList`  -  mutable working copies for the two distance-sorted selection/filter views.
- `Collection`  -  the selection and filter setter parameters.
- `LinkedHashMap`  -  insertion-ordered storage for the visible and hidden mismatch maps.
- `List`, `Map`, `Set`  -  immutable snapshots returned to callers and the visible/hidden storage types. `java.util.HashSet` is used for `ignoredInventoryPositions` through its fully qualified name, so it is not imported.
- `BlockPos`, `Container`, `Level`, `BlockEntity`, `ChunkAccess`, `BlockState`  -  the position keys, the block-entity comparison inputs, and the registry-access sources during verification.
- Litematica `BlockMismatch` and `MismatchRenderPos`  -  the stored row type and the render-selection element type.
- `WorldSchematic`  -  the expected world whose `registryAccess()` is required to reconstruct the expected block entity.

---

## 3. Class Declaration

```java
public final class GitmaticaVerifierState
{
```

`final` with a single implicit no-argument constructor: the mixin creates exactly one instance and no subclassing or external construction is intended. The class is a state holder rather than a service — almost every method is a small mutator or a snapshot getter — and it deliberately exposes no listener hooks, so the owning mixin drives every transition.

---

## 4. Instance Fields

```java
private final Map<BlockPos, BlockMismatch> inventoryMismatches;
private final Map<BlockPos, BlockMismatch> hiddenInventoryMismatches;
private final Map<BlockPos, BlockMismatch> hiddenBlockMismatches;
private final Set<BlockPos> ignoredInventoryPositions;
private List<MismatchRenderPos> explicitSelection;
private boolean explicitSelectionEnabled;
private boolean changeInfoHud;
private VerifierRenderFilter renderFilter;
```

| Field | Type | Description |
|-------|------|-------------|
| `inventoryMismatches` | `Map<BlockPos, BlockMismatch>` | `LinkedHashMap` of visible, metadata-backed inventory mismatches. |
| `hiddenInventoryMismatches` | `Map<BlockPos, BlockMismatch>` | `LinkedHashMap` of hidden inventory rows awaiting restore. |
| `hiddenBlockMismatches` | `Map<BlockPos, BlockMismatch>` | `LinkedHashMap` of hidden non-inventory rows remembered for Litematica's reset. |
| `ignoredInventoryPositions` | `Set<BlockPos>` | `HashSet` of positions the user hid; survives row removal and controls where new rows are filed. |
| `explicitSelection` | `List<MismatchRenderPos>` | Immutable selected positions; initialized by the field initializer to `List.of()`. |
| `explicitSelectionEnabled` | `boolean` | One-way-on flag until `clear`; controls whether the selection overrides the render lists. |
| `changeInfoHud` | `boolean` | Change-HUD preference; separate from the verifier lifecycle. |
| `renderFilter` | `VerifierRenderFilter` | Immutable filter snapshot initialized to `inactive(0L)`. |

---

## 5. `clear()`

```java
public void clear()
```

Called at the head of the verifier's `clearData`. It iterates both inventory maps first and removes each row's metadata while the rows are still reachable, then clears the maps and the hidden block map, clears the ignored-position set, and drops the explicit selection. It finishes by replacing `renderFilter` with an inactive filter whose revision is one higher than the current one, so observers that compare revisions see the clear. `changeInfoHud` is intentionally not touched: it reflects a user preference rather than verification data.

---

## 6. `compareInventory()`

```java
public void compareInventory(
            BlockPos position,
            BlockState expectedState,
            BlockState foundState,
            ChunkAccess expectedChunk,
            ChunkAccess foundChunk,
            WorldSchematic expectedWorld,
            Level foundWorld)
```

The mixin calls this from the `verifyChunk` redirect after `checkBlockStates`, passing the schematic chunk, the authoritative found chunk, the schematic world, and the best found world. The method executes in a fixed order:

1. `removeInventoryMismatch(position)` drops any row and metadata from either map, so the new comparison never coexists with a stale one.
2. It reads `expectedChunk.getBlockEntity(position)` and `foundChunk.getBlockEntity(position)` and requires both to be `Container`s with equal `getType()` and equal container size; any failure returns, leaving the position without an inventory row.
3. It builds [`VerifierInventorySide`](./VerifierInventorySide.md) instances with `expectedWorld.registryAccess()` and `foundWorld.registryAccess()`, requires both to be non-null and to have equal sizes (the side's copied inventory can differ from the live block entity), and constructs a [`VerifierInventoryPreview`](./VerifierInventoryPreview.md).
4. A preview with `hasDiffs() == false` returns, so equal contents produce no row at all.
5. `VerifierMismatchMetadata.inventoryMismatch(expectedState, foundState, position, preview)` creates a synthesized `WRONG_STATE` row with count `1` and registers the preview by identity.
6. The row is stored under `position.immutable()` in `hiddenInventoryMismatches` when `ignoredInventoryPositions` contains the position, otherwise in `inventoryMismatches`.

No exception is thrown for a missing block entity or a non-container; the position is simply treated as having no inventory mismatch.

---

## 7. `removeInventoryMismatchIfContainerChanged()`

```java
public void removeInventoryMismatchIfContainerChanged(
            BlockPos position,
            BlockState expectedState,
            BlockState foundState)
```

The mixin calls this before `compareInventory` on every block-state comparison. The guard returns immediately when the expected and found states use the same block instance and both report `hasBlockEntity()`, because the comparison is still about the same kind of container. Otherwise the position's stored row is removed through `removeInventoryMismatch` and the position is dropped from `ignoredInventoryPositions`; this prevents an ignore mark from surviving a chest being replaced by a non-container or by a different block. The method does not recompute anything — `compareInventory` immediately afterwards decides whether a new row is warranted.

---

## 8. `inventoryMismatches()`

```java
public Map<BlockPos, BlockMismatch> inventoryMismatches()
```

Returns `Map.copyOf(this.inventoryMismatches)`. `Map.copyOf` produces an unmodifiable map with its own iteration order (not the `LinkedHashMap` order), so callers must not rely on insertion order. The copy is shallow: the `BlockMismatch` values are immutable records and are shared, while the map itself is detached. This accessor backs `GitmaticaVerifier.gitmatica$getInventoryMismatchesByPosition`, the wrong-inventory count, and the change viewer's inventory rows.

---

## 9. `hiddenBlockMismatches()`

```java
public Map<BlockPos, BlockMismatch> hiddenBlockMismatches()
```

Returns `Map.copyOf(this.hiddenBlockMismatches)`. The map is only populated by `rememberHiddenBlockMismatches`; the owning mixin reads it during `gitmatica$resetHiddenMismatches` to re-insert each remembered row into Litematica's `blockMismatches` and its per-type position multimap. Values are Litematica's own records, not synthesized rows, and no metadata is involved.

---

## 10. `rememberHiddenBlockMismatches()`

```java
public void rememberHiddenBlockMismatches(Map<BlockPos, BlockMismatch> hidden)
```

Plain `putAll` into `hiddenBlockMismatches`. The mixin builds `hidden` by scanning `blockMismatches` for entries whose value `equals` the mismatch being hidden, then calls this before `SchematicVerifier.ignoreStateMismatch`; remembering the positions is the only way to undo Litematica's ignore later. Keys are stored as provided (the mixin already used `immutable()` positions), and an existing entry at the same position is overwritten. A `null` argument throws `NullPointerException`; a `null` value would be accepted here but would fail later when the reset writes it into Litematica's maps.

---

## 11. `hideInventoryMismatch()`

```java
public void hideInventoryMismatch(BlockMismatch mismatch)
```

The mixin calls this from `gitmatica$hideMismatch` after checking `VerifierMismatchMetadata.isInventoryMismatch`. The position comes from `VerifierMismatchMetadata.inventoryPosition(mismatch)`; a `null` result means the row has no inventory metadata and the method returns without changing anything (a defensive branch, since the mixin already classified the row). Otherwise it adds the position to `ignoredInventoryPositions`, removes the row from `inventoryMismatches`, and records it in `hiddenInventoryMismatches` only when a row was actually present. Removing a row that is already hidden therefore only ensures the ignore mark exists; it does not duplicate the hidden entry. Metadata stays registered throughout, which keeps the preview available for the change viewer while the row is hidden.

---

## 12. `restoreHiddenInventoryMismatches()`

```java
public void restoreHiddenInventoryMismatches()
```

The inverse of the hide path: it clears the ignored-position set, copies every hidden inventory row into the visible map with `putAll`, and clears the hidden map. It deliberately does not restore `hiddenBlockMismatches`; the mixin restores those to Litematica first, then calls `clearHiddenBlockMismatches`. Metadata is untouched because the same `BlockMismatch` objects move between maps. Conflicts cannot occur at a position because a row is only ever in one of the two maps.

---

## 13. `clearHiddenBlockMismatches()`

```java
public void clearHiddenBlockMismatches()
```

Clears `hiddenBlockMismatches` without touching metadata or the other hidden collections. The mixin calls it at the end of `gitmatica$resetHiddenMismatches`, after every remembered row has been re-added to Litematica's `blockMismatches` and its per-type multimap, so the positions are no longer needed. Calling it earlier would lose the positions and make the hidden rows unrecoverable.

---

## 14. `hasHiddenMismatches()`

```java
public boolean hasHiddenMismatches()
```

Returns true when any of the three hidden stores is non-empty: `hiddenBlockMismatches`, `hiddenInventoryMismatches`, or `ignoredInventoryPositions`. The mixin ORs this with Litematica's `ignoredMismatches` to decide whether the "reset hidden mismatches" action has work to do. An ignored position without a current row still counts, which matches the fact that `removeInventoryMismatch` leaves the ignore mark in place.

---

## 15. `setChangeInfoHud()`

```java
public void setChangeInfoHud(boolean enabled)
```

Single assignment to `changeInfoHud`. It is called through `GitmaticaVerifier.gitmatica$setChangeInfoHud` when the verifier screen toggles the change information HUD, and it has no other effect — the HUD code reads the value back through `changeInfoHud()`.

---

## 16. `changeInfoHud()`

```java
public boolean changeInfoHud()
```

Returns the stored boolean. The field defaults to `false` and, unlike the selection and filter fields, is not reset by `clear()`, so the user's HUD choice persists across re-verification and only changes when the screen sets it again.

---

## 17. `setExplicitSelection()`

```java
public void setExplicitSelection(Collection<MismatchRenderPos> positions)
```

`List.copyOf(positions)` takes an immutable snapshot, which throws `NullPointerException` for a `null` collection or a `null` element, and the method sets `explicitSelectionEnabled = true`. There is no clearing variant: an empty collection is a valid selection that renders nothing, and only `clear()` disables it. The mixin calls this from `gitmatica$setMismatchPositionsSelected` and immediately invokes `gitmatica$applyExplicitSelection`, so the render lists are replaced in the same frame.

---

## 18. `explicitSelectionEnabled()`

```java
public boolean explicitSelectionEnabled()
```

Returns the flag set by `setExplicitSelection`. Because nothing except `clear` resets it, the mixin's `gitmatica$applyExplicitSelection` keeps using the stored selection on every `updateMismatchOverlays` pass once a selection has been made, even after a re-verification changes the mismatch set.

---

## 19. `sortedExplicitSelection()`

```java
public List<MismatchRenderPos> sortedExplicitSelection(BlockPos center, int maximum)
```

Copies the selection into an `ArrayList`, sorts it with `Double.compare(first.pos().distSqr(center), second.pos().distSqr(center))`, and returns `List.copyOf(sorted.subList(0, Math.min(maximum, sorted.size())))`. The sort is a total order by squared distance; equal distances keep their relative order because `List.sort` is stable. The clamp is one-sided: `maximum` larger than the size is harmless, `0` yields an empty list, and a negative value makes `subList` throw `IllegalArgumentException`. The comparator dereferences `center`, so a `null` center throws only when at least two entries are compared.

---

## 20. `setRenderFilter()`

```java
public synchronized boolean setRenderFilter(Collection<MismatchRenderPos> positions)
```

Synchronized because the mixin reads the filter while building render lists. The method constructs the candidate first — `VerifierRenderFilter.active(revision + 1, positions)`, which groups positions by `MismatchType`, makes each position immutable, and freezes both the per-type sets and the map — and then compares `next.positions()` with the current filter's positions. If they are equal and the current filter is already active, it returns `false` without installing the candidate; the rejected candidate's incremented revision is discarded, so the visible revision only advances on real changes. Otherwise it installs the candidate and returns `true`. An empty collection installs an active filter with no positions, meaning nothing is rendered through; it does not behave like `clearRenderFilter`. A `null` collection fails inside `VerifierRenderFilter.active` while iterating.

---

## 21. `clearRenderFilter()`

```java
public synchronized boolean clearRenderFilter()
```

Synchronized counterpart of `setRenderFilter`. An inactive filter is already the cleared state, so the method returns `false` without doing anything. Otherwise it installs `VerifierRenderFilter.inactive(revision + 1)` and returns `true`. The inactive filter carries an empty position map, so `includes` returns `true` for every position and `sortedRenderFilterPositions` returns an empty list.

---

## 22. `renderFilter()`

```java
public VerifierRenderFilter renderFilter()
```

Returns the current filter reference without synchronization. Safety comes from the record being immutable and all of its fields being final: the field write in the synchronized setters is a single reference assignment, so a concurrent render read sees either the complete previous filter or the complete new one, never a partially built object. The mixin uses this accessor for `gitmatica$getRenderThroughMismatchFilter` and for the `active()` check that gates strong filtering.

---

## 23. `sortedRenderFilterPositions()`

```java
public List<MismatchRenderPos> sortedRenderFilterPositions(BlockPos center, int maximum)
```

Flattens `renderFilter.positions()` — a `Map<MismatchType, Set<BlockPos>>` — into `new MismatchRenderPos(entry.getKey(), position)` values, sorts them nearest-first by `pos().distSqr(center)`, and returns an immutable prefix of at most `maximum` entries. With an inactive filter the map is empty and the result is an empty list. The same edge cases as `sortedExplicitSelection` apply: a negative `maximum` throws `IllegalArgumentException` from `subList`, and `center` is only dereferenced during a comparison. The result is recomputed on every call; nothing is cached.

---

## 24. `hasInventoryMismatch()`

```java
public boolean hasInventoryMismatch(BlockPos position)
```

Returns `inventoryMismatches.containsKey(position)`, so only visible rows count. This is the query behind `GitmaticaVerifier.gitmatica$hasInventoryMismatchForOverlay`, which decides whether the verifier overlay should mark a block as an inventory mismatch; hidden rows intentionally answer `false` because the user has asked not to see them.

---

## 25. `removeInventoryMismatch()`

```java
private void removeInventoryMismatch(BlockPos position)
```

Removes the row at `position` from `inventoryMismatches`, falling back to `hiddenInventoryMismatches` when the visible map has no entry, and calls `VerifierMismatchMetadata.remove` on whichever row was found. It does not clear `ignoredInventoryPositions`: the ignore mark is a separate user decision that survives a row being recomputed, and only `restoreHiddenInventoryMismatches`, `clear`, or `removeInventoryMismatchIfContainerChanged` drop it. Called from `compareInventory` at the start of every comparison and from `removeInventoryMismatchIfContainerChanged`.
