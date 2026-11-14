# LvcCanonicalNbt — Software Detailed Design

> **API Documentation:** [LvcCanonicalNbt.md](./LvcCanonicalNbt.md)  
> **Source File:** [LvcCanonicalNbt.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcCanonicalNbt.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `encodeBlockEntity()`](#5-encodeblockentity)
- [6. `encodeUnnamed()`](#6-encodeunnamed)
- [7. `decodeUnnamedCompound()`](#7-decodeunnamedcompound)
- [8. `writePayload()`](#8-writepayload)
- [9. `writeCompoundPayload()`](#9-writecompoundpayload)
- [10. `writeListPayload()`](#10-writelistpayload)


## Usage

Capture readers call `encodeBlockEntity` for every block entity they read, and [`LvcEntityNbt`](../util/LvcEntityNbt.md) calls `encodeUnnamed` for entity payloads before those bytes are hashed or embedded in an LVC chunk. [`LvcChunkCodec`](./LvcChunkCodec.md) calls `decodeUnnamedCompound` when it needs to inspect stored block-entity NBT for tracked inventory content, and the world applier calls it when restoring tracked data. All methods are static and synchronous, keep no shared state, and operate on the caller's tags; the caller must not mutate a tag while it is being encoded.

---

## 1. Overview

LVC hashes chunk content to decide whether a save has changed and to address objects in the store. Minecraft's default compound serialization writes entries in the compound's internal map order, so the same logical block entity could serialize to different bytes in two sessions and produce a spurious new object. `LvcCanonicalNbt` removes that nondeterminism: `writeCompoundPayload` sorts keys before writing, `writeListPayload` enforces a single element type, and `encodeBlockEntity` strips the `x`, `y`, and `z` position keys so placement does not affect the hash. The result is a canonical form where equal content yields equal bytes.

The wire form is an unnamed root tag: one id byte followed by the payload, with no root-name length. That is exactly what `NbtIo.readAnyTag` expects, so `decodeUnnamedCompound` can parse it directly with `NbtAccounter.unlimitedHeap()`. Encoding recurses through compounds and lists, delegating primitive and array payloads to `Tag.write`. Constraints are inherited from NBT and `DataOutput`: a compound key longer than 65535 modified-UTF-8 bytes fails in `writeUTF`, mixed-type lists are rejected, and the decoder accepts only a compound root while not checking for trailing bytes after that root. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCanonicalNbt.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.storage;
```

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.DataInputStream;
import java.io.DataOutput;
import java.io.DataOutputStream;
import java.io.IOException;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Objects;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.nbt.NbtAccounter;
import net.minecraft.nbt.NbtIo;
import net.minecraft.nbt.ListTag;
import net.minecraft.nbt.Tag;
```

- `java.io` (`ByteArrayInputStream`, `ByteArrayOutputStream`, `DataInputStream`, `DataOutputStream`, `DataOutput`, `IOException`) — in-memory buffers, big-endian primitive output, and decode input.
- `java.util` (`ArrayList`, `Collections`, `List`, `Objects`) — a mutable sorted key list, sorting, and null guards.
- Minecraft NBT (`CompoundTag`, `ListTag`, `Tag`) — the tag model being canonicalized.
- `NbtIo` and `NbtAccounter` — reading the unnamed root payload back into a `CompoundTag` with no size quota.

---

## 3. Class Declaration

```java
public final class LvcCanonicalNbt
{
```

`final` with only static methods and a private constructor: a non-instantiable codec namespace with no configuration and no lifecycle.

---

## 4. Constructor

```java
private LvcCanonicalNbt()
```

Empty private constructor that prevents instantiation; all behavior is reached through the static encode and decode methods.

---

## 5. `encodeBlockEntity()`

```java
public static byte[] encodeBlockEntity(CompoundTag blockEntityTag) throws IOException
```

Null-checks the tag, calls `blockEntityTag.copy()`, and removes the `x`, `y`, and `z` keys from that copy before passing it to `encodeUnnamed`. Removing the position is what makes an identical chest or sign encode to the same hash regardless of where it stands; the original tag passed by the capture reader is left untouched. The method does not remove `id`, `Items`, `components`, or any other content, so those fields still contribute to the hash. `IOException` comes from the shared encoder, most commonly from an over-long key or a mixed-type list.

---

## 6. `encodeUnnamed()`

```java
public static byte[] encodeUnnamed(Tag tag) throws IOException
```

Null-checks the tag, creates a `ByteArrayOutputStream`, and wraps it in a `DataOutputStream` inside try-with-resources. It writes `tag.getId()` as one byte and then calls `writePayload` for the body, producing an unnamed root: `CompoundTag` becomes id `10` followed by sorted entries and a `TAG_END` terminator. No name length or name bytes are written, which matches the `NbtIo.readAnyTag` input format and keeps the encoding compact. The buffer's byte array is returned after the stream closes; the caller owns the array.

---

## 7. `decodeUnnamedCompound()`

```java
public static CompoundTag decodeUnnamedCompound(byte[] bytes) throws IOException
```

Null-checks the array and opens a `DataInputStream` over it. `NbtIo.readAnyTag(input, NbtAccounter.unlimitedHeap())` reads one unnamed root tag, and the result is returned when it is a `CompoundTag`; any other root type throws `IOException("LVC canonical NBT payload is not a compound tag")`. `unlimitedHeap()` disables NBT size limits, which is acceptable because the bytes come from LVC's own object store rather than from a remote peer. The method reads exactly one tag and performs no trailing-byte check, so extra bytes after a valid root are silently ignored.

---

## 8. `writePayload()`

```java
private static void writePayload(Tag tag, DataOutput output) throws IOException
```

Type dispatch for the canonical form. A `CompoundTag` goes to `writeCompoundPayload`, a `ListTag` goes to `writeListPayload`, and every other subtype — numeric tags, strings, arrays, and so on — delegates to `tag.write(output)`. `Tag.write` emits only the payload, so the caller is responsible for the id byte; `writePayload` never writes a name or an id. This is also the recursion point for nested compounds and lists.

---

## 9. `writeCompoundPayload()`

```java
private static void writeCompoundPayload(CompoundTag tag, DataOutput output) throws IOException
```

Copies `tag.keySet()` into an `ArrayList`, sorts it with `Collections.sort` (natural `String` order, not locale collation), and writes each entry as value-id byte, `output.writeUTF(key)`, and recursive payload. Sorting at every nesting level is what makes the byte stream independent of the compound's internal map order. A null value from `tag.get(key)` is skipped defensively; a valid compound does not expose such an entry. After all entries, a single `TAG_END` byte terminates the compound. Keys longer than 65535 bytes in modified UTF-8 make `writeUTF` throw `UTFDataFormatException`, which propagates as `IOException`.

---

## 10. `writeListPayload()`

```java
private static void writeListPayload(ListTag tag, DataOutput output) throws IOException
```

Selects the element type from the first element, or `TAG_END` when the list is empty, and writes that type byte followed by `output.writeInt(tag.size())` as a four-byte big-endian count. For each element it verifies `value.getId() == elementType` before writing the element payload; a mismatch throws `IOException("Mixed-type NBT lists are not supported by LVC canonical NBT")`. Empty lists therefore serialize as type `0` with count `0`, the conventional empty-list representation. Because each element is written without its own id, the single list type byte carries all element typing information.
