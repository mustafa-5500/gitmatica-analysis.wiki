# LvcChunkStore — Software Detailed Design

> **API Documentation:** [LvcChunkStore.md](./LvcChunkStore.md)  
> **Source File:** [LvcChunkStore.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcChunkStore.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `writeObjectIfMissing()`](#6-writeobjectifmissing)
- [7. `readObject()`](#7-readobject)
- [8. `objectPath()`](#8-objectpath)
- [9. `objectRepositoryPath()`](#9-objectrepositorypath)
- [10. `objectId()`](#10-objectid)
- [11. `sha256Hex()`](#11-sha256hex)
- [12. `objectHex()`](#12-objecthex)
- [13. `isLowercaseHex()`](#13-islowercasehex)


## Usage

`LvcChunkStore` is the single authority for object identity and layout: capture tasks hash content with `objectId`, persist it with `writeObjectIfMissing`, and every later reader resolves the same file path with `objectPath` or `objectRepositoryPath`. Because the path is derived from the id, all callers can run on the client task scheduler without locks or a shared index. The store never moves or deletes objects; pruning and checkout decide when a file is no longer referenced.

---

## 1. Overview

`LvcChunkStore` turns chunk content into a content-addressed file inside a repository. The id is `sha256:` followed by 64 lowercase hex characters, and the file path is `objects/sha256/<first two hex characters>/<hex>.lvcchunk`, giving a two-level fan-out that keeps any single directory small. `HASH_ALGORITHM` is not a private copy of `"sha256"` but an alias of `LvcContentFormat.HASH_ALGORITHM`, so the on-disk prefix cannot drift from the content-format constant used by manifests and hash indexes.

The class validates ids on every path-producing call (`objectPath`, `objectRepositoryPath`), which means a malformed id fails before any file-system access and callers get one consistent error form. The same validator is reused by `LvcChunkStagingStore` for staging paths, so staged and published layouts cannot diverge. Writes are deliberately minimal - `Files.write` with no fsync - because an object file only becomes reachable once a later commit or manifest write references it, and the staging/publish protocol already orders creation before reference.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChunkStore.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.storage;
```

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.HexFormat;
import java.util.Objects;
```

- `java.io.IOException`, `java.nio.file.Files`, `Path`  -  reading and writing object files and building repository paths.
- `java.security.MessageDigest`, `java.security.NoSuchAlgorithmException`  -  SHA-256 digest computation and its impossible-failure wrapper.
- `java.util.HexFormat`  -  lowercase hex formatting of the digest.
- `java.util.Objects`  -  `requireNonNull` guards on public entry points.

The class imports `me.arnavpmr.lvc.model.LvcContentFormat` only through a fully qualified reference in the `HASH_ALGORITHM` initializer, so there is no explicit import statement for it.

---

## 3. Class Declaration

```java
public final class LvcChunkStore
{
```

A `final` utility class holding three public constants and static methods only; the private constructor blocks instantiation and there is no inheritance or interface.

---

## 4. Instance Fields

```java
public static final String OBJECTS_DIRECTORY;
public static final String HASH_ALGORITHM;
public static final String EXTENSION;
```

| Field | Type | Description |
|-------|------|-------------|
| `OBJECTS_DIRECTORY` | `String` | `"objects"`: top-level repository directory containing all object buckets. |
| `HASH_ALGORITHM` | `String` | `me.arnavpmr.lvc.model.LvcContentFormat.HASH_ALGORITHM`, which is `"sha256"`; used both as the id prefix and as the bucket directory name. |
| `EXTENSION` | `String` | `".lvcchunk"`: suffix appended to every object file name. |

---

## 5. Constructor

```java
private LvcChunkStore()
```

Empty private constructor that makes the utility class non-instantiable. It initializes nothing beyond the static constants.

---

## 6. `writeObjectIfMissing()`

```java
public static String writeObjectIfMissing(Path repositoryDirectory, String objectId, byte[] bytes) throws IOException
```

Null-checks `repositoryDirectory`, `objectId`, and `bytes`, then calls `objectPath`, which rejects malformed ids before any file-system work. If the file does not exist it creates the bucket directory and writes the bytes with `Files.write`, using the default create-truncate-write behavior; if the file already exists nothing is read or rewritten. The id is returned unchanged so the method can be used wherever a `BiFunction`-style object sink is expected. The bytes are trusted, not hashed, and there is no fsync or atomic rename - correctness relies on content addressing and on the caller's ordering.

---

## 7. `readObject()`

```java
public static byte[] readObject(Path repositoryDirectory, String objectId) throws IOException
```

Resolves `objectPath(repositoryDirectory, objectId)` and returns `Files.readAllBytes`. A missing object raises `NoSuchFileException`; an invalid id raises `IllegalArgumentException` from `objectHex` before the read; other I/O errors propagate from `readAllBytes`. The returned array is a fresh copy owned by the caller.

---

## 8. `objectPath()`

```java
public static Path objectPath(Path repositoryDirectory, String objectId)
```

Requires a non-null repository, validates the id with `objectHex`, and resolves `OBJECTS_DIRECTORY`, then `HASH_ALGORITHM`, then `hex.substring(0, 2)`, then `hex + EXTENSION` against the repository directory. The result is the canonical location used by both `writeObjectIfMissing` and `readObject`, and its relative-or-absolute nature follows the supplied repository path.

---

## 9. `objectRepositoryPath()`

```java
public static String objectRepositoryPath(String objectId)
```

Builds the same layout as a string using `/` separators: `OBJECTS_DIRECTORY + "/" + HASH_ALGORITHM + "/" + hex.substring(0, 2) + "/" + hex + EXTENSION`. It performs the same id validation and does not touch the file system; callers pass the result to git tree and commit readers, which expect repository-relative paths.

---

## 10. `objectId()`

```java
public static String objectId(byte[] bytes)
```

Concatenates `HASH_ALGORITHM + ":"` with `sha256Hex(bytes)`, producing the canonical `sha256:<hex>` id. The method does not validate its input beyond what `MessageDigest.digest` does, so a null array throws `NullPointerException` from the digest call.

---

## 11. `sha256Hex()`

```java
public static String sha256Hex(byte[] bytes)
```

Obtains a `MessageDigest` for the hard-coded `"SHA-256"` name (independent of the `HASH_ALGORITHM` id prefix), digests the bytes in one call, and formats the result with `HexFormat.of()`, which is lowercase and zero-padded. `NoSuchAlgorithmException` cannot occur on a conforming JVM, so it is converted to `IllegalStateException("SHA-256 is unavailable")`.

---

## 12. `objectHex()`

```java
private static String objectHex(String objectId)
```

This is the shared id validator. It rejects a null id with `NullPointerException` from `Objects.requireNonNull`, requires the literal prefix `HASH_ALGORITHM + ":"` (`"sha256:"`) and strips it, then requires exactly 64 remaining characters that are all lowercase hex. A missing prefix, a wrong length, and a non-hex character all throw `IllegalArgumentException` with messages that spell out the required form, and the returned hex is used directly as a path component.

---

## 13. `isLowercaseHex()`

```java
private static boolean isLowercaseHex(String value)
```

Scans characters linearly and returns false on the first character outside `0`-`9` or `a`-`f`. It is only called from `objectHex` after the length check, so its permissive treatment of an empty string is never observable through the public API.
