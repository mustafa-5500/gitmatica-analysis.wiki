# GitmaticaVerifier — Software Detailed Design

> **API Documentation:** [GitmaticaVerifier.md](./GitmaticaVerifier.md)  
> **Source File:** [GitmaticaVerifier.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifier.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$getBlockMismatchesByPosition()`](#4-gitmaticagetblockmismatchesbyposition)
- [5. `gitmatica$getInventoryMismatchesByPosition()`](#5-gitmaticagetinventorymismatchesbyposition)
- [6. `gitmatica$getWrongInventories()`](#6-gitmaticagetwronginventories)
- [7. `gitmatica$hasIgnoredMismatches()`](#7-gitmaticahasignoredmismatches)
- [8. `gitmatica$hideMismatch()`](#8-gitmaticahidemismatch)
- [9. `gitmatica$resetHiddenMismatches()`](#9-gitmaticaresethiddenmismatches)
- [10. `gitmatica$setChangeInfoHud()`](#10-gitmaticasetchangeinfohud)
- [11. `gitmatica$isChangeInfoHud()`](#11-gitmaticaischangeinfohud)
- [12. `gitmatica$setMismatchPositionsSelected()`](#12-gitmaticasetmismatchpositionsselected)
- [13. `gitmatica$setRenderThroughMismatchFilter()`](#13-gitmaticasetrenderthroughmismatchfilter)
- [14. `gitmatica$clearRenderThroughMismatchFilter()`](#14-gitmaticaclearrenderthroughmismatchfilter)
- [15. `gitmatica$getRenderThroughMismatchFilter()`](#15-gitmaticagetrenderthroughmismatchfilter)
- [16. `gitmatica$hasInventoryMismatchForOverlay()`](#16-gitmaticahasinventorymismatchforoverlay)


## Usage

`GitmaticaVerifier` is applied to Litematica's `SchematicVerifier` at runtime by `MixinSchematicVerifier`, which declares `implements GitmaticaVerifier` on the target and forwards every member to a private `GitmaticaVerifierState` field. Gitmatica code never casts to the mixin: it calls `GitmaticaVerifiers.extension(SchematicVerifier)`, which returns the interface when the mixin was applied and throws `IllegalStateException("Gitmatica verifier mixin was not applied")` otherwise. `LvcVerifierDiffGroups` reads the mismatch snapshots, `LvcVerifierStartWorkflow` reads the inventory count, `GuiLvcChangeViewer` issues the hide/reset/HUD/selection commands, and the render mixins read the filter and the overlay predicate. Every method must be called from the client thread that drives the verifier, the renderer, and the GUI; the interface itself adds no synchronization.

---

## 1. Overview

Gitmatica needs capabilities that Litematica's verifier does not expose: a position-keyed view of mismatches, an inventory-mismatch count that participates in the verifier summary, a hide/restore cycle that covers Gitmatica's own mismatches, a change-info HUD flag, and a render filter that restricts schematic rendering to selected mismatch positions. Litematica's `SchematicVerifier` cannot be subclassed or edited, so the mod injects the behaviour with a mixin and publishes it through this interface. The interface is the seam that keeps the rest of Gitmatica free of mixin-time details: callers compile against plain methods, and the single `GitmaticaVerifiers.extension` helper is the only place that depends on the mixin having been applied.

The contract splits into four groups. Snapshot reads - `gitmatica$getBlockMismatchesByPosition`, `gitmatica$getInventoryMismatchesByPosition`, `gitmatica$getWrongInventories`, `gitmatica$hasInventoryMismatchForOverlay` - never mutate and return either copies or scalars. Hidden-mismatch lifecycle - `gitmatica$hasIgnoredMismatches`, `gitmatica$hideMismatch`, `gitmatica$resetHiddenMismatches` - keeps Litematica's ignore mechanism and Gitmatica's own hidden maps in step, including the chunk rebuilds that make the overlay follow the change. UI state - `gitmatica$setChangeInfoHud`, `gitmatica$isChangeInfoHud`, `gitmatica$setMismatchPositionsSelected` - records what the change viewer is currently showing. Render filtering - `gitmatica$setRenderThroughMismatchFilter`, `gitmatica$clearRenderThroughMismatchFilter`, `gitmatica$getRenderThroughMismatchFilter` - manages a revisioned [`VerifierRenderFilter`](VerifierRenderFilter.md) that the schematic renderer consults per position.

The invariant that holds the design together is that each write method routes through `GitmaticaVerifierState` rather than mutating Litematica's collections directly, with the single deliberate exception of restoring hidden block mismatches, which must go back into Litematica's own maps. The `gitmatica$` prefix is part of the contract: it keeps the injected methods out of Litematica's namespace and makes the call sites visibly Gitmatica-specific.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaVerifier.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.verifier;
```

```java
import java.util.Collection;
import java.util.Map;

import net.minecraft.core.BlockPos;

import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.BlockMismatch;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchRenderPos;
```

- `java.util.Collection`  -  the selection and filter setters accept a collection of `MismatchRenderPos`.
- `java.util.Map`  -  return type of both mismatch snapshots.
- `net.minecraft.core.BlockPos`  -  keys of the snapshots and the argument of the overlay predicate.
- `SchematicVerifier.BlockMismatch`  -  the Litematica record stored in the snapshots and passed to `gitmatica$hideMismatch`.
- `SchematicVerifier.MismatchRenderPos`  -  the type/position pair used by the explicit selection and the render filter.

`VerifierRenderFilter` is in the same package and therefore needs no import.

---

## 3. Class Declaration

```java
public interface GitmaticaVerifier
{
```

A plain interface with thirteen abstract methods and no superinterface, fields, default methods, or nested types. It exists solely to be implemented on Litematica's class by a mixin; it is not a service interface with multiple implementations, and `GitmaticaVerifiers.extension` relies on `instanceof` against the target object to prove the mixin was applied.

---

## 4. `gitmatica$getBlockMismatchesByPosition()`

```java
Map<BlockPos, BlockMismatch> gitmatica$getBlockMismatchesByPosition()
```

Returns an immutable snapshot of Litematica's block-mismatch map; the mixin implements it as `Map.copyOf(this.blockMismatches)`. The copy is defensive in both directions: callers cannot mutate verifier state through the result, and later verifier updates are not reflected in a previously obtained map. It is the position-keyed input `LvcVerifierDiffGroups` needs to build grouped change-viewer entries, because Litematica's public API only exposes mismatches grouped by type and state.

---

## 5. `gitmatica$getInventoryMismatchesByPosition()`

```java
Map<BlockPos, BlockMismatch> gitmatica$getInventoryMismatchesByPosition()
```

Returns `GitmaticaVerifierState.inventoryMismatches()`, an unmodifiable copy of the visible inventory mismatches keyed by immutable positions. Hidden inventory mismatches are deliberately excluded, so this is the "currently reportable" view; the implementation copies the map on every call, which keeps the returned snapshot consistent even while the verifier continues scanning.

---

## 6. `gitmatica$getWrongInventories()`

```java
int gitmatica$getWrongInventories()
```

Returns the size of the visible inventory-mismatch map. The mixin injects into Litematica's wrong-state count and adds this value, which is how inventory differences appear in the verifier summary and in the change viewer's totals without Litematica knowing about them. The count is derived on demand rather than cached, so it is always consistent with the snapshot method above.

---

## 7. `gitmatica$hasIgnoredMismatches()`

```java
boolean gitmatica$hasIgnoredMismatches()
```

Combines Litematica's ignored-state bookkeeping with `GitmaticaVerifierState.hasHiddenMismatches()`, which reports hidden block mismatches, hidden inventory mismatches, and ignored inventory positions. The mixin implements it as `!this.ignoredMismatches.isEmpty() || this.gitmatica$state.hasHiddenMismatches()`, so the GUI needs a single predicate to decide whether the restore action is meaningful regardless of which kind of mismatch was hidden.

---

## 8. `gitmatica$hideMismatch()`

```java
void gitmatica$hideMismatch(BlockMismatch mismatch)
```

Branches on `VerifierMismatchMetadata.isInventoryMismatch(mismatch)`. For an inventory mismatch it resolves the recorded position, calls `GitmaticaVerifierState.hideInventoryMismatch`, and marks that position's chunk for an overlay rebuild so the rendered inventory marker disappears. For a normal mismatch it collects every position in Litematica's block-mismatch map whose value equals the given mismatch, remembers those entries in the verifier state, and calls `SchematicVerifier.ignoreStateMismatch(mismatch)`. A mismatch that matches neither path is silently ignored, and hiding a position that is already hidden causes no error.

---

## 9. `gitmatica$resetHiddenMismatches()`

```java
void gitmatica$resetHiddenMismatches()
```

Undoes every hide. It first calls `resetIgnoredStateMismatches()` on the Litematica verifier, then re-inserts each remembered hidden block mismatch into the per-position mismatch map and into the state-pair position map for its mismatch type, then clears the remembered block set and restores the hidden inventory mismatches in `GitmaticaVerifierState`. It finishes by calling `updateMismatchOverlays()` and marking every restored inventory position's chunk for rebuild, so the overlay and the counts agree again immediately after the call.

---

## 10. `gitmatica$setChangeInfoHud()`

```java
void gitmatica$setChangeInfoHud(boolean enabled)
```

Forwards the flag to `GitmaticaVerifierState.setChangeInfoHud`. The change viewer calls it with `true` while it is open; no in-tree caller passes `false`, and the method itself performs no rendering or invalidation, so clearing the flag is purely a state change for whichever code reads it next.

---

## 11. `gitmatica$isChangeInfoHud()`

```java
boolean gitmatica$isChangeInfoHud()
```

Returns `GitmaticaVerifierState.changeInfoHud()`. It has no in-tree caller at present: it is published as the read counterpart of `gitmatica$setChangeInfoHud` so that a consumer can mirror or restore the viewer's flag without holding its own copy.

---

## 12. `gitmatica$setMismatchPositionsSelected()`

```java
void gitmatica$setMismatchPositionsSelected(Collection<MismatchRenderPos> positions)
```

Stores the collection as the explicit selection in `GitmaticaVerifierState` (`List.copyOf`, which also enables the selection) and then calls the mixin's `gitmatica$applyExplicitSelection` immediately. That application sorts the selection by squared distance to the player, truncates it to `Configs.InfoOverlays.VERIFIER_ERROR_HILIGHT_MAX_POSITIONS`, and replaces the verifier's `mismatchPositionsForRender` and `mismatchBlockPositionsForRender` collections. The immediate apply is what lets the change viewer highlight a selection as soon as it is made rather than waiting for the next verifier pass.

---

## 13. `gitmatica$setRenderThroughMismatchFilter()`

```java
boolean gitmatica$setRenderThroughMismatchFilter(Collection<MismatchRenderPos> positions)
```

Delegates to `GitmaticaVerifierState.setRenderFilter`, which constructs an active `VerifierRenderFilter` at the previous revision plus one and compares its position map with the current filter. When the positions are equal and the current filter is already active, the new filter is dropped and `false` is returned; otherwise the state adopts it and returns `true`. The boolean is the signal the caller uses to decide whether the schematic chunks must be rebuilt.

---

## 14. `gitmatica$clearRenderThroughMismatchFilter()`

```java
boolean gitmatica$clearRenderThroughMismatchFilter()
```

Delegates to `GitmaticaVerifierState.clearRenderFilter`, which replaces the filter with `VerifierRenderFilter.inactive(revision + 1)` and returns `true`, or returns `false` unchanged when no filter is active. The revision is bumped only on an actual change, so renderers that cache by revision are not invalidated by redundant clears.

---

## 15. `gitmatica$getRenderThroughMismatchFilter()`

```java
VerifierRenderFilter gitmatica$getRenderThroughMismatchFilter()
```

Returns the filter stored in `GitmaticaVerifierState`, which is never `null` and starts inactive at revision `0`. `MixinWorldRendererSchematic` calls `.active()` on it to decide whether to force normal render depth while a filtered base pass is being drawn; the revision is available for consumers that want to detect changes without comparing position sets.

---

## 16. `gitmatica$hasInventoryMismatchForOverlay()`

```java
boolean gitmatica$hasInventoryMismatchForOverlay(BlockPos position)
```

Returns `GitmaticaVerifierState.hasInventoryMismatch(position)`, a lookup in the visible inventory-mismatch map. The chunk renderer calls it for each position it is about to render, after checking that a placement with a verifier covers the position, and folds the answer into its render context so the inventory-mismatch overlay can be drawn for that block. Using the visible map means hidden inventory mismatches stop producing the overlay.
