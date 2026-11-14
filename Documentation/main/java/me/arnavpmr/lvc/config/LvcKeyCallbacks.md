# LvcKeyCallbacks

> **Software Detailed Documentation:** [LvcKeyCallbacks_SDD.md](./LvcKeyCallbacks_SDD.md)  
> **Source File:** [LvcKeyCallbacks.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/config/LvcKeyCallbacks.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcKeyCallbacks (Constructor)](#lvckeycallbacks-constructor)
- [init](#init)
- [onKeyAction](#onkeyaction)
- [See Also](#see-also)


## Usage

`LvcKeyCallbacks` wires Gitmatica's hotkeys to behavior: `init()` gives every entry in `LvcHotkeys.HOTKEY_LIST` the same malilib `IHotkeyCallback`, which forwards the pressed `IKeybind` to [`LvcHotkeyActions.handle`](../gui/LvcHotkeyActions.md). `GitmaticaInitialization.registerModHandlers` calls it once during client startup, after registering `LvcInputHandler`. The class holds no state and cannot be instantiated; the callback itself is a private nested class, so `init()` is the only public entry point.

---

## Decomposition Diagram

Function-level call decomposition for `LvcKeyCallbacks.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/config/LvcKeyCallbacks.java
skinparam packageStyle rectangle

rectangle "LvcKeyCallbacks.java" <<FileLevel>> as file_LvcKeyCallbacks {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcKeyCallbacks {
    component "LvcKeyCallbacks.java::<b>LvcKeyCallbacks()</b>" <<FunctionLevel>> as m_1
    component "LvcKeyCallbacks.java::<b>init()</b>" <<FunctionLevel>> as m_2
    component "LvcKeyCallbacks.java::<b>onKeyAction()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "handle()" as ext_1

m_3 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcKeyCallbacks_decomposition_light.puml) · [dark theme](LvcKeyCallbacks_decomposition_dark.puml)

---

## LvcKeyCallbacks (Constructor)

### Signature
```java
private LvcKeyCallbacks()
```

### Description
Private no-op constructor that keeps this static wiring class non-instantiable. The class holds no state of its own, so no instance is ever needed.

### Parameters
None.

### Returns
`LvcKeyCallbacks` instance.

---

## init

### Signature
```java
public static void init()
```

### Description
Creates one `ProjectHotkeyCallback` and assigns it to every hotkey by calling `hotkey.getKeybind().setCallback(callback)` while iterating `LvcHotkeys.HOTKEY_LIST` with `var`. All seven hotkeys share that instance, and `init()` itself does not add keys to the keybind map or register a provider  -  `LvcInputHandler` handles that. Calling it again replaces each keybind's callback with an equivalent new instance.

### Parameters
None.

### Returns
`void`

---

## onKeyAction

### Signature
```java
public boolean onKeyAction(KeyAction action, IKeybind key)
```

### Description
The single method of the private nested `ProjectHotkeyCallback`, installed on every Gitmatica hotkey by `init()`. It ignores `action` and returns `LvcHotkeyActions.handle(key)`, which opens the project browser, manager, or editor, or routes discard/clear/save/undo to the selected project's manager. The handler returns `false` when there is no client player or level, no selected Litematica placement, no repository directory, or an unrecognized keybind, and `true` once a GUI is opened or an action dispatched (including after an error message is shown).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `KeyAction` | Key action delivered by malilib; unused because every delivered action is treated the same. |
| `key` | `IKeybind` | The binding that fired; passed to `LvcHotkeyActions.handle` to identify which Gitmatica hotkey was pressed. |

### Returns
`boolean`  -  `true` when the event was consumed, `false` when no Gitmatica action applied.

---

## See Also

- **Software Detailed Design:** [LvcKeyCallbacks_SDD.md](./LvcKeyCallbacks_SDD.md)
