# LvcHotkeys

> **Software Detailed Documentation:** [LvcHotkeys_SDD.md](./LvcHotkeys_SDD.md)  
> **Source File:** [LvcHotkeys.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/config/LvcHotkeys.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcHotkeys (Constructor)](#lvchotkeys-constructor)
- [See Also](#see-also)


## Usage

`LvcHotkeys` is the static registry of Gitmatica's seven rebindable actions: open the project browser, project manager, and project editor, discard changes, clear area, save a version, and undo the last save. Each constant is a malilib `ConfigHotkey` created unbound (`""`) and tagged with the `gitmatica.config.hotkeys` translation prefix, so malilib persists user bindings in `gitmatica.json` through `LvcConfigs`, lists them in `GuiLvcConfigs`, registers them through `LvcInputHandler`, and dispatches them through the callback installed by `LvcKeyCallbacks.init()`. `LvcHotkeyActions.handle` compares the incoming `IKeybind` against each constant's `getKeybind()` to choose the action, so the objects  -  not copies of their key names  -  are the identity used at runtime. The class is a static holder that is never instantiated, and `HOTKEY_LIST` is immutable.

---

## Decomposition Diagram

Function-level call decomposition for `LvcHotkeys.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/config/LvcHotkeys.java
skinparam packageStyle rectangle

rectangle "LvcHotkeys.java" <<FileLevel>> as file_LvcHotkeys {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcHotkeys {
    component "LvcHotkeys.java::<b>LvcHotkeys()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcHotkeys_decomposition_light.puml) · [dark theme](LvcHotkeys_decomposition_dark.puml)

---

## Fields

- `HOTKEYS_KEY` (`String`)  -  Private translation-key prefix `LvcReference.MOD_ID + ".config.hotkeys"`, i.e. `"gitmatica.config.hotkeys"`; each hotkey receives it through `apply(...)`, producing name keys `gitmatica.config.hotkeys.name.<option>` and comment keys `gitmatica.config.hotkeys.comment.<option>`.
- `OPEN_PROJECT_BROWSER` (`ConfigHotkey`)  -  Hotkey `"openProjectBrowser"`, default unbound; opens `GuiLvcProjectBrowser` once a tracked placement is selected.
- `OPEN_PROJECT_MANAGER` (`ConfigHotkey`)  -  Hotkey `"openProjectManager"`, default unbound; opens the project manager for the selected project through `LvcSchematicPlacementRowActions.openProjectManager`.
- `OPEN_PROJECT_EDITOR` (`ConfigHotkey`)  -  Hotkey `"openProjectEditor"`, default unbound; opens the project editor through `LvcSchematicPlacementRowActions.openProjectEditor`.
- `DISCARD_CHANGES` (`ConfigHotkey`)  -  Hotkey `"discardChanges"`, default unbound; routes a discard request to `GuiLvcProjectManager.handleHotkeyAction`.
- `CLEAR_AREA` (`ConfigHotkey`)  -  Hotkey `"clearArea"`, default unbound; routes a clear-area request to `GuiLvcProjectManager.handleHotkeyAction`.
- `SAVE_VERSION` (`ConfigHotkey`)  -  Hotkey `"saveVersion"`, default unbound; routes a save-version request to `GuiLvcProjectManager.handleHotkeyAction`.
- `UNDO_LAST_SAVE` (`ConfigHotkey`)  -  Hotkey `"undoLastSave"`, default unbound; calls `GuiLvcProjectManager.handleHotkeyUndoLastSave`.
- `HOTKEY_LIST` (`List<ConfigHotkey>`)  -  Immutable Guava `ImmutableList` holding all seven hotkeys in declaration order; the single list consumed by config loading/saving, the input provider, callback wiring, the config GUI, and hotkey dispatch.

---

## LvcHotkeys (Constructor)

### Signature
```java
private LvcHotkeys()
```

### Description
Private no-op constructor that keeps the hotkey registry non-instantiable; all seven `ConfigHotkey` objects and the list are static.

### Parameters
None.

### Returns
`LvcHotkeys` instance.

---

## See Also

- **Software Detailed Design:** [LvcHotkeys_SDD.md](./LvcHotkeys_SDD.md)
