# LvcTrackingOverlayDescriptorStore — Software Detailed Design

> **API Documentation:** [LvcTrackingOverlayDescriptorStore.md](./LvcTrackingOverlayDescriptorStore.md)  
> **Source File:** [LvcTrackingOverlayDescriptorStore.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayDescriptorStore.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `write()`](#6-write)
- [7. `read()`](#7-read)
- [8. `path()`](#8-path)


## Usage

[`LvcTrackingOverlayService`](LvcTrackingOverlayService.md) calls this store whenever it attaches or validates a tracking overlay: `write` after a successful build records what is on screen, and `read` before reuse decides whether the persisted descriptor still describes the current HEAD and cache file. All calls are synchronous disk I/O performed on the client/tick thread that runs the overlay task, so the store keeps no state and takes no locks. Failure never propagates outward: both directions degrade to `false` or `null` plus a debug line, and the overlay is rebuilt from the repository instead.

---

## 1. Overview

The store owns the on-disk representation of a loaded tracking overlay. That representation is a small JSON fingerprint (`commitId`, `siteId`, `dimension`, `cacheFile`, `overlayName`, `revision`) kept under the repository's `.git/lvc-cache` directory beside the generated Litematica schematic cache, so it is neither tracked by Git nor visible as project content. Persisting it lets Gitmatica re-attach the exact overlay after a game restart without rebuilding the schematic, and lets it notice that HEAD moved and the cached schematic is stale.

The class has three responsibilities: compute the one canonical path (`path`), write the descriptor atomically (`write` via [`LvcAtomicFiles`](../storage/LvcAtomicFiles.md)), and parse it defensively (`read`). Gson performs the mapping; because the record declares no custom `TypeAdapter`, the JSON property names are exactly the record component names. Every failure is non-fatal by design — the overlay service can always rebuild the schematic cache from the repository.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayDescriptorStore.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayDescriptorStore.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayDescriptorStore.java" <<FileLevel>> as file_LvcTrackingOverlayDescriptorStore {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayDescriptorStore {
    component "LvcTrackingOverlayDescriptorStore.java::<b>LvcTrackingOverlayDescriptorStore()</b>" <<FunctionLevel>> as m_1
    component "LvcTrackingOverlayDescriptorStore.java::<b>path()</b>" <<FunctionLevel>> as m_2
    component "LvcTrackingOverlayDescriptorStore.java::<b>read()</b>" <<FunctionLevel>> as m_3
    component "LvcTrackingOverlayDescriptorStore.java::<b>write()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "debug()" as ext_4
cloud "normalize()" as ext_1
cloud "readString()" as ext_3
cloud "resolve()" as ext_2
cloud "writeUtf8()" as ext_5

m_2 --> ext_1
m_2 --> ext_2
m_3 <--> m_2
m_3 --> ext_3
m_3 --> ext_4
m_4 --> ext_5
m_4 <--> m_2
m_4 --> ext_4
@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayDescriptorStore_decomposition_light.puml) · [dark theme](LvcTrackingOverlayDescriptorStore_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.overlay;
```

```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import javax.annotation.Nullable;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.JsonParseException;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.storage.LvcAtomicFiles;
```

- `java.io.IOException`  -  the failure type caught by both `write` and `read`.
- `java.nio.charset.StandardCharsets`, `java.nio.file.Files`, `java.nio.file.Path`  -  UTF-8 read, regular-file check, and path assembly.
- `javax.annotation.Nullable`  -  marks the "no descriptor" result of `read`.
- `com.google.gson.Gson`, `GsonBuilder`, `JsonParseException`  -  pretty-printed JSON serialization and parsing, plus the parse error type.
- [`LvcDiagnostics`](../LvcDiagnostics.md)  -  debug logging on both failure paths.
- [`LvcAtomicFiles`](../storage/LvcAtomicFiles.md)  -  atomic UTF-8 write: parent-directory creation, temporary file plus fsync, atomic replace, directory fsync.

---

## 3. Class Declaration

```java
final class LvcTrackingOverlayDescriptorStore
{
```

Package-private and `final` with a private constructor: an internal helper of `me.arnavpmr.lvc.overlay`, not part of the mod's public API. It holds only static members, so there is nothing to instantiate or extend.

---

## 4. Instance Fields

```java
static final String CACHE_DIRECTORY;
private static final String DESCRIPTOR_FILE;
private static final Gson GSON;
```

| Field | Type | Description |
|-------|------|-------------|
| `CACHE_DIRECTORY` | `String` | `"lvc-cache"`; package-private so the service and the descriptor share the directory name instead of duplicating the literal. |
| `DESCRIPTOR_FILE` | `String` | `"tracking-overlay.json"`; fixed file name, private to the store. |
| `GSON` | `Gson` | Pretty-printing Gson instance, immutable after class initialization and shared by `write` and `read`. |

---

## 5. Constructor

```java
private LvcTrackingOverlayDescriptorStore()
```

Empty private constructor; the class is a static utility and must never be instantiated.

---

## 6. `write()`

```java
static boolean write(Path repositoryDirectory, LvcTrackingOverlayDescriptor descriptor)
```

Resolves `path(repositoryDirectory)`, serializes the descriptor with `GSON.toJson`, and delegates the file work to `LvcAtomicFiles.writeUtf8(path, contents)`. That helper creates `.git/lvc-cache` when missing, writes and forces a temporary sibling, atomically replaces the descriptor, and forces the directory, so a concurrent reader never observes a half-written file. The method returns `true` after the write completes; an `IOException` is caught, logged with the repository path and message, and reported as `false`. The boolean matters to the caller: `LvcTrackingOverlayService.trackOverlay` prunes stale cache files only when the descriptor was persisted.

---

## 7. `read()`

```java
@Nullable
static LvcTrackingOverlayDescriptor read(Path repositoryDirectory)
```

Computes the descriptor path and returns `null` without reading anything when `Files.isRegularFile` is false. Otherwise it loads the whole file with `Files.readString(path, StandardCharsets.UTF_8)` and maps it through `GSON.fromJson(..., LvcTrackingOverlayDescriptor.class)`. The catch block covers `IOException`, `JsonParseException`, `IllegalArgumentException` and `NullPointerException`, logs `"ignored invalid descriptor"` and returns `null`, so the service treats an invalid cache exactly like a missing one and rebuilds. The record type is package-private, which Gson accesses reflectively.

---

## 8. `path()`

```java
static Path path(Path repositoryDirectory)
```

Normalizes the repository root to an absolute path, resolves `".git"`, then `CACHE_DIRECTORY`, then `DESCRIPTOR_FILE`, and normalizes the result once more. The layout matches the cache directory used by `LvcTrackingOverlayService.semanticTrackingCacheDirectory` and by `LvcTrackingOverlayDescriptor.cacheDirectory`, so descriptor, schematic caches and placement validation all agree on `<repo>/.git/lvc-cache`.
