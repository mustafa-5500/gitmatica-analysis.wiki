# LvcBinaryIO

> **Software Detailed Documentation:** [LvcBinaryIO_SDD.md](./LvcBinaryIO_SDD.md)  
> **Source File:** [LvcBinaryIO.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcBinaryIO.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcBinaryIO (Constructor)](#lvcbinaryio-constructor)
- [writeUnsignedVarInt](#writeunsignedvarint)
- [readUnsignedVarInt](#readunsignedvarint)
- [writeSignedVarInt](#writesignedvarint)
- [readSignedVarInt](#readsignedvarint)
- [See Also](#see-also)


## Usage

`LvcBinaryIO` is the package-private varint codec shared by [`LvcChunkCodec`](./LvcChunkCodec.md) and `LvcHashIndexCodec`: the chunk codec uses the unsigned pair for lengths and strings, while the hash-index codec uses the unsigned pair for counts and the signed pair for delta-encoded chunk coordinates, so the two binary formats stay compatible without duplicated code. It is invisible outside `me.arnavpmr.lvc.storage`: the class and its four methods have default access, take the stream explicitly, and hold no state. Writers reject negative unsigned values with `IllegalArgumentException`; readers report malformed or overlong input as `IOException` prefixed with the caller's `payloadName`, and both readers consume at most five 7-bit groups.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBinaryIO.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcBinaryIO.java
skinparam packageStyle rectangle

rectangle "LvcBinaryIO.java" <<FileLevel>> as file_LvcBinaryIO {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcBinaryIO {
    component "LvcBinaryIO.java::<b>LvcBinaryIO()</b>" <<FunctionLevel>> as m_1
    component "LvcBinaryIO.java::<b>readSignedVarInt()</b>" <<FunctionLevel>> as m_2
    component "LvcBinaryIO.java::<b>readUnsignedVarInt()</b>" <<FunctionLevel>> as m_3
    component "LvcBinaryIO.java::<b>writeSignedVarInt()</b>" <<FunctionLevel>> as m_4
    component "LvcBinaryIO.java::<b>writeUnsignedVarInt()</b>" <<FunctionLevel>> as m_5
  }
}

@enduml
```

PlantUML sources: [light theme](LvcBinaryIO_decomposition_light.puml) · [dark theme](LvcBinaryIO_decomposition_dark.puml)

---

## LvcBinaryIO (Constructor)

### Signature
```java
private LvcBinaryIO()
```

### Description
Private no-op constructor that prevents instantiation of this static utility.

### Parameters
None.

### Returns
`LvcBinaryIO` instance.

---

## writeUnsignedVarInt

### Signature
```java
static void writeUnsignedVarInt(DataOutputStream out, int value) throws IOException
```

### Description
Writes `value` as little-endian base-128 groups, seven bits per byte, setting the high bit on every byte that has further groups; zero is the single byte `0x00`. A negative `value` is rejected with `IllegalArgumentException("varuint must not be negative")` before anything is written. Bytes are written straight to `out` and not flushed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `out` | `DataOutputStream` | Destination stream; non-null and open. |
| `value` | `int` | Non-negative value to encode; the full non-negative `int` range is accepted. |

### Returns
`void`

---

## readUnsignedVarInt

### Signature
```java
static int readUnsignedVarInt(DataInputStream in, String payloadName) throws IOException
```

### Description
Accumulates at most five 7-bit groups into an `int`, returning as soon as a byte without the continuation bit is read. Encodings whose fifth byte still has the continuation bit throw `IOException(payloadName + " varuint is too long")`, and a stream that ends mid-value throws `EOFException` from `readUnsignedByte`. Only the length is guarded: a non-canonical overlong encoding can shift bits past 31 and yield a negative result.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `in` | `DataInputStream` | Source stream positioned at the first group; non-null. |
| `payloadName` | `String` | Label for error messages, such as `"LVC chunk"` or `"LVC hash index"`. |

### Returns
`int`  -  decoded value; negative only when an invalid overlong encoding overflowed the `int`.

---

## writeSignedVarInt

### Signature
```java
static void writeSignedVarInt(DataOutputStream out, int value) throws IOException
```

### Description
Writes `value` as a signed, sign-extended base-128 varint (LEB128 two's complement, not zig-zag): it stops when the remaining shifted value is `0` with the sign bit clear or `-1` with the sign bit set. Every `int`, including `Integer.MIN_VALUE`, round-trips through `readSignedVarInt`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `out` | `DataOutputStream` | Destination stream; non-null and open. |
| `value` | `int` | Any signed value. |

### Returns
`void`

---

## readSignedVarInt

### Signature
```java
static int readSignedVarInt(DataInputStream in, String payloadName) throws IOException
```

### Description
Reads up to five 7-bit groups and, when the final group carries the sign bit and fewer than five groups were read, sign-extends the result with `value |= -1 << shift`. A sixth group throws `IOException(payloadName + " varint is too long")`, and a truncated stream throws `EOFException`. Five-group encodings are not sign-extended, which is correct for every value `writeSignedVarInt` produces.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `in` | `DataInputStream` | Source stream positioned at the first group; non-null. |
| `payloadName` | `String` | Label for error messages, such as `"LVC chunk"` or `"LVC hash index"`. |

### Returns
`int`  -  decoded signed value.

---

## See Also

- **Software Detailed Design:** [LvcBinaryIO_SDD.md](./LvcBinaryIO_SDD.md)
