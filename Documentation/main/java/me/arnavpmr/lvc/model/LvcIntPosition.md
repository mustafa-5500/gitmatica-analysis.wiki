# LvcIntPosition

> **Software Detailed Documentation:** [LvcIntPosition_SDD.md](./LvcIntPosition_SDD.md)  
> **Source File:** [LvcIntPosition.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/model/LvcIntPosition.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [offset](#offset)
- [fromList](#fromlist)
- [See Also](#see-also)


## Usage

`LvcIntPosition` is Gitmatica's immutable integer 3-vector: it carries project-relative or world block coordinates as plain `int` components so capture, diff, checkout, and restore code can do coordinate arithmetic without depending on Minecraft's `BlockPos`. Callers construct it directly with `new LvcIntPosition(x, y, z)`, convert manifest vectors with `fromList`, and translate coordinates with `offset`; `LvcCapturePlanner.projectPosition` produces a project-relative position that is turned into a world position by adding the site origin (`origin.offset(projectPos)`). Record equality and hashing make it usable as a key in coordinate-keyed maps and sets in the world-reader test doubles. The canonical constructor performs no validation, so the caller owns coordinate range and consistency; `fromList` only enforces the element count.

---

## Decomposition Diagram

Function-level call decomposition for `LvcIntPosition.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/model/LvcIntPosition.java
skinparam packageStyle rectangle

rectangle "LvcIntPosition.java" <<FileLevel>> as file_LvcIntPosition {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcIntPosition {
    component "LvcIntPosition.java::<b>LvcIntPosition()</b>" <<FunctionLevel>> as m_1
    component "LvcIntPosition.java::<b>fromList()</b>" <<FunctionLevel>> as m_2
    component "LvcIntPosition.java::<b>offset()</b>" <<FunctionLevel>> as m_3
  }
}

m_1 <--> m_3
m_1 <--> m_1
m_1 <--> m_2
m_2 <--> m_1
m_3 <--> m_1
@enduml
```

PlantUML sources: [light theme](LvcIntPosition_decomposition_light.puml) · [dark theme](LvcIntPosition_decomposition_dark.puml)

---

## Fields

- `x` (`int`)  -  First coordinate (east/west axis); the record component behind the `x()` accessor. No range restriction at construction time.
- `y` (`int`)  -  Second coordinate (vertical axis); the record component behind the `y()` accessor.
- `z` (`int`)  -  Third coordinate (north/south axis); the record component behind the `z()` accessor.

---

## offset

### Signature
```java
public LvcIntPosition offset(LvcIntPosition other)
```

### Description
Returns a new position equal to the component-wise sum of this position and `other`; neither operand is mutated. It is the standard way project-relative coordinates are lifted into world coordinates, for example in `LvcTrackedBlockCursor.positions` and `LvcMinecraftWorldReader`. The addition is plain `int` arithmetic with no overflow guard, and a `null` argument fails with `NullPointerException` when its components are read.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `other` | `LvcIntPosition` | Non-null offset to add component-wise; usually the site placement origin or a chunk-local offset. |

### Returns
A new `LvcIntPosition` holding the component-wise sum.

---

## fromList

### Signature
```java
public static LvcIntPosition fromList(List<Integer> values)
```

### Description
Converts a manifest-style coordinate vector into a position, reading index `0` as `x`, `1` as `y`, and `2` as `z`. It is the conversion used for manifest region vectors (`LvcManifest.Region.min()`/`size()`) and site placement origins (`LvcSitePlacement.origin()`), so callers never index the lists themselves. A `null` list or a list whose size is not exactly `3` throws `IllegalArgumentException` with the message `"LVC position must contain three coordinates"`; elements are not range-checked here and a `null` element fails with `NullPointerException` during unboxing.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `values` | `List<Integer>` | Exactly three coordinates in `x`, `y`, `z` order; must be non-null, must have size `3`, and must not contain `null` elements. |

### Returns
A new `LvcIntPosition` built from the three list entries.

---

## See Also

- **Software Detailed Design:** [LvcIntPosition_SDD.md](./LvcIntPosition_SDD.md)
