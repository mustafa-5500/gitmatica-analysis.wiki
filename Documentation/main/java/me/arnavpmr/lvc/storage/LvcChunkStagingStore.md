# LvcChunkStagingStore

> **Software Detailed Documentation:** [LvcChunkStagingStore_SDD.md](./LvcChunkStagingStore_SDD.md)  
> **Source File:** [LvcChunkStagingStore.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcChunkStagingStore.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcChunkStagingStore (Constructor)](#lvcchunkstagingstore-constructor)
- [stagingDirectory](#stagingdirectory)
- [writeObject](#writeobject)
- [publish](#publish)
- [publishAll](#publishall)
- [cleanup](#cleanup)
- [deleteRecursivelyIfExists](#deleterecursivelyifexists)
- [visitFile](#visitfile)
- [postVisitDirectory](#postvisitdirectory)
- [stagingObjectPath](#stagingobjectpath)
- [See Also](#see-also)


## Usage

`LvcChunkStagingStore` is the two-phase writer for LVC chunk objects. The capture tasks `LvcSemanticCommitTask` and `LvcSemanticInitProjectTask` construct it from the repository root and a per-operation staging directory (normally `.git/lvc-staging/<operationId>`), pass `writeObject` as the capture sink, then publish every captured object id before committing and finally call `cleanup`. Staged objects are ordinary files under a throwaway tree, so an aborted operation can discard them without touching the real object store; `publish` copies the bytes into the content-addressed layout owned by [`LvcChunkStore`](./LvcChunkStore.md).

---

## Decomposition Diagram

Function-level call decomposition for `LvcChunkStagingStore.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcChunkStagingStore.java
skinparam packageStyle rectangle

rectangle "LvcChunkStagingStore.java" <<FileLevel>> as file_LvcChunkStagingStore {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcChunkStagingStore {
    component "LvcChunkStagingStore.java::<b>LvcChunkStagingStore()</b>" <<FunctionLevel>> as m_1
    component "LvcChunkStagingStore.java::<b>cleanup()</b>" <<FunctionLevel>> as m_2
    component "LvcChunkStagingStore.java::<b>deleteRecursivelyIfExists()</b>" <<FunctionLevel>> as m_3
    component "LvcChunkStagingStore.java::<b>postVisitDirectory()</b>" <<FunctionLevel>> as m_4
    component "LvcChunkStagingStore.java::<b>publish()</b>" <<FunctionLevel>> as m_5
    component "LvcChunkStagingStore.java::<b>publishAll()</b>" <<FunctionLevel>> as m_6
    component "LvcChunkStagingStore.java::<b>stagingDirectory()</b>" <<FunctionLevel>> as m_7
    component "LvcChunkStagingStore.java::<b>stagingObjectPath()</b>" <<FunctionLevel>> as m_8
    component "LvcChunkStagingStore.java::<b>visitFile()</b>" <<FunctionLevel>> as m_9
    component "LvcChunkStagingStore.java::<b>writeObject()</b>" <<FunctionLevel>> as m_10
  }
}

cloud "delete()" as ext_2
cloud "exists()" as ext_1
cloud "objectPath()" as ext_3
cloud "objectRepositoryPath()" as ext_5
cloud "resolve()" as ext_4
cloud "write()" as ext_6

m_2 <--> m_3
m_3 --> ext_1
m_3 <--> m_9
m_3 --> ext_2
m_3 <--> m_4
m_4 --> ext_2
m_5 --> ext_3
m_5 --> ext_1
m_5 <--> m_8
m_6 --> m_5
m_8 --> ext_4
m_8 --> ext_5
m_9 --> ext_2
m_10 <--> m_8
m_10 --> ext_1
m_10 --> ext_6
@enduml
```

PlantUML sources: [light theme](LvcChunkStagingStore_decomposition_light.puml) · [dark theme](LvcChunkStagingStore_decomposition_dark.puml)

---

## Fields

- `repositoryDirectory` (`Path`)  -  Repository root used to compute published object paths; assigned in the constructor and never mutated.
- `stagingDirectory` (`Path`)  -  Root of the staging tree that receives captured objects; assigned in the constructor, created lazily by `writeObject`, and removed by `cleanup`. It usually does not exist when the store is constructed.

---

## LvcChunkStagingStore (Constructor)

### Signature
```java
public LvcChunkStagingStore(Path repositoryDirectory, Path stagingDirectory)
```

### Description
Stores both paths after a null check; it does not create, validate, or clean either directory, so a missing staging directory is fine until the first `writeObject`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose `objects` tree receives published objects; non-null. |
| `stagingDirectory` | `Path` | Staging root for this operation; non-null and normally unique per operation. |

### Returns
`LvcChunkStagingStore` instance.

---

## stagingDirectory

### Signature
```java
public Path stagingDirectory()
```

### Description
Returns the staging root exactly as supplied to the constructor; it does not check whether the directory currently exists.

### Parameters
None.

### Returns
`Path`  -  configured staging root.

---

## writeObject

### Signature
```java
public String writeObject(String objectId, byte[] bytes) throws IOException
```

### Description
Resolves `<stagingDirectory>/objects/sha256/<first two hex>/<hex>.lvcchunk` and writes `bytes` only when that file does not already exist, creating parent directories first. The id is validated by `LvcChunkStore.objectRepositoryPath` before any write, so a malformed id throws `IllegalArgumentException`; the bytes are stored verbatim and are not checked against the id.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `objectId` | `String` | Content id in `sha256:<64 lowercase hex>` form; non-null. |
| `bytes` | `byte[]` | Encoded chunk object to stage; non-null, written unchanged. |

### Returns
`String`  -  the same `objectId`, so the method fits a `BiFunction`-style capture sink.

---

## publish

### Signature
```java
public void publish(String objectId) throws IOException
```

### Description
Computes the final path with `LvcChunkStore.objectPath` and returns immediately when that file already exists. Otherwise it requires the staged counterpart to be a regular file, throwing `IOException("Missing staged LVC object: " + objectId)` if it is absent, then creates the target's parent directory and copies with `StandardCopyOption.COPY_ATTRIBUTES`. The copy leaves the staged file in place for a later `cleanup`, and repeated publishes of the same id are no-ops.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `objectId` | `String` | Object to publish; non-null and previously written by `writeObject`. |

### Returns
`void`

---

## publishAll

### Signature
```java
public void publishAll(Map<String, String> objectIdsByChunk) throws IOException
```

### Description
Publishes every value of the map in iteration order, ignoring the chunk-coordinate keys. Publishing stops at the first `IOException`; objects already published stay published, which is safe because `publish` is idempotent, so the caller can retry the whole call.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `objectIdsByChunk` | `Map<String, String>` | Chunk-coordinate to object-id map from a capture result; non-null, values non-null. |

### Returns
`void`

---

## cleanup

### Signature
```java
public void cleanup() throws IOException
```

### Description
Deletes the staging directory recursively through `deleteRecursivelyIfExists`; published objects are untouched because they live under the repository's `objects` tree. The call is idempotent and leaves no staging tree behind.

### Parameters
None.

### Returns
`void`

---

## deleteRecursivelyIfExists

### Signature
```java
public static void deleteRecursivelyIfExists(Path directory) throws IOException
```

### Description
Returns immediately when `directory` does not exist; otherwise walks the tree with a `SimpleFileVisitor` that deletes files on visit and directories after their children, rethrowing the `IOException` passed to `postVisitDirectory`. Recovery code also uses it to remove a whole repository directory left behind by an interrupted init.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `directory` | `Path` | Root to delete; may be a staging directory or an entire repository directory. Non-null. |

### Returns
`void`

---

## visitFile

### Signature
```java
public FileVisitResult visitFile(Path file, BasicFileAttributes attrs) throws IOException
```

### Description
Anonymous `SimpleFileVisitor` hook used by `deleteRecursivelyIfExists`: deletes `file` and continues the walk. The `attrs` argument is unused, and a delete failure propagates as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `file` | `Path` | File being visited. |
| `attrs` | `BasicFileAttributes` | Attributes supplied by the walk; unused. |

### Returns
`FileVisitResult`  -  always `FileVisitResult.CONTINUE` unless deletion throws.

---

## postVisitDirectory

### Signature
```java
public FileVisitResult postVisitDirectory(Path dir, IOException exc) throws IOException
```

### Description
Anonymous `SimpleFileVisitor` hook used by `deleteRecursivelyIfExists`: rethrows `exc` when the directory could not be listed, otherwise deletes the now-empty directory and continues.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `dir` | `Path` | Directory whose children have already been visited. |
| `exc` | `IOException` | Failure encountered during iteration, or `null` when the listing succeeded. |

### Returns
`FileVisitResult`  -  always `FileVisitResult.CONTINUE` unless an exception is thrown.

---

## stagingObjectPath

### Signature
```java
private Path stagingObjectPath(String objectId)
```

### Description
Resolves `LvcChunkStore.objectRepositoryPath(objectId)` under `stagingDirectory`, which also validates the object id; no file is created.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `objectId` | `String` | Object id to locate within the staging tree; non-null. |

### Returns
`Path`  -  staged path for the object, under the configured staging root.

---

## See Also

- **Software Detailed Design:** [LvcChunkStagingStore_SDD.md](./LvcChunkStagingStore_SDD.md)
