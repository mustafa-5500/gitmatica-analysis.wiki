# LvcTaskEpochAssertions

> **Software Detailed Documentation:** [LvcTaskEpochAssertions_SDD.md](./LvcTaskEpochAssertions_SDD.md)  
> **Source File:** [LvcTaskEpochAssertions.java](../../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/task/LvcTaskEpochAssertions.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcTaskEpochAssertions (Constructor)](#lvctaskepochassertions-constructor)
- [assertWorldUnloadInvalidatesPreviousEpoch](#assertworldunloadinvalidatespreviousepoch)
- [assertSpecializedTasksAreWorldBound](#assertspecializedtasksareworldbound)
- [assertWorldBound](#assertworldbound)
- [See Also](#see-also)


## Usage

`LvcTaskEpochAssertions` holds the shared world-unload fencing assertions: a `LvcTaskEpoch` captured before a world unload must stop being current, and any `ICompletionListener` it guarded must then suppress both `onTaskCompleted` and `onTaskAborted`. It also checks that the specialized Gitmatica task classes still implement the world-bound task interface that `LvcTaskRegistry` uses to remove tasks on unload. The class is `public` rather than package-private, because its caller, `LvcTaskRegistryIntegrationTest`, lives in `me.arnavpmr.lvc` rather than in `me.arnavpmr.lvc.task`. It is stateless and never instantiated, and it must not run while another case holds a registry operation, because the epoch assertion calls `abortActiveOperationForWorldUnload()` and therefore advances the process-wide task epoch.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskEpochAssertions.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/task/LvcTaskEpochAssertions.java
skinparam packageStyle rectangle

rectangle "LvcTaskEpochAssertions.java" <<FileLevel>> as file_LvcTaskEpochAssertions {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTaskEpochAssertions {
    component "LvcTaskEpochAssertions.java::<b>ICompletionListener()</b>" <<FunctionLevel>> as m_1
    component "LvcTaskEpochAssertions.java::<b>LvcTaskEpochAssertions()</b>" <<FunctionLevel>> as m_2
    component "LvcTaskEpochAssertions.java::<b>assertSpecializedTasksAreWorldBound()</b>" <<FunctionLevel>> as m_3
    component "LvcTaskEpochAssertions.java::<b>assertWorldBound()</b>" <<FunctionLevel>> as m_4
    component "LvcTaskEpochAssertions.java::<b>assertWorldUnloadInvalidatesPreviousEpoch()</b>" <<FunctionLevel>> as m_5
    component "LvcTaskEpochAssertions.java::<b>onTaskAborted()</b>" <<FunctionLevel>> as m_6
    component "LvcTaskEpochAssertions.java::<b>onTaskCompleted()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "abortActiveOperationForWorldUnload()" as ext_3
cloud "capture()" as ext_1
cloud "guard()" as ext_2
cloud "isCurrent()" as ext_4

m_1 --> m_7
m_1 --> m_6
m_3 --> m_4
m_5 --> ext_1
m_5 --> ext_2
m_5 --> m_1
m_5 --> m_7
m_5 --> m_6
m_5 --> ext_3
m_5 --> ext_4
@enduml
```

PlantUML sources: [light theme](LvcTaskEpochAssertions_decomposition_light.puml) · [dark theme](LvcTaskEpochAssertions_decomposition_dark.puml)

---

## LvcTaskEpochAssertions (Constructor)

### Signature
```java
private LvcTaskEpochAssertions()
```

### Description
Private no-op constructor; the class is a static assertion namespace and is never instantiated.

### Parameters
None.

### Returns
`LvcTaskEpochAssertions` instance.

---

## assertWorldUnloadInvalidatesPreviousEpoch

### Signature
```java
public static void assertWorldUnloadInvalidatesPreviousEpoch()
```

### Description
Captures the current `LvcTaskEpoch`, wraps a counting `ICompletionListener` with `LvcTaskEpoch.guard`, and calls `LvcTaskRegistry.abortActiveOperationForWorldUnload()` to bump the epoch. It throws `AssertionError` if the captured epoch is still current, and then fires `onTaskCompleted()` and `onTaskAborted()` on the guarded listener and asserts the callback count stayed `0`.

### Parameters
None.

### Returns
`void`

---

## assertSpecializedTasksAreWorldBound

### Signature
```java
public static void assertSpecializedTasksAreWorldBound()
```

### Description
Calls `assertWorldBound` for `LvcSparseCommandPasteTask.class` and `LvcAuthoritativeClientSyncTask.class`, the two specialized Gitmatica tasks that run inside the Litematica task schedulers. Both are expected to be assignable to `LvcWorldTask` so a world unload can remove them.

### Parameters
None.

### Returns
`void`

---

## assertWorldBound

### Signature
```java
private static void assertWorldBound(Class<?> taskClass)
```

### Description
Throws `AssertionError` with the message `<SimpleName> must participate in world unload fencing` unless `LvcWorldTask.class.isAssignableFrom(taskClass)` holds.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `taskClass` | `Class<?>` | Task class to check; must be non-null, normally a class literal from the same package. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcTaskEpochAssertions_SDD.md](./LvcTaskEpochAssertions_SDD.md)
