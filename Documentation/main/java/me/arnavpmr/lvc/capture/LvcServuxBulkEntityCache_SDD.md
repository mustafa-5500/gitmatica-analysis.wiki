# LvcServuxBulkEntityCache — Software Detailed Design

> **API Documentation:** [LvcServuxBulkEntityCache.md](./LvcServuxBulkEntityCache.md)  
> **Source File:** [LvcServuxBulkEntityCache.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcServuxBulkEntityCache.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `beginRequest()`](#6-beginrequest)
- [7. `recordBulkReply()`](#7-recordbulkreply)
- [8. `hasReply()`](#8-hasreply)
- [9. `entriesFor()`](#9-entriesfor)
- [10. `blockEntityAt()`](#10-blockentityat)
- [11. `clear()`](#11-clear)
- [12. `clamp()`](#12-clamp)
- [13. `Entry()`](#13-entry)
- [14. `RequestInfo()`](#14-requestinfo)


## Usage

The cache exists because Servux bulk data arrives asynchronously: a request is sent on the client thread while the game keeps ticking, and the reply lands later on the netty handler thread with no future or callback attached. `LvcServuxBulkRequestPlanner.ensureReadyForCurrentChunk` registers a request with `beginRequest` and then returns `false` each step until `hasReply` is true for every column of the current chunk; only then does the task call `processNextChunk()`, and [`LvcServuxWorldReader`](LvcServuxWorldReader.md) reads the stored entries. The `ServuxLitematicaHandler` mixin records replies at `HEAD` of `handleBulkData`, and the `EntityDataManager.reset` mixin clears everything on logout or world unload. All access is guarded by the class monitor, and the cache is process-global rather than per-world, which is why the reset hook is mandatory rather than an optimization.

---

## 1. Overview

The class is a three-map rendezvous point. `REQUESTS` holds what is outstanding, `REPLIES` and `BLOCK_ENTITY_REPLIES` hold what has arrived. The protocol is deliberately strict: a reply is only stored if it names a column that was requested, and `beginRequest` deletes any previous data for that column before registering the new request. Together those rules give the reader a strong guarantee — `hasReply(column)` means "the reply for the request this capture issued", never "some older reply from an earlier phase" — which is what `LvcServuxWorldReader.canReadAt` relies on when `requireFreshBulkReply` is set.

The data is normalized at the boundary. Entity tags are copied out of the reply and wrapped with the request's clamped `minY`, so a later `Entry` carries everything needed to convert request-relative coordinates even though the reply itself only contains local offsets. Tile entities are copied into a `BlockPos`-keyed map so lookup by position is O(1) and does not scan a list. Both collections are frozen with `List.copyOf`/`Map.copyOf` before publication, and `Entry.nbt()` and `blockEntityAt` copy again on read, so no caller can mutate published state.

Threading and lifetime: every public method is `static synchronized`, i.e. serialized on the class monitor, because writes come from netty and reads from the client thread. The maps are never cleared automatically between captures, so memory grows with the number of distinct columns requested until `clear()` runs; `clear()` is wired to Litematica's reset so a world change bounds it. The static fields are initialized once per JVM, so the cache outlives any single reader or capture session — the reason the reader must not assume it starts empty.

Nested types:

- `Entry`  -  public record `(ChunkPos chunkPos, int minY, CompoundTag nbt)` describing one captured entity, with an accessor that copies the tag.
- `RequestInfo`  -  private record `(int minY, int maxY)` holding a pending request's clamped Y range.

---

## Decomposition Diagram

Function-level call decomposition for `LvcServuxBulkEntityCache.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.capture;
```

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.nbt.ListTag;
import net.minecraft.world.level.ChunkPos;
import me.arnavpmr.lvc.LvcDiagnostics;
```

- `java.util.ArrayList`  -  reply-sized lists for entities and tile entities before they are frozen.
- `java.util.HashMap`  -  the three static maps and the per-column tile-entity map.
- `java.util.List`, `Map`  -  the published collection types.
- `javax.annotation.Nullable`  -  marks `blockEntityAt`'s absent result.
- `net.minecraft.core.BlockPos`  -  tile-entity keys.
- `net.minecraft.nbt.CompoundTag`, `ListTag`  -  reply parsing and defensive copies.
- `net.minecraft.world.level.ChunkPos`  -  column keys shared with Litematica and the reader.
- `me.arnavpmr.lvc.LvcDiagnostics`  -  the single debug line emitted per accepted reply.

---

## 3. Class Declaration

```java
public final class LvcServuxBulkEntityCache
{
```

`final` with only static members and a private no-op constructor: a pure namespace for process-wide state. `final` matters here because the class is reached from two mixins and a reader; there is no instance to subclass and no configuration to inject.

---

## 4. Instance Fields

```java
private static final int SERVUX_MIN_Y;
private static final int SERVUX_MAX_Y;
private static final Map<ChunkPos, RequestInfo> REQUESTS;
private static final Map<ChunkPos, List<Entry>> REPLIES;
private static final Map<ChunkPos, Map<BlockPos, CompoundTag>> BLOCK_ENTITY_REPLIES;
```

| Field | Type | Description |
|-------|------|-------------|
| `SERVUX_MIN_Y` | `int` | `-60`, the lower bound every requested Y is clamped to. |
| `SERVUX_MAX_Y` | `int` | `319`, the upper bound of the same clamp. |
| `REQUESTS` | `Map<ChunkPos, RequestInfo>` | Outstanding requests; an entry exists only between `beginRequest` and the matching `recordBulkReply`. |
| `REPLIES` | `Map<ChunkPos, List<Entry>>` | Published entity entries per column; immutable lists, key presence drives `hasReply`. |
| `BLOCK_ENTITY_REPLIES` | `Map<ChunkPos, Map<BlockPos, CompoundTag>>` | Published tile-entity tags per column; immutable maps whose values are copies taken from the reply. |

---

## 5. Constructor

```java
private LvcServuxBulkEntityCache()
```

An empty private constructor whose only purpose is to prevent instantiation of a static holder. It performs no initialization; the maps are created by their field initializers when the class is first loaded.

---

## 6. `beginRequest()`

```java
public static synchronized void beginRequest(ChunkPos chunkPos, int minY, int maxY)
```

Stores `new RequestInfo(clamp(minY), clamp(maxY))` under the column, replacing any earlier pending request for it, and then unconditionally removes the column's entry from `REPLIES` and `BLOCK_ENTITY_REPLIES`. Clamping at registration means `Entry.minY` later comes from a value the cache validated, not from whatever the caller or the reply supplied. The removal is the freshness mechanism: without it, `hasReply` could return `true` for a re-requested column before the new reply arrived, and the reader would mix old entity data into a new capture. The method is called from `LvcServuxBulkRequestPlanner.requestMoreColumns` on the client thread immediately before `EntityDataManager.requestServuxBulkEntityData`.

---

## 7. `recordBulkReply()`

```java
public static synchronized void recordBulkReply(CompoundTag nbt)
```

Validation first: the `Task` string must equal `"BulkEntityReply"` and both `chunkX` and `chunkZ` must be present, otherwise the method returns silently — Servux sends other bulk tasks through the same handler, and those are not this cache's concern. It then removes the request for the column, and a `null` request aborts the store, so unsolicited or duplicate replies cannot populate the cache.

For an accepted reply it builds two containers sized from the reply's lists. Each non-empty `TileEntities` element that has `x`, `y` and `z` becomes a `BlockPos` key with `tile.copy()` as the value, so later mutation of the parsed tag cannot leak in. Each non-empty `Entities` element becomes `new Entry(chunkPos, request.minY(), entity.copy())`, which attaches the position base at store time. The finished collections are published through `List.copyOf` and `Map.copyOf` — both allocate immutably — and the method ends with a `LvcDiagnostics.debug` line reporting `chunkPos`, the tile count, the entity count and the requested `minY`/`maxY`.

Two consequences are worth stating. The reply is considered complete once stored, so an empty reply still marks the column as answered; that is intentional, because "the server says this column has nothing" must not be confused with "no reply yet", or the planner would wait forever. And the reply's `maxY` is only logged: entity positions are rebased from `minY`, so the upper bound does not affect conversion.

---

## 8. `hasReply()`

```java
public static synchronized boolean hasReply(ChunkPos chunkPos)
```

A key-presence test on `REPLIES`, and the only signal the planner and the reader use to decide that a column is ready. It does not inspect the list contents, so an empty reply counts as ready; and because `beginRequest` removes the entry, the answer always refers to the most recent request for that column.

---

## 9. `entriesFor()`

```java
public static synchronized List<Entry> entriesFor(ChunkPos chunkPos)
```

Returns the published list, or `List.of()` when the column has no reply or no entities. Returning a shared immutable list keeps the call allocation-free for repeated iterations inside one chunk; safety comes from the `Entry` record being immutable apart from the tag, which its accessor copies. `LvcServuxWorldReader` calls this twice per chunk — once in `nestedPassengerUuids`, once in `entityRecordsFromServuxBulk`.

---

## 10. `blockEntityAt()`

```java
@Nullable
public static synchronized CompoundTag blockEntityAt(ChunkPos chunkPos, BlockPos pos)
```

Looks up the column's map (using `Map.of()` as the default so no null check is needed), then the position, and returns `tag.copy()` or `null`. The copy protects the cached tag from a caller that stores it into a chunk record and later mutates it, which is a real risk because canonical encoding happens outside the lock. A miss returns `null` rather than falling back to Litematica's cache; the fallback decision belongs to `LvcServuxWorldReader`, which only consults Litematica when the column has no reply at all.

---

## 11. `clear()`

```java
public static synchronized void clear()
```

Clears the three maps. It is called from the `EntityDataManager.reset` mixin at `TAIL`, which covers logout, world unload and dimension change. Because the cache is static, skipping the hook would leave tile-entity and entity tags from the previous world available to a new capture; the world switch is also where the pending requests must disappear, since their replies will never arrive.

---

## 12. `clamp()`

```java
private static int clamp(int y)
```

`Math.max(SERVUX_MIN_Y, Math.min(SERVUX_MAX_Y, y))`. Used only by `beginRequest`, which is what makes `-60`..`319` the single Y policy for both the stored `RequestInfo` and every `Entry.minY` derived from it. The bounds keep a request inside the range Servux serves for the overworld, so a caller asking for the whole column still sends bounds the server can answer.

---

## 13. `Entry()`

```java
public record Entry(ChunkPos chunkPos, int minY, CompoundTag nbt)
```

The unit of cached entity data. `chunkPos` is not derived from the tag: it records which column the reply covered, because the entity's own `Pos` is request-relative and needs `getMinBlockX()`/`getMinBlockZ()` from that column to become absolute. `minY` plays the same role for the Y axis. The canonical constructor stores the tag reference unchanged, and `recordBulkReply` always passes a copy, so immutability depends on the only production path doing the right thing; the overridden `nbt()` accessor adds a copy on every read to keep external callers from mutating the published tag.

---

## 14. `RequestInfo()`

```java
private record RequestInfo(int minY, int maxY)
```

A pending request's clamped Y range. `recordBulkReply` consumes the record when the reply arrives and uses `minY` to rebase entity positions; `maxY` is carried for the debug line only. Storing the range on the request side rather than trusting the reply means a malicious or mismatched reply cannot shift entity coordinates: only the range this client asked for is ever used.
