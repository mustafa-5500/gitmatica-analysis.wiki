# Gitmatica — Software Detailed Design

> **API Documentation:** [Gitmatica.md](./Gitmatica.md)  
> **Source File:** [Gitmatica.java](../../../../../../../src/main/java/me/arnavpmr/lvc/Gitmatica.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `onInitialize()`](#5-oninitialize)
- [6. `debugLog()`](#6-debuglog)


## Usage

Fabric instantiates this class once through the `main` entrypoint declared in `fabric.mod.json` (environment `client`) and calls `onInitialize` on the game's initialization thread before malilib fires its own initialization handlers. The method only schedules Gitmatica's real registrations with malilib and optionally audits mixin targets during development; all of the work that depends on Litematica and malilib being ready happens later in [`GitmaticaInitialization.registerModHandlers`](./integration/litematica/GitmaticaInitialization.md). The class is never constructed by mod code, and its public static fields are safe to read from any thread once class initialization has completed.

---

## 1. Overview

`Gitmatica` is deliberately thin. A Fabric `ModInitializer` runs while other mods in the same environment may not have completed their own setup, so touching Litematica's managers or malilib's registries from `onInitialize` would be order-dependent. Instead the entrypoint submits an `IInitializationHandler` to malilib and returns; malilib invokes that handler from its initialization event, after its own registries and Litematica's config are available. That handler owns config initialization, the config-screen factory, keybind and hotkey registration, the HUD renderer, and the world-load listeners.

The class also owns the mod-wide identity constants. `LOGGER` is created from `LvcReference.MOD_ID` (`"gitmatica"`), so it is the same logger category used by [`LvcDiagnostics`](./LvcDiagnostics.md) and `GitmaticaMixinAudit`; `MOD_VERSION` reads the version from Fabric's mod metadata once and falls back to `"unknown"` when the container is absent, which keeps GUI title strings and log output working in development or test runs where the mod container is not registered. `LvcReference.MOD_VERSION` copies this value, and `LvcReference.MOD_ID` is a compile-time constant, so initializing this class does not force `LvcReference` to initialize early.

The optional audit exists for development only. `GitmaticaMixinAudit.runIfRequested()` checks a system property, so a normal launch pays one boolean check; enabling it forces every mixin target class through the class loader so that a renamed or removed Litematica/Minecraft class fails at startup instead of at the first injection point. A missing target therefore turns into an `IllegalStateException` that aborts initialization, which is the intended outcome for a mixin-audit build.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `Gitmatica.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;

import net.fabricmc.api.ModInitializer;
import net.fabricmc.loader.api.FabricLoader;

import fi.dy.masa.malilib.event.InitializationHandler;
import me.arnavpmr.lvc.config.LvcConfigs;
import me.arnavpmr.lvc.integration.litematica.GitmaticaInitialization;
import me.arnavpmr.lvc.integration.litematica.GitmaticaMixinAudit;
```

- `org.apache.logging.log4j` (`LogManager`, `Logger`)  -  the mod-wide logger field and the debug sink in `debugLog`.
- `net.fabricmc.api.ModInitializer`  -  the entrypoint interface Fabric invokes; `onInitialize` is its only method.
- `net.fabricmc.loader.api.FabricLoader`  -  resolves the mod's `ModContainer` metadata for `MOD_VERSION`.
- `fi.dy.masa.malilib.event.InitializationHandler`  -  the deferred-initialization hook that receives `GitmaticaInitialization`.
- [`LvcConfigs`](config/LvcConfigs.md)  -  supplies `isDebugLoggingEnabled` for `debugLog`.
- `GitmaticaInitialization`  -  the handler that performs the actual config/hotkey/HUD/world-load registration.
- `GitmaticaMixinAudit`  -  development-only eager loading of mixin target classes.

---

## 3. Class Declaration

```java
public final class Gitmatica implements ModInitializer
{
```

`final` because Fabric only needs the entrypoint behavior and nothing extends it, and `implements ModInitializer` marks the class as the `main` entrypoint. No constructor is declared, so the implicit public no-argument constructor is what Fabric's loader invokes reflectively.

---

## 4. Instance Fields

```java
public static final Logger LOGGER;
public static final String MOD_VERSION;
```

| Field | Type | Description |
|-------|------|-------------|
| `LOGGER` | `Logger` | Log4j logger named `"gitmatica"` (`LvcReference.MOD_ID`); shared category for the mod's log output. Initialized first. |
| `MOD_VERSION` | `String` | Friendly version string from Fabric's metadata, or `"unknown"` if the mod container is absent; initialized second and mirrored by `LvcReference.MOD_VERSION`. |

---

## 5. `onInitialize()`

```java
public void onInitialize()
```

The method performs two registrations in order. First it calls `InitializationHandler.getInstance().registerInitializationHandler(new GitmaticaInitialization())`; malilib stores the handler and invokes `registerModHandlers()` during its own initialization event, which is where `LvcConfigs.init()`, the config manager and screen factory, the keybind provider, hotkey callbacks, the HUD renderer, and the world-load pre/post listeners are registered. No reference to the created handler is kept, because malilib owns it from that point.

Second it calls `GitmaticaMixinAudit.runIfRequested()`. That method returns immediately unless the `gitmatica.auditMixins` system property is `true`; when enabled it loads every entry of its target-class list with `Class.forName(name, false, loader)` and throws `IllegalStateException("Gitmatica mixin audit could not load " + targetClass)` if one is missing. The audit performs class loading only -- no static initializers, since `initialize` is false -- and logs the count of loaded targets through `Gitmatica.LOGGER` on success.

Neither call is wrapped in a `try`/`catch`. An exception from malilib registration or from the audit propagates out of `onInitialize`, which makes Fabric treat mod initialization as failed.

---

## 6. `debugLog()`

```java
public static void debugLog(String message, Object... arguments)
```

Reads `LvcConfigs.isDebugLoggingEnabled()` and returns without logging when it is false. When enabled, it concatenates `"[DEBUG] "` with the message and calls `LOGGER.info`, passing `arguments` for log4j `{}` substitution. The behavior is identical to `LvcDiagnostics.debug(String, Object...)`: same gate, prefix, INFO level, and logger, with no operation tag and no throwable handling. `LvcConfigs.init()` installs the value-change callback that keeps the flag current, so the check reflects the live config rather than a startup snapshot.
