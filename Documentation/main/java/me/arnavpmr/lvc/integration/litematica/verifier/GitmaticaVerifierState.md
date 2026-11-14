# GitmaticaVerifierState

> **Software Detailed Documentation:** [GitmaticaVerifierState_SDD.md](./GitmaticaVerifierState_SDD.md)  
> **Source File:** [GitmaticaVerifierState.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifierState.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [clear](#clear)
- [compareInventory](#compareinventory)
- [removeInventoryMismatchIfContainerChanged](#removeinventorymismatchifcontainerchanged)
- [inventoryMismatches](#inventorymismatches)
- [hiddenBlockMismatches](#hiddenblockmismatches)
- [rememberHiddenBlockMismatches](#rememberhiddenblockmismatches)
- [hideInventoryMismatch](#hideinventorymismatch)
- [restoreHiddenInventoryMismatches](#restorehiddeninventorymismatches)
- [clearHiddenBlockMismatches](#clearhiddenblockmismatches)
- [hasHiddenMismatches](#hashiddenmismatches)
- [setChangeInfoHud](#setchangeinfohud)
- [changeInfoHud](#changeinfohud)
- [setExplicitSelection](#setexplicitselection)
- [explicitSelectionEnabled](#explicitselectionenabled)
- [sortedExplicitSelection](#sortedexplicitselection)
- [setRenderFilter](#setrenderfilter)
- [clearRenderFilter](#clearrenderfilter)
- [renderFilter](#renderfilter)
- [sortedRenderFilterPositions](#sortedrenderfilterpositions)
- [hasInventoryMismatch](#hasinventorymismatch)
- [removeInventoryMismatch](#removeinventorymismatch)
- [See Also](#see-also)


## Usage

`GitmaticaVerifierState` is the per-verifier sidecar that Litematica's `SchematicVerifier` does not provide: it owns inventory mismatches computed during a verification scan, the hidden-mismatch bookkeeping needed by Gitmatica's reset action, the change-HUD toggle, an explicit render selection, and the strong render-through filter. A single instance is created by `MixinSchematicVerifier` as the `@Unique` field `gitmatica$state`, and its data is surfaced through the `GitmaticaVerifier` interface; it is never constructed by GUI code. Mutations happen on the client thread during verification, hiding/restoring, and screen actions, while the synchronized filter setters and the render snapshot methods are intended to tolerate a render pass observing them concurrently. Callers must treat the returned maps and lists as immutable snapshots, because the internal collections remain live.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaVerifierState.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `inventoryMismatches` (`Map<BlockPos, BlockMismatch>`)  -  Insertion-ordered `LinkedHashMap` of visible inventory mismatches, keyed by immutable position; values are metadata-backed `WRONG_STATE` rows with count `1`.
- `hiddenInventoryMismatches` (`Map<BlockPos, BlockMismatch>`)  -  `LinkedHashMap` holding inventory mismatches hidden by the user; moved back to the visible map by `restoreHiddenInventoryMismatches`.
- `hiddenBlockMismatches` (`Map<BlockPos, BlockMismatch>`)  -  `LinkedHashMap` of hidden non-inventory mismatches remembered so `gitmatica$resetHiddenMismatches` can re-add them to Litematica's own `blockMismatches`; Litematica determines which rows belong here.
- `ignoredInventoryPositions` (`Set<BlockPos>`)  -  `HashSet` (declared with the fully qualified `new java.util.HashSet<>()`) of positions whose inventory mismatch the user hid; a position in this set routes new comparisons to `hiddenInventoryMismatches` and survives until restore, `clear`, or a container-block change.
- `explicitSelection` (`List<MismatchRenderPos>`)  -  Immutable list installed by `setExplicitSelection`, empty by default; only replaced, never mutated.
- `explicitSelectionEnabled` (`boolean`)  -  Set to `true` by `setExplicitSelection`; cleared only by `clear`, so once set, the selection remains active until the verifier state is reset.
- `changeInfoHud` (`boolean`)  -  Whether the change information HUD is shown; defaults to `false` and is not reset by `clear`.
- `renderFilter` (`VerifierRenderFilter`)  -  Current strong render filter, initialized to `VerifierRenderFilter.inactive(0L)`; replaced with an incremented revision on every accepted filter change.

---

## clear

### Signature
```java
public void clear()
```

### Description
Resets the verifier's Gitmatica state. It first removes the identity-keyed metadata of every visible and hidden inventory mismatch with `VerifierMismatchMetadata.remove`, then clears both inventory maps, the hidden block map, and the ignored-position set. It also empties `explicitSelection`, disables explicit selection, and installs `VerifierRenderFilter.inactive(this.renderFilter.revision() + 1L)`. `changeInfoHud` is deliberately left unchanged so a user's HUD preference survives a re-verification.

### Parameters
None.

### Returns
`void`

---

## compareInventory

### Signature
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

### Description
Recomputes the inventory mismatch at one verified position and replaces any previous record. It removes the old mismatch (visible or hidden, including its metadata), reads the block entities from `expectedChunk` and `foundChunk`, and bails out unless both are `Container`s of the same block-entity type and size. It then builds `VerifierInventorySide`s using each world's registry access, requires both to be non-null with equal container sizes, and creates a `VerifierInventoryPreview`; a preview with no diffs leaves the position without a row and stops. Otherwise `VerifierMismatchMetadata.inventoryMismatch` creates a `WRONG_STATE`, count-`1` row carrying the preview, which is stored under `position.immutable()` in the hidden map when the position is ignored and in the visible map otherwise.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Block position being verified; used as the map key and copied to an immutable form. |
| `expectedState` | `BlockState` | Schematic state, recorded in the synthesized `BlockMismatch`. |
| `foundState` | `BlockState` | Authoritative world state, recorded in the synthesized `BlockMismatch`. |
| `expectedChunk` | `ChunkAccess` | Schematic chunk holding the expected block entity. |
| `foundChunk` | `ChunkAccess` | Client or authoritative chunk holding the found block entity. |
| `expectedWorld` | `WorldSchematic` | Schematic world supplying the registry access used to load the expected block entity. |
| `foundWorld` | `Level` | Found world supplying the registry access used to load the found block entity. |

### Returns
`void`

---

## removeInventoryMismatchIfContainerChanged

### Signature
```java
public void removeInventoryMismatchIfContainerChanged(
            BlockPos position,
            BlockState expectedState,
            BlockState foundState)
```

### Description
Called before `compareInventory` for every checked position. It keeps the existing mismatch only while `expectedState.getBlock() == foundState.getBlock()` and both states have block entities, meaning the block kind behind the stored comparison has not changed. In every other case it removes the mismatch and its metadata through `removeInventoryMismatch` and also drops the position from `ignoredInventoryPositions`, so replacing a hidden chest with a different block does not leave a permanent ignore mark.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Position whose stored inventory mismatch may be invalidated. |
| `expectedState` | `BlockState` | State from the schematic at the position. |
| `foundState` | `BlockState` | State in the world at the position. |

### Returns
`void`

---

## inventoryMismatches

### Signature
```java
public Map<BlockPos, BlockMismatch> inventoryMismatches()
```

### Description
Returns `Map.copyOf(this.inventoryMismatches)`, an unmodifiable snapshot taken at call time. Hidden mismatches are not included, and the copy does not preserve the insertion order of the backing `LinkedHashMap`. Callers cannot mutate the verifier state through the returned map, but they also do not see later additions.

### Parameters
None.

### Returns
`Map<BlockPos, BlockMismatch>`  -  immutable snapshot of the visible inventory mismatches.

---

## hiddenBlockMismatches

### Signature
```java
public Map<BlockPos, BlockMismatch> hiddenBlockMismatches()
```

### Description
Returns `Map.copyOf(this.hiddenBlockMismatches)`, the non-inventory mismatches that the mixin recorded before telling Litematica to ignore them. The snapshot is unmodifiable and unordered; the mixin uses it during reset to restore each entry to Litematica's `blockMismatches` and its per-type position multimap.

### Parameters
None.

### Returns
`Map<BlockPos, BlockMismatch>`  -  immutable snapshot of the hidden non-inventory mismatches.

---

## rememberHiddenBlockMismatches

### Signature
```java
public void rememberHiddenBlockMismatches(Map<BlockPos, BlockMismatch> hidden)
```

### Description
Copies all entries of `hidden` into `hiddenBlockMismatches` with `putAll`. The mixin calls it after collecting every Litematica mismatch equal to the row being hidden and before `ignoreStateMismatch`; the entries keep their existing keys, so a later hide of the same position overwrites the previous record. No copying or immutability conversion is performed, and a `null` map fails with `NullPointerException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `hidden` | `Map<BlockPos, BlockMismatch>` | Position-to-mismatch entries to remember for the next reset. |

### Returns
`void`

---

## hideInventoryMismatch

### Signature
```java
public void hideInventoryMismatch(BlockMismatch mismatch)
```

### Description
Hides one inventory mismatch. It resolves the position from `VerifierMismatchMetadata.inventoryPosition(mismatch)` and returns when the row has no attached metadata (which means the caller passed a non-inventory mismatch). It then adds the position to `ignoredInventoryPositions`, removes the row from `inventoryMismatches`, and, if a row was present, moves it to `hiddenInventoryMismatches` under the same position. The metadata entry is not removed, so the preview remains available while hidden.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatch` | `BlockMismatch` | Visible inventory mismatch to hide; must carry metadata to have a resolvable position. |

### Returns
`void`

---

## restoreHiddenInventoryMismatches

### Signature
```java
public void restoreHiddenInventoryMismatches()
```

### Description
Reverses `hideInventoryMismatch` for every hidden inventory mismatch: it clears `ignoredInventoryPositions`, copies all entries of `hiddenInventoryMismatches` into `inventoryMismatches`, and clears the hidden map. Hidden non-inventory mismatches are untouched — the mixin restores those separately through Litematica's ignore API — and the render filter is not changed.

### Parameters
None.

### Returns
`void`

---

## clearHiddenBlockMismatches

### Signature
```java
public void clearHiddenBlockMismatches()
```

### Description
Clears `hiddenBlockMismatches` without removing metadata. The mixin calls it only after it has already pushed every remembered entry back into Litematica's own mismatch collections during `gitmatica$resetHiddenMismatches`; calling it on its own would discard the positions needed for a later restore.

### Parameters
None.

### Returns
`void`

---

## hasHiddenMismatches

### Signature
```java
public boolean hasHiddenMismatches()
```

### Description
Reports whether any hidden state remains: a hidden non-inventory mismatch, a hidden inventory mismatch, or an ignored inventory position. The mixin combines this with Litematica's own `ignoredMismatches` to decide whether the verifier has anything to reset. An ignored position can outlive its row (for example after a re-comparison that no longer mismatches), in which case the method still reports `true`.

### Parameters
None.

### Returns
`boolean`  -  `true` if any hidden block, hidden inventory entry, or ignored position exists.

---

## setChangeInfoHud

### Signature
```java
public void setChangeInfoHud(boolean enabled)
```

### Description
Stores the change-HUD flag. It is a plain assignment with no side effects and no persistence; the mixin forwards `gitmatica$setChangeInfoHud` calls here and `gitmatica$isChangeInfoHud` reads it back.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `enabled` | `boolean` | New flag value. |

### Returns
`void`

---

## changeInfoHud

### Signature
```java
public boolean changeInfoHud()
```

### Description
Returns the stored change-HUD flag, `false` until first set and unchanged by `clear`. The mixin exposes it as `gitmatica$isChangeInfoHud`.

### Parameters
None.

### Returns
`boolean`  -  current flag value.

---

## setExplicitSelection

### Signature
```java
public void setExplicitSelection(Collection<MismatchRenderPos> positions)
```

### Description
Copies `positions` with `List.copyOf`, stores it, and enables explicit selection. The copy is unmodifiable and rejects `null` elements, so a `null` collection or a collection containing `null` fails with `NullPointerException`. Selection is not sorted, deduplicated, or validated against the current mismatch set; `sortedExplicitSelection` performs the ordering at render time, and the mixin applies the selection immediately after this call.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `positions` | `Collection<MismatchRenderPos>` | Mismatch positions the caller wants rendered; copied, never retained. |

### Returns
`void`

---

## explicitSelectionEnabled

### Signature
```java
public boolean explicitSelectionEnabled()
```

### Description
Returns the flag set by `setExplicitSelection`. It stays `true` for the lifetime of the state until `clear` runs; there is no method that disables the selection otherwise, so the mixin's `gitmatica$applyExplicitSelection` keeps replacing the render lists with the selected positions on every overlay update.

### Parameters
None.

### Returns
`boolean`  -  `true` once an explicit selection has been installed and not yet cleared.

---

## sortedExplicitSelection

### Signature
```java
public List<MismatchRenderPos> sortedExplicitSelection(BlockPos center, int maximum)
```

### Description
Copies `explicitSelection`, sorts it nearest-first by `pos().distSqr(center)`, and returns an immutable list of the first `min(maximum, size)` entries. A `maximum` above the selection size yields the full selection and `0` yields an empty list; a negative `maximum` reaches `List.subList(0, maximum)` and throws `IllegalArgumentException`. `center` is only dereferenced by the comparator, so a `null` center fails with `NullPointerException` only when at least two entries are sorted.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `center` | `BlockPos` | Reference point for the distance sort, normally the player position. |
| `maximum` | `int` | Maximum number of positions to return; must be non-negative. |

### Returns
`List<MismatchRenderPos>`  -  immutable nearest-first prefix of the selection.

---

## setRenderFilter

### Signature
```java
public synchronized boolean setRenderFilter(Collection<MismatchRenderPos> positions)
```

### Description
Synchronized setter for the strong render-through filter. It builds `VerifierRenderFilter.active(this.renderFilter.revision() + 1L, positions)` first and returns `false` without installing it when the new position map equals the current one and the current filter is already active; that keeps revision numbers stable for no-op refreshes. Otherwise it replaces `renderFilter` and returns `true`. The new filter is marked active even for an empty collection, which means "render nothing" rather than "no filter"; clearing requires `clearRenderFilter`. A `null` collection fails while the filter iterates it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `positions` | `Collection<MismatchRenderPos>` | Positions to include in the filter, grouped by mismatch type inside `VerifierRenderFilter`. |

### Returns
`boolean`  -  `true` if a new filter was installed, `false` if the request was a no-op.

---

## clearRenderFilter

### Signature
```java
public synchronized boolean clearRenderFilter()
```

### Description
Synchronized idempotent clear. If the current filter is already inactive it returns `false` and changes nothing; otherwise it installs `VerifierRenderFilter.inactive(this.renderFilter.revision() + 1L)` and returns `true`. As with every filter replacement, the revision always advances on a successful change.

### Parameters
None.

### Returns
`boolean`  -  `true` if an active filter was cleared, `false` if none was active.

---

## renderFilter

### Signature
```java
public VerifierRenderFilter renderFilter()
```

### Description
Returns the current immutable `VerifierRenderFilter` record. The read is not synchronized; it is safe in practice because the field is replaced with a fully constructed record and record fields are final, so a render pass sees either the old or the new snapshot. The mixin combines `active()` with Litematica's render-through config and hotkey before using the filter.

### Parameters
None.

### Returns
`VerifierRenderFilter`  -  current filter snapshot, never `null`.

---

## sortedRenderFilterPositions

### Signature
```java
public List<MismatchRenderPos> sortedRenderFilterPositions(BlockPos center, int maximum)
```

### Description
Flattens the filter's type-to-position map into one `MismatchRenderPos` per position, sorts nearest-first by squared distance to `center`, and returns an immutable list of the first `min(maximum, size)` entries. When the filter is inactive its position map is empty, so the result is empty. As with `sortedExplicitSelection`, a negative `maximum` throws `IllegalArgumentException` from `List.subList` and a `null` center only fails when a comparison is actually performed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `center` | `BlockPos` | Reference point for the distance sort. |
| `maximum` | `int` | Maximum number of positions to return; must be non-negative. |

### Returns
`List<MismatchRenderPos>`  -  immutable nearest-first filter positions.

---

## hasInventoryMismatch

### Signature
```java
public boolean hasInventoryMismatch(BlockPos position)
```

### Description
Returns whether `inventoryMismatches` currently contains `position`. Hidden mismatches and ignored positions are not considered, so this answers the overlay question "should this block be drawn as an inventory mismatch?", not "was it ever flagged?".

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Position to test. |

### Returns
`boolean`  -  `true` if a visible inventory mismatch exists at the position.

---

## removeInventoryMismatch

### Signature
```java
private void removeInventoryMismatch(BlockPos position)
```

### Description
Private cleanup used by `compareInventory` and `removeInventoryMismatchIfContainerChanged`. It tries the visible map first and falls back to the hidden map, and when either returned a row it removes that row's `VerifierMismatchMetadata` entry. It does not touch `ignoredInventoryPositions`, so an ignored position stays ignored after its current row is removed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Position whose stored inventory mismatch should be dropped. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GitmaticaVerifierState_SDD.md](./GitmaticaVerifierState_SDD.md)
