# LvcChunkStore

> **Software Detailed Documentation:** [LvcChunkStore_SDD.md](./LvcChunkStore_SDD.md)  
> **Source File:** [LvcChunkStore.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcChunkStore.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcChunkStore (Constructor)](#lvcchunkstore-constructor)
- [writeObjectIfMissing](#writeobjectifmissing)
- [readObject](#readobject)
- [objectPath](#objectpath)
- [objectRepositoryPath](#objectrepositorypath)
- [objectId](#objectid)
- [sha256Hex](#sha256hex)
- [objectHex](#objecthex)
- [isLowercaseHex](#islowercasehex)
- [See Also](#see-also)


## Usage

`LvcChunkStore` defines where LVC chunk objects live and what identifies them: an object id is `sha256:<64 lowercase hex>` and its file is `objects/sha256/<first two hex>/<hex>.lvcchunk` under the repository root. Captures and merges write objects through `writeObjectIfMissing` after computing the id with `objectId`, readers resolve either a `Path` (`objectPath`) or the repository-relative path used by git tree reads (`objectRepositoryPath`), and pruning code works from ids alone. The class is a stateless static utility that is never instantiated; because ids are content-addressed, callers must pass the bytes whose hash produced the id.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChunkStore.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcChunkStore.java
skinparam packageStyle rectangle

rectangle "LvcChunkStore.java" <<FileLevel>> as file_LvcChunkStore {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcChunkStore {
    component "LvcChunkStore.java::<b>LvcChunkStore()</b>" <<FunctionLevel>> as m_1
    component "LvcChunkStore.java::<b>isLowercaseHex()</b>" <<FunctionLevel>> as m_2
    component "LvcChunkStore.java::<b>objectHex()</b>" <<FunctionLevel>> as m_3
    component "LvcChunkStore.java::<b>objectId()</b>" <<FunctionLevel>> as m_4
    component "LvcChunkStore.java::<b>objectPath()</b>" <<FunctionLevel>> as m_5
    component "LvcChunkStore.java::<b>objectRepositoryPath()</b>" <<FunctionLevel>> as m_6
    component "LvcChunkStore.java::<b>readObject()</b>" <<FunctionLevel>> as m_7
    component "LvcChunkStore.java::<b>sha256Hex()</b>" <<FunctionLevel>> as m_8
    component "LvcChunkStore.java::<b>writeObjectIfMissing()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "exists()" as ext_4
cloud "getInstance()" as ext_2
cloud "of()" as ext_3
cloud "resolve()" as ext_1
cloud "write()" as ext_5

m_3 <--> m_2
m_4 <--> m_8
m_5 <--> m_3
m_5 --> ext_1
m_6 <--> m_3
m_7 <--> m_5
m_8 --> ext_2
m_8 --> ext_3
m_9 <--> m_5
m_9 --> ext_4
m_9 --> ext_5
@enduml
```

PlantUML sources: [light theme](LvcChunkStore_decomposition_light.puml) · [dark theme](LvcChunkStore_decomposition_dark.puml)

---

## Fields

- `OBJECTS_DIRECTORY` (`String`)  -  Top-level repository directory `"objects"` that holds all chunk objects.
- `HASH_ALGORITHM` (`String`)  -  Object-id prefix and bucket directory name, aliased to `LvcContentFormat.HASH_ALGORITHM`; its value is `"sha256"`.
- `EXTENSION` (`String`)  -  File-name suffix `".lvcchunk"` appended to every stored object.

---

## LvcChunkStore (Constructor)

### Signature
```java
private LvcChunkStore()
```

### Description
Private no-op constructor that prevents instantiation of this constants-and-paths utility.

### Parameters
None.

### Returns
`LvcChunkStore` instance.

---

## writeObjectIfMissing

### Signature
```java
public static String writeObjectIfMissing(Path repositoryDirectory, String objectId, byte[] bytes) throws IOException
```

### Description
Null-checks all arguments and resolves the object path, which validates the id, then writes `bytes` only when the file does not exist, creating the bucket directory first. Existing files are never overwritten, so re-capturing identical content is a no-op; the method does not fsync and returns `objectId` unchanged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root containing the `objects` tree; non-null. |
| `objectId` | `String` | Content id in `sha256:<64 lowercase hex>` form; non-null and expected to match `bytes`. |
| `bytes` | `byte[]` | Encoded object to persist; non-null, written verbatim. |

### Returns
`String`  -  the same `objectId`, allowing the method to be used as a capture sink.

---

## readObject

### Signature
```java
public static byte[] readObject(Path repositoryDirectory, String objectId) throws IOException
```

### Description
Reads the whole object file with `Files.readAllBytes`; a missing object surfaces as `NoSuchFileException` (an `IOException`), while a malformed id throws `IllegalArgumentException` from path resolution. The returned array is the stored content exactly as written.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root to read from; non-null. |
| `objectId` | `String` | Id of the object to load; non-null and well formed. |

### Returns
`byte[]`  -  stored object bytes.

---

## objectPath

### Signature
```java
public static Path objectPath(Path repositoryDirectory, String objectId)
```

### Description
Returns `<repositoryDirectory>/objects/sha256/<hex[0..2]>/<hex>.lvcchunk` after validating the id; the two-character prefix distributes objects across 256 bucket directories. `repositoryDirectory` is resolved as given, so a relative root yields a relative path, and it must not be null.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `objectId` | `String` | Object id to locate; validated to be `sha256:` plus 64 lowercase hex characters. |

### Returns
`Path`  -  absolute or relative path to the object file.

---

## objectRepositoryPath

### Signature
```java
public static String objectRepositoryPath(String objectId)
```

### Description
Returns the same location as a slash-separated repository-relative string, `objects/sha256/<prefix>/<hex>.lvcchunk`, which is the form passed to git tree and commit readers. The id is validated exactly as in `objectPath`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `objectId` | `String` | Object id to locate; validated to be `sha256:` plus 64 lowercase hex characters. |

### Returns
`String`  -  repository-relative object path using `/` separators.

---

## objectId

### Signature
```java
public static String objectId(byte[] bytes)
```

### Description
Returns `"sha256:" + sha256Hex(bytes)`, the id used as the object's file name and as the value stored in manifests and hash indexes. The hash covers the bytes exactly as passed, with no framing or compression.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `bytes` | `byte[]` | Object content to hash; non-null. |

### Returns
`String`  -  object id of the form `sha256:<64 lowercase hex characters>`.

---

## sha256Hex

### Signature
```java
public static String sha256Hex(byte[] bytes)
```

### Description
Computes a SHA-256 digest with `MessageDigest.getInstance("SHA-256")` and formats it with `HexFormat.of()`, which produces 64 lowercase hex characters. The impossible `NoSuchAlgorithmException` is wrapped in `IllegalStateException("SHA-256 is unavailable")` rather than declared.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `bytes` | `byte[]` | Content to hash; non-null. |

### Returns
`String`  -  lowercase hexadecimal SHA-256 digest.

---

## objectHex

### Signature
```java
private static String objectHex(String objectId)
```

### Description
Validates an object id and extracts its hex part: a null id fails in `Objects.requireNonNull`, while a missing `sha256:` prefix or a hex part that is not exactly 64 lowercase hex characters throws `IllegalArgumentException` naming the required form.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `objectId` | `String` | Candidate object id; must start with `sha256:` and carry 64 lowercase hex characters. |

### Returns
`String`  -  the 64-character lowercase hex portion of the id.

---

## isLowercaseHex

### Signature
```java
private static boolean isLowercaseHex(String value)
```

### Description
Returns true when every character is in `0`-`9` or `a`-`f`. An empty string returns true; the length requirement is enforced separately in `objectHex`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `String` | String to inspect; non-null. |

### Returns
`boolean`  -  `true` when the string contains only lowercase hexadecimal digits.

---

## See Also

- **Software Detailed Design:** [LvcChunkStore_SDD.md](./LvcChunkStore_SDD.md)
