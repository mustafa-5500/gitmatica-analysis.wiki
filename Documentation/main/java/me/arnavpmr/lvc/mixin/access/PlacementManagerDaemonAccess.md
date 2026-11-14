# PlacementManagerDaemonAccess

> **Software Detailed Documentation:** [PlacementManagerDaemonAccess_SDD.md](./PlacementManagerDaemonAccess_SDD.md)  
> **Source File:** [PlacementManagerDaemonAccess.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/access/PlacementManagerDaemonAccess.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$removeRebuildTasksFor](#gitmaticaremoverebuildtasksfor)
- [gitmatica$removeAllTasksFor](#gitmaticaremovealltasksfor)
- [See Also](#see-also)


## Usage

`PlacementManagerDaemonAccess` is a mixin accessor interface that makes Litematica's `PlacementManagerDaemonHandler` expose two task-removal methods Gitmatica needs. The interface extends [`GitmaticaPlacementDaemon`](../../integration/litematica/placement/GitmaticaPlacementDaemon.md), so once the mixin is applied `PlacementManagerDaemonHandler.INSTANCE` can be cast to `GitmaticaPlacementDaemon` and the methods called as ordinary interface calls; each `@Invoker` supplies the body that invokes the corresponding `protected` Litematica method. It is listed under `client` in `gitmatica.mixins.json`, so the accessor must be applied before any call site casts the handler.

---

## Decomposition Diagram

Function-level call decomposition for `PlacementManagerDaemonAccess.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/access/PlacementManagerDaemonAccess.java
skinparam packageStyle rectangle

rectangle "PlacementManagerDaemonAccess.java" <<FileLevel>> as file_PlacementManagerDaemonAccess {
}

@enduml
```

PlantUML sources: [light theme](PlacementManagerDaemonAccess_decomposition_light.puml) · [dark theme](PlacementManagerDaemonAccess_decomposition_dark.puml)

---

## gitmatica$removeRebuildTasksFor

### Signature
```java
@Invoker("removeRebuildTasksFor")
void gitmatica$removeRebuildTasksFor(int chunkX, int chunkZ);
```

### Description
Invoker for `PlacementManagerDaemonHandler.removeRebuildTasksFor(int, int)`, which is `protected` in Litematica and therefore not reachable from Gitmatica code through a normal typed reference. `MixinPlacementManagerTaskRebuild` calls it after a rebuilt chunk has been written to the schematic world, so the daemon does not rebuild the same column again. The method is also the `@Override` implementation of the inherited `GitmaticaPlacementDaemon` contract.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkX` | `int` | Chunk X coordinate of the column whose queued rebuild tasks are removed. |
| `chunkZ` | `int` | Chunk Z coordinate of the column whose queued rebuild tasks are removed. |

### Returns
`void`

---

## gitmatica$removeAllTasksFor

### Signature
```java
@Invoker("removeAllTasksFor")
void gitmatica$removeAllTasksFor(int chunkX, int chunkZ);
```

### Description
Invoker for `PlacementManagerDaemonHandler.removeAllTasksFor(int, int)`, Litematica's broader per-column removal, which is likewise `protected`. `MixinPlacementManagerTaskRebuild` calls it when it unloads a chunk that no active placement covers, before the chunk is removed from the schematic world, so the daemon keeps no queued work for a column that no longer exists. Like the rebuild variant it is the `@Override` implementation of the inherited interface method.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkX` | `int` | Chunk X coordinate of the column whose queued tasks are removed. |
| `chunkZ` | `int` | Chunk Z coordinate of the column whose queued tasks are removed. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [PlacementManagerDaemonAccess_SDD.md](./PlacementManagerDaemonAccess_SDD.md)
