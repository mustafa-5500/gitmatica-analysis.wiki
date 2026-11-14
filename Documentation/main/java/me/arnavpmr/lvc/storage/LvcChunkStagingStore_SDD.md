# LvcChunkStagingStore — Software Detailed Design

> **API Documentation:** [LvcChunkStagingStore.md](./LvcChunkStagingStore.md)  
> **Source File:** [LvcChunkStagingStore.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcChunkStagingStore.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `stagingDirectory()`](#6-stagingdirectory)
- [7. `writeObject()`](#7-writeobject)
- [8. `publish()`](#8-publish)
- [9. `publishAll()`](#9-publishall)
- [10. `cleanup()`](#10-cleanup)
- [11. `deleteRecursivelyIfExists()`](#11-deleterecursivelyifexists)
- [12. `visitFile()`](#12-visitfile)
- [13. `postVisitDirectory()`](#13-postvisitdirectory)
- [14. `stagingObjectPath()`](#14-stagingobjectpath)


## Usage

Capture tasks create one store per operation, feed `writeObject` into `LvcCaptureSession`, publish the captured ids in a later step, and call `cleanup` when the commit succeeds. This keeps half-written capture data out of the object store until the whole capture has completed, so an interrupted commit can be discarded by deleting the staging directory. All calls happen on the client task scheduler's tick thread; the store holds no locks and is not designed for concurrent use.

---

## 1. Overview

`LvcChunkStagingStore` splits object persistence into a staging phase and a publish phase. During capture, `writeObject` places each encoded chunk under `<stagingDirectory>/objects/sha256/<prefix>/<hex>.lvcchunk` - the same relative layout the object store uses - without ever touching the repository's real `objects` tree. After capture finishes, `publish` copies each staged file to the final path derived by `LvcChunkStore.objectPath`, and `cleanup` deletes the staging root.

The store trusts `LvcChunkStore` for id validation and path construction: `stagingObjectPath` delegates to `objectRepositoryPath`, and `publish` delegates to `objectPath`, so the staging layout and the published layout cannot drift. Two invariants follow from that: an object id must be `sha256:<64 lowercase hex>`, and content addressing makes both writes and publishes idempotent, which is why `writeObject` skips an existing staged file and `publish` returns early when the target exists. The bytes themselves are never re-hashed, so callers are responsible for passing bytes that match the id.

Nested types: the class declares an anonymous `SimpleFileVisitor<Path>` inside `deleteRecursivelyIfExists`; its `visitFile` and `postVisitDirectory` overrides implement the recursive delete.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChunkStagingStore.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.storage;
```

```java
import java.io.IOException;
import java.nio.file.FileVisitResult;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.SimpleFileVisitor;
import java.nio.file.StandardCopyOption;
import java.nio.file.attribute.BasicFileAttributes;
import java.util.Map;
import java.util.Objects;
```

- `java.io.IOException`, `java.nio.file.Files`, `java.nio.file.Path`, `java.nio.file.StandardCopyOption`  -  staged writes, directory creation, and the publish copy.
- `java.nio.file.FileVisitResult`, `SimpleFileVisitor`, `java.nio.file.attribute.BasicFileAttributes`  -  the recursive delete visitor.
- `java.util.Map`, `java.util.Objects`  -  the batch publish input and constructor null checks.

---

## 3. Class Declaration

```java
public final class LvcChunkStagingStore
{
```

A `final` class with two immutable `Path` fields and no interface; it is a plain lifecycle helper created per capture operation rather than a shared service.

---

## 4. Instance Fields

```java
private final Path repositoryDirectory;
private final Path stagingDirectory;
```

| Field | Type | Description |
|-------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root used by `publish` to compute final object paths; set once, never null. |
| `stagingDirectory` | `Path` | Staging root; may not exist yet, is created on the first write, and is deleted by `cleanup`. |

---

## 5. Constructor

```java
public LvcChunkStagingStore(Path repositoryDirectory, Path stagingDirectory)
```

Assigns both paths after `Objects.requireNonNull` checks (`"repositoryDirectory"` and `"stagingDirectory"`). No directory is created and no existing staging content is inspected, so constructing a store has no file-system side effects.

---

## 6. `stagingDirectory()`

```java
public Path stagingDirectory()
```

Returns the field directly. Callers use it for diagnostics and to delete the staging root; the method performs no existence check.

---

## 7. `writeObject()`

```java
public String writeObject(String objectId, byte[] bytes) throws IOException
```

Null-checks both arguments, resolves the staged path through `stagingObjectPath` (which validates the id with `LvcChunkStore.objectHex`), and checks `Files.exists`. When the file is absent it creates the parent directories and calls `Files.write(path, bytes)` with the default create-truncate-write options; when it is present the bytes are left alone, so the first write of an id wins. The method returns the id unchanged so it can be used as a method reference for a capture sink. Writes are not atomic or fsynced: a crash can leave a partial staged file, but the staging tree is discarded on failure before publishing.

---

## 8. `publish()`

```java
public void publish(String objectId) throws IOException
```

Resolves the destination with `LvcChunkStore.objectPath(repositoryDirectory, objectId)` and returns immediately if it already exists. Otherwise it resolves the staged source, verifies `Files.isRegularFile(source)` and throws `IOException("Missing staged LVC object: " + objectId)` when the object was never staged, then creates the destination parent and copies with `COPY_ATTRIBUTES`. Copying instead of moving keeps the staged file available until `cleanup`; because the destination is written in place rather than via rename, a concurrent reader could observe a partially copied file, which the single-task call pattern avoids.

---

## 9. `publishAll()`

```java
public void publishAll(Map<String, String> objectIdsByChunk) throws IOException
```

Iterates `objectIdsByChunk.values()` and delegates to `publish` for each id; the keys are chunk coordinates and are unused. The first `IOException` aborts the loop, leaving previously published objects in place - a safe partial state because publishing is idempotent and the caller can retry with the same map.

---

## 10. `cleanup()`

```java
public void cleanup() throws IOException
```

Deletes the staging directory through the static `deleteRecursivelyIfExists`. It is called from `result()` and from the task stop path, so it must tolerate a staging directory that was never created.

---

## 11. `deleteRecursivelyIfExists()`

```java
public static void deleteRecursivelyIfExists(Path directory) throws IOException
```

Returns without error when `Files.exists` is false; otherwise calls `Files.walkFileTree` with an anonymous `SimpleFileVisitor` that deletes every visited file and deletes each directory in `postVisitDirectory` after its children. The visitor rethrows the `IOException` it receives when a directory could not be listed, so deletion stops at the first unreadable directory. Although designed for staging roots, recovery code also points it at a whole repository directory created by an interrupted init.

---

## 12. `visitFile()`

```java
public FileVisitResult visitFile(Path file, BasicFileAttributes attrs) throws IOException
```

Anonymous visitor hook: calls `Files.delete(file)` and returns `FileVisitResult.CONTINUE`. It does not follow links or inspect `attrs`; a directory that is itself a symlink is treated as a file and deleted as an entry.

---

## 13. `postVisitDirectory()`

```java
public FileVisitResult postVisitDirectory(Path dir, IOException exc) throws IOException
```

Anonymous visitor hook: when `exc` is non-null it is rethrown, otherwise `Files.delete(dir)` removes the now-empty directory and the walk continues. This post-order deletion is what allows non-empty trees to be removed bottom-up.

---

## 14. `stagingObjectPath()`

```java
private Path stagingObjectPath(String objectId)
```

Resolves `LvcChunkStore.objectRepositoryPath(objectId)` against `stagingDirectory`, producing `<staging>/objects/sha256/<prefix>/<hex>.lvcchunk` and validating the id in the process. It performs no file-system access, and `null` ids fail inside `LvcChunkStore` rather than here.
