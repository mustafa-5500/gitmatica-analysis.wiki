# LvcTrackingOverlayDescriptorStore

> **Software Detailed Documentation:** [LvcTrackingOverlayDescriptorStore_SDD.md](./LvcTrackingOverlayDescriptorStore_SDD.md)  
> **Source File:** [LvcTrackingOverlayDescriptorStore.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayDescriptorStore.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcTrackingOverlayDescriptorStore (Constructor)](#lvctrackingoverlaydescriptorstore-constructor)
- [write](#write)
- [read](#read)
- [path](#path)
- [See Also](#see-also)


## Usage

`LvcTrackingOverlayDescriptorStore` persists the descriptor that records which commit, site, dimension, Litematica cache file, overlay name and revision the currently rendered tracking overlay represents. [`LvcTrackingOverlayService`](LvcTrackingOverlayService.md) is the only caller: it writes a descriptor whenever it attaches an overlay and reads it back when it validates, reuses or refreshes that overlay after a restart. The file is JSON under `.git/lvc-cache` and is never committed; a missing or unparseable file is reported as `null` rather than as an error. The class is package-private and is never instantiated.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayDescriptorStore.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `CACHE_DIRECTORY` (`String`)  -  Package-private constant `"lvc-cache"`; the directory under `.git` that holds the descriptor and the generated Litematica cache files. Shared with `LvcTrackingOverlayService` and with [`LvcTrackingOverlayDescriptor`](LvcTrackingOverlayDescriptor.md).
- `DESCRIPTOR_FILE` (`String`)  -  Private constant `"tracking-overlay.json"`; the descriptor's file name inside `CACHE_DIRECTORY`.
- `GSON` (`Gson`)  -  Shared `Gson` instance created by `new GsonBuilder().setPrettyPrinting().create()`; used for both serialization and deserialization, with the record component names as JSON properties.

---

## LvcTrackingOverlayDescriptorStore (Constructor)

### Signature
```java
private LvcTrackingOverlayDescriptorStore()
```

### Description
Empty private constructor that keeps this static-only store non-instantiable.

### Parameters
None.

### Returns
`LvcTrackingOverlayDescriptorStore` instance.

---

## write

### Signature
```java
static boolean write(Path repositoryDirectory, LvcTrackingOverlayDescriptor descriptor)
```

### Description
Serializes the descriptor with `GSON.toJson` and writes it to `path(repositoryDirectory)` through [`LvcAtomicFiles`](../storage/LvcAtomicFiles.md), which creates `.git/lvc-cache`, writes and syncs a temporary file, then replaces the target atomically. Returns `true` on success; an `IOException` is logged through [`LvcDiagnostics`](../LvcDiagnostics.md) with the repository and message and reported as `false`, so the caller can skip descriptor-dependent cache pruning instead of failing the overlay load.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose `.git/lvc-cache/tracking-overlay.json` is written; only its absolute normalized form is used. |
| `descriptor` | `LvcTrackingOverlayDescriptor` | Descriptor snapshot to persist, as produced by `LvcTrackingOverlayService.overlayDescriptor`. |

### Returns
`boolean`  -  `true` when the file was written; `false` when the write failed.

---

## read

### Signature
```java
@Nullable
static LvcTrackingOverlayDescriptor read(Path repositoryDirectory)
```

### Description
Returns `null` immediately when the descriptor path is not a regular file; otherwise reads the file as UTF-8 and parses it into [`LvcTrackingOverlayDescriptor`](LvcTrackingOverlayDescriptor.md). `IOException`, `JsonParseException`, `IllegalArgumentException` and `NullPointerException` are all caught, logged at debug level, and converted to `null`, so a damaged cache cannot break overlay loading.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose descriptor is read. |

### Returns
`LvcTrackingOverlayDescriptor`  -  the parsed descriptor, or `null` when it is absent, unreadable or invalid.

---

## path

### Signature
```java
static Path path(Path repositoryDirectory)
```

### Description
Builds the canonical descriptor location `<repo>/.git/lvc-cache/tracking-overlay.json` by converting the repository path to an absolute normalized path, resolving `".git"`, `CACHE_DIRECTORY` and `DESCRIPTOR_FILE`, and normalizing again. Every read and write goes through this method, so both directions agree on the exact file.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; may be relative, since it is converted to an absolute normalized path. |

### Returns
`Path`  -  absolute normalized descriptor path.

---

## See Also

- **Software Detailed Design:** [LvcTrackingOverlayDescriptorStore_SDD.md](./LvcTrackingOverlayDescriptorStore_SDD.md)
