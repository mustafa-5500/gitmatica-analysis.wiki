# MixinGuiSchematicSaveBase

> **Software Detailed Documentation:** [MixinGuiSchematicSaveBase_SDD.md](./MixinGuiSchematicSaveBase_SDD.md)  
> **Source File:** [MixinGuiSchematicSaveBase.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiSchematicSaveBase.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$addCreateProjectButton](#gitmaticaaddcreateprojectbutton)
- [See Also](#see-also)


## Usage

`MixinGuiSchematicSaveBase` adds a "Create Project" button next to the save button of Litematica's schematic save screen, giving Gitmatica's project-creation flow an entry point from the save GUI. After `GuiSchematicSaveBase.initGui` returns, the handler returns early unless the screen is a `GuiSchematicSave`, then appends a `ButtonGeneric` positioned from the width of Litematica's translated `litematica.gui.button.save_schematic` label. Pressing the button calls [`LvcCreateProjectAction.promptFromSaveGui`](../../gui/LvcCreateProjectAction.md), which validates the player, world and selection before prompting for a project name.

---

## Decomposition Diagram

Function-level call decomposition for `MixinGuiSchematicSaveBase.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiSchematicSaveBase.java
skinparam packageStyle rectangle

rectangle "MixinGuiSchematicSaveBase.java" <<FileLevel>> as file_MixinGuiSchematicSaveBase {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinGuiSchematicSaveBase {
    component "MixinGuiSchematicSaveBase.java::<b>addCreateProjectButton()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "addButton()" as ext_1
cloud "promptFromSaveGui()" as ext_2

m_1 --> ext_1
m_1 --> ext_2
@enduml
```

PlantUML sources: [light theme](MixinGuiSchematicSaveBase_decomposition_light.puml) · [dark theme](MixinGuiSchematicSaveBase_decomposition_dark.puml)

---

## gitmatica$addCreateProjectButton

### Signature
```java
@Inject(method = "initGui", at = @At("TAIL"))
private void gitmatica$addCreateProjectButton(CallbackInfo callbackInfo)
```

### Description
Casts `this` to `GuiSchematicSaveBase` (the compile-time type the mixin lacks) and returns unless the instance is a `GuiSchematicSave`. It translates `litematica.gui.button.save_schematic` to measure the existing save button, places the new button at `x = 10 + saveWidth + 14` and `y = 54`, sizes it to `getStringWidth(createLabel) + 10` by 20 using the translated `gitmatica.gui.button.lvc_project.create` label, and registers a listener that calls `LvcCreateProjectAction.promptFromSaveGui(gui)`. The button has no icon.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `callbackInfo` | `CallbackInfo` | Mixin callback; unused. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinGuiSchematicSaveBase_SDD.md](./MixinGuiSchematicSaveBase_SDD.md)
