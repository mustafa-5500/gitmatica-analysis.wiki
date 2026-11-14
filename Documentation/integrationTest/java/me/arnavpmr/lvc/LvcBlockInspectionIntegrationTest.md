# LvcBlockInspectionIntegrationTest

> **Software Detailed Documentation:** [LvcBlockInspectionIntegrationTest_SDD.md](./LvcBlockInspectionIntegrationTest_SDD.md)  
> **Source File:** [LvcBlockInspectionIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcBlockInspectionIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcBlockInspectionIntegrationTest (Constructor)](#lvcblockinspectionintegrationtest-constructor)
- [runAll](#runall)
- [gitmaticaComparesAirMismatches](#gitmaticacomparesairmismatches)
- [litematicaKeepsOneSidedAirDetails](#litematicakeepsonesidedairdetails)
- [gitmaticaUsesChangeHeadings](#gitmaticauseschangeheadings)
- [See Also](#see-also)


## Usage

`LvcBlockInspectionIntegrationTest` pins `LvcBlockInspectionPolicy`, the policy the schematic-verifier block-details panel consults when a mismatch is clicked: whether the panel shows a two-column Before/After comparison and what the two column headings are. It is package-private and stateless; `runAll()` is called from `LvcIntegrationTestSuite.runAll()` and runs in the plain `integrationTest` JVM. The cases touch real `BlockState` instances (`Blocks.AIR`, `Blocks.VOID_AIR`, `Blocks.STONE`, `Blocks.DIRT`), so they rely on the Minecraft bootstrap (`SharedConstants.setVersion` plus `Bootstrap.bootStrap()`) that the earlier `LvcVerifierHiddenMismatchIntegrationTest.runAll()` performs in the same process.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBlockInspectionIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcBlockInspectionIntegrationTest (Constructor)

### Signature
```java
private LvcBlockInspectionIntegrationTest()
```

### Description
Private no-op constructor; the class is a static harness and is never instantiated.

### Parameters
None.

### Returns
`LvcBlockInspectionIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Registers three cases with `IntegrationTestSupport.run`, which prints `[PASS]`/`[FAIL]` and rethrows the first failure: the Gitmatica air-mismatch comparison, the regular Litematica one-sided panels, and the heading wording. The order keeps the two `shouldRenderBlockComparison` cases adjacent before the `comparisonHeading` case.

### Parameters
None.

### Returns
`void`

---

## gitmaticaComparesAirMismatches

### Signature
```java
private static void gitmaticaComparesAirMismatches()
```

### Description
With `semanticTrackingPlacement` true, asserts that `shouldRenderBlockComparison(true, Blocks.STONE, Blocks.AIR)` and `shouldRenderBlockComparison(true, Blocks.AIR, Blocks.STONE)` are both true. It covers the removed-block and added-block directions, so a Gitmatica project shows a Before/After comparison even when one side of the mismatch is air.

### Parameters
None.

### Returns
`void`

---

## litematicaKeepsOneSidedAirDetails

### Signature
```java
private static void litematicaKeepsOneSidedAirDetails()
```

### Description
Covers the four boundary cases of the policy: regular Litematica (`false`) returns false for `(false, stone, air)` and `(false, air, stone)` so the schematic-only and client-only panels are kept, returns true for `(false, stone, dirt)` because a non-air mismatch still compares, and returns false for `(true, VOID_AIR, stone)` because the `VOID_AIR` sentinel marks untracked Gitmatica positions.

### Parameters
None.

### Returns
`void`

---

## gitmaticaUsesChangeHeadings

### Signature
```java
private static void gitmaticaUsesChangeHeadings()
```

### Description
Asserts `comparisonHeading` rewording: `(true, true, "Schematic:")` yields `"Before:"`, `(true, false, "Client:")` yields `"After:"`, while `(false, true, "Schematic:")` and `(false, false, "Client:")` return the originals unchanged. The semantic flag therefore changes only Gitmatica's wording, leaving Litematica's own labels intact.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcBlockInspectionIntegrationTest_SDD.md](./LvcBlockInspectionIntegrationTest_SDD.md)
