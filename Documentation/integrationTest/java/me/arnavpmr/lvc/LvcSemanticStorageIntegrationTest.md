# LvcSemanticStorageIntegrationTest

> **Software Detailed Documentation:** [LvcSemanticStorageIntegrationTest_SDD.md](./LvcSemanticStorageIntegrationTest_SDD.md)  
> **Source File:** [LvcSemanticStorageIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticStorageIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticStorageIntegrationTest (Constructor)](#lvcsemanticstorageintegrationtest-constructor)
- [runAll](#runall)
- [See Also](#see-also)


## Usage

`LvcSemanticStorageIntegrationTest` is a package-private aggregator that runs the semantic storage suites in one fixed order: chunk storage, manifest, capture/scan, repository lifecycle, overlay cache, schematic, and remote sparse planner. `LvcIntegrationTestSuite.runAll()` calls it last in the overall verification run, which the Gradle `integrationTest` task reaches through `LvcRepositoryIntegrationTest.main`. The class has no state and is never instantiated; every delegated suite creates its own temporary repositories and world fixtures.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticStorageIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcSemanticStorageIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcSemanticStorageIntegrationTest.java" <<FileLevel>> as file_LvcSemanticStorageIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticStorageIntegrationTest {
    component "LvcSemanticStorageIntegrationTest.java::<b>LvcSemanticStorageIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticStorageIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_2
  }
}

m_2 --> m_2
@enduml
```

PlantUML sources: [light theme](LvcSemanticStorageIntegrationTest_decomposition_light.puml) · [dark theme](LvcSemanticStorageIntegrationTest_decomposition_dark.puml)

---

## LvcSemanticStorageIntegrationTest (Constructor)

### Signature
```java
private LvcSemanticStorageIntegrationTest()
```

### Description
Private no-op constructor that keeps this static test aggregator non-instantiable.

### Parameters
None.

### Returns
`LvcSemanticStorageIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Delegates, in order, to `LvcSemanticChunkStorageIntegrationTest.runAll()`, `LvcSemanticManifestIntegrationTest.runAll()`, `LvcSemanticCaptureScanIntegrationTest.runAll()`, `LvcSemanticRepositoryLifecycleIntegrationTest.runAll()`, `LvcSemanticOverlayCacheIntegrationTest.runAll()`, `LvcSemanticSchematicIntegrationTest.runAll()`, and `LvcRemoteSparsePlannerIntegrationTest.runAll()`. There is no try/catch, so the first failing case propagates out of the method and the remaining suites do not run.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcSemanticStorageIntegrationTest_SDD.md](./LvcSemanticStorageIntegrationTest_SDD.md)
