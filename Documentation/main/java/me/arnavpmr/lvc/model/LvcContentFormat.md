# LvcContentFormat

> **Software Detailed Documentation:** [LvcContentFormat_SDD.md](./LvcContentFormat_SDD.md)  
> **Source File:** [LvcContentFormat.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/model/LvcContentFormat.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcContentFormat (Constructor)](#lvccontentformat-constructor)
- [defaultHashIndexPath](#defaulthashindexpath)
- [See Also](#see-also)


## Usage

`LvcContentFormat` collects the on-disk content-format identifiers for an LVC repository: the chunk object tag, the hash-index tag, the digest name and the hash-index file location and extension. Codecs and repository setup code read these constants instead of hard-coded literals, so writers and readers cannot drift apart. The class is never instantiated; its constants are referenced statically from `LvcManifest` (content defaults, site hash validation, default index paths), `LvcChunkStore` (digest name and object directory) and `LvcHashIndexCodec` (format tag, directory and extension aliases).

---

## Decomposition Diagram

Function-level call decomposition for `LvcContentFormat.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/model/LvcContentFormat.java
skinparam packageStyle rectangle

rectangle "LvcContentFormat.java" <<FileLevel>> as file_LvcContentFormat {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcContentFormat {
    component "LvcContentFormat.java::<b>LvcContentFormat()</b>" <<FunctionLevel>> as m_1
    component "LvcContentFormat.java::<b>defaultHashIndexPath()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "matches()" as ext_1

m_2 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcContentFormat_decomposition_light.puml) · [dark theme](LvcContentFormat_decomposition_dark.puml)

---

## Fields

- `CHUNK_FORMAT` (`String`)  -  Format tag `"lvcchunk-raw-v1"` recorded for raw chunk objects.
- `HASH_INDEX_FORMAT` (`String`)  -  Format tag `"lvchash-index-raw-v1"` for hash-index files.
- `HASH_ALGORITHM` (`String`)  -  Digest name used for chunk hashes and hash-index object ids; exactly `"sha256"`, also used as the prefix of every object id (`sha256:<hex>`).
- `HASH_INDEX_DIRECTORY` (`String`)  -  Repository-relative directory `"indexes"` holding per-site hash indexes.
- `HASH_INDEX_EXTENSION` (`String`)  -  Extension `".lvcidx"` appended to hash-index files and required by manifest path validation.

---

## LvcContentFormat (Constructor)

### Signature
```java
private LvcContentFormat()
```

### Description
Private no-op constructor that prevents instantiation of this constants class. It has no body and no side effects; the class exists only to be referenced statically.

### Parameters
None.

### Returns
`LvcContentFormat` instance.

---

## defaultHashIndexPath

### Signature
```java
public static String defaultHashIndexPath(String siteId)
```

### Description
Builds the repository-relative path `indexes/<siteId>.lvcidx` for a site's hash index. The id is trimmed and must match `[A-Za-z0-9._-]+` so it is safe as a file name; other input throws `IllegalArgumentException` (`LVC site id is not safe for an index file name: <siteId>`). A null id fails earlier in `Objects.requireNonNull`. Note that the trimmed value is used only for the path — `LvcManifest.Site` keeps the original id string.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `siteId` | `String` | Site identifier from the manifest; non-null and restricted to letters, digits, `.`, `_`, `-` after trimming. |

### Returns
`String`  -  repository-relative index path for the site.

---

## See Also

- **Software Detailed Design:** [LvcContentFormat_SDD.md](./LvcContentFormat_SDD.md)
