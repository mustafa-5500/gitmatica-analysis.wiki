# MixinPlacementManagerTaskRebuild

> **Software Detailed Documentation:** [MixinPlacementManagerTaskRebuild_SDD.md](./MixinPlacementManagerTaskRebuild_SDD.md)  
> **Source File:** [MixinPlacementManagerTaskRebuild.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTaskRebuild.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [buildTask](#buildtask)
- [gitmatica$task](#gitmaticatask)
- [gitmatica$activePlacements](#gitmaticaactiveplacements)
- [gitmatica$unloadStaleChunk](#gitmaticaunloadstalechunk)
- [gitmatica$samePlacements](#gitmaticasameplacements)
- [See Also](#see-also)


## Usage

`MixinPlacementManagerTaskRebuild` replaces Litematica's `PlacementManagerTaskRebuild.buildTask()` with a rebuild operation that verifies placement identity before the schematic-world chunk is replaced. Litematica runs the returned `Runnable` from `PlacementManagerDaemonHandler` on the client thread; the delay between scheduling and execution is exactly what can make the original task publish a chunk built from placements that were removed or replaced in the meantime. Mixin applies this class at class load, so no Gitmatica code calls it directly. Two sibling mixins must be present for the body to work: `MixinPlacementManagerTask` gives the task instance the `GitmaticaPlacementTaskContext` members, and [`PlacementManagerDaemonAccess`](../access/PlacementManagerDaemonAccess.md) makes `PlacementManagerDaemonHandler.INSTANCE` implement `GitmaticaPlacementDaemon`.

---

## Decomposition Diagram

Function-level call decomposition for `MixinPlacementManagerTaskRebuild.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTaskRebuild.java
skinparam packageStyle rectangle

rectangle "MixinPlacementManagerTaskRebuild.java" <<FileLevel>> as file_MixinPlacementManagerTaskRebuild {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinPlacementManagerTaskRebuild {
    component "MixinPlacementManagerTaskRebuild.java::<b>activePlacements()</b>" <<FunctionLevel>> as m_1
    component "MixinPlacementManagerTaskRebuild.java::<b>buildTask()</b>" <<FunctionLevel>> as m_2
    component "MixinPlacementManagerTaskRebuild.java::<b>samePlacements()</b>" <<FunctionLevel>> as m_3
    component "MixinPlacementManagerTaskRebuild.java::<b>task()</b>" <<FunctionLevel>> as m_4
    component "MixinPlacementManagerTaskRebuild.java::<b>unloadStaleChunk()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "chunkPos()" as ext_9
cloud "chunkX()" as ext_1
cloud "chunkZ()" as ext_2
cloud "clear()" as ext_10
cloud "contains()" as ext_6
cloud "getInstance()" as ext_8
cloud "getPlacement()" as ext_3
cloud "isEnabled()" as ext_5
cloud "of()" as ext_4
cloud "worldSupplier()" as ext_7

m_1 <--> m_4
m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
m_1 --> ext_4
m_1 --> ext_5
m_1 --> ext_6
m_2 <--> m_4
m_2 --> ext_7
m_2 --> ext_8
m_2 <--> m_1
m_2 --> m_5
m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_9
m_2 <--> m_3
m_2 --> ext_10
m_5 <--> m_4
m_5 --> ext_1
m_5 --> ext_2
@enduml
```

PlantUML sources: [light theme](MixinPlacementManagerTaskRebuild_decomposition_light.puml) · [dark theme](MixinPlacementManagerTaskRebuild_decomposition_dark.puml)

---

## buildTask

### Signature
```java
@Overwrite
protected Runnable buildTask()
```

### Description
Returns the deferred rebuild operation. When it runs, it resolves the schematic world through the task context and the client level from `Minecraft`; a missing client level clears every daemon task. When no enabled placement still touches the chunk it unloads that chunk, and when `Configs.Generic.LOAD_ENTIRE_SCHEMATICS` is set or the client chunk is loaded it unloads and reloads the schematic chunk. It then assembles a `ProtoChunkSchematic` with `WorldPlacingUtils.placeToProtoChunk` for each active placement, re-reads the active set, and replaces the chunk only if the set is unchanged; otherwise it clears the proto chunk and either unloads the chunk or calls `markChunkForRebuild`.

### Parameters
None.

### Returns
`Runnable`  -  the rebuild operation handed to the placement daemon; it mutates schematic-world chunks and must only run on the client thread.

---

## gitmatica$task

### Signature
```java
@Unique
private GitmaticaPlacementTaskContext gitmatica$task()
```

### Description
Views the mixin instance as its Gitmatica extension interface. It is a plain cast to `GitmaticaPlacementTaskContext`, which `MixinPlacementManagerTask` adds to the `PlacementManagerTask` class this task extends, and gives the rest of the mixin typed access to the world supplier and chunk coordinates.

### Parameters
None.

### Returns
`GitmaticaPlacementTaskContext`  -  this task; never `null`, but a missing sibling mixin would make the cast throw `ClassCastException`.

---

## gitmatica$activePlacements

### Signature
```java
@Unique
private List<SchematicPlacement> gitmatica$activePlacements(
        SchematicPlacementManager manager)
```

### Description
Collects the distinct placements whose placement parts intersect the task's chunk via `manager.getPlacementPartsInChunk`, then keeps only those that are still `isEnabled()` and still present in `manager.getAllSchematicsPlacements()`. This is the identity set the rebuild compares against `gitmatica$samePlacements` before publishing the chunk.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manager` | `SchematicPlacementManager` | Placement manager to query; non-null, supplied by the caller from `DataManager`. |

### Returns
`List<SchematicPlacement>`  -  `List.of()` when no placement part touches the chunk, otherwise a mutable `ArrayList` in the iteration order of the placement parts.

---

## gitmatica$unloadStaleChunk

### Signature
```java
@Unique
private void gitmatica$unloadStaleChunk(WorldSchematic schematicWorld)
```

### Description
Drops every daemon task for the chunk through `GitmaticaPlacementDaemon.gitmatica$removeAllTasksFor`, then unloads the chunk's entities and the chunk itself from the schematic world. It leaves the chunk absent so a rebuild for a deleted or disabled placement cannot leave stale geometry rendered.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematicWorld` | `WorldSchematic` | Schematic world whose chunk is being retired; non-null, resolved from the task context. |

### Returns
`void`

---

## gitmatica$samePlacements

### Signature
```java
@Unique
private boolean gitmatica$samePlacements(
        Collection<SchematicPlacement> expected,
        Collection<SchematicPlacement> current)
```

### Description
Compares two placement collections as sets: equal sizes plus mutual `containsAll` in both directions. Order and duplicates are ignored, so a rebuild that merely reorders placement parts is still published.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `expected` | `Collection<SchematicPlacement>` | Placements the proto chunk was assembled from. |
| `current` | `Collection<SchematicPlacement>` | Placements that are active just before publication. |

### Returns
`boolean`  -  `true` when both collections contain exactly the same placement instances.

---

## See Also

- **Software Detailed Design:** [MixinPlacementManagerTaskRebuild_SDD.md](./MixinPlacementManagerTaskRebuild_SDD.md)
