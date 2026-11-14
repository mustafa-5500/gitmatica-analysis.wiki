# LvcRepositoryIntegrationTest

> **Software Detailed Documentation:** [LvcRepositoryIntegrationTest_SDD.md](./LvcRepositoryIntegrationTest_SDD.md)  
> **Source File:** [LvcRepositoryIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcRepositoryIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [main](#main)
- [runAll](#runall)
- [See Also](#see-also)


## Usage

`LvcRepositoryIntegrationTest` is the process entry point of the integration-test source set: the Gradle `integrationTest` task runs it as `mainClass`, and `main` starts the full `LvcIntegrationTestSuite`. Its second role is to group the four repository-oriented suites — project/repository, branch, merge, and checkout/undo — that `LvcIntegrationTestSuite` invokes through `runAll()`. The class has no state, no fixtures, and no declared constructor; callers use the two static methods directly.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRepositoryIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcRepositoryIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcRepositoryIntegrationTest.java" <<FileLevel>> as file_LvcRepositoryIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRepositoryIntegrationTest {
    component "LvcRepositoryIntegrationTest.java::<b>main()</b>" <<FunctionLevel>> as m_1
    component "LvcRepositoryIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_2
  }
}

m_1 --> m_2
m_2 --> m_2
@enduml
```

PlantUML sources: [light theme](LvcRepositoryIntegrationTest_decomposition_light.puml) · [dark theme](LvcRepositoryIntegrationTest_decomposition_dark.puml)

---

## main

### Signature
```java
public static void main(String[] args) throws Exception
```

### Description
Runs `LvcIntegrationTestSuite.runAll()`, which executes every registered suite, including the repository suites that this class also exposes individually. The arguments are ignored. Any failing case is rethrown by `IntegrationTestSupport.run` and escapes `main`, failing the Gradle `integrationTest` task.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `args` | `String[]` | Command-line arguments passed by the JVM; ignored. |

### Returns
`void`

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Delegates, in order, to `LvcProjectRepositoryIntegrationTest.runAll()`, `LvcBranchIntegrationTest.runAll()`, `LvcMergeIntegrationTest.runAll()`, and `LvcCheckoutUndoIntegrationTest.runAll()`. `LvcIntegrationTestSuite.runAll()` calls it after the block-inspection suite; the first failing case propagates and prevents the later suites from running.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcRepositoryIntegrationTest_SDD.md](./LvcRepositoryIntegrationTest_SDD.md)
