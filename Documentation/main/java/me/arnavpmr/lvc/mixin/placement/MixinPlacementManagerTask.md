# MixinPlacementManagerTask

> **Software Detailed Documentation:** [MixinPlacementManagerTask_SDD.md](./MixinPlacementManagerTask_SDD.md)  
> **Source File:** [MixinPlacementManagerTask.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [gitmatica$worldSupplier](#gitmaticaworldsupplier)
- [gitmatica$chunkX](#gitmaticachunkx)
- [gitmatica$chunkZ](#gitmaticachunkz)
- [gitmatica$chunkPos](#gitmaticachunkpos)
- [See Also](#see-also)


## Usage

`MixinPlacementManagerTask` exposes the private state of Litematica's `PlacementManagerTask` to Gitmatica through the [`GitmaticaPlacementTaskContext`](../../integration/litematica/placement/GitmaticaPlacementTaskContext.md) interface. Mixin merges the interface implementation into the task class, so code that needs the schematic world supplier or the chunk coordinates of the task being run can cast the task to the interface and call `gitmatica$worldSupplier()`, `gitmatica$chunkX()`, `gitmatica$chunkZ()` or `gitmatica$chunkPos()` instead of declaring its own `@Shadow` fields. Its main consumer is the rebuild task overwritten by `MixinPlacementManagerTaskRebuild`; the accessors only read final fields and add no state.

---

## Decomposition Diagram

Function-level call decomposition for `MixinPlacementManagerTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTask.java
skinparam packageStyle rectangle

rectangle "MixinPlacementManagerTask.java" <<FileLevel>> as file_MixinPlacementManagerTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinPlacementManagerTask {
    component "MixinPlacementManagerTask.java::<b>chunkPos()</b>" <<FunctionLevel>> as m_1
    component "MixinPlacementManagerTask.java::<b>chunkX()</b>" <<FunctionLevel>> as m_2
    component "MixinPlacementManagerTask.java::<b>chunkZ()</b>" <<FunctionLevel>> as m_3
    component "MixinPlacementManagerTask.java::<b>worldSupplier()</b>" <<FunctionLevel>> as m_4
  }
}

@enduml
```

PlantUML sources: [light theme](MixinPlacementManagerTask_decomposition_light.puml) · [dark theme](MixinPlacementManagerTask_decomposition_dark.puml)

---

## Fields

- `worldSupplier` (`Supplier<WorldSchematic>`)  -  Shadow of Litematica's private final field holding the supplier of the schematic world the task rebuilds, as supplied when the task was created.
- `chunkX` (`int`)  -  Shadow of the task's chunk x coordinate.
- `chunkZ` (`int`)  -  Shadow of the task's chunk z coordinate.
- `chunkPos` (`ChunkPos`)  -  Shadow of the task's `ChunkPos`, the packed form of `chunkX`/`chunkZ`.

---

## gitmatica$worldSupplier

### Signature
```java
public Supplier<WorldSchematic> gitmatica$worldSupplier()
```

### Description
Returns the shadowed `worldSupplier` field, giving Gitmatica the same `Supplier<WorldSchematic>` the task uses. The rebuild mixin calls `get()` on the returned supplier to obtain the schematic world it is about to modify.

### Parameters
None.

### Returns
`Supplier<WorldSchematic>`  -  the task's own world supplier.

---

## gitmatica$chunkX

### Signature
```java
public int gitmatica$chunkX()
```

### Description
Returns the shadowed `chunkX` field: the x coordinate of the chunk the task will rebuild.

### Parameters
None.

### Returns
`int`  -  the task's chunk x coordinate.

---

## gitmatica$chunkZ

### Signature
```java
public int gitmatica$chunkZ()
```

### Description
Returns the shadowed `chunkZ` field: the z coordinate of the chunk the task will rebuild.

### Parameters
None.

### Returns
`int`  -  the task's chunk z coordinate.

---

## gitmatica$chunkPos

### Signature
```java
public ChunkPos gitmatica$chunkPos()
```

### Description
Returns the shadowed `chunkPos` field, used where an API wants a `ChunkPos` rather than separate coordinates — for example when assembling the task's chunk into a `ChunkSchematic`.

### Parameters
None.

### Returns
`ChunkPos`  -  the task's packed chunk position.

---

## See Also

- **Software Detailed Design:** [MixinPlacementManagerTask_SDD.md](./MixinPlacementManagerTask_SDD.md)
