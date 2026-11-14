# MixinChunkRendererSchematicVbo — Software Detailed Design

> **API Documentation:** [MixinChunkRendererSchematicVbo.md](./MixinChunkRendererSchematicVbo.md)  
> **Source File:** [MixinChunkRendererSchematicVbo.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/render/MixinChunkRendererSchematicVbo.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `getOverlayType()`](#5-getoverlaytype)
- [6. `getOverlayColor()`](#6-getoverlaycolor)
- [7. `gitmatica$beginSemanticOverlay()`](#7-gitmaticabeginsemanticoverlay)
- [8. `gitmatica$endSemanticOverlay()`](#8-gitmaticaendsemanticoverlay)
- [9. `gitmatica$inventoryMismatchOverlay()`](#9-gitmaticainventorymismatchoverlay)
- [10. `gitmatica$semanticOverlayColor()`](#10-gitmaticasemanticoverlaycolor)
- [11. `gitmatica$contextAt()`](#11-gitmaticacontextat)


## Usage

The mixin is applied to `fi.dy.masa.litematica.render.schematic.ChunkRendererSchematicVbo` at class load and is never referenced by Gitmatica code. Litematica's chunk render dispatcher calls `renderBlocksAndOverlay` once per block while building a schematic chunk mesh, on its render worker threads; each such call becomes one begin/redirect/redirect/return sequence on the same thread, which is why the block context is a `ThreadLocal` rather than a field. The hooks read live placement and verifier state, so they must stay cheap  -  `gitmatica$contextAt` walks only the placement parts touching the block position.

---

## 1. Overview

Litematica already knows how to draw schematic overlays, but its overlay type and colour express a generic "schematic versus world" comparison. For an LVC tracking overlay the same pixels have a different meaning: `EXTRA` is a change added to the current world, `MISSING` is a change removed from it, and an inventory mismatch means the block's container contents differ even though the block state matches. This mixin keeps Litematica's mesh build and only substitutes the two decisions that determine what colour a block gets, so Gitmatica does not have to fork or reimplement the chunk renderer.

Data flow per block: `renderBlocksAndOverlay` HEAD computes a `RenderContext` from `DataManager`'s placement manager and stores it in `GITMATICA$RENDER_CONTEXT`; the `getOverlayType` redirect may force `OverlayType.WRONG_STATE`; the `getOverlayColor` redirect may replace the configured `Color4f` with a semantic one from `LvcTrackingOverlayService`; RETURN clears the thread-local.

Invariants: the thread-local is always removed on the normal return path, and both redirects behave exactly like the target when the context is absent or reports nothing special, so non-LVC placements render unchanged.

Nested types:

- `RenderContext`  -  private record with components `trackingOverlay` (the block belongs to a semantic tracking placement) and `inventoryMismatch` (the verifier reports a container mismatch at this position).

---

## Decomposition Diagram

Function-level call decomposition for `MixinChunkRendererSchematicVbo.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/render/MixinChunkRendererSchematicVbo.java
skinparam packageStyle rectangle

rectangle "MixinChunkRendererSchematicVbo.java" <<FileLevel>> as file_MixinChunkRendererSchematicVbo {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinChunkRendererSchematicVbo {
    component "MixinChunkRendererSchematicVbo.java::<b>RenderContext()</b>" <<FunctionLevel>> as m_1
    component "MixinChunkRendererSchematicVbo.java::<b>beginSemanticOverlay()</b>" <<FunctionLevel>> as m_2
    component "MixinChunkRendererSchematicVbo.java::<b>contextAt()</b>" <<FunctionLevel>> as m_3
    component "MixinChunkRendererSchematicVbo.java::<b>endSemanticOverlay()</b>" <<FunctionLevel>> as m_4
    component "MixinChunkRendererSchematicVbo.java::<b>getOverlayColor()</b>" <<FunctionLevel>> as m_5
    component "MixinChunkRendererSchematicVbo.java::<b>inventoryMismatchOverlay()</b>" <<FunctionLevel>> as m_6
    component "MixinChunkRendererSchematicVbo.java::<b>semanticOverlayColor()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "contains()" as ext_1
cloud "extension()" as ext_4
cloud "getPlacement()" as ext_2
cloud "hasInventoryMismatchForOverlay()" as ext_5
cloud "inventoryMismatch()" as ext_7
cloud "isSemanticTrackingPlacement()" as ext_3
cloud "remove()" as ext_6
cloud "semanticTrackingOverlayColor()" as ext_8

m_2 <--> m_3
m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> m_1
m_4 --> ext_6
m_6 --> ext_7
m_7 --> m_5
m_7 --> ext_8
@enduml
```

PlantUML sources: [light theme](MixinChunkRendererSchematicVbo_decomposition_light.puml) · [dark theme](MixinChunkRendererSchematicVbo_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.render;
```

```java
import javax.annotation.Nullable;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.Shadow;
import org.spongepowered.asm.mixin.Unique;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.Redirect;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

import net.minecraft.core.BlockPos;
import net.minecraft.client.renderer.chunk.VisGraph;
import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.phys.Vec3;

import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.render.schematic.BlockModelRendererSchematic;
import fi.dy.masa.litematica.render.schematic.ChunkMeshDataSchematic;
import fi.dy.masa.litematica.render.schematic.ChunkRenderDataSchematic;
import fi.dy.masa.litematica.render.schematic.ChunkRenderDispatcherBuffers;
import fi.dy.masa.litematica.render.schematic.ChunkRendererSchematicVbo;
import fi.dy.masa.litematica.render.schematic.FluidModelRendererSchematic;
import fi.dy.masa.litematica.render.schematic.IBlockOutputSchematic;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacementManager.PlacementPart;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier;
import fi.dy.masa.litematica.util.OverlayType;
import fi.dy.masa.malilib.util.data.Color4f;
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifiers;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
```

- `javax.annotation.Nullable` and the mixin annotations  -  `@Shadow` accessors, `@Unique` on the helper and the thread-local, and the two `@Inject`/two `@Redirect` hooks.
- `net.minecraft.*`  -  `BlockPos` (lookup key), `BlockState` (state pairs), `Vec3` and `VisGraph` (target method parameters).
- `fi.dy.masa.litematica.*`  -  the target class, the renderer argument types copied into the hook signatures, `DataManager` and `PlacementPart` for placement lookup, `SchematicVerifier` for the inventory check, and `OverlayType`.
- `fi.dy.masa.malilib.util.data.Color4f`  -  overlay colour returned by the colour redirect.
- `me.arnavpmr.lvc.*`  -  `GitmaticaVerifiers` (verifier extension lookup) and `LvcTrackingOverlayService` (tracking placement test and semantic colours).

---

## 3. Class Declaration

```java
@Mixin(ChunkRendererSchematicVbo.class)
abstract class MixinChunkRendererSchematicVbo
{
```

`@Mixin` targets Litematica's VBO-backed schematic chunk renderer. The class is package-private and abstract because it is only merged into the target. It declares no constructor; the target's constructor is left alone. The hooks are deliberately `@Inject`/`@Redirect` rather than `@Overwrite`: Gitmatica needs to adjust two expressions inside `renderBlocksAndOverlay`, not replace the meshing pipeline, so any Litematica change to the rest of that method keeps working.

---

## 4. Instance Fields

```java
private static final ThreadLocal<RenderContext> GITMATICA$RENDER_CONTEXT;
```

| Field | Type | Description |
|-------|------|-------------|
| `GITMATICA$RENDER_CONTEXT` | `ThreadLocal<RenderContext>` | Per-thread, per-block context. Set at HEAD of `renderBlocksAndOverlay`, read by both redirects, removed at RETURN. Static because the render workers never see the mixin instance; never `null` itself, but `get()` returns `null` outside a block. |

---

## 5. `getOverlayType()`

```java
@Shadow
protected abstract OverlayType getOverlayType(
        BlockState schematicState, BlockState clientState);
```

Accessor to the target method. Declared `abstract` because the mixin supplies no body: mixin links the call to `ChunkRendererSchematicVbo`'s implementation at apply time. It is called only from `gitmatica$inventoryMismatchOverlay` to preserve Litematica's overlay choice when Gitmatica has nothing to override.

---

## 6. `getOverlayColor()`

```java
@Shadow
@Nullable
protected static Color4f getOverlayColor(OverlayType overlayType)
```

Accessor to the target static method; the source body `throw new AssertionError()` is never executed because mixin redirects the call site to the target implementation. The `@Nullable` return is the contract `gitmatica$semanticOverlayColor` checks: only a non-null configured colour is replaced by a semantic one.

---

## 7. `gitmatica$beginSemanticOverlay()`

```java
@Inject(method = "renderBlocksAndOverlay", at = @At("HEAD"))
private void gitmatica$beginSemanticOverlay(...)
```

Injects at the head of the target and calls `gitmatica$contextAt(position)` once, storing the result in the thread-local. It does nothing else with the target's arguments, so its cost is bounded by the placement lookup. Because it runs before every redirect in the same invocation, those redirects can be simple reads of `GITMATICA$RENDER_CONTEXT.get()`.

---

## 8. `gitmatica$endSemanticOverlay()`

```java
@Inject(method = "renderBlocksAndOverlay", at = @At("RETURN"))
private void gitmatica$endSemanticOverlay(...)
```

Injects at the normal return and calls `GITMATICA$RENDER_CONTEXT.remove()`, which also clears the value the thread had before. On an exceptional exit the value is not removed, but the next `begin` overwrites it before any redirect can read it, and the thread-local is per worker thread, so no cross-thread leak is possible.

---

## 9. `gitmatica$inventoryMismatchOverlay()`

```java
@Redirect(
        method = "renderBlocksAndOverlay",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/litematica/render/schematic/ChunkRendererSchematicVbo;getOverlayType(Lnet/minecraft/world/level/block/state/BlockState;Lnet/minecraft/world/level/block/state/BlockState;)Lfi/dy/masa/litematica/util/OverlayType;"))
private OverlayType gitmatica$inventoryMismatchOverlay(...)
```

Reads the thread-local context and returns `OverlayType.WRONG_STATE` when it is non-null and `inventoryMismatch()` is true, otherwise returns `this.getOverlayType(schematicState, clientState)`. Forcing `WRONG_STATE` makes a container whose contents differ render with the state-mismatch overlay even when the block state itself matches; note that the colour redirect then receives this override, so semantic colouring for `WRONG_STATE` applies.

---

## 10. `gitmatica$semanticOverlayColor()`

```java
@Redirect(
        method = "renderBlocksAndOverlay",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/litematica/render/schematic/ChunkRendererSchematicVbo;getOverlayColor(Lfi/dy/masa/litematica/util/OverlayType;)Lfi/dy/masa/malilib/util/data/Color4f;"))
private Color4f gitmatica$semanticOverlayColor(OverlayType type)
```

Calls the shadowed static `getOverlayColor(type)` first and only consults `LvcTrackingOverlayService.semanticTrackingOverlayColor(type)` when that configured colour is non-null and the block's context reports a tracking overlay. A `null` semantic colour  -  any `OverlayType` outside the mapping below  -  falls back to the configured colour. The mapping used by the service is `EXTRA` → added, `MISSING` → removed, `WRONG_STATE` → state, `WRONG_BLOCK`/`DIFF_BLOCK` → wrong block.

---

## 11. `gitmatica$contextAt()`

```java
@Unique
private RenderContext gitmatica$contextAt(BlockPos position)
```

Enumerates `DataManager.getSchematicPlacementManager().getAllPlacementsTouchingChunk(position)`, which only yields placement parts whose chunk column matches the position's. For each `PlacementPart` whose `getBox().contains(position)` holds, it ORs the tracking flag from `LvcTrackingOverlayService.isSemanticTrackingPlacement(part.getPlacement())` and, when the placement `hasVerifier()`, ORs `GitmaticaVerifiers.extension(placement.getSchematicVerifier()).gitmatica$hasInventoryMismatchForOverlay(position)`. Both flags are monotone (any matching placement makes the block special), and the method always returns a non-null `RenderContext`; `GitmaticaVerifiers.extension` throws `IllegalStateException` if the verifier mixin is missing, which surfaces as a render-thread failure rather than a silent wrong colour.
