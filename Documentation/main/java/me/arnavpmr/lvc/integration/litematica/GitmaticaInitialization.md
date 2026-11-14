# GitmaticaInitialization

> **Software Detailed Documentation:** [GitmaticaInitialization_SDD.md](./GitmaticaInitialization_SDD.md)  
> **Source File:** [GitmaticaInitialization.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaInitialization.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [registerModHandlers](#registermodhandlers)
- [See Also](#see-also)


## Usage

`GitmaticaInitialization` is Gitmatica's MaLiLib initialization handler: it performs every public registration the mod needs — config handler and config screen, keybind provider and callbacks, in-game HUD renderer, and world-load listener. [`Gitmatica`](../../Gitmatica.md)'s `onInitialize` creates one instance and registers it with `InitializationHandler`, and MaLiLib then calls `registerModHandlers` once during client startup. Litematica internals are not replaced here — they are integrated through narrow mixins — so this class only touches MaLiLib's public registries (`ConfigManager`, `Registry`, `InputEventHandler`, `RenderEventHandler`, and `WorldLoadHandler`). It has no fields, so the instance exists solely to satisfy the handler interface; the collaborators it creates stay registered for the rest of the client session.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaInitialization.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaInitialization.java
skinparam packageStyle rectangle

rectangle "GitmaticaInitialization.java" <<FileLevel>> as file_GitmaticaInitialization {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaInitialization {
    component "GitmaticaInitialization.java::<b>registerModHandlers()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "getInstance()" as ext_2
cloud "init()" as ext_1

m_1 --> ext_1
m_1 --> ext_2
@enduml
```

PlantUML sources: [light theme](GitmaticaInitialization_decomposition_light.puml) · [dark theme](GitmaticaInitialization_decomposition_dark.puml)

---

## registerModHandlers

### Signature
```java
public void registerModHandlers()
```

### Description
Performs the registrations in source order: calls [`LvcConfigs`](../../config/LvcConfigs.md)'s `init()` method and registers a new `LvcConfigs` config handler under `LvcReference.MOD_ID`; registers the [`GuiLvcConfigs`](../../gui/GuiLvcConfigs.md) factory through a `ModInfo` carrying the mod id and name; registers the shared [`LvcInputHandler`](../../config/LvcInputHandler.md) instance (`getInstance()`) as the keybind provider and then calls [`LvcKeyCallbacks`](../../config/LvcKeyCallbacks.md)'s `init()` method; registers a new [`GitmaticaHudRenderer`](./GitmaticaHudRenderer.md) as an in-game GUI renderer; and registers one [`GitmaticaWorldLoadListener`](./GitmaticaWorldLoadListener.md) as both the pre-load and post-load handler. Any exception from a collaborator propagates, so a failed registration aborts startup with the earlier registrations already in place. There is no idempotence guard; MaLiLib invokes the method once.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GitmaticaInitialization_SDD.md](./GitmaticaInitialization_SDD.md)
