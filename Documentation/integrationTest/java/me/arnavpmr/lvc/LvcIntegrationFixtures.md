# LvcIntegrationFixtures

> **Software Detailed Documentation:** [LvcIntegrationFixtures_SDD.md](./LvcIntegrationFixtures_SDD.md)  
> **Source File:** [LvcIntegrationFixtures.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcIntegrationFixtures.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcIntegrationFixtures (Constructor)](#lvcintegrationfixtures-constructor)
- [singleLineSite (no-arg)](#singlelinesite-no-arg)
- [singleLineSite (int)](#singlelinesite-int)
- [twoBlockSite](#twoblocksite)
- [placementAt](#placementat)
- [player](#player)
- [bootstrapMinecraft](#bootstrapminecraft)
- [itemList](#itemlist)
- [inventoryBlockEntity](#inventoryblockentity)
- [singleBlockEntityChunk](#singleblockentitychunk)
- [areaSelectionFromBoxes](#areaselectionfromboxes)
- [boxJson](#boxjson)
- [objectId](#objectid)
- [blockPosToList](#blockpostolist)
- [See Also](#see-also)


## Usage

`LvcIntegrationFixtures` supplies the manifest, placement, player, block-entity, and JSON fixtures shared by the integration suites. Test classes import individual static methods (`import static me.arnavpmr.lvc.LvcIntegrationFixtures.singleLineSite;` and similar) to initialize semantic projects with a predictable one-line or two-block site, to author deterministic player identities, and to build Minecraft NBT or Litematica JSON without depending on a running client. `bootstrapMinecraft()` must be called by any test that touches `Blocks` or NBT classes before those fixtures are used; the other helpers perform no global initialization.

---

## Decomposition Diagram

Function-level call decomposition for `LvcIntegrationFixtures.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcIntegrationFixtures.java
skinparam packageStyle rectangle

rectangle "LvcIntegrationFixtures.java" <<FileLevel>> as file_LvcIntegrationFixtures {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcIntegrationFixtures {
    component "LvcIntegrationFixtures.java::<b>LvcIntegrationFixtures()</b>" <<FunctionLevel>> as m_1
    component "LvcIntegrationFixtures.java::<b>areaSelectionFromBoxes()</b>" <<FunctionLevel>> as m_2
    component "LvcIntegrationFixtures.java::<b>blockPosToList()</b>" <<FunctionLevel>> as m_3
    component "LvcIntegrationFixtures.java::<b>bootstrapMinecraft()</b>" <<FunctionLevel>> as m_4
    component "LvcIntegrationFixtures.java::<b>boxJson()</b>" <<FunctionLevel>> as m_5
    component "LvcIntegrationFixtures.java::<b>inventoryBlockEntity()</b>" <<FunctionLevel>> as m_6
    component "LvcIntegrationFixtures.java::<b>itemList()</b>" <<FunctionLevel>> as m_7
    component "LvcIntegrationFixtures.java::<b>objectId()</b>" <<FunctionLevel>> as m_8
    component "LvcIntegrationFixtures.java::<b>placementAt()</b>" <<FunctionLevel>> as m_9
    component "LvcIntegrationFixtures.java::<b>player()</b>" <<FunctionLevel>> as m_10
    component "LvcIntegrationFixtures.java::<b>singleBlockEntityChunk()</b>" <<FunctionLevel>> as m_11
    component "LvcIntegrationFixtures.java::<b>singleLineSite()</b>" <<FunctionLevel>> as m_12
    component "LvcIntegrationFixtures.java::<b>twoBlockSite()</b>" <<FunctionLevel>> as m_13
  }
}

cloud "BlockEntityRecord()" as ext_6
cloud "LvcPlayerIdentity()" as ext_4
cloud "LvcSitePlacement()" as ext_3
cloud "Region()" as ext_9
cloud "Site()" as ext_8
cloud "encodeBlockEntity()" as ext_7
cloud "fromTrackedContent()" as ext_5
cloud "of()" as ext_1
cloud "put()" as ext_2

m_3 --> ext_1
m_6 --> ext_2
m_6 <--> m_7
m_8 <--> m_8
m_9 --> ext_3
m_9 --> ext_1
m_10 --> ext_4
m_11 --> ext_5
m_11 --> ext_1
m_11 --> ext_6
m_11 --> ext_7
m_12 --> ext_8
m_12 --> ext_1
m_12 --> ext_9
m_13 --> ext_8
m_13 --> ext_1
m_13 --> ext_9
@enduml
```

PlantUML sources: [light theme](LvcIntegrationFixtures_decomposition_light.puml) · [dark theme](LvcIntegrationFixtures_decomposition_dark.puml)

---

## LvcIntegrationFixtures (Constructor)

### Signature
```java
private LvcIntegrationFixtures()
```

### Description
Private no-op constructor that keeps this static fixture class non-instantiable.

### Parameters
None.

### Returns
`LvcIntegrationFixtures` instance.

---

## singleLineSite (no-arg)

### Signature
```java
static LvcManifest.Site singleLineSite()
```

### Description
One-block convenience overload that delegates to `singleLineSite(1)`. It is the default site used by `LvcRepositoryTestSupport.createInitialCommit` and by tests that track a single block at `(0,0,0)`.

### Parameters
None.

### Returns
`LvcManifest.Site`  -  site `main` with a single `1x1x1` region named `Line` at offset `[0,0,0]` and no hashes.

---

## singleLineSite (int)

### Signature
```java
static LvcManifest.Site singleLineSite(int sizeX)
```

### Description
Builds site id `main`, name `Main`, dimension `minecraft:overworld`, and one region with id `line`, name `Line`, minimum `[0,0,0]`, and size `[sizeX, 1, 1]`. The five-argument `LvcManifest.Site` constructor is used with an empty hash map, so both full and tracked hashes start empty and the initial commit fills them.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sizeX` | `int` | Horizontal X extent of the single region; Y and Z are fixed at `1`. |

### Returns
`LvcManifest.Site`  -  a one-region site spanning `sizeX` blocks along X.

---

## twoBlockSite

### Signature
```java
static LvcManifest.Site twoBlockSite()
```

### Description
Builds the same `main` / `Line` site as `singleLineSite` but with size `[2,1,1]`, giving tests two tracked block positions in one LVC chunk. It is used by the semantic merge scenarios, where each branch edits a different block.

### Parameters
None.

### Returns
`LvcManifest.Site`  -  a one-region site spanning two blocks along X.

---

## placementAt

### Signature
```java
static LvcSitePlacement placementAt(int x, int y, int z)
```

### Description
Creates an `LvcSitePlacement` in `minecraft:overworld` with the given origin. Tests pass the same placement to project initialization and to schematic builds so the region offsets line up.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | World X coordinate of the site origin. |
| `y` | `int` | World Y coordinate of the site origin. |
| `z` | `int` | World Z coordinate of the site origin. |

### Returns
`LvcSitePlacement`  -  a placement with dimension `minecraft:overworld` and origin `[x,y,z]`.

---

## player

### Signature
```java
static LvcPlayerIdentity player(String name)
```

### Description
Builds a `LvcPlayerIdentity` whose UUID is derived deterministically from the name via `UUID.nameUUIDFromBytes(name.getBytes(StandardCharsets.UTF_8))`. The same name therefore always yields the same player, which keeps commit metadata stable across assertions.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Player name used as the identity's name and UUID seed. |

### Returns
`LvcPlayerIdentity`  -  the named identity with its deterministic name-based UUID.

---

## bootstrapMinecraft

### Signature
```java
static void bootstrapMinecraft()
```

### Description
Sets `SharedConstants.setVersion(DetectedVersion.BUILT_IN)` and then calls `Bootstrap.bootStrap()`, initializing Minecraft's block-state and NBT registries. Schematic, NBT, and chunk-storage tests call it first because `Blocks`, `CompoundTag`, and codec lookups fail or would be uninitialized without it.

### Parameters
None.

### Returns
`void`

---

## itemList

### Signature
```java
static ListTag itemList(int count, String itemId)
```

### Description
Builds a `ListTag` containing one item compound with byte `Slot` `0`, string `id` set to `itemId`, and integer `count`. It is the legacy item layout that Litematica and block-entity NBT use for container contents.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `count` | `int` | Stack count written to the item compound. |
| `itemId` | `String` | Item identifier written to `id`, for example `minecraft:stone`. |

### Returns
`ListTag`  -  a one-element item list.

---

## inventoryBlockEntity

### Signature
```java
static CompoundTag inventoryBlockEntity(String itemId, String customName)
```

### Description
Creates a furnace block entity with `id` `minecraft:furnace`, `CustomName` set to `customName`, `Items` set to `itemList(1, itemId)`, and absolute coordinates `x=123`, `y=64`, `z=-20`. The coordinates are deliberately non-local so tests can verify that block-entity NBT is rebased when a schematic is built.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `itemId` | `String` | Item stored in the furnace's single slot. |
| `customName` | `String` | Value written to the `CustomName` tag. |

### Returns
`CompoundTag`  -  a furnace block entity whose inventory holds one item.

---

## singleBlockEntityChunk

### Signature
```java
static LvcChunk singleBlockEntityChunk(CompoundTag blockEntity) throws Exception
```

### Description
Builds a chunk of `LvcChunk.DEFAULT_SIZE` on each axis with a `BitSet` mask of `LvcChunk.DEFAULT_VOLUME` in which only bit `0` is set. The palette contains `minecraft:furnace`, and one `LvcChunk.BlockEntityRecord` at ordinal `0` carries `LvcCanonicalNbt.encodeBlockEntity(blockEntity)`. Because canonical NBT encoding is performed, the method declares `Exception`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntity` | `CompoundTag` | Block-entity payload to encode into the chunk. |

### Returns
`LvcChunk`  -  a one-block chunk with the encoded block entity at tracked ordinal `0`.

---

## areaSelectionFromBoxes

### Signature
```java
static AreaSelection areaSelectionFromBoxes(String name, List<JsonObject> boxes)
```

### Description
Builds the JSON shape Litematica persists for an area selection: `current` is the first box's `name` (or an empty string when there are no boxes), `name` is the selection name, and `boxes` is the array of supplied box objects. The root is passed to `AreaSelection.fromJson`, which validates and constructs the selection.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Selection name written to the root `name` property. |
| `boxes` | `List<JsonObject>` | Box objects, typically built by `boxJson`; may be empty. |

### Returns
`AreaSelection`  -  the deserialized area selection.

---

## boxJson

### Signature
```java
static JsonObject boxJson(String name, BlockPos pos1, BlockPos pos2)
```

### Description
Creates one box object with a `name` string and `pos1`/`pos2` positions serialized by `JsonUtils.blockPosToJson`. The result is meant to be collected and passed to `areaSelectionFromBoxes`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Name of the box within the selection. |
| `pos1` | `BlockPos` | First corner of the box. |
| `pos2` | `BlockPos` | Second corner of the box. |

### Returns
`JsonObject`  -  the serialized box.

---

## objectId

### Signature
```java
static String objectId(String value)
```

### Description
Returns `LvcChunkStore.objectId(value.getBytes(StandardCharsets.UTF_8))`, the content-derived object id for a UTF-8 string. Tests use it to precompute the id that a stored payload will receive without reading it back from disk.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `String` | Text whose UTF-8 bytes are hashed into an object id. |

### Returns
`String`  -  the object id for the encoded bytes.

---

## blockPosToList

### Signature
```java
static List<Integer> blockPosToList(BlockPos pos)
```

### Description
Converts a `BlockPos` to the immutable list `[getX(), getY(), getZ()]`, matching the manifest's integer-vector representation. Schematic tests use it to compare region offsets against expected manifest values.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Position to convert; must not be `null`. |

### Returns
`List<Integer>`  -  the three coordinates in X, Y, Z order.

---

## See Also

- **Software Detailed Design:** [LvcIntegrationFixtures_SDD.md](./LvcIntegrationFixtures_SDD.md)
