# MixinPlacementManagerTask — Software Detailed Design

> **API Documentation:** [MixinPlacementManagerTask.md](./MixinPlacementManagerTask.md)  
> **Source File:** [MixinPlacementManagerTask.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `gitmatica$worldSupplier()`](#5-gitmaticaworldsupplier)
- [6. `gitmatica$chunkX()`](#6-gitmaticachunkx)
- [7. `gitmatica$chunkZ()`](#7-gitmaticachunkz)
- [8. `gitmatica$chunkPos()`](#8-gitmaticachunkpos)


## Usage

Mixin applies this class to Litematica's `PlacementManagerTask` at class load, so every task subclass — including `PlacementManagerTaskRebuild` — also carries the `GitmaticaPlacementTaskContext` interface. The accessors are called from the `Runnable` that the rebuild mixin's overwritten `buildTask()` returns, which the placement daemon executes off the render thread; each accessor reads a `final` field set when the task was constructed, so the reads need no synchronization. The class adds no lifecycle of its own.

---

## 1. Overview

Litematica schedules placement work through `PlacementManagerTask` instances: the base class stores the chunk coordinates (`chunkX`, `chunkZ`, `chunkPos`) and a `Supplier<WorldSchematic>` in private final fields, then hands a `Runnable` to the placement daemon. Gitmatica's `MixinPlacementManagerTaskRebuild` overwrites `buildTask()` on the `PlacementManagerTaskRebuild` subclass to add a placement-identity check around the chunk replacement, and that code needs exactly these four values.

Rather than duplicating four `@Shadow` declarations in the rebuild mixin, this mixin merges [`GitmaticaPlacementTaskContext`](../../integration/litematica/placement/GitmaticaPlacementTaskContext.md) into the base class and implements the interface's four accessors on top of the shadowed fields. The rebuild mixin then only needs `(GitmaticaPlacementTaskContext) this` to reach the task state, and any other Gitmatica code that holds a `PlacementManagerTask` can use the same interface without depending on Litematica's private field names.

The mixin stores nothing: each accessor returns the target's own field, so values cannot drift from what Litematica scheduled. Because `PlacementManagerTaskRebuild` extends `PlacementManagerTask`, the interface cast succeeds on the daemon thread that runs the rebuild, where the underlying fields are already immutable. The class declares no constructor and no non-shadow fields. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinPlacementManagerTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.placement;
```

```java
import java.util.function.Supplier;
import org.spongepowered.asm.mixin.Final;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.Shadow;

import net.minecraft.world.level.ChunkPos;

import fi.dy.masa.litematica.schematic.placement.PlacementManagerTask;
import fi.dy.masa.litematica.world.WorldSchematic;
import me.arnavpmr.lvc.integration.litematica.placement.GitmaticaPlacementTaskContext;
```

- `java.util.function.Supplier`  -  type of the shadowed world supplier and of the accessor's return value.
- Mixin runtime (`Final`, `Mixin`, `Shadow`)  -  target declaration and the three field aliases marked `@Final`.
- `ChunkPos`  -  type of the shadowed packed chunk position.
- Litematica (`PlacementManagerTask`, `WorldSchematic`)  -  the target base class and the schematic world type.
- Gitmatica [`GitmaticaPlacementTaskContext`](../../integration/litematica/placement/GitmaticaPlacementTaskContext.md)  -  the interface the mixin implements for its consumers.

---

## 3. Class Declaration

```java
@Mixin(PlacementManagerTask.class)
abstract class MixinPlacementManagerTask implements GitmaticaPlacementTaskContext
{
```

The `@Mixin` annotation names Litematica's placement task base class, and the `implements` clause is the actual product of the mixin: Mixin adds `GitmaticaPlacementTaskContext` to the target's interface list. The class is package-private and `abstract`; Gitmatica code interacts with the merged interface, never with this type.

---

## 4. Instance Fields

```java
@Shadow @Final private Supplier<WorldSchematic> worldSupplier;
@Shadow @Final private int chunkX;
@Shadow @Final private int chunkZ;
@Shadow @Final private ChunkPos chunkPos;
```

| Field | Type | Description |
|-------|------|-------------|
| `worldSupplier` | `Supplier<WorldSchematic>` | Alias to the target's final supplier of the schematic world. |
| `chunkX` | `int` | Alias to the target's final chunk x coordinate. |
| `chunkZ` | `int` | Alias to the target's final chunk z coordinate. |
| `chunkPos` | `ChunkPos` | Alias to the target's final packed chunk position. |

None of the four fields is initialized by the mixin. `@Shadow` makes each declaration a compile-time stand-in for a field of the same name in `PlacementManagerTask`, and `@Final` records that the target field is final so Mixin verifies the match and the accessors cannot be expected to write it.

---

## 5. `gitmatica$worldSupplier()`

```java
public Supplier<WorldSchematic> gitmatica$worldSupplier()
```

Returns the shadowed `worldSupplier` unchanged. The rebuild mixin calls `get()` on it once per task execution to obtain the `WorldSchematic` whose chunk is being rebuilt, and passes that same world to its unload, replace and render-scheduling steps so all work targets one world instance.

---

## 6. `gitmatica$chunkX()`

```java
public int gitmatica$chunkX()
```

Returns the shadowed `chunkX`. The rebuild mixin uses it for the chunk-loaded test, the `hasChunk`/`unloadChunk`/`loadChunk`/`replaceChunk` calls, the entity unload, and the placement-part lookup — always paired with `gitmatica$chunkZ()` from the same task.

---

## 7. `gitmatica$chunkZ()`

```java
public int gitmatica$chunkZ()
```

Returns the shadowed `chunkZ`, the z half of the chunk the task was created for. It is read alongside `gitmatica$chunkX()` so that every operation in one rebuild addresses the same chunk even if the task object is reused or examined later.

---

## 8. `gitmatica$chunkPos()`

```java
public ChunkPos gitmatica$chunkPos()
```

Returns the shadowed `chunkPos`. The rebuild mixin uses the object form when it constructs `new ChunkSchematic(schematicWorld, chunkPos)` and when it calls `WorldPlacingUtils.placeToProtoChunk(protoChunk, chunkPos, placement)`, which take a `ChunkPos` rather than two ints. The value is the same position as `gitmatica$chunkX()`/`gitmatica$chunkZ()`, held by the task as a single immutable object.
