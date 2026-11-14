# LvcSemanticScanMismatch

> **Software Detailed Documentation:** [LvcSemanticScanMismatch_SDD.md](./LvcSemanticScanMismatch_SDD.md)  
> **Source File:** [LvcSemanticScanMismatch.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticScanMismatch.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [summary](#summary)
- [See Also](#see-also)


## Usage

`LvcSemanticScanMismatch` describes one concrete reason a semantic scan or save-version found the world out of sync with HEAD. `LvcSemanticScanMismatchSampler.sample` creates entries for per-block state differences and for chunk-level tracked-hash differences, and the surrounding task stores them in `LvcSemanticScanResult.samples()` up to the requested limit. The scan, save-version and checkout-preflight tasks only log `summary()`; the record is display data and performs no validation or interpretation of its strings.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticScanMismatch.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticScanMismatch.java
skinparam packageStyle rectangle

rectangle "LvcSemanticScanMismatch.java" <<FileLevel>> as file_LvcSemanticScanMismatch {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticScanMismatch {
    component "LvcSemanticScanMismatch.java::<b>LvcSemanticScanMismatch()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticScanMismatch.java::<b>summary()</b>" <<FunctionLevel>> as m_2
  }
}

m_1 <--> m_2
@enduml
```

PlantUML sources: [light theme](LvcSemanticScanMismatch_decomposition_light.puml) · [dark theme](LvcSemanticScanMismatch_decomposition_dark.puml)

---

## Fields

- `chunkKey` (`String`)  -  Chunk key in `LvcChunkCoordinate.key()` form (`"x,y,z"`, integer chunk coordinates) identifying the chunk the mismatch belongs to.
- `position` (`String`)  -  `"x,y,z"` world block coordinates of the sampled mismatching block, or the sentinel `"<chunk>"` when the sampler reports the mismatch at chunk level.
- `expected` (`String`)  -  Expected-state display string: a canonical block state from the HEAD chunk, or a `<...>` sentinel such as `"<not tracked in HEAD>"` when the expected value is unavailable.
- `actual` (`String`)  -  Actual-state display string read from the live world via `LvcMinecraftWorldReader.blockStateString`, or a `<...>` sentinel such as `"<not captured>"`.

---

## summary

### Signature
```java
public String summary()
```

### Description
Formats the four components into a single diagnostics line: `chunk <chunkKey> at <position>: expected <expected>, server <actual>`. The literal word `server` labels the actual side even when the value is a sentinel, and every string is concatenated verbatim with no escaping or null handling.

### Parameters
None.

### Returns
`String`  -  the formatted mismatch line used by task diagnostic logs.

---

## See Also

- **Software Detailed Design:** [LvcSemanticScanMismatch_SDD.md](./LvcSemanticScanMismatch_SDD.md)
