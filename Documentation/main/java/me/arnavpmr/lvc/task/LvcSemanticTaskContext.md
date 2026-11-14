# LvcSemanticTaskContext

> **Software Detailed Documentation:** [LvcSemanticTaskContext_SDD.md](./LvcSemanticTaskContext_SDD.md)  
> **Source File:** [LvcSemanticTaskContext.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticTaskContext.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticTaskContext (Constructor)](#lvcsemantictaskcontext-constructor)
- [readActiveProject](#readactiveproject)
- [validatePlacementDimension](#validateplacementdimension)
- [ActiveProject](#activeproject)
- [See Also](#see-also)


## Usage

`LvcSemanticTaskContext` is the package-private entry point that semantic task classes use to resolve the project they operate on. `readActiveProject` validates that the repository holds a semantic LVC project and returns the manifest, default site, site and live placement as one immutable `ActiveProject`; `validatePlacementDimension` rejects work when the loaded site belongs to another dimension. Callers are the scan, commit, clear, discard, checkout, client/server comparison and remote apply tasks, which invoke it from `init()` or `step()` before touching chunks; the class is not instantiable and holds no state.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticTaskContext.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticTaskContext.java
skinparam packageStyle rectangle

rectangle "LvcSemanticTaskContext.java" <<FileLevel>> as file_LvcSemanticTaskContext {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticTaskContext {
    component "LvcSemanticTaskContext.java::<b>ActiveProject()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticTaskContext.java::<b>LvcSemanticTaskContext()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticTaskContext.java::<b>readActiveProject()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticTaskContext.java::<b>validatePlacementDimension()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "LvcUserActionException()" as ext_7
cloud "defaultSiteId()" as ext_3
cloud "dimensionId()" as ext_6
cloud "isSemanticProject()" as ext_1
cloud "readManifest()" as ext_2
cloud "requireSitePlacement()" as ext_5
cloud "site()" as ext_4

m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> m_1
m_4 --> ext_6
m_4 --> ext_7
@enduml
```

PlantUML sources: [light theme](LvcSemanticTaskContext_decomposition_light.puml) · [dark theme](LvcSemanticTaskContext_decomposition_dark.puml)

---

## LvcSemanticTaskContext (Constructor)

### Signature
```java
private LvcSemanticTaskContext()
```

### Description
Private no-op constructor that prevents instantiation of this static helper class.

### Parameters
None.

### Returns
`LvcSemanticTaskContext` instance.

---

## readActiveProject

### Signature
```java
static ActiveProject readActiveProject(Path repositoryDirectory) throws IOException
```

### Description
Requires a semantic project (`LvcSemanticRepository.isSemanticProject`), reads the manifest, picks `LvcSemanticRepository.defaultSiteId` (`"main"` when present, otherwise the first site) and resolves the site plus its current placement through `LvcTrackingOverlayService.requireSitePlacement`. A site with no tracked regions is rejected after the placement lookup, so the placement error wins when both problems exist. Failures surface as `IOException`: a plain message when the project is not semantic or has no tracked sub-regions, and `LvcUserActionException` with `Reason.MISSING_PLACEMENT` when no tracking placement is loaded.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root containing the `lvc.json` manifest; must not be null. |

### Returns
`ActiveProject`  -  the resolved manifest, site id, site and live placement.

---

## validatePlacementDimension

### Signature
```java
static void validatePlacementDimension(LvcSitePlacement placement, Level world) throws IOException
```

### Description
Compares `LvcMinecraftWorldReader.dimensionId(world)` with `placement.dimension()` and throws `LvcUserActionException` with `Reason.WRONG_DIMENSION` and the message `"Active LVC site is in <placement dimension> but current world is <world dimension>"` on mismatch. It reads the placement and the level but mutates nothing, so it is safe to call before any chunk work.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `LvcSitePlacement` | Placement resolved for the active site; dimension must not be blank and is supplied by `readActiveProject` or an equivalent lookup. |
| `world` | `Level` | Current client or server level whose dimension identifier is checked. |

### Returns
`void`

---

## ActiveProject

### Signature
```java
record ActiveProject(LvcManifest manifest, String siteId,
                     LvcManifest.Site site, LvcSitePlacement placement)
```

### Description
Immutable bundle of the four values a semantic task needs after project resolution, so callers do not re-read the manifest or re-resolve the placement per step. Accessors `manifest()`, `siteId()`, `site()` and `placement()` are implicit; there is no validation beyond the non-null guarantees of the collaborators that produced the values.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Parsed manifest of the repository's semantic project. |
| `siteId` | `String` | Id returned by `LvcSemanticRepository.defaultSiteId`, used to key later lookups. |
| `site` | `LvcManifest.Site` | The manifest site matching `siteId`, including its regions and hash references. |
| `placement` | `LvcSitePlacement` | Live placement currently loaded for the site, carrying its dimension and origin. |

### Returns
`ActiveProject` record instance.

---

## See Also

- **Software Detailed Design:** [LvcSemanticTaskContext_SDD.md](./LvcSemanticTaskContext_SDD.md)
