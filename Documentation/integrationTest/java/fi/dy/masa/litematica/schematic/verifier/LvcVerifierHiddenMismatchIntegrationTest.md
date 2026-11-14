# LvcVerifierHiddenMismatchIntegrationTest

> **Software Detailed Documentation:** [LvcVerifierHiddenMismatchIntegrationTest_SDD.md](./LvcVerifierHiddenMismatchIntegrationTest_SDD.md)  
> **Source File:** [LvcVerifierHiddenMismatchIntegrationTest.java](../../../../../../../../../../src/integrationTest/java/fi/dy/masa/litematica/schematic/verifier/LvcVerifierHiddenMismatchIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcVerifierHiddenMismatchIntegrationTest (Constructor)](#lvcverifierhiddenmismatchintegrationtest-constructor)
- [runAll](#runall)
- [hiddenStateRestores](#hiddenstaterestores)
- [inventoryMetadataUsesIdentity](#inventorymetadatausesidentity)
- [inventoryPreviewsRequireInventorySubgroup](#inventorypreviewsrequireinventorysubgroup)
- [removedContainersDiscardInventoryMismatches](#removedcontainersdiscardinventorymismatches)
- [renderFiltersAreRevisioned](#renderfiltersarerevisioned)
- [run](#run)
- [assertEquals](#assertequals)
- [assertTrue](#asserttrue)
- [inventoryMismatches](#inventorymismatches)
- [See Also](#see-also)


## Usage

`LvcVerifierHiddenMismatchIntegrationTest` verifies the addon-owned verifier sidecar: `GitmaticaVerifierState` hidden-mismatch bookkeeping, `VerifierMismatchMetadata` inventory identity, `VerifierInventoryPreview` exposure through `LvcChangeEntry`, and `VerifierRenderFilter` revisions. The class is declared in Litematica's verifier package but depends only on public Litematica types (`SchematicVerifier.BlockMismatch`, `MismatchRenderPos`, `MismatchType`) and Gitmatica classes, so it does not rely on fork-only constructors, enum constants, or package-private Litematica methods. `runAll()` bootstraps Minecraft and is invoked from `LvcIntegrationTestSuite.runAll()`; the suite uses its own `run`, `assertEquals`, and `assertTrue` helpers instead of `IntegrationTestSupport`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcVerifierHiddenMismatchIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/fi/dy/masa/litematica/schematic/verifier/LvcVerifierHiddenMismatchIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcVerifierHiddenMismatchIntegrationTest.java" <<FileLevel>> as file_LvcVerifierHiddenMismatchIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcVerifierHiddenMismatchIntegrationTest {
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>LvcVerifierHiddenMismatchIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>assertEquals()</b>" <<FunctionLevel>> as m_2
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>assertTrue()</b>" <<FunctionLevel>> as m_3
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>hiddenStateRestores()</b>" <<FunctionLevel>> as m_4
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>inventoryMetadataUsesIdentity()</b>" <<FunctionLevel>> as m_5
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>inventoryMismatches()</b>" <<FunctionLevel>> as m_6
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>inventoryPreviewsRequireInventorySubgroup()</b>" <<FunctionLevel>> as m_7
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>removedContainersDiscardInventoryMismatches()</b>" <<FunctionLevel>> as m_8
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>renderFiltersAreRevisioned()</b>" <<FunctionLevel>> as m_9
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>run()</b>" <<FunctionLevel>> as m_10
    component "LvcVerifierHiddenMismatchIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "Entry()" as ext_13
cloud "VerifierInventoryPreview()" as ext_12
cloud "active()" as ext_23
cloud "build()" as ext_14
cloud "clearHiddenBlockMismatches()" as ext_6
cloud "clearRenderFilter()" as ext_25
cloud "copyWithCount()" as ext_9
cloud "data()" as ext_15
cloud "hasHiddenMismatches()" as ext_5
cloud "hasInventoryMismatch()" as ext_20
cloud "hideInventoryMismatch()" as ext_4
cloud "includes()" as ext_24
cloud "inventoryMismatch()" as ext_1
cloud "inventoryPosition()" as ext_11
cloud "inventoryPreview()" as ext_16
cloud "isInventoryMismatch()" as ext_10
cloud "of()" as ext_3
cloud "put()" as ext_18
cloud "rememberHiddenBlockMismatches()" as ext_2
cloud "remove()" as ext_8
cloud "removeInventoryMismatchIfContainerChanged()" as ext_19
cloud "renderFilter()" as ext_22
cloud "restoreHiddenInventoryMismatches()" as ext_7
cloud "setRenderFilter()" as ext_21
cloud "setValue()" as ext_17

m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_4 --> m_3
m_4 --> ext_5
m_4 --> ext_6
m_4 --> ext_7
m_4 --> ext_8
m_5 --> ext_1
m_5 --> ext_9
m_5 --> m_3
m_5 --> ext_10
m_5 --> m_2
m_5 --> ext_11
m_5 --> ext_8
m_7 --> ext_12
m_7 --> ext_1
m_7 --> ext_13
m_7 --> ext_3
m_7 --> ext_14
m_7 --> m_2
m_7 --> ext_15
m_7 --> ext_16
m_7 --> m_3
m_7 --> ext_8
m_8 --> ext_17
m_8 --> ext_1
m_8 <--> m_6
m_8 --> ext_18
m_8 --> ext_19
m_8 --> m_3
m_8 --> ext_20
m_8 --> ext_4
m_8 --> ext_7
m_8 --> ext_5
m_9 --> ext_3
m_9 --> m_3
m_9 --> ext_21
m_9 --> ext_22
m_9 --> ext_23
m_9 --> ext_24
m_9 --> m_2
m_9 --> ext_25
m_10 --> m_10
m_11 --> m_10
@enduml
```

PlantUML sources: [light theme](LvcVerifierHiddenMismatchIntegrationTest_decomposition_light.puml) · [dark theme](LvcVerifierHiddenMismatchIntegrationTest_decomposition_dark.puml)

---

## LvcVerifierHiddenMismatchIntegrationTest (Constructor)

### Signature
```java
private LvcVerifierHiddenMismatchIntegrationTest()
```

### Description
Private no-op constructor that keeps this static test suite non-instantiable.

### Parameters
None.

### Returns
`LvcVerifierHiddenMismatchIntegrationTest` instance.

---

## runAll

### Signature
```java
public static void runAll() throws Exception
```

### Description
Initializes Minecraft by setting `SharedConstants.setVersion(DetectedVersion.BUILT_IN)` and calling `Bootstrap.bootStrap()`, then executes the five scenarios through the local `run` helper. A failing case is reported as `[FAIL] <name>` and rethrown.

### Parameters
None.

### Returns
`void`

---

## hiddenStateRestores

### Signature
```java
private static void hiddenStateRestores()
```

### Description
Hides one block mismatch and one inventory mismatch in a fresh `GitmaticaVerifierState`, asserting `hasHiddenMismatches()` is true, then calls `clearHiddenBlockMismatches()` and `restoreHiddenInventoryMismatches()`. Both hidden categories must be cleared so `hasHiddenMismatches()` returns false, which is the state `Reset Hidden` must restore.

### Parameters
None.

### Returns
`void`

---

## inventoryMetadataUsesIdentity

### Signature
```java
private static void inventoryMetadataUsesIdentity()
```

### Description
Creates an inventory mismatch through `VerifierMismatchMetadata.inventoryMismatch` and derives a singleton copy (`copyWithCount(inventory, 1)`) and an aggregate copy (`copyWithCount(inventory, 2)`). The source and singleton copy must report an inventory position and identity, while the aggregate must not claim one inventory position because it represents several rows.

### Parameters
None.

### Returns
`void`

---

## inventoryPreviewsRequireInventorySubgroup

### Signature
```java
private static void inventoryPreviewsRequireInventorySubgroup()
```

### Description
Attaches a `VerifierInventoryPreview` to a chest inventory mismatch, wraps it in an `LvcVerifierDiffGroups.Entry`, and groups it under `Kind.INVENTORIES_CHANGED`. `LvcChangeEntry.data(...).inventoryPreview()` must return the preview for the inventory subgroup and `null` when the same entry is projected under `Kind.BLOCKS_REMOVED`, so only inventory rows expose container previews.

### Parameters
None.

### Returns
`void`

---

## removedContainersDiscardInventoryMismatches

### Signature
```java
private static void removedContainersDiscardInventoryMismatches() throws Exception
```

### Description
Seeds a visible inventory mismatch into `GitmaticaVerifierState` through the reflective `inventoryMismatches` map. Rotating the same chest must keep the row via `removeInventoryMismatchIfContainerChanged`, replacing the chest with air must drop it, and a hidden row must not be restored by `restoreHiddenInventoryMismatches()` once its container is gone; its ignored position must also disappear.

### Parameters
None.

### Returns
`void`

---

## renderFiltersAreRevisioned

### Signature
```java
private static void renderFiltersAreRevisioned()
```

### Description
Applies a category filter of `EXTRA` at one position and `WRONG_STATE` at another: `setRenderFilter` must report a change, `renderFilter().active()` must be true, and only the included `(type, position)` pair may pass `includes`. Re-applying an equivalent filter must return false and keep the revision, a different filter must advance the revision, and `clearRenderFilter` must restore an inactive filter that includes every mismatch.

### Parameters
None.

### Returns
`void`

---

## run

### Signature
```java
private static void run(String name, ThrowingRunnable test) throws Exception
```

### Description
Executes `test.run()` and prints `[PASS] <name>`. On any `Throwable` it prints `[FAIL] <name>` and rethrows `Exception` instances unwrapped, wrapping other throwables in a `RuntimeException`; unlike `IntegrationTestSupport.run`, it does not print a stack trace.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Display name prefixed to the `[PASS]`/`[FAIL]` line. |
| `test` | `ThrowingRunnable` | Test body allowed to throw checked exceptions. |

### Returns
`void`

---

## assertEquals

### Signature
```java
private static void assertEquals(Object expected, Object actual, String message)
```

### Description
Compares with `expected.equals(actual)` and throws `AssertionError` containing `message` plus `expected <...> but was <...>` when the values differ. Because it dereferences `expected`, passing `null` throws `NullPointerException` rather than producing an assertion failure.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `expected` | `Object` | Non-null expected value. |
| `actual` | `Object` | Value produced by the code under test. |
| `message` | `String` | Context prepended to the failure text. |

### Returns
`void`

---

## assertTrue

### Signature
```java
private static void assertTrue(boolean condition, String message)
```

### Description
Throws `AssertionError(message)` when `condition` is false and returns normally otherwise.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `condition` | `boolean` | Condition that must hold. |
| `message` | `String` | Failure reason. |

### Returns
`void`

---

## inventoryMismatches

### Signature
```java
@SuppressWarnings("unchecked")
private static Map<BlockPos, BlockMismatch> inventoryMismatches(GitmaticaVerifierState state) throws Exception
```

### Description
Reads the private `inventoryMismatches` field of `GitmaticaVerifierState` reflectively, makes it accessible, and returns it cast to `Map<BlockPos, BlockMismatch>`, so the test can seed a visible row without a public mutator. A renamed field fails with the declared `Exception` (`NoSuchFieldException`), and the unchecked cast is covered by `@SuppressWarnings("unchecked")`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `state` | `GitmaticaVerifierState` | State instance whose private map is exposed. |

### Returns
`Map<BlockPos, BlockMismatch>`  -  the live, mutable hidden-inventory map of the state.

---

## See Also

- **Software Detailed Design:** [LvcVerifierHiddenMismatchIntegrationTest_SDD.md](./LvcVerifierHiddenMismatchIntegrationTest_SDD.md)
