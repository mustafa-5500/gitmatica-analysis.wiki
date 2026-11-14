# LvcServerClientSyncPlanTask

> **Software Detailed Documentation:** [LvcServerClientSyncPlanTask_SDD.md](./LvcServerClientSyncPlanTask_SDD.md)  
> **Source File:** [LvcServerClientSyncPlanTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcServerClientSyncPlanTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcServerClientSyncPlanTask (Constructor)](#lvcserverclientsyncplantask-constructor)
- [init](#init)
- [step](#step)
- [result](#result)
- [updateProgressHud](#updateprogresshud)
- [Result (record)](#result-record)
- [See Also](#see-also)


## Usage

`LvcServerClientSyncPlanTask` is the comparison stage of Gitmatica's three-way authoritative scan: given the client's captured block states for candidate positions, it walks those positions on the authoritative `ServerLevel` and records the packed positions whose server state string differs from what the client showed. It is package-private and constructed only by `LvcAuthoritativeScanSync.onClientStaleScanComplete`, which passes the `clientStates` map from `LvcClientServerStaleScanTask.Result` and schedules the task on the server scheduler with `LvcTaskScheduling.scheduleForWorld` and `releaseLockOnSuccess = false`, because the operation handle stays reserved until the follow-up client sync (if any) also finishes. The caller must supply a server world that has the site's chunks available; positions in unloaded chunks are skipped rather than reported as differences.

---

## Decomposition Diagram

Function-level call decomposition for `LvcServerClientSyncPlanTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcServerClientSyncPlanTask.java
skinparam packageStyle rectangle

rectangle "LvcServerClientSyncPlanTask.java" <<FileLevel>> as file_LvcServerClientSyncPlanTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcServerClientSyncPlanTask {
    component "LvcServerClientSyncPlanTask.java::<b>Result()</b>" <<FunctionLevel>> as m_1
    component "LvcServerClientSyncPlanTask.java::<b>init()</b>" <<FunctionLevel>> as m_2
    component "LvcServerClientSyncPlanTask.java::<b>result()</b>" <<FunctionLevel>> as m_3
    component "LvcServerClientSyncPlanTask.java::<b>step()</b>" <<FunctionLevel>> as m_4
    component "LvcServerClientSyncPlanTask.java::<b>syncPositions()</b>" <<FunctionLevel>> as m_5
    component "LvcServerClientSyncPlanTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "blockStateString()" as ext_5
cloud "clear()" as ext_6
cloud "debug()" as ext_1
cloud "getDisplayName()" as ext_7
cloud "handle()" as ext_2
cloud "info()" as ext_3
cloud "of()" as ext_4

m_1 <--> m_5
m_2 --> ext_1
m_2 --> ext_2
m_2 --> m_6
m_4 <--> m_1
m_4 --> ext_3
m_4 --> ext_2
m_4 <--> m_5
m_4 --> ext_4
m_4 --> ext_5
m_6 --> ext_6
m_6 --> ext_7
@enduml
```

PlantUML sources: [light theme](LvcServerClientSyncPlanTask_decomposition_light.puml) · [dark theme](LvcServerClientSyncPlanTask_decomposition_dark.puml)

---

## Fields

- `repositoryDirectory` (`Path`)  -  Repository root, carried only so the debug and info log lines can identify the scan. Final and null-checked.
- `serverWorld` (`ServerLevel`)  -  Authoritative world whose block states are read at every candidate position. Final and null-checked; reading happens on the thread that runs the server scheduler task.
- `siteId` (`String`)  -  Site identifier from the server scan, used in the diagnostic lines only. Final and null-checked.
- `clientStates` (`Long2ObjectOpenHashMap<String>`)  -  Private copy of the packed-position to client block-state string map taken in the constructor, so later mutation of the caller's map cannot change the comparison. Final.
- `positions` (`long[]`)  -  `clientStates.keySet().toLongArray()` sorted ascending with `LongArrays.quickSort`; the stable work order and progress denominator. Final.
- `syncPositions` (`LongOpenHashSet`)  -  Accumulator of packed positions whose server state differs from the client state; copied into the result. Initialized empty and never cleared.
- `nextPosition` (`int`)  -  Cursor into `positions`; incremented once per [`step`](#step) and also used as the progress numerator in the HUD.
- `result` (`@Nullable Result`)  -  Completed snapshot, `null` until [`step`](#step) exhausts `positions`; read by [`result`](#result).

---

## LvcServerClientSyncPlanTask (Constructor)

### Signature
```java
LvcServerClientSyncPlanTask(LvcOperationHandle handle,
                            Path repositoryDirectory,
                            ServerLevel serverWorld,
                            String siteId,
                            Long2ObjectOpenHashMap<String> clientStates,
                            LvcTaskCallbacks<Result> callbacks,
                            boolean releaseLockOnSuccess)
```

### Description
Delegates to `LvcChunkedTaskBase` with the display name `"LVC Plan Client Sync"` and the default 25 ms per-tick budget, null-checks the repository, server world, site id, and client-state map, and copies the map into a new `Long2ObjectOpenHashMap` so the caller cannot mutate the task's data. It then extracts the keys into a `long[]` and sorts that array with `LongArrays.quickSort`, which makes the iteration order deterministic and lets the HUD show a monotonic position count. No world or repository access happens yet.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Handle shared with the rest of the authoritative-scan chain; released by the chain, not by this task. |
| `repositoryDirectory` | `Path` | Project directory used only for diagnostics; must not be `null`. |
| `serverWorld` | `ServerLevel` | Authoritative world to compare against; must not be `null` and must be the site's dimension. |
| `siteId` | `String` | Site id for the log lines; must not be `null`. |
| `clientStates` | `Long2ObjectOpenHashMap<String>` | Client-side states keyed by `BlockPos.asLong()`; copied, so it may be mutated by the caller afterwards. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Sinks for the completed `Result`; the failure and aborted sinks are normally the chain's own. |
| `releaseLockOnSuccess` | `boolean` | Passed to the base class; the authoritative-scan caller passes `false` so the handle survives into the client-sync stage. |

### Returns
`LvcServerClientSyncPlanTask` instance.

---

## init

### Signature
```java
public void init()
```

### Description
Logs the start of the exact sync comparison with the repository, site id, and number of candidate positions, then calls `updateProgressHud()`. There is no validation and no state to build — everything the task needs was captured by the constructor — so the method has no failure path of its own.

### Parameters
None.

### Returns
`void`

---

## step

### Signature
```java
protected boolean step()
```

### Description
Processes at most one candidate position per call. When `nextPosition` has reached `positions.length` it builds `new Result(new LongOpenHashSet(syncPositions), positions.length)`, logs the completed comparison at info level, and returns `true`. Otherwise it reads `positions[nextPosition]`, increments the cursor, decodes the packed value with `BlockPos.of`, and — only if `serverWorld.hasChunk` is true for the position's section coordinates — compares `LvcMinecraftWorldReader.blockStateString(serverWorld.getBlockState(pos))` with `clientStates.get(packedPos)` using `Objects.equals`, adding the packed position to `syncPositions` on inequality. It returns `false` in every non-terminal case, so the base class keeps calling it until the tick budget is exhausted.

### Parameters
None.

### Returns
`boolean` — `true` once every candidate position has been examined.

---

## result

### Signature
```java
protected Result result()
```

### Description
Returns the completed snapshot through `Objects.requireNonNull(result, "result")`. The base class calls it only after [`step`](#step) returned `true`, so the non-null check documents the contract; calling it earlier throws `NullPointerException` rather than returning a partial set.

### Parameters
None.

### Returns
`Result` — the positions that need a client sync plus the number of candidates examined.

---

## updateProgressHud

### Signature
```java
protected void updateProgressHud()
```

### Description
Clears `infoHudLines` and writes two lines: the display name in bold white with `GuiBase.TXT_RST` appended, and `StringUtils.translate("gitmatica.gui.label.lvc_project.task_chunks", nextPosition, positions.length)`. The counters are the position cursor and the total candidate count, so the HUD advances by one per [`step`](#step) regardless of whether the compared position needed a sync. Called from [`init`](#init) and after each tick window.

### Parameters
None.

### Returns
`void`

---

## Result (record)

### Signature
```java
record Result(LongOpenHashSet syncPositions, int checkedPositions)
```

### Description
Immutable output of the comparison, declared inside the task because nothing else produces it. The compact constructor replaces the `syncPositions` component with `new LongOpenHashSet(syncPositions)`, and the explicitly declared accessor returns another fresh copy on every call, so a caller cannot mutate the set held by the record; `checkedPositions` is the total number of candidates (including positions skipped because the server chunk was not loaded), not the number of differences.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `syncPositions` | `LongOpenHashSet` | Packed `BlockPos.asLong()` values where the server state string differs from the client state; copied on construction and on every accessor call. |
| `checkedPositions` | `int` | Number of candidate positions the plan iterated over (`positions.length`). |

### Returns
`Result` record instance.

---

## See Also

- **Software Detailed Design:** [LvcServerClientSyncPlanTask_SDD.md](./LvcServerClientSyncPlanTask_SDD.md)
