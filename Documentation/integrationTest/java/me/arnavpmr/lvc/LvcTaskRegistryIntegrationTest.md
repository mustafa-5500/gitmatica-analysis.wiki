# LvcTaskRegistryIntegrationTest

> **Software Detailed Documentation:** [LvcTaskRegistryIntegrationTest_SDD.md](./LvcTaskRegistryIntegrationTest_SDD.md)  
> **Source File:** [LvcTaskRegistryIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcTaskRegistryIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcTaskRegistryIntegrationTest (Constructor)](#lvctaskregistryintegrationtest-constructor)
- [runAll](#runall)
- [overlayLoadingBlocksForegroundOperations](#overlayloadingblocksforegroundoperations)
- [foregroundOperationsBlockOverlayLoading](#foregroundoperationsblockoverlayloading)
- [worldUnloadClearsOperationOwnership](#worldunloadclearsoperationownership)
- [See Also](#see-also)


## Usage

`LvcTaskRegistryIntegrationTest` pins the ownership rules of `LvcTaskRegistry`: a foreground Git operation and a background operation are mutually exclusive, overlay loading counts as a background operation, and a world unload drops both kinds of ownership without a matching `release` call. It is package-private and stateless; `runAll()` is called from `LvcIntegrationTestSuite.runAll()`, which the Gradle `integrationTest` task reaches through `LvcRepositoryIntegrationTest.main`. The `Path` values handed to the registry point at `build/integration-test/...` but nothing is created on disk  -  they are identity keys only, normalized to absolute paths by the registry. Because the registry state is process-global and static, the cases must run sequentially and each case releases whatever it acquired (usually in a `finally`).

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskRegistryIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcTaskRegistryIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcTaskRegistryIntegrationTest.java" <<FileLevel>> as file_LvcTaskRegistryIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTaskRegistryIntegrationTest {
    component "LvcTaskRegistryIntegrationTest.java::<b>LvcTaskRegistryIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcTaskRegistryIntegrationTest.java::<b>foregroundOperationsBlockOverlayLoading()</b>" <<FunctionLevel>> as m_2
    component "LvcTaskRegistryIntegrationTest.java::<b>overlayLoadingBlocksForegroundOperations()</b>" <<FunctionLevel>> as m_3
    component "LvcTaskRegistryIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_4
    component "LvcTaskRegistryIntegrationTest.java::<b>worldUnloadClearsOperationOwnership()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "abortActiveOperationForWorldUnload()" as ext_10
cloud "activeOperationName()" as ext_8
cloud "assertEquals()" as ext_7
cloud "assertTrue()" as ext_3
cloud "hasActiveOperation()" as ext_6
cloud "of()" as ext_1
cloud "release()" as ext_5
cloud "run()" as ext_9
cloud "tryAcquire()" as ext_2
cloud "tryAcquireBackground()" as ext_4

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_3 --> ext_1
m_3 --> ext_4
m_3 --> ext_3
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_2
m_3 --> ext_5
m_4 --> ext_9
m_5 --> ext_1
m_5 --> ext_2
m_5 --> ext_10
m_5 --> ext_3
m_5 --> ext_6
m_5 --> ext_4
m_5 --> ext_5
@enduml
```

PlantUML sources: [light theme](LvcTaskRegistryIntegrationTest_decomposition_light.puml) · [dark theme](LvcTaskRegistryIntegrationTest_decomposition_dark.puml)

---

## Fields

- `LOAD_OVERLAY` (`String`)  -  Background-operation name `"LVC Load Overlay"` used to model overlay loading; the leading `LVC ` is the production prefix that `LvcTaskRegistry.activeOperationName()` strips for user-facing text.

---

## LvcTaskRegistryIntegrationTest (Constructor)

### Signature
```java
private LvcTaskRegistryIntegrationTest()
```

### Description
Private no-op constructor; the class is a static harness and is never instantiated.

### Parameters
None.

### Returns
`LvcTaskRegistryIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Registers the five cases with `IntegrationTestSupport.run`, which prints `[PASS]`/`[FAIL]` and rethrows the first failure so the remaining cases are skipped. The last two cases delegate to `LvcTaskEpochAssertions`, so a regression in world-unload epoch fencing fails this suite even though those assertions live in `me.arnavpmr.lvc.task`.

### Parameters
None.

### Returns
`void`

---

## overlayLoadingBlocksForegroundOperations

### Signature
```java
private static void overlayLoadingBlocksForegroundOperations()
```

### Description
Acquires a background `LOAD_OVERLAY` handle on `build/integration-test/overlay-operation-lock` and asserts that `hasActiveOperation()` is true, that `activeOperationName()` returns `Load Overlay` (prefix stripped), and that `tryAcquire("LVC Checkout", ...)` returns an empty `Optional` while the background handle is held. The handle is released in a `finally`; afterwards the same foreground acquisition succeeds and reports the active name `Checkout`.

### Parameters
None.

### Returns
`void`

---

## foregroundOperationsBlockOverlayLoading

### Signature
```java
private static void foregroundOperationsBlockOverlayLoading()
```

### Description
Acquires the foreground handle `LVC Checkout` on `build/integration-test/foreground-operation-lock` and asserts that `tryAcquireBackground(LOAD_OVERLAY, ...)` returns empty, proving the gate also rejects overlay loading while a foreground operation owns the registry. The handle is released in a `finally`, after which the background acquisition succeeds and is released.

### Parameters
None.

### Returns
`void`

---

## worldUnloadClearsOperationOwnership

### Signature
```java
private static void worldUnloadClearsOperationOwnership()
```

### Description
Takes a foreground `LVC Checkout` handle and calls `LvcTaskRegistry.abortActiveOperationForWorldUnload()` without releasing it, then asserts `hasActiveOperation()` is false: a world unload releases foreground ownership synchronously. It repeats the sequence with a background overlay handle, and finally proves that a fresh foreground acquisition is possible, which it releases.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcTaskRegistryIntegrationTest_SDD.md](./LvcTaskRegistryIntegrationTest_SDD.md)
