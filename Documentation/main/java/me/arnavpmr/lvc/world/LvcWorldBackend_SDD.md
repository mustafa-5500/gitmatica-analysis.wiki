# LvcWorldBackend — Software Detailed Design

> **API Documentation:** [LvcWorldBackend.md](./LvcWorldBackend.md)  
> **Source File:** [LvcWorldBackend.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/world/LvcWorldBackend.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `resolve()`](#6-resolve)
- [7. `createReader()` (Level)](#7-createreader-level)
- [8. `createReader()` (Level, boolean)](#8-createreader-level-boolean)
- [9. `capturesBlockEntities()`](#9-capturesblockentities)
- [10. `capturesEntities()`](#10-capturesentities)
- [11. `lossy()`](#11-lossy)
- [12. `id()`](#12-id)


## Usage

Capture and apply tasks (`LvcSemanticScanTask`, `LvcSemanticCommitTask`, `LvcSemanticInitProjectTask`, `LvcRemoteServerApplyTask`) call `resolve` once per operation, store the constant, and reuse it for reader creation and capability checks; GUI workflows such as `LvcCheckoutWorkflow` and `LvcMergeWorkflow` resolve it to reject semantic restores that are not `DIRECT`. The constants are immutable and stateless, but they describe a transient connection state, so a backend resolved before a reconnect is stale and must be resolved again. `createReader` allocates a fresh reader per call rather than caching one.

---

## 1. Overview

`LvcWorldBackend` turns the runtime question "how can this client reach the world right now?" into a closed set of constants, each carrying its own capability flags. `resolve` consults `Minecraft` for an integrated server, Litematica's `EntityDataManager` for a completed Servux handshake, and `Configs.Generic.PASTE_USING_SERVUX` for the user's paste transport choice; `createReader` maps the chosen constant onto one of the three [`LvcWorldReader`](../capture/LvcWorldReader.md) implementations. The invariant is that the flags in the constant declarations are the only description of a backend's abilities: `DIRECT` and `SERVUX` can read block entities and entities, while `COMMANDS` reads block states only and is marked lossy, which downstream code uses for hashing decisions and user warnings.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcWorldBackend.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/world/LvcWorldBackend.java
skinparam packageStyle rectangle

rectangle "LvcWorldBackend.java" <<FileLevel>> as file_LvcWorldBackend {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcWorldBackend {
    component "LvcWorldBackend.java::<b>capturesBlockEntities()</b>" <<FunctionLevel>> as m_1
    component "LvcWorldBackend.java::<b>capturesEntities()</b>" <<FunctionLevel>> as m_2
    component "LvcWorldBackend.java::<b>createReader()</b>" <<FunctionLevel>> as m_3
    component "LvcWorldBackend.java::<b>id()</b>" <<FunctionLevel>> as m_4
    component "LvcWorldBackend.java::<b>lossy()</b>" <<FunctionLevel>> as m_5
    component "LvcWorldBackend.java::<b>resolve()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "LvcBlockStateOnlyWorldReader()" as ext_3
cloud "LvcMinecraftWorldReader()" as ext_1
cloud "LvcServuxWorldReader()" as ext_2
cloud "getInstance()" as ext_4

m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_6 --> ext_4
@enduml
```

PlantUML sources: [light theme](LvcWorldBackend_decomposition_light.puml) · [dark theme](LvcWorldBackend_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.world;
```

```java
import net.minecraft.client.Minecraft;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.level.Level;
import fi.dy.masa.litematica.config.Configs;
import fi.dy.masa.litematica.data.EntityDataManager;
import me.arnavpmr.lvc.capture.LvcBlockStateOnlyWorldReader;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.capture.LvcServuxWorldReader;
import me.arnavpmr.lvc.capture.LvcWorldReader;
```

- `Minecraft`, `ServerLevel`, `Level`  -  detecting the integrated server and classifying the caller's level.
- `Configs`, `EntityDataManager`  -  Litematica's paste transport setting and Servux connection state.
- `LvcBlockStateOnlyWorldReader`, `LvcMinecraftWorldReader`, `LvcServuxWorldReader`, `LvcWorldReader`  -  the reader implementations produced by `createReader`.

---

## 3. Class Declaration

```java
public enum LvcWorldBackend
{
```

A plain enum with three constants and no interfaces: it is a closed, exhaustively switchable set, which lets `createReader` use a switch expression without a default branch.

---

## 4. Instance Fields

```java
DIRECT("direct", true, true, false),
SERVUX("servux", true, true, false),
COMMANDS("commands", false, false, true);
private final String id;
private final boolean blockEntities;
private final boolean entities;
private final boolean lossy;
```

| Field | Type | Description |
|-------|------|-------------|
| `DIRECT` | `LvcWorldBackend` | Local/integrated-server access; id `"direct"`, captures block entities and entities, not lossy. |
| `SERVUX` | `LvcWorldBackend` | Servux-backed remote access; id `"servux"`, captures block entities and entities, not lossy. |
| `COMMANDS` | `LvcWorldBackend` | Command fallback; id `"commands"`, no block entities or entities, lossy. |
| `id` | `String` | Identifier reported by `id()` in diagnostics and task results. |
| `blockEntities` | `boolean` | Capability flag returned by `capturesBlockEntities()`. |
| `entities` | `boolean` | Capability flag returned by `capturesEntities()`. |
| `lossy` | `boolean` | Data-loss flag returned by `lossy()`. |

---

## 5. Constructor

```java
LvcWorldBackend(String id, boolean blockEntities, boolean entities, boolean lossy)
```

Assigns all four arguments to the final fields in declaration order. There is no validation or normalization; the constant declarations in section 4 are the only call sites, so a new backend must supply its flags explicitly.

---

## 6. `resolve()`

```java
public static LvcWorldBackend resolve(Level world)
```

Reads `Minecraft.getInstance()` and returns `DIRECT` when `world instanceof ServerLevel` or `minecraft.hasSingleplayerServer()` is true, because an integrated server is authoritative and local. Otherwise it checks `EntityDataManager.getInstance().hasServuxServer()` together with `Configs.Generic.PASTE_USING_SERVUX.getBooleanValue()` and returns `SERVUX` when both hold, meaning a Servux handshake completed and the user enabled Servux paste. If neither branch matches it returns `COMMANDS`, the only transport left for a remote server. The method only reads client and Litematica state; it touches no chunks and declares no exceptions.

---

## 7. `createReader()` (Level)

```java
public LvcWorldReader createReader(Level world)
```

Delegates to `createReader(world, false)`, so the default Servux reader may fall back to Litematica's cached entity data instead of insisting on a bulk reply. Keeping the one-argument overload means callers that do not care about freshness stay short; the two-argument overload is used by the semantic tasks that set the flag from `this.backend == LvcWorldBackend.SERVUX`.

---

## 8. `createReader()` (Level, boolean)

```java
public LvcWorldReader createReader(Level world, boolean requireFreshServuxBulkReply)
```

A switch expression over the enum constant returns `new LvcMinecraftWorldReader(world)` for `DIRECT`, `new LvcServuxWorldReader(world, requireFreshServuxBulkReply)` for `SERVUX`, and `new LvcBlockStateOnlyWorldReader(world)` for `COMMANDS`. The freshness flag reaches only the Servux reader, where it makes `canReadAt` require a cached bulk reply for the position's chunk; the other two readers ignore it. Each reader stores the level and rejects a null one through its constructor's `Objects.requireNonNull`, so no validation is repeated here.

---

## 9. `capturesBlockEntities()`

```java
public boolean capturesBlockEntities()
```

Returns the immutable `blockEntities` flag set by the constant declaration, so `DIRECT` and `SERVUX` answer `true` and `COMMANDS` answers `false`. Semantic scan and commit code uses the answer when computing tracked hashes from full objects, which keeps the command fallback from comparing block-entity data it can never read.

---

## 10. `capturesEntities()`

```java
public boolean capturesEntities()
```

Returns the immutable `entities` flag, likewise `true` for `DIRECT` and `SERVUX` and `false` for `COMMANDS`. Task results and diagnostic lines report it next to the block-entity flag, so the data scope of an operation is visible to callers after the fact.

---

## 11. `lossy()`

```java
public boolean lossy()
```

Returns the immutable `lossy` flag, which only `COMMANDS` sets. Because a command-based apply reproduces block states but not block entities or entities, GUI workflows check `lossy()` on an apply result and show `gitmatica.message.lvc_project.lossy_command_apply` before the user assumes an exact restore.

---

## 12. `id()`

```java
public String id()
```

Returns the constant's `id` field unchanged: `"direct"`, `"servux"`, or `"commands"`. Task result records and diagnostic log lines include it so the transport used by an operation can be identified without re-resolving it later.
