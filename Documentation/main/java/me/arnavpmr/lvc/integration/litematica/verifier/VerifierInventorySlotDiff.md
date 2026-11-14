# VerifierInventorySlotDiff

> **Software Detailed Documentation:** [VerifierInventorySlotDiff_SDD.md](./VerifierInventorySlotDiff_SDD.md)  
> **Source File:** [VerifierInventorySlotDiff.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventorySlotDiff.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [VerifierInventorySlotDiff (Constructor)](#verifierinventoryslotdiff-constructor)
- [getOverlayColor](#getoverlaycolor)
- [getRenderColor](#getrendercolor)
- [See Also](#see-also)


## Usage

`VerifierInventorySlotDiff` classifies a single slot of an inventory comparison made by Litematica's schematic verifier: the expected and found stacks match, a stack was added, a stack is missing, or the item/count changed. [`VerifierInventoryPreview`](./VerifierInventoryPreview.md) assigns one constant per slot when it builds a preview, and [`VerifierInventoryOverlay`](./VerifierInventoryOverlay.md) reads `getOverlayColor()` to tint the slot in the open container screen; the preview's aggregate `renderColor()` uses `getRenderColor()` for the in-world highlight. Callers never construct the enum - they compare against the four constants and copy their colors into the render call. `MATCH` carries no color (`0` overlay, `null` render color), so a matching slot draws nothing.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierInventorySlotDiff.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventorySlotDiff.java
skinparam packageStyle rectangle

rectangle "VerifierInventorySlotDiff.java" <<FileLevel>> as file_VerifierInventorySlotDiff {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_VerifierInventorySlotDiff {
    component "VerifierInventorySlotDiff.java::<b>getOverlayColor()</b>" <<FunctionLevel>> as m_1
    component "VerifierInventorySlotDiff.java::<b>getRenderColor()</b>" <<FunctionLevel>> as m_2
  }
}

@enduml
```

PlantUML sources: [light theme](VerifierInventorySlotDiff_decomposition_light.puml) · [dark theme](VerifierInventorySlotDiff_decomposition_dark.puml)

---

## Fields

- `MATCH` (`VerifierInventorySlotDiff`)  -  Both sides agree, or both slots are empty; overlay color `0` and render color `null`, meaning "no highlight".
- `ADDED` (`VerifierInventorySlotDiff`)  -  The found inventory has a stack where the expected inventory is empty; overlay `0x8030FF30`, render color `Color4f.fromColor(0x30FF30, 1f)` (green).
- `REMOVED` (`VerifierInventorySlotDiff`)  -  The expected inventory has a stack that the found inventory lacks; overlay `0x80FF3030`, render color `Color4f.fromColor(0xFF3030, 1f)` (red).
- `CHANGED` (`VerifierInventorySlotDiff`)  -  Both sides hold a stack but the item or count differs; overlay `0x80FFFF30`, render color `Color4f.fromColor(0xFFFF30, 1f)` (yellow).
- `overlayColor` (`int`)  -  ARGB fill color drawn over the 16x16 slot rectangle; `0` for `MATCH`, otherwise the state's hue with `0x80` alpha so the stack remains visible underneath.
- `renderColor` (`Color4f`)  -  Opaque color used for in-world inventory highlighting; `null` for `MATCH`, the only constant without a color.

---

## VerifierInventorySlotDiff (Constructor)

### Signature
```java
VerifierInventorySlotDiff(int overlayColor, Color4f renderColor)
```

### Description
Stores the two colors for one diff state. It is invoked only by the constant declarations above, in declaration order, and performs no validation, so `MATCH` is the sole constant allowed to pass `null` as `renderColor`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `overlayColor` | `int` | ARGB color used for the GUI slot overlay; `0` means no overlay is drawn. |
| `renderColor` | `Color4f` | Render-side color for the state, or `null` for `MATCH`. |

### Returns
`VerifierInventorySlotDiff` instance.

---

## getOverlayColor

### Signature
```java
public int getOverlayColor()
```

### Description
Returns the stored ARGB overlay color. Consumers call it only after confirming the diff is not `MATCH`, so the `0` value of `MATCH` is never painted as an opaque black rectangle by well-behaved callers.

### Parameters
None.

### Returns
`int` - the ARGB overlay color; `0` for `MATCH`.

---

## getRenderColor

### Signature
```java
public Color4f getRenderColor()
```

### Description
Returns the stored render color. `VerifierInventoryPreview.renderColor()` uses the `REMOVED`, `CHANGED` and `ADDED` colors, preferring `REMOVED` and falling back to `CHANGED` when no slot-level state applies, so it never propagates the `null` of `MATCH`.

### Parameters
None.

### Returns
`Color4f` - the render color for this state, or `null` for `MATCH`.

---

## See Also

- **Software Detailed Design:** [VerifierInventorySlotDiff_SDD.md](./VerifierInventorySlotDiff_SDD.md)
