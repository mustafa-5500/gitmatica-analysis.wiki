# LvcMinecraftWorldReader

> **Software Detailed Documentation:** [LvcMinecraftWorldReader_SDD.md](./LvcMinecraftWorldReader_SDD.md)  
> **Source File:** [LvcMinecraftWorldReader.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcMinecraftWorldReader.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcMinecraftWorldReader (Constructor)](#lvcminecraftworldreader-constructor)
- [canReadAt](#canreadat)
- [blockStateAt](#blockstateat)
- [blockEntityNbtAt](#blockentitynbtat)
- [entityRecordsInChunk](#entityrecordsinchunk)
- [blockStateString](#blockstatestring)
- [cachedBlockStateString](#cachedblockstatestring)
- [dimensionId](#dimensionid)
- [toBlockPos](#toblockpos)
- [floor](#floor)
- [propertyValueName](#propertyvaluename)
- [See Also](#see-also)


## Usage

`LvcMinecraftWorldReader` is the direct [`LvcWorldReader`](LvcWorldReader.md) implementation: it reads the live `Level` that Gitmatica already has in memory instead of going through Servux or commands. `LvcWorldBackend.createReader` returns it for the `DIRECT` backend, which `resolve` selects in singleplayer and whenever an integrated server is present, and [`LvcCaptureSession`](LvcCaptureSession.md) then calls it once per tracked position. It requires a server-authoritative level, because a client-side level outside singleplayer does not hold the true block states of the area being captured. Its static `blockStateString` is also the canonical formatter used by the state-only reader, the checkout comparison, the scan mismatch sampler and the integration tests, so both backends produce identical strings.

---

## Decomposition Diagram

Function-level call decomposition for `LvcMinecraftWorldReader.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcMinecraftWorldReader.java
skinparam packageStyle rectangle

rectangle "LvcMinecraftWorldReader.java" <<FileLevel>> as file_LvcMinecraftWorldReader {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcMinecraftWorldReader {
    component "LvcMinecraftWorldReader.java::<b>LvcMinecraftWorldReader()</b>" <<FunctionLevel>> as m_1
    component "LvcMinecraftWorldReader.java::<b>blockEntityNbtAt()</b>" <<FunctionLevel>> as m_2
    component "LvcMinecraftWorldReader.java::<b>blockStateAt()</b>" <<FunctionLevel>> as m_3
    component "LvcMinecraftWorldReader.java::<b>blockStateString()</b>" <<FunctionLevel>> as m_4
    component "LvcMinecraftWorldReader.java::<b>cachedBlockStateString()</b>" <<FunctionLevel>> as m_5
    component "LvcMinecraftWorldReader.java::<b>canReadAt()</b>" <<FunctionLevel>> as m_6
    component "LvcMinecraftWorldReader.java::<b>dimensionId()</b>" <<FunctionLevel>> as m_7
    component "LvcMinecraftWorldReader.java::<b>entityRecordsInChunk()</b>" <<FunctionLevel>> as m_8
    component "LvcMinecraftWorldReader.java::<b>floor()</b>" <<FunctionLevel>> as m_9
    component "LvcMinecraftWorldReader.java::<b>propertyValueName()</b>" <<FunctionLevel>> as m_10
    component "LvcMinecraftWorldReader.java::<b>toBlockPos()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "EntityRecord()" as ext_7
cloud "LvcIntPosition()" as ext_3
cloud "captureProjectRelative()" as ext_6
cloud "encodeBlockEntity()" as ext_1
cloud "getValue()" as ext_8
cloud "index()" as ext_5
cloud "offset()" as ext_4
cloud "put()" as ext_2

m_2 <--> m_11
m_2 --> ext_1
m_3 <--> m_5
m_3 <--> m_11
m_4 <--> m_10
m_5 <--> m_4
m_5 --> ext_2
m_8 --> ext_3
m_8 --> ext_4
m_8 <--> m_9
m_8 --> ext_5
m_8 --> ext_6
m_8 --> ext_7
m_9 <--> m_9
m_10 --> ext_8
@enduml
```

PlantUML sources: [light theme](LvcMinecraftWorldReader_decomposition_light.puml) · [dark theme](LvcMinecraftWorldReader_decomposition_dark.puml)

---

## Fields

- `world` (`Level`)  -  Level read by every accessor; final, non-null, validated by the constructor.
- `blockStateStringCache` (`Map<BlockState, String>`)  -  `IdentityHashMap` from interned block-state instances to their canonical strings; populated lazily by `cachedBlockStateString` and never evicted.

---

## LvcMinecraftWorldReader (Constructor)

### Signature
```java
public LvcMinecraftWorldReader(Level world)
```

### Description
Stores the world after `Objects.requireNonNull(world, "world")`; a null world throws `NullPointerException` with the message `world`. No other state is initialized here — the cache is created by its field initializer — and the constructor performs no I/O.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level to read from; must be non-null and should be server-authoritative for capture. |

### Returns
`LvcMinecraftWorldReader` instance.

---

## canReadAt

### Signature
```java
public boolean canReadAt(LvcIntPosition worldPos)
```

### Description
Returns `world.hasChunk(SectionPos.blockToSectionCoord(x), SectionPos.blockToSectionCoord(z))`, the same test the state-only reader uses. Only X and Z are checked: a position outside the build height in a loaded column is reported readable and then yields whatever state `getBlockState` returns, which for out-of-range Y is air.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | World position whose chunk must be loaded. |

### Returns
`true` when the position's chunk is loaded, `false` otherwise.

---

## blockStateAt

### Signature
```java
public String blockStateAt(LvcIntPosition worldPos)
```

### Description
Reads `world.getBlockState(toBlockPos(worldPos))` and returns the cached canonical string for that state, computing it with `blockStateString` on the first sighting. The override narrows the interface's `throws IOException` because a live level read cannot fail.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | World position to read; should satisfy `canReadAt` first. |

### Returns
Canonical block-state string, never null.

---

## blockEntityNbtAt

### Signature
```java
@Nullable
public byte[] blockEntityNbtAt(LvcIntPosition worldPos) throws IOException
```

### Description
Returns `null` when `world.getBlockEntity` is null, otherwise serializes the entity with `saveWithFullMetadata(world.registryAccess())` — full metadata includes the id, position and any mod data the block entity requires — and encodes it with `LvcCanonicalNbt.encodeBlockEntity`, whose `IOException` propagates. Saving with full metadata keeps the stored tag sufficient for a later restore, at the cost of including fields such as `id` and coordinates.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | World position of the block entity. |

### Returns
Canonical block-entity NBT bytes, or `null` when no block entity exists at the position.

---

## entityRecordsInChunk

### Signature
```java
public List<LvcChunk.EntityRecord> entityRecordsInChunk(LvcChunkCoordinate coordinate, LvcIntPosition origin,
                                                        BitSet mask, int sizeX, int sizeY, int sizeZ) throws IOException
```

### Description
Builds the chunk's world-space `AABB` from `origin + coordinate * size` to that corner plus the chunk sizes, queries `world.getEntities((Entity) null, bounds, EntityUtils.NOT_PLAYER)`, and keeps entities that are not passengers, whose UUID has not already been recorded, whose floored position maps inside the chunk bounds, and whose mask bit is set. Kept entities are encoded with `LvcEntityNbt.captureProjectRelative(entity, world, origin)`, and only non-null results become records.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `coordinate` | `LvcChunkCoordinate` | Project chunk coordinate, used for the local-coordinate offset. |
| `origin` | `LvcIntPosition` | Project origin subtracted from entity positions. |
| `mask` | `BitSet` | Tracked mask of the chunk; only set positions produce records. |
| `sizeX` | `int` | Chunk size on X; capture always passes `LvcChunk.DEFAULT_SIZE`. |
| `sizeY` | `int` | Chunk size on Y; capture always passes `LvcChunk.DEFAULT_SIZE`. |
| `sizeZ` | `int` | Chunk size on Z; capture always passes `LvcChunk.DEFAULT_SIZE`. |

### Returns
Project-relative entity records in `Level.getEntities` order; empty when no entity qualifies.

---

## blockStateString

### Signature
```java
public static String blockStateString(BlockState state)
```

### Description
Formats a state as `<block id>` or `<block id>[<property>=<value>,...]`. Air of any kind (`isAir()`, so cave air and void air too) collapses to `minecraft:air`; otherwise the id comes from `BuiltInRegistries.BLOCK.getKey`, properties are sorted by `Property::getName`, and values are taken from `Property.getName(value)`. Sorting makes the string independent of the property iteration order, which is what allows hashes to be stable across runs.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `state` | `BlockState` | State to format; non-null, enforced with `Objects.requireNonNull(state, "state")`. |

### Returns
Canonical state string, for example `minecraft:repeater[delay=3,facing=north,locked=true,powered=false]` or `minecraft:stone`.

---

## cachedBlockStateString

### Signature
```java
private String cachedBlockStateString(BlockState state)
```

### Description
Looks the state up in the `IdentityHashMap` and returns the cached string, computing and storing `blockStateString(state)` on a miss. Identity comparison is valid because block states are interned per state in the registry, so the same state always arrives as the same instance. The cache is unbounded but bounded in practice by the number of distinct states a level contains.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `state` | `BlockState` | State to format; usually the instance returned by `getBlockState`. |

### Returns
Canonical state string for that instance.

---

## dimensionId

### Signature
```java
public static String dimensionId(Level world)
```

### Description
Returns `world.dimension().identifier().toString()`, the dimension id used to compare a project's placement dimension against the live world. Callers include project validation, the tracking overlay and the project browser, so the comparison string is defined in one place.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level whose dimension key is read; must be non-null. |

### Returns
Dimension id such as `minecraft:overworld`.

---

## toBlockPos

### Signature
```java
private static BlockPos toBlockPos(LvcIntPosition position)
```

### Description
Converts Gitmatica's `LvcIntPosition` into a vanilla `BlockPos` by copying the three components. It is the only conversion point in the class, so the component order cannot drift between readers.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `position` | `LvcIntPosition` | Position to convert. |

### Returns
Equivalent `BlockPos`.

---

## floor

### Signature
```java
private static int floor(double value)
```

### Description
Casts `Math.floor(value)` to `int`, so negative entity coordinates round down to the block they are actually inside instead of toward zero.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `double` | Coordinate component to floor. |

### Returns
Floored value as `int`.

---

## propertyValueName

### Signature
```java
private static <T extends Comparable<T>> String propertyValueName(BlockState state, Property<T> property)
```

### Description
Reads `state.getValue(property)` and returns `property.getName(value)`, the serialized name of that property value. The generic bound is what lets the compiler infer `T` at the call site without an unchecked cast, and using `Property.getName` rather than `toString` keeps the output identical to the names used in commands and NBT.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `state` | `BlockState` | State that owns a value for the property. |
| `property` | `Property<T>` | Property to read from the state. |

### Returns
Serialized value name for that property on that state.

---

## See Also

- **Software Detailed Design:** [LvcMinecraftWorldReader_SDD.md](./LvcMinecraftWorldReader_SDD.md)
