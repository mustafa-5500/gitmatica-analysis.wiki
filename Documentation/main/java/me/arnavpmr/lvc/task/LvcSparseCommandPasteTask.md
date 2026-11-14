# LvcSparseCommandPasteTask

> **Software Detailed Documentation:** [LvcSparseCommandPasteTask_SDD.md](./LvcSparseCommandPasteTask_SDD.md)  
> **Source File:** [LvcSparseCommandPasteTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSparseCommandPasteTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSparseCommandPasteTask (Constructor)](#lvcsparsecommandpastetask-constructor)
- [shouldRemove](#shouldremove)
- [setCompletionListener](#setcompletionlistener)
- [pasteBlock](#pasteblock)
- [shouldSetBlock](#shouldsetblock)
- [generateStrips](#generatestrips)
- [getBlockStripLength](#getblockstriplength)
- [See Also](#see-also)


## Usage

`LvcSparseCommandPasteTask` is a package-private specialisation of Litematica's `TaskPasteSchematicPerChunkCommand` used by Gitmatica's remote-apply path: `LvcRemoteServerApplyTask.scheduleCommandPaste` is the only production caller, and it builds the task for the temporary `SchematicPlacement` it has just written and registered, disables the completion message, installs a completion listener, and schedules it on `TaskScheduler.getInstanceClient()` with `Configs.Generic.COMMAND_TASK_INTERVAL`. The task adds two behaviours to the Litematica implementation: every structure-void cell is filtered out of the per-block checks, the strip work array, and the actual paste call, and the task is bound to the world epoch captured at construction so a paste that outlives its world stops and stops calling its listener. Because the class is package-private and all of its overrides are inherited hooks, callers never reference it by type; they only receive it as the scheduled `ITask`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSparseCommandPasteTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSparseCommandPasteTask.java
skinparam packageStyle rectangle

rectangle "LvcSparseCommandPasteTask.java" <<FileLevel>> as file_LvcSparseCommandPasteTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSparseCommandPasteTask {
    component "LvcSparseCommandPasteTask.java::<b>generateStrips()</b>" <<FunctionLevel>> as m_1
    component "LvcSparseCommandPasteTask.java::<b>getBlockStripLength()</b>" <<FunctionLevel>> as m_2
    component "LvcSparseCommandPasteTask.java::<b>pasteBlock()</b>" <<FunctionLevel>> as m_3
    component "LvcSparseCommandPasteTask.java::<b>setCompletionListener()</b>" <<FunctionLevel>> as m_4
    component "LvcSparseCommandPasteTask.java::<b>shouldRemove()</b>" <<FunctionLevel>> as m_5
    component "LvcSparseCommandPasteTask.java::<b>shouldSetBlock()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "guard()" as ext_1
cloud "isCurrent()" as ext_2

m_1 <--> m_2
m_3 --> m_3
m_4 --> m_4
m_4 --> ext_1
m_5 --> ext_2
m_5 <--> m_5
m_6 <--> m_6
@enduml
```

PlantUML sources: [light theme](LvcSparseCommandPasteTask_decomposition_light.puml) · [dark theme](LvcSparseCommandPasteTask_decomposition_dark.puml)

---

## Fields

- `taskEpoch` (`LvcTaskEpoch`)  -  World-epoch snapshot taken by the field initializer when the task object is created (`LvcTaskEpoch.capture()`). Never reassigned; compared with the registry's current epoch in [`shouldRemove`](#shouldremove) and used to wrap the completion listener in [`setCompletionListener`](#setcompletionlistener).

---

## LvcSparseCommandPasteTask (Constructor)

### Signature
```java
LvcSparseCommandPasteTask(Collection<SchematicPlacement> placements, LayerRange range, boolean changedBlocksOnly)
```

### Description
Passes all three arguments straight to `TaskPasteSchematicPerChunkCommand`, which owns the placement iteration, layer range, and changed-blocks-only filtering. The epoch field is initialized before the constructor body runs, so the snapshot is taken at object creation, before the task is handed to the scheduler. No argument validation happens here; the arguments reach the parent constructor unchanged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placements` | `Collection<SchematicPlacement>` | Placements the parent pastes; the remote-apply caller supplies a single temporary placement wrapping the file-backed schematic. |
| `range` | `LayerRange` | Layer restriction for the paste, normally `DataManager.getRenderLayerRange()` at the moment the paste is scheduled. |
| `changedBlocksOnly` | `boolean` | Forwarded to the parent; the remote-apply caller passes `false` so the whole placement is pasted. |

### Returns
`LvcSparseCommandPasteTask` instance.

---

## shouldRemove

### Signature
```java
public boolean shouldRemove()
```

### Description
Returns `true` — asking the Litematica scheduler to drop the task — when the captured epoch is no longer the current world epoch, or when `super.shouldRemove()` reports completion. This is the first of the two epoch guards: a task belonging to an unloaded world is removed instead of continuing to paste into a replacement level.

### Parameters
None.

### Returns
`boolean` — `true` when the task is stale or the parent considers it finished.

---

## setCompletionListener

### Signature
```java
public void setCompletionListener(@Nullable ICompletionListener listener)
```

### Description
Wraps the supplied listener in `taskEpoch.guard(listener)` and forwards the guarded instance to the superclass, so `onTaskCompleted` and `onTaskAborted` are only delivered while the epoch is current. A `null` listener is passed through as `null`, matching the parent's contract. The remote-apply caller depends on this: its listener deletes the temporary placement and restores config, cleanup that must not run for a world the task no longer belongs to.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `listener` | `@Nullable ICompletionListener` | Caller-supplied listener; may be `null`, in which case nothing is wrapped. |

### Returns
`void`

---

## pasteBlock

### Signature
```java
protected void pasteBlock(BlockPos pos, LevelChunk schematicChunk, ChunkAccess clientChunk, boolean ignoreLimit)
```

### Description
Reads the schematic state at `pos` and returns without pasting when it is `Blocks.STRUCTURE_VOID`; for every other state it delegates to the superclass `pasteBlock` with the same arguments. This is the last line of defence for the per-block path: even if a structure-void cell survives the strip filtering, it is never written to the world.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | World position being pasted. |
| `schematicChunk` | `LevelChunk` | Schematic-side chunk that holds the reference state; queried at `pos`. |
| `clientChunk` | `ChunkAccess` | Client-side chunk covering the position; forwarded to the parent unchanged. |
| `ignoreLimit` | `boolean` | Parent flag forwarded unchanged; the parent decides what limit it bypasses. |

### Returns
`void`

---

## shouldSetBlock

### Signature
```java
protected boolean shouldSetBlock(BlockState stateSchematic, BlockState stateClient)
```

### Description
Short-circuits to `false` when the schematic state is `Blocks.STRUCTURE_VOID`, so the parent's decision logic never requests a write for a structure-void cell; otherwise returns `super.shouldSetBlock(stateSchematic, stateClient)`. Together with [`pasteBlock`](#pasteblock) this covers both the "should this cell change" filter and the write itself.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `stateSchematic` | `BlockState` | State the schematic wants at the position. |
| `stateClient` | `BlockState` | State currently present on the client. |

### Returns
`boolean` — `false` for structure void, otherwise the parent's comparison result.

---

## generateStrips

### Signature
```java
protected void generateStrips(int[][][] workArr, Direction stripDirection, IntBoundingBox box,
                              ChunkSchematic chunk, boolean ignoreBeFromFill)
```

### Description
Rebuilds one chunk's strip work array instead of delegating to the parent strip builder, so structure-void blocks can be excluded at the point where runs are formed. It reads `Configs.Generic.PASTE_IGNORE_BE_ENTIRELY` once, takes the inherited `mutablePos` and `replace` fields, derives local x/z bounds with `& 0xF` and `worldMinY` from `chunk.getMinY()`, and then walks every cell of the box: a structure-void state writes `0`; a non-air state (or any state when `replace == ReplaceBehavior.ALL`) writes `1` for a block entity that `ignoreBeFromFill` says must be pasted alone, writes `0` for a block entity when `PASTE_IGNORE_BE_ENTIRELY` is set, and otherwise writes the run length from [`getBlockStripLength`](#getblockstriplength) and advances `x` past that run; air outside `ReplaceBehavior.ALL` writes `0`. The inherited paste loop consumes the array, so a zero permanently skips the cell and the structure void is never emitted as a block change.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `workArr` | `int[][][]` | Per-chunk work array indexed `[x][y - worldMinY][z]`; each positive value is a run length and `0` means skip. |
| `stripDirection` | `Direction` | Direction in which runs are extended; passed straight to `getBlockStripLength`. |
| `box` | `IntBoundingBox` | Region of the chunk to fill; its y range is used as-is and its x/z ranges are reduced to local coordinates. |
| `chunk` | `ChunkSchematic` | Schematic chunk supplying the reference states and the minimum build height. |
| `ignoreBeFromFill` | `boolean` | When `true` and the state has a block entity, the cell is recorded as a run of length `1` instead of being merged into a longer run. |

### Returns
`void`

---

## getBlockStripLength

### Signature
```java
protected int getBlockStripLength(BlockPos.MutableBlockPos pos, Direction direction, int maxLength,
                                  BlockState firstState, ChunkAccess chunk)
```

### Description
Counts the run of identical states starting at `pos`. It begins at `length = 1` and, while `length < maxLength`, moves `pos` one step along `direction`, reads the chunk state, and breaks on `Blocks.STRUCTURE_VOID` or when the state is not the same instance as `firstState` (`state != firstState`); otherwise it increments the length. This override adds the structure-void stop to the inherited run detection, so a run cannot span a cell that must not be pasted. `pos` is left on the last block examined, so the caller must reposition it before reuse.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos.MutableBlockPos` | Scratch position, moved by the method; starts on the first block of the candidate run. |
| `direction` | `Direction` | Axis of the run, matching `stripDirection` in [`generateStrips`](#generatestrips). |
| `maxLength` | `int` | Upper bound for the run; the caller passes the remaining cells in the x direction. |
| `firstState` | `BlockState` | State every following block must match by reference. |
| `chunk` | `ChunkAccess` | Chunk queried for the following states. |

### Returns
`int` — run length in blocks, from `1` up to `maxLength`.

---

## See Also

- **Software Detailed Design:** [LvcSparseCommandPasteTask_SDD.md](./LvcSparseCommandPasteTask_SDD.md)
