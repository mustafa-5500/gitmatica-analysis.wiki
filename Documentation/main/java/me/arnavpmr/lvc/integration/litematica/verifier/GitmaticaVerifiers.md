# GitmaticaVerifiers

> **Software Detailed Documentation:** [GitmaticaVerifiers_SDD.md](./GitmaticaVerifiers_SDD.md)  
> **Source File:** [GitmaticaVerifiers.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifiers.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [GitmaticaVerifiers (Constructor)](#gitmaticaverifiers-constructor)
- [extension](#extension)
- [See Also](#see-also)


## Usage

`GitmaticaVerifiers` is the single entry point for widening a Litematica `SchematicVerifier` to Gitmatica's [`GitmaticaVerifier`](./GitmaticaVerifier.md) extension interface, which the verifier mixin implements on Litematica's verifier class. Every Gitmatica call site - change-viewer code, verifier diff grouping, the start workflow and the schematic render mixins - goes through `extension` so the cast and its failure message exist in one place. The class is never instantiated and has no state.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaVerifiers.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifiers.java
skinparam packageStyle rectangle

rectangle "GitmaticaVerifiers.java" <<FileLevel>> as file_GitmaticaVerifiers {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaVerifiers {
    component "GitmaticaVerifiers.java::<b>GitmaticaVerifiers()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaVerifiers.java::<b>extension()</b>" <<FunctionLevel>> as m_2
  }
}

@enduml
```

PlantUML sources: [light theme](GitmaticaVerifiers_decomposition_light.puml) · [dark theme](GitmaticaVerifiers_decomposition_dark.puml)

---

## GitmaticaVerifiers (Constructor)

### Signature
```java
private GitmaticaVerifiers()
```

### Description
Private no-op constructor that makes the static-accessor class non-instantiable.

### Parameters
None.

### Returns
`GitmaticaVerifiers` instance.

---

## extension

### Signature
```java
public static GitmaticaVerifier extension(SchematicVerifier verifier)
```

### Description
Returns `verifier` viewed as `GitmaticaVerifier` when the mixin has been applied; otherwise it throws `IllegalStateException("Gitmatica verifier mixin was not applied")` instead of letting a bare `ClassCastException` escape. Because `null` never satisfies `instanceof`, a null argument also takes the exception path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `verifier` | `SchematicVerifier` | Verifier instance to widen; callers pass a live verifier whose class has been transformed by the verifier mixin. |

### Returns
`GitmaticaVerifier` - the same object viewed through the extension interface; never null.

---

## See Also

- **Software Detailed Design:** [GitmaticaVerifiers_SDD.md](./GitmaticaVerifiers_SDD.md)
