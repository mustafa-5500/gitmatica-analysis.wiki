# LvcVerifierStartWorkflow — Software Detailed Design

> **API Documentation:** [LvcVerifierStartWorkflow.md](./LvcVerifierStartWorkflow.md)  
> **Source File:** [LvcVerifierStartWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcVerifierStartWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `startIfGitmatica()`](#5-startifgitmatica)
- [6. `startRemoteVerifierAfterScan()`](#6-startremoteverifierafterscan)
- [7. `startVerifierAfterSync()`](#7-startverifieraftersync)
- [8. `startVerifierAfterRemoteScan()`](#8-startverifierafterremotescan)


## Usage

This workflow is entered from the Litematica verifier screen: the `MixinSchematicVerifier` head injection on `SchematicVerifier.startVerification` and the change-viewer's start button both call `startIfGitmatica`, and the mixin cancels the vanilla call when the method returns `true`. It runs on the client thread, resolves the tracking repository, acquires the global `LVC Start Verification` operation lock, and hands the actual reconciliation to the task scheduler before starting the verifier from a callback. No instance state exists, so the only lifecycle is the operation handle: the local path gives ownership of the handle to `LvcAuthoritativeScanSync`, the remote path gives it to `LvcSemanticScanTask` with `releaseLockOnSuccess = true`.

---

## 1. Overview

Litematica's verifier compares the client's chunk view against the schematic, but a Gitmatica project's truth is the committed content captured from an authoritative world. Starting the verifier directly therefore produces false mismatches whenever the client has stale or unloaded chunks. `LvcVerifierStartWorkflow` intercepts the start, runs a preflight appropriate to the current `LvcWorldBackend`, and only then calls `SchematicVerifier.startVerification`. The preflight is one of two chains: on `DIRECT` (singleplayer/integrated server) it is the full three-way `LvcAuthoritativeScanSync` (server-versus-commit scan, client-versus-server stale scan, exact position sync); on `SERVUX`/`COMMANDS` it is a single client-side `LvcSemanticScanTask`.

Three invariants shape the design. First, the boolean result is a "Gitmatica owns this start" signal, not a success flag: blocked starts and reported errors also return `true`, because the mixin must cancel Litematica's own start in those cases. Second, the verifier is always started from inside `GitmaticaVerifierStartGuard.runDirectly`, which sets a thread-local flag the mixin checks, so the re-entrant `startVerification` call is not intercepted again. Third, the old verifier rows are cleared only after the preflight is scheduled, so the user sees an empty result list during the asynchronous scan instead of stale mismatches from a previous run.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcVerifierStartWorkflow.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcVerifierStartWorkflow.java
skinparam packageStyle rectangle

rectangle "LvcVerifierStartWorkflow.java" <<FileLevel>> as file_LvcVerifierStartWorkflow {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcVerifierStartWorkflow {
    component "LvcVerifierStartWorkflow.java::<b>LvcVerifierStartWorkflow()</b>" <<FunctionLevel>> as m_1
    component "LvcVerifierStartWorkflow.java::<b>startIfGitmatica()</b>" <<FunctionLevel>> as m_2
    component "LvcVerifierStartWorkflow.java::<b>startRemoteVerifierAfterScan()</b>" <<FunctionLevel>> as m_3
    component "LvcVerifierStartWorkflow.java::<b>startVerifierAfterRemoteScan()</b>" <<FunctionLevel>> as m_4
    component "LvcVerifierStartWorkflow.java::<b>startVerifierAfterSync()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "LvcSemanticScanTask()" as ext_19
cloud "activeOperationName()" as ext_8
cloud "clean()" as ext_21
cloud "debug()" as ext_17
cloud "dirtyChunks()" as ext_22
cloud "extension()" as ext_13
cloud "getInstance()" as ext_2
cloud "getWrongInventories()" as ext_14
cloud "id()" as ext_18
cloud "info()" as ext_9
cloud "of()" as ext_11
cloud "release()" as ext_12
cloud "reset()" as ext_15
cloud "resolve()" as ext_4
cloud "resolveSemanticRestoreWorld()" as ext_5
cloud "run()" as ext_16
cloud "runDirectly()" as ext_23
cloud "scanResult()" as ext_24
cloud "schedule()" as ext_10
cloud "scheduleClient()" as ext_20
cloud "semanticTrackingRepositoryDirectory()" as ext_1
cloud "show()" as ext_3
cloud "showTaskError()" as ext_6
cloud "tryAcquire()" as ext_7

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 <--> m_3
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_2 --> ext_9
m_2 --> ext_10
m_2 --> ext_11
m_2 --> m_5
m_2 --> ext_12
m_2 --> ext_13
m_2 --> ext_14
m_2 --> ext_15
m_2 --> ext_16
m_2 --> ext_17
m_3 --> ext_7
m_3 --> ext_3
m_3 --> ext_8
m_3 --> ext_9
m_3 --> ext_18
m_3 --> ext_19
m_3 --> ext_11
m_3 --> m_4
m_3 --> ext_6
m_3 --> ext_20
m_3 --> ext_12
m_3 --> ext_13
m_3 --> ext_14
m_3 --> ext_15
m_3 --> ext_16
m_3 --> ext_17
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_9
m_4 --> ext_21
m_4 --> ext_22
m_4 --> ext_23
m_4 --> ext_16
m_5 --> ext_2
m_5 --> ext_3
m_5 --> ext_9
m_5 --> ext_24
m_5 --> ext_21
m_5 --> ext_22
m_5 --> ext_23
m_5 --> ext_16
@enduml
```

PlantUML sources: [light theme](LvcVerifierStartWorkflow_decomposition_light.puml) · [dark theme](LvcVerifierStartWorkflow_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifiers;
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifierStartGuard;
import me.arnavpmr.lvc.semantic.LvcSemanticScanResult;
import java.nio.file.Path;
import java.util.Objects;
import java.util.Optional;
import net.minecraft.client.Minecraft;
import net.minecraft.client.multiplayer.ClientLevel;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcFriendlyErrors.Operation;
import me.arnavpmr.lvc.task.LvcAuthoritativeScanSync;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcSemanticScanTask;
import me.arnavpmr.lvc.task.LvcTaskCallbacks;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
import me.arnavpmr.lvc.task.LvcTaskScheduling;
import me.arnavpmr.lvc.world.LvcWorldAccess;
import me.arnavpmr.lvc.world.LvcWorldBackend;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier;
import fi.dy.masa.litematica.world.SchematicWorldHandler;
import fi.dy.masa.litematica.world.WorldSchematic;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.interfaces.ICompletionListener;
```

- `LvcTrackingOverlayService`  -  maps the placement's schematic file to the tracking repository (`semanticTrackingRepositoryDirectory`) and returns `null` for non-Gitmatica schematics.
- `GitmaticaVerifiers`, `GitmaticaVerifierStartGuard`  -  the verifier mixin extension (reads `gitmatica$getWrongInventories`) and the thread-local bypass used for the final start.
- `LvcSemanticScanResult`  -  remote scan result type consumed by `startVerifierAfterRemoteScan`.
- `Path`, `Objects`, `Optional`  -  repository path, argument null checks, and the optional operation handle.
- `Minecraft`, `ClientLevel`, `ServerLevel`, `Level`  -  client thread access, the client world being verified, the authoritative world, and the supertype used while resolving it.
- `LvcDiagnostics`, `LvcFriendlyErrors.Operation`  -  operation-tagged debug/info lines and the `START_VERIFICATION` category used by `LvcGuiMessages.showTaskError`.
- `LvcAuthoritativeScanSync`, `LvcOperationHandle`, `LvcSemanticScanTask`, `LvcTaskCallbacks`, `LvcTaskRegistry`, `LvcTaskScheduling`  -  the two preflight chains, the lock handle, their callback triples, the global operation lock, and task scheduling.
- `LvcWorldAccess`, `LvcWorldBackend`  -  authoritative-world resolution and backend selection (`DIRECT`, `SERVUX`, `COMMANDS`).
- `SchematicPlacement`, `SchematicVerifier`, `SchematicWorldHandler`, `WorldSchematic`  -  the Litematica placement, its verifier, and the schematic world the verifier compares against.
- `MessageType`, `ICompletionListener`  -  message severities for `LvcGuiMessages` and the verifier completion callback.

`LvcGuiMessages` lives in the same package and needs no import.

---

## 3. Class Declaration

```java
public final class LvcVerifierStartWorkflow
{
```

`public final` with a private constructor: the mixin and the GUI call `startIfGitmatica` from other packages, but the class has no state and no extension point. All four methods are `static`.

---

## 4. Constructor

```java
private LvcVerifierStartWorkflow()
```

Empty private constructor that keeps the utility class non-instantiable; it performs no initialization because the class declares no fields.

---

## 5. `startIfGitmatica()`

```java
public static boolean startIfGitmatica(SchematicPlacement placement,
                                           ICompletionListener verifierCompletionListener,
                                           Runnable refreshGui)
```

Runs in this order: null-check `placement` and `refreshGui`; resolve the repository from `placement.getSchematicFile()` and return `false` if it is `null`; return `false` if `placement.getSchematicVerifier().isPaused()`; show `gitmatica.error.lvc_project.no_world` and return `true` if `Minecraft.getInstance().level` is `null`; show `litematica.error.generic.schematic_world_not_loaded` and return `true` if `SchematicWorldHandler.getSchematicWorld()` is `null`. `LvcWorldBackend.resolve(clientWorld)` then decides the path: anything other than `DIRECT` delegates to `startRemoteVerifierAfterScan` and returns its result, which is always `true`.

For `DIRECT` it resolves `LvcWorldAccess.resolveSemanticRestoreWorld(clientWorld)` and requires a `ServerLevel`, throwing `IllegalStateException("Start Verification requires a server-authoritative world")` otherwise; any exception in that resolution is converted by `LvcGuiMessages.showTaskError(Operation.START_VERIFICATION, ...)` into a user message and the method returns `true`. It then acquires `LVC Start Verification` from `LvcTaskRegistry` keyed by the repository; when the registry already holds an operation it reports `gitmatica.error.lvc_project.operation_running` with `LvcTaskRegistry.activeOperationName()` and returns `true`. The success callback passed to `LvcAuthoritativeScanSync.schedule` is `startVerifierAfterSync`, failure is `showTaskError`, and abort is an INFO `task_aborted` message; if scheduling throws synchronously the handle is released and the error reported. Only after scheduling does the method read `verifier.getTotalErrors()` and `GitmaticaVerifiers.extension(verifier).gitmatica$getWrongInventories()`, call `verifier.reset()`, run `refreshGui` and emit the debug line. Those last calls sit outside the `try`, so an exception from the verifier accessors or `refreshGui` propagates to the mixin caller instead of being converted into a message.

---

## 6. `startRemoteVerifierAfterScan()`

```java
private static boolean startRemoteVerifierAfterScan(Path repositoryDirectory,
                                                        SchematicPlacement placement,
                                                        ICompletionListener verifierCompletionListener,
                                                        Runnable refreshGui,
                                                        ClientLevel clientWorld,
                                                        SchematicVerifier verifier,
                                                        LvcWorldBackend backend)
```

Same lock protocol as the local path: `tryAcquire("LVC Start Verification", repositoryDirectory)`, report `operation_running` and return `true` when the registry is busy, and wrap construction plus scheduling in a `try`. The task is `new LvcSemanticScanTask(handle, repositoryDirectory, clientWorld, callbacks, true)` and is submitted with `LvcTaskScheduling.scheduleClient`, because both `SERVUX` and `COMMANDS` reads happen on the client thread. The trailing `true` is `releaseLockOnSuccess`, so a successful scan releases the registry lock itself and only then runs `startVerifierAfterRemoteScan`; failures and aborts release the lock in `LvcTaskBase.stop()` the same way. The debug/info line records the backend id, and any synchronous exception releases the handle and reports `start_verification_failed`. It then clears the stale verifier rows and refreshes the GUI exactly as the local path does, and always returns `true`.

---

## 7. `startVerifierAfterSync()`

```java
private static void startVerifierAfterSync(SchematicPlacement placement,
                                               ICompletionListener verifierCompletionListener,
                                               Runnable refreshGui,
                                               LvcAuthoritativeScanSync.Result result)
```

Success callback of the local chain, invoked on the client thread at the end of `LvcAuthoritativeScanSync` after that chain has released the operation handle. Because the preflight is asynchronous, the method re-resolves `Minecraft.getInstance().level` and `SchematicWorldHandler.getSchematicWorld()` and reports `no_world` or `schematic_world_not_loaded` if the player has left the world or the schematic was unloaded in the meantime. It logs `result.scanResult().clean()`, `dirtyChunks()`, `result.staleChunks()` and `result.syncedPositions()`, then starts verification with `GitmaticaVerifierStartGuard.runDirectly(() -> placement.getSchematicVerifier().startVerification(clientWorld, schematicWorld, placement, verifierCompletionListener))`. A non-clean scan does not block the start: the sync already repaired the client positions, and the verifier is expected to be able to read them. The method ends with `refreshGui.run()`.

---

## 8. `startVerifierAfterRemoteScan()`

```java
private static void startVerifierAfterRemoteScan(SchematicPlacement placement,
                                                     ICompletionListener verifierCompletionListener,
                                                     Runnable refreshGui,
                                                     me.arnavpmr.lvc.semantic.LvcSemanticScanResult result)
```

Success callback of the remote scan task, also executed on the client thread after the handle was released. It repeats the client-level and schematic-world null checks with the same two error keys, logs `result.clean()`, `result.dirtyChunks()` and `result.unknownChunks()` for the placement name, and then starts the verifier through the start guard. It deliberately does not inspect `result.unknownChunks()` beyond logging: unreadable remote chunks are not a reason to refuse the start, and the verifier will render whatever mismatches it can compute. It ends with `refreshGui.run()`, so the verifier screen is rebuilt with the fresh results.
