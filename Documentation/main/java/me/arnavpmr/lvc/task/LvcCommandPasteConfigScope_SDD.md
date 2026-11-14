# LvcCommandPasteConfigScope — Software Detailed Design

> **API Documentation:** [LvcCommandPasteConfigScope.md](./LvcCommandPasteConfigScope.md)  
> **Source File:** [LvcCommandPasteConfigScope.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcCommandPasteConfigScope.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `apply()`](#6-apply)
- [7. `close()`](#7-close)


## Usage

The only consumer is `LvcRemoteServerApplyTask`, which applies a commit on a remote server by scheduling Litematica's per-chunk command paste. `scheduleCommandPaste` calls `apply()` and stores the scope in the `commandConfigScope` field; `restoreCommandConfig` calls `close()` from the paste task's `onTaskCompleted`/`onTaskAborted` callbacks and again from the outer task's `stop()`, so the player's configuration is restored on both normal and aborted paths. The scope lives on the client thread only, since both the paste task and the configuration it touches are client-side.

---

## 1. Overview

Litematica's command-paste path reads the global paste options from `Configs.Generic` to decide what to replace, which layers to include, whether to emit NBT and whether to spawn entities. Gitmatica needs the generated commands to reproduce the commit exactly, so the scope snapshots the player's current values and temporarily forces the four options to `ReplaceBehavior.ALL`, `PasteLayerBehavior.ALL`, `PasteNbtBehavior.NONE` and `PASTE_IGNORE_ENTITIES = true`. Those overrides are process-global, which is why the class is package-private and exists only for the window in which the Gitmatica operation owns the task scheduler; `LvcRemoteServerApplyTask` also strips unsupported command payloads from the schematic before the paste is scheduled, and prepares its void entity cleanup commands separately from the block batch.

The scope object itself is just the snapshot plus a one-shot flag. There is no validation and no I/O: `apply` mutates in-memory config values, and `close` writes the snapshot back once. Restoring is driven by explicit `close()` calls rather than try-with-resources because the paste completes several ticks later and the scope must outlive `scheduleCommandPaste`.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCommandPasteConfigScope.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcCommandPasteConfigScope.java
skinparam packageStyle rectangle

rectangle "LvcCommandPasteConfigScope.java" <<FileLevel>> as file_LvcCommandPasteConfigScope {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCommandPasteConfigScope {
    component "LvcCommandPasteConfigScope.java::<b>LvcCommandPasteConfigScope()</b>" <<FunctionLevel>> as m_1
    component "LvcCommandPasteConfigScope.java::<b>apply()</b>" <<FunctionLevel>> as m_2
    component "LvcCommandPasteConfigScope.java::<b>close()</b>" <<FunctionLevel>> as m_3
  }
}

m_2 --> m_1
@enduml
```

PlantUML sources: [light theme](LvcCommandPasteConfigScope_decomposition_light.puml) · [dark theme](LvcCommandPasteConfigScope_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import fi.dy.masa.malilib.config.IConfigOptionListEntry;
import fi.dy.masa.litematica.config.Configs;
import fi.dy.masa.litematica.util.PasteLayerBehavior;
import fi.dy.masa.litematica.util.PasteNbtBehavior;
import fi.dy.masa.litematica.util.ReplaceBehavior;
```

- `IConfigOptionListEntry`  -  common supertype of the three enum-valued paste options, so they can be snapshotted and restored without naming each enum type in the fields.
- `Configs`  -  the Litematica global configuration holding the four paste options.
- `PasteLayerBehavior`, `PasteNbtBehavior`, `ReplaceBehavior`  -  the enum values forced while the scope is active.

No Minecraft world, file or JGit types are involved: the class only touches malilib/Litematica configuration.

---

## 3. Class Declaration

```java
final class LvcCommandPasteConfigScope implements AutoCloseable
{
```

Package-private and `final`: the scope is an implementation detail of the task package. Implementing `AutoCloseable` documents the restore obligation on the type itself; the current caller closes it explicitly from its cleanup path instead of using try-with-resources, because the scope spans scheduler ticks.

---

## 4. Instance Fields

```java
private final IConfigOptionListEntry replaceBehavior;
private final IConfigOptionListEntry layerBehavior;
private final IConfigOptionListEntry nbtBehavior;
private final boolean ignoreEntities;
private boolean closed;
```

| Field | Type | Description |
|-------|------|-------------|
| `replaceBehavior` | `IConfigOptionListEntry` | Prior `PASTE_REPLACE_BEHAVIOR` value; written once in the constructor and read by `close`. |
| `layerBehavior` | `IConfigOptionListEntry` | Prior `PASTE_LAYER_BEHAVIOR` value. |
| `nbtBehavior` | `IConfigOptionListEntry` | Prior `PASTE_NBT_BEHAVIOR` value. |
| `ignoreEntities` | `boolean` | Prior `PASTE_IGNORE_ENTITIES` value. |
| `closed` | `boolean` | One-shot guard, initially `false`, set after the first successful restore. |

The four snapshot fields are `final` because a scope must always restore the values that were active when it was created; only `closed` mutates.

---

## 5. Constructor

```java
private LvcCommandPasteConfigScope()
```

Reads, in order, `Configs.Generic.PASTE_REPLACE_BEHAVIOR.getOptionListValue()`, `PASTE_LAYER_BEHAVIOR.getOptionListValue()`, `PASTE_NBT_BEHAVIOR.getOptionListValue()` and `PASTE_IGNORE_ENTITIES.getBooleanValue()` into the corresponding fields. It deliberately does not change configuration, so simply constructing a scope is side-effect free; `apply()` is the only path that both snapshots and overrides, which keeps the snapshot and the override in one place.

---

## 6. `apply()`

```java
static LvcCommandPasteConfigScope apply()
```

Creates the scope (taking the snapshot), then overwrites the four globals: `PASTE_REPLACE_BEHAVIOR` becomes `ReplaceBehavior.ALL` so occupied target positions are replaced rather than skipped, `PASTE_LAYER_BEHAVIOR` becomes `PasteLayerBehavior.ALL` so no layer range limits the paste, `PASTE_NBT_BEHAVIOR` becomes `PasteNbtBehavior.NONE` and `PASTE_IGNORE_ENTITIES` becomes `true` so the command batch carries blocks only. The assignments happen before the method returns, so any later step in the caller already sees the overridden values. There is no exception path.

---

## 7. `close()`

```java
@Override
public void close()
```

Returns immediately if `closed` is already set. Otherwise it restores the four snapshots to their original options in the same order they were captured, then sets `closed = true`. Restoring before flagging means a second call is a no-op, which is what makes it safe for `LvcRemoteServerApplyTask` to call it from both the paste callbacks and the outer task's `stop()` finally block. The method declares no checked exception because malilib's setters do not throw.
