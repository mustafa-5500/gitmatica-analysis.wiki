# LvcProjectPositions

> **Software Detailed Documentation:** [LvcProjectPositions_SDD.md](./LvcProjectPositions_SDD.md)  
> **Source File:** [LvcProjectPositions.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/project/LvcProjectPositions.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcProjectPositions (Constructor)](#lvcprojectpositions-constructor)
- [blockPosToArray](#blockpostoarray)
- [blockPosToList](#blockpostolist)
- [blockPosFromList](#blockposfromlist)
- [readBlockPosArray](#readblockposarray)
- [See Also](#see-also)


## Usage

`LvcProjectPositions` is the coordinate adapter for the project package: LVC manifests and site placements store positions as three-integer lists, Litematica and Minecraft APIs use `BlockPos`, and JSON payloads use arrays. Manifest-facing code calls `blockPosToList` and `blockPosFromList` when it moves origins, region bounds and placements across that boundary, while the Gson helpers produce and read the `[x, y, z]` form. The class is never instantiated and holds no state; callers must supply non-null `BlockPos` values and lists of exactly three elements.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectPositions.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/project/LvcProjectPositions.java
skinparam packageStyle rectangle

rectangle "LvcProjectPositions.java" <<FileLevel>> as file_LvcProjectPositions {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectPositions {
    component "LvcProjectPositions.java::<b>LvcProjectPositions()</b>" <<FunctionLevel>> as m_1
    component "LvcProjectPositions.java::<b>blockPosFromList()</b>" <<FunctionLevel>> as m_2
    component "LvcProjectPositions.java::<b>blockPosToArray()</b>" <<FunctionLevel>> as m_3
    component "LvcProjectPositions.java::<b>blockPosToList()</b>" <<FunctionLevel>> as m_4
    component "LvcProjectPositions.java::<b>readBlockPosArray()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "of()" as ext_1

m_4 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcProjectPositions_decomposition_light.puml) · [dark theme](LvcProjectPositions_decomposition_dark.puml)

---

## LvcProjectPositions (Constructor)

### Signature
```java
private LvcProjectPositions()
```

### Description
Private no-op constructor that prevents instantiation of this static conversion helper.

### Parameters
None.

### Returns
`LvcProjectPositions` instance.

---

## blockPosToArray

### Signature
```java
public static JsonArray blockPosToArray(BlockPos pos)
```

### Description
Creates a new Gson `JsonArray` and appends the block's X, Y and Z as JSON numbers in that order. The array is a fresh mutable object owned by the caller, not a view of `pos`; a null `pos` fails with `NullPointerException` on the first `getX()` call.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Position to encode; must be non-null. |

### Returns
`JsonArray`  -  a three-element array `[x, y, z]`.

---

## blockPosToList

### Signature
```java
public static List<Integer> blockPosToList(BlockPos pos)
```

### Description
Returns `List.of(pos.getX(), pos.getY(), pos.getZ())`: an immutable three-integer list in X, Y, Z order, which is the representation used by `LvcManifest.Region` and `LvcSitePlacement`. A null `pos` fails with `NullPointerException`; the coordinates themselves are not range-checked.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Position to convert; must be non-null. |

### Returns
`List<Integer>`  -  unmodifiable list of exactly three coordinates.

---

## blockPosFromList

### Signature
```java
public static BlockPos blockPosFromList(List<Integer> values)
```

### Description
Validates that `values` is non-null and has exactly three elements, throwing `IllegalArgumentException("LVC position must contain three coordinates")` otherwise, then constructs a `BlockPos` from the three integers. Elements are unboxed, so a null element throws `NullPointerException` rather than the argument exception; no coordinate range check is applied.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `values` | `List<Integer>` | Three-element coordinate list in X, Y, Z order; null or wrongly sized values are rejected. |

### Returns
`BlockPos`  -  the position described by the list.

---

## readBlockPosArray

### Signature
```java
@Nullable
public static BlockPos readBlockPosArray(JsonObject obj, String key)
```

### Description
Returns `null` when `obj` has no member named `key`, when the member is not a JSON array, or when the array does not have exactly three elements. Otherwise it reads the three elements with `getAsInt()` and builds a `BlockPos`, so an array whose elements are JSON null, objects or non-numeric strings throws the corresponding Gson exception instead of returning `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `obj` | `JsonObject` | Object to read from; must be non-null. |
| `key` | `String` | Member name holding the coordinate array. |

### Returns
`BlockPos`  -  the decoded position, or `null` when the member is missing, not an array, or has the wrong length.

---

## See Also

- **Software Detailed Design:** [LvcProjectPositions_SDD.md](./LvcProjectPositions_SDD.md)
