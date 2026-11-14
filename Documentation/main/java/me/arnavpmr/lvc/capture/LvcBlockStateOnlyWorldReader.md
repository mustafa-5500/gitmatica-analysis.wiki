# LvcBlockStateOnlyWorldReader

> **Software Detailed Documentation:** [LvcBlockStateOnlyWorldReader_SDD.md](./LvcBlockStateOnlyWorldReader_SDD.md)  
> **Source File:** [LvcBlockStateOnlyWorldReader.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcBlockStateOnlyWorldReader.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcBlockStateOnlyWorldReader (Constructor)](#lvcblockstateonlyworldreader-constructor)
- [canReadAt](#canreadat)
- [blockStateAt](#blockstateat)
- [See Also](#see-also)


## Usage

`LvcBlockStateOnlyWorldReader` is the minimal `LvcWorldReader`: it serves block-state strings from a client `Level` and nothing else, leaving the interface's block-entity and entity hooks at their empty defaults. `LvcWorldBackend.createReader` returns it for the `COMMANDS` backend, where block entities cannot be read, and `LvcServuxWorldReader` holds one internally to answer its block-state reads. Callers construct it with the level they are capturing and must use it from the client thread while that level is loaded; because it captures no block entities or entities, the resulting content is considered lossy by the backend.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBlockStateOnlyWorldReader.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcBlockStateOnlyWorldReader.java
skinparam packageStyle rectangle

rectangle "LvcBlockStateOnlyWorldReader.java" <<FileLevel>> as file_LvcBlockStateOnlyWorldReader {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcBlockStateOnlyWorldReader {
    component "LvcBlockStateOnlyWorldReader.java::<b>LvcBlockStateOnlyWorldReader()</b>" <<FunctionLevel>> as m_1
    component "LvcBlockStateOnlyWorldReader.java::<b>blockStateAt()</b>" <<FunctionLevel>> as m_2
    component "LvcBlockStateOnlyWorldReader.java::<b>canReadAt()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "blockStateString()" as ext_1
cloud "put()" as ext_2

m_2 --> ext_1
m_2 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcBlockStateOnlyWorldReader_decomposition_light.puml) · [dark theme](LvcBlockStateOnlyWorldReader_decomposition_dark.puml)

---

## Fields

- `world` (`Level`)  -  The level every lookup goes through; assigned once in the constructor and never replaced, so the reader is bound to that world instance.
- `blockStateStringCache` (`Map<BlockState, String>`)  -  `IdentityHashMap` memoizing the rendered string per `BlockState` instance. Minecraft interns block states, so identity is a safe key and the cache grows only with the distinct states actually read; it is unbounded and never cleared.

---

## LvcBlockStateOnlyWorldReader (Constructor)

### Signature
```java
public LvcBlockStateOnlyWorldReader(Level world)
```

### Description
Stores the level after an `Objects.requireNonNull(world, "world")` check; the cache is created inline with the field and starts empty. There is no validation that the level is loaded or that the caller is on the client thread.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Client level to read block states from; non-null, otherwise `NullPointerException` with message `"world"`. |

### Returns
`LvcBlockStateOnlyWorldReader` instance.

---

## canReadAt

### Signature
```java
public boolean canReadAt(LvcIntPosition worldPos)
```

### Description
Reports whether the chunk column containing `worldPos` is loaded, using `world.hasChunk(SectionPos.blockToSectionCoord(x), SectionPos.blockToSectionCoord(z))`. Only the X and Z coordinates participate  -  the Y coordinate is ignored  -  so `true` means the column exists, not that the position is inside the world's vertical bounds. `LvcCaptureSession` treats a `false` here as an unreadable tracked position and either aborts the capture or marks the chunk unknown.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | World position to test; non-null. |

### Returns
`boolean`  -  `true` when the containing chunk column is loaded, otherwise `false`.

---

## blockStateAt

### Signature
```java
public String blockStateAt(LvcIntPosition worldPos)
```

### Description
Reads `world.getBlockState(new BlockPos(x, y, z))`, looks the state up in the identity cache, and on a miss renders it with `LvcMinecraftWorldReader.blockStateString(state)` and caches the result. The rendered form is the block id followed by sorted properties, e.g. `minecraft:furnace[facing=north,lit=false]`, or `minecraft:air` for an air state; sharing the renderer keeps this reader byte-compatible with the direct reader. The method declares no checked exception, narrowing `LvcWorldReader`'s `throws IOException`, because a level lookup cannot fail for a loaded chunk column.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | World position to read; must be in a loaded chunk column for a meaningful state. |

### Returns
`String`  -  canonical block-state string; never null, and `minecraft:air` for air or for positions outside the vertical bounds.

---

## See Also

- **Software Detailed Design:** [LvcBlockStateOnlyWorldReader_SDD.md](./LvcBlockStateOnlyWorldReader_SDD.md)
