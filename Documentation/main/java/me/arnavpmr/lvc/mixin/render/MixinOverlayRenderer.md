# MixinOverlayRenderer

> **Software Detailed Documentation:** [MixinOverlayRenderer_SDD.md](./MixinOverlayRenderer_SDD.md)  
> **Source File:** [MixinOverlayRenderer.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/render/MixinOverlayRenderer.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$semanticMismatchColor](#gitmaticasemanticmismatchcolor)
- [gitmatica$allowAirInSemanticBlockComparison](#gitmaticaallowairinsemanticblockcomparison)
- [gitmatica$allowAirInSemanticCompactComparison](#gitmaticaallowairinsemanticcompactcomparison)
- [gitmatica$beforeCompactHeading](#gitmaticabeforecompactheading)
- [gitmatica$afterCompactHeading](#gitmaticaaftercompactheading)
- [gitmatica$isSemanticTrackingPlacement](#gitmaticaissemantictrackingplacement)
- [See Also](#see-also)


## Usage

`MixinOverlayRenderer` gives Litematica's verifier overlay and block-info overlay Gitmatica's semantics for the placement that is currently selected. Mismatch markers use the LVC change palette, air blocks stay visible in the block comparison, and the "Schematic:"/"Client:" headings become "Before:"/"After:". Mixin applies the class to `fi.dy.masa.litematica.render.OverlayRenderer` at class load; the hooks run on the client thread while the overlays render, and every decision is derived from `DataManager.getSchematicPlacementManager().getSelectedSchematicPlacement()` through `gitmatica$isSemanticTrackingPlacement()`. No Gitmatica code calls the class.

---

## Decomposition Diagram

Function-level call decomposition for `MixinOverlayRenderer.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/render/MixinOverlayRenderer.java
skinparam packageStyle rectangle

rectangle "MixinOverlayRenderer.java" <<FileLevel>> as file_MixinOverlayRenderer {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinOverlayRenderer {
    component "MixinOverlayRenderer.java::<b>afterCompactHeading()</b>" <<FunctionLevel>> as m_1
    component "MixinOverlayRenderer.java::<b>allowAirInSemanticBlockComparison()</b>" <<FunctionLevel>> as m_2
    component "MixinOverlayRenderer.java::<b>allowAirInSemanticCompactComparison()</b>" <<FunctionLevel>> as m_3
    component "MixinOverlayRenderer.java::<b>beforeCompactHeading()</b>" <<FunctionLevel>> as m_4
    component "MixinOverlayRenderer.java::<b>isSemanticTrackingPlacement()</b>" <<FunctionLevel>> as m_5
    component "MixinOverlayRenderer.java::<b>semanticMismatchColor()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "comparisonAirSentinel()" as ext_2
cloud "comparisonHeading()" as ext_1
cloud "isAirForCompactComparison()" as ext_3
cloud "semanticTrackingMismatchColor()" as ext_4

m_1 --> ext_1
m_1 <--> m_5
m_2 --> ext_2
m_2 <--> m_5
m_3 --> ext_3
m_3 <--> m_5
m_4 --> ext_1
m_4 <--> m_5
m_5 <--> m_5
m_6 <--> m_5
m_6 --> ext_4
@enduml
```

PlantUML sources: [light theme](MixinOverlayRenderer_decomposition_light.puml) · [dark theme](MixinOverlayRenderer_decomposition_dark.puml)

---

## gitmatica$semanticMismatchColor

### Signature
```java
@Redirect(
        method = "renderSchematicMismatches",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/litematica/schematic/verifier/SchematicVerifier$MismatchType;getColor()Lfi/dy/masa/malilib/util/data/Color4f;"))
private Color4f gitmatica$semanticMismatchColor(MismatchType type)
```

### Description
Redirects `MismatchType.getColor()` while mismatches are rendered. For a semantic tracking placement it returns `LvcTrackingOverlayService.semanticTrackingMismatchColor(type)`  -  `EXTRA` → added, `MISSING` → removed, `WRONG_STATE` → state, `WRONG_BLOCK`/`DIFF_BLOCK` → wrong block, and `mismatchType.getColor()` for any other type  -  otherwise it returns `type.getColor()` unchanged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `MismatchType` | Mismatch category being coloured; also the fallback lookup key. |

### Returns
`Color4f`  -  the semantic colour for LVC placements, Litematica's configured colour otherwise.

---

## gitmatica$allowAirInSemanticBlockComparison

### Signature
```java
@ModifyVariable(
        method = "renderBlockInfoOverlay",
        at = @At("STORE"),
        ordinal = 0)
private BlockState gitmatica$allowAirInSemanticBlockComparison(BlockState original)
```

### Description
Replaces the first `BlockState` value stored by `renderBlockInfoOverlay` with `LvcBlockInspectionPolicy.comparisonAirSentinel(...)`: `Blocks.VOID_AIR.defaultBlockState()` for a semantic tracking placement, otherwise `Blocks.AIR.defaultBlockState()`. Substituting a distinct sentinel keeps air a comparable state instead of the "no block" default, so air blocks still appear in the LVC before/after comparison.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `original` | `BlockState` | The value the target was about to store; discarded. |

### Returns
`BlockState`  -  the sentinel state for the current placement mode.

---

## gitmatica$allowAirInSemanticCompactComparison

### Signature
```java
@Redirect(
        method = "updateBlockInfoLines",
        at = @At(
                value = "INVOKE",
                target = "Lnet/minecraft/world/level/block/state/BlockState;isAir()Z"))
private boolean gitmatica$allowAirInSemanticCompactComparison(BlockState state)
```

### Description
Redirects the `BlockState.isAir()` test used to filter the compact block-comparison list. It returns `LvcBlockInspectionPolicy.isAirForCompactComparison(...)`, i.e. `false` for a semantic tracking placement regardless of the state, so air is not dropped from the comparison; for other placements it returns `state.isAir()` unchanged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `state` | `BlockState` | State being tested by the target. |

### Returns
`boolean`  -  whether the target should treat the state as air to be skipped.

---

## gitmatica$beforeCompactHeading

### Signature
```java
@Redirect(
        method = "updateBlockInfoLines",
        at = @At(
                value = "INVOKE",
                target = "Ljava/util/List;add(Ljava/lang/Object;)Z",
                ordinal = 0))
private boolean gitmatica$beforeCompactHeading(
        List<String> lines,
        Object original)
```

### Description
Redirects the first `List.add` in `updateBlockInfoLines`, the heading that introduces the schematic side of the comparison. It adds `LvcBlockInspectionPolicy.comparisonHeading(semantic, true, (String) original)`: for non-semantic placements that is the original line; for a semantic tracking placement it strips a trailing `"Schematic:"` label and appends `"Before:"`, or returns `"Before:"` alone when the original does not end with that label.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `lines` | `List<String>` | Line list the target is building; the redirected `add` is performed on it. |
| `original` | `Object` | The `String` the target was about to add. |

### Returns
`boolean`  -  the result of `lines.add(...)`, as the target expects from `List.add`.

---

## gitmatica$afterCompactHeading

### Signature
```java
@Redirect(
        method = "updateBlockInfoLines",
        at = @At(
                value = "INVOKE",
                target = "Ljava/util/List;add(Ljava/lang/Object;)Z",
                ordinal = 2))
private boolean gitmatica$afterCompactHeading(
        List<String> lines,
        Object original)
```

### Description
Same redirect as `gitmatica$beforeCompactHeading` but on the third `List.add` (ordinal `2`), the heading for the client side. It passes `schematicSide = false`, so for a semantic tracking placement the trailing `"Client:"` label becomes `"After:"` (or the line becomes `"After:"` alone); non-semantic placements get the original line.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `lines` | `List<String>` | Line list the target is building; the redirected `add` is performed on it. |
| `original` | `Object` | The `String` the target was about to add. |

### Returns
`boolean`  -  the result of `lines.add(...)`, as the target expects from `List.add`.

---

## gitmatica$isSemanticTrackingPlacement

### Signature
```java
private boolean gitmatica$isSemanticTrackingPlacement()
```

### Description
Resolves `DataManager.getSchematicPlacementManager().getSelectedSchematicPlacement()` and asks `LvcTrackingOverlayService.isSemanticTrackingPlacement(placement)`. All four hooks call it per invocation, so the overlay follows the current selection without caching; a `null` selection yields `false` and Litematica's stock rendering is preserved.

### Parameters
None.

### Returns
`boolean`  -  `true` when the selected placement is an LVC tracking overlay with semantic (before/after) meaning.

---

## See Also

- **Software Detailed Design:** [MixinOverlayRenderer_SDD.md](./MixinOverlayRenderer_SDD.md)
