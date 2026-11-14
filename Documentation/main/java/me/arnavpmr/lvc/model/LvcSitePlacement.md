# LvcSitePlacement

> **Software Detailed Documentation:** [LvcSitePlacement_SDD.md](./LvcSitePlacement_SDD.md)  
> **Source File:** [LvcSitePlacement.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/model/LvcSitePlacement.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSitePlacement (Constructor)](#lvcsiteplacement-constructor)
- [See Also](#see-also)


## Usage

`LvcSitePlacement` records where a site currently sits in a world: the dimension id and the world-space origin (block coordinates) that site-local positions are offset by. Capture tasks build it from the player's selection or the active schematic placement via `LvcProjectSelectionStorage.createSitePlacement`, `LvcSiteWorkPlan` carries it through a capture run, and capture readers offset projected positions by `origin` while world appliers use it as the base of the tracked area. The placement is transient runtime state — it is never written to the manifest or committed — and callers must compare `dimension()` with the current world's dimension before using it. The `dimension()` and `origin()` accessors are implicit record accessors.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSitePlacement.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/model/LvcSitePlacement.java
skinparam packageStyle rectangle

rectangle "LvcSitePlacement.java" <<FileLevel>> as file_LvcSitePlacement {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSitePlacement {
    component "LvcSitePlacement.java::<b>LvcSitePlacement()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcSitePlacement_decomposition_light.puml) · [dark theme](LvcSitePlacement_decomposition_dark.puml)

---

## Fields

- `dimension` (`String`)  -  Dimension id such as `minecraft:overworld`; non-blank, but not otherwise validated against the registry.
- `origin` (`List<Integer>`)  -  World-space origin as exactly three integers (X, Y, Z), copied into an unmodifiable list; may be negative and is never null.

---

## LvcSitePlacement (Constructor)

### Signature
```java
public LvcSitePlacement
```

### Description
Compact canonical constructor. It rejects a null or blank `dimension` with `IllegalArgumentException` (`LVC site placement dimension must not be blank`), copies `origin` with `List.copyOf` (a null list fails with `NullPointerException`), then requires exactly three coordinates and re-scans them for nulls. Because `List.copyOf` already rejects null elements, that final scan is defensive only; coordinate values themselves are unconstrained.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `dimension` | `String` | Dimension id; must be non-null and non-blank. |
| `origin` | `List<Integer>` | World-space origin; non-null, exactly three integers, no nulls. |

### Returns
`LvcSitePlacement` instance.

---

## See Also

- **Software Detailed Design:** [LvcSitePlacement_SDD.md](./LvcSitePlacement_SDD.md)
