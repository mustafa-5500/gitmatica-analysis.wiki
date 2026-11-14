# LvcConfigs

> **Software Detailed Documentation:** [LvcConfigs_SDD.md](./LvcConfigs_SDD.md)  
> **Source File:** [LvcConfigs.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/config/LvcConfigs.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [init](#init)
- [isDebugLoggingEnabled](#isdebugloggingenabled)
- [loadFromFile](#loadfromfile)
- [saveToFile](#savetofile)
- [load](#load)
- [save](#save)
- [updateDebugLogging](#updatedebuglogging)
- [See Also](#see-also)


## Usage

`LvcConfigs` owns Gitmatica's malilib configuration: the four boolean options in its nested `Generic` holder and the `IConfigHandler` implementation that persists them, together with the hotkey list, in `gitmatica.json` under malilib's config directory. `GitmaticaInitialization.registerModHandlers` calls `init()` and registers a new `LvcConfigs` with malilib's `ConfigManager`, which drives `load()` and `save()` through the handler interface, while `GuiLvcConfigs` builds its Generic tab from `Generic.OPTIONS` and its All tab from `Generic.OPTIONS` plus `LvcHotkeys.HOTKEY_LIST`. Feature code reads the options directly  -  `LvcCheckoutWorkflow` consults `SHOW_CHECKOUT_WARNING`, and `LvcAreaWorkflow` consults `SHOW_CLEAR_AREA_WARNING` and `SHOW_DISCARD_CHANGES_WARNING`  -  and `LvcDiagnostics` and `Gitmatica` read the cached debug flag through `isDebugLoggingEnabled()`. All state is static, so every handler instance operates on the same option objects; the options hold their defaults before `init()` runs, but the cached debug flag stays `false` until `init()` or `loadFromFile()` refreshes it.

---

## Decomposition Diagram

Function-level call decomposition for `LvcConfigs.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/config/LvcConfigs.java
skinparam packageStyle rectangle

rectangle "LvcConfigs.java" <<FileLevel>> as file_LvcConfigs {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcConfigs {
    component "LvcConfigs.java::<b>Generic()</b>" <<FunctionLevel>> as m_1
    component "LvcConfigs.java::<b>init()</b>" <<FunctionLevel>> as m_2
    component "LvcConfigs.java::<b>isDebugLoggingEnabled()</b>" <<FunctionLevel>> as m_3
    component "LvcConfigs.java::<b>load()</b>" <<FunctionLevel>> as m_4
    component "LvcConfigs.java::<b>loadFromFile()</b>" <<FunctionLevel>> as m_5
    component "LvcConfigs.java::<b>save()</b>" <<FunctionLevel>> as m_6
    component "LvcConfigs.java::<b>saveToFile()</b>" <<FunctionLevel>> as m_7
    component "LvcConfigs.java::<b>updateDebugLogging()</b>" <<FunctionLevel>> as m_8
  }
}

cloud "exists()" as ext_2
cloud "resolve()" as ext_1
cloud "warn()" as ext_3

m_2 --> m_8
m_4 --> m_5
m_5 --> ext_1
m_5 --> ext_2
m_5 --> ext_3
m_5 --> m_8
m_6 --> m_7
m_7 --> ext_2
m_7 --> ext_1
m_7 --> ext_3
@enduml
```

PlantUML sources: [light theme](LvcConfigs_decomposition_light.puml) · [dark theme](LvcConfigs_decomposition_dark.puml)

---

## Fields

The first two fields belong to `LvcConfigs` itself. The rest are declared in the nested `public static final class LvcConfigs.Generic` namespace, which has a private constructor and is only used statically.

- `CONFIG_FILE_NAME` (`String`)  -  Private constant `LvcReference.MOD_ID + ".json"`, i.e. `"gitmatica.json"`; resolved against `FileUtils.getConfigDirectory()` for both loading and saving.
- `debugLoggingEnabled` (`volatile boolean`)  -  Process-wide cache of `DEBUG_LOGGING`'s value; starts `false`, is written only by `updateDebugLogging`, and is read lock-free by `isDebugLoggingEnabled`. The `volatile` modifier makes updates visible to JGit worker threads that log through `LvcDiagnostics`.
- `GENERIC_KEY` (`String`)  -  Private translation-key prefix `LvcReference.MOD_ID + ".config.generic"`, i.e. `"gitmatica.config.generic"`; each boolean receives it through `apply(...)`, producing name keys `gitmatica.config.generic.name.<option>` and comment keys `gitmatica.config.generic.comment.<option>`.
- `DEBUG_LOGGING` (`ConfigBoolean`)  -  Option named `"debugLogging"`, default `false`; `init()` attaches a value-change callback that refreshes `debugLoggingEnabled`.
- `SHOW_CHECKOUT_WARNING` (`ConfigBoolean`)  -  Option named `"showCheckoutWarning"`, default `true`; when cleared, `LvcCheckoutWorkflow` skips its local and remote checkout confirmation dialogs and schedules the restore immediately.
- `SHOW_CLEAR_AREA_WARNING` (`ConfigBoolean`)  -  Option named `"showClearAreaWarning"`, default `true`; when cleared, `LvcAreaWorkflow` skips its local and remote clear-area confirmation dialogs.
- `SHOW_DISCARD_CHANGES_WARNING` (`ConfigBoolean`)  -  Option named `"showDiscardChangesWarning"`, default `true`; when cleared, `LvcAreaWorkflow` runs the discard without opening the confirmation dialog.
- `OPTIONS` (`List<IConfigBase>`)  -  Immutable `List.of(...)` of the four booleans in declaration order (`DEBUG_LOGGING`, `SHOW_CHECKOUT_WARNING`, `SHOW_CLEAR_AREA_WARNING`, `SHOW_DISCARD_CHANGES_WARNING`); used for the `"Generic"` config-file section and the config GUI.

---

## init

### Signature
```java
public static void init()
```

### Description
Seeds the cached debug flag by calling `updateDebugLogging()`, then installs a value-change callback on `Generic.DEBUG_LOGGING` (`config -> updateDebugLogging()`) so every later edit of that option refreshes the cache. The method performs no file I/O and does not read the config file; `GitmaticaInitialization.registerModHandlers` calls it once during client initialization, before the handler is registered with malilib.

### Parameters
None.

### Returns
`void`

---

## isDebugLoggingEnabled

### Signature
```java
public static boolean isDebugLoggingEnabled()
```

### Description
Returns the current value of the volatile `debugLoggingEnabled` cache, which is the switch read by `LvcDiagnostics.isDebugEnabled()` and by `Gitmatica` when deciding whether to emit debug output. Reading the cache avoids touching malilib config state, so the method is safe to call from JGit worker threads; the result reflects the last `init()`, `loadFromFile()`, or option-change callback.

### Parameters
None.

### Returns
`boolean`  -  `true` when debug logging is currently enabled.

---

## loadFromFile

### Signature
```java
public static void loadFromFile()
```

### Description
Reads `gitmatica.json` from malilib's config directory. When the file exists and is readable, it parses the JSON and, only if the root is a JSON object, applies the `"Generic"` section to `Generic.OPTIONS` and the `"Hotkeys"` section to `LvcHotkeys.HOTKEY_LIST`; a null or non-object parse result logs the warning `Failed to load Gitmatica config file '{}'`. A missing or unreadable file is skipped silently, so first-run defaults survive; every path finishes with `updateDebugLogging()` to resynchronize the cached flag.

### Parameters
None.

### Returns
`void`

---

## saveToFile

### Signature
```java
public static void saveToFile()
```

### Description
Writes the current options to `gitmatica.json` under malilib's config directory. It creates the directory when it is missing, then, if the path is a directory, serializes the `"Generic"` and `"Hotkeys"` sections into a root object and delegates the file write to `JsonUtils.writeJsonToFile`; if the path is still not a directory it logs the warning `Gitmatica config directory does not exist: '{}'`. The method has no try/catch of its own and does not check whether the write succeeded.

### Parameters
None.

### Returns
`void`

---

## load

### Signature
```java
public void load()
```

### Description
`IConfigHandler` implementation that forwards to `loadFromFile()`. malilib's `ConfigManager` invokes it on the handler instance registered under `LvcReference.MOD_ID`; because all handler state is static, the call is equivalent to invoking the static method directly.

### Parameters
None.

### Returns
`void`

---

## save

### Signature
```java
public void save()
```

### Description
`IConfigHandler` implementation that forwards to `saveToFile()`. It exists so malilib's `ConfigManager` can save the registered handler without knowing about the static file helpers.

### Parameters
None.

### Returns
`void`

---

## updateDebugLogging

### Signature
```java
private static void updateDebugLogging()
```

### Description
Private helper that copies `Generic.DEBUG_LOGGING.getBooleanValue()` into the volatile field `debugLoggingEnabled`. It is called by `init()`, by `loadFromFile()`, and by the option's value-change callback, and it performs no logging or validation of its own.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcConfigs_SDD.md](./LvcConfigs_SDD.md)
