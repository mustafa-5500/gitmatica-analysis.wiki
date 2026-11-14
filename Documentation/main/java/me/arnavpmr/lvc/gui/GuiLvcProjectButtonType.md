# GuiLvcProjectButtonType

> **Software Detailed Documentation:** [GuiLvcProjectButtonType_SDD.md](./GuiLvcProjectButtonType_SDD.md)  
> **Source File:** [GuiLvcProjectButtonType.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcProjectButtonType.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcProjectButtonType (Constructor)](#guilvcprojectbuttontype-constructor)
- [getLabel](#getlabel)
- [icon](#icon)
- [See Also](#see-also)


## Usage

`GuiLvcProjectButtonType` is the catalogue of actions shown on the Gitmatica project screen: every constant pairs a translation key with an optional Litematica/malilib icon, and the button label is produced by `getLabel`. [`GuiLvcProjectManager`](./GuiLvcProjectManager.md) iterates the enum when it builds its top, bottom, and sidebar button rows, [`GuiLvcProjectController`](./GuiLvcProjectController.md) dispatches the chosen constant through `handleButton`, and `GuiLvcProjectCommandListeners.ButtonListener` carries the constant plus controller so a click can be routed back. [`LvcHotkeyActions`](./LvcHotkeyActions.md) also maps the save, discard, and clear-area keybinds onto three of the constants. The enum is package-private; labels come from `StringUtils.translate`, so the displayed text lives in the mod's lang files rather than in code.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcProjectButtonType.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcProjectButtonType.java
skinparam packageStyle rectangle

rectangle "GuiLvcProjectButtonType.java" <<FileLevel>> as file_GuiLvcProjectButtonType {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcProjectButtonType {
    component "GuiLvcProjectButtonType.java::<b>getLabel()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcProjectButtonType.java::<b>icon()</b>" <<FunctionLevel>> as m_2
  }
}

@enduml
```

PlantUML sources: [light theme](GuiLvcProjectButtonType_decomposition_light.puml) · [dark theme](GuiLvcProjectButtonType_decomposition_dark.puml)

---

## Fields

- `SAVE_VERSION` (`GuiLvcProjectButtonType`)  -  Save-version button; key `gitmatica.gui.button.lvc_project.save_version`, no icon.
- `DISCARD_CHANGES` (`GuiLvcProjectButtonType`)  -  Discard-changes button; key `gitmatica.gui.button.lvc_project.discard_changes`, no icon.
- `CLEAR_AREA` (`GuiLvcProjectButtonType`)  -  Clear-area button; key `gitmatica.gui.button.lvc_project.clear_area`, no icon.
- `EXPORT` (`GuiLvcProjectButtonType`)  -  Export button; key `gitmatica.gui.button.lvc_project.export`, no icon.
- `PUSH` (`GuiLvcProjectButtonType`)  -  Push button; key `gitmatica.gui.button.lvc_project.push`, no icon. Its label is also reused for the branch controls' push button.
- `PULL` (`GuiLvcProjectButtonType`)  -  Pull button; key `gitmatica.gui.button.lvc_project.pull`, no icon. Its label is also reused for the branch controls' pull button.
- `BRANCH_SELECTOR` (`GuiLvcProjectButtonType`)  -  Branch dropdown button; key `gitmatica.gui.button.lvc_project.branch` (the lang file maps it to bare `%s`), icon `ButtonIcons.SCHEMATIC_PROJECTS`. The only constant whose label consumes `checkoutBranchName`.
- `CHECKOUT_VERSION` (`GuiLvcProjectButtonType`)  -  Checkout-version button; key `gitmatica.gui.button.lvc_project.load`, no icon.
- `VIEW_CHANGES` (`GuiLvcProjectButtonType`)  -  View-changes button; key `gitmatica.gui.button.lvc_project.view_changes`, no icon.
- `VIEW_DIFFS` (`GuiLvcProjectButtonType`)  -  View-diffs button; key `gitmatica.gui.button.lvc_project.view_diffs`, no icon.
- `REVERT_CHANGES` (`GuiLvcProjectButtonType`)  -  Revert-changes button; key `gitmatica.gui.button.lvc_project.revert_changes`, no icon.
- `PROJECT_EDITOR` (`GuiLvcProjectButtonType`)  -  Project-editor button; key `gitmatica.gui.button.lvc_project.project_editor`, icon `ButtonIcons.AREA_EDITOR`.
- `PROJECT_SETTINGS` (`GuiLvcProjectButtonType`)  -  Project-settings button; key `gitmatica.gui.button.lvc_project.project_settings`, icon `ButtonIcons.CONFIGURATION`.
- `CLOSE_PROJECT` (`GuiLvcProjectButtonType`)  -  Close-project button; key `gitmatica.gui.button.lvc_project.close_project`, no icon.
- `LITEMATICA_MENU` (`GuiLvcProjectButtonType`)  -  Litematica-menu button; key `gitmatica.gui.button.lvc_project.litematica_menu`, no icon.
- `translationKey` (`String`)  -  Base key passed to `StringUtils.translate`; assigned by the constructor and never null.
- `icon` (`@Nullable IGuiIcon`)  -  Optional icon passed to `ButtonGeneric`; `null` for text-only buttons.

---

## GuiLvcProjectButtonType (Constructor)

### Signature
```java
GuiLvcProjectButtonType(String translationKey, @Nullable IGuiIcon icon)
```

### Description
Assigns the two constant arguments to the matching fields. All fifteen constants are declared with the constructor; the three that pass `ButtonIcons.SCHEMATIC_PROJECTS`, `ButtonIcons.AREA_EDITOR`, and `ButtonIcons.CONFIGURATION` are the only ones with a non-null icon.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `translationKey` | `String` | Translation key for the button label; must be non-null. |
| `icon` | `IGuiIcon` | Icon to draw on the button, or `null` for a label-only button. |

### Returns
`GuiLvcProjectButtonType` instance.

---

## getLabel

### Signature
```java
String getLabel(String checkoutBranchName)
```

### Description
Returns the localized label via `StringUtils.translate`. Only `BRANCH_SELECTOR` passes the branch name as a format argument, which fills the `%s` of its translation; every other constant ignores the parameter and translates its key alone. `GuiLvcProjectManager.createButtonWidget` calls this for every button, and the branch controls reuse the `PUSH` and `PULL` labels.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `checkoutBranchName` | `String` | Display name of the current checkout branch; only read for `BRANCH_SELECTOR`, but callers pass it for every button. |

### Returns
`String`  -  translated button label.

---

## icon

### Signature
```java
@Nullable
IGuiIcon icon()
```

### Description
Returns the icon supplied at construction, or `null` for text-only buttons. `GuiLvcProjectManager.createButtonWidget` branches on the null result to choose between the icon and no-icon `ButtonGeneric` constructors; the manager also measures buttons by constructing a throwaway widget, so this accessor is called several times per button row.

### Parameters
None.

### Returns
`IGuiIcon`  -  the icon, or `null` when the button has none.

---

## See Also

- **Software Detailed Design:** [GuiLvcProjectButtonType_SDD.md](./GuiLvcProjectButtonType_SDD.md)
