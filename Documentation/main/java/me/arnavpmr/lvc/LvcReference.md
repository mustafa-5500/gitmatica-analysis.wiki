# LvcReference

> **Software Detailed Documentation:** [LvcReference_SDD.md](./LvcReference_SDD.md)  
> **Source File:** [LvcReference.java](../../../../../../../src/main/java/me/arnavpmr/lvc/LvcReference.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcReference (Constructor)](#lvcreference-constructor)
- [See Also](#see-also)


## Usage

`LvcReference` holds the mod's identity strings - the Fabric mod id, the display name, and the running version - so no subsystem has to hard-code them. Config registration, config-key prefixes, texture identifiers, Litematica hotkey-category and `ModInfo` registration, HUD render-handler names, and the `GuiLvc*` screen titles all read these fields statically; the class is never instantiated. There is no precondition for using the fields: `MOD_ID` and `MOD_NAME` are fixed literals, while `MOD_VERSION` is populated from `Gitmatica.MOD_VERSION` when the class is first initialized, after Fabric has resolved the mod metadata.

---

## Decomposition Diagram

Function-level call decomposition for `LvcReference.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/LvcReference.java
skinparam packageStyle rectangle

rectangle "LvcReference.java" <<FileLevel>> as file_LvcReference {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcReference {
    component "LvcReference.java::<b>LvcReference()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcReference_decomposition_light.puml) · [dark theme](LvcReference_decomposition_dark.puml)

---

## Fields

- `MOD_ID` (`String`)  -  Fabric mod id, the literal `"gitmatica"`; namespaces config file names and keys (`gitmatica.json`, `gitmatica.config.*`), texture identifiers, the HUD render handler, and the Litematica `ConfigManager` registration.
- `MOD_NAME` (`String`)  -  Human-readable mod name, the literal `"Gitmatica"`; used as the Litematica hotkey category label and stored in the `ModInfo` passed to Litematica's config system.
- `MOD_VERSION` (`String`)  -  Version string copied from `Gitmatica.MOD_VERSION` at class-initialization time; not a compile-time constant, and the only field whose value depends on Fabric metadata.

---

## LvcReference (Constructor)

### Signature
```java
private LvcReference()
```

### Description
Private no-op constructor that keeps the constants holder non-instantiable; no Gitmatica code constructs `LvcReference`.

### Parameters
None.

### Returns
`LvcReference` instance.

---

## See Also

- **Software Detailed Design:** [LvcReference_SDD.md](./LvcReference_SDD.md)
