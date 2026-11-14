# GitmaticaVerifierStartGuard

> **Software Detailed Documentation:** [GitmaticaVerifierStartGuard_SDD.md](./GitmaticaVerifierStartGuard_SDD.md)  
> **Source File:** [GitmaticaVerifierStartGuard.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifierStartGuard.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GitmaticaVerifierStartGuard (Constructor)](#gitmaticaverifierstartguard-constructor)
- [isDirectStart](#isdirectstart)
- [runDirectly](#rundirectly)
- [See Also](#see-also)


## Usage

`GitmaticaVerifierStartGuard` is a thread-local re-entrancy flag that lets Gitmatica start a Litematica schematic verifier without its own start-interception mixin handling that call a second time. An internal start wraps `SchematicVerifier.startVerification` in `runDirectly`; the `startVerification` injection in `MixinSchematicVerifier` checks `isDirectStart` at its head and returns without cancelling when the flag is set, so Litematica's original method runs. An unguarded, user-initiated start takes the other path: the same injection calls the `startIfGitmatica` method on [`LvcVerifierStartWorkflow`](../../../gui/LvcVerifierStartWorkflow.md) and cancels the original call when Gitmatica handles it. The flag is per-thread, so the guarded call and the injection must execute on the same client thread; the callers are `LvcVerifierStartWorkflow` and [`LvcTrackingOverlayService`](../../../overlay/LvcTrackingOverlayService.md), and the class is never instantiated.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaVerifierStartGuard.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifierStartGuard.java
skinparam packageStyle rectangle

rectangle "GitmaticaVerifierStartGuard.java" <<FileLevel>> as file_GitmaticaVerifierStartGuard {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaVerifierStartGuard {
    component "GitmaticaVerifierStartGuard.java::<b>GitmaticaVerifierStartGuard()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaVerifierStartGuard.java::<b>isDirectStart()</b>" <<FunctionLevel>> as m_2
    component "GitmaticaVerifierStartGuard.java::<b>runDirectly()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "remove()" as ext_2
cloud "run()" as ext_1

m_3 --> ext_1
m_3 --> ext_2
@enduml
```

PlantUML sources: [light theme](GitmaticaVerifierStartGuard_decomposition_light.puml) · [dark theme](GitmaticaVerifierStartGuard_decomposition_dark.puml)

---

## Fields

- `DIRECT_START` (`ThreadLocal<Boolean>`)  -  Per-thread guard value, initialized to `false` for every thread with `ThreadLocal.withInitial(() -> false)`; written only by `runDirectly` and read by `isDirectStart`.

---

## GitmaticaVerifierStartGuard (Constructor)

### Signature
```java
private GitmaticaVerifierStartGuard()
```

### Description
Private no-op constructor that keeps the guard non-instantiable; all state lives in the static `DIRECT_START` thread-local.

### Parameters
None.

### Returns
`GitmaticaVerifierStartGuard` instance.

---

## isDirectStart

### Signature
```java
public static boolean isDirectStart()
```

### Description
Reads the calling thread's guard value, initializing it to `false` on first access. It returns `false` when no `runDirectly` frame is active on the thread, including after an inner frame has unwound; the verifier-start injection uses it to decide whether Litematica's own start should proceed unchanged.

### Parameters
None.

### Returns
`boolean`  -  `true` while the current thread is inside one or more `runDirectly` calls, otherwise `false`.

---

## runDirectly

### Signature
```java
public static void runDirectly(Runnable action)
```

### Description
Marks the calling thread as an internal start, runs `action` synchronously, and restores the previous guard state in a `finally` block: when the flag was already set it stays set, so a nested guarded call leaves the outer frame active, and when it was clear the thread-local entry is removed so `isDirectStart` falls back to its initial `false`. Restoration happens even if `action` throws, which prevents a failed verifier start from leaving the guard stuck.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `Runnable` | Non-null action that performs the verifier start; it runs on the calling thread and any exception propagates to the caller after the guard is restored. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GitmaticaVerifierStartGuard_SDD.md](./GitmaticaVerifierStartGuard_SDD.md)
