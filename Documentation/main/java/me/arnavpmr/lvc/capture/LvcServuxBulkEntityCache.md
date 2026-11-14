# LvcServuxBulkEntityCache

> **Software Detailed Documentation:** [LvcServuxBulkEntityCache_SDD.md](./LvcServuxBulkEntityCache_SDD.md)  
> **Source File:** [LvcServuxBulkEntityCache.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcServuxBulkEntityCache.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcServuxBulkEntityCache (Constructor)](#lvcservuxbulkentitycache-constructor)
- [beginRequest](#beginrequest)
- [recordBulkReply](#recordbulkreply)
- [hasReply](#hasreply)
- [entriesFor](#entriesfor)
- [blockEntityAt](#blockentityat)
- [clear](#clear)
- [clamp](#clamp)
- [Entry (Record)](#entry-record)
- [nbt](#nbt)
- [RequestInfo (Record)](#requestinfo-record)
- [See Also](#see-also)


## Usage

`LvcServuxBulkEntityCache` is the static hand-off between the Servux network path and the Servux capture reader. `LvcServuxBulkRequestPlanner` calls `beginRequest` before asking Litematica's `EntityDataManager` for a column's bulk data, the `ServuxLitematicaHandler` mixin feeds the raw reply to `recordBulkReply` from the netty thread, and [`LvcServuxWorldReader`](LvcServuxWorldReader.md) reads `hasReply`, `entriesFor` and `blockEntityAt` from the client thread while capturing. Every method is `synchronized`, so the two threads cannot observe a half-built reply. The cache is process-global and is only cleared by `clear()`, which the `EntityDataManager.reset` mixin calls on world unload and logout, so a column's data never survives a world switch.

---

## Decomposition Diagram

Function-level call decomposition for `LvcServuxBulkEntityCache.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcServuxBulkEntityCache.java
skinparam packageStyle rectangle

rectangle "LvcServuxBulkEntityCache.java" <<FileLevel>> as file_LvcServuxBulkEntityCache {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcServuxBulkEntityCache {
    component "LvcServuxBulkEntityCache.java::<b>Entry()</b>" <<FunctionLevel>> as m_1
    component "LvcServuxBulkEntityCache.java::<b>LvcServuxBulkEntityCache()</b>" <<FunctionLevel>> as m_2
    component "LvcServuxBulkEntityCache.java::<b>RequestInfo()</b>" <<FunctionLevel>> as m_3
    component "LvcServuxBulkEntityCache.java::<b>beginRequest()</b>" <<FunctionLevel>> as m_4
    component "LvcServuxBulkEntityCache.java::<b>blockEntityAt()</b>" <<FunctionLevel>> as m_5
    component "LvcServuxBulkEntityCache.java::<b>clamp()</b>" <<FunctionLevel>> as m_6
    component "LvcServuxBulkEntityCache.java::<b>clear()</b>" <<FunctionLevel>> as m_7
    component "LvcServuxBulkEntityCache.java::<b>entriesFor()</b>" <<FunctionLevel>> as m_8
    component "LvcServuxBulkEntityCache.java::<b>hasReply()</b>" <<FunctionLevel>> as m_9
    component "LvcServuxBulkEntityCache.java::<b>nbt()</b>" <<FunctionLevel>> as m_10
    component "LvcServuxBulkEntityCache.java::<b>recordBulkReply()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "contains()" as ext_4
cloud "debug()" as ext_5
cloud "of()" as ext_3
cloud "put()" as ext_1
cloud "remove()" as ext_2

m_1 <--> m_10
m_4 --> ext_1
m_4 --> m_3
m_4 <--> m_6
m_4 --> ext_2
m_5 --> ext_3
m_7 --> m_7
m_8 --> ext_3
m_11 --> ext_4
m_11 --> ext_2
m_11 --> ext_1
m_11 <--> m_1
m_11 --> ext_5
@enduml
```

PlantUML sources: [light theme](LvcServuxBulkEntityCache_decomposition_light.puml) · [dark theme](LvcServuxBulkEntityCache_decomposition_dark.puml)

---

## Fields

- `SERVUX_MIN_Y` (`int`)  -  Lower clamp for every requested Y, literal `-60`: no request or stored range may go below it.
- `SERVUX_MAX_Y` (`int`)  -  Upper clamp for every requested Y, literal `319`, the highest block Y of the overworld.
- `REQUESTS` (`Map<ChunkPos, RequestInfo>`)  -  Outstanding requests by column, consumed (removed) by the matching reply; guarded by the class monitor.
- `REPLIES` (`Map<ChunkPos, List<Entry>>`)  -  Recorded entity entries per column, stored as an immutable list; presence is the `hasReply` signal.
- `BLOCK_ENTITY_REPLIES` (`Map<ChunkPos, Map<BlockPos, CompoundTag>>`)  -  Recorded tile-entity tags per column, stored as an immutable map keyed by absolute `BlockPos`; values are copies made when the reply arrives.

---

## LvcServuxBulkEntityCache (Constructor)

### Signature
```java
private LvcServuxBulkEntityCache()
```

### Description
Empty private constructor that makes the constants-and-static-maps holder non-instantiable; it has no other effect and is never called.

### Parameters
None.

### Returns
`LvcServuxBulkEntityCache` instance.

---

## beginRequest

### Signature
```java
public static synchronized void beginRequest(ChunkPos chunkPos, int minY, int maxY)
```

### Description
Registers a request for the column, clamping both Y bounds into `[-60, 319]`, and then removes any recorded reply and tile-entity map for the same column. Dropping the old data first is what makes a subsequent `hasReply` mean "the reply for this request", so a re-request cannot be satisfied by a stale reply from an earlier phase.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkPos` | `ChunkPos` | Column being requested; must be non-null. |
| `minY` | `int` | Requested minimum Y, clamped to `SERVUX_MIN_Y`..`SERVUX_MAX_Y`. |
| `maxY` | `int` | Requested maximum Y, clamped to `SERVUX_MIN_Y`..`SERVUX_MAX_Y`. |

### Returns
`void`

---

## recordBulkReply

### Signature
```java
public static synchronized void recordBulkReply(CompoundTag nbt)
```

### Description
Ignores anything that is not a `BulkEntityReply` (the `Task` string must equal `"BulkEntityReply"`) or that lacks `chunkX`/`chunkZ`, and ignores a well-formed reply for a column with no outstanding request — the request is removed only when one exists. For a matched reply it stores tile entities that carry `x`, `y`, `z` and are non-empty as copies keyed by `BlockPos`, and every non-empty entity under `Entities` as an `Entry` tagged with the request's clamped `minY`. Both collections are frozen with `List.copyOf`/`Map.copyOf`, then a `LvcDiagnostics.debug` line records the column, tile count, entity count and requested range.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `nbt` | `CompoundTag` | Raw `BulkEntityReply` payload from Servux; read only, never retained by reference. |

### Returns
`void`

---

## hasReply

### Signature
```java
public static synchronized boolean hasReply(ChunkPos chunkPos)
```

### Description
Returns whether `REPLIES` contains the column. A reply with no entities and no tile entities still counts, which is how a legitimately empty column is distinguished from one that was never answered.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkPos` | `ChunkPos` | Column to test. |

### Returns
`true` when a reply has been recorded for the column.

---

## entriesFor

### Signature
```java
public static synchronized List<Entry> entriesFor(ChunkPos chunkPos)
```

### Description
Returns the recorded entry list for the column, or `List.of()` when there is none, so callers can iterate without a null check. The list is the immutable snapshot stored by `recordBulkReply`; the tags inside it are only reachable through `Entry.nbt()`, which copies.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkPos` | `ChunkPos` | Column whose entries are wanted. |

### Returns
Immutable `List<Entry>`; empty for an unknown or empty column.

---

## blockEntityAt

### Signature
```java
@Nullable
public static synchronized CompoundTag blockEntityAt(ChunkPos chunkPos, BlockPos pos)
```

### Description
Looks up the tile-entity tag recorded for the exact block position and returns a copy made with `CompoundTag.copy()`, so a caller cannot mutate cached data. A column without tile entities or a position absent from the reply yields `null`; no fallback to another source is attempted here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkPos` | `ChunkPos` | Column to look in. |
| `pos` | `BlockPos` | Absolute position of the tile entity. |

### Returns
Copy of the cached tag, or `null` when the reply did not contain that position.

---

## clear

### Signature
```java
public static synchronized void clear()
```

### Description
Clears `REQUESTS`, `REPLIES` and `BLOCK_ENTITY_REPLIES` in that order. It is invoked from the `EntityDataManager.reset` mixin, so logout, world unload and dimension changes cannot leave request state or entity tags behind for the next world.

### Parameters
None.

### Returns
`void`

---

## clamp

### Signature
```java
private static int clamp(int y)
```

### Description
Returns `Math.max(SERVUX_MIN_Y, Math.min(SERVUX_MAX_Y, y))`, the single Y-range rule applied by `beginRequest`. Clamping here rather than at the call site keeps every stored `RequestInfo` and every `Entry.minY` inside the range Servux actually serves.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `y` | `int` | Requested Y bound, possibly outside the build range. |

### Returns
`y` clamped to `-60`..`319`.

---

## Entry (Record)

### Signature
```java
public record Entry(ChunkPos chunkPos, int minY, CompoundTag nbt)
```

### Description
One entity from a bulk reply. `chunkPos` is the column the entity arrived with, `minY` is the clamped request minimum used to convert the entity's request-relative Y into a world Y, and `nbt` is the request-relative tag copied at record time. The canonical constructor stores the tag reference as given, so callers inside the cache always pass `entity.copy()`; the accessor below is the defensive boundary.

| Component | Type | Description |
|-----------|------|-------------|
| `chunkPos` | `ChunkPos` | Column the request covered; supplies `getMinBlockX()`/`getMinBlockZ()` when converting positions. |
| `minY` | `int` | Clamped request minimum Y; the base for the entity's Y offset. |
| `nbt` | `CompoundTag` | Request-relative entity tag captured from the reply. |

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkPos` | `ChunkPos` | Column the entity came from. |
| `minY` | `int` | Request minimum Y. |
| `nbt` | `CompoundTag` | Request-relative entity tag. |

### Returns
`Entry`  -  immutable triple describing one captured entity.

---

## nbt

### Signature
```java
public CompoundTag nbt()
```

### Description
Overrides the record accessor to return `this.nbt.copy()`, so reading an entry through `entriesFor` never exposes the cached tag to mutation. The copy is made on every call, which is why the reader copies once into a local and works from it.

### Parameters
None.

### Returns
Fresh copy of the request-relative entity tag.

---

## RequestInfo (Record)

### Signature
```java
private record RequestInfo(int minY, int maxY)
```

### Description
Private record holding the clamped Y range of an outstanding request. `recordBulkReply` consumes it when the reply arrives, uses `minY` as the base for `Entry` positions, and logs `minY`/`maxY`; keeping the range in the request rather than in the reply lets the cache convert request-relative coordinates without trusting anything the reply claims about its own range.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `minY` | `int` | Clamped requested minimum Y. |
| `maxY` | `int` | Clamped requested maximum Y, used for the debug line. |

### Returns
`RequestInfo`  -  the pending request's Y range.

---

## See Also

- **Software Detailed Design:** [LvcServuxBulkEntityCache_SDD.md](./LvcServuxBulkEntityCache_SDD.md)
