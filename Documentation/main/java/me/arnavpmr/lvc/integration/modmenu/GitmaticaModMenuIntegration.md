# GitmaticaModMenuIntegration

> **Software Detailed Documentation:** [GitmaticaModMenuIntegration_SDD.md](./GitmaticaModMenuIntegration_SDD.md)  
> **Source File:** [GitmaticaModMenuIntegration.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/modmenu/GitmaticaModMenuIntegration.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [getModConfigScreenFactory](#getmodconfigscreenfactory)
- [See Also](#see-also)


## Usage

`GitmaticaModMenuIntegration` is the `modmenu` entrypoint declared in `fabric.mod.json`, so ModMenu instantiates it when the user opens Gitmatica's page in the mod list. Its factory defers creating [`GuiLvcConfigs`](../../gui/GuiLvcConfigs.md) until the config screen is actually opened, then wires that screen to the ModMenu-provided parent. The class is stateless and only referenced by ModMenu; Gitmatica's own startup path does not touch it.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaModMenuIntegration.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/modmenu/GitmaticaModMenuIntegration.java
skinparam packageStyle rectangle

rectangle "GitmaticaModMenuIntegration.java" <<FileLevel>> as file_GitmaticaModMenuIntegration {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaModMenuIntegration {
    component "GitmaticaModMenuIntegration.java::<b>getModConfigScreenFactory()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "GuiLvcConfigs()" as ext_1

m_1 --> ext_1
@enduml
```

PlantUML sources: [light theme](GitmaticaModMenuIntegration_decomposition_light.puml) · [dark theme](GitmaticaModMenuIntegration_decomposition_dark.puml)

---

## getModConfigScreenFactory

### Signature
```java
public ConfigScreenFactory<?> getModConfigScreenFactory()
```

### Description
Returns a factory lambda that builds a new `GuiLvcConfigs`, calls `setParent(parent)` with the screen ModMenu passes in, and returns the GUI as the screen to display. A fresh GUI is created per invocation, so reopening the screen does not reuse stale widget state, and the Back button returns to the ModMenu screen.

### Parameters
None.

### Returns
`ConfigScreenFactory<?>` - a non-null factory producing the Gitmatica config screen for a given parent screen.

---

## See Also

- **Software Detailed Design:** [GitmaticaModMenuIntegration_SDD.md](./GitmaticaModMenuIntegration_SDD.md)
