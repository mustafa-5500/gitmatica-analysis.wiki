# LvcVerifierStartWorkflow

> **Software Detailed Documentation:** [LvcVerifierStartWorkflow_SDD.md](./LvcVerifierStartWorkflow_SDD.md)  
> **Source File:** [LvcVerifierStartWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcVerifierStartWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcVerifierStartWorkflow (Constructor)](#lvcverifierstartworkflow-constructor)
- [startIfGitmatica](#startifgitmatica)
- [startRemoteVerifierAfterScan](#startremoteverifierafterscan)
- [startVerifierAfterSync](#startverifieraftersync)
- [startVerifierAfterRemoteScan](#startverifierafterremotescan)
- [See Also](#see-also)


## Usage

`LvcVerifierStartWorkflow` is the gate between Litematica's "Start Verification" button and the Gitmatica tracking pipeline. The `MixinSchematicVerifier` injection at the head of `SchematicVerifier.startVerification` and the change-viewer's start button both call `startIfGitmatica` with the placement, the screen as completion listener and a `refreshGui` runnable. The method returns `false` for ordinary Litematica schematics so the caller leaves the vanilla start untouched, and `true` whenever Gitmatica has scheduled a preflight, blocked the start, or already reported an error; the mixin then cancels the original call. A verifier is only started after the commit-versus-world scan and, depending on the backend, the client/server sync have completed.

---

## Decomposition Diagram

Function-level call decomposition for `LvcVerifierStartWorkflow.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcVerifierStartWorkflow (Constructor)

### Signature
```java
private LvcVerifierStartWorkflow()
```

### Description
Private no-op constructor: the class is a stateless static workflow helper and is never instantiated.

### Parameters
None.

### Returns
`LvcVerifierStartWorkflow` instance.

---

## startIfGitmatica

### Signature
```java
public static boolean startIfGitmatica(SchematicPlacement placement,
                                           ICompletionListener verifierCompletionListener,
                                           Runnable refreshGui)
```

### Description
Resolves the repository directory from `placement.getSchematicFile()` via `LvcTrackingOverlayService.semanticTrackingRepositoryDirectory` and returns `false` when that is `null` or when `placement.getSchematicVerifier().isPaused()`, leaving the vanilla start to proceed. For a tracking placement it checks the client level and the Litematica schematic world, reports `gitmatica.error.lvc_project.no_world` or `litematica.error.generic.schematic_world_not_loaded` and returns `true` on failure. A non-`DIRECT` `LvcWorldBackend` delegates to `startRemoteVerifierAfterScan`; the `DIRECT` path resolves the authoritative `ServerLevel` through `LvcWorldAccess.resolveSemanticRestoreWorld`, acquires the `LVC Start Verification` lock with `LvcTaskRegistry.tryAcquire`, schedules `LvcAuthoritativeScanSync` and then clears the verifier's stale rows (`getTotalErrors` / `gitmatica$getWrongInventories` are read first, then `reset()`), calling `refreshGui.run()` in both paths.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `SchematicPlacement` | Placement whose verifier is being started; must be non-null and is only treated as Gitmatica-owned when its schematic file resolves to a tracking repository. |
| `verifierCompletionListener` | `ICompletionListener` | Completion listener forwarded to `SchematicVerifier.startVerification` once the preflight finishes; not null-checked here. |
| `refreshGui` | `Runnable` | Rebuilds the verifier screen; invoked after the stale-row reset and again after the verifier actually starts. Must be non-null (`NullPointerException` with message `"refreshGui"` otherwise). |

### Returns
`true` when Gitmatica handled or blocked the start (a task was scheduled, or an error message was shown); `false` when the placement is not a Gitmatica tracking placement or its verifier is paused, meaning Litematica should start normally.

---

## startRemoteVerifierAfterScan

### Signature
```java
private static boolean startRemoteVerifierAfterScan(Path repositoryDirectory,
                                                        SchematicPlacement placement,
                                                        ICompletionListener verifierCompletionListener,
                                                        Runnable refreshGui,
                                                        ClientLevel clientWorld,
                                                        SchematicVerifier verifier,
                                                        LvcWorldBackend backend)
```

### Description
Handles the `SERVUX`/`COMMANDS` backends, where the client's own chunks are not the authority for the tracked content. It acquires `LVC Start Verification`, schedules an `LvcSemanticScanTask` on the client scheduler (with `releaseLockOnSuccess = true`, so the task itself releases the lock before invoking `startVerifierAfterRemoteScan`), reports `operation_running` directly when the registry is busy, and reports `start_verification_failed` or `task_aborted` through the callbacks. Like the local path it saves the stale error counters, resets the verifier and refreshes the GUI before returning `true`; a failure while building or scheduling the task releases the lock and returns `true`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Tracking repository resolved by `startIfGitmatica`; used as the task-registry key and for diagnostics. |
| `placement` | `SchematicPlacement` | Placement being verified; its verifier is reset and its name is logged. |
| `verifierCompletionListener` | `ICompletionListener` | Forwarded to the verifier start after the scan succeeds. |
| `refreshGui` | `Runnable` | Screen rebuild callback used after the reset and after the start. |
| `clientWorld` | `ClientLevel` | Client level scanned by the task; non-null because `startIfGitmatica` already checked it. |
| `verifier` | `SchematicVerifier` | Placement's verifier, read for the stale counters and then reset. |
| `backend` | `LvcWorldBackend` | Resolved backend (`SERVUX` or `COMMANDS`); only its `id()` is logged here. |

### Returns
`true` in every path: the remote preflight either started or an error was reported.

---

## startVerifierAfterSync

### Signature
```java
private static void startVerifierAfterSync(SchematicPlacement placement,
                                               ICompletionListener verifierCompletionListener,
                                               Runnable refreshGui,
                                               LvcAuthoritativeScanSync.Result result)
```

### Description
Success callback of the three-way `LvcAuthoritativeScanSync` chain. It re-reads `Minecraft.getInstance().level` and `SchematicWorldHandler.getSchematicWorld()` and aborts with the usual no-world messages if either has disappeared during the asynchronous preflight, then logs the scan counters (`clean`, `dirtyChunks`, `staleChunks`, `syncedPositions`). It calls `placement.getSchematicVerifier().startVerification(clientWorld, schematicWorld, placement, verifierCompletionListener)` inside `GitmaticaVerifierStartGuard.runDirectly`, so the mixin's own head injection does not intercept the start recursively, and finishes with `refreshGui.run()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `SchematicPlacement` | Placement whose verifier is started; still the same placement that requested the workflow. |
| `verifierCompletionListener` | `ICompletionListener` | Listener passed to `startVerification`. |
| `refreshGui` | `Runnable` | Screen rebuild callback run after the verifier starts. |
| `result` | `LvcAuthoritativeScanSync.Result` | Completed sync result used only for the diagnostic line and the guards. |

### Returns
`void`

---

## startVerifierAfterRemoteScan

### Signature
```java
private static void startVerifierAfterRemoteScan(SchematicPlacement placement,
                                                     ICompletionListener verifierCompletionListener,
                                                     Runnable refreshGui,
                                                     me.arnavpmr.lvc.semantic.LvcSemanticScanResult result)
```

### Description
Success callback of the remote `LvcSemanticScanTask`. It repeats the client-level and schematic-world null checks, logs `clean`, `dirtyChunks` and `unknownChunks` from the scan result, and starts the verifier through `GitmaticaVerifierStartGuard.runDirectly` exactly like `startVerifierAfterSync`. The scan result's `unknownChunks` count is logged but does not block the start.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `SchematicPlacement` | Placement whose verifier is started. |
| `verifierCompletionListener` | `ICompletionListener` | Listener passed to `startVerification`. |
| `refreshGui` | `Runnable` | Screen rebuild callback run after the verifier starts. |
| `result` | `LvcSemanticScanResult` | Remote scan summary; supplies the `clean`, `dirtyChunks` and `unknownChunks` counters for the log line. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcVerifierStartWorkflow_SDD.md](./LvcVerifierStartWorkflow_SDD.md)
