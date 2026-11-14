# LvcHashIndexCodec — Software Detailed Design

> **API Documentation:** [LvcHashIndexCodec.md](./LvcHashIndexCodec.md)  
> **Source File:** [LvcHashIndexCodec.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcHashIndexCodec.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `defaultIndexPath()`](#6-defaultindexpath)
- [7. `write()`](#7-write)
- [8. `read()`](#8-read)
- [9. `encode()`](#9-encode)
- [10. `decode()`](#10-decode)
- [11. `objectId()`](#11-objectid)
- [12. `objectHashBytes()`](#12-objecthashbytes)
- [13. `sortRefs()`](#13-sortrefs)
- [14. `readHashBytes()`](#14-readhashbytes)
- [15. `writeVarUInt()`](#15-writevaruint)
- [16. `readVarUInt()`](#16-readvaruint)
- [17. `writeVarInt()`](#17-writevarint)
- [18. `readVarInt()`](#18-readvarint)
- [19. `isLowercaseHex()`](#19-islowercasehex)
- [20. `HashRefs()`](#20-hashrefs)
- [21. `HashPair()`](#21-hashpair)


## Usage

[`LvcSemanticRepository`](./LvcSemanticRepository.md) writes one hash index per site through `write` while publishing a manifest and decodes the corresponding payloads with `decode` when it hydrates a manifest from the working tree or from a commit. `encode` and `decode` are also called directly by storage tests to verify round trips without touching disk. The class is stateless and static-only: it performs synchronous filesystem work on the calling thread, keeps no cache, and does no locking, so the surrounding commit operation must be serialized by its caller.

---

## 1. Overview

`LvcHashIndexCodec` owns the binary format of the per-site hash index, which is the authoritative mapping from LVC chunk coordinates to object ids. Each entry stores two SHA-256 ids: the full-content hash used as the object-store key, and the tracked-content hash used to decide whether a save changed anything the project tracks. Keeping both in one file lets a manifest reference chunks without embedding thousands of hash strings in JSON.

The format is deliberately deterministic and compact. Entries are sorted by `LvcChunkCoordinate` (x, then y, then z) and coordinates are stored as signed varint deltas from the previous entry, so equal map content always produces identical bytes regardless of map iteration order. The file starts with an eight-byte magic value and an unsigned varint entry count; each entry then carries three deltas and two raw 32-byte digests. The decoder is strict: it validates the magic, rejects duplicate coordinates, rejects truncated digests, and requires the payload to end exactly after the last entry.

Nested types:

- `HashRefs` — immutable pair of full-hash and tracked-hash maps returned by `read` and `decode`.
- `HashPair` — private sort-time holder pairing the two hashes for one coordinate while `encode` walks its sorted map.

---

## Decomposition Diagram

Function-level call decomposition for `LvcHashIndexCodec.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcHashIndexCodec.java
skinparam packageStyle rectangle

rectangle "LvcHashIndexCodec.java" <<FileLevel>> as file_LvcHashIndexCodec {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcHashIndexCodec {
    component "LvcHashIndexCodec.java::<b>HashPair()</b>" <<FunctionLevel>> as m_1
    component "LvcHashIndexCodec.java::<b>HashRefs()</b>" <<FunctionLevel>> as m_2
    component "LvcHashIndexCodec.java::<b>LvcHashIndexCodec()</b>" <<FunctionLevel>> as m_3
    component "LvcHashIndexCodec.java::<b>decode()</b>" <<FunctionLevel>> as m_4
    component "LvcHashIndexCodec.java::<b>defaultIndexPath()</b>" <<FunctionLevel>> as m_5
    component "LvcHashIndexCodec.java::<b>encode()</b>" <<FunctionLevel>> as m_6
    component "LvcHashIndexCodec.java::<b>isLowercaseHex()</b>" <<FunctionLevel>> as m_7
    component "LvcHashIndexCodec.java::<b>objectHashBytes()</b>" <<FunctionLevel>> as m_8
    component "LvcHashIndexCodec.java::<b>objectId()</b>" <<FunctionLevel>> as m_9
    component "LvcHashIndexCodec.java::<b>read()</b>" <<FunctionLevel>> as m_10
    component "LvcHashIndexCodec.java::<b>readHashBytes()</b>" <<FunctionLevel>> as m_11
    component "LvcHashIndexCodec.java::<b>readVarInt()</b>" <<FunctionLevel>> as m_12
    component "LvcHashIndexCodec.java::<b>readVarUInt()</b>" <<FunctionLevel>> as m_13
    component "LvcHashIndexCodec.java::<b>sortRefs()</b>" <<FunctionLevel>> as m_14
    component "LvcHashIndexCodec.java::<b>write()</b>" <<FunctionLevel>> as m_15
    component "LvcHashIndexCodec.java::<b>writeVarInt()</b>" <<FunctionLevel>> as m_16
    component "LvcHashIndexCodec.java::<b>writeVarUInt()</b>" <<FunctionLevel>> as m_17
  }
}

cloud "defaultHashIndexPath()" as ext_3
cloud "getValue()" as ext_4
cloud "key()" as ext_1
cloud "parse()" as ext_7
cloud "put()" as ext_2
cloud "readSignedVarInt()" as ext_5
cloud "readUnsignedVarInt()" as ext_6
cloud "writeSignedVarInt()" as ext_8
cloud "writeUnsignedVarInt()" as ext_9

m_4 <--> m_13
m_4 <--> m_12
m_4 --> ext_1
m_4 <--> m_9
m_4 <--> m_11
m_4 --> ext_2
m_4 <--> m_10
m_4 --> m_2
m_5 --> ext_3
m_6 --> m_15
m_6 <--> m_14
m_6 --> m_17
m_6 --> m_16
m_6 <--> m_8
m_6 --> ext_4
m_8 <--> m_7
m_10 <--> m_4
m_12 --> ext_5
m_13 --> ext_6
m_14 --> ext_7
m_14 --> ext_2
m_14 --> m_1
m_14 --> ext_4
m_15 --> m_15
m_15 <--> m_6
m_16 --> ext_8
m_17 --> ext_9
@enduml
```

PlantUML sources: [light theme](LvcHashIndexCodec_decomposition_light.puml) · [dark theme](LvcHashIndexCodec_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.storage;
```

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.EOFException;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Arrays;
import java.util.HexFormat;
import java.util.Map;
import java.util.Objects;
import java.util.TreeMap;
import me.arnavpmr.lvc.model.LvcChunkCoordinate;
import me.arnavpmr.lvc.model.LvcContentFormat;
```

- `java.io` (`ByteArrayInputStream`, `ByteArrayOutputStream`, `DataInputStream`, `DataOutputStream`, `EOFException`, `IOException`) — in-memory buffer plus typed reads and writes for the index payload, including short-read detection.
- `java.nio.file` (`Files`, `Path`) — reading index files, writing them, and creating parent directories.
- `java.util` (`Arrays`, `HexFormat`, `Map`, `Objects`, `TreeMap`) — magic-prefix comparison, lowercase hex conversion, null guards, and coordinate ordering.
- `LvcChunkCoordinate` — parses the `x,y,z` map keys and defines the canonical x/y/z sort order used by delta encoding.
- `LvcContentFormat` — supplies the format tag, directory name, extension, and the shared site-index path rule.

---

## 3. Class Declaration

```java
public final class LvcHashIndexCodec
{
```

`final` with only static members and a private constructor: the class is a non-extendable, non-instantiable codec namespace, not a stateful service.

---

## 4. Instance Fields

```java
public static final String FORMAT;
public static final String INDEXES_DIRECTORY;
public static final String EXTENSION;
public static final String STORAGE_MODE;
private static final byte[] MAGIC;
private static final int HASH_BYTES;
private static final HexFormat HEX;
```

| Field | Type | Description |
|-------|------|-------------|
| `FORMAT` | `String` | Format tag `"lvchash-index-raw-v1"`, copied from `LvcContentFormat.HASH_INDEX_FORMAT` and recorded by repository diagnostics. |
| `INDEXES_DIRECTORY` | `String` | Directory name `"indexes"`, copied from `LvcContentFormat.HASH_INDEX_DIRECTORY`; also used as a commit pathspec by the semantic repository. |
| `EXTENSION` | `String` | Extension `".lvcidx"`, copied from `LvcContentFormat.HASH_INDEX_EXTENSION`. |
| `STORAGE_MODE` | `String` | Constant `"raw"` reported in debug logs when an index is written. |
| `MAGIC` | `byte[]` | File header `{'L', 'V', 'C', 'I', 'D', 'R', '1', 0}`; the trailing zero makes the header an explicit version slot. |
| `HASH_BYTES` | `int` | `32`, the byte length of one SHA-256 digest; drives both digest reads and object-id validation. |
| `HEX` | `HexFormat` | Shared `HexFormat.of()`, which produces and accepts lowercase hex only. |

---

## 5. Constructor

```java
private LvcHashIndexCodec()
```

The constructor is empty and private. It exists only to suppress the implicit public constructor of a static utility class; no initialization or validation happens here.

---

## 6. `defaultIndexPath()`

```java
public static String defaultIndexPath(String siteId)
```

Delegates the entire rule to `LvcContentFormat.defaultHashIndexPath`. That method trims the id, requires a non-empty match for `[A-Za-z0-9._-]+`, and concatenates `indexes/`, the trimmed id, and `.lvcidx`. Null input fails with `NullPointerException`; characters outside the allowed set fail with `IllegalArgumentException`. Keeping the logic in the model class ensures the manifest default and the codec default cannot drift apart.

---

## 7. `write()`

```java
public static void write(Path path, Map<String, String> fullHashes, Map<String, String> trackedHashes) throws IOException
```

Null-checks `path`, then creates the parent directory when `path.getParent()` is non-null. It serializes the maps with `encode` and passes the resulting array to `Files.write`, which truncates an existing file or creates a new one. This is a direct write rather than a temp-file-and-rename, so a process failure mid-call can leave a truncated index; the method also does not lock the file, and concurrent writers to the same site path must be prevented by the caller. `IllegalArgumentException` from `encode` leaves the previously existing file untouched because encoding finishes before the write begins.

---

## 8. `read()`

```java
public static HashRefs read(Path path) throws IOException
```

Null-checks `path`, reads the entire file with `Files.readAllBytes`, and delegates to `decode`. The whole payload is held in memory, which is proportional to the site's chunk count and acceptable for the index sizes LVC produces. A missing file surfaces as `NoSuchFileException` and a directory or permission problem as the corresponding `IOException`; format errors come from `decode`.

---

## 9. `encode()`

```java
public static byte[] encode(Map<String, String> fullHashes, Map<String, String> trackedHashes) throws IOException
```

The encoding sequence is:

1. Require both maps and compare their key sets. Unequal sets throw `IllegalArgumentException("LVC hash index full/tracked hash keys must match")` before any payload is returned.
2. Create a `ByteArrayOutputStream` and write the eight magic bytes.
3. Build the sorted `TreeMap<LvcChunkCoordinate, HashPair>` through `sortRefs`, which parses every key and pairs the two hash values.
4. Write the entry count with `writeVarUInt`.
5. For each sorted entry, write `x - previousX`, `y - previousY`, and `z - previousZ` with `writeVarInt`, then the full and tracked digests through `objectHashBytes`, and advance the previous coordinate.
6. Return the buffer's byte array.

Because the starting coordinate is `(0,0,0)` and entries are sorted by x, y, z, the x delta is never negative while y and z deltas may be. The digest conversion is strict: a value that is not `sha256:` plus 64 lowercase hex characters aborts the call. Memory use is linear in the entry count, and the count is written as an unsigned varint but exposed as a Java `int`.

---

## 10. `decode()`

```java
public static HashRefs decode(byte[] bytes) throws IOException
```

The decoder first checks that the array is at least eight bytes long and that its first eight bytes equal `MAGIC`; otherwise it throws `IOException("Invalid LVC hash index magic")`. It then opens a `DataInputStream` over the region after the magic, reads the unsigned varint count, and loops that many times: three signed deltas are added to the running previous coordinate, the coordinate key is rebuilt with `LvcChunkCoordinate.key()`, and two 32-byte digests are converted back to object ids. Absolute coordinates are reconstructed exactly because deltas are applied in the same sorted order used by the encoder.

Duplicate decoded coordinates throw `IOException("Duplicate LVC hash index coordinate: " + key)`; this also catches two distinct serialized keys that normalize to the same coordinate. A short digest read throws `EOFException`, malformed varints throw `IOException` from `LvcBinaryIO`, and any byte remaining after the declared entries throws `IOException("Trailing bytes after LVC hash index payload")`. The returned `HashRefs` copies the two `TreeMap`s with `Map.copyOf`, so the result is immutable but its iteration order is no longer guaranteed.

---

## 11. `objectId()`

```java
public static String objectId(byte[] hashBytes)
```

Null-checks the array and requires exactly `HASH_BYTES` (32) bytes. Anything else throws `IllegalArgumentException("LVC hash index SHA-256 payload must be 32 bytes")`. The result is `LvcChunkStore.HASH_ALGORITHM + ":" + HEX.formatHex(hashBytes)`, that is, `sha256:` followed by 64 lowercase hex characters.

---

## 12. `objectHashBytes()`

```java
public static byte[] objectHashBytes(String objectId)
```

Null-checks the id and requires the exact prefix `sha256:`. It then checks that the remainder is exactly 64 characters and that `isLowercaseHex` accepts every character; a missing prefix throws `IllegalArgumentException("LVC hash index object id must start with sha256:")`, and any other problem throws the message about a lowercase 64-character SHA-256 hex value. The valid remainder is parsed with `HEX.parseHex`. Uppercase input is deliberately rejected so that one hash has only one textual form.

---

## 13. `sortRefs()`

```java
private static TreeMap<LvcChunkCoordinate, HashPair> sortRefs(Map<String, String> fullHashes, Map<String, String> trackedHashes)
```

Creates a natural-order `TreeMap` and iterates the full-hash entries. Each key is parsed by `LvcChunkCoordinate.parse`, which rejects keys that are not three comma-separated integers. The pair inserted is `(fullHash, trackedHashes.get(key))`; the matching tracked value is guaranteed non-null because `encode` validated key-set equality first. If `put` returns a previous pair, two distinct strings parsed to the same coordinate, and the method throws `IllegalArgumentException("Duplicate LVC hash index coordinate: " + key)`. The returned map is the encoder's sole ordering source.

---

## 14. `readHashBytes()`

```java
private static byte[] readHashBytes(DataInputStream in) throws IOException
```

Calls `readNBytes(HASH_BYTES)` and checks the returned length. A short result, which happens when the file ends inside a digest, throws `EOFException("Unexpected end of LVC hash index SHA-256 payload")`. No hex conversion happens here; `decode` passes the bytes to `objectId`.

---

## 15. `writeVarUInt()`

```java
private static void writeVarUInt(DataOutputStream out, int value) throws IOException
```

Thin wrapper over `LvcBinaryIO.writeUnsignedVarInt`. Negative values are rejected there with `IllegalArgumentException("varuint must not be negative")`; the encoding emits seven bits per byte with a continuation bit until the value is exhausted.

---

## 16. `readVarUInt()`

```java
private static int readVarUInt(DataInputStream in) throws IOException
```

Delegates to `LvcBinaryIO.readUnsignedVarInt` with the payload name `"LVC hash index"`. `LvcBinaryIO` stops after at most five bytes and throws `IOException("LVC hash index varuint is too long")` if the continuation bit is still set, which bounds the work on malformed input.

---

## 17. `writeVarInt()`

```java
private static void writeVarInt(DataOutputStream out, int value) throws IOException
```

Delegates to `LvcBinaryIO.writeSignedVarInt`, which uses the standard signed-varint termination rule based on the sign bit of the final seven-bit group. This is what allows negative coordinate deltas, common for y and z after sorting by x.

---

## 18. `readVarInt()`

```java
private static int readVarInt(DataInputStream in) throws IOException
```

Delegates to `LvcBinaryIO.readSignedVarInt` with the payload name `"LVC hash index"`; over-long input throws `IOException("LVC hash index varint is too long")`. The returned value is the signed delta consumed by `decode`.

---

## 19. `isLowercaseHex()`

```java
private static boolean isLowercaseHex(String value)
```

Iterates the characters and accepts only `0`-`9` and `a`-`f`. It has no null check or length check of its own; callers guarantee a non-null string and separately enforce the 64-character length.

---

## 20. `HashRefs()`

```java
public record HashRefs(Map<String, String> fullHashes, Map<String, String> trackedHashes)
```

Public immutable result type. The compact constructor runs `Map.copyOf` on both components, which rejects null maps and null keys/values with `NullPointerException` and produces immutable maps. It then compares the two key sets and throws `IllegalArgumentException("LVC hash index full/tracked hash keys must match")` if they differ. Accessors are the implicit record accessors; the original map iteration order is not preserved by `Map.copyOf`.

---

## 21. `HashPair()`

```java
private record HashPair(String fullHash, String trackedHash)
```

Private two-value holder used only inside `encode`. It exists so `sortRefs` can return a map value containing both hashes without a second lookup during serialization, and it performs no validation.
