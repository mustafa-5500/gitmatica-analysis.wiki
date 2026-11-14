# LvcIntegrationTestSuite

> **Software Detailed Documentation:** [LvcIntegrationTestSuite_SDD.md](./LvcIntegrationTestSuite_SDD.md)  
> **Source File:** [LvcIntegrationTestSuite.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcIntegrationTestSuite.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcIntegrationTestSuite (Constructor)](#lvcintegrationtestsuite-constructor)
- [runAll](#runall)
- [See Also](#see-also)


## Usage

`LvcIntegrationTestSuite` is the top-level aggregator of the `integrationTest` source set: one `runAll()` call executes every Gitmatica integration suite in a fixed order. The Gradle `integrationTest` task is a `JavaExec` with `mainClass = "me.arnavpmr.lvc.LvcRepositoryIntegrationTest"`, and that entry point delegates here, so this method is what actually drives the whole verification run. The class is package-private, stateless and never instantiated; it owns no fixtures and creates no repository  -  each delegated suite builds its own.

---

## Decomposition Diagram

Function-level call decomposition for `LvcIntegrationTestSuite.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcIntegrationTestSuite.java
skinparam packageStyle rectangle

rectangle "LvcIntegrationTestSuite.java" <<FileLevel>> as file_LvcIntegrationTestSuite {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcIntegrationTestSuite {
    component "LvcIntegrationTestSuite.java::<b>LvcIntegrationTestSuite()</b>" <<FunctionLevel>> as m_1
    component "LvcIntegrationTestSuite.java::<b>runAll()</b>" <<FunctionLevel>> as m_2
  }
}

m_2 --> m_2
@enduml
```

PlantUML sources: [light theme](LvcIntegrationTestSuite_decomposition_light.puml) · [dark theme](LvcIntegrationTestSuite_decomposition_dark.puml)

---

## LvcIntegrationTestSuite (Constructor)

### Signature
```java
private LvcIntegrationTestSuite()
```

### Description
Private no-op constructor; the class is a static namespace and is never instantiated.

### Parameters
None.

### Returns
`LvcIntegrationTestSuite` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Calls the nine suites in a hard-coded order: `LvcSpatialDiffGroupsIntegrationTest`, `LvcVerifierHiddenMismatchIntegrationTest`, `LvcBlockInspectionIntegrationTest`, `LvcRepositoryIntegrationTest`, `LvcFriendlyErrorsIntegrationTest`, `LvcTaskRegistryIntegrationTest`, `LvcVerifierStartGuardIntegrationTest`, `LvcOperationRecoveryIntegrationTest`, then `LvcSemanticStorageIntegrationTest`. The order is load-bearing because the verifier suite performs the `SharedConstants.setVersion` plus `Bootstrap.bootStrap()` for the whole process, and the later suites rely on the block registry being initialized. Nothing is caught or aggregated: the first failing case is reported by its suite's harness, rethrown, and aborts the remaining suites, so the `JavaExec` task fails.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcIntegrationTestSuite_SDD.md](./LvcIntegrationTestSuite_SDD.md)
