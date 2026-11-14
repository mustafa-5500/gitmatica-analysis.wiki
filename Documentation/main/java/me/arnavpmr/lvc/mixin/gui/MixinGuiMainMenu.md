# MixinGuiMainMenu

> **Software Detailed Documentation:** [MixinGuiMainMenu_SDD.md](./MixinGuiMainMenu_SDD.md)  
> **Source File:** [MixinGuiMainMenu.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiMainMenu.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [getButtonWidth](#getbuttonwidth)
- [gitmatica$addProjectBrowserButton](#gitmaticaaddprojectbrowserbutton)
- [See Also](#see-also)


## Usage

`MixinGuiMainMenu` adds a "Project Browser" button to Litematica's main menu, giving Gitmatica's project browser an entry point that does not require a loaded world or a placement. When `GuiMainMenu.initGui` finishes, the handler creates an icon `ButtonGeneric` one column to the right of the menu's existing button column and opens [`GuiLvcProjectBrowser`](../../gui/GuiLvcProjectBrowser.md) when pressed. The handler runs on the client thread during screen initialisation, and the width it uses for the new button comes from the menu's own private `getButtonWidth()` through a `@Shadow` stub.

---

## Decomposition Diagram

Function-level call decomposition for `MixinGuiMainMenu.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiMainMenu.java
skinparam packageStyle rectangle

rectangle "MixinGuiMainMenu.java" <<FileLevel>> as file_MixinGuiMainMenu {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinGuiMainMenu {
    component "MixinGuiMainMenu.java::<b>addProjectBrowserButton()</b>" <<FunctionLevel>> as m_1
    component "MixinGuiMainMenu.java::<b>getButtonWidth()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "GuiLvcProjectBrowser()" as ext_2
cloud "addButton()" as ext_1

m_1 --> m_2
m_1 --> ext_1
m_1 --> ext_2
@enduml
```

PlantUML sources: [light theme](MixinGuiMainMenu_decomposition_light.puml) · [dark theme](MixinGuiMainMenu_decomposition_dark.puml)

---

## getButtonWidth

### Signature
```java
@Shadow
private int getButtonWidth()
```

### Description
Shadow declaration that aliases Litematica's private `GuiMainMenu.getButtonWidth()` when Mixin transforms the class. The body only throws `AssertionError` and is never executed; `gitmatica$addProjectBrowserButton` calls it so the new button matches the width Litematica computed for its own menu buttons.

### Parameters
None.

### Returns
`int`  -  the button width computed by Litematica's main menu.

---

## gitmatica$addProjectBrowserButton

### Signature
```java
@Inject(method = "initGui", at = @At("TAIL"))
private void gitmatica$addProjectBrowserButton(CallbackInfo callbackInfo)
```

### Description
Appends a `ButtonGeneric` to the menu after Litematica has created its own widgets. The button sits at `x = 12 + getButtonWidth() + 20` and `y = 52`, is `getButtonWidth()` wide and 20 high, uses the label `gitmatica.gui.button.change_menu.lvc_project_browser` ("Project Browser") and the `GitmaticaButtonIcons.FOLDER` icon. Its listener constructs a fresh `GuiLvcProjectBrowser`, sets its parent to `this.getParent()` and opens it with `GuiBase.openGui`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `callbackInfo` | `CallbackInfo` | Mixin callback; unused. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinGuiMainMenu_SDD.md](./MixinGuiMainMenu_SDD.md)
