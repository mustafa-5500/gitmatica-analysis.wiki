# LvcEntityNbt

> **Software Detailed Documentation:** [LvcEntityNbt_SDD.md](./LvcEntityNbt_SDD.md)  
> **Source File:** [LvcEntityNbt.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/util/LvcEntityNbt.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcEntityNbt (Constructor)](#lvcentitynbt-constructor)
- [captureProjectRelative (Entity)](#captureprojectrelative-entity)
- [captureProjectRelative (CompoundTag)](#captureprojectrelative-compoundtag)
- [captureServuxBulkProjectRelative](#captureservuxbulkprojectrelative)
- [materializeForWorld](#materializeforworld)
- [materializeForRegion](#materializeforregion)
- [position (byte[])](#position-byte)
- [position (CompoundTag)](#position-compoundtag)
- [offsetEntityTree](#offsetentitytree)
- [stripRuntimeEntityFields](#stripruntimeentityfields)
- [offsetEntityCoordinates](#offsetentitycoordinates)
- [offsetEntityNonPositionCoordinates](#offsetentitynonpositioncoordinates)
- [floor](#floor)
- [See Also](#see-also)


## Usage

`LvcEntityNbt` is the conversion layer between the three coordinate spaces an LVC project uses for entities: absolute world coordinates, project-relative coordinates stored in chunk objects, and region-local coordinates used while building an export schematic. The capture readers (`LvcMinecraftWorldReader`, `LvcServuxWorldReader`) call the `capture...` methods to turn a live entity or a server-provided NBT tag into the canonical unnamed-root bytes held by `LvcChunk.EntityRecord`; restore and export code calls `materializeForWorld`, `materializeForRegion`, and `position` to read those bytes back. Every capture subtracts the site origin passed as [`LvcIntPosition`](../model/LvcIntPosition.md) and strips session-local entity ids, so the same entity always produces the same bytes regardless of where or when it was captured. All methods are static with no shared state; `origin`/`regionMin` must be non-null, and a `null` return from a capture method means "this entity cannot be represented" rather than an error.

---

## Decomposition Diagram

Function-level call decomposition for `LvcEntityNbt.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/util/LvcEntityNbt.java
skinparam packageStyle rectangle

rectangle "LvcEntityNbt.java" <<FileLevel>> as file_LvcEntityNbt {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcEntityNbt {
    component "LvcEntityNbt.java::<b>LvcEntityNbt()</b>" <<FunctionLevel>> as m_1
    component "LvcEntityNbt.java::<b>captureProjectRelative()</b>" <<FunctionLevel>> as m_2
    component "LvcEntityNbt.java::<b>captureServuxBulkProjectRelative()</b>" <<FunctionLevel>> as m_3
    component "LvcEntityNbt.java::<b>floor()</b>" <<FunctionLevel>> as m_4
    component "LvcEntityNbt.java::<b>materializeForRegion()</b>" <<FunctionLevel>> as m_5
    component "LvcEntityNbt.java::<b>materializeForWorld()</b>" <<FunctionLevel>> as m_6
    component "LvcEntityNbt.java::<b>offsetEntityCoordinates()</b>" <<FunctionLevel>> as m_7
    component "LvcEntityNbt.java::<b>offsetEntityNonPositionCoordinates()</b>" <<FunctionLevel>> as m_8
    component "LvcEntityNbt.java::<b>offsetEntityTree()</b>" <<FunctionLevel>> as m_9
    component "LvcEntityNbt.java::<b>position()</b>" <<FunctionLevel>> as m_10
    component "LvcEntityNbt.java::<b>stripRuntimeEntityFields()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "contains()" as ext_1
cloud "decodeUnnamedCompound()" as ext_3
cloud "encodeUnnamed()" as ext_2
cloud "offset()" as ext_5
cloud "read()" as ext_4
cloud "remove()" as ext_6

m_2 --> ext_1
m_2 --> m_11
m_2 --> m_9
m_2 <--> m_4
m_2 --> ext_2
m_3 --> ext_1
m_3 --> m_11
m_3 --> m_8
m_3 --> m_9
m_3 --> ext_2
m_4 <--> m_4
m_5 --> ext_3
m_5 --> m_11
m_5 --> m_9
m_6 --> ext_3
m_6 --> m_11
m_6 --> m_9
m_7 --> m_8
m_8 --> ext_1
m_8 --> ext_4
m_8 --> ext_5
m_9 --> m_7
m_9 --> ext_1
m_9 --> m_9
m_11 --> ext_6
m_11 --> ext_1
m_11 --> m_11
@enduml
```

PlantUML sources: [light theme](LvcEntityNbt_decomposition_light.puml) · [dark theme](LvcEntityNbt_decomposition_dark.puml)

---

## LvcEntityNbt (Constructor)

### Signature
```java
private LvcEntityNbt()
```

### Description
Private no-op constructor that keeps this static utility class non-instantiable.

### Parameters
None.

### Returns
`LvcEntityNbt` instance.

---

## captureProjectRelative (Entity)

### Signature
```java
@Nullable
public static byte[] captureProjectRelative(Entity entity, Level world, LvcIntPosition origin) throws IOException
```

### Description
Serializes a live entity into project-relative canonical NBT. It saves the entity through a registry-aware `NbtView` writer, forces the `id` field, removes runtime entity ids, translates the entity tree by `-origin`, and rewrites `Pos`, the hanging-entity `TileX/TileY/TileZ` keys, `block_pos`, and sleeping coordinates into project space. Returns `null` when `entity.save` reports failure or when `EntityType.getKey` cannot resolve the entity type; encoding failures surface as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entity` | `Entity` | Live entity to serialize, including its passengers; non-null. |
| `world` | `Level` | Level whose `registryAccess()` builds the writer; non-null. |
| `origin` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Site origin subtracted from every stored coordinate; non-null. |

### Returns
`byte[]`  -  canonical unnamed-root NBT bytes for the entity, or `null` if it could not be saved or typed.

---

## captureProjectRelative (CompoundTag)

### Signature
```java
@Nullable
public static byte[] captureProjectRelative(CompoundTag sourceTag, Entity fallbackEntity, Level world,
                                            LvcIntPosition origin) throws IOException
```

### Description
Captures from an already-serialized tag, typically the `EntityDataManager` cache, using a live entity only as the fallback. The source is copied, given an `id` when missing, stripped of runtime ids, and translated by `-origin`; a missing `Pos` is filled from `fallbackEntity`, and `TileX/TileY/TileZ` or `block_pos` are only synthesized when the tag does not already carry them. `world` is accepted for symmetry with the entity overload but is not read.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sourceTag` | `CompoundTag` | Entity tag to normalize; copied, never mutated; non-null. |
| `fallbackEntity` | `Entity` | Supplies the type id, a fallback position, and the attachment block position; non-null. |
| `world` | `Level` | Present for signature symmetry with the entity overload; unused here. |
| `origin` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Site origin subtracted from every stored coordinate; non-null. |

### Returns
`byte[]`  -  canonical unnamed-root NBT bytes, or `null` when the fallback entity's type has no registry key.

---

## captureServuxBulkProjectRelative

### Signature
```java
@Nullable
public static byte[] captureServuxBulkProjectRelative(CompoundTag sourceTag, ChunkPos chunkPos, int minY,
                                                      LvcIntPosition origin) throws IOException
```

### Description
Converts one entity of a Servux bulk response into project-relative canonical NBT. Servux reports `Pos` relative to the requested chunk column and `minY`, so the method adds `chunkPos.getMinBlockX()`, `minY`, and `chunkPos.getMinBlockZ()` before subtracting the origin, shifts the non-position coordinates by `-origin`, and offsets every `Passengers` entry as a full subtree. Returns `null` when the tag lacks `id` or `Pos`. A `Pos` that is present but malformed passes that presence check, yields a null vector from `NbtUtils.getVec3dCodec`, and is then dereferenced without a guard, so the call fails with `NullPointerException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sourceTag` | `CompoundTag` | Entity tag from the bulk entity cache; copied, never mutated; non-null. |
| `chunkPos` | `ChunkPos` | Column the response covered; its minimum block X/Z are added to the relative position. |
| `minY` | `int` | World Y of the bottom of the requested column range, added to the relative Y. |
| `origin` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Site origin subtracted from every stored coordinate; non-null. |

### Returns
`byte[]`  -  canonical unnamed-root NBT bytes, or `null` when the tag is incomplete.

---

## materializeForWorld

### Signature
```java
public static CompoundTag materializeForWorld(byte[] canonicalNbt, LvcIntPosition origin) throws IOException
```

### Description
Decodes canonical bytes, strips runtime entity ids, and translates every coordinate by `+origin`, producing an absolute world-space tag that can be handed to `EntityUtils.createEntityAndPassengersFromNBT`. The returned compound is freshly decoded, so the caller owns and may mutate it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `canonicalNbt` | `byte[]` | Payload produced by a `capture...` method; non-null. |
| `origin` | [`LvcIntPosition`](../model/LvcIntPosition.md) | World position of project origin `(0,0,0)`; non-null. |

### Returns
`CompoundTag`  -  entity tag with world-space `Pos`, attachment, and sleeping coordinates.

---

## materializeForRegion

### Signature
```java
public static CompoundTag materializeForRegion(byte[] canonicalNbt, LvcIntPosition regionMin) throws IOException
```

### Description
Decodes canonical bytes, strips runtime entity ids, and translates every coordinate by `-regionMin`, producing a tag whose positions are local to the target region. `LvcSemanticSchematicBuilder` uses it to build Litematica `EntityInfo` entries for the region that owns each entity.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `canonicalNbt` | `byte[]` | Payload produced by a `capture...` method; non-null. |
| `regionMin` | [`LvcIntPosition`](../model/LvcIntPosition.md) | Region minimum corner in project coordinates; non-null. |

### Returns
`CompoundTag`  -  entity tag with region-local coordinates.

---

## position (byte[])

### Signature
```java
public static Vec3 position(byte[] canonicalNbt) throws IOException
```

### Description
Decodes canonical bytes and delegates to `position(CompoundTag)`. Throws `IOException` when the payload is not a compound tag or does not carry `Pos`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `canonicalNbt` | `byte[]` | Payload produced by a `capture...` method; non-null. |

### Returns
`Vec3`  -  the entity position in the payload's coordinate space.

---

## position (CompoundTag)

### Signature
```java
public static Vec3 position(CompoundTag tag) throws IOException
```

### Description
Reads `Pos` with `NbtUtils.getVec3dCodec` and throws `IOException("LVC entity payload is missing Pos")` when the key is absent or malformed. The tag is only read, never modified.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `tag` | `CompoundTag` | Entity tag in project or region space; non-null. |

### Returns
`Vec3`  -  the stored position.

---

## offsetEntityTree

### Signature
```java
private static void offsetEntityTree(CompoundTag tag, int x, int y, int z)
```

### Description
Translates the tag's own coordinates with `offsetEntityCoordinates`, then recurses into every compound of `Passengers` so nested riders move with the root. Keys that are absent are left absent, which keeps the helper usable for entity types without attachments or sleeping state.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `tag` | `CompoundTag` | Entity subtree root to translate in place. |
| `x` | `int` | Block offset added to X coordinates. |
| `y` | `int` | Block offset added to Y coordinates. |
| `z` | `int` | Block offset added to Z coordinates. |

### Returns
`void`

---

## stripRuntimeEntityFields

### Signature
```java
private static void stripRuntimeEntityFields(CompoundTag tag)
```

### Description
Removes `LastEntityID` and `entityId`, recursively through `Passengers`. Both ids are assigned per session, so keeping them would make equal entities serialize differently and break content-addressed storage.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `tag` | `CompoundTag` | Entity subtree to clean in place. |

### Returns
`void`

---

## offsetEntityCoordinates

### Signature
```java
private static void offsetEntityCoordinates(CompoundTag tag, int x, int y, int z)
```

### Description
Translates `Pos` when present, then delegates the attachment and sleeping coordinates to `offsetEntityNonPositionCoordinates`. A tag without `Pos` still has its `Tile*`, `block_pos`, and `Sleeping*` keys moved.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `tag` | `CompoundTag` | Entity tag to translate in place. |
| `x` | `int` | Block offset added to X coordinates. |
| `y` | `int` | Block offset added to Y coordinates. |
| `z` | `int` | Block offset added to Z coordinates. |

### Returns
`void`

---

## offsetEntityNonPositionCoordinates

### Signature
```java
private static void offsetEntityNonPositionCoordinates(CompoundTag tag, int x, int y, int z)
```

### Description
Shifts each present `TileX/TileY/TileZ` integer, the `block_pos` value handled through `BlockPos.CODEC`, and each present `SleepingX/SleepingY/SleepingZ` integer. Missing keys are skipped rather than created.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `tag` | `CompoundTag` | Entity tag whose secondary coordinates are translated in place. |
| `x` | `int` | Block offset added to X coordinates. |
| `y` | `int` | Block offset added to Y coordinates. |
| `z` | `int` | Block offset added to Z coordinates. |

### Returns
`void`

---

## floor

### Signature
```java
private static int floor(double value)
```

### Description
Returns `(int) Math.floor(value)`, the rounding used when a sleeping position is derived from the fractional entity position.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `double` | Coordinate to round down. |

### Returns
`int`  -  the largest integer less than or equal to `value`, narrowed to `int`.

---

## See Also

- **Software Detailed Design:** [LvcEntityNbt_SDD.md](./LvcEntityNbt_SDD.md)
