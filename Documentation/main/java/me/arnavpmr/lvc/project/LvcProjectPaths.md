# LvcProjectPaths

> **Software Detailed Documentation:** [LvcProjectPaths_SDD.md](./LvcProjectPaths_SDD.md)  
> **Source File:** [LvcProjectPaths.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/project/LvcProjectPaths.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcProjectPaths (Constructor)](#lvcprojectpaths-constructor)
- [reposDirectory](#reposdirectory)
- [repositoryDirectory](#repositorydirectory)
- [minecraftDisplayPath](#minecraftdisplaypath)
- [normalizeDisplayName](#normalizedisplayname)
- [validateProjectDirectoryName](#validateprojectdirectoryname)
- [See Also](#see-also)


## Usage

`LvcProjectPaths` is the single definition of where Gitmatica stores its projects and which project names are legal: every repository is an immediate child of `<gameRunDirectory>/gitmatica-projects`, and the name used for that child directory is normalized and validated here. The project-creation paths (`LvcCreateProjectAction`, `LvcSemanticProjectOperations`, `LvcSemanticInitProjectTask`), the project browser and the interrupted-operation prompt all resolve paths through this class before touching the file system. All methods are static and stateless; `repositoryDirectory` is the validation gate callers use before `Files.createDirectories`, and it throws `IllegalArgumentException` for names that would escape the projects root.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectPaths.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `REPOS_DIRECTORY` (`String`)  -  Name of the directory that holds all LVC repositories, literal value `"gitmatica-projects"`; resolved against the game run directory by `reposDirectory`.

---

## LvcProjectPaths (Constructor)

### Signature
```java
private LvcProjectPaths()
```

### Description
Private no-op constructor that prevents instantiation of this path-helper class; it has no state to initialize.

### Parameters
None.

### Returns
`LvcProjectPaths` instance.

---

## reposDirectory

### Signature
```java
public static Path reposDirectory(Path gameRunDirectory)
```

### Description
Returns `gameRunDirectory.resolve(REPOS_DIRECTORY).normalize()` after a null check on `gameRunDirectory`. It does not make the result absolute, create the directory, or check that it exists; a relative game directory therefore yields a relative projects path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gameRunDirectory` | `Path` | Game run directory supplied by Minecraft (`Minecraft.getInstance().gameDirectory.toPath()`); non-null, existence not required. |

### Returns
`Path`  -  the projects root below the given game directory, normalized but possibly relative.

---

## repositoryDirectory

### Signature
```java
public static Path repositoryDirectory(Path gameRunDirectory, String projectName)
```

### Description
Normalizes the requested name with `normalizeDisplayName` (blank or null becomes `lvc-project-<epochMillis>`), validates it with `validateProjectDirectoryName`, then resolves it directly under the absolute normalized projects root. The resolved path must be a direct child of that root, otherwise `IllegalArgumentException` is thrown; this is a second guard on top of the name validation, so `..`, absolute paths and nested names cannot escape the root. The returned path is rebuilt from the non-absolutized `reposDirectory` call, so it stays relative when `gameRunDirectory` is relative; the method does not create or open the directory.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gameRunDirectory` | `Path` | Game run directory used as the base of the projects root; non-null. |
| `projectName` | `String` | Requested display name; may be null or blank, in which case a timestamped default is generated. |

### Returns
`Path`  -  the repository directory to create or open, normalized and guaranteed to sit directly under the projects root.

---

## minecraftDisplayPath

### Signature
```java
public static Path minecraftDisplayPath(Path gameRunDirectory, Path path)
```

### Description
Converts an absolute path inside the Minecraft game directory into a `.minecraft`-prefixed path suitable for chat or GUI messages. Both arguments are made absolute and normalized first; a path outside the game directory (or on another root) throws `IllegalArgumentException` rather than being rendered relative.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gameRunDirectory` | `Path` | Game run directory that must contain `path`; non-null. |
| `path` | `Path` | Absolute or relative path to display; it is normalized before the containment check. |

### Returns
`Path`  -  `.minecraft/<path relative to the game directory>`.

---

## normalizeDisplayName

### Signature
```java
public static String normalizeDisplayName(String projectName)
```

### Description
Returns the trimmed project name, or the generated default `"lvc-project-" + Instant.now().toEpochMilli()` when the input is null or blank. Trimming is the only transformation: case, spaces inside the name and non-ASCII characters are preserved, and no uniqueness check is performed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | User-supplied project name; null and blank are accepted and replaced by the default. |

### Returns
`String`  -  a non-blank display name.

---

## validateProjectDirectoryName

### Signature
```java
private static void validateProjectDirectoryName(String displayName)
```

### Description
Enforces the rules that keep a project name safe as a single directory entry: non-blank, not `"."` or `".."`, no `/` or `\`, no ISO control characters, and not an absolute path according to `Path.of(displayName).isAbsolute()`. Each violation throws `IllegalArgumentException` with a message naming the rule. Platform-reserved names (for example Windows device names) and trailing dots or spaces are not screened here and surface later as file-system errors.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `displayName` | `String` | Normalized display name to validate; must be non-null. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcProjectPaths_SDD.md](./LvcProjectPaths_SDD.md)
