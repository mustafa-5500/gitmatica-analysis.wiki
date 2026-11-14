# LvcManifestJsonCodec

> **Software Detailed Documentation:** [LvcManifestJsonCodec_SDD.md](./LvcManifestJsonCodec_SDD.md)  
> **Source File:** [LvcManifestJsonCodec.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcManifestJsonCodec.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcManifestJsonCodec (Constructor)](#lvcmanifestjsoncodec-constructor)
- [decode](#decode)
- [encode](#encode)
- [hasLegacySerializedContent](#haslegacyserializedcontent)
- [requireNotNull](#requirenotnull)
- [See Also](#see-also)


## Usage

`LvcManifestJsonCodec` reads and writes the repository manifest `lvc.json`. `LvcSemanticRepository` calls `decode` for both working-tree and committed manifests and `encode` when writing versioned files, while `LvcSemanticMergeEngine` encodes three manifests to drive its semantic merge. The written schema is intentionally narrow - format, project name, and per-site identity, regions, and hash-index path - because chunk hashes live in external hash-index files that are hydrated after decoding; `hasLegacySerializedContent` exists to diagnose manifests that still embed the retired `content` block.

---

## Decomposition Diagram

Function-level call decomposition for `LvcManifestJsonCodec.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcManifestJsonCodec.java
skinparam packageStyle rectangle

rectangle "LvcManifestJsonCodec.java" <<FileLevel>> as file_LvcManifestJsonCodec {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcManifestJsonCodec {
    component "LvcManifestJsonCodec.java::<b>LvcManifestJsonCodec()</b>" <<FunctionLevel>> as m_1
    component "LvcManifestJsonCodec.java::<b>ManifestJson()</b>" <<FunctionLevel>> as m_2
    component "LvcManifestJsonCodec.java::<b>decode()</b>" <<FunctionLevel>> as m_3
    component "LvcManifestJsonCodec.java::<b>encode()</b>" <<FunctionLevel>> as m_4
    component "LvcManifestJsonCodec.java::<b>hasLegacySerializedContent()</b>" <<FunctionLevel>> as m_5
    component "LvcManifestJsonCodec.java::<b>requireNotNull()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "LvcManifest()" as ext_4
cloud "Site()" as ext_1
cloud "defaultContent()" as ext_5
cloud "id()" as ext_2
cloud "of()" as ext_3
cloud "validate()" as ext_6

m_3 <--> m_6
m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_4 --> ext_2
m_4 --> m_2
@enduml
```

PlantUML sources: [light theme](LvcManifestJsonCodec_decomposition_light.puml) · [dark theme](LvcManifestJsonCodec_decomposition_dark.puml)

---

## Fields

- `GSON` (`Gson`)  -  Shared `new GsonBuilder().setPrettyPrinting().create()` instance used for both directions; pretty output on encode, tolerant defaults on decode, no custom adapters or `serializeNulls`.

---

## LvcManifestJsonCodec (Constructor)

### Signature
```java
private LvcManifestJsonCodec()
```

### Description
Private no-op constructor that prevents instantiation of this static codec.

### Parameters
None.

### Returns
`LvcManifestJsonCodec` instance.

---

## decode

### Signature
```java
public static LvcManifest decode(String json)
```

### Description
Deserializes `json` into the private `ManifestJson` DTO, rejects a null parse result with `IllegalArgumentException("LVC manifest JSON is empty")`, and converts every `SiteJson` into an `LvcManifest.Site` with empty hash maps. The manifest is then built with `LvcManifest.Content.defaultContent()` and validated, so a wrong format tag, blank project name, duplicate site id, invalid region, or unsafe `hash_index` throws `IllegalArgumentException`; malformed JSON throws Gson's `JsonSyntaxException`. Any serialized `content` block is ignored, and hash references are left empty for the caller to hydrate from the site's hash index.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `json` | `String` | Manifest document text; null, blank, or empty input yields `IllegalArgumentException("LVC manifest JSON is empty")`. |

### Returns
`LvcManifest`  -  validated manifest with default content and no in-memory hash references.

---

## encode

### Signature
```java
public static String encode(LvcManifest manifest)
```

### Description
Maps each site to its JSON form (`id`, `name`, `dimension`, `regions`, `hash_index`) and pretty-prints a document containing only `format`, `name`, and `sites`. Chunk hashes and the content block are omitted, so the output depends on the manifest's sites but not on its full/tracked hash maps; the manifest is not validated first.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Manifest to serialize; non-null. |

### Returns
`String`  -  pretty-printed JSON manifest ending without a trailing newline.

---

## hasLegacySerializedContent

### Signature
```java
public static boolean hasLegacySerializedContent(String json)
```

### Description
Parses `json` with `JsonParser.parseString` and returns true only when the root is a JSON object that contains a `"content"` member, which older manifests serialized. Diagnostics use this to report that an embedded content block will be dropped on the next rewrite; malformed JSON throws `JsonSyntaxException` rather than returning false.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `json` | `String` | Manifest document text to inspect; non-null. |

### Returns
`boolean`  -  `true` when a root-level `content` member exists.

---

## requireNotNull

### Signature
```java
private static <T> T requireNotNull(T value, String label)
```

### Description
Returns `value` unchanged when non-null, otherwise throws `IllegalArgumentException("LVC " + label + " must not be null")`. `decode` uses it to turn a manifest without a `sites` array into a named error.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `T` | Value to check; may be null. |
| `label` | `String` | Field name inserted into the exception message, e.g. `"sites"`. |

### Returns
`T`  -  the same non-null value.

---

## See Also

- **Software Detailed Design:** [LvcManifestJsonCodec_SDD.md](./LvcManifestJsonCodec_SDD.md)
