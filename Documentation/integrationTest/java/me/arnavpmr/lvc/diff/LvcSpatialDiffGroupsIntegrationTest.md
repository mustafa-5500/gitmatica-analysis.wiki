# LvcSpatialDiffGroupsIntegrationTest

> **Software Detailed Documentation:** [LvcSpatialDiffGroupsIntegrationTest_SDD.md](./LvcSpatialDiffGroupsIntegrationTest_SDD.md)  
> **Source File:** [LvcSpatialDiffGroupsIntegrationTest.java](../../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/diff/LvcSpatialDiffGroupsIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSpatialDiffGroupsIntegrationTest (Constructor)](#lvcspatialdiffgroupsintegrationtest-constructor)
- [runAll](#runall)
- [sixDirectionConnectivity](#sixdirectionconnectivity)
- [diagonalSeparationAndOrder](#diagonalseparationandorder)
- [change](#change)
- [filteredEntryProjection](#filteredentryprojection)
- [run](#run)
- [assertEquals](#assertequals)
- [See Also](#see-also)


## Usage

`LvcSpatialDiffGroupsIntegrationTest` is a pure in-memory suite for `LvcSpatialDiffGroups`: it feeds `PositionedChange` lists to `LvcSpatialDiffGroups.build` and inspects the resulting `Group` anchors and per-`Kind` entry projections. It is the first suite executed by `LvcIntegrationTestSuite.runAll()`, before the verifier and repository suites, and it needs no Minecraft world, temporary directory, or bootstrap. The class uses its own `run` and `assertEquals` helpers rather than `IntegrationTestSupport`, printing `[PASS]`/`[FAIL]` per case and throwing `AssertionError` on mismatch.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSpatialDiffGroupsIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/diff/LvcSpatialDiffGroupsIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcSpatialDiffGroupsIntegrationTest.java" <<FileLevel>> as file_LvcSpatialDiffGroupsIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSpatialDiffGroupsIntegrationTest {
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>LvcSpatialDiffGroupsIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>assertEquals()</b>" <<FunctionLevel>> as m_2
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>change()</b>" <<FunctionLevel>> as m_3
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>diagonalSeparationAndOrder()</b>" <<FunctionLevel>> as m_4
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>filteredEntryProjection()</b>" <<FunctionLevel>> as m_5
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>run()</b>" <<FunctionLevel>> as m_6
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_7
    component "LvcSpatialDiffGroupsIntegrationTest.java::<b>sixDirectionConnectivity()</b>" <<FunctionLevel>> as m_8
  }
}

cloud "allEntries()" as ext_4
cloud "build()" as ext_2
cloud "entries()" as ext_3
cloud "of()" as ext_1

m_4 --> ext_1
m_4 <--> m_3
m_4 --> ext_2
m_4 --> m_2
m_4 --> ext_3
m_5 --> ext_2
m_5 --> ext_1
m_5 --> m_2
m_5 --> ext_4
m_6 --> m_6
m_7 --> m_6
m_8 --> ext_1
m_8 --> ext_2
m_8 --> m_2
m_8 --> ext_3
@enduml
```

PlantUML sources: [light theme](LvcSpatialDiffGroupsIntegrationTest_decomposition_light.puml) · [dark theme](LvcSpatialDiffGroupsIntegrationTest_decomposition_dark.puml)

---

## LvcSpatialDiffGroupsIntegrationTest (Constructor)

### Signature
```java
private LvcSpatialDiffGroupsIntegrationTest()
```

### Description
Private no-op constructor that keeps this static suite non-instantiable.

### Parameters
None.

### Returns
`LvcSpatialDiffGroupsIntegrationTest` instance.

---

## runAll

### Signature
```java
public static void runAll()
```

### Description
Registers and runs the three diff-group scenarios through the private `run` helper, which prints `[PASS]` or `[FAIL]` and rethrows the first failure. The suite has no checked exceptions and no fixtures, so it can run before Minecraft initialization.

### Parameters
None.

### Returns
`void`

---

## sixDirectionConnectivity

### Signature
```java
private static void sixDirectionConnectivity()
```

### Description
Builds changes at a center position plus its east, west, above, below, north, and south neighbours, all with `Kind.BLOCKS_ADDED`, and adds one `Kind.INVENTORIES_CHANGED` entry at the center. `LvcSpatialDiffGroups.build` must produce exactly one group whose `entries(Kind.BLOCKS_ADDED)` contains all seven payloads, whose `entries(Kind.INVENTORIES_CHANGED)` is `["inventory"]`, and whose `entries(Kind.BLOCKS_REMOVED)` is empty, showing that face-adjacent positions merge and every category stays available even when unused.

### Parameters
None.

### Returns
`void`

---

## diagonalSeparationAndOrder

### Signature
```java
private static void diagonalSeparationAndOrder()
```

### Description
Builds four `Kind.BLOCKS_CHANGED` changes at `(10,0,0)`, `(10,0,1)`, `(2,2,2)`, and `(3,3,3)`. Only the two `(10,* ,0/1)` positions are face-adjacent, so three groups are expected, ordered by their lowest coordinate: `(2,2,2)`, then `(3,3,3)`, then `(10,0,0)`, whose group must hold both adjacent entries.

### Parameters
None.

### Returns
`void`

---

## change

### Signature
```java
private static PositionedChange<String> change(BlockPos position)
```

### Description
Creates a `PositionedChange<String>` with `Kind.BLOCKS_CHANGED` and `position.toShortString()` as the payload, keeping the diagonal-order fixture terse.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `BlockPos` | Position assigned to the synthetic block change. |

### Returns
`PositionedChange<String>`  -  a block-change entry at the given position.

---

## filteredEntryProjection

### Signature
```java
private static void filteredEntryProjection()
```

### Description
Places five changes with different `Kind` values at `BlockPos.ZERO` and takes the single resulting group. `allEntries(kind -> kind == Kind.BLOCKS_ADDED)` must return only `["added"]`, the changed filter must return `["changed block", "changed state"]`, and the unfiltered `allEntries()` must return `["inventory", "added", "removed", "changed block", "changed state"]`, so filtering projects subgroups without dropping or reordering the others.

### Parameters
None.

### Returns
`void`

---

## run

### Signature
```java
private static void run(String name, Runnable test)
```

### Description
Executes `test.run()`, printing `[PASS] ` followed by the case name. If the runnable throws anything, it prints `[FAIL] ` to `System.err` and rethrows the throwable so the suite aborts at the first failure.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Human-readable case label printed in the result line. |
| `test` | `Runnable` | Test body to execute. |

### Returns
`void`

---

## assertEquals

### Signature
```java
private static void assertEquals(Object expected, Object actual, String message)
```

### Description
Compares with `expected.equals(actual)` and throws `AssertionError(message + " expected <" + expected + "> but was <" + actual + ">")` when they differ. It is a local, non-null-safe variant of `IntegrationTestSupport.assertEquals` used to keep this suite framework-free.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `expected` | `Object` | Expected value; must not be `null`. |
| `actual` | `Object` | Actual value produced by the code under test. |
| `message` | `String` | Context prefixed to the failure message. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcSpatialDiffGroupsIntegrationTest_SDD.md](./LvcSpatialDiffGroupsIntegrationTest_SDD.md)
