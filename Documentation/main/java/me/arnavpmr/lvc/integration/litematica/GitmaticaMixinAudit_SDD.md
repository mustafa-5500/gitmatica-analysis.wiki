# GitmaticaMixinAudit — Software Detailed Design

> **API Documentation:** [GitmaticaMixinAudit.md](./GitmaticaMixinAudit.md)  
> **Source File:** [GitmaticaMixinAudit.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaMixinAudit.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `runIfRequested()`](#6-runifrequested)


## Usage

`GitmaticaMixinAudit` runs during mod initialisation, immediately after [`Gitmatica`](../../Gitmatica.md)`.onInitialize()` registers its Malilib initialisation handler. It is a diagnostic path rather than a feature: the default branch returns before touching any target class, and only a development run started with `-Dgitmatica.auditMixins=true` (wired by the Gradle property `-PgitmaticaAuditMixins` on the `client` run) performs the eager load. The audit has no state, no lifecycle, and no thread affinity beyond the initialisation thread, and it either returns quietly, logs one line, or throws and aborts startup.

---

## 1. Overview

Gitmatica mixes into 23 classes spread across Litematica, Malilib, and vanilla Minecraft. Mixin failures are easy to miss: a target that was removed or renamed during a dependency update simply produces no injection, and the resulting behaviour change can be far away from the actual cause. This class turns that class of breakage into a startup failure by loading every target explicitly, through the mod's own class loader, while the game is still starting.

The mechanism is `Class.forName(targetClass, false, loader)`. The `false` initialisation flag keeps the audit non-invasive: the class is loaded and linked but its static initialisers do not run, so the check cannot have gameplay side effects and costs a single load per class. Because method references are resolved when a mixin is applied rather than by `Class.forName`, the audit detects missing or renamed **classes**, not changed member signatures; it complements, but does not replace, the failures that mixin application itself reports. The failure path is deliberately fatal: `ClassNotFoundException` is wrapped in an `IllegalStateException` that names the offending class, so the developer sees exactly which target broke instead of a later ambiguous crash.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaMixinAudit.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaMixinAudit.java
skinparam packageStyle rectangle

rectangle "GitmaticaMixinAudit.java" <<FileLevel>> as file_GitmaticaMixinAudit {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaMixinAudit {
    component "GitmaticaMixinAudit.java::<b>GitmaticaMixinAudit()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaMixinAudit.java::<b>runIfRequested()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "info()" as ext_1

m_2 --> ext_1
@enduml
```

PlantUML sources: [light theme](GitmaticaMixinAudit_decomposition_light.puml) · [dark theme](GitmaticaMixinAudit_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica;
```

```java
import me.arnavpmr.lvc.Gitmatica;
```

- `me.arnavpmr.lvc.Gitmatica`  -  supplies the shared `Gitmatica.LOGGER` used for the single success message.

The class intentionally imports no Minecraft, Litematica, or Malilib type: every target is named as a string, so the audit does not itself become a load-time dependency on any of the classes it checks.

---

## 3. Class Declaration

```java
public final class GitmaticaMixinAudit
{
```

A `final` utility class with a private constructor, one static array field, and one static method. It is not a mixin and is not referenced from any mixin configuration; it sits in the integration package because its only job is to check integration targets.

---

## 4. Instance Fields

```java
private static final String[] TARGET_CLASSES;
```

| Field | Type | Description |
|-------|------|-------------|
| `TARGET_CLASSES` | `String[]` | The 23 binary names of all Gitmatica mixin targets, in load order; nested classes use the `$` separator. The reference is final but the array contents are not, and the field is never exposed, so only `runIfRequested` observes it. |

---

## 5. Constructor

```java
private GitmaticaMixinAudit()
```

An empty private constructor that makes the utility class non-instantiable; there is no instance state to initialise.

---

## 6. `runIfRequested()`

```java
public static void runIfRequested()
```

First evaluates `Boolean.getBoolean("gitmatica.auditMixins")` and returns immediately when it is not `true`, so the normal player path performs one property lookup and nothing else. When enabled, it captures `GitmaticaMixinAudit.class.getClassLoader()` - the loader that also resolves Litematica and Minecraft in the mod's environment - and iterates `TARGET_CLASSES` calling `Class.forName(targetClass, false, loader)`. Any `ClassNotFoundException` is converted to `new IllegalStateException("Gitmatica mixin audit could not load " + targetClass, e)`, which propagates out of `Gitmatica.onInitialize()` and aborts startup with the missing class named; there is no catch-all, so linkage problems also fail the run. On success the method logs `Gitmatica.LOGGER.info("Gitmatica mixin audit loaded {} target classes", TARGET_CLASSES.length)` and returns.
