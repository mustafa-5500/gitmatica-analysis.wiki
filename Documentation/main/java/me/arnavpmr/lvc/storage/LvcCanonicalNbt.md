# LvcCanonicalNbt

> **Software Detailed Documentation:** [LvcCanonicalNbt_SDD.md](./LvcCanonicalNbt_SDD.md)  
> **Source File:** [LvcCanonicalNbt.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcCanonicalNbt.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcCanonicalNbt (Constructor)](#lvccanonicalnbt-constructor)
- [encodeBlockEntity](#encodeblockentity)
- [encodeUnnamed](#encodeunnamed)
- [decodeUnnamedCompound](#decodeunnamedcompound)
- [writePayload](#writepayload)
- [writeCompoundPayload](#writecompoundpayload)
- [writeListPayload](#writelistpayload)
- [See Also](#see-also)


## Usage

`LvcCanonicalNbt` turns Minecraft NBT tags into deterministic byte payloads so block-entity and entity content can be hashed and stored in LVC chunk objects. It sorts compound keys, rejects mixed-type lists, and strips the `x`, `y`, and `z` position fields from block entities. Capture readers, [`LvcChunkCodec`](./LvcChunkCodec.md), and [`LvcEntityNbt`](../util/LvcEntityNbt.md) call it before hashing or embedding NBT. All methods are static and operate on caller-owned tags; decoding accepts only a compound root.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCanonicalNbt.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcCanonicalNbt.java
skinparam packageStyle rectangle

rectangle "LvcCanonicalNbt.java" <<FileLevel>> as file_LvcCanonicalNbt {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCanonicalNbt {
    component "LvcCanonicalNbt.java::<b>LvcCanonicalNbt()</b>" <<FunctionLevel>> as m_1
    component "LvcCanonicalNbt.java::<b>decodeUnnamedCompound()</b>" <<FunctionLevel>> as m_2
    component "LvcCanonicalNbt.java::<b>encodeBlockEntity()</b>" <<FunctionLevel>> as m_3
    component "LvcCanonicalNbt.java::<b>encodeUnnamed()</b>" <<FunctionLevel>> as m_4
    component "LvcCanonicalNbt.java::<b>writeCompoundPayload()</b>" <<FunctionLevel>> as m_5
    component "LvcCanonicalNbt.java::<b>writeListPayload()</b>" <<FunctionLevel>> as m_6
    component "LvcCanonicalNbt.java::<b>writePayload()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "remove()" as ext_1
cloud "write()" as ext_2

m_3 --> ext_1
m_3 <--> m_4
m_4 --> m_7
m_5 --> m_7
m_6 --> m_7
m_7 --> m_5
m_7 --> m_6
m_7 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcCanonicalNbt_decomposition_light.puml) · [dark theme](LvcCanonicalNbt_decomposition_dark.puml)

---

## LvcCanonicalNbt (Constructor)

### Signature
```java
private LvcCanonicalNbt()
```

### Description
Private no-op constructor that prevents instantiation of this static codec.

### Parameters
None.

### Returns
`LvcCanonicalNbt` instance.

---

## encodeBlockEntity

### Signature
```java
public static byte[] encodeBlockEntity(CompoundTag blockEntityTag) throws IOException
```

### Description
Copies the supplied block-entity tag, removes the `x`, `y`, and `z` keys from the copy, and encodes the remainder with `encodeUnnamed`. Stripping the position makes the same block entity encode identically wherever it is placed; the caller's tag is not modified.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntityTag` | `CompoundTag` | Block-entity NBT; non-null and not modified. |

### Returns
`byte[]` — canonical unnamed NBT payload without position keys.

---

## encodeUnnamed

### Signature
```java
public static byte[] encodeUnnamed(Tag tag) throws IOException
```

### Description
Writes the root tag id byte followed by the canonical payload, omitting the empty root name used by named-tag encodings. Compound entries are written in sorted key order and lists are type-checked recursively. The returned array is a fresh copy of the encoded bytes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `tag` | `Tag` | Root tag to encode; non-null. |

### Returns
`byte[]` — unnamed NBT payload.

---

## decodeUnnamedCompound

### Signature
```java
public static CompoundTag decodeUnnamedCompound(byte[] bytes) throws IOException
```

### Description
Reads one unnamed root tag with `NbtIo.readAnyTag` and an unlimited `NbtAccounter`, then requires it to be a `CompoundTag`. A non-compound root throws `IOException("LVC canonical NBT payload is not a compound tag")`; malformed NBT propagates as `IOException`. Trailing bytes after the root tag are not checked.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `bytes` | `byte[]` | Unnamed NBT payload produced by `encodeUnnamed` or `encodeBlockEntity`. |

### Returns
`CompoundTag` — decoded compound root.

---

## writePayload

### Signature
```java
private static void writePayload(Tag tag, DataOutput output) throws IOException
```

### Description
Dispatches canonical writing by tag type: compounds go through `writeCompoundPayload`, lists through `writeListPayload`, and every other tag delegates to `tag.write(output)`, which writes the payload without an id or name.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `tag` | `Tag` | Tag whose payload is written. |
| `output` | `DataOutput` | Destination for the payload bytes. |

### Returns
`void`

---

## writeCompoundPayload

### Signature
```java
private static void writeCompoundPayload(CompoundTag tag, DataOutput output) throws IOException
```

### Description
Writes a compound's entries in ascending `String` order: each entry contributes its value id byte, its key via `writeUTF`, and its recursively canonical payload. Null values returned by `tag.get` are skipped defensively, and the payload ends with a `TAG_END` byte.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `tag` | `CompoundTag` | Compound whose entries are written. |
| `output` | `DataOutput` | Destination for the payload bytes. |

### Returns
`void`

---

## writeListPayload

### Signature
```java
private static void writeListPayload(ListTag tag, DataOutput output) throws IOException
```

### Description
Determines the element type from the first element, or `TAG_END` for an empty list, then writes the type byte, the element count as a four-byte integer, and each element's payload. If any element id differs from the first element's id, the method throws `IOException("Mixed-type NBT lists are not supported by LVC canonical NBT")`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `tag` | `ListTag` | Homogeneous list to encode; empty lists are allowed. |
| `output` | `DataOutput` | Destination for the payload bytes. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcCanonicalNbt_SDD.md](./LvcCanonicalNbt_SDD.md)
