# GitmaticaPlacementDaemon

> **Software Detailed Documentation:** [GitmaticaPlacementDaemon_SDD.md](./GitmaticaPlacementDaemon_SDD.md)  
> **Source File:** [GitmaticaPlacementDaemon.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/placement/GitmaticaPlacementDaemon.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$removeRebuildTasksFor](#gitmaticaremoverebuildtasksfor)
- [gitmatica$removeAllTasksFor](#gitmaticaremovealltasksfor)
- [See Also](#see-also)


## Usage

`GitmaticaPlacementDaemon` is the contract Gitmatica code uses to cancel Litematica placement-daemon tasks for one chunk column. It is obtained by casting `PlacementManagerDaemonHandler.INSTANCE`; the cast succeeds only after [`PlacementManagerDaemonAccess`](../../../mixin/access/PlacementManagerDaemonAccess.md), the `@Invoker` mixin on that handler, has been applied, and both methods run on the client thread that drives the daemon. Callers pass schematic-world chunk coordinates and must already have decided what the column should become: `MixinPlacementManagerTaskRebuild` calls `gitmatica$removeRebuildTasksFor` after publishing a rebuilt column and `gitmatica$removeAllTasksFor` when the column has no active placements left. Neither method validates its arguments or reports whether anything matched.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaPlacementDaemon.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/placement/GitmaticaPlacementDaemon.java
skinparam packageStyle rectangle

rectangle "GitmaticaPlacementDaemon.java" <<FileLevel>> as file_GitmaticaPlacementDaemon {
}

@enduml
```

PlantUML sources: [light theme](GitmaticaPlacementDaemon_decomposition_light.puml) · [dark theme](GitmaticaPlacementDaemon_decomposition_dark.puml)

---

## gitmatica$removeRebuildTasksFor

### Signature
```java
void gitmatica$removeRebuildTasksFor(int chunkX, int chunkZ);
```

### Description
Removes the rebuild tasks that the placement daemon has queued for the given chunk column, so a column that was just assembled and written into the schematic world is not rebuilt again. The body is supplied by `PlacementManagerDaemonAccess` as an `@Invoker` for Litematica's protected `removeRebuildTasksFor(int, int)`; `MixinPlacementManagerTaskRebuild` calls it after the chunk replacement and before `scheduleChunkRenders`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkX` | `int` | Chunk X coordinate of the column in the schematic world whose queued rebuild tasks are removed. |
| `chunkZ` | `int` | Chunk Z coordinate of the column in the schematic world whose queued rebuild tasks are removed. |

### Returns
`void`

---

## gitmatica$removeAllTasksFor

### Signature
```java
void gitmatica$removeAllTasksFor(int chunkX, int chunkZ);
```

### Description
Drops every placement-daemon task queued for the given chunk column, the broader sweep compared with the rebuild-only variant. `MixinPlacementManagerTaskRebuild` invokes it when a column no longer has any active placement, immediately before that column's entities and chunk are unloaded from the schematic world, so no queued task can rebuild a column that is being removed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkX` | `int` | Chunk X coordinate of the column in the schematic world whose queued tasks are removed. |
| `chunkZ` | `int` | Chunk Z coordinate of the column in the schematic world whose queued tasks are removed. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GitmaticaPlacementDaemon_SDD.md](./GitmaticaPlacementDaemon_SDD.md)
