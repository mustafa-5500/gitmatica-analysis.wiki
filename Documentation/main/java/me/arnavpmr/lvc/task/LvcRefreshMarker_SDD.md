# LvcRefreshMarker — Software Detailed Design

> **API Documentation:** [LvcRefreshMarker.md](./LvcRefreshMarker.md)  
> **Source File:** [LvcRefreshMarker.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcRefreshMarker.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `write()`](#6-write)
- [7. `exists()`](#7-exists)
- [8. `read()`](#8-read)
- [9. `delete()`](#9-delete)
- [10. `markerPath()`](#10-markerpath)
- [11. `writeAtomic()`](#11-writeatomic)
- [12. `tempPath()`](#12-temppath)
- [13. `Entry`](#13-entry)


## Usage

World-rewriting tasks call `LvcRefreshMarker.write` as their last step: `LvcSemanticCheckoutTask.Apply` writes it from `result()` next to deleting the operation journal, and `LvcSemanticClearTask`, `LvcSemanticDiscardTask` and `LvcRemoteServerApplyTask` write it once the world has been rewritten. `LvcTrackingOverlayService.removeTrackingOverlay` also writes it, with reason `"overlay_reload"`, because a transient overlay removal must survive a logout, while `closeTrackingOverlay` (an explicit project close) writes nothing. `GuiLvcProjectController` checks `exists` while loading a project and schedules a semantic tracking overlay reload when the flag is present; `delete` runs from `GuiLvcProjectController.clearRefreshMarkerAfterOverlay` and `GuiLvcChangeViewer.clearRefreshMarkerAfterOverlaySwitch`, both inside try/catch blocks that downgrade a failure to a warning. The class is stateless and thread-agnostic: each call performs one small file operation on the calling thread, typically the Litematica task tick thread or the client thread.

---

## 1. Overview

The marker is a durable hint that lives beside the repository's Git metadata rather than in tracked content, so it survives world reloads and game restarts without appearing in commits or in the working tree. It records why a refresh is needed (`reason`), which commit was applied when that is known (`targetCommit`), and when it was written (`createdAt`); the GUI only needs the file's presence, while the payload documents the cause for diagnostics and tests. The invariant it protects is that a world mutated by Gitmatica is never displayed through a stale overlay.

The marker is lifetime-bound to the overlay: it is written when the world or the overlay state stops matching the repository, and deleted only after the overlay has been rebuilt, so a failed reload leaves the flag in place for the next attempt. An explicit project close deliberately writes nothing, which keeps a reopened project from triggering an unnecessary reload.

Collaborators are deliberately narrow: `LvcOperationJournal.gitLocalDirectory` decides whether the marker sits in `.git` or in the repository root, `LvcAtomicFiles` provides the temp-file/atomic-replace write, Gson handles the JSON payload, and `LvcDiagnostics` logs writes and clears at debug level. The fixed temp-file name means concurrent writers to one repository would collide, which is acceptable because `LvcTaskRegistry` allows only one foreground operation per repository at a time.

Nested types: `Entry` - immutable payload record with `reason`, `targetCommit` (nullable) and `createdAt`; serialized one-to-one to the marker JSON.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRefreshMarker.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcRefreshMarker.java
skinparam packageStyle rectangle

rectangle "LvcRefreshMarker.java" <<FileLevel>> as file_LvcRefreshMarker {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRefreshMarker {
    component "LvcRefreshMarker.java::<b>Entry()</b>" <<FunctionLevel>> as m_1
    component "LvcRefreshMarker.java::<b>LvcRefreshMarker()</b>" <<FunctionLevel>> as m_2
    component "LvcRefreshMarker.java::<b>delete()</b>" <<FunctionLevel>> as m_3
    component "LvcRefreshMarker.java::<b>exists()</b>" <<FunctionLevel>> as m_4
    component "LvcRefreshMarker.java::<b>markerPath()</b>" <<FunctionLevel>> as m_5
    component "LvcRefreshMarker.java::<b>read()</b>" <<FunctionLevel>> as m_6
    component "LvcRefreshMarker.java::<b>tempPath()</b>" <<FunctionLevel>> as m_7
    component "LvcRefreshMarker.java::<b>write()</b>" <<FunctionLevel>> as m_8
    component "LvcRefreshMarker.java::<b>writeAtomic()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "debug()" as ext_1
cloud "gitLocalDirectory()" as ext_2
cloud "readString()" as ext_4
cloud "resolve()" as ext_3
cloud "writeUtf8()" as ext_5

m_3 <--> m_5
m_3 <--> m_7
m_3 --> ext_1
m_4 <--> m_5
m_5 --> ext_2
m_5 --> ext_3
m_6 <--> m_5
m_6 --> ext_4
m_8 --> m_1
m_8 <--> m_5
m_8 --> m_9
m_8 --> ext_1
m_9 --> ext_5
m_9 <--> m_7
@enduml
```

PlantUML sources: [light theme](LvcRefreshMarker_decomposition_light.puml) · [dark theme](LvcRefreshMarker_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.time.Instant;
import java.util.Objects;
import javax.annotation.Nullable;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.JsonParseException;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.storage.LvcAtomicFiles;
```

- `java.io.IOException`, `java.nio.file.Files`, `java.nio.file.Path`  -  existence checks, UTF-8 read, atomic publication and deletion of the marker file.
- `java.nio.charset.StandardCharsets`  -  explicit UTF-8 decoding in `read`.
- `java.time.Instant`  -  source of the `createdAt` timestamp.
- `java.util.Objects`  -  `requireNonNull` guards on `write` arguments.
- `javax.annotation.Nullable`  -  marks the optional `targetCommit` on `write`, `read` and `Entry`.
- `com.google.gson.Gson`, `GsonBuilder`  -  the shared pretty-printing serializer and parser.
- `com.google.gson.JsonParseException`  -  the parse failure type converted to `IOException` in `read`.
- [`LvcDiagnostics`](../LvcDiagnostics.md)  -  debug logging of marker writes and clears.
- [`LvcAtomicFiles`](../storage/LvcAtomicFiles.md)  -  crash-safe temp-file write used by `writeAtomic`.

---

## 3. Class Declaration

```java
public final class LvcRefreshMarker
{
```

`final` with a private constructor: a static utility holder. It is `public` because callers in the GUI and task packages both use it, while its nested `Entry` record is public only so those callers can hold the returned value.

---

## 4. Instance Fields

```java
public static final String MARKER_FILE;
private static final String TEMP_SUFFIX;
private static final Gson GSON;
```

| Field | Type | Description |
|-------|------|-------------|
| `MARKER_FILE` | `String` | Constant file name `"lvc-refresh-needed.json"`; the only public knob describing the on-disk location. |
| `TEMP_SUFFIX` | `String` | Constant `".tmp"` appended to the temp sibling; private because it is only consulted by `tempPath`. |
| `GSON` | `Gson` | Shared pretty-printing instance; immutable after static initialization, so concurrent reads are safe. |

---

## 5. Constructor

```java
private LvcRefreshMarker()
```

Empty private constructor that makes the utility class non-instantiable. It has no side effects; all state in the class is static and initialized at class load.

---

## 6. `write()`

```java
public static Entry write(Path repositoryDirectory, String reason, @Nullable String targetCommit) throws IOException
```

The method first null-checks `repositoryDirectory` and `reason`, then constructs `new Entry(reason, targetCommit, Instant.now().toString())` so the timestamp is captured before any I/O. It resolves `markerPath(repositoryDirectory)`, creates the parent directory with `Files.createDirectories`, and publishes the pretty-printed JSON through `writeAtomic`. Only after the atomic move succeeds does it emit `LvcDiagnostics.debug` with repository, reason and target commit, and the freshly built `Entry` is returned so callers can log or display it. An `IOException` from directory creation or the atomic write propagates unchanged, and `LvcAtomicFiles` removes the temp file on failure so no partial marker is left behind.

---

## 7. `exists()`

```java
public static boolean exists(Path repositoryDirectory)
```

A single `Files.isRegularFile` call on `markerPath(repositoryDirectory)`. It deliberately does not parse the file, does not declare `IOException`, and returns `false` for a missing path or for a directory that happens to share the marker's name. This is the cheap probe `GuiLvcProjectController` runs when opening a project.

---

## 8. `read()`

```java
@Nullable
public static Entry read(Path repositoryDirectory) throws IOException
```

If the marker path is not a regular file the method returns `null` without opening anything. Otherwise it reads the whole file with `Files.readString(..., StandardCharsets.UTF_8)` and parses it with `GSON.fromJson`. Parse failures (`JsonParseException`, `IllegalArgumentException`, `NullPointerException`) are wrapped in `IOException("Invalid LVC refresh marker: " + path, e)`, preserving the cause so a corrupt marker can be reported by the caller instead of being mistaken for an absent one. Because Gson returns `null` for the JSON literal `null`, callers must treat that result the same as a missing marker. No production code path calls `read` today; `LvcOperationRecoveryIntegrationTest` uses it to assert that `reason()` and `targetCommit()` round-trip, and that `LvcTrackingOverlayService.removeTrackingOverlay` records the reason `"overlay_reload"`.

---

## 9. `delete()`

```java
public static void delete(Path repositoryDirectory)
```

Deletes both the marker and its `tempPath` sibling through `Files.deleteIfExists`, then logs `LVC refresh marker cleared`. Deleting the temp file as well recovers from a previous `write` that crashed between staging and rename. The method is idempotent; an `IOException` raised by either deletion propagates and the debug line is skipped, so a failed clear produces no success log entry.

---

## 10. `markerPath()`

```java
private static Path markerPath(Path repositoryDirectory)
```

Delegates directory selection to `LvcOperationJournal.gitLocalDirectory(repositoryDirectory)` and resolves `MARKER_FILE` inside it. That helper returns `<repository>/.git` when it is a directory, otherwise the repository root, so the marker lands inside Git metadata for normal clones and directly in the repository for project folders without a `.git` directory. Keeping this decision in one private method is what guarantees `write`, `exists`, `read` and `delete` address the same file.

---

## 11. `writeAtomic()`

```java
private static void writeAtomic(Path path, String json)
```

Forwards to `LvcAtomicFiles.writeUtf8(path, tempPath(path), json)`, passing an explicit temp path so the staging file name stays deterministic and can be cleaned up by `delete`. `LvcAtomicFiles` writes and fsyncs the temp file, moves it over `path` with `ATOMIC_MOVE` plus `REPLACE_EXISTING` (falling back to a plain replacing move when the file system refuses an atomic one), fsyncs the parent directory, and deletes the temp file if the move fails. No exception is caught here.

---

## 12. `tempPath()`

```java
private static Path tempPath(Path path)
```

Builds the staging path with `path.resolveSibling(path.getFileName() + TEMP_SUFFIX)`. Using a sibling instead of a system temp directory keeps the final rename on one file system, which is what makes the atomic move possible on Windows and POSIX alike.

---

## 13. `Entry`

```java
public record Entry(String reason, @Nullable String targetCommit, String createdAt)
```

The record is the complete schema of the marker file: three components that Gson maps to JSON properties of the same names. It is nested inside `LvcRefreshMarker` because it has no other consumer. The canonical constructor is generated, so there is no validation; `reason` is guaranteed non-null only because `write` null-checks before construction, while data read back from disk is trusted as parsed. `createdAt` is stored as the string produced by `Instant.now().toString()` and is never re-parsed in this class, so consumers that need an instant must parse it themselves. `targetCommit` is `@Nullable` and is written as JSON `null` when the marker is not commit-specific.
