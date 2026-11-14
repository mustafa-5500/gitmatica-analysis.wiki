# LvcSemanticClearTask — Software Detailed Design

> **API Documentation:** [LvcSemanticClearTask.md](./LvcSemanticClearTask.md)  
> **Source File:** [LvcSemanticClearTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticClearTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `init()`](#6-init)
- [7. `executionDeadlineNanos()`](#7-executiondeadlinenanos)
- [8. `shouldContinueWithinTick()`](#8-shouldcontinuewithintick)
- [9. `step()`](#9-step)
- [10. `result()`](#10-result)
- [11. `updateProgressHud()`](#11-updateprogresshud)
- [12. `writeJournalIfNeeded()`](#12-writejournalifneeded)
- [13. `readChunk()`](#13-readchunk)
- [14. `requireRestoreEngine()`](#14-requirerestoreengine)


## Usage

`LvcSemanticClearTask` sits at the end of the "clear area" workflow: the GUI has already reserved an operation handle and resolved a server-authoritative world, and `LvcAreaWorkflow.scheduleClear` hands both to this task, which `LvcTaskScheduling.scheduleForWorld` then registers with `TaskScheduler.getInstanceServer()`. From that point Litematica's scheduler calls `execute` on the server thread, and the task has no lifecycle of its own beyond `init()` -> repeated ticks -> `stop()`. All world mutation is synchronous on that thread; the only I/O outside it is the chunk-object read and the journal/marker writes performed inside the same tick. A world unload invalidates the task's epoch, after which `shouldRemove()` lets the scheduler drop it.

---

## 1. Overview

The task clears every tracked block of the active semantic site from the world by delegating the work to [`LvcSemanticRestoreEngine`](LvcSemanticRestoreEngine.md). It resolves the project through `LvcSemanticTaskContext.readActiveProject`, which reads the manifest, picks the default site, requires a saved placement, and rejects a site with no tracked sub-regions; it then validates the placement dimension against the live world and snapshots `site.fullHashes()` plus the region count. The engine is constructed with `LvcSemanticRestoreEngine.Options.clear()`, which means `TargetMode.CLEAR`, `restoreBlockEntityOnlyChanges = false`, and `restoreStoredEntities = false`; in that mode the engine clears tracked blocks instead of restoring them and does not touch entities sourced from the commit.

The task owns three invariants. First, the operation journal must be written before the first world mutation, so an interrupted clear can be recognised on the next session; that is why the engine's `MutationCallback` is [`writeJournalIfNeeded`](#12-writejournalifneeded) and not a plain journal write. Second, the engine is advanced by exactly one step per [`step`](#9-step) call and is never advanced after it reports completion, which keeps the completion latch idempotent. Third, the refresh marker (`"clear"`) and the journal deletion happen only in [`result`](#10-result), i.e. only after the engine has finished, so a successful result always corresponds to a fully cleared and fully recorded operation.

The task performs no Git operations and never opens the repository; it only reads chunk objects by hash. Failure at any stage — non-server world, unusable project, dimension mismatch, missing object, journal write error — ends the task through `LvcTaskBase.fail` and is reported to the caller's failure callback.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticClearTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticClearTask.java
skinparam packageStyle rectangle

rectangle "LvcSemanticClearTask.java" <<FileLevel>> as file_LvcSemanticClearTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticClearTask {
    component "LvcSemanticClearTask.java::<b>LvcSemanticClearTask()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticClearTask.java::<b>executionDeadlineNanos()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticClearTask.java::<b>init()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticClearTask.java::<b>readChunk()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticClearTask.java::<b>requireRestoreEngine()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticClearTask.java::<b>result()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticClearTask.java::<b>shouldContinueWithinTick()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticClearTask.java::<b>step()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticClearTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticClearTask.java::<b>writeJournalIfNeeded()</b>" <<FunctionLevel>> as m_10
  }
}

cloud "LvcSemanticRestoreEngine()" as ext_7
cloud "LvcSemanticWorldClearResult()" as ext_16
cloud "LvcUserActionException()" as ext_2
cloud "changedChunks()" as ext_20
cloud "clear()" as ext_10
cloud "clearedEntities()" as ext_19
cloud "currentProgress()" as ext_27
cloud "currentTotal()" as ext_28
cloud "debug()" as ext_11
cloud "decode()" as ext_14
cloud "delete()" as ext_22
cloud "fail()" as ext_13
cloud "fromList()" as ext_8
cloud "getDisplayName()" as ext_25
cloud "handle()" as ext_12
cloud "origin()" as ext_9
cloud "phaseLabel()" as ext_26
cloud "placement()" as ext_5
cloud "processNextStep()" as ext_24
cloud "readActiveProject()" as ext_3
cloud "readObject()" as ext_15
cloud "regionCount()" as ext_18
cloud "restoredBlocks()" as ext_17
cloud "serverTickAwareDeadlineNanos()" as ext_1
cloud "shouldYieldAfterStep()" as ext_23
cloud "site()" as ext_6
cloud "validatePlacementDimension()" as ext_4
cloud "write()" as ext_21

m_2 --> ext_1
m_2 <--> m_2
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_9
m_3 --> ext_10
m_3 --> ext_11
m_3 --> ext_12
m_3 --> m_9
m_3 --> ext_13
m_4 --> ext_14
m_4 --> ext_15
m_6 <--> m_5
m_6 --> ext_16
m_6 --> ext_17
m_6 --> ext_11
m_6 --> ext_12
m_6 --> ext_18
m_6 --> ext_19
m_6 --> ext_20
m_6 --> ext_21
m_6 --> ext_22
m_7 --> ext_23
m_8 <--> m_5
m_8 --> ext_24
m_9 --> ext_10
m_9 --> ext_25
m_9 --> ext_26
m_9 --> ext_27
m_9 --> ext_28
m_9 --> ext_17
m_10 --> ext_21
@enduml
```

PlantUML sources: [light theme](LvcSemanticClearTask_decomposition_light.puml) · [dark theme](LvcSemanticClearTask_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import me.arnavpmr.lvc.semantic.LvcSemanticWorldClearResult;
import java.io.IOException;
import java.nio.file.Path;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import javax.annotation.Nullable;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcUserActionException;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.util.StringUtils;
```

- `LvcSemanticWorldClearResult`  -  the result record reported through the success callback.
- `IOException`, `Path`  -  object/journal I/O and the repository directory field.
- `List`, `Map`  -  the `List<Map.Entry<String, String>>` chunk-reference snapshot the engine consumes.
- `Objects`, `Nullable`  -  constructor null checks and the nullable engine field.
- `ServerLevel`, `Level`  -  the server-authoritative world requirement and the tick-aware deadline.
- `LvcDiagnostics`, `LvcUserActionException`  -  task logging and the user-facing `NO_AUTHORITATIVE_WORLD` failure.
- `LvcChunk`, `LvcIntPosition`, `LvcChunkCodec`, `LvcChunkStore`  -  decoded chunk payloads, placement origin conversion, and object reads.
- `GuiBase`, `StringUtils`  -  HUD colour constants and the two translated HUD labels.

---

## 3. Class Declaration

```java
public final class LvcSemanticClearTask extends LvcChunkedTaskBase<LvcSemanticWorldClearResult>
{
```

`final` because the class is a complete task implementation with no extension point. `LvcChunkedTaskBase` supplies the `execute` loop, the 60 ms direct-paste budget constant and `serverTickAwareDeadlineNanos`, and requires `step()`/`result()`; through `LvcTaskBase` the class also implements the package-private `LvcWorldTask` marker and inherits the world-epoch capture, callback delivery, and `InfoHud` registration. The result type parameter fixes the callbacks to `LvcTaskCallbacks<LvcSemanticWorldClearResult>`.

---

## 4. Instance Fields

```java
private final Path repositoryDirectory;
private final Level world;
@Nullable private LvcSemanticRestoreEngine restoreEngine;
private int regionCount;
private boolean journalWritten;
private boolean complete;
```

| Field | Type | Description |
|-------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root used for chunk-object reads, the operation journal, and the refresh marker. Assigned once in the constructor after a null check. |
| `world` | `Level` | World to mutate. Assigned once; `init()` narrows it to `ServerLevel` and fails the task when the narrowing does not apply. |
| `restoreEngine` | `@Nullable LvcSemanticRestoreEngine` | Engine that performs the clear. Created only by `init()`; stays `null` if initialization fails, which is why `step()`/`result()` go through `requireRestoreEngine()`. |
| `regionCount` | `int` | Region count copied from the resolved site in `init()` and reported in the result. |
| `journalWritten` | `boolean` | One-shot flag so the `CLEAR` journal entry is written before the first mutation and never overwritten by later steps. |
| `complete` | `boolean` | Completion latch set from the engine's `processNextStep()` return value; prevents re-advancing the engine after it finishes. |

---

## 5. Constructor

```java
public LvcSemanticClearTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                            LvcTaskCallbacks<LvcSemanticWorldClearResult> callbacks)
```

Initialization order matters: the `super` call runs first with the display name `"LVC Clear Area"`, `releaseLockOnSuccess = true`, and `LITEMATICA_DIRECT_PASTE_BUDGET_NANOS`; the base constructor null-checks the handle and callbacks, captures `LvcTaskEpoch.capture()`, registers the task with `InfoHud.getInstance().addInfoHudRenderer(this, true)`, and logs `LvcDiagnostics.taskCreated`. Only then are `repositoryDirectory` and `world` assigned, each through `Objects.requireNonNull`, so a null argument fails fast in the constructor instead of during the first tick. Nothing is opened, read, or validated here: Git, the manifest, and the world type are all checked in `init()`.

---

## 6. `init()`

```java
public void init()
```

Runs once, on the thread that starts the scheduler task. The body is a single `try` block:

1. Cast `world` to `ServerLevel`; otherwise throw `LvcUserActionException(LvcUserActionException.Reason.NO_AUTHORITATIVE_WORLD, "Semantic LVC clear requires server-authoritative world access")`.
2. Call `LvcSemanticTaskContext.readActiveProject(repositoryDirectory)`, which throws `IOException` when the repository is not a semantic project or the site has no regions, and resolves the manifest, default site id, site, and placement.
3. Call `LvcSemanticTaskContext.validatePlacementDimension(project.placement(), world)`, which compares the placement dimension with `LvcMinecraftWorldReader.dimensionId(world)` and throws `LvcUserActionException.Reason.WRONG_DIMENSION` on a mismatch.
4. Snapshot `project.site().fullHashes().entrySet()` with `List.copyOf` into a `List<Map.Entry<String, String>>`. The list itself is immutable, but the entries remain views of the manifest's map; the task never mutates that map, so the list is stable for the whole run.
5. Record `project.site().regions().size()` in `regionCount`.
6. Construct `LvcSemanticRestoreEngine` with the server world, target site, `LvcIntPosition.fromList(project.placement().origin())`, the chunk references, `this::readChunk` as `ChunkReader`, `this::writeJournalIfNeeded` as `MutationCallback`, an empty `PositionCallback` (`projectPos -> { }`), and `LvcSemanticRestoreEngine.Options.clear()`.
7. Log a debug line with the site id, dimension, origin, and chunk count, then call `updateProgressHud()`.

Any `Exception` (including the checked `IOException`/`LvcUserActionException` above) is caught and passed to `fail(e instanceof Exception exception ? exception : new RuntimeException(e))`; since the caught value is always an `Exception`, the ternary selects `e`. Work already done is left in place — a partially built engine is not cleared — and because `fail` marks the task finished, the scheduler removes it instead of running further steps.

---

## 7. `executionDeadlineNanos()`

```java
protected long executionDeadlineNanos()
```

Overrides the base budget to fit inside the server tick. When `world` is a `ServerLevel` it returns `serverTickAwareDeadlineNanos(serverWorld, LITEMATICA_DIRECT_PASTE_BUDGET_NANOS)`, i.e. `Util.getNanos() + max(0, 60_000_000 - world.getServer().getTickTimesNanos()[tickCount % 100])`; the most recent tick duration is subtracted so a slow tick shrinks the remaining window instead of being extended by it. A non-`ServerLevel` world can only occur if `init()` failed; in that case the method falls back to the superclass 25 ms budget. Because `execute` recomputes the deadline on every call, each tick gets a fresh window.

---

## 8. `shouldContinueWithinTick()`

```java
protected boolean shouldContinueWithinTick()
```

Returns `true` when `restoreEngine` is `null` (pre-initialization) or when `engine.shouldYieldAfterStep()` is `false`, and `false` only when the engine reports a yield. `LvcChunkedTaskBase.execute` calls this after every `step()` while the deadline has not passed, so `false` would end the tick without marking the task finished and the engine would resume on the next tick. In the current engine the flag is not a live mechanism: `LvcSemanticRestoreEngine.processNextStep()` resets `yieldAfterStep` to `false` and no code path sets it to `true`, so the method effectively returns `true` for the whole run and the per-tick deadline alone bounds the work.

---

## 9. `step()`

```java
protected boolean step() throws Exception
```

The only mutation driver. If `complete` is `false`, it calls `requireRestoreEngine().processNextStep()` and assigns the result to `complete`; the call either advances the engine's current phase by one unit (one tracked chunk scanned, one real chunk rewritten, one entity-restore step, one client-sync step) or returns `true` from the terminal `COMPLETE` phase. The return value is `complete` in both paths, so once the engine reports completion later calls are constant-time and cannot restart it. Declared `throws Exception` because the object reads and world writes performed inside the engine can surface as `IOException`; those propagate to `LvcChunkedTaskBase.execute`, which calls `fail(e)` with the same exception.

---

## 10. `result()`

```java
protected LvcSemanticWorldClearResult result() throws Exception
```

Called by `execute` only after `step()` returned `true`. It builds `new LvcSemanticWorldClearResult(regionCount, engine.restoredBlocks())`; in `CLEAR` mode `restoredBlocks` is incremented only when `LvcSemanticWorldApplier.clearBlock` reports that a block was actually cleared, so the record's `clearedBlocks` counts real world changes rather than tracked positions. It then logs the region count, cleared blocks, cleared entities, and changed chunks at debug level. Finally it writes the refresh marker with `LvcRefreshMarker.write(repositoryDirectory, "clear", null)` and deletes the journal with `LvcOperationJournal.delete(repositoryDirectory)`; both run before the result is returned, so an `IOException` here fails the task and leaves the marker/journal state to the next session's recovery instead of reporting success.

---

## 11. `updateProgressHud()`

```java
protected void updateProgressHud()
```

Clears the inherited `infoHudLines` list and rebuilds it from the engine's progress accessors. With no engine, the list stays empty (the InfoHud renders nothing for the task). With an engine it adds four lines: the display name wrapped in `GuiBase.TXT_WHITE + GuiBase.TXT_BOLD` with `GuiBase.TXT_RST` suffix, `StringUtils.translate("gitmatica.gui.label.lvc_project.task_phase", engine.phaseLabel())`, `StringUtils.translate("gitmatica.gui.label.lvc_project.task_chunks", engine.currentProgress(), engine.currentTotal())`, and the untranslated `"Cleared blocks: " + engine.restoredBlocks()`. The method is called at the end of `init()` and by `execute` after each tick window; it never reads the world or the filesystem.

---

## 12. `writeJournalIfNeeded()`

```java
private void writeJournalIfNeeded() throws IOException
```

The `MutationCallback` implementation the engine invokes through `notifyWorldMutation` before applying its first change (including the initial live-entity clear). It writes `LvcOperationJournal.write(repositoryDirectory, LvcOperationJournal.Operation.CLEAR, null, "clear")` — no target commit because a clear does not correspond to a version — and then sets `journalWritten`. The flag is assigned only after the write returns, so a step that retries after a failed write rewrites the entry rather than assuming it exists; once the flag is set, later calls return immediately and the journal keeps the phase of the first mutation. `IOException` is declared and propagates into the engine, which wraps it as a step failure and aborts the clear.

---

## 13. `readChunk()`

```java
private LvcChunk readChunk(String objectId) throws IOException
```

The `ChunkReader` implementation: `LvcChunkStore.readObject(repositoryDirectory, objectId)` resolves the object path from `LvcChunkStore.objectPath` and reads the file bytes, and `LvcChunkCodec.decode(bytes)` parses the versioned chunk payload. The engine calls it once per chunk reference during its initial scan, which runs before any block is written, so a missing object (for example one removed by an over-eager prune) or a corrupt payload surfaces here as `IOException` while the world is still unmodified; the scan aborts on the first failing chunk and the task fails. `Options.clear()` disables stored-entity restore, so the engine's second read path (`restoreStoredEntities`) is never taken by this task. The method is stateless and does not cache.

---

## 14. `requireRestoreEngine()`

```java
private LvcSemanticRestoreEngine requireRestoreEngine()
```

Guards the two entry points that cannot work without initialization. It returns `restoreEngine` when non-null and otherwise throws `IllegalStateException("LVC clear task was not initialized")`. The exception is deliberate: reaching `step()` or `result()` without an engine means the scheduler ran a task whose `init()` failed, which is a programming error rather than a user-action problem, so it is not converted into an `LvcUserActionException`. `step()` and `result()` both call it exactly once per invocation.
