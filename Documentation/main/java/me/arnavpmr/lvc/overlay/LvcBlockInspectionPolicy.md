# LvcBlockInspectionPolicy

> **Software Detailed Documentation:** [LvcBlockInspectionPolicy_SDD.md](./LvcBlockInspectionPolicy_SDD.md)  
> **Source File:** [LvcBlockInspectionPolicy.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcBlockInspectionPolicy.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcBlockInspectionPolicy (Constructor)](#lvcblockinspectionpolicy-constructor)
- [comparisonAirSentinel](#comparisonairsentinel)
- [isAirForCompactComparison](#isairforcompactcomparison)
- [shouldRenderBlockComparison](#shouldrenderblockcomparison)
- [comparisonHeading](#comparisonheading)
- [See Also](#see-also)


## Usage

`LvcBlockInspectionPolicy` is the decision layer that `MixinOverlayRenderer` consults while Litematica renders its block-info overlay, so that Gitmatica's semantic tracking overlays can compare added and removed blocks instead of falling back to Litematica's one-sided air details. Every method is a pure static function taking the `semanticTrackingPlacement` flag that the mixin derives from `LvcTrackingOverlayService.isSemanticTrackingPlacement`. When that flag is `false` the methods reproduce Litematica's original behavior; when it is `true` they treat `Blocks.VOID_AIR` as the "untracked position" sentinel and real `Blocks.AIR` as a comparable block. The class has no state and is never instantiated.

---

## Decomposition Diagram

Function-level call decomposition for `LvcBlockInspectionPolicy.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcBlockInspectionPolicy.java
skinparam packageStyle rectangle

rectangle "LvcBlockInspectionPolicy.java" <<FileLevel>> as file_LvcBlockInspectionPolicy {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcBlockInspectionPolicy {
    component "LvcBlockInspectionPolicy.java::<b>LvcBlockInspectionPolicy()</b>" <<FunctionLevel>> as m_1
    component "LvcBlockInspectionPolicy.java::<b>comparisonAirSentinel()</b>" <<FunctionLevel>> as m_2
    component "LvcBlockInspectionPolicy.java::<b>comparisonHeading()</b>" <<FunctionLevel>> as m_3
    component "LvcBlockInspectionPolicy.java::<b>isAirForCompactComparison()</b>" <<FunctionLevel>> as m_4
    component "LvcBlockInspectionPolicy.java::<b>shouldRenderBlockComparison()</b>" <<FunctionLevel>> as m_5
  }
}

m_5 <--> m_2
@enduml
```

PlantUML sources: [light theme](LvcBlockInspectionPolicy_decomposition_light.puml) · [dark theme](LvcBlockInspectionPolicy_decomposition_dark.puml)

---

## LvcBlockInspectionPolicy (Constructor)

### Signature
```java
private LvcBlockInspectionPolicy()
```

### Description
Empty private constructor that keeps this policy class non-instantiable.

### Parameters
None.

### Returns
`LvcBlockInspectionPolicy` instance.

---

## comparisonAirSentinel

### Signature
```java
public static BlockState comparisonAirSentinel(boolean semanticTrackingPlacement)
```

### Description
Chooses the block state that Litematica uses as its "air" sentinel in the block-info comparison: `Blocks.VOID_AIR.defaultBlockState()` for semantic tracking placements and `Blocks.AIR.defaultBlockState()` otherwise. The mixin installs the result through `@ModifyVariable` on `renderBlockInfoOverlay`, so under Gitmatica real air on the schematic side stays a comparable block while `VOID_AIR` marks positions without tracked data.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `semanticTrackingPlacement` | `boolean` | `true` when the selected placement renders a Gitmatica semantic tracking cache. |

### Returns
`BlockState`  -  the shared default state of `Blocks.VOID_AIR` or `Blocks.AIR`.

---

## isAirForCompactComparison

### Signature
```java
public static boolean isAirForCompactComparison(boolean semanticTrackingPlacement,
            BlockState state)
```

### Description
Answers Litematica's `BlockState.isAir()` query in `updateBlockInfoLines`: for semantic tracking placements it always returns `false`, which stops Litematica from collapsing an air-versus-block mismatch into a single panel, and for regular placements it returns `state.isAir()` unchanged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `semanticTrackingPlacement` | `boolean` | `true` for Gitmatica tracking placements. |
| `state` | `BlockState` | Block state being tested; must be non-null. |

### Returns
`boolean`  -  `false` for semantic tracking placements, otherwise the state's own `isAir()` result.

---

## shouldRenderBlockComparison

### Signature
```java
public static boolean shouldRenderBlockComparison(boolean semanticTrackingPlacement,
            BlockState stateSchematic,
            BlockState stateClient)
```

### Description
Decides whether the block-info overlay should show a two-column comparison. It returns `true` only when the two states differ, the client state is not the policy's air sentinel, the schematic state is not that sentinel, and the schematic state is not `Blocks.VOID_AIR`. The last condition hides positions without tracked data, while the sentinel choice lets semantic placements compare real air against a block — a case regular Litematica deliberately renders one-sided. States are compared by reference (`!=`), not by `equals`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `semanticTrackingPlacement` | `boolean` | `true` for Gitmatica tracking placements. |
| `stateSchematic` | `BlockState` | State from the tracked schematic side; must be non-null. |
| `stateClient` | `BlockState` | State in the client world; must be non-null. |

### Returns
`boolean`  -  `true` when a Before/After comparison should be rendered, `false` for identical states or an excluded sentinel.

---

## comparisonHeading

### Signature
```java
public static String comparisonHeading(boolean semanticTrackingPlacement,
            boolean schematicSide,
            String original)
```

### Description
Rewrites the compact block-detail headings for semantic tracking placements: the schematic side becomes `"Before:"` and the client side becomes `"After:"`. If `original` already ends with the vanilla label (`"Schematic:"` or `"Client:"`), that suffix is stripped and the new label appended; otherwise the method returns just the new label. With `semanticTrackingPlacement == false` the original string is returned untouched.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `semanticTrackingPlacement` | `boolean` | `true` for Gitmatica tracking placements. |
| `schematicSide` | `boolean` | `true` for the schematic column, `false` for the client column. |
| `original` | `String` | Heading line Litematica is about to add; must be non-null. |

### Returns
`String`  -  `"Before:"`, `"After:"`, or a rewritten line that keeps any prefix preceding the vanilla label.

---

## See Also

- **Software Detailed Design:** [LvcBlockInspectionPolicy_SDD.md](./LvcBlockInspectionPolicy_SDD.md)
