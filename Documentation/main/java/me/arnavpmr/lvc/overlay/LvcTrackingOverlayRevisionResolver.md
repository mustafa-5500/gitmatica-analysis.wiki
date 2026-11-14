# LvcTrackingOverlayRevisionResolver

> **Software Detailed Documentation:** [LvcTrackingOverlayRevisionResolver_SDD.md](./LvcTrackingOverlayRevisionResolver_SDD.md)  
> **Source File:** [LvcTrackingOverlayRevisionResolver.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevisionResolver.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcTrackingOverlayRevisionResolver (Constructor)](#lvctrackingoverlayrevisionresolver-constructor)
- [resolve](#resolve)
- [displayName](#displayname)
- [shortCommit](#shortcommit)
- [See Also](#see-also)


## Usage

`LvcTrackingOverlayRevisionResolver` turns a requested [`LvcTrackingOverlayRevision`](LvcTrackingOverlayRevision.md) into the concrete commit ids needed to build an overlay, and renders the display name that encodes that choice. `LvcSemanticOverlayTask` calls `resolve` from `init()` when the user asked for the current or parent revision, then uses `displayName` as the Litematica placement and overlay name. `resolve` opens the repository with JGit and throws `IOException`, so callers run it on the task thread that drives the overlay build, not during rendering. The class is a static utility and is never instantiated.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayRevisionResolver.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevisionResolver.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayRevisionResolver.java" <<FileLevel>> as file_LvcTrackingOverlayRevisionResolver {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayRevisionResolver {
    component "LvcTrackingOverlayRevisionResolver.java::<b>LvcTrackingOverlayRevisionResolver()</b>" <<FunctionLevel>> as m_1
    component "LvcTrackingOverlayRevisionResolver.java::<b>displayName()</b>" <<FunctionLevel>> as m_2
    component "LvcTrackingOverlayRevisionResolver.java::<b>resolve()</b>" <<FunctionLevel>> as m_3
    component "LvcTrackingOverlayRevisionResolver.java::<b>shortCommit()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "LvcTrackingOverlayRevisionTarget()" as ext_2
cloud "resolveCommit()" as ext_1

m_2 <--> m_4
m_3 --> ext_1
m_3 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayRevisionResolver_decomposition_light.puml) · [dark theme](LvcTrackingOverlayRevisionResolver_decomposition_dark.puml)

---

## LvcTrackingOverlayRevisionResolver (Constructor)

### Signature
```java
private LvcTrackingOverlayRevisionResolver()
```

### Description
Empty private constructor that keeps this static-only resolver non-instantiable.

### Parameters
None.

### Returns
`LvcTrackingOverlayRevisionResolver` instance.

---

## resolve

### Signature
```java
public static LvcTrackingOverlayRevisionTarget resolve(Path repositoryDirectory,
                                                           LvcTrackingOverlayRevision revision) throws IOException
```

### Description
Null-checks both arguments, opens `Git.open(repositoryDirectory.toFile())` and a `RevWalk` in a try-with-resources block, and resolves `"HEAD"` through [`LvcGitTreeReader.resolveCommit`](../git/LvcGitTreeReader.md). For `CURRENT` the target carries the HEAD id as both head and source commit with `airSchematic == false`; for `PARENT` it carries the parsed first parent, or `sourceCommitId == null` with `airSchematic == true` when HEAD has no parent. Failures to open the repository, resolve HEAD or parse an object propagate as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root containing `.git`; must be non-null and must be openable by `Git.open`. |
| `revision` | `LvcTrackingOverlayRevision` | Requested revision (`CURRENT` or `PARENT`); must be non-null. |

### Returns
`LvcTrackingOverlayRevisionTarget`  -  the resolved head commit id, the optional source commit id and the air-schematic flag.

---

## displayName

### Signature
```java
public static String displayName(String projectName, LvcTrackingOverlayRevisionTarget target)
```

### Description
Builds the overlay name used for the Litematica placement and for the persisted descriptor. Air targets produce `"<project> @ <head[0..8]>^ (air)"`, marking that the tracked content is the empty schematic used when HEAD has no parent; other targets produce `"<project> @ <sourceCommitId[0..8]>"`. A non-air target whose `sourceCommitId` is `null` fails in `Objects.requireNonNull`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | Manifest project name shown before the `@`; must be non-null. |
| `target` | `LvcTrackingOverlayRevisionTarget` | Target returned by `resolve`; must be non-null. |

### Returns
`String`  -  display name such as `My Project @ 1a2b3c4d` or `My Project @ 1a2b3c4d^ (air)`.

---

## shortCommit

### Signature
```java
private static String shortCommit(String commitId)
```

### Description
Returns the first `Math.min(8, commitId.length())` characters of the commit id, matching the eight-character token that `LvcTrackingOverlayService.trackingOverlayDisplayName` uses for non-revision overlays. It performs no validation, so shorter ids are returned whole and callers must pass a non-null id.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Commit hash or prefix; must be non-null. |

### Returns
`String`  -  up to eight leading characters of the id.

---

## See Also

- **Software Detailed Design:** [LvcTrackingOverlayRevisionResolver_SDD.md](./LvcTrackingOverlayRevisionResolver_SDD.md)
