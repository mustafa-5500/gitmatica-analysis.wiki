# LvcAtomicFiles

> **Software Detailed Documentation:** [LvcAtomicFiles_SDD.md](./LvcAtomicFiles_SDD.md)  
> **Source File:** [LvcAtomicFiles.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcAtomicFiles.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcAtomicFiles (Constructor)](#lvcatomicfiles-constructor)
- [writeUtf8 (Path)](#writeutf8-path)
- [writeUtf8 (Path, Path)](#writeutf8-path-path)
- [moveReplacing](#movereplacing)
- [forceFile](#forcefile)
- [forceDirectory](#forcedirectory)
- [writeAndSync](#writeandsync)
- [See Also](#see-also)


## Usage

`LvcAtomicFiles` persists small UTF-8 files without ever exposing a half-written target: it writes the new content to a temporary sibling, forces it to disk, atomically renames it over the target, then forces the parent directory. Repository code uses it for bookkeeping files that must survive a crash intact - `LvcRefreshMarker` writes its marker through `writeUtf8`, `LvcTrackingOverlayDescriptorStore` writes its descriptor through it, and `LvcOperationJournal` composes `moveReplacing`, `forceFile`, and `forceDirectory` directly while rotating its backups. The class is a non-instantiable utility with no state, so independent calls are safe; two callers replacing the same target are still ordered only by the underlying file system.

---

## Decomposition Diagram

Function-level call decomposition for `LvcAtomicFiles.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcAtomicFiles (Constructor)

### Signature
```java
private LvcAtomicFiles()
```

### Description
Private no-op constructor that prevents instantiation; the class exposes only static helpers.

### Parameters
None.

### Returns
`LvcAtomicFiles` instance.

---

## writeUtf8 (Path)

### Signature
```java
public static void writeUtf8(Path path, String contents) throws IOException
```

### Description
Derives a temporary sibling for `path` named `<fileName>.<random UUID>.tmp`, then delegates to [`writeUtf8(Path, Path, String)`](#writeutf8-path-path); the random suffix keeps concurrent writers from sharing a temp file. A null `path` fails in `Objects.requireNonNull` before anything is written, and any I/O failure propagates as `IOException` after the `finally` block has attempted to delete the temporary file.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Target file to replace atomically; non-null and expected to have a file name. |
| `contents` | `String` | UTF-8 text to persist; non-null (checked by the delegating overload). |

### Returns
`void`

---

## writeUtf8 (Path, Path)

### Signature
```java
public static void writeUtf8(Path path, Path temp, String contents) throws IOException
```

### Description
Validates all three arguments, creates `path`'s parent directory when it has one, then runs the durability sequence `writeAndSync(temp, contents.getBytes(StandardCharsets.UTF_8))`, `moveReplacing(temp, path)`, and `forceDirectory(parent)`. The `moved` flag is set only after the rename, so the `finally` block deletes `temp` when writing or moving failed and leaves no stray temporary file behind. Directory forcing happens after the rename and is best-effort.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Final target file; non-null. |
| `temp` | `Path` | Temporary file that receives the bytes first; non-null, truncated if it already exists, and must be on the same file system as `path` for the atomic move. |
| `contents` | `String` | UTF-8 text to persist; non-null. |

### Returns
`void`

---

## moveReplacing

### Signature
```java
public static void moveReplacing(Path source, Path target) throws IOException
```

### Description
Moves `source` onto `target` with `StandardCopyOption.ATOMIC_MOVE` and `REPLACE_EXISTING`, retrying without `ATOMIC_MOVE` when the file system throws `AtomicMoveNotSupportedException`. Parent directories are not created, and any other `IOException` (missing source, permission denied, locked target) propagates to the caller.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `source` | `Path` | Existing file to move; non-null. |
| `target` | `Path` | Destination path, replaced if it already exists; its parent directory must already exist. |

### Returns
`void`

---

## forceFile

### Signature
```java
public static void forceFile(Path path)
```

### Description
Best-effort `fsync` of one file: opens a read-only `FileChannel` and calls `force(true)`, silently ignoring `FileNotFoundException`, any other `IOException`, and `UnsupportedOperationException`. Callers use it after copying journal or backup files so the copy is durable.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | File to force; a missing or unforceable file is ignored rather than reported. |

### Returns
`void`

---

## forceDirectory

### Signature
```java
public static void forceDirectory(Path directory)
```

### Description
Best-effort `fsync` of a directory entry after a rename: opens the directory as a `FileChannel` and calls `force(true)`, swallowing all failures. Platforms that cannot open or force directories degrade to a no-op.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `directory` | `Path` | Directory whose entry table should be flushed; failures are ignored. |

### Returns
`void`

---

## writeAndSync

### Signature
```java
private static void writeAndSync(Path path, byte[] bytes) throws IOException
```

### Description
Private helper that opens `path` with `CREATE`, `TRUNCATE_EXISTING`, and `WRITE`, writes the whole byte buffer in a loop until it is drained, then calls `channel.force(true)` before try-with-resources closes the channel. A failed or partial write propagates as `IOException`, leaving cleanup to the caller.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Temporary file to create or overwrite; non-null. |
| `bytes` | `byte[]` | Exact bytes to write; non-null. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcAtomicFiles_SDD.md](./LvcAtomicFiles_SDD.md)
