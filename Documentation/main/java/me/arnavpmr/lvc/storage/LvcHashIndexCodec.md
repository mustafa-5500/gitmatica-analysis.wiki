# LvcHashIndexCodec

> **Software Detailed Documentation:** [LvcHashIndexCodec_SDD.md](./LvcHashIndexCodec_SDD.md)  
> **Source File:** [LvcHashIndexCodec.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcHashIndexCodec.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcHashIndexCodec (Constructor)](#lvchashindexcodec-constructor)
- [defaultIndexPath](#defaultindexpath)
- [write](#write)
- [read](#read)
- [encode](#encode)
- [decode](#decode)
- [objectId](#objectid)
- [objectHashBytes](#objecthashbytes)
- [sortRefs](#sortrefs)
- [readHashBytes](#readhashbytes)
- [writeVarUInt](#writevaruint)
- [readVarUInt](#readvaruint)
- [writeVarInt](#writevarint)
- [readVarInt](#readvarint)
- [isLowercaseHex](#islowercasehex)
- [HashRefs](#hashrefs)
- [HashPair](#hashpair)
- [See Also](#see-also)


## Usage

`LvcHashIndexCodec` reads and writes the per-site hash-index files that map LVC chunk coordinates to a full-content object id and a tracked-content object id. [`LvcSemanticRepository`](./LvcSemanticRepository.md) writes one index per site through `write` before a commit and decodes the same payloads with `decode` when it hydrates a manifest, while tests use `encode`/`decode` directly for round trips. Every method is static and operates on caller-supplied paths and maps. Both maps passed to `write` or `encode` must have the same key set, and every value must be a `sha256:` object id with a lowercase 64-character hex digest.

---

## Decomposition Diagram

Function-level call decomposition for `LvcHashIndexCodec.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `FORMAT` (`String`) — Hash-index format tag `"lvchash-index-raw-v1"`, copied from `LvcContentFormat.HASH_INDEX_FORMAT`.
- `INDEXES_DIRECTORY` (`String`) — Repository-relative directory `"indexes"` holding per-site index files.
- `EXTENSION` (`String`) — File extension `".lvcidx"` appended to index file names.
- `STORAGE_MODE` (`String`) — Diagnostic label `"raw"` reported by repository debug logging.
- `MAGIC` (`byte[]`) — Eight-byte file header `'L'`, `'V'`, `'C'`, `'I'`, `'D'`, `'R'`, `'1'`, `0`.
- `HASH_BYTES` (`int`) — `32`, the raw SHA-256 digest length stored for each object id.
- `HEX` (`HexFormat`) — Shared `HexFormat.of()` used for lowercase hex conversion.

---

## LvcHashIndexCodec (Constructor)

### Signature
```java
private LvcHashIndexCodec()
```

### Description
Private no-op constructor that keeps this static codec from being instantiated.

### Parameters
None.

### Returns
`LvcHashIndexCodec` instance.

---

## defaultIndexPath

### Signature
```java
public static String defaultIndexPath(String siteId)
```

### Description
Delegates to `LvcContentFormat.defaultHashIndexPath`, which trims the id, requires it to match `[A-Za-z0-9._-]+`, and returns `indexes/<siteId>.lvcidx`. Null or unsafe ids fail before a path is built.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `siteId` | `String` | Site identifier from the manifest; non-null and restricted to letters, digits, `.`, `_`, and `-`. |

### Returns
`String` — repository-relative path of the site's hash index.

---

## write

### Signature
```java
public static void write(Path path, Map<String, String> fullHashes, Map<String, String> trackedHashes) throws IOException
```

### Description
Creates the parent directory when the path has one, then writes `encode(fullHashes, trackedHashes)` to `path` with `Files.write`. The write is a direct truncate-and-write rather than an atomic temp-file swap, so an interrupted call can leave a partial index; callers serialize repository writes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Destination index file; non-null. |
| `fullHashes` | `Map<String, String>` | Coordinate-keyed full-content object ids; same key set as `trackedHashes`. |
| `trackedHashes` | `Map<String, String>` | Coordinate-keyed tracked-content object ids; same key set as `fullHashes`. |

### Returns
`void`

---

## read

### Signature
```java
public static HashRefs read(Path path) throws IOException
```

### Description
Reads the whole file with `Files.readAllBytes` and passes it to `decode`. A missing or unreadable file propagates as an `IOException`; a malformed payload is rejected by `decode`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Index file to read; non-null. |

### Returns
`HashRefs` — decoded full and tracked hash maps.

---

## encode

### Signature
```java
public static byte[] encode(Map<String, String> fullHashes, Map<String, String> trackedHashes) throws IOException
```

### Description
Serializes the two hash maps into the index wire format: magic header, entry count as an unsigned varint, then coordinate-sorted entries with delta-encoded coordinates and two raw 32-byte digests each. Equal key sets are required (`IllegalArgumentException` otherwise), and every hash value is validated by `objectHashBytes`. Sorting by `LvcChunkCoordinate` makes the output deterministic for a given map content.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fullHashes` | `Map<String, String>` | Coordinate keys of the form `x,y,z` mapped to full-content object ids. |
| `trackedHashes` | `Map<String, String>` | Same coordinate keys mapped to tracked-content object ids. |

### Returns
`byte[]` — complete index payload beginning with `MAGIC`.

---

## decode

### Signature
```java
public static HashRefs decode(byte[] bytes) throws IOException
```

### Description
Validates the magic header, reads the entry count, reconstructs absolute coordinates from the signed varint deltas, and reads a full and a tracked 32-byte digest per entry. Duplicate coordinates, truncated digests, malformed varints, and trailing bytes are all rejected with `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `bytes` | `byte[]` | Complete index payload, including the eight-byte magic header. |

### Returns
`HashRefs` — immutable full and tracked hash maps with identical key sets.

---

## objectId

### Signature
```java
public static String objectId(byte[] hashBytes)
```

### Description
Formats a raw SHA-256 digest as `sha256:<hex>`. The array must be exactly `HASH_BYTES` (32) long; any other length throws `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `hashBytes` | `byte[]` | Raw 32-byte SHA-256 digest; non-null. |

### Returns
`String` — object id in `sha256:<64 lowercase hex>` form.

---

## objectHashBytes

### Signature
```java
public static byte[] objectHashBytes(String objectId)
```

### Description
Parses an object id back into its 32 digest bytes. The id must start with `sha256:` followed by exactly 64 lowercase hex characters; a missing prefix, wrong length, or uppercase/non-hex character throws `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `objectId` | `String` | Object id to parse; non-null. |

### Returns
`byte[]` — the raw 32-byte SHA-256 digest.

---

## sortRefs

### Signature
```java
private static TreeMap<LvcChunkCoordinate, HashPair> sortRefs(Map<String, String> fullHashes, Map<String, String> trackedHashes)
```

### Description
Parses every full-hash key with `LvcChunkCoordinate.parse`, pairs it with the tracked hash at the same key, and inserts the pair into a `TreeMap` ordered by coordinate (x, then y, then z). Two different keys that parse to the same coordinate are rejected with `IllegalArgumentException`, and a malformed key fails during parsing.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fullHashes` | `Map<String, String>` | Full-content ids keyed by coordinate string. |
| `trackedHashes` | `Map<String, String>` | Tracked-content ids keyed by the same coordinate strings. |

### Returns
`TreeMap<LvcChunkCoordinate, HashPair>` — entries in canonical coordinate order.

---

## readHashBytes

### Signature
```java
private static byte[] readHashBytes(DataInputStream in) throws IOException
```

### Description
Reads exactly `HASH_BYTES` bytes for one digest. A short read throws `EOFException` with a message naming the hash payload.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `in` | `DataInputStream` | Stream positioned at a stored digest. |

### Returns
`byte[]` — the 32 digest bytes.

---

## writeVarUInt

### Signature
```java
private static void writeVarUInt(DataOutputStream out, int value) throws IOException
```

### Description
Delegates to `LvcBinaryIO.writeUnsignedVarInt`, which writes a base-128 varint and rejects negative values with `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `out` | `DataOutputStream` | Destination stream. |
| `value` | `int` | Non-negative value to encode. |

### Returns
`void`

---

## readVarUInt

### Signature
```java
private static int readVarUInt(DataInputStream in) throws IOException
```

### Description
Delegates to `LvcBinaryIO.readUnsignedVarInt` with the payload name `"LVC hash index"`, so an over-long varint is reported as `LVC hash index varuint is too long`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `in` | `DataInputStream` | Stream positioned at an unsigned varint. |

### Returns
`int` — decoded value.

---

## writeVarInt

### Signature
```java
private static void writeVarInt(DataOutputStream out, int value) throws IOException
```

### Description
Delegates to `LvcBinaryIO.writeSignedVarInt`, which writes a signed base-128 varint suitable for coordinate deltas.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `out` | `DataOutputStream` | Destination stream. |
| `value` | `int` | Signed value to encode. |

### Returns
`void`

---

## readVarInt

### Signature
```java
private static int readVarInt(DataInputStream in) throws IOException
```

### Description
Delegates to `LvcBinaryIO.readSignedVarInt` with the payload name `"LVC hash index"`, so an over-long varint is reported as `LVC hash index varint is too long`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `in` | `DataInputStream` | Stream positioned at a signed varint. |

### Returns
`int` — decoded signed delta.

---

## isLowercaseHex

### Signature
```java
private static boolean isLowercaseHex(String value)
```

### Description
Returns `true` only when every character is `0`-`9` or `a`-`f`; uppercase letters and all other characters are rejected.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `String` | Hex text to check; assumed non-null by callers. |

### Returns
`boolean` — `true` for a non-empty lowercase hex string.

---

## HashRefs

### Signature
```java
public record HashRefs(Map<String, String> fullHashes, Map<String, String> trackedHashes)
```

### Description
Immutable result of `read` and `decode`. The compact constructor copies both maps with `Map.copyOf` and rejects null maps, null entries, or unequal key sets with `NullPointerException`/`IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fullHashes` | `Map<String, String>` | Coordinate-keyed full-content object ids. |
| `trackedHashes` | `Map<String, String>` | Coordinate-keyed tracked-content object ids. |

### Returns
`HashRefs` record instance.

---

## HashPair

### Signature
```java
private record HashPair(String fullHash, String trackedHash)
```

### Description
Private sort-time holder that keeps a coordinate's full and tracked object ids together while `encode` walks the sorted map. It performs no validation.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fullHash` | `String` | Full-content object id for the coordinate. |
| `trackedHash` | `String` | Tracked-content object id for the coordinate. |

### Returns
`HashPair` record instance.

---

## See Also

- **Software Detailed Design:** [LvcHashIndexCodec_SDD.md](./LvcHashIndexCodec_SDD.md)
