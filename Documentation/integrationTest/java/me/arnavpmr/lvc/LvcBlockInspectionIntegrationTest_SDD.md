# LvcBlockInspectionIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcBlockInspectionIntegrationTest.md](./LvcBlockInspectionIntegrationTest.md)  
> **Source File:** [LvcBlockInspectionIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcBlockInspectionIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `gitmaticaComparesAirMismatches()`](#6-gitmaticacomparesairmismatches)
- [7. `litematicaKeepsOneSidedAirDetails()`](#7-litematicakeepsonesidedairdetails)
- [8. `gitmaticaUsesChangeHeadings()`](#8-gitmaticauseschangeheadings)


## Usage

The schematic verifier's block-details panel is shared between Litematica and Gitmatica, but the two have different notions of "nothing here": Litematica compares a schematic state with a client state, while a Gitmatica project knows whether the position is tracked at all. `LvcBlockInspectionPolicy` encodes that difference, and this suite is its executable specification, called from `LvcIntegrationTestSuite.runAll()` in the plain `integrationTest` JVM after the bootstrap suite has run. The cases construct `BlockState` constants only, so they are synchronous and stateless, and they run on the calling thread with no world or overlay involved.

---

## 1. Overview

A Gitmatica mismatch can be "a block was added where nothing was recorded" or "a block was removed from a recorded position", and in both directions one side is air. If the panel treated air as "absent" the way regular Litematica does, those cases would collapse into single-sided detail panels and lose the diff. `LvcBlockInspectionPolicy` instead compares against a sentinel chosen per mode: `Blocks.AIR` for Litematica and `Blocks.VOID_AIR` for semantic tracking, so a tracked air block is real content while an untracked position is still recognised as absent. The suite pins all four inputs of `shouldRenderBlockComparison`  -  mode, schematic state, client state  -  plus the sentinel special case, and then pins `comparisonHeading`, which renames Litematica's `Schematic:`/`Client:` labels to `Before:`/`After:` only in semantic mode.

The collaborator is `LvcBlockInspectionPolicy` itself, a final class of four static predicates (`comparisonAirSentinel`, `isAirForCompactComparison`, `shouldRenderBlockComparison`, `comparisonHeading`). The invariants asserted here are behavioural, not structural: identity comparison of `BlockState` is used inside the policy (`stateSchematic != stateClient`), which is sound because block states are interned per block/property combination, and the cases pass the same `Blocks.*.defaultBlockState()` instances around to model that. A regression in sentinel selection shows up as a wrong boolean; a regression in wording shows up as a wrong literal.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBlockInspectionIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcBlockInspectionIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcBlockInspectionIntegrationTest.java" <<FileLevel>> as file_LvcBlockInspectionIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcBlockInspectionIntegrationTest {
    component "LvcBlockInspectionIntegrationTest.java::<b>LvcBlockInspectionIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcBlockInspectionIntegrationTest.java::<b>gitmaticaComparesAirMismatches()</b>" <<FunctionLevel>> as m_2
    component "LvcBlockInspectionIntegrationTest.java::<b>gitmaticaUsesChangeHeadings()</b>" <<FunctionLevel>> as m_3
    component "LvcBlockInspectionIntegrationTest.java::<b>litematicaKeepsOneSidedAirDetails()</b>" <<FunctionLevel>> as m_4
    component "LvcBlockInspectionIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "assertEquals()" as ext_3
cloud "assertTrue()" as ext_1
cloud "comparisonHeading()" as ext_4
cloud "run()" as ext_5
cloud "shouldRenderBlockComparison()" as ext_2

m_2 --> ext_1
m_2 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_4 --> ext_1
m_4 --> ext_2
m_5 --> ext_5
@enduml
```

PlantUML sources: [light theme](LvcBlockInspectionIntegrationTest_decomposition_light.puml) · [dark theme](LvcBlockInspectionIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.state.BlockState;

import me.arnavpmr.lvc.overlay.LvcBlockInspectionPolicy;
```

- `net.minecraft.world.level.block.Blocks`, `net.minecraft.world.level.block.state.BlockState`  -  the vanilla states used as comparison inputs (`AIR`, `VOID_AIR`, `STONE`, `DIRT`); these require a bootstrapped block registry.
- `me.arnavpmr.lvc.overlay.LvcBlockInspectionPolicy`  -  the policy under test, imported because it lives in the `overlay` package while the suite lives in `me.arnavpmr.lvc`.

---

## 3. Class Declaration

```java
final class LvcBlockInspectionIntegrationTest
{
```

A package-private `final` class with no superclass or interfaces; all members are static, and the class is never instantiated.

---

## 4. Constructor

```java
private LvcBlockInspectionIntegrationTest()
```

Empty private constructor that prevents instantiation and documents the static-only design; the class declares no instance fields.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Registers three cases with `IntegrationTestSupport.run("name", methodReference)`: the Gitmatica air-mismatch case, the Litematica one-sided case, and the heading case. Each registration prints `[PASS]`/`[FAIL]` with the case name and rethrows the first failure, so the remaining cases are skipped once one assertion breaks. There is no shared state between cases beyond the interned `BlockState` constants, so ordering matters only for readability.

---

## 6. `gitmaticaComparesAirMismatches()`

```java
private static void gitmaticaComparesAirMismatches()
```

Takes `air = Blocks.AIR.defaultBlockState()` and `block = Blocks.STONE.defaultBlockState()` and asserts `LvcBlockInspectionPolicy.shouldRenderBlockComparison(true, block, air)` and the swapped `(true, air, block)` are both true. Both calls pass `semanticTrackingPlacement = true`, so the sentinel is `Blocks.VOID_AIR` and plain air is a real state on either side  -  which is exactly why the comparison is rendered for removed and added blocks alike.

---

## 7. `litematicaKeepsOneSidedAirDetails()`

```java
private static void litematicaKeepsOneSidedAirDetails()
```

Asserts the false cases first: `(false, block, air)` and `(false, air, block)` must both be false, because in Litematica mode the `Blocks.AIR` sentinel suppresses the two-column comparison and the panel stays schematic-only or client-only. It then asserts `(false, block, Blocks.DIRT.defaultBlockState())` is true, proving a non-air mismatch still compares, and finally asserts `(true, Blocks.VOID_AIR.defaultBlockState(), block)` is false, proving the `VOID_AIR` sentinel keeps untracked Gitmatica positions single-sided.

---

## 8. `gitmaticaUsesChangeHeadings()`

```java
private static void gitmaticaUsesChangeHeadings()
```

Calls `LvcBlockInspectionPolicy.comparisonHeading` four times with the original labels the Litematica panel supplies. In semantic mode the schematic side must become `"Before:"` and the client side `"After:"`; in Litematica mode both calls must return `"Schematic:"` and `"Client:"` unchanged. The implementation replaces a trailing `Schematic:`/`Client:` suffix on the original string and otherwise falls back to the bare heading, so this case also fixes the expected behaviour for callers that pass a decorated original string.
