# LvcFriendlyErrorsIntegrationTest

> **Software Detailed Documentation:** [LvcFriendlyErrorsIntegrationTest_SDD.md](./LvcFriendlyErrorsIntegrationTest_SDD.md)  
> **Source File:** [LvcFriendlyErrorsIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcFriendlyErrorsIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcFriendlyErrorsIntegrationTest (Constructor)](#lvcfriendlyerrorsintegrationtest-constructor)
- [runAll](#runall)
- [friendlyErrorsMapTypedUnloadedChunks](#friendlyerrorsmaptypedunloadedchunks)
- [friendlyErrorsMapWrappedTypedCheckoutPreflightUnloadedChunks](#friendlyerrorsmapwrappedtypedcheckoutpreflightunloadedchunks)
- [friendlyErrorsUseInterruptedMessageForRecoverySensitiveRestoreFailures](#friendlyerrorsuseinterruptedmessageforrecoverysensitiverestorefailures)
- [friendlyErrorsMapTypedUnreadableCaptureChunks](#friendlyerrorsmaptypedunreadablecapturechunks)
- [friendlyErrorsHideUnexpectedRawDetails](#friendlyerrorshideunexpectedrawdetails)
- [See Also](#see-also)


## Usage

`LvcFriendlyErrorsIntegrationTest` pins the contract between `LvcFriendlyErrors.message` and the rest of the error-reporting path: which typed `LvcUserActionException.Reason` produces which translation key, how deep cause chains are unwrapped, when the recovery-sensitive "interrupted" wording wins, and that unexpected exceptions never leak internal text. It is package-private, stateless and never instantiated; `runAll()` is called from `LvcIntegrationTestSuite.runAll()`, so it runs in the plain `integrationTest` JVM. Every case is pure  -  it constructs exceptions by hand, calls `message`, and asserts on the returned `LvcFriendlyErrors.FriendlyMessage`  -  so no repository, world or Minecraft registration is involved.

---

## Decomposition Diagram

Function-level call decomposition for `LvcFriendlyErrorsIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcFriendlyErrorsIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcFriendlyErrorsIntegrationTest.java" <<FileLevel>> as file_LvcFriendlyErrorsIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcFriendlyErrorsIntegrationTest {
    component "LvcFriendlyErrorsIntegrationTest.java::<b>LvcFriendlyErrorsIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcFriendlyErrorsIntegrationTest.java::<b>friendlyErrorsHideUnexpectedRawDetails()</b>" <<FunctionLevel>> as m_2
    component "LvcFriendlyErrorsIntegrationTest.java::<b>friendlyErrorsMapTypedUnloadedChunks()</b>" <<FunctionLevel>> as m_3
    component "LvcFriendlyErrorsIntegrationTest.java::<b>friendlyErrorsMapTypedUnreadableCaptureChunks()</b>" <<FunctionLevel>> as m_4
    component "LvcFriendlyErrorsIntegrationTest.java::<b>friendlyErrorsMapWrappedTypedCheckoutPreflightUnloadedChunks()</b>" <<FunctionLevel>> as m_5
    component "LvcFriendlyErrorsIntegrationTest.java::<b>friendlyErrorsUseInterruptedMessageForRecoverySensitiveRestoreFailures()</b>" <<FunctionLevel>> as m_6
    component "LvcFriendlyErrorsIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "LvcUserActionException()" as ext_5
cloud "args()" as ext_4
cloud "assertEquals()" as ext_2
cloud "assertTrue()" as ext_6
cloud "expected()" as ext_7
cloud "message()" as ext_1
cloud "reason()" as ext_3
cloud "run()" as ext_8

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_3 --> ext_1
m_3 --> ext_5
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_6
m_3 --> ext_7
m_4 --> ext_5
m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_5 --> ext_5
m_5 --> ext_1
m_5 --> ext_2
m_5 --> ext_3
m_6 --> ext_5
m_6 --> ext_1
m_6 --> ext_2
m_6 --> ext_4
m_7 --> ext_8
@enduml
```

PlantUML sources: [light theme](LvcFriendlyErrorsIntegrationTest_decomposition_light.puml) · [dark theme](LvcFriendlyErrorsIntegrationTest_decomposition_dark.puml)

---

## LvcFriendlyErrorsIntegrationTest (Constructor)

### Signature
```java
private LvcFriendlyErrorsIntegrationTest()
```

### Description
Private no-op constructor; the class is a static harness and is never instantiated.

### Parameters
None.

### Returns
`LvcFriendlyErrorsIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Registers the five mapping cases with `IntegrationTestSupport.run`, which prints `[PASS]`/`[FAIL]` and rethrows the first failure. The order runs from the direct typed case, through wrapped causes and the recovery-sensitive variant, to unreadable capture chunks and finally the unexpected-exception case.

### Parameters
None.

### Returns
`void`

---

## friendlyErrorsMapTypedUnloadedChunks

### Signature
```java
private static void friendlyErrorsMapTypedUnloadedChunks()
```

### Description
Passes a direct `LvcUserActionException(TRACKED_CHUNK_UNLOADED, "LVC restore target chunk is not loaded: BlockPos{x=1,y=2,z=3}")` to `message(Operation.CHECKOUT, error)` and asserts the key `gitmatica.error.lvc_project.friendly_chunks_unloaded`, the preserved reason `TRACKED_CHUNK_UNLOADED`, `args()[0]` equal to `"Checkout"`, and `expected()` true. The coordinate text from the exception never appears in the arguments; only the operation display name is shown to the user.

### Parameters
None.

### Returns
`void`

---

## friendlyErrorsMapWrappedTypedCheckoutPreflightUnloadedChunks

### Signature
```java
private static void friendlyErrorsMapWrappedTypedCheckoutPreflightUnloadedChunks()
```

### Description
Builds the three-level chain the checkout preflight produces  -  a typed `TRACKED_CHUNK_UNLOADED` cause, an `IOException` about the failing block, and an outer `IOException` about chunk `0,0,0`  -  and asserts that `message(Operation.CHECKOUT, chunk)` still yields the unloaded key and reason. This proves `LvcFriendlyErrors.findReason` walks `getCause()` instead of inspecting only the top-level type.

### Parameters
None.

### Returns
`void`

---

## friendlyErrorsUseInterruptedMessageForRecoverySensitiveRestoreFailures

### Signature
```java
private static void friendlyErrorsUseInterruptedMessageForRecoverySensitiveRestoreFailures()
```

### Description
Wraps a typed `TRACKED_CHUNK_UNLOADED` in an `IOException` whose message names the `scan/restore` phase, then calls the three-argument `message(Operation.CHECKOUT, chunk, true)`. The assertion requires the key `gitmatica.error.lvc_project.friendly_chunks_interrupted` and `args()[0]` `"Checkout"`, documenting that a failure during a restore that may already have written blocks is reported as interrupted rather than as a simple unloaded-chunk error.

### Parameters
None.

### Returns
`void`

---

## friendlyErrorsMapTypedUnreadableCaptureChunks

### Signature
```java
private static void friendlyErrorsMapTypedUnreadableCaptureChunks()
```

### Description
Maps an `LvcUserActionException(TRACKED_CHUNK_UNREADABLE, ...)` from the world reader through `message(Operation.SAVE_VERSION, error)` and asserts the same `friendly_chunks_unloaded` key as the unloaded case, the preserved reason `TRACKED_CHUNK_UNREADABLE`, and `args()[0]` `"Save Version"`. The two reasons share a user message but stay distinguishable through `reason()`, which is what callers use for recovery decisions.

### Parameters
None.

### Returns
`void`

---

## friendlyErrorsHideUnexpectedRawDetails

### Signature
```java
private static void friendlyErrorsHideUnexpectedRawDetails()
```

### Description
Feeds a plain `IOException` containing a hash, chunk coordinates and a block position to `message(Operation.MERGE_BRANCH, error)` and asserts the fallback key `gitmatica.error.lvc_project.friendly_unexpected`, a null `reason()`, `args()[0]` `"Merge Branch"`, and exactly one argument. The length check is the actual guarantee: no fragment of the raw exception text reaches the translation arguments.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcFriendlyErrorsIntegrationTest_SDD.md](./LvcFriendlyErrorsIntegrationTest_SDD.md)
