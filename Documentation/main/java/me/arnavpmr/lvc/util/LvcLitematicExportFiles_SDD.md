# LvcLitematicExportFiles — Software Detailed Design

> **API Documentation:** [LvcLitematicExportFiles.md](./LvcLitematicExportFiles.md)  
> **Source File:** [LvcLitematicExportFiles.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/util/LvcLitematicExportFiles.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `writeDeterministic()`](#5-writedeterministic)
- [6. `write()`](#6-write)
- [7. `targetFile()`](#7-targetfile)
- [8. `commitBaseName()`](#8-commitbasename)
- [9. `litematicOutputPath()`](#9-litematicoutputpath)
- [10. `LitematicExportFile` (record)](#10-litematicexportfile-record)


## Usage

Both export paths call this class: the headless API `LvcSemanticProjectOperations.exportCommitToLitematic` and the GUI row action `LvcSchematicPlacementRowActions` use `commitBaseName` plus `writeDeterministic`, while the task `LvcSemanticExportTask` resolves the target in `init()` with `targetFile` and writes it later in its write phase with `write`. The GUI call happens on the client thread, the task call on the scheduler thread, and the class stays stateless in both cases  -  every decision is derived from the arguments. The lifecycle is therefore just the caller's: no handles are cached, and the only side effects are the directory creation, the optional debug log, and the schematic file itself.

---

## 1. Overview

The class exists so that every exported schematic gets the same predictable, filesystem-safe name for a given project and commit, and so that the "resolve the name" and "write the file" steps can be used separately. `commitBaseName` produces `<project>-<first 8 characters of the commit id>`; `litematicOutputPath` sanitizes that string with malilib's `FileNameUtils`, enforces the Litematica extension, and resolves it under the caller's output directory; `write` then delegates to `LitematicaSchematic.writeToFile` with the overwrite flag set.

The invariants are simple and local. A name never contains characters that `FileNameUtils` rejects, it always ends with `LitematicaSchematic.FILE_EXTENSION`, and it depends on nothing but the caller's project name, commit id, and directory, so re-exporting a commit replaces its file instead of accumulating copies. A failed `writeToFile` is converted into an `IOException` that names the target path, which lets the task and GUI paths surface the same message. The class never caches a path, never checks file contents, and never deletes anything.

Nested types: `LitematicExportFile`  -  public record `(Path path, String fileName)` carrying the resolved path and the sanitized file name; no validation, no extra methods.

---

## Decomposition Diagram

Function-level call decomposition for `LvcLitematicExportFiles.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/util/LvcLitematicExportFiles.java
skinparam packageStyle rectangle

rectangle "LvcLitematicExportFiles.java" <<FileLevel>> as file_LvcLitematicExportFiles {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcLitematicExportFiles {
    component "LvcLitematicExportFiles.java::<b>LitematicExportFile()</b>" <<FunctionLevel>> as m_1
    component "LvcLitematicExportFiles.java::<b>LvcLitematicExportFiles()</b>" <<FunctionLevel>> as m_2
    component "LvcLitematicExportFiles.java::<b>commitBaseName()</b>" <<FunctionLevel>> as m_3
    component "LvcLitematicExportFiles.java::<b>litematicOutputPath()</b>" <<FunctionLevel>> as m_4
    component "LvcLitematicExportFiles.java::<b>targetFile()</b>" <<FunctionLevel>> as m_5
    component "LvcLitematicExportFiles.java::<b>write()</b>" <<FunctionLevel>> as m_6
    component "LvcLitematicExportFiles.java::<b>writeDeterministic()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "debug()" as ext_5
cloud "exists()" as ext_3
cloud "normalize()" as ext_2
cloud "path()" as ext_4
cloud "resolve()" as ext_1

m_4 --> ext_1
m_4 --> ext_2
m_5 <--> m_4
m_5 --> m_1
m_6 --> ext_3
m_6 --> ext_4
m_6 --> ext_5
m_7 <--> m_5
m_7 --> m_6
@enduml
```

PlantUML sources: [light theme](LvcLitematicExportFiles_decomposition_light.puml) · [dark theme](LvcLitematicExportFiles_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.util;
```

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Objects;

import me.arnavpmr.lvc.LvcDiagnostics;
import fi.dy.masa.litematica.schematic.LitematicaSchematic;
import fi.dy.masa.malilib.util.FileNameUtils;
```

- `java.io.IOException`  -  the checked failure of directory creation and of the Litematica write.
- `java.nio.file.Files` and `java.nio.file.Path`  -  creating the output directory, testing whether the target already exists, resolving and normalizing paths.
- `java.util.Objects`  -  `requireNonNull` guards at every public entry point.
- [`LvcDiagnostics`](../LvcDiagnostics.md)  -  one debug line per write recording the target and whether it overwrites.
- `LitematicaSchematic`  -  the `writeToFile` writer and the `FILE_EXTENSION` constant appended to names.
- `FileNameUtils`  -  malilib's two-stage sanitization of the base name into a safe file name.

---

## 3. Class Declaration

```java
public final class LvcLitematicExportFiles
{
```

`final` with a private constructor: a utility holder for naming and writing, with no instance state.

---

## 4. Constructor

```java
private LvcLitematicExportFiles()
```

Empty private constructor that prevents instantiation of the utility class.

---

## 5. `writeDeterministic()`

```java
public static LitematicExportFile writeDeterministic(LitematicaSchematic schematic, Path outputDirectory, String baseName) throws IOException
```

Resolves the target with `targetFile(outputDirectory, baseName)`, passes it and the schematic to `write`, and returns the same `LitematicExportFile` to the caller. The method adds nothing else: no existence check, no rename, no cleanup. Its determinism comes entirely from `targetFile`, so two calls with the same `baseName` and directory produce the same path, and the overwrite in `write` keeps exactly one file on disk.

---

## 6. `write()`

```java
public static void write(LitematicaSchematic schematic, Path outputDirectory, LitematicExportFile file) throws IOException
```

Validates the three arguments with `Objects.requireNonNull`, creates `outputDirectory` via `Files.createDirectories` (which throws `IOException` if a parent is a file or permissions deny it), and records `Files.exists(file.path())` as the `overwrite` flag of a `LvcDiagnostics.debug` line. It then calls `schematic.writeToFile(outputDirectory, file.fileName(), true)`; the `true` allows replacing an existing file, and a `false` return is turned into `IOException("Failed to write LVC export: " + file.path())`. Only `file.fileName()` reaches Litematica, so the record's `path` must be the path under `outputDirectory`  -  the factories in this class guarantee that.

---

## 7. `targetFile()`

```java
public static LitematicExportFile targetFile(Path outputDirectory, String baseName)
```

Null-checks both arguments, computes the path through `litematicOutputPath`, and builds the record with the path and `path.getFileName().toString()`. Reading the name back from the path  -  rather than re-sanitizing the input  -  guarantees the returned `fileName` is exactly the sanitized name that `write` hands to Litematica. No I/O and no directory creation happen here.

---

## 8. `commitBaseName()`

```java
public static String commitBaseName(String projectName, String commitId)
```

Trims both strings and rejects blanks with `IllegalArgumentException` (`"LVC export project name must not be blank"`, `"LVC export commit id must not be blank"`), because a blank component cannot form a useful file name. The returned string is `projectName + "-" + commitId.substring(0, Math.min(8, cleanCommitId.length()))`, so a short or abbreviated id is used whole. The result is intentionally unsanitized  -  the project name may contain spaces or punctuation, which `litematicOutputPath` converts  -  and truncation to eight characters keeps names stable and short while matching Git's usual abbreviation.

---

## 9. `litematicOutputPath()`

```java
private static Path litematicOutputPath(Path outputDirectory, String fileNameIn)
```

Applies `FileNameUtils.generateSimpleUnicodeSafeFileName` to the raw name, appends `LitematicaSchematic.FILE_EXTENSION` when the result does not already end with it, then applies `FileNameUtils.generateSafeFileName` for the final, stricter filter. The name is resolved against `outputDirectory` and normalized, which removes redundant segments so the returned path is stable for logging and messages. The method is pure path arithmetic: it does not create directories, check existence, or validate that the name is non-empty.

---

## 10. `LitematicExportFile` (record)

```java
public record LitematicExportFile(Path path, String fileName)
```

Immutable return value shared by `targetFile` and `writeDeterministic` and later stored in `LvcExportResult`. `path` is the normalized output path used for logging, error text, and the export result, while `fileName` is the sanitized name passed to `LitematicaSchematic.writeToFile` and shown in GUI success messages. The record has no compact constructor, so both components are stored as given and may be `null` if a caller constructs one directly; only `path()` and `fileName()` exist beyond the canonical constructor.
