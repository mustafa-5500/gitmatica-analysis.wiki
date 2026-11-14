# MixinSchematicVerifier — Software Detailed Design

> **API Documentation:** [MixinSchematicVerifier.md](./MixinSchematicVerifier.md)  
> **Source File:** [MixinSchematicVerifier.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/verifier/MixinSchematicVerifier.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `checkBlockStates()`](#5-checkblockstates)
- [6. `updateMismatchOverlays()`](#6-updatemismatchoverlays)
- [7. `gitmatica$queueTrackingOverlayBlockChange()`](#7-gitmaticaqueuetrackingoverlayblockchange)
- [8. `gitmatica$isPositionWithinVerificationArea()`](#8-gitmaticaispositionwithinverificationarea)
- [9. `gitmatica$clearVerifierState()`](#9-gitmaticaclearverifierstate)
- [10. `gitmatica$checkBlockAndInventory()`](#10-gitmaticacheckblockandinventory)
- [11. `gitmatica$startAfterAuthoritativeScan()`](#11-gitmaticastartafterauthoritativescan)
- [12. `gitmatica$filterStrongMismatchMarkers()`](#12-gitmaticafilterstrongmismatchmarkers)
- [13. `gitmatica$filterStrongMismatchBlockMarkers()`](#13-gitmaticafilterstrongmismatchblockmarkers)
- [14. `gitmatica$strongFilterActive()`](#14-gitmaticastrongfilteractive)
- [15. `gitmatica$includeInventoryErrors()`](#15-gitmaticaincludeinventoryerrors)
- [16. `gitmatica$applyExplicitSelectionAfterOverlayUpdate()`](#16-gitmaticaapplyexplicitselectionafteroverlayupdate)
- [17. `gitmatica$getBlockMismatchesByPosition()`](#17-gitmaticagetblockmismatchesbyposition)
- [18. `gitmatica$getInventoryMismatchesByPosition()`](#18-gitmaticagetinventorymismatchesbyposition)
- [19. `gitmatica$getWrongInventories()`](#19-gitmaticagetwronginventories)
- [20. `gitmatica$hasIgnoredMismatches()`](#20-gitmaticahasignoredmismatches)
- [21. `gitmatica$hideMismatch()`](#21-gitmaticahidemismatch)
- [22. `gitmatica$resetHiddenMismatches()`](#22-gitmaticaresethiddenmismatches)
- [23. `gitmatica$setChangeInfoHud()`](#23-gitmaticasetchangeinfohud)
- [24. `gitmatica$isChangeInfoHud()`](#24-gitmaticaischangeinfohud)
- [25. `gitmatica$setMismatchPositionsSelected()`](#25-gitmaticasetmismatchpositionsselected)
- [26. `gitmatica$setRenderThroughMismatchFilter()`](#26-gitmaticasetrenderthroughmismatchfilter)
- [27. `gitmatica$clearRenderThroughMismatchFilter()`](#27-gitmaticaclearrenderthroughmismatchfilter)
- [28. `gitmatica$getRenderThroughMismatchFilter()`](#28-gitmaticagetrenderthroughmismatchfilter)
- [29. `gitmatica$hasInventoryMismatchForOverlay()`](#29-gitmaticahasinventorymismatchforoverlay)
- [30. `gitmatica$applyExplicitSelection()`](#30-gitmaticaapplyexplicitselection)
- [31. `gitmatica$positionsFor()`](#31-gitmaticapositionsfor)
- [32. `gitmatica$markInventoryChunksForRebuild()`](#32-gitmaticamarkinventorychunksforrebuild)


## Usage

`MixinSchematicVerifier` is applied by Mixin when Litematica's `SchematicVerifier` class is loaded, once per verifier instance; Litematica constructs the verifier and Gitmatica code only casts it to [`GitmaticaVerifier`](../../integration/litematica/verifier/GitmaticaVerifier.md) to read or mutate Gitmatica-specific state. All hooks run on the client thread that drives verification, overlay updates, and GUI rendering; the only shared state is the per-instance `gitmatica$state`, whose render-filter mutators are `synchronized` while its other maps are plain linked maps. The mixin's lifecycle follows the verifier's: `gitmatica$clearVerifierState` resets the state when Litematica clears verifier data, and a new verifier gets a fresh state instance.

---

## 1. Overview

Litematica's verifier compares block states and reports missing, extra, wrong-block, wrong-state, and differing blocks, but it cannot represent differences inside block entities, so two containers with identical blocks and different contents verify as equal. `MixinSchematicVerifier` extends that verifier in place: it redirects the single `checkBlockStates` call inside `verifyChunk` to run Litematica's comparison and then compare container inventories through [`GitmaticaVerifierState`](../../integration/litematica/verifier/GitmaticaVerifierState.md), and it hooks `getTotalErrors`, `clearData`, the render-selection getters, and `startVerification` so inventory errors, hidden mismatches, filters, and Gitmatica's authoritative-scan start workflow behave as one verifier.

The mixin also gives Gitmatica a stable surface on the verifier: it implements the public [`GitmaticaVerifier`](../../integration/litematica/verifier/GitmaticaVerifier.md) interface, which exposes mismatch snapshots, hiding/resetting, the change-info HUD flag, an explicit render selection, and a render-through filter, instead of relying on fork-only methods. It suppresses Litematica's own `markBlockChanged` handling for semantic tracking placements and feeds changed positions back into `recheckQueue`, and it marks affected chunk columns for rebuild whenever inventory mismatches are hidden, restored, or cleared so overlay geometry does not go stale.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinSchematicVerifier.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/verifier/MixinSchematicVerifier.java
skinparam packageStyle rectangle

rectangle "MixinSchematicVerifier.java" <<FileLevel>> as file_MixinSchematicVerifier {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinSchematicVerifier {
    component "MixinSchematicVerifier.java::<b>applyExplicitSelection()</b>" <<FunctionLevel>> as m_1
    component "MixinSchematicVerifier.java::<b>applyExplicitSelectionAfterOverlayUpdate()</b>" <<FunctionLevel>> as m_2
    component "MixinSchematicVerifier.java::<b>checkBlockAndInventory()</b>" <<FunctionLevel>> as m_3
    component "MixinSchematicVerifier.java::<b>clearRenderThroughMismatchFilter()</b>" <<FunctionLevel>> as m_4
    component "MixinSchematicVerifier.java::<b>clearVerifierState()</b>" <<FunctionLevel>> as m_5
    component "MixinSchematicVerifier.java::<b>filterStrongMismatchBlockMarkers()</b>" <<FunctionLevel>> as m_6
    component "MixinSchematicVerifier.java::<b>filterStrongMismatchMarkers()</b>" <<FunctionLevel>> as m_7
    component "MixinSchematicVerifier.java::<b>getBlockMismatchesByPosition()</b>" <<FunctionLevel>> as m_8
    component "MixinSchematicVerifier.java::<b>getInventoryMismatchesByPosition()</b>" <<FunctionLevel>> as m_9
    component "MixinSchematicVerifier.java::<b>getRenderThroughMismatchFilter()</b>" <<FunctionLevel>> as m_10
    component "MixinSchematicVerifier.java::<b>getWrongInventories()</b>" <<FunctionLevel>> as m_11
    component "MixinSchematicVerifier.java::<b>hasIgnoredMismatches()</b>" <<FunctionLevel>> as m_12
    component "MixinSchematicVerifier.java::<b>hasInventoryMismatchForOverlay()</b>" <<FunctionLevel>> as m_13
    component "MixinSchematicVerifier.java::<b>hideMismatch()</b>" <<FunctionLevel>> as m_14
    component "MixinSchematicVerifier.java::<b>includeInventoryErrors()</b>" <<FunctionLevel>> as m_15
    component "MixinSchematicVerifier.java::<b>isChangeInfoHud()</b>" <<FunctionLevel>> as m_16
    component "MixinSchematicVerifier.java::<b>isPositionWithinVerificationArea()</b>" <<FunctionLevel>> as m_17
    component "MixinSchematicVerifier.java::<b>markInventoryChunksForRebuild()</b>" <<FunctionLevel>> as m_18
    component "MixinSchematicVerifier.java::<b>positionsFor()</b>" <<FunctionLevel>> as m_19
    component "MixinSchematicVerifier.java::<b>queueTrackingOverlayBlockChange()</b>" <<FunctionLevel>> as m_20
    component "MixinSchematicVerifier.java::<b>resetHiddenMismatches()</b>" <<FunctionLevel>> as m_21
    component "MixinSchematicVerifier.java::<b>setChangeInfoHud()</b>" <<FunctionLevel>> as m_22
    component "MixinSchematicVerifier.java::<b>setMismatchPositionsSelected()</b>" <<FunctionLevel>> as m_23
    component "MixinSchematicVerifier.java::<b>setRenderThroughMismatchFilter()</b>" <<FunctionLevel>> as m_24
    component "MixinSchematicVerifier.java::<b>startAfterAuthoritativeScan()</b>" <<FunctionLevel>> as m_25
    component "MixinSchematicVerifier.java::<b>strongFilterActive()</b>" <<FunctionLevel>> as m_26
  }
}

cloud "active()" as ext_31
cloud "changeInfoHud()" as ext_21
cloud "clear()" as ext_4
cloud "clearHiddenBlockMismatches()" as ext_24
cloud "clearRenderFilter()" as ext_8
cloud "compareInventory()" as ext_7
cloud "explicitSelectionEnabled()" as ext_1
cloud "getValue()" as ext_18
cloud "hasHiddenMismatches()" as ext_12
cloud "hasInventoryMismatch()" as ext_13
cloud "hiddenBlockMismatches()" as ext_23
cloud "hideInventoryMismatch()" as ext_16
cloud "initGui()" as ext_30
cloud "inventoryMismatches()" as ext_9
cloud "inventoryPosition()" as ext_15
cloud "isDirectStart()" as ext_28
cloud "isInventoryMismatch()" as ext_14
cloud "isSemanticTrackingPlacement()" as ext_22
cloud "of()" as ext_17
cloud "pos()" as ext_5
cloud "position()" as ext_2
cloud "put()" as ext_19
cloud "rememberHiddenBlockMismatches()" as ext_20
cloud "removeInventoryMismatchIfContainerChanged()" as ext_6
cloud "renderFilter()" as ext_11
cloud "restoreHiddenInventoryMismatches()" as ext_25
cloud "setExplicitSelection()" as ext_26
cloud "setRenderFilter()" as ext_27
cloud "sortedExplicitSelection()" as ext_3
cloud "sortedRenderFilterPositions()" as ext_10
cloud "startIfGitmatica()" as ext_29

m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
m_1 --> ext_4
m_1 --> ext_5
m_2 --> m_1
m_3 --> ext_6
m_3 --> ext_7
m_4 --> ext_8
m_5 --> m_18
m_5 --> ext_9
m_5 --> ext_4
m_6 <--> m_26
m_6 --> ext_2
m_6 --> ext_10
m_6 --> ext_5
m_7 <--> m_26
m_7 --> ext_2
m_7 --> ext_10
m_9 --> ext_9
m_10 --> ext_11
m_11 --> ext_9
m_12 --> ext_12
m_13 --> ext_13
m_14 --> ext_14
m_14 --> ext_15
m_14 --> ext_16
m_14 --> m_18
m_14 --> ext_17
m_14 --> ext_18
m_14 --> ext_19
m_14 --> ext_20
m_15 <--> m_11
m_16 --> ext_21
m_20 --> ext_22
m_20 <--> m_17
m_21 --> ext_23
m_21 --> ext_18
m_21 --> ext_19
m_21 <--> m_19
m_21 --> ext_17
m_21 --> ext_24
m_21 --> ext_25
m_21 --> m_18
m_21 --> ext_9
m_22 --> m_22
m_23 --> ext_26
m_23 --> m_1
m_24 --> ext_27
m_25 --> ext_28
m_25 --> ext_29
m_25 --> ext_30
m_26 --> ext_11
m_26 --> ext_31
@enduml
```

PlantUML sources: [light theme](MixinSchematicVerifier_decomposition_light.puml) · [dark theme](MixinSchematicVerifier_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.verifier;
```

```java
import java.util.ArrayList;
import java.util.Collection;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;
import com.google.common.collect.ArrayListMultimap;
import it.unimi.dsi.fastutil.objects.Object2ObjectOpenHashMap;
import org.apache.commons.lang3.tuple.Pair;
import org.spongepowered.asm.mixin.Final;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.Shadow;
import org.spongepowered.asm.mixin.Unique;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.Redirect;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfoReturnable;

import net.minecraft.client.Minecraft;
import net.minecraft.client.multiplayer.ClientLevel;
import net.minecraft.core.BlockPos;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.level.chunk.ChunkAccess;

import fi.dy.masa.litematica.config.Configs;
import fi.dy.masa.litematica.config.Hotkeys;
import fi.dy.masa.litematica.gui.GuiSchematicVerifier;
import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.BlockMismatch;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchRenderPos;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchType;
import fi.dy.masa.litematica.util.BlockInfoListType;
import fi.dy.masa.malilib.util.WorldUtils;
import fi.dy.masa.malilib.interfaces.ICompletionListener;
import fi.dy.masa.malilib.util.GuiUtils;
import fi.dy.masa.malilib.util.position.IntBoundingBox;
import fi.dy.masa.litematica.world.WorldSchematic;
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifier;
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifierState;
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifierStartGuard;
import me.arnavpmr.lvc.gui.LvcVerifierStartWorkflow;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierMismatchMetadata;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierRenderFilter;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
```

- `java.util` — collection types for the hidden-mismatch bookkeeping and the ordered map `gitmatica$hideMismatch` fills.
- Guava / fastutil / commons-lang3 — the concrete collection types and `Pair` state keys used by Litematica's verifier internals (`ArrayListMultimap`, `Object2ObjectOpenHashMap`, `Pair`).
- Mixin runtime (`Mixin`, `Shadow`, `Final`, `Unique`, `At`, `Inject`, `Redirect`, callback types) — target declaration, accessors to target fields/methods, per-mixin state, and the hook points.
- Minecraft (`Minecraft`, `ClientLevel`, `BlockPos`, `Level`, `BlockState`, `ChunkAccess`) — player/level lookup, positions, block states, and chunk access for inventory comparison.
- Litematica (`SchematicVerifier`, nested `BlockMismatch`/`MismatchRenderPos`/`MismatchType`, `SchematicPlacement`, `WorldSchematic`, `GuiSchematicVerifier`, `DataManager`, `Configs`, `Hotkeys`, `BlockInfoListType`) — the target class, its data model, GUI refresh, chunk-rebuild manager, and the render-through settings.
- malilib (`WorldUtils`, `ICompletionListener`, `GuiUtils`, `IntBoundingBox`) — best-world resolution, completion listener type, current screen, and box containment.
- Gitmatica (`GitmaticaVerifier`, `GitmaticaVerifierState`, `GitmaticaVerifierStartGuard`, `VerifierMismatchMetadata`, `VerifierRenderFilter`, `LvcVerifierStartWorkflow`, `LvcTrackingOverlayService`) — the implemented contract, state owner, start guard, mismatch metadata tagging, filter type, authoritative start workflow, and semantic-placement test.

---

## 3. Class Declaration

```java
@Mixin(SchematicVerifier.class)
abstract class MixinSchematicVerifier implements GitmaticaVerifier
{
```

The `@Mixin(SchematicVerifier.class)` target is Litematica's verifier; the class is `abstract` and package-private because it is never instantiated directly, only merged into the target. Implementing `GitmaticaVerifier` turns every instrumented `SchematicVerifier` into that contract without touching Litematica's own class hierarchy. The declared `@Inject`/`@Redirect` handlers intercept `markBlockChanged`, `clearData`, `verifyChunk`'s `checkBlockStates` call, `startVerification`, both render-selection getters, `getTotalErrors`, and `updateMismatchOverlays`.

---

## 4. Instance Fields

```java
@Shadow @Final private Minecraft mc;
@Shadow private ClientLevel worldClient;
@Shadow private WorldSchematic worldSchematic;
@Shadow @Final private Object2ObjectOpenHashMap<BlockPos, BlockMismatch> blockMismatches;
@Shadow @Final private HashSet<Pair<BlockState, BlockState>> ignoredMismatches;
@Shadow @Final private ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos> missingBlocksPositions;
@Shadow @Final private ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos> extraBlocksPositions;
@Shadow @Final private ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos> wrongBlocksPositions;
@Shadow @Final private ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos> wrongStatesPositions;
@Shadow @Final private ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos> diffBlocksPositions;
@Shadow @Final private Set<BlockPos> recheckQueue;
@Shadow private SchematicPlacement schematicPlacement;
@Shadow @Final private List<MismatchRenderPos> mismatchPositionsForRender;
@Shadow @Final private List<BlockPos> mismatchBlockPositionsForRender;
@Unique private final GitmaticaVerifierState gitmatica$state;
```

| Field | Type | Description |
|-------|------|-------------|
| `mc` | `Minecraft` | Target's client handle; read for `player` in the filter/selection paths. |
| `worldClient` | `ClientLevel` | Target's client world; read as the fallback world and as the identity comparison in `gitmatica$checkBlockAndInventory`. |
| `worldSchematic` | `WorldSchematic` | Expected-side world for `compareInventory`; a null value disables inventory comparison for that call. |
| `blockMismatches` | `Object2ObjectOpenHashMap<BlockPos, BlockMismatch>` | Live block mismatches; snapshotted for the interface and mutated by `gitmatica$resetHiddenMismatches`. |
| `ignoredMismatches` | `HashSet<Pair<BlockState, BlockState>>` | Litematica's ignored state pairs; contributes to `gitmatica$hasIgnoredMismatches`. |
| `missingBlocksPositions` | `ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos>` | Position bucket for `MISSING`. |
| `extraBlocksPositions` | `ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos>` | Position bucket for `EXTRA`. |
| `wrongBlocksPositions` | `ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos>` | Position bucket for `WRONG_BLOCK`. |
| `wrongStatesPositions` | `ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos>` | Position bucket for `WRONG_STATE`. |
| `diffBlocksPositions` | `ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos>` | Position bucket for `DIFF_BLOCK`. |
| `recheckQueue` | `Set<BlockPos>` | Target's pending-recheck set; receives immutable changed positions. |
| `schematicPlacement` | `SchematicPlacement` | Placement under verification; null-checked by the area test and semantic test. |
| `mismatchPositionsForRender` | `List<MismatchRenderPos>` | Render list cleared and refilled by `gitmatica$applyExplicitSelection`. |
| `mismatchBlockPositionsForRender` | `List<BlockPos>` | Position-only render list kept parallel to the above. |
| `gitmatica$state` | `GitmaticaVerifierState` | Final per-instance Gitmatica state; created eagerly and never replaced, only cleared. |

---

## 5. `checkBlockStates()`

```java
@Shadow protected abstract void checkBlockStates(
        int x,
        int y,
        int z,
        BlockState expected,
        BlockState found)
```

Shadow accessor to the target's protected `checkBlockStates(int, int, int, BlockState, BlockState)`; Mixin supplies the implementation from `SchematicVerifier`. It is the original per-block comparison, invoked once per block from `gitmatica$checkBlockAndInventory` before any inventory work so Litematica's mismatch buckets stay authoritative.

---

## 6. `updateMismatchOverlays()`

```java
@Shadow protected abstract void updateMismatchOverlays()
```

Shadow accessor to the target's protected overlay refresh. `gitmatica$resetHiddenMismatches` calls it after re-inserting restored mismatches so the overlay render data is rebuilt from the updated maps.

---

## 7. `gitmatica$queueTrackingOverlayBlockChange()`

```java
@Inject(method = "markBlockChanged", at = @At("HEAD"), cancellable = true)
private void gitmatica$queueTrackingOverlayBlockChange(
        BlockPos position,
        CallbackInfo callbackInfo)
```

Injected at the head of `markBlockChanged` with cancellation. If `LvcTrackingOverlayService.isSemanticTrackingPlacement(this.schematicPlacement)` is `false` the handler returns without cancelling and Litematica's own change handling runs unchanged. For a semantic tracking placement it cancels unconditionally; before that, if the verifier `isFinished()` and `gitmatica$isPositionWithinVerificationArea(position)` is `true`, it adds `position.immutable()` to `recheckQueue` so the changed block is verified again without a full re-scan.

---

## 8. `gitmatica$isPositionWithinVerificationArea()`

```java
@Unique
private boolean gitmatica$isPositionWithinVerificationArea(BlockPos position)
```

Returns `false` when `schematicPlacement` is `null`, and for placements whose `getSchematicVerifierType()` is `BlockInfoListType.RENDER_LAYERS` also when `DataManager.getRenderLayerRange().isPositionWithinRange(position)` is `false`, mirroring the area Litematica actually verifies. It then fetches `getBoxesWithinChunk(position.getX() >> 4, position.getZ() >> 4)` and iterates the box values, returning `true` when the position lies within `[minX, maxX]` × `[minY, maxY]` × `[minZ, maxZ]` inclusive. If no box matches it returns `false`.

---

## 9. `gitmatica$clearVerifierState()`

```java
@Inject(method = "clearData", at = @At("HEAD"))
private void gitmatica$clearVerifierState(CallbackInfo callbackInfo)
```

Injected at the head of `clearData`, before Litematica discards its mismatch data. It takes the key set of `gitmatica$state.inventoryMismatches()` and marks each container's chunk column for rebuild, then calls `gitmatica$state.clear()`, which unregisters mismatch metadata, drops hidden and ignored entries, clears the explicit selection, and bumps the render filter to an inactive revision (revision + 1). The rebuild step happens first so the markers removed by `clear()` disappear from the overlays.

---

## 10. `gitmatica$checkBlockAndInventory()`

```java
@Redirect(
        method = "verifyChunk",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/litematica/schematic/verifier/SchematicVerifier;checkBlockStates(IIILnet/minecraft/world/level/block/state/BlockState;Lnet/minecraft/world/level/block/state/BlockState;)V"))
private void gitmatica$checkBlockAndInventory(
        SchematicVerifier verifier,
        int x,
        int y,
        int z,
        BlockState expected,
        BlockState found,
        ChunkAccess chunkClient,
        ChunkAccess chunkSchematic,
        IntBoundingBox box)
```

Redirects the `checkBlockStates` invocation inside `verifyChunk`. The original check runs first, then `gitmatica$state.removeInventoryMismatchIfContainerChanged(position, expected, found)` drops a stale inventory mismatch unless both states are the same block and both still carry block entities. If either state has no block entity, or `worldSchematic` is `null`, the handler returns.

Otherwise it resolves the world that actually holds the block: `WorldUtils.getBestWorld(this.mc)`, falling back to `this.worldClient` when that is null. With a world available it starts from the `chunkClient` argument, but if the best world is not `worldClient` and `hasChunk(position.getX() >> 4, position.getZ() >> 4)` is true it re-reads that chunk, so a server-side or integrated world is preferred over a stale client chunk. It then reads the authoritative state at `position` and calls `gitmatica$state.compareInventory(position, expected, authoritativeState, chunkSchematic, foundChunk, worldSchematic, foundWorld)`. The `verifier` and `box` parameters are unused.

---

## 11. `gitmatica$startAfterAuthoritativeScan()`

```java
@Inject(method = "startVerification", at = @At("HEAD"), cancellable = true)
private void gitmatica$startAfterAuthoritativeScan(
        ClientLevel clientWorld,
        WorldSchematic schematicWorld,
        fi.dy.masa.litematica.schematic.placement.SchematicPlacement placement,
        ICompletionListener completionListener,
        CallbackInfo callbackInfo)
```

Injected at the head of `startVerification`. When `GitmaticaVerifierStartGuard.isDirectStart()` is `true` the handler returns immediately, so the original start runs; the guard uses a `ThreadLocal` flag set by `runDirectly`, which is how the workflow re-enters `startVerification` without recursion. Otherwise it calls `LvcVerifierStartWorkflow.startIfGitmatica(placement, completionListener, refreshGui)`; the refresh callback re-initialises the current screen when it is a `GuiSchematicVerifier` (`GuiUtils.getCurrentScreen()`). If the workflow returns `true` the original start is cancelled. The `clientWorld` and `schematicWorld` parameters are unused.

---

## 12. `gitmatica$filterStrongMismatchMarkers()`

```java
@Inject(method = "getSelectedMismatchPositionsForRender", at = @At("HEAD"), cancellable = true)
private void gitmatica$filterStrongMismatchMarkers(
        CallbackInfoReturnable<List<MismatchRenderPos>> callbackInfo)
```

Injected at the head of `getSelectedMismatchPositionsForRender`. If `gitmatica$strongFilterActive()` is `false` or `mc.player` is `null` the handler returns and Litematica's selection is used. Otherwise it reads the cap from `Configs.InfoOverlays.VERIFIER_ERROR_HILIGHT_MAX_POSITIONS`, takes the player's block position as the sort center, and replaces the return value with `gitmatica$state.sortedRenderFilterPositions(center, maximum)`, which is distance-sorted and already truncated to the cap.

---

## 13. `gitmatica$filterStrongMismatchBlockMarkers()`

```java
@Inject(method = "getSelectedMismatchBlockPositionsForRender", at = @At("HEAD"), cancellable = true)
private void gitmatica$filterStrongMismatchBlockMarkers(
        CallbackInfoReturnable<List<BlockPos>> callbackInfo)
```

The position-only twin of the previous hook. Under the same guard it requests `sortedRenderFilterPositions(center, maximum)`, projects each `MismatchRenderPos` to `pos()`, and returns `List.copyOf(positions)`, keeping the two render-selection lists consistent.

---

## 14. `gitmatica$strongFilterActive()`

```java
@Unique
private boolean gitmatica$strongFilterActive()
```

Combines two conditions: `gitmatica$state.renderFilter().active()` must be `true`, and overlay render-through must be in effect — either the `Configs.Visuals.SCHEMATIC_OVERLAY_RENDER_THROUGH` boolean is set or `Hotkeys.RENDER_OVERLAY_THROUGH_BLOCKS.getKeybind().isKeybindHeld()` is held right now. The second condition ties the strong filter to the moment the player is actually seeing through blocks, so the filter does not restrict normal marker rendering.

---

## 15. `gitmatica$includeInventoryErrors()`

```java
@Inject(method = "getTotalErrors", at = @At("RETURN"), cancellable = true)
private void gitmatica$includeInventoryErrors(CallbackInfoReturnable<Integer> callbackInfo)
```

Injected at the return of `getTotalErrors`. It adds `gitmatica$getWrongInventories()` to the value Litematica produced and writes the sum back, so container differences contribute to the verifier's total error count and to the GUI's error display.

---

## 16. `gitmatica$applyExplicitSelectionAfterOverlayUpdate()`

```java
@Inject(method = "updateMismatchOverlays", at = @At("TAIL"))
private void gitmatica$applyExplicitSelectionAfterOverlayUpdate(CallbackInfo callbackInfo)
```

Injected at the tail of `updateMismatchOverlays`, after Litematica rebuilt the render lists. It calls `gitmatica$applyExplicitSelection` so a selection installed by `gitmatica$setMismatchPositionsSelected` is re-applied rather than discarded by the refresh; it is a no-op when no explicit selection is enabled.

---

## 17. `gitmatica$getBlockMismatchesByPosition()`

```java
public Map<BlockPos, BlockMismatch> gitmatica$getBlockMismatchesByPosition()
```

Implements the [`GitmaticaVerifier`](../../integration/litematica/verifier/GitmaticaVerifier.md) accessor as `Map.copyOf(this.blockMismatches)`. The copy is immutable and detached from Litematica's live map, so callers can iterate it while the verifier continues to mutate `blockMismatches`.

---

## 18. `gitmatica$getInventoryMismatchesByPosition()`

```java
public Map<BlockPos, BlockMismatch> gitmatica$getInventoryMismatchesByPosition()
```

Returns `gitmatica$state.inventoryMismatches()`, which is itself `Map.copyOf` of the state's ordered mismatch map, so the caller cannot alter Gitmatica's recorded container mismatches.

---

## 19. `gitmatica$getWrongInventories()`

```java
public int gitmatica$getWrongInventories()
```

Returns the size of `gitmatica$state.inventoryMismatches()`; this is the count added to Litematica's total by `gitmatica$includeInventoryErrors` and the number the GUI reports as wrong inventories.

---

## 20. `gitmatica$hasIgnoredMismatches()`

```java
public boolean gitmatica$hasIgnoredMismatches()
```

Returns `true` when either Litematica's `ignoredMismatches` set is non-empty or `gitmatica$state.hasHiddenMismatches()` reports hidden blocks, hidden inventories, or ignored inventory positions. The GUI uses it to decide whether a reset action is available.

---

## 21. `gitmatica$hideMismatch()`

```java
public void gitmatica$hideMismatch(BlockMismatch mismatch)
```

Dispatches on `VerifierMismatchMetadata.isInventoryMismatch(mismatch)`. Inventory mismatches are handed to `gitmatica$state.hideInventoryMismatch(mismatch)` and, when `inventoryPosition(mismatch)` yields a position, that container's chunk is marked for rebuild. Block mismatches are treated differently: the handler builds a `LinkedHashMap` of every `blockMismatches` entry whose value equals `mismatch`, using immutable keys, records it with `gitmatica$state.rememberHiddenBlockMismatches(hidden)`, and only then calls the target's `ignoreStateMismatch(mismatch)`. The copy is taken before that call because `gitmatica$resetHiddenMismatches` later restores the entries from the recorded map.

---

## 22. `gitmatica$resetHiddenMismatches()`

```java
public void gitmatica$resetHiddenMismatches()
```

First calls the target's `resetIgnoredStateMismatches`, then re-inserts each remembered block mismatch: `blockMismatches.put(position, mismatch)` and `gitmatica$positionsFor(mismatch.mismatchType()).put(Pair.of(mismatch.stateExpected(), mismatch.stateFound()), position)`. It clears the hidden block map, calls `gitmatica$state.restoreHiddenInventoryMismatches()` to move hidden inventories back into the live map, calls `updateMismatchOverlays()` to refresh rendering, and finally marks the chunks of all current inventory mismatches for rebuild. A mismatch type that `gitmatica$positionsFor` cannot map aborts with `IllegalArgumentException`.

---

## 23. `gitmatica$setChangeInfoHud()`

```java
public void gitmatica$setChangeInfoHud(boolean enabled)
```

Delegates to `gitmatica$state.setChangeInfoHud(enabled)`, storing whether the verifier's change-info HUD should be drawn.

---

## 24. `gitmatica$isChangeInfoHud()`

```java
public boolean gitmatica$isChangeInfoHud()
```

Returns `gitmatica$state.changeInfoHud()`, the flag last set through `gitmatica$setChangeInfoHud`.

---

## 25. `gitmatica$setMismatchPositionsSelected()`

```java
public void gitmatica$setMismatchPositionsSelected(Collection<MismatchRenderPos> positions)
```

Copies `positions` into the state via `setExplicitSelection`, which also enables explicit selection even for an empty collection, and immediately calls `gitmatica$applyExplicitSelection` so both render lists reflect the new selection without waiting for the next overlay update.

---

## 26. `gitmatica$setRenderThroughMismatchFilter()`

```java
public boolean gitmatica$setRenderThroughMismatchFilter(Collection<MismatchRenderPos> positions)
```

Delegates to `gitmatica$state.setRenderFilter(positions)`. The state method is `synchronized`: it builds an active `VerifierRenderFilter` at `revision + 1`, returns `false` without mutation if the positions equal the current active filter's, and otherwise installs it and returns `true`. A `false` result therefore means the filter was already showing exactly these positions.

---

## 27. `gitmatica$clearRenderThroughMismatchFilter()`

```java
public boolean gitmatica$clearRenderThroughMismatchFilter()
```

Delegates to the synchronized `gitmatica$state.clearRenderFilter()`. If the current filter is inactive it returns `false` and changes nothing; otherwise it replaces it with `VerifierRenderFilter.inactive(revision + 1)` and returns `true`.

---

## 28. `gitmatica$getRenderThroughMismatchFilter()`

```java
public VerifierRenderFilter gitmatica$getRenderThroughMismatchFilter()
```

Returns `gitmatica$state.renderFilter()`, the current immutable filter value object (active or inactive), which also carries the revision used to invalidate cached render data.

---

## 29. `gitmatica$hasInventoryMismatchForOverlay()`

```java
public boolean gitmatica$hasInventoryMismatchForOverlay(BlockPos position)
```

Delegates to `gitmatica$state.hasInventoryMismatch(position)`, which checks the live inventory-mismatch map. The inventory overlay uses this to decide whether a container position should be drawn specially; hidden inventory mismatches are not in that map, so they are not reported.

---

## 30. `gitmatica$applyExplicitSelection()`

```java
@Unique
private void gitmatica$applyExplicitSelection()
```

Returns immediately when `gitmatica$state.explicitSelectionEnabled()` is `false` or `mc.player` is `null`. Otherwise it reads `Configs.InfoOverlays.VERIFIER_ERROR_HILIGHT_MAX_POSITIONS`, takes `BlockPos.containing(mc.player.position())` as the center, and obtains `sortedExplicitSelection(center, maximum)` — distance-sorted and truncated to the cap. It clears both shadow render lists and refills them in that order, adding each `MismatchRenderPos` and its `pos()`.

---

## 31. `gitmatica$positionsFor()`

```java
@Unique
private ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos> gitmatica$positionsFor(MismatchType type)
```

Maps a mismatch category to the shadow multimap that stores its positions: `MISSING` → `missingBlocksPositions`, `EXTRA` → `extraBlocksPositions`, `WRONG_BLOCK` → `wrongBlocksPositions`, `WRONG_STATE` → `wrongStatesPositions`, `DIFF_BLOCK` → `diffBlocksPositions`. The `default` arm throws `IllegalArgumentException("Unsupported mismatch type " + type)`, so `gitmatica$resetHiddenMismatches` fails loudly if Litematica ever adds a category this switch does not cover.

---

## 32. `gitmatica$markInventoryChunksForRebuild()`

```java
@Unique
private void gitmatica$markInventoryChunksForRebuild(Collection<BlockPos> positions)
```

For each position it calls `DataManager.getSchematicPlacementManager().markChunkForRebuild(position.getX() >> 4, position.getZ() >> 4)`, converting the block position to chunk coordinates. This is the mixin's only rendering-side-effect: it invalidates chunk meshes so inventory markers added or removed by hide/reset/clear become visible. An empty collection performs no calls.
