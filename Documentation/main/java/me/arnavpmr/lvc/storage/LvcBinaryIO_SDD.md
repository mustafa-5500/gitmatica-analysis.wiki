# LvcBinaryIO — Software Detailed Design

> **API Documentation:** [LvcBinaryIO.md](./LvcBinaryIO.md)  
> **Source File:** [LvcBinaryIO.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcBinaryIO.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `writeUnsignedVarInt()`](#5-writeunsignedvarint)
- [6. `readUnsignedVarInt()`](#6-readunsignedvarint)
- [7. `writeSignedVarInt()`](#7-writesignedvarint)
- [8. `readSignedVarInt()`](#8-readsignedvarint)


## Usage

`LvcChunkCodec` and `LvcHashIndexCodec` call these four package-private methods whenever they need a compact length, count, or coordinate, which keeps both binary formats byte-compatible and lets either codec evolve without duplicating varint code. The class is stateless, has no lifecycle, and is used only from the same tick-thread code paths that own the streams; it is not visible outside `me.arnavpmr.lvc.storage`.

---

## 1. Overview

`LvcBinaryIO` is the shared variable-length integer layer for the storage package's binary formats. It provides unsigned and signed LEB128-style encodings over `DataInputStream`/`DataOutputStream`: seven payload bits per byte, low groups first, with the high bit marking continuation. The signed variant carries two's-complement sign information in the final group rather than zig-zag mapping, so small negative numbers such as `-1` encode as a single `0x7F` byte and `Integer.MIN_VALUE` needs five.

The class exists so the two codecs cannot disagree about the wire format, and so malformed input has one consistent failure mode. Writers validate only the unsigned domain - a negative value is a programming error and throws `IllegalArgumentException` - while readers guard the encoded length: at most five groups are accepted, after which a continuation bit produces an `IOException` that names the payload via the caller-supplied `payloadName` (`"LVC chunk"` or `"LVC hash index"`). Truncated streams are reported by the underlying `readUnsignedByte` as `EOFException`.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBinaryIO.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.storage;
```

```java
import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.IOException;
```

- `java.io.DataInputStream`, `java.io.DataOutputStream`  -  the byte-stream contract both codecs already use.
- `java.io.IOException`  -  declared on all four methods because stream reads and writes can fail.

---

## 3. Class Declaration

```java
final class LvcBinaryIO
{
```

Package-private and `final`: a static helper that no other package can reach and no subclass can extend. The private constructor removes the implicit public one.

---

## 4. Constructor

```java
private LvcBinaryIO()
```

Empty private constructor; the class is never instantiated and holds no state.

---

## 5. `writeUnsignedVarInt()`

```java
static void writeUnsignedVarInt(DataOutputStream out, int value) throws IOException
```

Rejects `value < 0` with `IllegalArgumentException("varuint must not be negative")` before writing anything. Otherwise it loops while `(value & ~0x7F) != 0`, writing `(value & 0x7F) | 0x80` and shifting `value >>>= 7`, then writes the final group without the high bit. Zero therefore encodes as `0x00` and 300 as `0xAC 0x02`. The encoding is canonical because the loop stops as soon as the remaining value fits in seven bits; no flush is performed on `out`.

---

## 6. `readUnsignedVarInt()`

```java
static int readUnsignedVarInt(DataInputStream in, String payloadName) throws IOException
```

Accumulates `value |= (next & 0x7F) << shift` with `shift` starting at 0 and growing by 7, returning as soon as a byte without `0x80` arrives. The loop condition `shift < 35` bounds the input to five groups; if the fifth byte still has the continuation bit set, the loop exits and the method throws `IOException(payloadName + " varuint is too long")`. There is no canonical-form or range check, so an overlong encoding whose high bits overflow the `int` is returned as a negative number instead of being rejected.

---

## 7. `writeSignedVarInt()`

```java
static void writeSignedVarInt(DataOutputStream out, int value) throws IOException
```

Uses a do-while that extracts `next = value & 0x7F`, shifts `value >>= 7` arithmetically, and decides whether more bytes are needed: a group is final when the remaining value is `0` and `next`'s `0x40` sign bit is clear, or when the remaining value is `-1` and the sign bit is set. Non-final groups get `0x80`. This is two's-complement LEB128, not zig-zag: `-1` is a single `0x7F`, `64` is `0xC0 0x00` (because a lone `0x40` would read back as `-64`), and `Integer.MIN_VALUE` takes five groups. All `int` values are accepted.

---

## 8. `readSignedVarInt()`

```java
static int readSignedVarInt(DataInputStream in, String payloadName) throws IOException
```

Reads groups in a do-while, checking `shift >= 35` before each read so a continuation bit on the fifth byte throws `IOException(payloadName + " varint is too long")`. After the last group it sign-extends only when `shift < 32` and the final group's `0x40` bit is set, using `value |= -1 << shift`; five-group values are left as-is because the accumulated bits already cover the full 32-bit range. Truncated input throws `EOFException` from `readUnsignedByte`.
