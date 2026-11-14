# LvcSemanticOverlayTask

> **Software Detailed Documentation:** [LvcSemanticOverlayTask_SDD.md](./LvcSemanticOverlayTask_SDD.md)  
> **Source File:** [LvcSemanticOverlayTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticOverlayTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticOverlayTask (Constructor)](#lvcsemanticoverlaytask-constructor)
- [LvcSemanticOverlayTask (Constructor, forceRebuild)](#lvcsemanticoverlaytask-constructor-forcerebuild)
- [LvcSemanticOverlayTask (Constructor, requestedRevision)](#lvcsemanticoverlaytask-constructor-requestedrevision)
- [LvcSemanticOverlayTask (Constructor, forceRebuild, requestedRevision)](#lvcsemanticoverlaytask-constructor-forcerebuild-requestedrevision)
- [isForRepository](#isforrepository)
- [init](#init)
- [step](#step)
- [shouldContinueWithinTick](#shouldcontinuewithintick)
- [result](#result)
- [stop](#stop)
- [updateProgressHud](#updateprogresshud)
- [requireBuildSession](#requirebuildsession)
- [requireManifest](#requiremanifest)
- [requirePlacementState](#requireplacementstate)
- [requireCachedSchematic](#requirecachedschematic)
- [requireCacheFile](#requirecachefile)
- [requireSiteId](#requiresiteid)
- [requireOverlayName](#requireoverlayname)
- [shouldUseCommittedHeadSource](#shouldusecommittedheadsource)
- [readCommittedManifest](#readcommittedmanifest)
- [requireRevisionTarget](#requirerevisiontarget)
- [overlaySourceDescription](#overlaysourcedescription)
- [validateRevisionHead](#validaterevisionhead)
- [readSourceObject](#readsourceobject)
- [elapsedMillis](#elapsedmillis)
- [requireRepository](#requirerepository)
- [requireSourceCommit](#requiresourcecommit)
- [Phase (enum)](#phase-enum)
- [See Also](#see-also)


## Usage

`LvcSemanticOverlayTask` builds, or reloads from cache, the `LitematicaSchematic` for one LVC project and installs it as the project's tracked Litematica placement, returning the resulting `LvcTrackingOverlay`. The project GUI creates it after acquiring an `LvcOperationHandle` and schedules it with `LvcTaskScheduling.scheduleForWorld`; the change viewer uses the revision constructor to swap between the `HEAD` and parent-commit views. Construction only stores parameters — the work happens in `init()` and `step()`, which run one scheduler tick at a time, and `result()` is valid only after `step()` has returned `true`. The repository must already contain a readable manifest with at least one site, and the caller must supply callbacks that accept the produced overlay because the base task delivers them on the client thread when the task stops.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticOverlayTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticOverlayTask.java
skinparam packageStyle rectangle

rectangle "LvcSemanticOverlayTask.java" <<FileLevel>> as file_LvcSemanticOverlayTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticOverlayTask {
    component "LvcSemanticOverlayTask.java::<b>LvcSemanticOverlayTask()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticOverlayTask.java::<b>elapsedMillis()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticOverlayTask.java::<b>init()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticOverlayTask.java::<b>isForRepository()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticOverlayTask.java::<b>overlaySourceDescription()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticOverlayTask.java::<b>readCommittedManifest()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticOverlayTask.java::<b>readSourceObject()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticOverlayTask.java::<b>requireBuildSession()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticOverlayTask.java::<b>requireCacheFile()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticOverlayTask.java::<b>requireCachedSchematic()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticOverlayTask.java::<b>requireManifest()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticOverlayTask.java::<b>requireOverlayName()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticOverlayTask.java::<b>requirePlacementState()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticOverlayTask.java::<b>requireRepository()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticOverlayTask.java::<b>requireRevisionTarget()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticOverlayTask.java::<b>requireSiteId()</b>" <<FunctionLevel>> as m_16
    component "LvcSemanticOverlayTask.java::<b>requireSourceCommit()</b>" <<FunctionLevel>> as m_17
    component "LvcSemanticOverlayTask.java::<b>result()</b>" <<FunctionLevel>> as m_18
    component "LvcSemanticOverlayTask.java::<b>shouldContinueWithinTick()</b>" <<FunctionLevel>> as m_19
    component "LvcSemanticOverlayTask.java::<b>shouldUseCommittedHeadSource()</b>" <<FunctionLevel>> as m_20
    component "LvcSemanticOverlayTask.java::<b>step()</b>" <<FunctionLevel>> as m_21
    component "LvcSemanticOverlayTask.java::<b>stop()</b>" <<FunctionLevel>> as m_22
    component "LvcSemanticOverlayTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_23
    component "LvcSemanticOverlayTask.java::<b>validateRevisionHead()</b>" <<FunctionLevel>> as m_24
  }
}

cloud "addSemanticTrackingOverlay()" as ext_31
cloud "addSemanticTrackingOverlayForRevision()" as ext_30
cloud "beginSchematicBuild()" as ext_11
cloud "buildAirSchematic()" as ext_9
cloud "clear()" as ext_33
cloud "close()" as ext_32
cloud "debug()" as ext_12
cloud "defaultSiteId()" as ext_3
cloud "displayName()" as ext_6
cloud "fail()" as ext_15
cloud "getDisplayName()" as ext_34
cloud "handle()" as ext_13
cloud "hasUncommittedChanges()" as ext_22
cloud "isComplete()" as ext_27
cloud "isSemanticTrackingCacheCurrent()" as ext_10
cloud "normalize()" as ext_16
cloud "objectRepositoryPath()" as ext_21
cloud "processNextChunk()" as ext_28
cloud "processedChunks()" as ext_35
cloud "readCommitFile()" as ext_20
cloud "readCommitManifest()" as ext_18
cloud "readManifest()" as ext_2
cloud "readObject()" as ext_19
cloud "reloadLitematicaSchematic()" as ext_25
cloud "removeTrackingOverlay()" as ext_24
cloud "resolve()" as ext_1
cloud "resolveCommit()" as ext_17
cloud "resolveHead()" as ext_23
cloud "resolveLootPreviewWorld()" as ext_8
cloud "resolveSitePlacementForTrackingOverlay()" as ext_4
cloud "semanticTrackingCachePath()" as ext_26
cloud "site()" as ext_5
cloud "totalChunks()" as ext_14
cloud "trackingOverlayDisplayName()" as ext_7
cloud "writeSemanticTrackingCacheFile()" as ext_29

m_3 --> ext_1
m_3 <--> m_6
m_3 <--> m_20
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
m_3 --> ext_13
m_3 <--> m_5
m_3 --> ext_14
m_3 --> m_23
m_3 --> ext_15
m_4 --> ext_16
m_6 --> ext_17
m_6 --> ext_18
m_7 --> ext_19
m_7 --> ext_20
m_7 <--> m_14
m_7 <--> m_17
m_7 --> ext_21
m_20 --> ext_22
m_20 --> ext_23
m_21 --> ext_24
m_21 --> ext_25
m_21 --> ext_26
m_21 --> ext_11
m_21 <--> m_11
m_21 <--> m_16
m_21 <--> m_13
m_21 <--> m_12
m_21 --> ext_12
m_21 --> ext_13
m_21 <--> m_2
m_21 <--> m_8
m_21 --> ext_27
m_21 --> ext_28
m_21 --> m_24
m_21 <--> m_18
m_21 <--> m_10
m_21 --> ext_29
m_21 <--> m_9
m_21 <--> m_15
m_21 --> ext_30
m_21 --> ext_31
m_22 --> m_22
m_22 --> ext_32
m_23 --> ext_33
m_23 --> ext_34
m_23 --> ext_35
m_23 --> ext_14
m_24 --> ext_23
@enduml
```

PlantUML sources: [light theme](LvcSemanticOverlayTask_decomposition_light.puml) · [dark theme](LvcSemanticOverlayTask_decomposition_dark.puml)

---

## Fields

- `OVERLAY_BUILD_BUDGET_NANOS` (`long`)  -  Static per-tick budget of `6_000_000L` nanoseconds (6 ms) passed to `LvcChunkedTaskBase`; well under the base default of 25 ms, keeping each tick's overlay work short for a task whose steps mutate Litematica placement/verifier state.
- `repositoryDirectory` (`Path`)  -  Repository root supplied by the caller and stored unchanged; every collaborator call receives it as-is, and only `isForRepository` normalises it.
- `projectName` (`String`)  -  Caller-supplied name, null-checked in the canonical constructor and never read afterwards; the overlay's name is derived from `manifest.name()` and the commit instead.
- `clientLevel` (`@Nullable ClientLevel`)  -  Client level used to resolve the loot-preview world and to start the schematic verifier; `null` disables both.
- `completionListener` (`@Nullable ICompletionListener`)  -  Forwarded to Litematica's verifier so its completion is reported to the GUI; may be null.
- `startVerifier` (`boolean`)  -  Whether the schematic verifier is started as soon as the placement is added.
- `forceRebuild` (`boolean`)  -  When true the up-to-date cache shortcut is skipped and the schematic is rebuilt from chunk objects; the revision constructor always sets it to true.
- `requestedRevision` (`@Nullable LvcTrackingOverlayRevision`)  -  Revision whose content the overlay must show when switching views; `null` means "load the project's own overlay".
- `revisionTarget` (`@Nullable LvcTrackingOverlayRevisionTarget`)  -  Resolved head/source commit pair for `requestedRevision`; non-null exactly when a revision was requested, assigned in `init()`.
- `manifest` (`@Nullable LvcManifest`)  -  Manifest read from the working tree or from a commit tree in `init()`; later phases take the site and project name from it.
- `placementState` (`@Nullable LvcSitePlacement`)  -  Dimension and origin used to place the schematic, resolved from the active tracking placement, the cached origin, or the player position.
- `siteId` (`@Nullable String`)  -  Site loaded into the schematic, chosen by `LvcSemanticRepository.defaultSiteId(manifest)` (`"main"` when present, else the first site).
- `overlayName` (`@Nullable String`)  -  Name applied to the placement and to the schematic metadata; commit-qualified by `LvcTrackingOverlayService` for a normal load and by `LvcTrackingOverlayRevisionResolver.displayName` for a revision view.
- `lootPreviewWorld` (`@Nullable ServerLevel`)  -  Server level used to materialise container loot tables while chunks are built; null when no client level exists or it is in another dimension.
- `buildSession` (`@Nullable LvcSemanticSchematicBuilder.BuildSession`)  -  Incremental builder advanced one chunk per `Phase.BUILD` step; null on the cache-load path and for the air schematic.
- `overlay` (`@Nullable LvcTrackingOverlay`)  -  Placement, verifier and verifier-started flag produced by the last phase; `result()` requires it to be set.
- `cachedSchematic` (`@Nullable LitematicaSchematic`)  -  Schematic that is ready to place: the air schematic built in `init()`, a reloaded existing cache file, or the reloaded file just written.
- `cacheFile` (`@Nullable Path`)  -  Cache file written in `Phase.WRITE_CACHE`, a generated `.git/lvc-cache/tracking-overlay-<commit>-<uuid>.litematic` path returned by the overlay service.
- `git` (`@Nullable Git`)  -  JGit handle opened lazily by `readCommittedManifest` and closed by `stop()`; null until a commit-backed read happens.
- `revWalk` (`@Nullable RevWalk`)  -  Walk used to parse `sourceCommit`; created together with the commit read and closed by `stop()`.
- `sourceCommit` (`@Nullable RevCommit`)  -  Commit whose tree supplies `lvc.json` and chunk objects when `committedHeadSource` is true.
- `committedHeadSource` (`boolean`)  -  True when the manifest and objects must be read from a commit tree instead of the working tree: always for a revision view, otherwise only when the repository is dirty and has a `HEAD`.
- `yieldAfterStep` (`boolean`)  -  Reset at the start of each `step()` and set when that step changed GUI/Litematica state; it makes `shouldContinueWithinTick()` return false so the tick ends after the step.
- `phase` (`Phase`)  -  Current phase of the state machine, initialised to `Phase.BUILD`; each `step()` acts on it and may advance it.

---

## LvcSemanticOverlayTask (Constructor)

### Signature
```java
public LvcSemanticOverlayTask(LvcOperationHandle handle, Path repositoryDirectory, String projectName,
                                  @Nullable ClientLevel clientLevel, @Nullable ICompletionListener completionListener,
                                  boolean startVerifier,
                                  LvcTaskCallbacks<LvcTrackingOverlay> callbacks)
```

### Description
Convenience constructor for a normal project overlay load: it delegates to the canonical constructor with `forceRebuild` false and no requested revision, so `init()` may reuse the current cache when the working tree is clean. No in-tree caller uses this shortest overload at this revision; the GUI passes an explicit cache-reuse decision through the `forceRebuild` overload instead.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation lease acquired by the caller from `LvcTaskRegistry`; non-null, enforced by `LvcTaskBase`. |
| `repositoryDirectory` | `Path` | LVC repository root; non-null, enforced with `Objects.requireNonNull`. |
| `projectName` | `String` | Project name from the GUI; non-null, stored but not used for the overlay name. |
| `clientLevel` | `@Nullable ClientLevel` | Level used for loot previews and verifier start; may be null. |
| `completionListener` | `@Nullable ICompletionListener` | Verifier completion callback; may be null. |
| `startVerifier` | `boolean` | Start the schematic verifier after the placement is added. |
| `callbacks` | `LvcTaskCallbacks<LvcTrackingOverlay>` | Success, failure and aborted callbacks, delivered on the client thread when the task stops. |

### Returns
`LvcSemanticOverlayTask` instance that has not run `init()` yet.

---

## LvcSemanticOverlayTask (Constructor, forceRebuild)

### Signature
```java
public LvcSemanticOverlayTask(LvcOperationHandle handle, Path repositoryDirectory, String projectName,
                                  @Nullable ClientLevel clientLevel, @Nullable ICompletionListener completionListener,
                                  boolean startVerifier, boolean forceRebuild,
                                  LvcTaskCallbacks<LvcTrackingOverlay> callbacks)
```

### Description
Delegates to the canonical constructor with the supplied `forceRebuild` and no requested revision. With `forceRebuild` true the schematic is rebuilt from chunk objects even when `LvcTrackingOverlayService.isSemanticTrackingCacheCurrent` would accept the existing cache file.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation lease; non-null. |
| `repositoryDirectory` | `Path` | LVC repository root; non-null. |
| `projectName` | `String` | Project name; non-null, not used for the overlay name. |
| `clientLevel` | `@Nullable ClientLevel` | Level for loot previews and verifier start; may be null. |
| `completionListener` | `@Nullable ICompletionListener` | Verifier completion callback; may be null. |
| `startVerifier` | `boolean` | Start the schematic verifier after placement. |
| `forceRebuild` | `boolean` | Ignore a current cache and rebuild the schematic from objects. |
| `callbacks` | `LvcTaskCallbacks<LvcTrackingOverlay>` | Success, failure and aborted callbacks. |

### Returns
`LvcSemanticOverlayTask` instance that has not run `init()` yet.

---

## LvcSemanticOverlayTask (Constructor, requestedRevision)

### Signature
```java
public LvcSemanticOverlayTask(LvcOperationHandle handle, Path repositoryDirectory, String projectName,
                                  @Nullable ClientLevel clientLevel, @Nullable ICompletionListener completionListener,
                                  boolean startVerifier, LvcTrackingOverlayRevision requestedRevision,
                                  LvcTaskCallbacks<LvcTrackingOverlay> callbacks)
```

### Description
Delegates with `forceRebuild` true and the supplied revision, so the schematic is always rebuilt from that revision's commit (or produced as an air schematic when the parent of a root commit is requested). Used by `GuiLvcChangeViewer` to switch the overlay between the `HEAD` and parent views; a null revision is rejected by the delegate.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation lease; non-null. |
| `repositoryDirectory` | `Path` | LVC repository root; non-null. |
| `projectName` | `String` | Project name; non-null, not used for the overlay name. |
| `clientLevel` | `@Nullable ClientLevel` | Level for loot previews and verifier start; may be null. |
| `completionListener` | `@Nullable ICompletionListener` | Verifier completion callback; may be null. |
| `startVerifier` | `boolean` | Start the schematic verifier for the switched overlay. |
| `requestedRevision` | `LvcTrackingOverlayRevision` | `LvcTrackingOverlayRevision.CURRENT` or `LvcTrackingOverlayRevision.PARENT`; non-null. |
| `callbacks` | `LvcTaskCallbacks<LvcTrackingOverlay>` | Success, failure and aborted callbacks. |

### Returns
`LvcSemanticOverlayTask` instance that has not run `init()` yet.

---

## LvcSemanticOverlayTask (Constructor, forceRebuild, requestedRevision)

### Signature
```java
private LvcSemanticOverlayTask(LvcOperationHandle handle, Path repositoryDirectory, String projectName,
                                   @Nullable ClientLevel clientLevel, @Nullable ICompletionListener completionListener,
                                   boolean startVerifier, boolean forceRebuild,
                                   @Nullable LvcTrackingOverlayRevision requestedRevision,
                                   LvcTaskCallbacks<LvcTrackingOverlay> callbacks)
```

### Description
Canonical constructor shared by the three public overloads. It registers the task with `LvcChunkedTaskBase` under the display name `"LVC Load Overlay"`, with `releaseLockOnSuccess` true and `OVERLAY_BUILD_BUDGET_NANOS`, then null-checks `repositoryDirectory` and `projectName` and stores the remaining parameters. Every phase-dependent field (`manifest`, `placementState`, `siteId`, `overlayName`, `buildSession`, `cachedSchematic`, `overlay`) stays null until `init()` sets it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation lease; non-null, enforced by `LvcTaskBase`. |
| `repositoryDirectory` | `Path` | LVC repository root; non-null. |
| `projectName` | `String` | Project name; non-null. |
| `clientLevel` | `@Nullable ClientLevel` | Level for loot previews and verifier start; may be null. |
| `completionListener` | `@Nullable ICompletionListener` | Verifier completion callback; may be null. |
| `startVerifier` | `boolean` | Start the schematic verifier after placement. |
| `forceRebuild` | `boolean` | Ignore a current cache and rebuild the schematic. |
| `requestedRevision` | `@Nullable LvcTrackingOverlayRevision` | Revision view to build, or null for a normal load. |
| `callbacks` | `LvcTaskCallbacks<LvcTrackingOverlay>` | Success, failure and aborted callbacks; non-null, enforced by `LvcTaskBase`. |

### Returns
`LvcSemanticOverlayTask` instance that has not run `init()` yet.

---

## isForRepository

### Signature
```java
public boolean isForRepository(Path repositoryDirectory)
```

### Description
Compares `repositoryDirectory.toAbsolutePath().normalize()` of the stored field and the argument, so equivalent paths written differently still match. There is no caller in the current source tree, so it is only a public repository-matching helper; a null argument fails in `Objects.requireNonNull`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root to compare against this task's directory; non-null. |

### Returns
`true` when this task targets the given repository.

---

## init

### Signature
```java
public void init()
```

### Description
Resolves the data source first: a requested revision is resolved through `LvcTrackingOverlayRevisionResolver` and its commit manifest read (with `committedHeadSource` forced true), while a normal load reads the `HEAD` commit manifest when the working tree is dirty and falls back to `LvcSemanticRepository.readManifest` when it is clean. It then picks the default site, resolves the placement, display name and loot-preview world, and selects the entry phase: air schematic to `Phase.WRITE_CACHE`, accepted cache to `Phase.LOAD_CACHE`, otherwise a new `LvcSemanticSchematicBuilder.BuildSession` in `Phase.BUILD`. Any exception is routed to `fail(...)`, which marks the task finished and reports the error through the failure callback when the task stops.

### Parameters
None.

### Returns
`void`

---

## step

### Signature
```java
protected boolean step() throws Exception
```

### Description
Runs one unit of work for the current phase: `Phase.LOAD_CACHE` removes the live overlay and reloads the cached schematic file, `Phase.BUILD` processes exactly one chunk of the build session, `Phase.WRITE_CACHE` writes the schematic to a new cache file, `Phase.RELOAD_CACHE` reloads that file through Litematica, and `Phase.ADD_OVERLAY` creates the placement and verifier and returns `true`. Each call resets `yieldAfterStep` and sets it again for the steps that touched Litematica or GUI state so the tick ends there. `validateRevisionHead()` runs before the write, reload and add steps of a revision view and throws `IOException` when `HEAD` moved; any exception propagates to the base class, which fails the task.

### Parameters
None.

### Returns
`true` once the overlay exists and the task is complete; `false` while more steps are needed.

---

## shouldContinueWithinTick

### Signature
```java
protected boolean shouldContinueWithinTick()
```

### Description
Returns `!this.yieldAfterStep`, telling the base `execute` loop whether another `step()` may run in the same tick. The loop still stops when the deadline computed from `OVERLAY_BUILD_BUDGET_NANOS` has passed.

### Parameters
None.

### Returns
`true` when the next step may run in this tick.

---

## result

### Signature
```java
protected LvcTrackingOverlay result()
```

### Description
Returns the overlay installed by `Phase.ADD_OVERLAY`; `Objects.requireNonNull(this.overlay, "overlay")` throws `NullPointerException` if the task completes without ever reaching that phase.

### Parameters
None.

### Returns
`LvcTrackingOverlay`  -  the placement, its verifier and whether the verifier was started.

---

## stop

### Signature
```java
public void stop()
```

### Description
Calls `super.stop()`, which arranges delivery of the success, failure or aborted callback on the client thread, releases the operation handle and removes the InfoHud renderer, and then, in a `finally`, closes `revWalk` and `git` when they were opened. The JGit handles are closed even if `super.stop()` throws, so they never outlive the task.

### Parameters
None.

### Returns
`void`

---

## updateProgressHud

### Signature
```java
protected void updateProgressHud()
```

### Description
Clears and repopulates the inherited `infoHudLines` with a white bold header line for `getDisplayName()`, the translated `gitmatica.gui.label.lvc_project.task_phase` line carrying `phase.label`, and, while `Phase.BUILD` has a session, the translated `gitmatica.gui.label.lvc_project.task_chunks` line with processed and total chunk counts.

### Parameters
None.

### Returns
`void`

---

## requireBuildSession

### Signature
```java
private LvcSemanticSchematicBuilder.BuildSession requireBuildSession()
```

### Description
NonNull guard that returns the incremental build session or throws `NullPointerException` with message `buildSession`. `Phase.BUILD` uses it so a missing session fails the task instead of silently completing.

### Parameters
None.

### Returns
`LvcSemanticSchematicBuilder.BuildSession`  -  the session created by `init()`.

---

## requireManifest

### Signature
```java
private LvcManifest requireManifest()
```

### Description
NonNull guard returning `manifest`, used by the cache fallback that restarts a build. It throws `NullPointerException` with message `manifest` when `init()` never stored one.

### Parameters
None.

### Returns
`LvcManifest`  -  the manifest read for this overlay.

---

## requirePlacementState

### Signature
```java
private LvcSitePlacement requirePlacementState()
```

### Description
NonNull guard returning `placementState`; the cache fallback that restarts a build and the placement step both need the resolved origin. A missing value throws `NullPointerException` with message `placementState`.

### Parameters
None.

### Returns
`LvcSitePlacement`  -  dimension and origin of the overlay.

---

## requireCachedSchematic

### Signature
```java
private LitematicaSchematic requireCachedSchematic()
```

### Description
NonNull guard returning the schematic that is ready to place; used by the air path in `Phase.WRITE_CACHE` and by `Phase.ADD_OVERLAY`. Missing state throws `NullPointerException` with message `cachedSchematic`.

### Parameters
None.

### Returns
`LitematicaSchematic`  -  the schematic to write or add.

---

## requireCacheFile

### Signature
```java
private Path requireCacheFile()
```

### Description
NonNull guard returning the cache file written one phase earlier; `Phase.RELOAD_CACHE` cannot run without it. A missing value throws `NullPointerException` with message `cacheFile`.

### Parameters
None.

### Returns
`Path`  -  the generated cache file written in `Phase.WRITE_CACHE`.

---

## requireSiteId

### Signature
```java
private String requireSiteId()
```

### Description
NonNull guard returning the selected site id, used by the build fallback and by the placement step. An absent value throws `NullPointerException` with message `siteId`.

### Parameters
None.

### Returns
`String`  -  the manifest site id loaded into the schematic.

---

## requireOverlayName

### Signature
```java
private String requireOverlayName()
```

### Description
NonNull guard returning the placement and schematic name stamped onto the metadata in the cache-load, cache-write, reload and placement phases. An absent value throws `NullPointerException` with message `overlayName`.

### Parameters
None.

### Returns
`String`  -  commit-qualified overlay name.

---

## shouldUseCommittedHeadSource

### Signature
```java
private boolean shouldUseCommittedHeadSource() throws Exception
```

### Description
Returns `LvcGitBranchOps.hasUncommittedChanges(repositoryDirectory) && LvcRepository.resolveHead(repositoryDirectory) != null`: the committed `HEAD` is used as the source only when local edits exist and there is a commit to read, so the overlay shows committed content rather than a dirty working tree. Each call opens the repository, and JGit or I/O failures propagate to `init()`'s catch block.

### Parameters
None.

### Returns
`true` when `init()` must read the manifest and objects from the `HEAD` commit.

---

## readCommittedManifest

### Signature
```java
private LvcManifest readCommittedManifest(String commitId) throws Exception
```

### Description
Opens `Git` on first use, creates a `RevWalk`, resolves `commitId` with `LvcGitTreeReader.resolveCommit` (accepting `HEAD`, full or abbreviated ids) and stores the commit in `sourceCommit`. It then reads `lvc.json` and the site hash indexes from that commit's tree with `LvcSemanticRepository.readCommitManifest`; a blank or unknown id, or a commit without `lvc.json`, raises `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Commit reference such as `"HEAD"`, a full SHA-1, or another expression accepted by `Repository.resolve`; non-null and non-blank. |

### Returns
`LvcManifest`  -  the manifest decoded from the commit's `lvc.json`.

---

## requireRevisionTarget

### Signature
```java
private LvcTrackingOverlayRevisionTarget requireRevisionTarget()
```

### Description
NonNull guard returning the resolved revision target; `Phase.ADD_OVERLAY` uses it to compute the commit recorded in the overlay descriptor. A missing target throws `NullPointerException` with message `revisionTarget`.

### Parameters
None.

### Returns
`LvcTrackingOverlayRevisionTarget`  -  head and source commit ids plus the air-schematic flag.

---

## overlaySourceDescription

### Signature
```java
private String overlaySourceDescription()
```

### Description
Produces the source label logged by `init()`: `parent-air`, `current-commit` or `parent-commit` for a revision view (chosen by `airSchematic()` and whether `requestedRevision` is `CURRENT`), and `committed-head` or `working-tree` otherwise. It affects only the diagnostic line.

### Parameters
None.

### Returns
`String`  -  one of the five fixed source labels.

---

## validateRevisionHead

### Signature
```java
private void validateRevisionHead() throws IOException
```

### Description
No-op unless a revision was requested. Otherwise it re-resolves `HEAD` and throws `IOException("The project commit changed while switching the diff overlay")` when `HEAD` is unborn or its name differs from `revisionTarget.headCommitId()`, aborting the switch before the cache write, the reload or the placement when another commit landed mid-task.

### Parameters
None.

### Returns
`void`

---

## readSourceObject

### Signature
```java
private byte[] readSourceObject(String objectId) throws java.io.IOException
```

### Description
`LvcSemanticSchematicBuilder.ChunkObjectReader` implementation handed to the schematic builder. With `committedHeadSource` false it reads the object from the working-tree store via `LvcChunkStore.readObject`; otherwise it reads `LvcChunkStore.objectRepositoryPath(objectId)` from `sourceCommit`'s tree and throws `IOException("Commit <id> is missing LVC object: <objectId>")` when the blob is absent. On the commit-backed path `git` must already be open, or `requireRepository()` raises `IllegalStateException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `objectId` | `String` | Manifest hash reference in `sha256:<hex>` form; maps to `objects/sha256/<xx>/<hex>.lvcchunk`. |

### Returns
`byte[]`  -  the raw chunk object bytes, non-null on success.

---

## elapsedMillis

### Signature
```java
private static long elapsedMillis(long startedNanos)
```

### Description
Converts a `Util.getNanos()` start value into whole milliseconds for the phase timing diagnostics. It reads the monotonic nano clock, so wall-clock changes cannot make the reported duration negative.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `startedNanos` | `long` | Value returned by `Util.getNanos()` before the measured step. |

### Returns
`long`  -  elapsed milliseconds.

---

## requireRepository

### Signature
```java
private Repository requireRepository()
```

### Description
Returns `git.getRepository()` for commit-tree reads. When no commit-backed manifest read has opened the repository it throws `IllegalStateException("LVC overlay task has no open Git repository")`.

### Parameters
None.

### Returns
`Repository`  -  the open JGit repository owned by this task.

---

## requireSourceCommit

### Signature
```java
private RevCommit requireSourceCommit()
```

### Description
NonNull guard returning `sourceCommit`, called by commit-backed object reads after `git` has been opened. A missing commit throws `NullPointerException` with message `sourceCommit`.

### Parameters
None.

### Returns
`RevCommit`  -  the commit whose tree is being read.

---

## Phase (enum)

### Signature
```java
private enum Phase
```

### Description
Nested pipeline states with the HUD labels `LOAD_CACHE("load cache")`, `BUILD("build overlay")`, `WRITE_CACHE("write cache")`, `RELOAD_CACHE("reload cache")`, `ADD_OVERLAY("add overlay")` and `DONE("done")`. The private constructor stores the label that `updateProgressHud()` translates into `gitmatica.gui.label.lvc_project.task_phase`; `DONE` is terminal, because `step()` returns `true` from it.

### Parameters
None.

### Returns
`Phase`  -  the nested enum type; instances are the six constants.

---

## See Also

- **Software Detailed Design:** [LvcSemanticOverlayTask_SDD.md](./LvcSemanticOverlayTask_SDD.md)
