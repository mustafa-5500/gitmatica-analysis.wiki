# LvcConfigs — Software Detailed Design

> **API Documentation:** [LvcConfigs.md](./LvcConfigs.md)  
> **Source File:** [LvcConfigs.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/config/LvcConfigs.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `init()`](#5-init)
- [6. `isDebugLoggingEnabled()`](#6-isdebugloggingenabled)
- [7. `loadFromFile()`](#7-loadfromfile)
- [8. `saveToFile()`](#8-savetofile)
- [9. `load()`](#9-load)
- [10. `save()`](#10-save)
- [11. `updateDebugLogging()`](#11-updatedebuglogging)


## Usage

`LvcConfigs` sits on the client-startup path: `GitmaticaInitialization.registerModHandlers` calls `init()`, then registers a fresh `LvcConfigs` instance with malilib's `ConfigManager` under `LvcReference.MOD_ID`. malilib later drives `load()` and `save()` through `IConfigHandler`, and `GuiLvcConfigs` reads `Generic.OPTIONS` to build its config tabs. The option objects and the cached debug flag are static and process-wide, so the handler instance is only an SPI adapter; file I/O and GUI edits happen on the client thread, while the volatile debug flag may be read from JGit worker threads.

---

## 1. Overview

`LvcConfigs` is Gitmatica's configuration hub. It defines the four generic booleans (debug logging and the three warning toggles), exposes them as malilib `ConfigBoolean`s in the nested `Generic` namespace, and owns the JSON persistence that keeps those options and the hotkey bindings in `gitmatica.json`. The file is a single object with two named sections, `"Generic"` and `"Hotkeys"`; the same section names are used on read and write so the two sides cannot drift. A cached, volatile copy of the debug flag exists because `LvcDiagnostics` is called from asynchronous repository work and must not touch malilib config objects from a non-client thread.

Key collaborators are malilib (`ConfigUtils`, `JsonUtils`, `FileUtils`, `ConfigManager`), `LvcHotkeys` for the hotkey section, `GuiLvcConfigs` for display, and the workflow classes (`LvcCheckoutWorkflow`, `LvcAreaWorkflow`) that read the warning flags. Invariants: `debugLoggingEnabled` mirrors `DEBUG_LOGGING` after every init/load/change, `OPTIONS` stays in declaration order, and the handler class holds no instance state, so load and save always act on the same static option objects.

Nested types: `Generic`  -  a `public static final` holder for the generic config surface. It declares the private prefix `GENERIC_KEY` (`"gitmatica.config.generic"`), the four `ConfigBoolean` options `DEBUG_LOGGING` (`"debugLogging"`, default `false`), `SHOW_CHECKOUT_WARNING` (`"showCheckoutWarning"`, default `true`), `SHOW_CLEAR_AREA_WARNING` (`"showClearAreaWarning"`, default `true`) and `SHOW_DISCARD_CHANGES_WARNING` (`"showDiscardChangesWarning"`, default `true`), plus the immutable `OPTIONS` list. A private no-op constructor keeps the holder non-instantiable.

---

## Decomposition Diagram

Function-level call decomposition for `LvcConfigs.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.config;
```

```java
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import com.google.gson.JsonElement;
import com.google.gson.JsonObject;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcReference;
import fi.dy.masa.malilib.config.ConfigUtils;
import fi.dy.masa.malilib.config.IConfigBase;
import fi.dy.masa.malilib.config.IConfigHandler;
import fi.dy.masa.malilib.config.options.ConfigBoolean;
import fi.dy.masa.malilib.util.FileUtils;
import fi.dy.masa.malilib.util.data.json.JsonUtils;
```

- `java.nio.file.Files`, `Path`  -  existence/readability checks and config path resolution.
- `java.util.List`  -  declared type of `Generic.OPTIONS`.
- Gson (`JsonElement`, `JsonObject`)  -  parsed root of the config file and the object built before saving.
- [`LvcDiagnostics`](../LvcDiagnostics.md)  -  warnings for unreadable or non-object config files and for a missing config directory.
- [`LvcReference`](../LvcReference.md)  -  source of `MOD_ID` for the file name and both config-key prefixes.
- malilib config (`ConfigUtils`, `IConfigBase`, `IConfigHandler`, `ConfigBoolean`)  -  reading/writing named sections, the handler SPI, and the boolean option type.
- malilib utilities (`FileUtils`, `JsonUtils`)  -  config directory lookup/creation and JSON file parsing/writing.

---

## 3. Class Declaration

```java
public final class LvcConfigs implements IConfigHandler
{
```

`final` prevents extension, and no constructor is declared, so the class keeps the implicit public no-arg constructor that `GitmaticaInitialization` uses for `new LvcConfigs()`. Implementing malilib's `IConfigHandler` is what lets `ConfigManager` call `load()` and `save()`; the class itself is stateless, so the registered instance is only an adapter over the static options.

---

## 4. Instance Fields

```java
private static final String CONFIG_FILE_NAME;
private static volatile boolean debugLoggingEnabled;
private static final String GENERIC_KEY;
public static final ConfigBoolean DEBUG_LOGGING;
public static final ConfigBoolean SHOW_CHECKOUT_WARNING;
public static final ConfigBoolean SHOW_CLEAR_AREA_WARNING;
public static final ConfigBoolean SHOW_DISCARD_CHANGES_WARNING;
public static final List<IConfigBase> OPTIONS;
```

| Field | Type | Description |
|-------|------|-------------|
| `CONFIG_FILE_NAME` | `String` | Constant `LvcReference.MOD_ID + ".json"`, i.e. `"gitmatica.json"`; the only file this class reads or writes. |
| `debugLoggingEnabled` | `volatile boolean` | Cached value of `DEBUG_LOGGING`; written only by `updateDebugLogging` and read from arbitrary threads. |
| `GENERIC_KEY` | `String` | Translation-key prefix `"gitmatica.config.generic"`, declared inside `Generic` and applied to each boolean. |
| `DEBUG_LOGGING` | `ConfigBoolean` | `"debugLogging"`, default `false`; toggling it fires the callback installed by `init()`. |
| `SHOW_CHECKOUT_WARNING` | `ConfigBoolean` | `"showCheckoutWarning"`, default `true`; gates the checkout confirmation dialogs in `LvcCheckoutWorkflow`. |
| `SHOW_CLEAR_AREA_WARNING` | `ConfigBoolean` | `"showClearAreaWarning"`, default `true`; gates the clear-area confirmation dialogs in `LvcAreaWorkflow`. |
| `SHOW_DISCARD_CHANGES_WARNING` | `ConfigBoolean` | `"showDiscardChangesWarning"`, default `true`; gates the discard confirmation dialog in `LvcAreaWorkflow`. |
| `OPTIONS` | `List<IConfigBase>` | Immutable list of the four booleans in declaration order; shared by load, save and the config GUI. |

`GENERIC_KEY`, the four options and `OPTIONS` are declared inside `LvcConfigs.Generic` and are referenced as `LvcConfigs.Generic.<NAME>`; the two first fields belong to the outer class. The option initializers run at class-initialization time, so the `ConfigBoolean`s and `OPTIONS` exist before any `LvcConfigs` instance is constructed.

---

## 5. `init()`

```java
public static void init()
```

Seeds the cached flag by calling `updateDebugLogging()` and then installs the value-change callback on `Generic.DEBUG_LOGGING` with `config -> updateDebugLogging()`, so a GUI edit or a config-file load updates `debugLoggingEnabled`. `GitmaticaInitialization.registerModHandlers` runs it once, before `ConfigManager.registerConfigHandler`, and the method does no I/O itself. Re-running it only re-reads the option and installs another equivalent callback; it never resets values.

---

## 6. `isDebugLoggingEnabled()`

```java
public static boolean isDebugLoggingEnabled()
```

Returns the `volatile` field directly. `LvcDiagnostics.isDebugEnabled()` is the main consumer, and through it every debug log line in the mod is gated by this single read; `Gitmatica` also uses it. Because the value is cached, callers can invoke it from JGit worker threads without touching malilib config objects or acquiring a lock. Before the first `init()` or `loadFromFile()`, the field has its default value `false` even if the on-disk file would enable logging.

---

## 7. `loadFromFile()`

```java
public static void loadFromFile()
```

The method resolves `CONFIG_FILE_NAME` under `FileUtils.getConfigDirectory()` and gates all parsing on `Files.exists(configFile) && Files.isReadable(configFile)`, so a missing file on first run is silently ignored and the options keep their defaults. When the file is readable it parses with `JsonUtils.parseJsonFile`; only a non-null `JsonObject` root is applied, using `ConfigUtils.readConfigBase(root, "Generic", Generic.OPTIONS)` and then `ConfigUtils.readConfigBase(root, "Hotkeys", LvcHotkeys.HOTKEY_LIST)`. A null parse result or a non-object root logs `Failed to load Gitmatica config file '{}'` with the absolute path and leaves the option values untouched. The method always ends with `updateDebugLogging()`, which also covers the case where nothing was read.

---

## 8. `saveToFile()`

```java
public static void saveToFile()
```

Resolves the config directory, calls `FileUtils.createDirectoriesIfMissing(directory)` when the path does not exist without checking whether creation succeeded, and re-checks `Files.isDirectory(directory)` before writing. On success it builds a `JsonObject`, writes the `"Generic"` section from `Generic.OPTIONS` and the `"Hotkeys"` section from `LvcHotkeys.HOTKEY_LIST`, and hands the object and `directory.resolve(CONFIG_FILE_NAME)` to `JsonUtils.writeJsonToFile`. If the directory cannot be created it logs `Gitmatica config directory does not exist: '{}'` with the absolute path instead of attempting the write. The method performs no temporary-file staging or backup of its own and does not check whether the write succeeded.

---

## 9. `load()`

```java
public void load()
```

The `IConfigHandler` entry point, required by malilib's config SPI, simply forwards to `loadFromFile()`. `GitmaticaInitialization` registers a new `LvcConfigs` under `LvcReference.MOD_ID`, and `ConfigManager` calls this method on that instance; since the options and file helpers are static, the instance adds no state and the call behaves exactly like the static one.

---

## 10. `save()`

```java
public void save()
```

The corresponding `IConfigHandler` save hook; it forwards to `saveToFile()`. It exists only so malilib can persist Gitmatica's configuration through the same handler it uses for loading, and it carries no per-instance logic.

---

## 11. `updateDebugLogging()`

```java
private static void updateDebugLogging()
```

Private helper that reads `Generic.DEBUG_LOGGING.getBooleanValue()` and assigns it to `debugLoggingEnabled`; it is the only writer of that field. It is invoked from `init()` at startup, from `loadFromFile()` after a load attempt, and from the option's value-change callback, so all three paths converge on the same cached value. The assignment is a plain volatile write; there is no debouncing, logging, or error handling.
