# MixinOverlayRenderer — Software Detailed Design

> **API Documentation:** [MixinOverlayRenderer.md](./MixinOverlayRenderer.md)  
> **Source File:** [MixinOverlayRenderer.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/render/MixinOverlayRenderer.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$semanticMismatchColor()`](#4-gitmaticasemanticmismatchcolor)
- [5. `gitmatica$allowAirInSemanticBlockComparison()`](#5-gitmaticaallowairinsemanticblockcomparison)
- [6. `gitmatica$allowAirInSemanticCompactComparison()`](#6-gitmaticaallowairinsemanticcompactcomparison)
- [7. `gitmatica$beforeCompactHeading()`](#7-gitmaticabeforecompactheading)
- [8. `gitmatica$afterCompactHeading()`](#8-gitmaticaaftercompactheading)
- [9. `gitmatica$isSemanticTrackingPlacement()`](#9-gitmaticaissemantictrackingplacement)


## Usage

The mixin is applied to `fi.dy.masa.litematica.render.OverlayRenderer` at class load and is never instantiated by Gitmatica code. The hooks run on the client thread while Litematica draws its verifier mismatch markers (`renderSchematicMismatches`) and its block-info overlay (`renderBlockInfoOverlay`, `updateBlockInfoLines`), once per frame or per overlay pass. No state is cached: the placement mode is re-read from `DataManager` on each hook call, so changing the selected placement takes effect on the next frame.

---

## 1. Overview

For an LVC tracking overlay, Litematica's overlays carry the wrong meaning. Mismatch markers use Litematica's generic colours, the block comparison treats air as "nothing" and drops it, and the two comparison headings say "Schematic:"/"Client:" when the tracked content is a Git baseline and the world state is the current work. This mixin rewrites exactly those decisions, leaving Litematica's overlay layout, marker placement, and text assembly untouched, so the overlay keeps working when Litematica changes the surrounding code.

Collaborators: `DataManager.getSchematicPlacementManager().getSelectedSchematicPlacement()` (the placement mode source), `LvcTrackingOverlayService.semanticTrackingMismatchColor`, and [`LvcBlockInspectionPolicy`](../../overlay/LvcBlockInspectionPolicy.md) (`comparisonAirSentinel`, `isAirForCompactComparison`, `comparisonHeading`). `SchematicVerifier.MismatchType.getColor()` and `OverlayType` come from Litematica and are only read, never replaced.

Invariants: every hook returns Litematica's original value when the selected placement is not a semantic tracking placement, so non-LVC placements render exactly as before.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinOverlayRenderer.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.render;
```

```java
import java.util.List;

import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.ModifyVariable;
import org.spongepowered.asm.mixin.injection.Redirect;

import net.minecraft.world.level.block.state.BlockState;

import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.render.OverlayRenderer;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchType;
import fi.dy.masa.malilib.util.data.Color4f;
import me.arnavpmr.lvc.overlay.LvcBlockInspectionPolicy;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
```

- `java.util.List`  -  the `List<String>` receiver type of the two `List.add` redirects.
- Mixin annotations (`Mixin`, `At`, `ModifyVariable`, `Redirect`)  -  class application plus the four redirects and one variable modification.
- `net.minecraft.world.level.block.state.BlockState`  -  the variable modified in `renderBlockInfoOverlay` and the receiver of the `isAir()` redirect.
- `fi.dy.masa.litematica.*`  -  the target renderer, `DataManager`, the selected `SchematicPlacement`, and `MismatchType`.
- `fi.dy.masa.malilib.util.data.Color4f` and `me.arnavpmr.lvc.overlay.*`  -  the colour type returned to the target and the two Gitmatica policy classes that make the semantic decisions.

---

## 3. Class Declaration

```java
@Mixin(OverlayRenderer.class)
abstract class MixinOverlayRenderer
{
```

`@Mixin` targets Litematica's overlay renderer. The class is package-private and abstract and declares no fields and no constructor; all state is read from `DataManager` at call time. The hooks are `@Redirect`/`@ModifyVariable` rather than `@Inject` because the values being corrected are produced inside the target's expressions, and `@Overwrite` is avoided so Litematica's overlay code stays in control of layout and text.

---

## 4. `gitmatica$semanticMismatchColor()`

```java
@Redirect(
        method = "renderSchematicMismatches",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/litematica/schematic/verifier/SchematicVerifier$MismatchType;getColor()Lfi/dy/masa/malilib/util/data/Color4f;"))
private Color4f gitmatica$semanticMismatchColor(MismatchType type)
```

Redirects the `MismatchType.getColor()` call that colours each rendered mismatch. The semantic branch is a switch in `LvcTrackingOverlayService.semanticTrackingMismatchColor`: `EXTRA` → added marker, `MISSING` → removed marker, `WRONG_STATE` → state marker, `WRONG_BLOCK`/`DIFF_BLOCK` → wrong-block marker, and the default branch returns `mismatchType.getColor()`, so unmapped types are unchanged even for LVC placements. The non-semantic branch is the plain target call.

---

## 5. `gitmatica$allowAirInSemanticBlockComparison()`

```java
@ModifyVariable(
        method = "renderBlockInfoOverlay",
        at = @At("STORE"),
        ordinal = 0)
private BlockState gitmatica$allowAirInSemanticBlockComparison(BlockState original)
```

Modifies the first `BlockState` stored by `renderBlockInfoOverlay`  -  the local the target uses as its air/default state. `LvcBlockInspectionPolicy.comparisonAirSentinel(semantic)` returns `Blocks.VOID_AIR.defaultBlockState()` in semantic mode and `Blocks.AIR.defaultBlockState()` otherwise. Using `VOID_AIR` as the sentinel keeps it a distinct `BlockState` from real `AIR`, so later comparisons can tell a state that merely equals the sentinel from an actual air block; the rest of the policy (`shouldRenderBlockComparison`) relies on the same sentinel to decide which state pairs are comparable. The original value is discarded and the hook never returns `null`.

---

## 6. `gitmatica$allowAirInSemanticCompactComparison()`

```java
@Redirect(
        method = "updateBlockInfoLines",
        at = @At(
                value = "INVOKE",
                target = "Lnet/minecraft/world/level/block/state/BlockState;isAir()Z"))
private boolean gitmatica$allowAirInSemanticCompactComparison(BlockState state)
```

Redirects the `isAir()` test used to decide whether a line of the compact comparison is skipped. `LvcBlockInspectionPolicy.isAirForCompactComparison(semantic, state)` returns `!semantic && state.isAir()`, so in semantic mode the answer is always `false` and air rows survive into the block-info overlay; outside semantic mode the target's own answer is returned.

---

## 7. `gitmatica$beforeCompactHeading()`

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

Redirects the first `List.add` in `updateBlockInfoLines`, which adds the heading for the schematic side. It calls `LvcBlockInspectionPolicy.comparisonHeading(semantic, true, (String) original)` and forwards the returned string to `lines.add`, returning that `boolean`. In semantic mode the policy strips a trailing `"Schematic:"` and appends `"Before:"`, or yields `"Before:"` alone if the expected label is absent; outside semantic mode the original string is re-added unchanged. Redirect rather than `@ModifyVariable` because the argument being replaced is the element passed to `add`, and the `boolean` return keeps the target's expression value intact.

---

## 8. `gitmatica$afterCompactHeading()`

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

Identical to `gitmatica$beforeCompactHeading` but bound to ordinal `2`, the heading that follows the schematic lines and introduces the client side. `schematicSide = false` selects `"Client:"` as the label to strip and `"After:"` as the replacement, matching the semantic reading "Git baseline before, current world after". Any placement that is not a semantic tracking placement receives the original line.

---

## 9. `gitmatica$isSemanticTrackingPlacement()`

```java
private boolean gitmatica$isSemanticTrackingPlacement()
```

Reads `DataManager.getSchematicPlacementManager().getSelectedSchematicPlacement()` and delegates to `LvcTrackingOverlayService.isSemanticTrackingPlacement(placement)`, which returns `false` for `null` and otherwise tests the placement's schematic file path against the tracking-overlay cache layout. Every hook calls it, so the overlay switches mode immediately when the player selects another placement; there is no memoization and no explicit invalidation.
