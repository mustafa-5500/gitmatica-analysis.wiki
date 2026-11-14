# GitmaticaHudRenderer

> **Software Detailed Documentation:** [GitmaticaHudRenderer_SDD.md](./GitmaticaHudRenderer_SDD.md)  
> **Source File:** [GitmaticaHudRenderer.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaHudRenderer.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [onExtractGuiOverlayPost](#onextractguioverlaypost)
- [getProfilerSectionSupplier](#getprofilersectionsupplier)
- [See Also](#see-also)


## Usage

Package-private MaLiLib `IRenderer` hook that draws Gitmatica's queued in-game messages over the HUD. [`GitmaticaInitialization`](./GitmaticaInitialization.md) creates the single instance during client startup and registers it with `RenderEventHandler.getInstance().registerInGameGuiRenderer(...)`; nothing else constructs it. The renderer holds no state, draws only when no screen is open, and is driven on the client render thread each frame.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaHudRenderer.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaHudRenderer.java
skinparam packageStyle rectangle

rectangle "GitmaticaHudRenderer.java" <<FileLevel>> as file_GitmaticaHudRenderer {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaHudRenderer {
    component "GitmaticaHudRenderer.java::<b>getProfilerSectionSupplier()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaHudRenderer.java::<b>onExtractGuiOverlayPost()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "renderInGameMessages()" as ext_1

m_2 --> ext_1
@enduml
```

PlantUML sources: [light theme](GitmaticaHudRenderer_decomposition_light.puml) · [dark theme](GitmaticaHudRenderer_decomposition_dark.puml)

---

## onExtractGuiOverlayPost

### Signature
```java
public void onExtractGuiOverlayPost(GuiContext context, float partialTicks, ProfilerFiller profiler)
```

### Description
MaLiLib callback invoked after the GUI overlay has been extracted; it delegates directly to [`LvcGuiMessages.renderInGameMessages(context)`](../../gui/LvcGuiMessages.md), which expires old messages and draws the remaining boxes centered on screen, returning early while a screen is open or the HUD is hidden. The `partialTicks` and `profiler` arguments are unused.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `context` | `GuiContext` | MaLiLib draw context forwarded to the message renderer. |
| `partialTicks` | `float` | Frame interpolation factor supplied by MaLiLib; ignored here. |
| `profiler` | `ProfilerFiller` | Profiler supplied by MaLiLib; ignored here. |

### Returns
`void`

---

## getProfilerSectionSupplier

### Signature
```java
public Supplier<String> getProfilerSectionSupplier()
```

### Description
Returns the section name MaLiLib uses when profiling this renderer: a supplier that evaluates `LvcReference.MOD_ID + "_render_handler"`, i.e. `"gitmatica_render_handler"`.

### Parameters
None.

### Returns
`Supplier<String>` - a constant supplier of the profiler section name; never null.

---

## See Also

- **Software Detailed Design:** [GitmaticaHudRenderer_SDD.md](./GitmaticaHudRenderer_SDD.md)
