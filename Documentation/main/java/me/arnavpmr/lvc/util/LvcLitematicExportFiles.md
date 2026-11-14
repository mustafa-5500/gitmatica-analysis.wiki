# LvcLitematicExportFiles

> **Software Detailed Documentation:** [LvcLitematicExportFiles_SDD.md](./LvcLitematicExportFiles_SDD.md)  
> **Source File:** [LvcLitematicExportFiles.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/util/LvcLitematicExportFiles.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcLitematicExportFiles (Constructor)](#lvclitematicexportfiles-constructor)
- [writeDeterministic](#writedeterministic)
- [write](#write)
- [targetFile](#targetfile)
- [commitBaseName](#commitbasename)
- [litematicOutputPath](#litematicoutputpath)
- [LitematicExportFile (record)](#litematicexportfile-record)
- [See Also](#see-also)


## Usage

`LvcLitematicExportFiles` owns the naming and writing of exported `.litematic` files. `LvcSemanticProjectOperations.exportCommitToLitematic` and `LvcSchematicPlacementRowActions` build a base name with `commitBaseName` and hand it to `writeDeterministic`, while `LvcSemanticExportTask` resolves the target with `targetFile` in `init()` and writes it later with `write`; both paths end with a [`LitematicExportFile`](#litematicexportfile-record). Names are deterministic for a project and commit, and an existing target is overwritten rather than duplicated, so exporting the same commit twice leaves one file. The class is static and stateless; callers must pass a non-blank project name and commit id, and they receive an `IOException` when the directory cannot be created or Litematica refuses the write.

---

## Decomposition Diagram

Function-level call decomposition for `LvcLitematicExportFiles.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcLitematicExportFiles (Constructor)

### Signature
```java
private LvcLitematicExportFiles()
```

### Description
Private no-op constructor that keeps this static utility class non-instantiable.

### Parameters
None.

### Returns
`LvcLitematicExportFiles` instance.

---

## writeDeterministic

### Signature
```java
public static LitematicExportFile writeDeterministic(LitematicaSchematic schematic, Path outputDirectory, String baseName) throws IOException
```

### Description
Resolves the sanitized target with `targetFile(outputDirectory, baseName)`, writes the schematic through `write`, and returns the same record so the caller can report the path and file name. Because the name depends only on `baseName`, re-running the export overwrites the previous file instead of creating a second one.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematic` | `LitematicaSchematic` | Schematic to serialize; non-null and already populated. |
| `outputDirectory` | `Path` | Directory that receives the file; created if missing. |
| `baseName` | `String` | Un-sanitized name without the extension; typically from `commitBaseName`. |

### Returns
`LitematicExportFile`  -  the resolved path and the sanitized file name actually written.

---

## write

### Signature
```java
public static void write(LitematicaSchematic schematic, Path outputDirectory, LitematicExportFile file) throws IOException
```

### Description
Creates `outputDirectory` with `Files.createDirectories`, logs whether the target already exists through `LvcDiagnostics.debug`, and calls `schematic.writeToFile(outputDirectory, file.fileName(), true)`. A `false` return becomes `IOException("Failed to write LVC export: " + file.path())`. The write itself is driven by `file.fileName()`; `file.path()` is only used for logging and error text, so the two record components must be consistent with `outputDirectory`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematic` | `LitematicaSchematic` | Schematic to serialize; non-null. |
| `outputDirectory` | `Path` | Directory Litematica writes into; created when absent. |
| `file` | [`LitematicExportFile`](#litematicexportfile-record) | Target produced by `targetFile`; non-null. |

### Returns
`void`

---

## targetFile

### Signature
```java
public static LitematicExportFile targetFile(Path outputDirectory, String baseName)
```

### Description
Computes the output path with `litematicOutputPath` and wraps it together with the file name taken from that path. No file is touched, so the method is safe to call while validating or displaying the target before an export.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `outputDirectory` | `Path` | Directory the path is resolved against; non-null. |
| `baseName` | `String` | Un-sanitized base name, with or without the `.litematic` extension. |

### Returns
`LitematicExportFile`  -  resolved path plus sanitized file name.

---

## commitBaseName

### Signature
```java
public static String commitBaseName(String projectName, String commitId)
```

### Description
Trims both inputs and returns `projectName + "-" + commitId.substring(0, min(8, commitId.length()))`, so a commit is identified by the first eight characters of its hash. Blank input after trimming throws `IllegalArgumentException` with the messages `"LVC export project name must not be blank"` and `"LVC export commit id must not be blank"`. The result is not sanitized here; `litematicOutputPath` applies malilib's file-name sanitizers, and the eight-character prefix keeps names short while matching Git's usual abbreviation, so a collision requires two hashes that share the first eight characters.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | Manifest project name; trimmed and required to be non-blank. |
| `commitId` | `String` | Full or abbreviated commit hash; trimmed and required to be non-blank. |

### Returns
`String`  -  `<project>-<first 8 hash characters>`, without an extension.

---

## litematicOutputPath

### Signature
```java
private static Path litematicOutputPath(Path outputDirectory, String fileNameIn)
```

### Description
Sanitizes the name in two passes: `FileNameUtils.generateSimpleUnicodeSafeFileName` first, then `LitematicaSchematic.FILE_EXTENSION` is appended when the name does not already end with it, and `FileNameUtils.generateSafeFileName` runs on the result. The final name is resolved against `outputDirectory` and normalized before being returned; the file is not created here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `outputDirectory` | `Path` | Base directory for the resolved path; non-null. |
| `fileNameIn` | `String` | Raw base name, with or without an extension. |

### Returns
`Path`  -  normalized path of the file to write.

---

## LitematicExportFile (record)

### Signature
```java
public record LitematicExportFile(Path path, String fileName)
```

### Description
Public value object returned by `targetFile` and `writeDeterministic`, carried into `LvcExportResult` and GUI success messages. `path` is the normalized output path, while `fileName` is only the sanitized name that Litematica's `writeToFile` receives; both implicit accessors are `path()` and `fileName()`, and the record adds no validation or behavior.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Normalized output path under the export directory. |
| `fileName` | `String` | Sanitized file name, including the `.litematic` extension. |

### Returns
`LitematicExportFile` instance.

---

## See Also

- **Software Detailed Design:** [LvcLitematicExportFiles_SDD.md](./LvcLitematicExportFiles_SDD.md)
