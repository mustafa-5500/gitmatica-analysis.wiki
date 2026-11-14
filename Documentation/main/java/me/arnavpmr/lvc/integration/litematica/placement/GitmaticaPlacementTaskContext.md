# GitmaticaPlacementTaskContext

> **Software Detailed Documentation:** [GitmaticaPlacementTaskContext_SDD.md](./GitmaticaPlacementTaskContext_SDD.md)  
> **Source File:** [GitmaticaPlacementTaskContext.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/placement/GitmaticaPlacementTaskContext.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$worldSupplier](#gitmaticaworldsupplier)
- [gitmatica$chunkX](#gitmaticachunkx)
- [gitmatica$chunkZ](#gitmaticachunkz)
- [gitmatica$chunkPos](#gitmaticachunkpos)
- [See Also](#see-also)


## Usage

`GitmaticaPlacementTaskContext` exposes the target chunk and schematic-world supplier of Litematica's `PlacementManagerTask` to Gitmatica's placement rebuild mixin. The implementation is supplied by `MixinPlacementManagerTask`, which declares the interface on the task and returns its shadowed fields; Gitmatica code obtains it with a cast such as `(GitmaticaPlacementTaskContext) this` inside the rebuild mixin. No Gitmatica class implements the interface directly, and callers must only cast objects that are instances of the mixin-transformed task.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaPlacementTaskContext.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/placement/GitmaticaPlacementTaskContext.java
skinparam packageStyle rectangle

rectangle "GitmaticaPlacementTaskContext.java" <<FileLevel>> as file_GitmaticaPlacementTaskContext {
}

@enduml
```

PlantUML sources: [light theme](GitmaticaPlacementTaskContext_decomposition_light.puml) · [dark theme](GitmaticaPlacementTaskContext_decomposition_dark.puml)

---

## gitmatica$worldSupplier

### Signature
```java
Supplier<WorldSchematic> gitmatica$worldSupplier()
```

### Description
Returns the task's supplier for the `WorldSchematic` it rebuilds; callers invoke `get()` to reach the schematic world used for chunk replacement and render scheduling. The mixin returns the `@Shadow @Final` field directly, so this is the same supplier instance Litematica's task uses.

### Parameters
None.

### Returns
`Supplier<WorldSchematic>` - the task's schematic-world supplier, fixed at construction; the rebuild logic calls `get()` and dereferences the result directly, so the supplier is expected to return a live schematic world while the task runs.

---

## gitmatica$chunkX

### Signature
```java
int gitmatica$chunkX()
```

### Description
Returns the chunk X coordinate the task operates on, used by the rebuild logic for placement-part lookup, chunk replacement and stale-chunk cleanup.

### Parameters
None.

### Returns
`int` - chunk X in chunk coordinates, not block coordinates.

---

## gitmatica$chunkZ

### Signature
```java
int gitmatica$chunkZ()
```

### Description
Returns the chunk Z coordinate the task operates on, paired with `gitmatica$chunkX()` in every placement-manager call made by the rebuild logic.

### Parameters
None.

### Returns
`int` - chunk Z in chunk coordinates, not block coordinates.

---

## gitmatica$chunkPos

### Signature
```java
ChunkPos gitmatica$chunkPos()
```

### Description
Returns the task's stored `ChunkPos` for the target chunk, providing a single value for APIs that take a `ChunkPos` instead of two `int` coordinates.

### Parameters
None.

### Returns
`ChunkPos` - the task's chunk position; not null.

---

## See Also

- **Software Detailed Design:** [GitmaticaPlacementTaskContext_SDD.md](./GitmaticaPlacementTaskContext_SDD.md)
