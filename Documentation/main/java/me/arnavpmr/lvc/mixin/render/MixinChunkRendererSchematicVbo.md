# MixinChunkRendererSchematicVbo

> **Software Detailed Documentation:** [MixinChunkRendererSchematicVbo_SDD.md](./MixinChunkRendererSchematicVbo_SDD.md)  
> **Source File:** [MixinChunkRendererSchematicVbo.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/render/MixinChunkRendererSchematicVbo.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [getOverlayType](#getoverlaytype)
- [getOverlayColor](#getoverlaycolor)
- [gitmatica$beginSemanticOverlay](#gitmaticabeginsemanticoverlay)
- [gitmatica$endSemanticOverlay](#gitmaticaendsemanticoverlay)
- [gitmatica$inventoryMismatchOverlay](#gitmaticainventorymismatchoverlay)
- [gitmatica$semanticOverlayColor](#gitmaticasemanticoverlaycolor)
- [gitmatica$contextAt](#gitmaticacontextat)
- [See Also](#see-also)


## Usage

`MixinChunkRendererSchematicVbo` adds Gitmatica's overlay semantics to the mesh that Litematica's schematic chunk renderer already builds, without replacing that renderer. For every block meshed by `renderBlocksAndOverlay`, it records whether the block belongs to a semantic tracking placement and whether the verifier reports an inventory mismatch there, then overrides Litematica's overlay type and overlay colour from that context. Mixin applies the class at class load and the hooks run on the render worker threads that build chunks; no Gitmatica code calls this class.

---

## Decomposition Diagram

Function-level call decomposition for `MixinChunkRendererSchematicVbo.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `GITMATICA$RENDER_CONTEXT` (`ThreadLocal<RenderContext>`)  -  `private static final`; holds the per-block context computed at the head of `renderBlocksAndOverlay` and removed at its return. Thread-local because chunk meshing runs on render worker threads, and per-invocation because the two redirects must only see the block currently being meshed.

---

## getOverlayType

### Signature
```java
@Shadow
protected abstract OverlayType getOverlayType(
        BlockState schematicState, BlockState clientState);
```

### Description
Accessor to the target method on `ChunkRendererSchematicVbo`; used by `gitmatica$inventoryMismatchOverlay` to fall through to Litematica's own overlay selection when the block carries no inventory mismatch.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematicState` | `BlockState` | State expected by the schematic at the block position. |
| `clientState` | `BlockState` | State present in the client world at the block position. |

### Returns
`OverlayType`  -  Litematica's overlay category for the state pair.

---

## getOverlayColor

### Signature
```java
@Shadow
@Nullable
protected static Color4f getOverlayColor(OverlayType overlayType)
```

### Description
Accessor to the target static method; the source body throws `AssertionError()` because mixin replaces it with the target implementation. `@Nullable` mirrors the target, which can have no configured colour for a type.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `overlayType` | `OverlayType` | Overlay category to resolve a colour for. |

### Returns
`Color4f`  -  the configured overlay colour, or `null` when Litematica configures none.

---

## gitmatica$beginSemanticOverlay

### Signature
```java
@Inject(method = "renderBlocksAndOverlay", at = @At("HEAD"))
private void gitmatica$beginSemanticOverlay(
        BlockModelRendererSchematic blockRenderer,
        FluidModelRendererSchematic fluidRenderer,
        BlockPos position,
        ChunkRenderDataSchematic data,
        ChunkMeshDataSchematic meshData,
        ChunkRenderDispatcherBuffers buffers,
        IBlockOutputSchematic output,
        Vec3 offset,
        VisGraph visibility,
        CallbackInfo callbackInfo)
```

### Description
Stores `gitmatica$contextAt(position)` in `GITMATICA$RENDER_CONTEXT` at the head of `renderBlocksAndOverlay`, so the two redirects executed during that call resolve the same block's tracking and inventory state.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockRenderer` | `BlockModelRendererSchematic` | Target renderer argument; not inspected. |
| `fluidRenderer` | `FluidModelRendererSchematic` | Target renderer argument; not inspected. |
| `position` | `BlockPos` | Block being meshed; the position the context is computed for. |
| `data` | `ChunkRenderDataSchematic` | Chunk render data; not inspected. |
| `meshData` | `ChunkMeshDataSchematic` | Mesh under construction; not inspected. |
| `buffers` | `ChunkRenderDispatcherBuffers` | Target dispatch buffers; not inspected. |
| `output` | `IBlockOutputSchematic` | Target output sink; not inspected. |
| `offset` | `Vec3` | Target offset; not inspected. |
| `visibility` | `VisGraph` | Target visibility graph; not inspected. |
| `callbackInfo` | `CallbackInfo` | Injection callback; never cancelled. |

### Returns
`void`

---

## gitmatica$endSemanticOverlay

### Signature
```java
@Inject(method = "renderBlocksAndOverlay", at = @At("RETURN"))
private void gitmatica$endSemanticOverlay(
        BlockModelRendererSchematic blockRenderer,
        FluidModelRendererSchematic fluidRenderer,
        BlockPos position,
        ChunkRenderDataSchematic data,
        ChunkMeshDataSchematic meshData,
        ChunkRenderDispatcherBuffers buffers,
        IBlockOutputSchematic output,
        Vec3 offset,
        VisGraph visibility,
        CallbackInfo callbackInfo)
```

### Description
Removes the thread-local entry at the normal return of `renderBlocksAndOverlay` so the next block on the same worker thread starts without a stale context.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockRenderer` | `BlockModelRendererSchematic` | Target renderer argument; not inspected. |
| `fluidRenderer` | `FluidModelRendererSchematic` | Target renderer argument; not inspected. |
| `position` | `BlockPos` | Block that was meshed; not inspected. |
| `data` | `ChunkRenderDataSchematic` | Chunk render data; not inspected. |
| `meshData` | `ChunkMeshDataSchematic` | Completed mesh; not inspected. |
| `buffers` | `ChunkRenderDispatcherBuffers` | Target dispatch buffers; not inspected. |
| `output` | `IBlockOutputSchematic` | Target output sink; not inspected. |
| `offset` | `Vec3` | Target offset; not inspected. |
| `visibility` | `VisGraph` | Target visibility graph; not inspected. |
| `callbackInfo` | `CallbackInfo` | Injection callback; never cancelled. |

### Returns
`void`

---

## gitmatica$inventoryMismatchOverlay

### Signature
```java
@Redirect(
        method = "renderBlocksAndOverlay",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/litematica/render/schematic/ChunkRendererSchematicVbo;getOverlayType(Lnet/minecraft/world/level/block/state/BlockState;Lnet/minecraft/world/level/block/state/BlockState;)Lfi/dy/masa/litematica/util/OverlayType;"))
private OverlayType gitmatica$inventoryMismatchOverlay(
        ChunkRendererSchematicVbo renderer,
        BlockState schematicState,
        BlockState clientState)
```

### Description
Redirects the `getOverlayType(BlockState, BlockState)` call inside `renderBlocksAndOverlay`. When the current block's context is non-null and reports `inventoryMismatch`, it returns `OverlayType.WRONG_STATE` so the block is flagged as a state mismatch; otherwise it delegates to the shadowed `getOverlayType` and leaves Litematica's choice untouched.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `renderer` | `ChunkRendererSchematicVbo` | Redirect receiver; not used, the shadow call is made on `this`. |
| `schematicState` | `BlockState` | State expected by the schematic. |
| `clientState` | `BlockState` | State present in the client world. |

### Returns
`OverlayType`  -  `WRONG_STATE` for an inventory-mismatched block, otherwise the target method's result.

---

## gitmatica$semanticOverlayColor

### Signature
```java
@Redirect(
        method = "renderBlocksAndOverlay",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/litematica/render/schematic/ChunkRendererSchematicVbo;getOverlayColor(Lfi/dy/masa/litematica/util/OverlayType;)Lfi/dy/masa/malilib/util/data/Color4f;"))
private Color4f gitmatica$semanticOverlayColor(OverlayType type)
```

### Description
Redirects the static `getOverlayColor(OverlayType)` call. If Litematica returned a colour and the current block's context reports a tracking overlay, it asks `LvcTrackingOverlayService.semanticTrackingOverlayColor(type)`; a non-null semantic colour replaces the configured one, while a `null` result (types without a semantic mapping) keeps the configured colour. Outside tracking placements the configured colour is returned unchanged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `OverlayType` | Overlay category being coloured; passed to both the target and the semantic mapping. |

### Returns
`Color4f`  -  the semantic colour when available, otherwise the configured colour (which may be `null`).

---

## gitmatica$contextAt

### Signature
```java
@Unique
private RenderContext gitmatica$contextAt(BlockPos position)
```

### Description
Walks `DataManager.getSchematicPlacementManager().getAllPlacementsTouchingChunk(position)` and skips every placement part whose `getBox()` does not contain the position. It ORs `LvcTrackingOverlayService.isSemanticTrackingPlacement(placement)` into `tracking` and, for placements with `hasVerifier()`, ORs `GitmaticaVerifiers.extension(verifier).gitmatica$hasInventoryMismatchForOverlay(position)` into `inventoryMismatch`, then returns an immutable `RenderContext`. `GitmaticaVerifiers.extension` throws `IllegalStateException` if the verifier mixin was not applied.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Block being meshed; must be non-null and inside the chunk being rendered. |

### Returns
`RenderContext`  -  record of `trackingOverlay` and `inventoryMismatch` for that position; both `false` when no placement covers it.

---

## See Also

- **Software Detailed Design:** [MixinChunkRendererSchematicVbo_SDD.md](./MixinChunkRendererSchematicVbo_SDD.md)
