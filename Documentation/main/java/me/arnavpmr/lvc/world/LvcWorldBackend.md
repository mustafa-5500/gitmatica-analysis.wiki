# LvcWorldBackend

> **Software Detailed Documentation:** [LvcWorldBackend_SDD.md](./LvcWorldBackend_SDD.md)  
> **Source File:** [LvcWorldBackend.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/world/LvcWorldBackend.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcWorldBackend (Constructor)](#lvcworldbackend-constructor)
- [resolve](#resolve)
- [createReader (Level)](#createreader-level)
- [createReader (Level, boolean)](#createreader-level-boolean)
- [capturesBlockEntities](#capturesblockentities)
- [capturesEntities](#capturesentities)
- [lossy](#lossy)
- [id](#id)
- [See Also](#see-also)


## Usage

`LvcWorldBackend` names the transport a capture or apply operation can use to reach the world: `DIRECT` through the local integrated-server level, `SERVUX` through Litematica's Servux entity-data sync, or `COMMANDS` through server commands. Callers obtain one from `resolve(Level)` and then build a reader with `createReader`; tasks also cache the resolved constant for the duration of a scan or apply and read `capturesBlockEntities`, `capturesEntities`, and `lossy` to decide which data participates in hashing and whether the user must be warned. Resolution depends on live client state (integrated server, Servux handshake, Litematica configuration), so callers re-resolve after a world or connection change instead of persisting the constant.

---

## Decomposition Diagram

Function-level call decomposition for `LvcWorldBackend.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `DIRECT` (`LvcWorldBackend`)  -  Constant for local world access: id `"direct"`, captures block entities and entities, not lossy.
- `SERVUX` (`LvcWorldBackend`)  -  Constant for Servux-backed remote access: id `"servux"`, captures block entities and entities, not lossy.
- `COMMANDS` (`LvcWorldBackend`)  -  Constant for the command fallback: id `"commands"`, captures block states only, lossy.
- `id` (`String`)  -  Stable lowercase identifier returned by `id()`; one of `"direct"`, `"servux"`, `"commands"`.
- `blockEntities` (`boolean`)  -  Whether the backend captures and compares block-entity NBT; returned by `capturesBlockEntities()`.
- `entities` (`boolean`)  -  Whether the backend exposes non-player entity data; returned by `capturesEntities()`.
- `lossy` (`boolean`)  -  Whether operations through this backend may lose data; returned by `lossy()`.

---

## LvcWorldBackend (Constructor)

### Signature
```java
LvcWorldBackend(String id, boolean blockEntities, boolean entities, boolean lossy)
```

### Description
Enum constructor that stores each argument in the matching final field. Only the three constants invoke it, so the capability flags are fixed at class initialization and never change.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `id` | `String` | Stable identifier reported by `id()`; the constants pass `"direct"`, `"servux"`, or `"commands"`. |
| `blockEntities` | `boolean` | Whether block-entity NBT is available. |
| `entities` | `boolean` | Whether non-player entities are available. |
| `lossy` | `boolean` | Whether the transport loses data. |

### Returns
`LvcWorldBackend` instance.

---

## resolve

### Signature
```java
public static LvcWorldBackend resolve(Level world)
```

### Description
Classifies the world and client state. `DIRECT` is returned when `world` already is a `ServerLevel` or `Minecraft.getInstance().hasSingleplayerServer()` is `true`; otherwise `SERVUX` is returned when `EntityDataManager.getInstance().hasServuxServer()` and `Configs.Generic.PASTE_USING_SERVUX.getBooleanValue()` are both true; otherwise the result is `COMMANDS`. The order matters: singleplayer always wins over a Servux connection, and Servux requires both a completed handshake and Litematica's paste-using-Servux option.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level to classify; only its `ServerLevel` type is inspected, not its blocks or chunks. Non-null. |

### Returns
`LvcWorldBackend`  -  the selected constant; never `null`.

---

## createReader (Level)

### Signature
```java
public LvcWorldReader createReader(Level world)
```

### Description
Convenience overload that delegates to `createReader(world, false)`, so the Servux reader is allowed to serve cached entity data instead of requiring a fresh bulk reply. A new reader is constructed on every call.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level the reader should read; non-null, validated by the reader constructor. |

### Returns
[`LvcWorldReader`](../capture/LvcWorldReader.md)  -  `LvcMinecraftWorldReader`, `LvcServuxWorldReader`, or `LvcBlockStateOnlyWorldReader` according to this constant.

---

## createReader (Level, boolean)

### Signature
```java
public LvcWorldReader createReader(Level world, boolean requireFreshServuxBulkReply)
```

### Description
A switch expression over the enum constant instantiates the matching reader: `LvcMinecraftWorldReader`, `LvcServuxWorldReader`, or `LvcBlockStateOnlyWorldReader`. The `requireFreshServuxBulkReply` flag is forwarded only to the Servux reader, where it makes `canReadAt` accept a position only when its chunk has a received Servux bulk reply; `DIRECT` and `COMMANDS` ignore it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level the reader should read; non-null, validated by the reader constructor. |
| `requireFreshServuxBulkReply` | `boolean` | When `true` and this is `SERVUX`, reject positions whose chunk has no Servux bulk reply yet. |

### Returns
[`LvcWorldReader`](../capture/LvcWorldReader.md)  -  a new reader for this backend.

---

## capturesBlockEntities

### Signature
```java
public boolean capturesBlockEntities()
```

### Description
Returns the `blockEntities` flag: `true` for `DIRECT` and `SERVUX`, `false` for `COMMANDS`. Callers use it to decide whether block-entity NBT is part of the compared payload, so the command fallback is not expected to reproduce data it cannot read.

### Parameters
None.

### Returns
`boolean`  -  whether block entities are captured.

---

## capturesEntities

### Signature
```java
public boolean capturesEntities()
```

### Description
Returns the `entities` flag: `true` for `DIRECT` and `SERVUX`, `false` for `COMMANDS`. It lets capture and hashing code skip entity work when the transport cannot see entities.

### Parameters
None.

### Returns
`boolean`  -  whether non-player entities are captured.

---

## lossy

### Signature
```java
public boolean lossy()
```

### Description
Returns the `lossy` flag, which is `true` only for `COMMANDS`: a command-based apply cannot reproduce block entities or entities, so GUI flows show the warning `gitmatica.message.lvc_project.lossy_command_apply` when a result reports a lossy backend.

### Parameters
None.

### Returns
`boolean`  -  whether the backend may lose data.

---

## id

### Signature
```java
public String id()
```

### Description
Returns the constant's stable identifier, used in task results, diagnostics, and log lines so the chosen transport is visible after the fact.

### Parameters
None.

### Returns
`String`  -  `"direct"`, `"servux"`, or `"commands"`.

---

## See Also

- **Software Detailed Design:** [LvcWorldBackend_SDD.md](./LvcWorldBackend_SDD.md)
