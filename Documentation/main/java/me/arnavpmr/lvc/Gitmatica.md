# Gitmatica

> **Software Detailed Documentation:** [Gitmatica_SDD.md](./Gitmatica_SDD.md)  
> **Source File:** [Gitmatica.java](../../../../../../../src/main/java/me/arnavpmr/lvc/Gitmatica.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [onInitialize](#oninitialize)
- [debugLog](#debuglog)
- [See Also](#see-also)


## Usage

`Gitmatica` is the mod's Fabric `main` entrypoint: `fabric.mod.json` names it, Fabric constructs it on the client during startup, and the loader calls `onInitialize` exactly once. That method does almost no work itself -- it registers a `GitmaticaInitialization` with malilib's `InitializationHandler`, leaving config, hotkey, HUD, and world-load registration to the later malilib initialization phase, and then runs the optional development mixin audit. Its `LOGGER` and `MOD_VERSION` constants are the mod-wide identity values other classes read; `LvcReference.MOD_ID` supplies the logger name and `LvcReference.MOD_VERSION` copies `MOD_VERSION` for GUI title strings. There is no constructor to call and no instance state.

---

## Decomposition Diagram

Function-level call decomposition for `Gitmatica.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/Gitmatica.java
skinparam packageStyle rectangle

rectangle "Gitmatica.java" <<FileLevel>> as file_Gitmatica {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_Gitmatica {
    component "Gitmatica.java::<b>debugLog()</b>" <<FunctionLevel>> as m_1
    component "Gitmatica.java::<b>onInitialize()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "getInstance()" as ext_3
cloud "info()" as ext_2
cloud "isDebugLoggingEnabled()" as ext_1
cloud "runIfRequested()" as ext_4

m_1 --> ext_1
m_1 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
@enduml
```

PlantUML sources: [light theme](Gitmatica_decomposition_light.puml) · [dark theme](Gitmatica_decomposition_dark.puml)

---

## Fields

- `LOGGER` (`Logger`)  -  Log4j logger created with `LogManager.getLogger(LvcReference.MOD_ID)`, i.e. the shared `"gitmatica"` logger also used by `LvcDiagnostics` and the mixin audit.
- `MOD_VERSION` (`String`)  -  Mod version read once at class initialization from Fabric's `ModContainer` metadata (`getVersion().getFriendlyString()`), or the literal `"unknown"` when no container is registered for the mod id.

---

## onInitialize

### Signature
```java
public void onInitialize()
```

### Description
Registers `new GitmaticaInitialization()` with `InitializationHandler.getInstance().registerInitializationHandler(...)`, so malilib calls the handler's `registerModHandlers()` during its own initialization phase; no Litematica or malilib registration happens inline. It then calls `GitmaticaMixinAudit.runIfRequested()`, which is a no-op unless the `gitmatica.auditMixins` system property is set and otherwise loads every mixin target class eagerly, throwing `IllegalStateException` if one is missing. Exceptions are not caught, so a failure aborts mod initialization.

### Parameters
None.

### Returns
`void`

---

## debugLog

### Signature
```java
public static void debugLog(String message, Object... arguments)
```

### Description
Writes a debug line only while `LvcConfigs.isDebugLoggingEnabled()` is true. It logs `"[DEBUG] " + message` through `LOGGER` at INFO level with `arguments` passed for log4j `{}` substitution, the same gate, prefix, level, and logger that `LvcDiagnostics.debug(String, Object...)` uses. It performs no operation tagging.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `message` | `String` | Log4j format string; `{}` placeholders are filled from `arguments`. |
| `arguments` | `Object...` | Substitution arguments. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [Gitmatica_SDD.md](./Gitmatica_SDD.md)
