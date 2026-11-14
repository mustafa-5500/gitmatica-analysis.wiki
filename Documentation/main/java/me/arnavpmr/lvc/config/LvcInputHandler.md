# LvcInputHandler

> **Software Detailed Documentation:** [LvcInputHandler_SDD.md](./LvcInputHandler_SDD.md)  
> **Source File:** [LvcInputHandler.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/config/LvcInputHandler.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcInputHandler (Constructor)](#lvcinputhandler-constructor)
- [getInstance](#getinstance)
- [addKeysToMap](#addkeystomap)
- [addHotkeys](#addhotkeys)
- [See Also](#see-also)


## Usage

`LvcInputHandler` is Gitmatica's malilib `IKeybindProvider`: malilib asks it to place every Gitmatica hotkey into the global keybind map and into the mod's hotkey category. Obtain the single instance with `getInstance()`; `GitmaticaInitialization.registerModHandlers` passes it to `InputEventHandler.getKeybindManager().registerKeybindProvider(...)` during client startup. The class keeps no state of its own and only reads `LvcHotkeys.HOTKEY_LIST`, so registering the provider is all that is needed for the binds to become visible to malilib.

---

## Decomposition Diagram

Function-level call decomposition for `LvcInputHandler.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/config/LvcInputHandler.java
skinparam packageStyle rectangle

rectangle "LvcInputHandler.java" <<FileLevel>> as file_LvcInputHandler {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcInputHandler {
    component "LvcInputHandler.java::<b>LvcInputHandler()</b>" <<FunctionLevel>> as m_1
    component "LvcInputHandler.java::<b>addHotkeys()</b>" <<FunctionLevel>> as m_2
    component "LvcInputHandler.java::<b>addKeysToMap()</b>" <<FunctionLevel>> as m_3
    component "LvcInputHandler.java::<b>getInstance()</b>" <<FunctionLevel>> as m_4
  }
}

@enduml
```

PlantUML sources: [light theme](LvcInputHandler_decomposition_light.puml) · [dark theme](LvcInputHandler_decomposition_dark.puml)

---

## Fields

- `INSTANCE` (`LvcInputHandler`)  -  Private static final singleton created eagerly when the class initializes; returned by `getInstance`, never reassigned, and never null.

---

## LvcInputHandler (Constructor)

### Signature
```java
private LvcInputHandler()
```

### Description
Private no-op constructor invoked only by the `INSTANCE` field initializer. It enforces the singleton by making external instantiation impossible and performs no setup or validation.

### Parameters
None.

### Returns
`LvcInputHandler` instance.

---

## getInstance

### Signature
```java
public static LvcInputHandler getInstance()
```

### Description
Returns the eagerly created `INSTANCE`. The same object is handed to malilib for both provider callbacks, so callers do not need to cache or null-check the result.

### Parameters
None.

### Returns
`LvcInputHandler`  -  the process-wide provider instance.

---

## addKeysToMap

### Signature
```java
public void addKeysToMap(IKeybindManager manager)
```

### Description
Iterates `LvcHotkeys.HOTKEY_LIST` as `IHotkey` values and calls `manager.addKeybindToMap(hotkey.getKeybind())` for each, registering the binding in malilib's key-to-action map. Every entry is submitted, including hotkeys whose default binding is empty, and the list order is preserved.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manager` | `IKeybindManager` | malilib keybind manager that owns the active key map; supplied by malilib and must be non-null. |

### Returns
`void`

---

## addHotkeys

### Signature
```java
public void addHotkeys(IKeybindManager manager)
```

### Description
Registers the whole hotkey list as one config category by calling `manager.addHotkeysForCategory(LvcReference.MOD_NAME, LvcReference.MOD_ID + ".hotkeys.category.project", LvcHotkeys.HOTKEY_LIST)`. The category label is `Gitmatica` and its translation key `gitmatica.hotkeys.category.project` resolves to `Project hotkeys` in `en_us.json`; this is what groups the seven binds in malilib's hotkey configuration screen.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manager` | `IKeybindManager` | malilib keybind manager that receives the category and its hotkeys; supplied by malilib and must be non-null. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcInputHandler_SDD.md](./LvcInputHandler_SDD.md)
