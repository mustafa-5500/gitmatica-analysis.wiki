# LvcProjectPaths — Software Detailed Design

> **API Documentation:** [LvcProjectPaths.md](./LvcProjectPaths.md)  
> **Source File:** [LvcProjectPaths.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/project/LvcProjectPaths.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `reposDirectory()`](#6-reposdirectory)
- [7. `repositoryDirectory()`](#7-repositorydirectory)
- [8. `minecraftDisplayPath()`](#8-minecraftdisplaypath)
- [9. `normalizeDisplayName()`](#9-normalizedisplayname)
- [10. `validateProjectDirectoryName()`](#10-validateprojectdirectoryname)


## Usage

Every project operation starts here: the create-project flows call `normalizeDisplayName` and `repositoryDirectory` before creating the repository, the project browser lists the result of `reposDirectory`, and success messages use `minecraftDisplayPath` to show the location in chat. The class has no state and no lifecycle and can be called from any thread; it performs no file-system I/O beyond provider-level `Path` operations, so callers still own creation, existence checks and error handling.

---

## 1. Overview

`LvcProjectPaths` centralizes the one layout rule the rest of the mod depends on: an LVC project lives at `<gameRunDirectory>/gitmatica-projects/<displayName>`, directly below the projects root. Keeping the rule in one class means the catalog, the creation tasks and the GUI cannot disagree about where a project is stored or what it is called.

The class also owns the name rules. `normalizeDisplayName` turns an empty input into a unique-enough timestamped default, while `validateProjectDirectoryName` rejects names that would make the repository path ambiguous or escape the root: separators, `.`/`..`, absolute paths and control characters. `repositoryDirectory` then adds a defensive second check by requiring the resolved path's parent to be exactly the absolute projects root. The rules are intentionally lexical rather than file-system based, so validation works even when the game directory does not exist yet; platform-specific names are left to the eventual create call.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectPaths.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/project/LvcProjectPaths.java
skinparam packageStyle rectangle

rectangle "LvcProjectPaths.java" <<FileLevel>> as file_LvcProjectPaths {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectPaths {
    component "LvcProjectPaths.java::<b>LvcProjectPaths()</b>" <<FunctionLevel>> as m_1
    component "LvcProjectPaths.java::<b>minecraftDisplayPath()</b>" <<FunctionLevel>> as m_2
    component "LvcProjectPaths.java::<b>normalizeDisplayName()</b>" <<FunctionLevel>> as m_3
    component "LvcProjectPaths.java::<b>reposDirectory()</b>" <<FunctionLevel>> as m_4
    component "LvcProjectPaths.java::<b>repositoryDirectory()</b>" <<FunctionLevel>> as m_5
    component "LvcProjectPaths.java::<b>validateProjectDirectoryName()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "indexOf()" as ext_4
cloud "normalize()" as ext_1
cloud "of()" as ext_2
cloud "resolve()" as ext_3

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_4 --> ext_3
m_4 --> ext_1
m_5 <--> m_3
m_5 --> m_6
m_5 <--> m_4
m_5 --> ext_1
m_5 --> ext_3
m_6 --> ext_4
m_6 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcProjectPaths_decomposition_light.puml) · [dark theme](LvcProjectPaths_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.project;
```

```java
import java.nio.file.Path;
import java.time.Instant;
import java.util.Objects;
```

- `java.nio.file.Path`  -  input and return type of every path method.
- `java.time.Instant`  -  supplies the epoch-millisecond suffix of the generated default project name.
- `java.util.Objects`  -  `requireNonNull` guards on the game run directory.

The class has no Minecraft, Git or Litematica dependency.

---

## 3. Class Declaration

```java
public final class LvcProjectPaths
{
```

`final` with a private constructor: a pure static helper that cannot be instantiated or extended.

---

## 4. Instance Fields

```java
public static final String REPOS_DIRECTORY;
```

| Field | Type | Description |
|-------|------|-------------|
| `REPOS_DIRECTORY` | `String` | Constant `"gitmatica-projects"`; the projects-root directory name hard-coded in this class. Never mutated. |

---

## 5. Constructor

```java
private LvcProjectPaths()
```

Empty private constructor that makes the utility class non-instantiable; it initializes nothing.

---

## 6. `reposDirectory()`

```java
public static Path reposDirectory(Path gameRunDirectory)
```

Null-checks the game directory, resolves `REPOS_DIRECTORY` against it and normalizes the result. No absolute conversion or file-system query happens, so the method is pure and can be used while constructing display paths. `deleteProject` in [`LvcProjectCatalog`](./LvcProjectCatalog.md) uses this method and then calls `toAbsolutePath().normalize()` itself before its containment check.

---

## 7. `repositoryDirectory()`

```java
public static Path repositoryDirectory(Path gameRunDirectory, String projectName)
```

First calls `normalizeDisplayName`, then `validateProjectDirectoryName`, then builds an absolute normalized projects root and resolves the name against it. The containment test requires both `target.startsWith(reposRoot)` and `reposRoot.equals(target.getParent())`, so only direct children pass; this is a defensive second guard, because validation already rejected separators, absolute paths and `.`/`..`. The value is rebuilt from `reposDirectory(gameRunDirectory)` rather than from the absolute `target` used for the containment check, so with a relative game directory the caller receives a relative path even though the safety check ran on an absolute copy; callers that need an absolute path convert it themselves. It does not create the directory or check for collisions - `LvcSemanticProjectOperations` and `LvcSemanticInitProjectTask` test `Files.exists` afterwards.

---

## 8. `minecraftDisplayPath()`

```java
public static Path minecraftDisplayPath(Path gameRunDirectory, Path path)
```

Normalizes both inputs to absolute paths and tests containment with `target.startsWith(gameDirectory)`; outside paths throw `IllegalArgumentException("Path must be inside the Minecraft game directory: ...")`. The return value is `Path.of(".minecraft").resolve(gameDirectory.relativize(target))`, which yields a display-only path such as `.minecraft/gitmatica-projects/My Project`; it is never used for file access.

---

## 9. `normalizeDisplayName()`

```java
public static String normalizeDisplayName(String projectName)
```

Returns the trimmed name, or `"lvc-project-" + Instant.now().toEpochMilli()` when the input is null or blank. Trimming means `" My Build "` and `"My Build"` resolve to the same directory; the generated fallback uses wall-clock milliseconds and is not checked for an existing directory, so two projects created in the same millisecond would collide and be reported later as `FileAlreadyExistsException`.

---

## 10. `validateProjectDirectoryName()`

```java
private static void validateProjectDirectoryName(String displayName)
```

Applies the ordered checks: blank name, `.`/`..`, either path separator, any ISO control character, and `Path.of(displayName).isAbsolute()`. Each failure throws `IllegalArgumentException` with a fixed message; success returns normally. The method does not resolve the name against the projects root, so callers must rely on `repositoryDirectory` for the containment guarantee, and it does not screen Windows reserved device names.
