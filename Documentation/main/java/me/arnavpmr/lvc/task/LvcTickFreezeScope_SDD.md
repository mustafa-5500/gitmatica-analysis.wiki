# LvcTickFreezeScope — Software Detailed Design

> **API Documentation:** [LvcTickFreezeScope.md](./LvcTickFreezeScope.md)  
> **Source File:** [LvcTickFreezeScope.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcTickFreezeScope.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `acquire()`](#6-acquire)
- [7. `clearScheduledActivity()`](#7-clearscheduledactivity)
- [8. `close()`](#8-close)
- [9. `trackedWorldBounds()`](#9-trackedworldbounds)


## Usage

`LvcTickFreezeScope` is acquired by `LvcSemanticDiscardTask.init()` when the pending journal operation is `DISCARD`, used from its `prepareWorldMutation` hook to wipe scheduled activity inside the tracked regions, and closed from the task's `stop()`. Its lifetime is therefore one discard operation. The discard task is scheduled with `LvcTaskScheduling.scheduleForWorld`, so in the normal singleplayer path `init()` and the restore steps run on the server task scheduler, while `stop()` may be reached from other threads during a world unload — which is exactly why `close()` is thread-aware. Freezing the server stops simulation for every level, so the scope is meant to be held for the few ticks a restore takes, not across user interaction.

---

## 1. Overview

A discard rewrites tracked blocks to their committed content on the authoritative server. Anything the world has already scheduled for those positions — block ticks, fluid ticks, block events, and random ticks driven by the server loop — can fire between the restore steps and immediately diverge the world from the commit again. This class removes both sources of interference: it freezes the server tick loop through `ServerTickRateManager`, and it clears the pending tick/event lists inside the site's regions.

The design priority is restoring the previous tick state exactly. The constructor records `isFrozen()` and `frozenTicksToRun()` before freezing, cancels stepping, and `close()` puts the recorded state back — including re-issuing the previously owed frozen ticks via `stepGameIfPaused`, so a player who was mid-step when the discard started is not robbed of their remaining step ticks. `close()` is deliberately non-throwing and safe to call twice: it runs the restore at most once, and it never lets a failure escape into the task's cleanup path.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTickFreezeScope.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcTickFreezeScope.java
skinparam packageStyle rectangle

rectangle "LvcTickFreezeScope.java" <<FileLevel>> as file_LvcTickFreezeScope {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTickFreezeScope {
    component "LvcTickFreezeScope.java::<b>LvcTickFreezeScope()</b>" <<FunctionLevel>> as m_1
    component "LvcTickFreezeScope.java::<b>acquire()</b>" <<FunctionLevel>> as m_2
    component "LvcTickFreezeScope.java::<b>clearScheduledActivity()</b>" <<FunctionLevel>> as m_3
    component "LvcTickFreezeScope.java::<b>close()</b>" <<FunctionLevel>> as m_4
    component "LvcTickFreezeScope.java::<b>trackedWorldBounds()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "count()" as ext_2
cloud "debug()" as ext_1
cloud "fromList()" as ext_6
cloud "id()" as ext_5
cloud "run()" as ext_3
cloud "warn()" as ext_4

m_1 --> ext_1
m_2 --> m_1
m_3 --> ext_2
m_3 <--> m_5
m_3 --> ext_1
m_4 --> ext_1
m_4 --> ext_3
m_4 --> ext_4
m_4 --> ext_5
m_5 --> ext_6
m_5 --> ext_5
@enduml
```

PlantUML sources: [light theme](LvcTickFreezeScope_decomposition_light.puml) · [dark theme](LvcTickFreezeScope_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.io.IOException;
import java.util.List;
import net.minecraft.server.MinecraftServer;
import net.minecraft.server.ServerTickRateManager;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.level.levelgen.structure.BoundingBox;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
```

- `java.io.IOException`  -  the failure type of `clearScheduledActivity` and `trackedWorldBounds`.
- `java.util.List`  -  the region list argument.
- `net.minecraft.server.MinecraftServer`  -  `isSameThread`, `isRunning` and `executeIfPossible`, used to decide where the restore runs.
- `net.minecraft.server.ServerTickRateManager`  -  the frozen/stepping state that is saved, changed and restored.
- `net.minecraft.server.level.ServerLevel`  -  the level whose tick lists are cleared and whose server owns the tick rate manager.
- `net.minecraft.world.level.levelgen.structure.BoundingBox`  -  the region volume passed to `clearArea` and `clearBlockEvents`.
- `me.arnavpmr.lvc.LvcDiagnostics`  -  acquire/clear/restore debug lines and the restore-failure warning.
- `me.arnavpmr.lvc.model.LvcIntPosition`, `me.arnavpmr.lvc.model.LvcManifest`  -  site origin and region bounds decoded from the manifest.

No Git or storage types are involved: the scope only knows world ticking.

---

## 3. Class Declaration

```java
final class LvcTickFreezeScope implements AutoCloseable
{
```

Package-private and `final`. Implementing `AutoCloseable` is what lets the discard task hold one nullable field and call `close()` from `stop()` without special-casing cleanup order; the interface also documents that the type owns a global resource that must be released.

---

## 4. Instance Fields

```java
private final ServerLevel world;
private final LvcOperationHandle handle;
private final ServerTickRateManager manager;
private final boolean wasFrozen;
private final int frozenTicksToRestore;
private boolean scheduledActivityCleared;
private boolean closed;
```

| Field | Type | Description |
|-------|------|-------------|
| `world` | `ServerLevel` | The level being protected; also the source of `getServer()` and of the tick lists. |
| `handle` | `LvcOperationHandle` | Diagnostics handle; `id()` appears in the restore-failure warning. |
| `manager` | `ServerTickRateManager` | Captured once in the constructor so freeze/restore always target the same object. |
| `wasFrozen` | `boolean` | Previous frozen state, written once and read only by `close()`. |
| `frozenTicksToRestore` | `int` | Previous `frozenTicksToRun()` value, restored only when `wasFrozen` is true and it is positive. |
| `scheduledActivityCleared` | `boolean` | One-shot latch guarding `clearScheduledActivity`. |
| `closed` | `boolean` | One-shot latch guarding the restore in `close()`. |

Both flags are plain `boolean`s rather than atomics: the scope is documented as single-threaded, driven by the task that owns it.

---

## 5. Constructor

```java
private LvcTickFreezeScope(ServerLevel world, LvcOperationHandle handle)
```

Stores `world` and `handle`, resolves `world.getServer().tickRateManager()` into `manager`, then reads the previous state before touching anything: `wasFrozen = manager.isFrozen()` and `frozenTicksToRestore = manager.frozenTicksToRun()`. It then calls `manager.setFrozen(true)` and, if `manager.isSteppingForward()` reports an active step, `manager.stopStepping()` so the freeze is unambiguous. The debug line records `previousFrozen` and `previousStepTicks` under the label `semantic discard acquired global tick freeze`. No argument validation is performed; the only caller is `acquire` from the discard task.

---

## 6. `acquire()`

```java
static LvcTickFreezeScope acquire(ServerLevel world, LvcOperationHandle handle)
```

One-line factory returning `new LvcTickFreezeScope(world, handle)`. Because the constructor freezes the server, calling `acquire` is a state change, not just an allocation; the discard task stores the result in a `@Nullable` field so that a later `stop()` can close it even if the operation failed right after acquisition.

---

## 7. `clearScheduledActivity()`

```java
void clearScheduledActivity(List<LvcManifest.Region> regions, LvcIntPosition origin) throws IOException
```

Returns immediately when `scheduledActivityCleared` is already set. Otherwise it snapshots `world.getBlockTicks().count()` and `world.getFluidTicks().count()`, then loops over the regions: each is converted with `trackedWorldBounds`, and the three clear calls — `getBlockTicks().clearArea(bounds)`, `getFluidTicks().clearArea(bounds)`, `clearBlockEvents(bounds)` — are applied to that volume while `regionCount` is incremented. The whole loop is wrapped in a `try` for `RuntimeException`, which is rethrown as an `IOException` naming the tracked bounds and keeping the cause; because the latch is set only after the loop, a partially applied clear can be retried. The trailing debug line reports `trackedRegions`, `removedBlockTicks`, `removedFluidTicks` and `blockEventsCleared=true`, with the removed counts clamped at zero via `Math.max(0, ...)` in case a clear somehow added entries.

---

## 8. `close()`

```java
public void close()
```

Idempotent teardown: if `closed` is set it returns, otherwise it sets the flag and builds a restore `Runnable`. That runnable stops any stepping that started in the meantime, calls `setFrozen(wasFrozen)`, and — only when `wasFrozen && frozenTicksToRestore > 0` — calls `stepGameIfPaused(frozenTicksToRestore)`; it ends with a debug line reporting `frozen` and the restored `stepTicks`. Dispatch is thread-aware: `server.isSameThread()` runs it inline, `server.isRunning()` hands it to `server.executeIfPossible`, and otherwise the integrated server is stopping and the restore is skipped with a debug line, which is harmless because the server is shutting down. Any `RuntimeException` escaping the dispatch is caught and logged as a warning containing `handle.id()` and the message, so `close()` never throws from a `finally`-adjacent cleanup path.

---

## 9. `trackedWorldBounds()`

```java
private static BoundingBox trackedWorldBounds(LvcManifest.Region region, LvcIntPosition origin) throws IOException
```

Decodes the region's min and size with `LvcIntPosition.fromList` (which itself rejects lists that are not exactly three elements with `IllegalArgumentException`) and computes `minX = origin.x() + min.x()` and `maxX = minX + (size.x() - 1)` for all three axes using `Math.addExact` and `Math.subtractExact`. Overflow of either step throws `ArithmeticException`, which is converted to `IOException("LVC tracking bounds overflow for region " + region.id(), e)` so the caller sees a message naming the region; the `fromList` failure is not converted and propagates unchanged. The result is inclusive on both ends, which is what `BoundingBox` and the three clear calls expect.
