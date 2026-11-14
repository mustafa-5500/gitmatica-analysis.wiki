# LvcBlockInspectionPolicy — Software Detailed Design

> **API Documentation:** [LvcBlockInspectionPolicy.md](./LvcBlockInspectionPolicy.md)  
> **Source File:** [LvcBlockInspectionPolicy.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcBlockInspectionPolicy.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `comparisonAirSentinel()`](#5-comparisonairsentinel)
- [6. `isAirForCompactComparison()`](#6-isairforcompactcomparison)
- [7. `shouldRenderBlockComparison()`](#7-shouldrenderblockcomparison)
- [8. `comparisonHeading()`](#8-comparisonheading)


## Usage

`MixinOverlayRenderer` calls this policy from four injection points in Litematica's `OverlayRenderer` while it draws the block-info overlay; the mixin passes the `semanticTrackingPlacement` flag it derives from the currently selected placement. The calls happen on the render thread every frame the block info is visible, so all methods are pure, allocation-light and free of I/O. `shouldRenderBlockComparison` is not referenced by the mixin in this source tree; `LvcBlockInspectionIntegrationTest` calls it directly to pin the comparison contract, alongside tests for the other three methods.

---

## 1. Overview

Litematica's block-info overlay assumes a two-state world: a position either has a schematic block or it does not, so an air-versus-block mismatch is rendered as a single panel and air is used as the "nothing here" sentinel. Gitmatica tracking overlays need a three-state model — tracked block, tracked air, and no tracked data — because an added block is exactly "air before, block after". The policy expresses that difference as four small decisions, keeping the conditional logic out of the mixin and testable without a client.

The invariant that shapes every method is: when `semanticTrackingPlacement` is `false`, the results must match Litematica's original behavior exactly; when it is `true`, `Blocks.VOID_AIR` becomes the untracked-position sentinel while `Blocks.AIR` stays a real, comparable block. `BlockState` instances are shared per block state in Minecraft, which is why the comparisons in `shouldRenderBlockComparison` use `!=` rather than `equals`.

Hook points in `MixinOverlayRenderer`: `comparisonAirSentinel` replaces the local air sentinel in `renderBlockInfoOverlay` (`@ModifyVariable`, `STORE`, ordinal 0); `isAirForCompactComparison` replaces the `BlockState.isAir()` call in `updateBlockInfoLines` (`@Redirect`); `comparisonHeading` replaces the first and third `List.add` calls in `updateBlockInfoLines` (ordinals 0 and 2), producing the "Before:" and "After:" labels.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBlockInspectionPolicy.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcBlockInspectionPolicy.java
skinparam packageStyle rectangle

rectangle "LvcBlockInspectionPolicy.java" <<FileLevel>> as file_LvcBlockInspectionPolicy {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcBlockInspectionPolicy {
    component "LvcBlockInspectionPolicy.java::<b>LvcBlockInspectionPolicy()</b>" <<FunctionLevel>> as m_1
    component "LvcBlockInspectionPolicy.java::<b>comparisonAirSentinel()</b>" <<FunctionLevel>> as m_2
    component "LvcBlockInspectionPolicy.java::<b>comparisonHeading()</b>" <<FunctionLevel>> as m_3
    component "LvcBlockInspectionPolicy.java::<b>isAirForCompactComparison()</b>" <<FunctionLevel>> as m_4
    component "LvcBlockInspectionPolicy.java::<b>shouldRenderBlockComparison()</b>" <<FunctionLevel>> as m_5
  }
}

m_5 <--> m_2
@enduml
```

PlantUML sources: [light theme](LvcBlockInspectionPolicy_decomposition_light.puml) · [dark theme](LvcBlockInspectionPolicy_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.overlay;
```

```java
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.state.BlockState;
```

- `Blocks`  -  supplies the two sentinel states, `Blocks.AIR.defaultBlockState()` and `Blocks.VOID_AIR.defaultBlockState()`.
- `BlockState`  -  parameter and return type of the comparisons and the sentinel.

The class imports only Minecraft block types: it does not depend on Litematica or on the overlay service, so the integration test can exercise every method without a running client.

---

## 3. Class Declaration

```java
public final class LvcBlockInspectionPolicy
{
```

`public` because the mixin lives in `me.arnavpmr.lvc.mixin.render` and the integration test lives in `me.arnavpmr.lvc`; `final` with a private constructor because it is a pure static policy with no state and no extension point.

---

## 4. Constructor

```java
private LvcBlockInspectionPolicy()
```

Empty private constructor; the class only exposes static methods and must not be instantiated.

---

## 5. `comparisonAirSentinel()`

```java
public static BlockState comparisonAirSentinel(boolean semanticTrackingPlacement)
```

Returns `Blocks.VOID_AIR.defaultBlockState()` when the flag is set and `Blocks.AIR.defaultBlockState()` otherwise. The value is used by the mixin as Litematica's local "air" comparison state: choosing `VOID_AIR` is what stops semantic overlays from discarding the schematic side of an added block, while normal placements keep the exact state Litematica expects. No nullability or validation concerns — both branches return a registered, shared `BlockState`.

---

## 6. `isAirForCompactComparison()`

```java
public static boolean isAirForCompactComparison(boolean semanticTrackingPlacement,
            BlockState state)
```

Returns `!semanticTrackingPlacement && state.isAir()`, so the result is always `false` for a semantic tracking placement and identical to vanilla Litematica otherwise. The mixin redirects `BlockState.isAir()` inside `updateBlockInfoLines` through this method: a `false` result prevents Litematica from taking its compact one-panel path, which is what allows the later `Before:`/`After:` headings to appear. `state` must be non-null; a null state fails in `isAir()`.

---

## 7. `shouldRenderBlockComparison()`

```java
public static boolean shouldRenderBlockComparison(boolean semanticTrackingPlacement,
            BlockState stateSchematic,
            BlockState stateClient)
```

Computes the sentinel once with `comparisonAirSentinel(semanticTrackingPlacement)`, reads `Blocks.VOID_AIR.defaultBlockState()` as `voidAir`, and then evaluates four conditions joined with `&&`: `stateSchematic != stateClient`, `stateClient != air`, `stateSchematic != air`, and `stateSchematic != voidAir`. The order matters only for cost, since all operands are cheap. The resulting contract is: regular placements never compare when either side is real air (matching Litematica's one-sided details), semantic placements do compare air against a block in both directions, and no comparison is produced when the schematic side is `VOID_AIR`, i.e. the position has no tracked data. Identical states are always excluded, and reference comparison is valid because block states are canonical instances.

---

## 8. `comparisonHeading()`

```java
public static String comparisonHeading(boolean semanticTrackingPlacement,
            boolean schematicSide,
            String original)
```

Returns `original` unchanged for non-semantic placements. For semantic placements it selects `source = schematicSide ? "Schematic:" : "Client:"` and `heading = schematicSide ? "Before:" : "After:"`, then checks `original.endsWith(source)`: if true it strips that suffix and appends `heading`, preserving any text before the label; if false it returns `heading` alone. The method assumes `original` is non-null and that the vanilla labels are the exact strings `"Schematic:"` and `"Client:"`; the integration test pins `"Schematic:" -> "Before:"` and `"Client:" -> "After:"` for semantic placements and identity for regular ones.
