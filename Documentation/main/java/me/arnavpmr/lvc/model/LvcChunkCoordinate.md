# LvcChunkCoordinate

> **Software Detailed Documentation:** [LvcChunkCoordinate_SDD.md](./LvcChunkCoordinate_SDD.md)  
> **Source File:** [LvcChunkCoordinate.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/model/LvcChunkCoordinate.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [parse](#parse)
- [key](#key)
- [compareTo](#compareto)
- [See Also](#see-also)


## Usage

`LvcChunkCoordinate` identifies one sub-chunk of a site in chunk coordinates, i.e. block coordinates divided by the chunk extent and rounded down. It is the key type of the capture planner's chunk map and of the coordinate-keyed form of a site's hash references, where the same value travels as the string produced by `key()` and is rebuilt with `parse`. Instances are created directly with `new LvcChunkCoordinate(x, y, z)`; the record performs no validation, so zero and negative coordinates — legal for sites extending past the origin — are accepted. The `x()`, `y()` and `z()` accessors are implicit record accessors.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChunkCoordinate.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/model/LvcChunkCoordinate.java
skinparam packageStyle rectangle

rectangle "LvcChunkCoordinate.java" <<FileLevel>> as file_LvcChunkCoordinate {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcChunkCoordinate {
    component "LvcChunkCoordinate.java::<b>compareTo()</b>" <<FunctionLevel>> as m_1
    component "LvcChunkCoordinate.java::<b>key()</b>" <<FunctionLevel>> as m_2
    component "LvcChunkCoordinate.java::<b>parse()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "compare()" as ext_1

m_1 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcChunkCoordinate_decomposition_light.puml) · [dark theme](LvcChunkCoordinate_decomposition_dark.puml)

---

## Fields

- `x` (`int`)  -  Chunk-space X coordinate; may be negative for sites that extend left of the origin.
- `y` (`int`)  -  Chunk-space Y coordinate; may be negative for sites that extend below the origin.
- `z` (`int`)  -  Chunk-space Z coordinate; may be negative for sites that extend behind the origin.

---

## parse

### Signature
```java
public static LvcChunkCoordinate parse(String key)
```

### Description
Parses the canonical `"x,y,z"` form produced by `key()`. The string is split on commas with a negative limit, so empty trailing segments are preserved; anything other than exactly three parts throws `IllegalArgumentException` with `LVC chunk key must have form x,y,z: <key>`. Each part is then parsed with `Integer.parseInt`, and a `NumberFormatException` is wrapped in an `IllegalArgumentException` (`LVC chunk key contains a non-integer coordinate: <key>`) with the original exception as cause. No trimming is applied, so surrounding whitespace fails.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `key` | `String` | Key in `x,y,z` form; non-null and without whitespace or empty parts. |

### Returns
The coordinate described by `key`.

---

## key

### Signature
```java
public String key()
```

### Description
Formats the coordinate as `x + "," + y + "," + z`, the exact form `parse` accepts. Capture stores this string as the chunk key in hash maps, and `LvcHashIndexCodec` regenerates it while decoding so that the in-memory maps stay keyed consistently.

### Parameters
None.

### Returns
The canonical `"x,y,z"` string for this coordinate.

---

## compareTo

### Signature
```java
public int compareTo(LvcChunkCoordinate other)
```

### Description
Orders coordinates by `x`, then `y`, then `z`, each with `Integer.compare`, and returns the first non-zero comparison. The ordering is consistent with `equals`, which makes the record safe as a `TreeMap` key; `LvcCapturePlanner` and `LvcHashIndexCodec` rely on it for deterministic iteration. A null argument fails with `NullPointerException` when the fields are read.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `other` | `LvcChunkCoordinate` | Coordinate to compare against; non-null. |

### Returns
A negative value, zero or a positive value following X-then-Y-then-Z order.

---

## See Also

- **Software Detailed Design:** [LvcChunkCoordinate_SDD.md](./LvcChunkCoordinate_SDD.md)
