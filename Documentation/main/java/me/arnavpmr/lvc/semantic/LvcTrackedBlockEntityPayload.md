# LvcTrackedBlockEntityPayload

> **Software Detailed Documentation:** [LvcTrackedBlockEntityPayload_SDD.md](./LvcTrackedBlockEntityPayload_SDD.md)  
> **Source File:** [LvcTrackedBlockEntityPayload.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcTrackedBlockEntityPayload.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcTrackedBlockEntityPayload (Constructor)](#lvctrackedblockentitypayload-constructor)
- [matches](#matches)
- [describeWorld](#describeworld)
- [describeStored](#describestored)
- [trackedContent (byte[])](#trackedcontent-byte)
- [trackedContent (Level, BlockEntity)](#trackedcontent-level-blockentity)
- [describeTracked](#describetracked)
- [See Also](#see-also)


## Usage

`LvcTrackedBlockEntityPayload` compares the tracked inventory content of block entities between a stored `LvcChunk` and a live world, and renders either side as a stable string for mismatch reports. `LvcSemanticRestoreEngine` and `LvcSemanticCheckoutTask` call `matches` to decide whether a block entity differs only in inventory content; when it does, they call `describeStored` and `describeWorld` to fill the `expected`/`actual` text of a `LvcSemanticScanMismatch`. The class is a static utility: it performs no caching, opens no files, and only reads the supplied world.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackedBlockEntityPayload.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcTrackedBlockEntityPayload.java
skinparam packageStyle rectangle

rectangle "LvcTrackedBlockEntityPayload.java" <<FileLevel>> as file_LvcTrackedBlockEntityPayload {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackedBlockEntityPayload {
    component "LvcTrackedBlockEntityPayload.java::<b>LvcTrackedBlockEntityPayload()</b>" <<FunctionLevel>> as m_1
    component "LvcTrackedBlockEntityPayload.java::<b>describeStored()</b>" <<FunctionLevel>> as m_2
    component "LvcTrackedBlockEntityPayload.java::<b>describeTracked()</b>" <<FunctionLevel>> as m_3
    component "LvcTrackedBlockEntityPayload.java::<b>describeWorld()</b>" <<FunctionLevel>> as m_4
    component "LvcTrackedBlockEntityPayload.java::<b>matches()</b>" <<FunctionLevel>> as m_5
    component "LvcTrackedBlockEntityPayload.java::<b>trackedContent()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "encodeBlockEntity()" as ext_2
cloud "objectId()" as ext_1

m_2 <--> m_3
m_2 <--> m_6
m_3 --> ext_1
m_4 <--> m_3
m_4 <--> m_6
m_5 <--> m_6
m_6 --> ext_2
m_6 <--> m_6
@enduml
```

PlantUML sources: [light theme](LvcTrackedBlockEntityPayload_decomposition_light.puml) · [dark theme](LvcTrackedBlockEntityPayload_decomposition_dark.puml)

---

## LvcTrackedBlockEntityPayload (Constructor)

### Signature
```java
private LvcTrackedBlockEntityPayload()
```

### Description
Private no-op constructor that keeps the utility class non-instantiable.

### Parameters
None.

### Returns
`LvcTrackedBlockEntityPayload` instance.

---

## matches

### Signature
```java
public static boolean matches(Level world, BlockPos blockPos, @Nullable byte[] expectedNbt) throws IOException
```

### Description
Projects both sides to tracked inventory content and compares them with `Arrays.equals`. A world position without a block entity matches only when the stored payload has no tracked items; otherwise the stored canonical NBT and the live block entity are each reduced to a compound holding only the projected `Items` list, so unrelated NBT such as custom names or locks is ignored. Malformed stored NBT or a serialization failure surfaces as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | World that owns the block entity; queried through `getBlockEntity`. |
| `blockPos` | `BlockPos` | Position of the block entity to compare. |
| `expectedNbt` | `byte[]` | Canonical block-entity NBT from the chunk record, or `null` when the stored position had no block entity. |

### Returns
`true` when the tracked inventory content is equal, including the case where both sides have none.

---

## describeWorld

### Signature
```java
public static String describeWorld(Level world, BlockPos blockPos) throws IOException
```

### Description
Renders the world side for a mismatch message: `<missing block entity>` when `world.getBlockEntity(blockPos)` is null, otherwise the object id (`sha256:<hex>`) of the tracked content, or `<no tracked inventory>` when the block entity holds no tracked items. The NBT is obtained from `saveWithFullMetadata(world.registryAccess())` and canonicalized, so position tags do not affect the hash.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | World that owns the block entity. |
| `blockPos` | `BlockPos` | Position to describe. |

### Returns
Display string, never null.

---

## describeStored

### Signature
```java
public static String describeStored(@Nullable byte[] canonicalNbt) throws IOException
```

### Description
Renders the stored side without touching the world: `<no tracked inventory>` when the payload is null or projects to nothing, otherwise the object id (`sha256:<hex>`) of the tracked content. It uses the same projection and formatting as `describeWorld`, so the two strings are directly comparable in a mismatch message.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `canonicalNbt` | `byte[]` | Canonical block-entity NBT from the chunk, or `null`. |

### Returns
Display string, never null.

---

## trackedContent (byte[])

### Signature
```java
@Nullable
private static byte[] trackedContent(@Nullable byte[] canonicalNbt) throws IOException
```

### Description
Null-in/null-out projection for stored payloads: returns `null` for null, otherwise `LvcChunkCodec.encodeTrackedBlockEntityContent(canonicalNbt)`, which returns `null` when the block entity's projected inventory is empty. NBT decoding and re-encoding can throw `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `canonicalNbt` | `byte[]` | Canonical NBT to project, or `null`. |

### Returns
Tracked-content NBT, or `null` when there is nothing tracked.

---

## trackedContent (Level, BlockEntity)

### Signature
```java
@Nullable
private static byte[] trackedContent(Level world, BlockEntity blockEntity) throws IOException
```

### Description
Serializes the live block entity with `blockEntity.saveWithFullMetadata(world.registryAccess())`, canonicalizes it with `LvcCanonicalNbt.encodeBlockEntity` (which strips the `x`, `y`, `z` tags), and delegates to the byte-array projection. Serialization and NBT encoding can throw `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | World whose registry access is passed to `saveWithFullMetadata`. |
| `blockEntity` | `BlockEntity` | Live block entity to project; non-null. |

### Returns
Tracked-content NBT, or `null` when the block entity tracks no items.

---

## describeTracked

### Signature
```java
private static String describeTracked(@Nullable byte[] trackedNbt)
```

### Description
Maps a tracked-content payload to its display form: `<no tracked inventory>` for null, otherwise `LvcChunkStore.objectId(trackedNbt)` (`sha256:<hex>`). Both public describe methods funnel through it, so stored and world strings use the same format.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `trackedNbt` | `byte[]` | Tracked-content NBT, or `null`. |

### Returns
Display string, never null.

---

## See Also

- **Software Detailed Design:** [LvcTrackedBlockEntityPayload_SDD.md](./LvcTrackedBlockEntityPayload_SDD.md)
