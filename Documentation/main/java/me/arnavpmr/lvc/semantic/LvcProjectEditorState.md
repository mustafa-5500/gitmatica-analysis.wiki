# LvcProjectEditorState

> **Software Detailed Documentation:** [LvcProjectEditorState_SDD.md](./LvcProjectEditorState_SDD.md)  
> **Source File:** [LvcProjectEditorState.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcProjectEditorState.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcProjectEditorState (Constructor)](#lvcprojecteditorstate-constructor)
- [See Also](#see-also)


## Usage

`LvcProjectEditorState` is the immutable snapshot the project editor displays for a semantic project: the manifest project name, the active site's world-space placement origin, and the site's sub-regions. The static reader [`LvcSemanticProjectEditor`](LvcSemanticProjectEditor.md) exposes it through `readState(Path)`, which takes the name from `LvcManifest.name()`, converts the placement origin to a `BlockPos`, and passes the site's region list through the compact constructor. `GuiLvcProjectEditor` refreshes its cached copy whenever the editor reloads and behaves as if no state were loaded when that read throws. The component accessors are implicit record accessors; `regions` is always an unmodifiable copy, while `projectName` and `placementOrigin` rely on the manifest and placement that produced them being valid.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectEditorState.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcProjectEditorState.java
skinparam packageStyle rectangle

rectangle "LvcProjectEditorState.java" <<FileLevel>> as file_LvcProjectEditorState {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectEditorState {
    component "LvcProjectEditorState.java::<b>LvcProjectEditorState()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcProjectEditorState_decomposition_light.puml) · [dark theme](LvcProjectEditorState_decomposition_dark.puml)

---

## Fields

- `projectName` (`String`)  -  Manifest-level project name (`LvcManifest.name()`); stored as supplied and neither trimmed nor validated by this record.
- `placementOrigin` (`BlockPos`)  -  World-space origin of the active site's placement, built from the three-integer `LvcSitePlacement.origin()`; immutable because `BlockPos` is immutable.
- `regions` (`List<LvcManifest.Region>`)  -  Unmodifiable copy of the active site's sub-regions in manifest order; empty when the site has no regions yet.

---

## LvcProjectEditorState (Constructor)

### Signature
```java
public LvcProjectEditorState
```

### Description
Compact canonical constructor. It replaces `regions` with `List.copyOf(regions)`, so later mutations of the caller's list are invisible to the record and a null list or null element fails with `NullPointerException`. The other components are stored unchanged; no blank-name, dimension, or coordinate validation happens here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | Manifest project name; expected non-null and non-blank because `LvcManifest` validation produced it. |
| `placementOrigin` | `BlockPos` | World-space origin of the active site; expected non-null, stored by reference. |
| `regions` | `List<LvcManifest.Region>` | Sub-regions to expose; copied with `List.copyOf`, so it must be non-null and free of null elements. |

### Returns
`LvcProjectEditorState` instance.

---

## See Also

- **Software Detailed Design:** [LvcProjectEditorState_SDD.md](./LvcProjectEditorState_SDD.md)
