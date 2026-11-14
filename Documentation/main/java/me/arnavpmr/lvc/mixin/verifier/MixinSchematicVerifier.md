# MixinSchematicVerifier

> **Software Detailed Documentation:** [MixinSchematicVerifier_SDD.md](./MixinSchematicVerifier_SDD.md)  
> **Source File:** [MixinSchematicVerifier.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/verifier/MixinSchematicVerifier.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [checkBlockStates](#checkblockstates)
- [updateMismatchOverlays](#updatemismatchoverlays)
- [gitmatica$queueTrackingOverlayBlockChange](#gitmaticaqueuetrackingoverlayblockchange)
- [gitmatica$isPositionWithinVerificationArea](#gitmaticaispositionwithinverificationarea)
- [gitmatica$clearVerifierState](#gitmaticaclearverifierstate)
- [gitmatica$checkBlockAndInventory](#gitmaticacheckblockandinventory)
- [gitmatica$startAfterAuthoritativeScan](#gitmaticastartafterauthoritativescan)
- [gitmatica$filterStrongMismatchMarkers](#gitmaticafilterstrongmismatchmarkers)
- [gitmatica$filterStrongMismatchBlockMarkers](#gitmaticafilterstrongmismatchblockmarkers)
- [gitmatica$strongFilterActive](#gitmaticastrongfilteractive)
- [gitmatica$includeInventoryErrors](#gitmaticaincludeinventoryerrors)
- [gitmatica$applyExplicitSelectionAfterOverlayUpdate](#gitmaticaapplyexplicitselectionafteroverlayupdate)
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
- [gitmatica$applyExplicitSelection](#gitmaticaapplyexplicitselection)
- [gitmatica$positionsFor](#gitmaticapositionsfor)
- [gitmatica$markInventoryChunksForRebuild](#gitmaticamarkinventorychunksforrebuild)
- [See Also](#see-also)


## Usage

`MixinSchematicVerifier` is the Mixin `@Mixin(SchematicVerifier.class)` implementation of [`GitmaticaVerifier`](../../integration/litematica/verifier/GitmaticaVerifier.md), the stable interface through which Gitmatica's verifier GUI, overlay, and inventory-preview code reach Litematica's verification state. Mixin applies it automatically to every `SchematicVerifier` instance, so callers never construct it; they cast the verifier to `GitmaticaVerifier` and invoke the `gitmatica$...` methods. The instance is only valid while Litematica owns the verifier, its shadow `schematicPlacement` may be `null`, and the state it exposes is meaningful only after a verification has run or started.

---

## Decomposition Diagram

Function-level call decomposition for `MixinSchematicVerifier.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `mc` (`Minecraft`)  -  shadow accessor to the target's client instance; never reassigned by this mixin, used to read the local player.
- `worldClient` (`ClientLevel`)  -  shadow accessor to the client world Litematica stored for the verification; may be `null` when no world is loaded.
- `worldSchematic` (`WorldSchematic`)  -  shadow accessor to the schematic world used as the expected side; null-checked before inventory comparison.
- `blockMismatches` (`Object2ObjectOpenHashMap<BlockPos, BlockMismatch>`)  -  shadow accessor to Litematica's live block-mismatch map, keyed by position.
- `ignoredMismatches` (`HashSet<Pair<BlockState, BlockState>>`)  -  shadow accessor to the state pairs Litematica chose to ignore.
- `missingBlocksPositions` (`ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos>`)  -  shadow accessor to positions whose expected block is absent.
- `extraBlocksPositions` (`ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos>`)  -  shadow accessor to positions with an unexpected block.
- `wrongBlocksPositions` (`ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos>`)  -  shadow accessor to positions holding the wrong block.
- `wrongStatesPositions` (`ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos>`)  -  shadow accessor to positions holding the right block with wrong state.
- `diffBlocksPositions` (`ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos>`)  -  shadow accessor to the remaining difference buckets.
- `recheckQueue` (`Set<BlockPos>`)  -  shadow accessor to Litematica's pending-recheck set; Gitmatica adds immutable positions here for changed blocks.
- `schematicPlacement` (`SchematicPlacement`)  -  shadow accessor to the placement under verification; can be `null`, in which case the mixin's area checks report `false`.
- `mismatchPositionsForRender` (`List<MismatchRenderPos>`)  -  shadow accessor to the render list that `gitmatica$applyExplicitSelection` rewrites when an explicit selection is enabled.
- `mismatchBlockPositionsForRender` (`List<BlockPos>`)  -  shadow accessor to the position-only render list kept in sync with `mismatchPositionsForRender`.
- `gitmatica$state` (`GitmaticaVerifierState`)  -  unique, per-verifier Gitmatica state: inventory mismatches, hidden/ignored entries, the change-info HUD flag, the explicit selection, and the render-through filter. Created eagerly on verifier construction and reset by `gitmatica$clearVerifierState`.

---

## checkBlockStates

### Signature
```java
@Shadow protected abstract void checkBlockStates(
        int x,
        int y,
        int z,
        BlockState expected,
        BlockState found)
```

### Description
Shadow accessor to the target `SchematicVerifier.checkBlockStates(int, int, int, BlockState, BlockState)`; the redirect calls it so Litematica's original per-block comparison still runs before Gitmatica adds inventory comparison.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Block X coordinate. |
| `y` | `int` | Block Y coordinate. |
| `z` | `int` | Block Z coordinate. |
| `expected` | `BlockState` | State from the schematic. |
| `found` | `BlockState` | State in the client world. |

### Returns
`void`

---

## updateMismatchOverlays

### Signature
```java
@Shadow protected abstract void updateMismatchOverlays()
```

### Description
Shadow accessor to the target's overlay-refresh method, invoked after `gitmatica$resetHiddenMismatches` restores entries so Litematica rebuilds its mismatch overlays.

### Parameters
None.

### Returns
`void`

---

## gitmatica$queueTrackingOverlayBlockChange

### Signature
```java
@Inject(method = "markBlockChanged", at = @At("HEAD"), cancellable = true)
private void gitmatica$queueTrackingOverlayBlockChange(
        BlockPos position,
        CallbackInfo callbackInfo)
```

### Description
Injected at the head of `markBlockChanged`. For non-Gitmatica placements it returns without cancelling. For a semantic tracking placement (`LvcTrackingOverlayService.isSemanticTrackingPlacement`) it optionally adds an immutable copy of `position` to `recheckQueue` when the verifier `isFinished()` and the position lies inside the placement's boxes, then always cancels the original call so Litematica does not process the change itself.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Changed block position; must be non-null. |
| `callbackInfo` | `CallbackInfo` | Injection callback, cancelled for semantic tracking placements. |

### Returns
`void`

---

## gitmatica$isPositionWithinVerificationArea

### Signature
```java
@Unique
private boolean gitmatica$isPositionWithinVerificationArea(BlockPos position)
```

### Description
Tests whether `position` belongs to the placement currently being verified. Returns `false` immediately when `schematicPlacement` is `null`; for a placement whose verifier type is `BlockInfoListType.RENDER_LAYERS` it also returns `false` when the position is outside `DataManager.getRenderLayerRange()`. Otherwise it scans `schematicPlacement.getBoxesWithinChunk(x >> 4, z >> 4)` and returns `true` on the first box containing the position (bounds inclusive on all axes).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Position to test against the active placement's boxes. |

### Returns
`boolean`  -  `true` when an active placement box contains the position.

---

## gitmatica$clearVerifierState

### Signature
```java
@Inject(method = "clearData", at = @At("HEAD"))
private void gitmatica$clearVerifierState(CallbackInfo callbackInfo)
```

### Description
Injected at the head of `clearData`. Before Litematica drops its data, it asks the placement manager to rebuild the chunks of every current inventory mismatch, then calls `gitmatica$state.clear()`, which unregisters mismatch metadata, clears hidden/ignored entries and the explicit selection, and advances the render filter to an inactive revision.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `callbackInfo` | `CallbackInfo` | Injection callback; not modified. |

### Returns
`void`

---

## gitmatica$checkBlockAndInventory

### Signature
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

### Description
Redirects the single `checkBlockStates` call inside `verifyChunk`. It runs the original check first, clears any stale inventory mismatch for the position (`removeInventoryMismatchIfContainerChanged`), and, when both states have block entities and `worldSchematic` is set, resolves the authoritative found chunk — preferring a `WorldUtils.getBestWorld(mc)` world other than `worldClient` when that world owns the column — and calls `gitmatica$state.compareInventory(...)` to record container differences. The `verifier` and `box` arguments are not read.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `verifier` | `SchematicVerifier` | Verifier instance the call targeted; unused. |
| `x` | `int` | Block X coordinate. |
| `y` | `int` | Block Y coordinate. |
| `z` | `int` | Block Z coordinate. |
| `expected` | `BlockState` | Schematic state at the position. |
| `found` | `BlockState` | Client state at the position. |
| `chunkClient` | `ChunkAccess` | Client chunk containing the position. |
| `chunkSchematic` | `ChunkAccess` | Schematic chunk containing the position. |
| `box` | `IntBoundingBox` | Chunk-local bounding box of the verification; unused. |

### Returns
`void`

---

## gitmatica$startAfterAuthoritativeScan

### Signature
```java
@Inject(method = "startVerification", at = @At("HEAD"), cancellable = true)
private void gitmatica$startAfterAuthoritativeScan(
        ClientLevel clientWorld,
        WorldSchematic schematicWorld,
        fi.dy.masa.litematica.schematic.placement.SchematicPlacement placement,
        ICompletionListener completionListener,
        CallbackInfo callbackInfo)
```

### Description
Injected at the head of `startVerification`. When `GitmaticaVerifierStartGuard.isDirectStart()` is set it returns, letting the original Litematica start proceed (this is how Gitmatica's own workflow avoids recursing). Otherwise it calls `LvcVerifierStartWorkflow.startIfGitmatica(placement, completionListener, refreshGui)`, where `refreshGui` re-initialises the current `GuiSchematicVerifier` screen, and cancels the original start when the workflow reports it handled the request.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `clientWorld` | `ClientLevel` | Client world passed by Litematica; unused. |
| `schematicWorld` | `WorldSchematic` | Schematic world passed by Litematica; unused. |
| `placement` | `SchematicPlacement` | Placement whose verification is starting. |
| `completionListener` | `ICompletionListener` | Listener forwarded to the workflow so it can signal completion. |
| `callbackInfo` | `CallbackInfo` | Injection callback, cancelled when the workflow handled the start. |

### Returns
`void`

---

## gitmatica$filterStrongMismatchMarkers

### Signature
```java
@Inject(method = "getSelectedMismatchPositionsForRender", at = @At("HEAD"), cancellable = true)
private void gitmatica$filterStrongMismatchMarkers(
        CallbackInfoReturnable<List<MismatchRenderPos>> callbackInfo)
```

### Description
Injected at the head of `getSelectedMismatchPositionsForRender`. When a strong filter is active (`gitmatica$strongFilterActive`) and a player exists, it replaces the returned list with the filter positions nearest the player, capped at `Configs.InfoOverlays.VERIFIER_ERROR_HILIGHT_MAX_POSITIONS`; otherwise it leaves Litematica's result untouched.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `callbackInfo` | `CallbackInfoReturnable<List<MismatchRenderPos>>` | Return-value callback replaced when the filter applies. |

### Returns
`void`

---

## gitmatica$filterStrongMismatchBlockMarkers

### Signature
```java
@Inject(method = "getSelectedMismatchBlockPositionsForRender", at = @At("HEAD"), cancellable = true)
private void gitmatica$filterStrongMismatchBlockMarkers(
        CallbackInfoReturnable<List<BlockPos>> callbackInfo)
```

### Description
Same filter as `gitmatica$filterStrongMismatchMarkers`, applied to the position-only list: it projects the sorted filter positions to `MismatchRenderPos.pos()` and returns an immutable copy, capped by the same configuration value.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `callbackInfo` | `CallbackInfoReturnable<List<BlockPos>>` | Return-value callback replaced when the filter applies. |

### Returns
`void`

---

## gitmatica$strongFilterActive

### Signature
```java
@Unique
private boolean gitmatica$strongFilterActive()
```

### Description
Reports whether the render-through mismatch filter should override Litematica's selection: the state's `renderFilter().active()` must be set and either `Configs.Visuals.SCHEMATIC_OVERLAY_RENDER_THROUGH` is on or the `Hotkeys.RENDER_OVERLAY_THROUGH_BLOCKS` keybind is currently held.

### Parameters
None.

### Returns
`boolean`  -  `true` when a filter is active and overlay render-through is in effect.

---

## gitmatica$includeInventoryErrors

### Signature
```java
@Inject(method = "getTotalErrors", at = @At("RETURN"), cancellable = true)
private void gitmatica$includeInventoryErrors(CallbackInfoReturnable<Integer> callbackInfo)
```

### Description
Injected at the return of `getTotalErrors`. It adds `gitmatica$getWrongInventories()` to Litematica's block-error count so inventory differences appear in the verifier's total, and stores the sum back into the return value.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `callbackInfo` | `CallbackInfoReturnable<Integer>` | Return-value callback carrying the original total. |

### Returns
`void`

---

## gitmatica$applyExplicitSelectionAfterOverlayUpdate

### Signature
```java
@Inject(method = "updateMismatchOverlays", at = @At("TAIL"))
private void gitmatica$applyExplicitSelectionAfterOverlayUpdate(CallbackInfo callbackInfo)
```

### Description
Injected at the tail of `updateMismatchOverlays`. It re-applies the explicit mismatch selection after Litematica has rebuilt the render lists, so a selection set through `gitmatica$setMismatchPositionsSelected` survives overlay updates.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `callbackInfo` | `CallbackInfo` | Injection callback; not modified. |

### Returns
`void`

---

## gitmatica$getBlockMismatchesByPosition

### Signature
```java
public Map<BlockPos, BlockMismatch> gitmatica$getBlockMismatchesByPosition()
```

### Description
Returns `Map.copyOf(blockMismatches)`: an immutable snapshot of Litematica's live block-mismatch map keyed by position. This implements the [`GitmaticaVerifier`](../../integration/litematica/verifier/GitmaticaVerifier.md) accessor, so callers depend on the interface rather than on Litematica's fields.

### Parameters
None.

### Returns
`Map<BlockPos, BlockMismatch>`  -  immutable copy of the current block mismatches.

---

## gitmatica$getInventoryMismatchesByPosition

### Signature
```java
public Map<BlockPos, BlockMismatch> gitmatica$getInventoryMismatchesByPosition()
```

### Description
Returns `gitmatica$state.inventoryMismatches()`, an immutable copy of the container mismatches Gitmatica recorded during verification, keyed by container position.

### Parameters
None.

### Returns
`Map<BlockPos, BlockMismatch>`  -  immutable copy of the inventory mismatches.

---

## gitmatica$getWrongInventories

### Signature
```java
public int gitmatica$getWrongInventories()
```

### Description
Returns the number of recorded inventory mismatches (`gitmatica$state.inventoryMismatches().size()`).

### Parameters
None.

### Returns
`int`  -  count of container mismatches, `0` when none were found.

---

## gitmatica$hasIgnoredMismatches

### Signature
```java
public boolean gitmatica$hasIgnoredMismatches()
```

### Description
Returns `true` when Litematica's `ignoredMismatches` is non-empty or Gitmatica's state holds hidden block or inventory mismatches, so the GUI can enable its "reset ignored" action.

### Parameters
None.

### Returns
`boolean`  -  `true` if any mismatch is currently ignored or hidden.

---

## gitmatica$hideMismatch

### Signature
```java
public void gitmatica$hideMismatch(BlockMismatch mismatch)
```

### Description
Hides a mismatch. Inventory mismatches are hidden in `gitmatica$state` and their container chunk is marked for rebuild. Block mismatches are first copied out of `blockMismatches` (matching entries whose value equals `mismatch`, keys made immutable) into the state's hidden map, then passed to Litematica's `ignoreStateMismatch`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatch` | `BlockMismatch` | Mismatch selected by the user; must be non-null. |

### Returns
`void`

---

## gitmatica$resetHiddenMismatches

### Signature
```java
public void gitmatica$resetHiddenMismatches()
```

### Description
Undoes `gitmatica$hideMismatch`: calls Litematica's `resetIgnoredStateMismatches`, re-inserts every remembered block mismatch into `blockMismatches` and its type-specific position multimap (`gitmatica$positionsFor`), clears the hidden block map, restores hidden inventory mismatches, refreshes overlays, and marks the restored inventory chunks for rebuild.

### Parameters
None.

### Returns
`void`

---

## gitmatica$setChangeInfoHud

### Signature
```java
public void gitmatica$setChangeInfoHud(boolean enabled)
```

### Description
Stores the change-info HUD visibility flag in `gitmatica$state`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `enabled` | `boolean` | Whether the HUD should be shown. |

### Returns
`void`

---

## gitmatica$isChangeInfoHud

### Signature
```java
public boolean gitmatica$isChangeInfoHud()
```

### Description
Returns the change-info HUD flag held by `gitmatica$state`.

### Parameters
None.

### Returns
`boolean`  -  current HUD visibility flag.

---

## gitmatica$setMismatchPositionsSelected

### Signature
```java
public void gitmatica$setMismatchPositionsSelected(Collection<MismatchRenderPos> positions)
```

### Description
Stores an explicit selection of render positions in `gitmatica$state` (enabling the selection) and immediately applies it with `gitmatica$applyExplicitSelection`, which rewrites both shadow render lists.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `positions` | `Collection<MismatchRenderPos>` | Positions to render; an empty collection still enables an (empty) selection. |

### Returns
`void`

---

## gitmatica$setRenderThroughMismatchFilter

### Signature
```java
public boolean gitmatica$setRenderThroughMismatchFilter(Collection<MismatchRenderPos> positions)
```

### Description
Activates a render-through filter containing `positions` via `gitmatica$state.setRenderFilter`. Returns `false` without changing anything when an active filter already holds exactly the same positions; otherwise the filter revision is advanced and `true` is returned.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `positions` | `Collection<MismatchRenderPos>` | Positions the filter should mark. |

### Returns
`boolean`  -  `true` when the filter state changed, `false` for a no-op.

---

## gitmatica$clearRenderThroughMismatchFilter

### Signature
```java
public boolean gitmatica$clearRenderThroughMismatchFilter()
```

### Description
Deactivates the render-through filter by advancing it to an inactive revision. Returns `false` when no filter was active.

### Parameters
None.

### Returns
`boolean`  -  `true` when an active filter was cleared.

---

## gitmatica$getRenderThroughMismatchFilter

### Signature
```java
public VerifierRenderFilter gitmatica$getRenderThroughMismatchFilter()
```

### Description
Returns the current `VerifierRenderFilter` held by `gitmatica$state`; never `null`.

### Parameters
None.

### Returns
`VerifierRenderFilter`  -  the current filter, active or inactive.

---

## gitmatica$hasInventoryMismatchForOverlay

### Signature
```java
public boolean gitmatica$hasInventoryMismatchForOverlay(BlockPos position)
```

### Description
Reports whether the state holds an inventory mismatch at `position`, used by the inventory overlay to decide whether to draw a container marker there.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Container position to test. |

### Returns
`boolean`  -  `true` if a container mismatch is recorded at the position.

---

## gitmatica$applyExplicitSelection

### Signature
```java
@Unique
private void gitmatica$applyExplicitSelection()
```

### Description
Rewrites `mismatchPositionsForRender` and `mismatchBlockPositionsForRender` from the state's explicit selection, keeping only the nearest `Configs.InfoOverlays.VERIFIER_ERROR_HILIGHT_MAX_POSITIONS` entries around `BlockPos.containing(mc.player.position())`. It is a no-op when no explicit selection is enabled or the player is absent.

### Parameters
None.

### Returns
`void`

---

## gitmatica$positionsFor

### Signature
```java
@Unique
private ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos> gitmatica$positionsFor(MismatchType type)
```

### Description
Maps a `MismatchType` to its shadow position multimap: `MISSING`, `EXTRA`, `WRONG_BLOCK`, `WRONG_STATE`, and `DIFF_BLOCK` select the matching field; any other type throws `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `MismatchType` | Mismatch category to look up. |

### Returns
`ArrayListMultimap<Pair<BlockState, BlockState>, BlockPos>`  -  the live multimap backing that category.

---

## gitmatica$markInventoryChunksForRebuild

### Signature
```java
@Unique
private void gitmatica$markInventoryChunksForRebuild(Collection<BlockPos> positions)
```

### Description
Asks `DataManager.getSchematicPlacementManager().markChunkForRebuild(x >> 4, z >> 4)` for every position, so Litematica's overlay rendering refreshes the chunk containing each affected container.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `positions` | `Collection<BlockPos>` | Positions whose chunk columns need a rebuild. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinSchematicVerifier_SDD.md](./MixinSchematicVerifier_SDD.md)
