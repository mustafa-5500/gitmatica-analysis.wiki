# LvcTaskScheduling

> **Software Detailed Documentation:** [LvcTaskScheduling_SDD.md](./LvcTaskScheduling_SDD.md)  
> **Source File:** [LvcTaskScheduling.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcTaskScheduling.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcTaskScheduling (Constructor)](#lvctaskscheduling-constructor)
- [scheduleForWorld](#scheduleforworld)
- [scheduleClient](#scheduleclient)
- [See Also](#see-also)


## Usage

`LvcTaskScheduling` is the shared entry point that queues a Litematica `ITask` on the scheduler for the side that will run it: `scheduleForWorld` selects the integrated-server scheduler when the supplied `Level` is a `ServerLevel` and the client scheduler otherwise, while `scheduleClient` always uses the client scheduler. GUI workflows and task-chaining code (`LvcOperationCoordinator.scheduleStarted`, `LvcCheckoutWorkflow`, `LvcProjectRecoveryWorkflow`, `LvcAuthoritativeScanSync`, and others) call one of the two methods once per task, after `LvcTaskRegistry` has granted an `LvcOperationHandle`. The class is stateless and never instantiated, and it neither inspects nor acquires the operation lock, so the caller must already own the handle and must not hand the same task to a scheduler twice.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskScheduling.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcTaskScheduling.java
skinparam packageStyle rectangle

rectangle "LvcTaskScheduling.java" <<FileLevel>> as file_LvcTaskScheduling {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTaskScheduling {
    component "LvcTaskScheduling.java::<b>LvcTaskScheduling()</b>" <<FunctionLevel>> as m_1
    component "LvcTaskScheduling.java::<b>scheduleClient()</b>" <<FunctionLevel>> as m_2
    component "LvcTaskScheduling.java::<b>scheduleForWorld()</b>" <<FunctionLevel>> as m_3
  }
}

@enduml
```

PlantUML sources: [light theme](LvcTaskScheduling_decomposition_light.puml) · [dark theme](LvcTaskScheduling_decomposition_dark.puml)

---

## LvcTaskScheduling (Constructor)

### Signature
```java
private LvcTaskScheduling()
```

### Description
Private no-op constructor that keeps this static helper class non-instantiable.

### Parameters
None.

### Returns
`LvcTaskScheduling` instance.

---

## scheduleForWorld

### Signature
```java
public static void scheduleForWorld(Level world, ITask task)
```

### Description
Chooses `TaskScheduler.getInstanceServer()` when `world instanceof ServerLevel` and `TaskScheduler.getInstanceClient()` otherwise, then calls `scheduler.scheduleTask(task, 1)` on the chosen instance. The `1` is Litematica's execution interval in ticks, so the scheduler calls `init()` at the end of its next pass and then offers `execute(...)` a slice of every tick while the task reports work to do. Because the selection is a plain `instanceof` test, a `null` world falls through to the client scheduler instead of raising an error; the task is not validated here, and a `null` task fails inside the scheduler when it creates the timer.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | World the task will operate on. A `ServerLevel` (for example the integrated-server world returned by `LvcWorldAccess.resolveSemanticRestoreWorld` for world-mutating flows) selects the server scheduler; any other `Level`, including `null`, selects the client scheduler. |
| `task` | `ITask` | Litematica task to queue; must be non-null and not already scheduled, because ownership passes to the chosen scheduler. |

### Returns
`void`

---

## scheduleClient

### Signature
```java
public static void scheduleClient(ITask task)
```

### Description
Queues `task` on `TaskScheduler.getInstanceClient()` with `scheduleTask(task, 1)`, the same one-tick interval as `scheduleForWorld`. It is used for tasks that must stay on the client tick thread even when they act on a remote server, such as export, remote apply/paste, and the remote checkout preflight scan.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `task` | `ITask` | Litematica task to queue on the client scheduler; must be non-null and not already scheduled. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcTaskScheduling_SDD.md](./LvcTaskScheduling_SDD.md)
