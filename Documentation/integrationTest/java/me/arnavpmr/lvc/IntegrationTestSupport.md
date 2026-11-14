# IntegrationTestSupport

> **Software Detailed Documentation:** [IntegrationTestSupport_SDD.md](./IntegrationTestSupport_SDD.md)  
> **Source File:** [IntegrationTestSupport.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/IntegrationTestSupport.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [IntegrationTestSupport (Constructor)](#integrationtestsupport-constructor)
- [run](#run)
- [assertFileContains](#assertfilecontains)
- [assertEquals](#assertequals)
- [assertNotNull](#assertnotnull)
- [assertTrue](#asserttrue)
- [See Also](#see-also)


## Usage

`IntegrationTestSupport` is the shared test harness of the `integrationTest` source set: the Gradle `integrationTest` task is a plain `JavaExec` with no test framework, so the suites in `me.arnavpmr.lvc` register their cases through `run(String, ThrowingRunnable)` and check results with the four `assert*` helpers declared here. It is package-private, stateless and never instantiated; a case that throws is reported as `[FAIL] <name>` with a stack trace and rethrown, which makes the `JavaExec` task fail on the first broken check. The nested `ThrowingRunnable` interface exists only to let case method references declare `throws Exception`. The two suites declared in other packages (`LvcSpatialDiffGroupsIntegrationTest` and `LvcVerifierHiddenMismatchIntegrationTest`) keep private local helpers instead and do not use this class.

---

## Decomposition Diagram

Function-level call decomposition for `IntegrationTestSupport.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/IntegrationTestSupport.java
skinparam packageStyle rectangle

rectangle "IntegrationTestSupport.java" <<FileLevel>> as file_IntegrationTestSupport {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_IntegrationTestSupport {
    component "IntegrationTestSupport.java::<b>IntegrationTestSupport()</b>" <<FunctionLevel>> as m_1
    component "IntegrationTestSupport.java::<b>assertEquals()</b>" <<FunctionLevel>> as m_2
    component "IntegrationTestSupport.java::<b>assertFileContains()</b>" <<FunctionLevel>> as m_3
    component "IntegrationTestSupport.java::<b>assertNotNull()</b>" <<FunctionLevel>> as m_4
    component "IntegrationTestSupport.java::<b>assertTrue()</b>" <<FunctionLevel>> as m_5
    component "IntegrationTestSupport.java::<b>run()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "contains()" as ext_3
cloud "exists()" as ext_1
cloud "readString()" as ext_2

m_3 --> m_5
m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_6 --> m_6
@enduml
```

PlantUML sources: [light theme](IntegrationTestSupport_decomposition_light.puml) · [dark theme](IntegrationTestSupport_decomposition_dark.puml)

---

## IntegrationTestSupport (Constructor)

### Signature
```java
private IntegrationTestSupport()
```

### Description
Private no-op constructor; the class is a static utility namespace and is never instantiated.

### Parameters
None.

### Returns
`IntegrationTestSupport` instance.

---

## run

### Signature
```java
static void run(String name, ThrowingRunnable test) throws Exception
```

### Description
Runs one named case, printing `[PASS] <name>` to `System.out` on success. On any `Throwable` it prints `[FAIL] <name>` and the stack trace to `System.err`, then rethrows the original exception when it is an `Exception` and wraps any `Error` (including `AssertionError`) in a `RuntimeException`, so failures always terminate the run.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Human-readable case name printed with the pass/fail marker. |
| `test` | `IntegrationTestSupport.ThrowingRunnable` | The case body, usually a method reference; may throw checked exceptions. |

### Returns
`void`

---

## assertFileContains

### Signature
```java
static void assertFileContains(Path file, String expected) throws Exception
```

### Description
Asserts that `file` exists and that its full text content contains `expected` as a substring. A missing file fails before any read with the path in the message; the read itself uses `Files.readString` with the platform default charset and may propagate `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `file` | `Path` | Regular file expected to exist and to contain the text. |
| `expected` | `String` | Literal substring searched for in the file content. |

### Returns
`void`

---

## assertEquals

### Signature
```java
static void assertEquals(Object expected, Object actual, String message)
```

### Description
Compares expected and actual with `Objects.equals` and throws `AssertionError` otherwise, appending `" expected <...> but was <...>"` to the supplied message so the mismatch is readable. Both values are boxed, so primitive results should be passed boxed or via `Integer.valueOf`-style calls.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `expected` | `Object` | Reference value the case requires. |
| `actual` | `Object` | Value produced by the code under test; may be `null`. |
| `message` | `String` | Context prepended to the failure text. |

### Returns
`void`

---

## assertNotNull

### Signature
```java
static void assertNotNull(Object actual, String message)
```

### Description
Throws `AssertionError(message)` when `actual` is `null`; otherwise returns silently. It is used for lookups that must have produced a value.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `actual` | `Object` | Value that must be non-null. |
| `message` | `String` | Failure text used verbatim. |

### Returns
`void`

---

## assertTrue

### Signature
```java
static void assertTrue(boolean condition, String message)
```

### Description
Throws `AssertionError(message)` when `condition` is false; otherwise returns silently. It is the general-purpose check used for existence, containment and policy predicates.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `condition` | `boolean` | Predicate that must hold. |
| `message` | `String` | Failure text used verbatim. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [IntegrationTestSupport_SDD.md](./IntegrationTestSupport_SDD.md)
