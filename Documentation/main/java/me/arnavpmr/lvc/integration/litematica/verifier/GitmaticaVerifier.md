# GitmaticaVerifier

> **Software Detailed Documentation:** [GitmaticaVerifier_SDD.md](./GitmaticaVerifier_SDD.md)  
> **Source File:** [GitmaticaVerifier.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifier.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$getBlockMismatchesByPosition](#gitmaticagetblockmismatchesbyposition)
- [gitmatica$getInventoryMismatchesByPosition](#gitmaticagetinventorymismatchesbyposition)
- [gitmatica$getWrongInventories](#gitmaticagetwronginventories)
- [gitmatica$hasIgnoredMismatches](#gitmaticahasignoredmismatches)
- [gitmatica$hideMismatch](#gitmaticahidemismatch)
- [gitmatica$resetHiddenMismatches](#gitmaticaresethiddenmismatches)
- [gitmatica$setChangeInfoHud](#gitmaticasetchangeinfohud)
- [gitmatica$isChangeInfoHud](#gitmaticaischangeinfohud)
- [gitmatica$setMismatchPositionsSelected](#gitmaticasetmismatchpositionsselected)
- [gitmatica$setRenderThroughMismatchFilter](#gitmaticasetrenderthroughmismatchfilter)
- [gitmatica$clearRenderThroughMismatchFilter](#gitmaticaclearrenderthroughmismatchfilter)
- [gitmatica$getRenderThroughMismatchFilter](#gitmaticagetrenderthroughmismatchfilter)
- [gitmatica$hasInventoryMismatchForOverlay](#gitmaticahasinventorymismatchforoverlay)
- [See Also](#see-also)


## Usage

`GitmaticaVerifier` is the stable, addon-facing contract that Gitmatica's mixin adds to Litematica's `SchematicVerifier`; Gitmatica code depends on this interface instead of calling fork-only methods on the Litematica class. It is not implemented by any Gitmatica class directly: the mixin `MixinSchematicVerifier` declares `implements GitmaticaVerifier` on the target and forwards every call to a private [`GitmaticaVerifierState`](GitmaticaVerifierState.md), so callers obtain the extension with `GitmaticaVerifiers.extension(SchematicVerifier)`, which throws `IllegalStateException("Gitmatica verifier mixin was not applied")` when the cast fails. All method names carry the `gitmatica$` prefix to keep them out of Litematica's namespace, and all of them must be called on the client thread that also drives the verifier and the GUI. Implementors must keep the read methods non-mutating and route every write through the verifier state so that the rendered overlays stay consistent.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaVerifier.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifier.java
skinparam packageStyle rectangle

rectangle "GitmaticaVerifier.java" <<FileLevel>> as file_GitmaticaVerifier {
}

@enduml
```

PlantUML sources: [light theme](GitmaticaVerifier_decomposition_light.puml) · [dark theme](GitmaticaVerifier_decomposition_dark.puml)

---

## gitmatica$getBlockMismatchesByPosition

### Signature
```java
Map<BlockPos, BlockMismatch> gitmatica$getBlockMismatchesByPosition()
```

### Description
Returns an immutable snapshot of Litematica's ordinary block mismatches keyed by position; Gitmatica's inventory mismatches are not included. The mixin implementation returns `Map.copyOf(this.blockMismatches)`, so each call produces a new unmodifiable map that does not observe later verifier changes.

### Parameters
None.

### Returns
`Map<BlockPos, BlockMismatch>`  -  unmodifiable position-to-mismatch snapshot of the block mismatches.

---

## gitmatica$getInventoryMismatchesByPosition

### Signature
```java
Map<BlockPos, BlockMismatch> gitmatica$getInventoryMismatchesByPosition()
```

### Description
Returns the currently visible inventory mismatches keyed by immutable position, as maintained by `GitmaticaVerifierState`. Hidden (ignored) inventory mismatches are not part of this map; the returned map is a copy, so callers cannot alter verifier state through it.

### Parameters
None.

### Returns
`Map<BlockPos, BlockMismatch>`  -  unmodifiable copy of the visible inventory mismatches.

---

## gitmatica$getWrongInventories

### Signature
```java
int gitmatica$getWrongInventories()
```

### Description
Returns the number of visible inventory mismatches, which is the size of the map returned by `gitmatica$getInventoryMismatchesByPosition`. Litematica's own wrong-state counter is patched by the mixin to add this value, so inventories are counted alongside block mismatches in the verifier summary.

### Parameters
None.

### Returns
`int`  -  count of visible inventory mismatches.

---

## gitmatica$hasIgnoredMismatches

### Signature
```java
boolean gitmatica$hasIgnoredMismatches()
```

### Description
Reports whether anything is currently hidden. The implementation combines Litematica's own ignored state mismatches with Gitmatica's hidden block mismatches, hidden inventory mismatches, and ignored inventory positions, so this is the single predicate the GUI consults before offering a restore action.

### Parameters
None.

### Returns
`boolean`  -  `true` when at least one block or inventory mismatch is hidden.

---

## gitmatica$hideMismatch

### Signature
```java
void gitmatica$hideMismatch(BlockMismatch mismatch)
```

### Description
Hides one mismatch. If the instance carries inventory metadata, `GitmaticaVerifierState.hideInventoryMismatch` moves it from the visible to the hidden inventory map and the mixin marks its chunk for an overlay rebuild; otherwise the entries equal to the mismatch are remembered for later restoration and Litematica's `ignoreStateMismatch` is called. Inventory mismatches are matched by identity, while ordinary block mismatches are matched by value, so a mismatch that fits neither case is left untouched.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatch` | `BlockMismatch` | Mismatch to ignore; typically one returned by a verifier map. |

### Returns
`void`

---

## gitmatica$resetHiddenMismatches

### Signature
```java
void gitmatica$resetHiddenMismatches()
```

### Description
Restores everything that `gitmatica$hideMismatch` hid. The implementation calls Litematica's `resetIgnoredStateMismatches()`, re-inserts the remembered hidden block mismatches into Litematica's position and state maps, restores the hidden inventory mismatches in `GitmaticaVerifierState`, then calls `updateMismatchOverlays()` and marks the restored inventory positions' chunks for rebuild.

### Parameters
None.

### Returns
`void`

---

## gitmatica$setChangeInfoHud

### Signature
```java
void gitmatica$setChangeInfoHud(boolean enabled)
```

### Description
Stores whether the change-info HUD is enabled in `GitmaticaVerifierState`. The change-viewer GUI calls it with `true` while the viewer is open; no in-tree caller passes `false` today, but the flag can be cleared through the same setter. Rendering reads the value back through `gitmatica$isChangeInfoHud`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `enabled` | `boolean` | New HUD state. |

### Returns
`void`

---

## gitmatica$isChangeInfoHud

### Signature
```java
boolean gitmatica$isChangeInfoHud()
```

### Description
Returns the stored change-info HUD flag, the read counterpart of `gitmatica$setChangeInfoHud`. No member of the current source tree calls it, so it is part of the published contract for callers that need to restore or mirror the viewer's HUD state rather than a value consumed internally today.

### Parameters
None.

### Returns
`boolean`  -  current change-info HUD state.

---

## gitmatica$setMismatchPositionsSelected

### Signature
```java
void gitmatica$setMismatchPositionsSelected(Collection<MismatchRenderPos> positions)
```

### Description
Stores the explicit selection of mismatch positions in `GitmaticaVerifierState` and immediately re-applies it by replacing the verifier's mismatch render-position collections. The applied set is the selection sorted by distance to the player and truncated to `Configs.InfoOverlays.VERIFIER_ERROR_HILIGHT_MAX_POSITIONS`, so a large selection does not bypass Litematica's render budget.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `positions` | `Collection<MismatchRenderPos>` | Positions to highlight; copied into the verifier state. |

### Returns
`void`

---

## gitmatica$setRenderThroughMismatchFilter

### Signature
```java
boolean gitmatica$setRenderThroughMismatchFilter(Collection<MismatchRenderPos> positions)
```

### Description
Installs a render-through filter that limits schematic rendering to the given mismatch positions, grouped by `MismatchType`. The verifier state builds a new active [`VerifierRenderFilter`](VerifierRenderFilter.md) with the previous revision plus one and returns `true`; when the same position set is already active the new filter is discarded and the method returns `false`, so callers can skip a chunk rebuild for an unchanged filter.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `positions` | `Collection<MismatchRenderPos>` | Positions the renderer should restrict itself to. |

### Returns
`boolean`  -  `true` when the active filter changed, `false` when the same set was already active.

---

## gitmatica$clearRenderThroughMismatchFilter

### Signature
```java
boolean gitmatica$clearRenderThroughMismatchFilter()
```

### Description
Deactivates the render-through filter by installing `VerifierRenderFilter.inactive(revision + 1)`, which restores unrestricted rendering. Returns `false` without touching the filter when it was already inactive, so repeated clears are cheap.

### Parameters
None.

### Returns
`boolean`  -  `true` when an active filter was cleared, `false` when there was nothing to clear.

---

## gitmatica$getRenderThroughMismatchFilter

### Signature
```java
VerifierRenderFilter gitmatica$getRenderThroughMismatchFilter()
```

### Description
Returns the filter currently installed in `GitmaticaVerifierState`; the value is never `null` and starts as an inactive filter at revision `0`. `MixinWorldRendererSchematic` reads it to decide whether to force normal render depth for the filtered base pass.

### Parameters
None.

### Returns
[`VerifierRenderFilter`](VerifierRenderFilter.md)  -  the current filter, active or inactive.

---

## gitmatica$hasInventoryMismatchForOverlay

### Signature
```java
boolean gitmatica$hasInventoryMismatchForOverlay(BlockPos position)
```

### Description
Tests whether a visible inventory mismatch exists at the position, using the same map that backs `gitmatica$getInventoryMismatchesByPosition`. The chunk renderer calls it per rendered position, together with the placement and verifier checks, to enable the inventory-mismatch overlay for that block.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Position to test; usually an immutable world position from the render loop. |

### Returns
`boolean`  -  `true` when a visible inventory mismatch is recorded at the position.

---

## See Also

- **Software Detailed Design:** [GitmaticaVerifier_SDD.md](./GitmaticaVerifier_SDD.md)
