# LvcVerifierStartGuardIntegrationTest

> **Software Detailed Documentation:** [LvcVerifierStartGuardIntegrationTest_SDD.md](./LvcVerifierStartGuardIntegrationTest_SDD.md)  
> **Source File:** [LvcVerifierStartGuardIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcVerifierStartGuardIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcVerifierStartGuardIntegrationTest (Constructor)](#lvcverifierstartguardintegrationtest-constructor)
- [runAll](#runall)
- [internalVerifierStartsAreGuarded](#internalverifierstartsareguarded)
- [verifierStartGuardRestoresStateAfterFailure](#verifierstartguardrestoresstateafterfailure)
- [See Also](#see-also)


## Usage

`LvcVerifierStartGuardIntegrationTest` pins `GitmaticaVerifierStartGuard`, the per-thread flag that lets Gitmatica start a Litematica schematic verification without the start-interception mixin treating it as a user-initiated start and recursing. It is package-private and stateless; `runAll()` is called from `LvcIntegrationTestSuite.runAll()` in the plain `integrationTest` JVM. The cases call `runDirectly` and `isDirectStart` directly and assert only boolean state, so no Minecraft class, world or verifier is needed.

---

## Decomposition Diagram

Function-level call decomposition for `LvcVerifierStartGuardIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcVerifierStartGuardIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcVerifierStartGuardIntegrationTest.java" <<FileLevel>> as file_LvcVerifierStartGuardIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcVerifierStartGuardIntegrationTest {
    component "LvcVerifierStartGuardIntegrationTest.java::<b>LvcVerifierStartGuardIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcVerifierStartGuardIntegrationTest.java::<b>internalVerifierStartsAreGuarded()</b>" <<FunctionLevel>> as m_2
    component "LvcVerifierStartGuardIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_3
    component "LvcVerifierStartGuardIntegrationTest.java::<b>verifierStartGuardRestoresStateAfterFailure()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "assertTrue()" as ext_1
cloud "isDirectStart()" as ext_2
cloud "run()" as ext_4
cloud "runDirectly()" as ext_3

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_3 --> ext_4
m_4 --> ext_3
m_4 --> ext_1
m_4 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcVerifierStartGuardIntegrationTest_decomposition_light.puml) · [dark theme](LvcVerifierStartGuardIntegrationTest_decomposition_dark.puml)

---

## LvcVerifierStartGuardIntegrationTest (Constructor)

### Signature
```java
private LvcVerifierStartGuardIntegrationTest()
```

### Description
Private no-op constructor; the class is a static harness and is never instantiated.

### Parameters
None.

### Returns
`LvcVerifierStartGuardIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Registers the two guard cases with `IntegrationTestSupport.run`, which prints `[PASS]`/`[FAIL]` and rethrows the first failure. The nesting case runs first; the exception case runs second and leaves the guard clear for any later case in the process.

### Parameters
None.

### Returns
`void`

---

## internalVerifierStartsAreGuarded

### Signature
```java
private static void internalVerifierStartsAreGuarded()
```

### Description
Asserts that `GitmaticaVerifierStartGuard.isDirectStart()` is false before any guarded call, then enters `runDirectly` and asserts it is true inside. A nested `runDirectly` keeps it true, and after the inner block returns the outer block still sees true, proving the guard restores the previous value rather than clearing unconditionally. After the outer block it asserts the flag is false again.

### Parameters
None.

### Returns
`void`

---

## verifierStartGuardRestoresStateAfterFailure

### Signature
```java
private static void verifierStartGuardRestoresStateAfterFailure()
```

### Description
Runs a `runDirectly` action that throws `IllegalStateException("expected")`, catches and ignores that exception, then asserts `isDirectStart()` is false. This is the `finally`-cleanup contract: a verifier start that fails must not leave the thread flagged as an internal start, which would otherwise silence the interceptor for unrelated user starts on that thread.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcVerifierStartGuardIntegrationTest_SDD.md](./LvcVerifierStartGuardIntegrationTest_SDD.md)
