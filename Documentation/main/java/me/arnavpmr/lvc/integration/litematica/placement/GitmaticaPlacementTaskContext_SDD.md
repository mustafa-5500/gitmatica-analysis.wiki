# GitmaticaPlacementTaskContext — Software Detailed Design

> **API Documentation:** [GitmaticaPlacementTaskContext.md](./GitmaticaPlacementTaskContext.md)  
> **Source File:** [GitmaticaPlacementTaskContext.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/placement/GitmaticaPlacementTaskContext.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$worldSupplier()`](#4-gitmaticaworldsupplier)
- [5. `gitmatica$chunkX()`](#5-gitmaticachunkx)
- [6. `gitmatica$chunkZ()`](#6-gitmaticachunkz)
- [7. `gitmatica$chunkPos()`](#7-gitmaticachunkpos)


## Usage

The interface is the hand-off between two mixins on Litematica's placement task: `MixinPlacementManagerTask` implements it on `PlacementManagerTask` and returns the shadowed fields, while `MixinPlacementManagerTaskRebuild` casts `this` to the interface in `gitmatica$task()` and reads the coordinates inside the `Runnable` returned by its `buildTask()` overwrite. All four values are `@Final` task fields captured at construction, so they are fixed for the task's lifetime and safely visible to whichever thread executes the rebuild; the interface itself adds no locking, scheduling, or thread handoff.

---

## 1. Overview

`PlacementManagerTask` keeps its `worldSupplier`, `chunkX`, `chunkZ` and `chunkPos` private and final. A single mixin (`MixinPlacementManagerTask`) can shadow them, but a second mixin class (`MixinPlacementManagerTaskRebuild`) cannot see another mixin's shadows. Rather than widening Litematica's fields or duplicating `@Shadow` declarations in both classes, Gitmatica declares this small interface, has the first mixin implement it, and lets the second mixin cast to it.

The `gitmatica$` prefix follows the project's mixin convention: it marks members added by Gitmatica and keeps them out of the way of Litematica's own method names. The interface is a read-only view - it declares no setters and no lifecycle - and it protects one invariant: a value obtained from an implementing task is never re-read from a mutable source, because every implementation returns a final field.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaPlacementTaskContext.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.placement;
```

```java
import java.util.function.Supplier;

import net.minecraft.world.level.ChunkPos;

import fi.dy.masa.litematica.world.WorldSchematic;
```

- Java (`Supplier`)  -  return type of the schematic-world accessor.
- Minecraft (`ChunkPos`)  -  chunk-position value returned by the last accessor.
- Litematica (`WorldSchematic`)  -  the schematic world type the task's supplier provides.

The imports mirror the four shadowed field types exactly; no Gitmatica class is imported because implementations live in the mixin package and are declared by the mixins themselves.

---

## 3. Class Declaration

```java
public interface GitmaticaPlacementTaskContext
{
```

A public, method-only interface with no fields and no default methods. It is public so mixins in `me.arnavpmr.lvc.mixin.placement` can implement it across packages; it declares no constructor and has no implementation of its own.

---

## 4. `gitmatica$worldSupplier()`

```java
Supplier<WorldSchematic> gitmatica$worldSupplier()
```

Implemented by `MixinPlacementManagerTask` as `return this.worldSupplier;`, where `worldSupplier` is an `@Shadow @Final private Supplier<WorldSchematic>`. Consumers call `.get()` once per rebuild to obtain the schematic world and then use it for chunk lookup, `replaceChunk`, entity spawning and render scheduling. The interface does not cache or wrap the supplier, so the returned object is identical to the one Litematica's task holds.

---

## 5. `gitmatica$chunkX()`

```java
int gitmatica$chunkX()
```

Implemented as `return this.chunkX;` over Litematica's `@Shadow @Final private int chunkX`. The rebuild overwrite uses it for `getPlacementPartsInChunk`, `markChunkForRebuild`, `unloadEntitiesByChunk`, `replaceChunk`, `gitmatica$removeRebuildTasksFor` and `scheduleChunkRenders`, always paired with `gitmatica$chunkZ()`.

---

## 6. `gitmatica$chunkZ()`

```java
int gitmatica$chunkZ()
```

Implemented as `return this.chunkZ;` over the shadowed final `chunkZ` field. It is the Z counterpart of `gitmatica$chunkX()` and is passed to the same placement-manager and schematic-world calls; no validation or conversion between block and chunk coordinates happens in the mixin or the interface.

---

## 7. `gitmatica$chunkPos()`

```java
ChunkPos gitmatica$chunkPos()
```

Implemented as `return this.chunkPos;` over the shadowed final `ChunkPos` field. It exposes the task's own `ChunkPos` object unchanged, letting consumers pass a single value where Litematica's API expects a `ChunkPos` rather than a coordinate pair; the interface guarantees only that the reference is the task's stored instance, not that it is immutable.
