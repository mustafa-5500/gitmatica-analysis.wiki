# LvcAtomicFiles — Software Detailed Design

> **API Documentation:** [LvcAtomicFiles.md](./LvcAtomicFiles.md)  
> **Source File:** [LvcAtomicFiles.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcAtomicFiles.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `writeUtf8()` (Path)](#5-writeutf8-path)
- [6. `writeUtf8()` (Path, Path)](#6-writeutf8-path-path)
- [7. `moveReplacing()`](#7-movereplacing)
- [8. `forceFile()`](#8-forcefile)
- [9. `forceDirectory()`](#9-forcedirectory)
- [10. `writeAndSync()`](#10-writeandsync)


## Usage

Every durable small-file write in a repository can go through `LvcAtomicFiles`: `LvcRefreshMarker` and `LvcTrackingOverlayDescriptorStore` call `writeUtf8`, while `LvcOperationJournal` calls `moveReplacing`, `forceFile`, and `forceDirectory` directly when it rotates journal backups. The class is stateless and performs no synchronization; callers run on the client task scheduler and serialize access to each file themselves.

---

## 1. Overview

`LvcAtomicFiles` implements the write-temp, fsync, rename, fsync-directory sequence that lets metadata files be replaced without exposing partially written content to a crash or to a reader. The temp path in the one-argument overload is a sibling of the target with a random UUID in its name, so independent writers in the same directory do not collide; the two-argument overload takes an explicit temp path for callers that already manage one cheaply, as `LvcRefreshMarker` does with its fixed `.tmp` name.

The class also exposes the pieces of that sequence separately (`moveReplacing`, `forceFile`, `forceDirectory`) because journal and backup code needs them in a different order. All failure handling is explicit: `writeUtf8` cleans up its temp file and propagates `IOException`, whereas the two force helpers are deliberately silent so that best-effort durability never fails a logical operation.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcAtomicFiles.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcAtomicFiles.java
skinparam packageStyle rectangle

rectangle "LvcAtomicFiles.java" <<FileLevel>> as file_LvcAtomicFiles {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcAtomicFiles {
    component "LvcAtomicFiles.java::<b>LvcAtomicFiles()</b>" <<FunctionLevel>> as m_1
    component "LvcAtomicFiles.java::<b>forceDirectory()</b>" <<FunctionLevel>> as m_2
    component "LvcAtomicFiles.java::<b>forceFile()</b>" <<FunctionLevel>> as m_3
    component "LvcAtomicFiles.java::<b>moveReplacing()</b>" <<FunctionLevel>> as m_4
    component "LvcAtomicFiles.java::<b>writeAndSync()</b>" <<FunctionLevel>> as m_5
    component "LvcAtomicFiles.java::<b>writeUtf8()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "wrap()" as ext_1
cloud "write()" as ext_2

m_5 --> ext_1
m_5 --> ext_2
m_6 --> m_5
m_6 --> m_4
m_6 --> m_2
@enduml
```

PlantUML sources: [light theme](LvcAtomicFiles_decomposition_light.puml) · [dark theme](LvcAtomicFiles_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.storage;
```

```java
import java.io.FileNotFoundException;
import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.nio.channels.FileChannel;
import java.nio.file.AtomicMoveNotSupportedException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;
import java.nio.file.StandardOpenOption;
import java.util.Objects;
import java.util.UUID;
```

- `java.io.FileNotFoundException`, `java.io.IOException`  -  propagate real I/O failures and identify the swallowed missing-file case in the force helpers.
- `java.nio.ByteBuffer`, `java.nio.channels.FileChannel`, `java.nio.file.StandardOpenOption`, `java.nio.charset.StandardCharsets`  -  channel-level writes with an explicit `force(true)`.
- `java.nio.file.AtomicMoveNotSupportedException`, `Files`, `Path`, `StandardCopyOption`  -  directory creation, temp-file handling, and the atomic rename with its fallback.
- `Objects`, `UUID`  -  argument validation and the unique temp-file suffix.

---

## 3. Class Declaration

```java
public final class LvcAtomicFiles
{
```

A `final` utility class with only static methods; the private constructor removes the implicit public one. There is no interface, inheritance, or mutable state.

---

## 4. Constructor

```java
private LvcAtomicFiles()
```

Empty private constructor that makes the class non-instantiable. It has no side effects and no arguments.

---

## 5. `writeUtf8()` (Path)

```java
public static void writeUtf8(Path path, String contents) throws IOException
```

Validates `path`, builds a temp sibling from `path.getFileName() + "." + UUID.randomUUID() + ".tmp"`, and delegates to the three-argument overload. Keeping the temp file in the target's directory is what makes the later `ATOMIC_MOVE` legal, and the UUID prevents two writers from truncating each other's temp file.

---

## 6. `writeUtf8()` (Path, Path)

```java
public static void writeUtf8(Path path, Path temp, String contents) throws IOException
```

Null-checks `path`, `temp`, and `contents`, creates `path`'s parent directory when the path has one, then runs `writeAndSync(temp, UTF-8 bytes)`, `moveReplacing(temp, path)`, and - only when a parent exists - `forceDirectory(parent)`. The `moved` flag is assigned only after `moveReplacing` returns, so the `finally` block deletes `temp` when any earlier step failed; the deletion is itself an `IOException` source and can mask the original failure. Directory forcing, when it happens, is after the rename so the new name is durable.

---

## 7. `moveReplacing()`

```java
public static void moveReplacing(Path source, Path target) throws IOException
```

Tries `Files.move(source, target, ATOMIC_MOVE, REPLACE_EXISTING)` so a concurrent reader sees either the old or the new file, never a mixed one. If the file system reports `AtomicMoveNotSupportedException`, it retries with only `REPLACE_EXISTING`, which may be non-atomic but still replaces the target. Other errors are not retried; missing parents, a missing source, or a locked target surface as `IOException`.

---

## 8. `forceFile()`

```java
public static void forceFile(Path path)
```

Opens a read-only `FileChannel` on `path` and calls `force(true)` to flush data and metadata. `FileNotFoundException`, any other `IOException`, and `UnsupportedOperationException` are swallowed, making the call a best-effort guard that callers such as `LvcOperationJournal` apply to a freshly copied backup file without adding a failure path.

---

## 9. `forceDirectory()`

```java
public static void forceDirectory(Path directory)
```

Opens the directory itself as a read-only `FileChannel` and forces it so a preceding rename becomes durable. Directory channels are not portable, so the same three failure types are ignored and unsupported platforms silently skip the flush. No directory contents are read or modified.

---

## 10. `writeAndSync()`

```java
private static void writeAndSync(Path path, byte[] bytes) throws IOException
```

Opens `path` with `CREATE`, `TRUNCATE_EXISTING`, and `WRITE`, wraps `bytes` in a `ByteBuffer`, and loops `channel.write(buffer)` until `buffer.hasRemaining()` is false because one write need not consume the whole buffer. It then calls `channel.force(true)` and relies on try-with-resources to close the channel. Any exception propagates to `writeUtf8`, which deletes the temp file in its `finally` block.
