# Gitmatica Architecture Overview
Gitmatica is a client-only Fabric mod for Minecraft 26.2 (mod id `gitmatica`, version `0.1.0-alpha.1`) that adds Git-backed version control to Litematica builds. It depends on Litematica
0.28.8 and MaLiLib 0.29.6, integrates through mixins rather than replacing either mod, and stores every project as a real Git repository under the Minecraft game directory. A project tracks
Litematica selections as semantic 16x16x16 chunk data; each saved version is a Git commit holding a manifest, per-site hash indexes and content-addressed chunk objects. World access is
direct (singleplayer or integrated server), through a Servux server, or through commands as a lossy fallback.

This document is the system-wide map for a developer who has just cloned the repository: which packages exist, how a button press becomes a tick-scheduled task, what lands on disk, and where
Litematica is extended. It omits per-member detail; every type named here has an API doc and an SDD under `main/java/me/arnavpmr/lvc/`. The source under `main/src/main/java/me/arnavpmr/lvc/`
is the only authority and this document follows it where older docs disagree.

## 1. System at a glance
- **Bootstrap / integration** - [`Gitmatica`](main/java/me/arnavpmr/lvc/Gitmatica.md),
  [`GitmaticaInitialization`](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaInitialization.md), world-load hooks, HUD and mixin audit.
- **GUI and workflows** - `gui`/`gui.widgets` screens and widgets, `GuiLvcProjectController`, the `Lvc*Workflow` helpers.
- **Task engines** - `LvcTaskBase`/`LvcChunkedTaskBase`, the `LvcSemantic*Task` engines, registry and scheduling.
- **Semantic layer** - [`LvcSemanticProjectOperations`](main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectOperations.md), publish-commit bridge, schematic builder, world applier.
- **Capture / world** - [`LvcWorldBackend`](main/java/me/arnavpmr/lvc/world/LvcWorldBackend.md) selects a [`LvcWorldReader`](main/java/me/arnavpmr/lvc/capture/LvcWorldReader.md);
  [`LvcCaptureSession`](main/java/me/arnavpmr/lvc/capture/LvcCaptureSession.md) produces chunk content.
- **Storage** - [`LvcSemanticRepository`](main/java/me/arnavpmr/lvc/storage/LvcSemanticRepository.md), codecs, object store and staging store; owns the layout in section 5.
- **Git** - [`LvcRepository`](main/java/me/arnavpmr/lvc/storage/LvcRepository.md) commits; branch/history/undo/remote helpers plus the merge pair.
- **Overlay** - [`LvcTrackingOverlayService`](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayService.md) renders a commit as a Litematica placement.
- **Model** - [`LvcManifest`](main/java/me/arnavpmr/lvc/model/LvcManifest.md), [`LvcChunk`](main/java/me/arnavpmr/lvc/model/LvcChunk.md),
  [`LvcContentFormat`](main/java/me/arnavpmr/lvc/model/LvcContentFormat.md); shared by every layer.

```plantuml
@startuml
top to bottom direction
skinparam componentStyle rectangle

package "bootstrap / integration" { [Gitmatica] [GitmaticaInitialization] [WorldLoadListener] }
package "gui / workflows" { [Screens and dialogs] [GuiLvcProjectController] [Lvc*Workflow helpers] }
package "task engines" { [LvcTaskRegistry] [LvcChunkedTaskBase] [Semantic task engines] [LvcOperationJournal] }
package "semantic" { [LvcSemanticProjectOperations] [LvcSemanticSchematicBuilder] [LvcSemanticWorldApplier] }
package "capture / world" { [LvcWorldBackend] [LvcWorldReader implementations] [LvcCaptureSession] }
package "storage" { [LvcSemanticRepository] [LvcChunkStore and codecs] [LvcChunkStagingStore] }
package "git" { [LvcRepository] [LvcGit*Ops] [LvcSemanticMergeEngine] }
package "model" { [LvcManifest] [LvcChunk] }
package "mixins" { [Litematica hooks] }

[Gitmatica] --> [GitmaticaInitialization]
[GitmaticaInitialization] --> [Screens and dialogs]
[GitmaticaInitialization] --> [WorldLoadListener]
[WorldLoadListener] --> [LvcTaskRegistry]
[Screens and dialogs] --> [GuiLvcProjectController]
[GuiLvcProjectController] --> [Lvc*Workflow helpers]
[Lvc*Workflow helpers] --> [LvcTaskRegistry]
[Lvc*Workflow helpers] --> [Semantic task engines]
[Semantic task engines] --> [LvcOperationJournal]
[Semantic task engines] --> [LvcSemanticProjectOperations]
[Semantic task engines] --> [LvcSemanticWorldApplier]
[Semantic task engines] --> [LvcCaptureSession]
[LvcSemanticProjectOperations] --> [LvcSemanticRepository]
[LvcSemanticSchematicBuilder] --> [LvcChunkStore and codecs]
[LvcSemanticRepository] --> [LvcChunkStore and codecs]
[LvcSemanticRepository] --> [LvcChunkStagingStore]
[LvcSemanticRepository] --> [LvcRepository]
[LvcChunkStore and codecs] --> [LvcChunk]
[LvcCaptureSession] --> [LvcWorldReader implementations]
[LvcRepository] --> [LvcGit*Ops]
[LvcGit*Ops] --> [LvcSemanticMergeEngine]
[Litematica hooks] --> [Screens and dialogs]
[Litematica hooks] --> [LvcSemanticSchematicBuilder]
@enduml
```

## 2. Package map
| Package | Responsibility | Key classes |
|---------|----------------|-------------|
| `me.arnavpmr.lvc` | Fabric entry point, diagnostics, player identity, error mapping. | [`Gitmatica`](main/java/me/arnavpmr/lvc/Gitmatica.md), [`LvcFriendlyErrors`](main/java/me/arnavpmr/lvc/LvcFriendlyErrors.md) |
| `config` | Config options, hotkeys, input handler, key callbacks. | [`LvcConfigs`](main/java/me/arnavpmr/lvc/config/LvcConfigs.md), [`LvcHotkeys`](main/java/me/arnavpmr/lvc/config/LvcHotkeys.md) |
| `model` | Immutable manifest, site, region, chunk, coordinate and placement records. | [`LvcManifest`](main/java/me/arnavpmr/lvc/model/LvcManifest.md), [`LvcChunk`](main/java/me/arnavpmr/lvc/model/LvcChunk.md), [`LvcContentFormat`](main/java/me/arnavpmr/lvc/model/LvcContentFormat.md) |
| `project` | Project paths and name validation, catalog, saved positions, selection persistence. | [`LvcProjectPaths`](main/java/me/arnavpmr/lvc/project/LvcProjectPaths.md), [`LvcProjectCatalog`](main/java/me/arnavpmr/lvc/project/LvcProjectCatalog.md) |
| `capture` | World reading for direct, Servux and command backends, chunk planning, incremental capture. | [`LvcWorldReader`](main/java/me/arnavpmr/lvc/capture/LvcWorldReader.md), [`LvcCaptureSession`](main/java/me/arnavpmr/lvc/capture/LvcCaptureSession.md) |
| `world` | Backend detection and capture/restore/authoritative level resolvers. | [`LvcWorldBackend`](main/java/me/arnavpmr/lvc/world/LvcWorldBackend.md), [`LvcWorldAccess`](main/java/me/arnavpmr/lvc/world/LvcWorldAccess.md) |
| `storage` | Manifest/hash-index/chunk codecs, object store, staging, semantic commit layer. | [`LvcSemanticRepository`](main/java/me/arnavpmr/lvc/storage/LvcSemanticRepository.md), [`LvcRepository`](main/java/me/arnavpmr/lvc/storage/LvcRepository.md), [`LvcChunkStore`](main/java/me/arnavpmr/lvc/storage/LvcChunkStore.md), [`LvcChunkCodec`](main/java/me/arnavpmr/lvc/storage/LvcChunkCodec.md), [`LvcHashIndexCodec`](main/java/me/arnavpmr/lvc/storage/LvcHashIndexCodec.md), [`LvcChunkStagingStore`](main/java/me/arnavpmr/lvc/storage/LvcChunkStagingStore.md) |
| `git` | JGit branches, history, remotes, undo, tree reads and the three-way semantic merge. | [`LvcGitBranchOps`](main/java/me/arnavpmr/lvc/git/LvcGitBranchOps.md), [`LvcGitHistoryOps`](main/java/me/arnavpmr/lvc/git/LvcGitHistoryOps.md), [`LvcBranchMergeOps`](main/java/me/arnavpmr/lvc/git/LvcBranchMergeOps.md), [`LvcSemanticMergeEngine`](main/java/me/arnavpmr/lvc/git/LvcSemanticMergeEngine.md) |
| `semantic` | Project facade, publish-commit bridge, schematic builder, world applier, scan results, editor. | [`LvcSemanticProjectOperations`](main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectOperations.md), [`LvcSemanticSchematicBuilder`](main/java/me/arnavpmr/lvc/semantic/LvcSemanticSchematicBuilder.md), [`LvcSemanticWorldApplier`](main/java/me/arnavpmr/lvc/semantic/LvcSemanticWorldApplier.md) |
| `task` | Task bases, registry, scheduling, epoch, journal, refresh marker. | [`LvcTaskRegistry`](main/java/me/arnavpmr/lvc/task/LvcTaskRegistry.md), [`LvcTaskScheduling`](main/java/me/arnavpmr/lvc/task/LvcTaskScheduling.md), [`LvcTaskBase`](main/java/me/arnavpmr/lvc/task/LvcTaskBase.md), [`LvcChunkedTaskBase`](main/java/me/arnavpmr/lvc/task/LvcChunkedTaskBase.md), [`LvcOperationJournal`](main/java/me/arnavpmr/lvc/task/LvcOperationJournal.md), [`LvcRefreshMarker`](main/java/me/arnavpmr/lvc/task/LvcRefreshMarker.md) |
| `task` engines | One engine per operation: create, save, overlay, checkout, clear, discard, export, remote, scan, restore. | [`LvcSemanticInitProjectTask`](main/java/me/arnavpmr/lvc/task/LvcSemanticInitProjectTask.md), [`LvcSemanticCommitTask`](main/java/me/arnavpmr/lvc/task/LvcSemanticCommitTask.md), [`LvcSemanticOverlayTask`](main/java/me/arnavpmr/lvc/task/LvcSemanticOverlayTask.md), [`LvcSemanticCheckoutTask`](main/java/me/arnavpmr/lvc/task/LvcSemanticCheckoutTask.md), [`LvcSemanticClearTask`](main/java/me/arnavpmr/lvc/task/LvcSemanticClearTask.md), [`LvcSemanticDiscardTask`](main/java/me/arnavpmr/lvc/task/LvcSemanticDiscardTask.md), [`LvcSemanticExportTask`](main/java/me/arnavpmr/lvc/task/LvcSemanticExportTask.md), [`LvcSemanticScanTask`](main/java/me/arnavpmr/lvc/task/LvcSemanticScanTask.md), [`LvcSemanticRestoreEngine`](main/java/me/arnavpmr/lvc/task/LvcSemanticRestoreEngine.md), [`LvcRemoteServerApplyTask`](main/java/me/arnavpmr/lvc/task/LvcRemoteServerApplyTask.md) |
| `overlay` | Builds, caches, classifies and tears down the tracking placement. | [`LvcTrackingOverlayService`](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayService.md) |
| `gui` | Browser, manager, editor, change viewer, dialogs, controller, workflows. | [`GuiLvcProjectBrowser`](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectBrowser.md), [`GuiLvcProjectManager`](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectManager.md), [`GuiLvcProjectController`](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectController.md), [`GuiLvcProjectEditor`](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectEditor.md), [`GuiLvcChangeViewer`](main/java/me/arnavpmr/lvc/gui/GuiLvcChangeViewer.md) |
| `gui.widgets` | History list, repository browser, branch dropdown, block-pos editor, scrollbar, popup host. | `WidgetLvcCommitHistoryList`, `WidgetLvcProjectRepositoryBrowser`, `WidgetLvcBranchDropdown`, `WidgetLvcBlockPosEditor` |
| `diff` | Spatial grouping of block differences for the viewer and verifier overlays. | [`LvcVerifierDiffGroups`](main/java/me/arnavpmr/lvc/diff/LvcVerifierDiffGroups.md) |
| `util` | Entity NBT, loot-table preview, litematic export files, GUI text fields. | [`LvcLitematicExportFiles`](main/java/me/arnavpmr/lvc/util/LvcLitematicExportFiles.md) |
| `integration.litematica` | MaLiLib registration, world-load lifecycle, HUD, mixin audit, verifier/placement contracts. | [`GitmaticaInitialization`](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaInitialization.md), [`GitmaticaWorldLoadListener`](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaWorldLoadListener.md), [`GitmaticaMixinAudit`](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaMixinAudit.md), [`GitmaticaTaskSchedulers`](main/java/me/arnavpmr/lvc/integration/litematica/task/GitmaticaTaskSchedulers.md) |
| `integration.modmenu` | ModMenu entrypoint that defers creating the config screen. | [`GitmaticaModMenuIntegration`](main/java/me/arnavpmr/lvc/integration/modmenu/GitmaticaModMenuIntegration.md) |
| `mixin` | Hooks for GUI rows, render colours, verifier state, inventory preview, placement daemon, schedulers. | [`MixinGuiMainMenu`](main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiMainMenu.md), [`MixinTaskScheduler`](main/java/me/arnavpmr/lvc/mixin/task/MixinTaskScheduler.md); table in section 7 |

## 3. Runtime flows
### 3.1 Create a project
1. `MixinGuiSchematicSaveBase` adds a Create Project button to Litematica's save screen; it calls
   [`LvcCreateProjectAction`](main/java/me/arnavpmr/lvc/gui/LvcCreateProjectAction.md)`.promptFromSaveGui`, which validates player, world and selection and opens a name dialog validated by
   `LvcProjectPaths.repositoryDirectory`.
2. `createFromSaveGui` takes the `"LVC Create Project"` lease, builds a `LvcPlayerIdentity`, resolves the capture world and schedules `LvcSemanticInitProjectTask`.
3. `init()` creates `<game dir>/gitmatica-projects/<name>`, removes leftovers of an interrupted `INIT`, resolves the backend, converts the selection into the `main` site, opens staging and
   writes the `INIT` journal in phase `capture`.
4. `step()` runs `CAPTURE` (one chunk), `PUBLISH` (one object) and `COMMIT`; `LvcSemanticRepository.initProjectFromCapture` writes `lvc.json`, the hash index and `objects/` and creates the
   `Created Project` commit.
5. `result()` removes staging and journal, seeds the overlay origin, and the GUI opens the project manager.

### 3.2 Save a version (commit)
1. `SAVE_VERSION` runs `promptCommitMessage` (detached-HEAD check), opens `GuiLvcCommitMessageDialog`, and calls
   [`LvcVersionWorkflow`](main/java/me/arnavpmr/lvc/gui/LvcVersionWorkflow.md)`.commitStoredSelectionWithCurrentSelectionFallback`.
2. The workflow takes the `"LVC Save Version"` lease and schedules [`LvcSemanticCommitTask`](main/java/me/arnavpmr/lvc/task/LvcSemanticCommitTask.md) in `Mode.SAVE_VERSION`.
3. `init()` resolves the active project (`lvc.json`, placement, region), validates the dimension, plans a `LvcSiteWorkPlan` and opens an `LvcCaptureSession` writing full hashes to staging;
   an unreadable tracked chunk is fatal.
4. `step()` captures one chunk per call (waiting for Servux columns when needed), publishes staged objects, then `commitSiteFromCapture` writes the manifest and `indexes/<site>.lvcidx`,
   prunes unreferenced objects and commits `lvc.json`, `indexes/` and `objects/`. A no-change save is detected by `saveVersionHasNoCommitChanges`.
5. The GUI refreshes history and rebuilds the overlay.

### 3.3 Load a version as an overlay
1. Shift-click `CHECKOUT_VERSION` or project open runs `softLoadSelectedCommit`: skip when already loaded, check the commit into the working tree with `LvcGitBranchOps`, re-attach HEAD when
   it is a branch tip, remove the overlay.
2. [`LvcSemanticOverlayTask`](main/java/me/arnavpmr/lvc/task/LvcSemanticOverlayTask.md) reads the `HEAD` manifest when the tree is dirty, the working-tree manifest when clean, or a revision;
   `init()` chooses a cache load, an air cache, or a `LvcSemanticSchematicBuilder.BuildSession`.
3. `step()` builds one chunk per tick, writes a `.litematic` cache under `.git/lvc-cache/`, reloads it through `SchematicHolder`, and registers the placement and verifier, yielding
   [`LvcTrackingOverlay`](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlay.md).
4. The callback focuses the overlay, clears the refresh marker and refreshes the screen.

### 3.4 Restore (checkout) a version
1. [`LvcCheckoutWorkflow`](main/java/me/arnavpmr/lvc/gui/LvcCheckoutWorkflow.md)`.promptCheckoutCommit` requires a client level, takes the `"LVC Checkout"` lease and rejects an already
   loaded target.
2. `DIRECT` schedules `LvcSemanticCheckoutTask.Preflight`, which resolves `HEAD`, the target commit, both manifests and the placement, then compares the server world against both commits one
   chunk key per tick.
3. `PreflightResult.hasUncommittedChanges()` (dirty tree or a block differing from the current commit) shows the unsaved-changes notice; differences from the target do not block.
4. After confirmation, `Apply` writes the `CHECKOUT` journal entry and moves Git on its first step, then drives
   [`LvcSemanticRestoreEngine`](main/java/me/arnavpmr/lvc/task/LvcSemanticRestoreEngine.md) through scan, block rewrite, stored-entity and client-sync phases.
5. `result()` writes the refresh marker and deletes the journal; callbacks reload the overlay and report the region count.

### 3.5 Delete a version
1. [`LvcVersionDeleteWorkflow`](main/java/me/arnavpmr/lvc/gui/LvcVersionDeleteWorkflow.md)`.prompt` gates on pending recovery, active operation and `isLatestDeletableCommit` (branch tip, two
   commits, attached HEAD).
2. "Keep changes" calls `LvcGitUndoOps.undoLatestCommitKeepChanges`, a mixed reset to the parent that leaves the tree alone.
3. "Delete changes" takes the `"LVC Delete Version"` lease; `DIRECT` uses `prepareLatestCommitDelete` and an `Apply` with `resetTargetBranchToCommit = true` and journal `DELETE_VERSION`;
   remote worlds use [`LvcRemoteServerApplyTask`](main/java/me/arnavpmr/lvc/task/LvcRemoteServerApplyTask.md)`.deleteVersion` with `LvcGitUndoOps.latestCommitUndoTarget`.
4. Success deletes the journal, rebuilds the overlay and warns when the backend is lossy.

### 3.6 Merge a branch
1. [`LvcMergeWorkflow`](main/java/me/arnavpmr/lvc/gui/LvcMergeWorkflow.md)`.mergeBranch` rejects a blank branch, an active operation and a detached HEAD, takes the `"LVC Merge Branch"` lease
   and schedules `LvcSemanticScanTask` with `releaseLockOnSuccess = false`.
2. `handleMergePreflight` aborts on unknown chunks and refuses a dirty scan or repository; otherwise it calls `LvcBranchMergeOps.mergeBranch` with the player identity.
3. `mergeBranch` classifies the tips with `RevWalk.isMergedInto`: `UP_TO_DATE`, a hard reset for `FAST_FORWARD`, or `LvcSemanticMergeEngine.merge` over base/current/source manifests and
   chunks followed by a two-parent commit. `MERGE` journal entries bracket the reset and commit.
4. [`LvcMergeConflictException`](main/java/me/arnavpmr/lvc/git/LvcMergeConflictException.md) opens `GuiLvcMergeConflictDialog`; the retry passes a
   [`LvcBranchMergeConflictResolution`](main/java/me/arnavpmr/lvc/git/LvcBranchMergeConflictResolution.md).
5. `scheduleMergeRestore` schedules `LvcSemanticDiscardTask` for the merged commit with journal `MERGE` (or the remote merge variant).

### 3.7 Export a litematic
1. `exportSelectedCommit` takes the `"LVC Export"` lease and schedules [`LvcSemanticExportTask`](main/java/me/arnavpmr/lvc/task/LvcSemanticExportTask.md) on the client scheduler.
2. `init()` resolves the commit, reads its manifest and hash index from the tree, picks the default site, computes the output through
   [`LvcLitematicExportFiles`](main/java/me/arnavpmr/lvc/util/LvcLitematicExportFiles.md) and starts a build session over the commit's objects.
3. `step()` builds one chunk per tick, yields a tick, writes the schematic into the Litematica schematics directory and stores an `LvcExportResult`; the GUI reports the file name.

### 3.8 Remote apply on a Servux server
1. A non-`DIRECT` world routes to a `LvcRemoteServerApplyTask` factory (`checkout`, `discard`, `clear`, `deleteVersion`, `merge`), each wrapping one
   [`LvcRemoteApplyRequest`](main/java/me/arnavpmr/lvc/task/LvcRemoteApplyRequest.md) variant, queued on the client scheduler.
2. `validateRemoteApplyReady` requires a non-singleplayer level, `COMMANDS_GAMEMASTER` permission and a usable backend.
3. Phases: `REQUEST_SERVUX_DATA`, `BUILD` (or air for clear), `PREPARE_SERVUX_PAYLOAD`, `WRITE_JOURNAL` (journal plus Git move), `CLEAR_ENTITIES`, `CLEAR_FURNACE_XP`, `SEND_PASTE` (Servux
   slices or [`LvcSparseCommandPasteTask`](main/java/me/arnavpmr/lvc/task/LvcSparseCommandPasteTask.md)), `WAIT_COMMANDS`, `SYNC_CLIENT`, `FINISH` (refresh marker, journal delete).
4. A commands-only backend captures no block entities or entities, so the GUI warns that the apply was lossy.

## 4. Concurrency and the task model
Repository work runs on the client thread and on Litematica's two `TaskScheduler` instances; there is no background pool except the Servux payload encoding in remote apply.

- **Admission.** [`LvcTaskRegistry`](main/java/me/arnavpmr/lvc/task/LvcTaskRegistry.md) admits one foreground and one background operation. `tryAcquire`/`tryAcquireBackground` are
  `synchronized` check-and-create calls and fail while the other kind exists, during a world unload, or while any background entry exists; read-only inspection needs no handle.
- **Handles.** [`LvcOperationHandle`](main/java/me/arnavpmr/lvc/task/LvcOperationHandle.md) carries a UUID, name and normalized repository path. Ownership passes to the task or stays with
  the workflow; exactly one releases it, and a second release is a no-op.
- **Callbacks.** `LvcTaskBase` posts the single success/failure/abort callback through `Minecraft.getInstance().execute`, always on the client thread after release. The captured
  [`LvcTaskEpoch`](main/java/me/arnavpmr/lvc/task/LvcTaskEpoch.md) is re-checked in that runnable; a stale epoch drops it.
- **Scheduling.** [`LvcTaskScheduling`](main/java/me/arnavpmr/lvc/task/LvcTaskScheduling.md) picks the server scheduler for a `ServerLevel` and the client scheduler otherwise;
  `scheduleClient` always uses the client scheduler. Both queue at a one-tick interval, so `init()` runs at the end of the next pass.
- **Tick budget.** `LvcChunkedTaskBase.execute` loops `step()` until completion, the deadline, or `shouldContinueWithinTick()` returning false. Defaults are 25 ms, 50 ms for read-only work
  and 60 ms for direct paste; checkout and restore use a vanilla-tick-aware deadline.
- **Threads.** Steps, JGit calls, codec reads, world writes and filesystem work run inline on the calling thread (client thread for GUI reads and commits, scheduler thread for task phases).
  Integrated-server mutations go to the server scheduler; remote tasks stay on the client tick thread.
- **Tick freeze.** [`LvcTickFreezeScope`](main/java/me/arnavpmr/lvc/task/LvcTickFreezeScope.md) is used only by discard on an integrated server: it freezes the tick loop, clears block/fluid
  ticks and block events in the tracked regions, and restores the previous state on `close()`.
- **Journal and staging.** [`LvcOperationJournal`](main/java/me/arnavpmr/lvc/task/LvcOperationJournal.md) keeps one checksummed schema-3 entry per repository, written before the Git or world
  change, backed up three generations and deleted after completion. [`LvcChunkStagingStore`](main/java/me/arnavpmr/lvc/storage/LvcChunkStagingStore.md) stages captured objects under
  `.git/lvc-staging/<operationId>/` and publishes them only after a complete capture; failure deletes the directory.
- **Refresh marker.** `LvcRefreshMarker` records that the world no longer matches the overlay; the project screen probes it on load and the overlay reload deletes it.
- **Stale scans.** Unknown or unloaded tracked chunks abort read-only work. Verifier start chains `LvcSemanticScanTask`, `LvcClientServerStaleScanTask`, `LvcServerClientSyncPlanTask` and
  `LvcAuthoritativeClientSyncTask` so Litematica never verifies stale client chunks.

## 5. On-disk repository layout
Each project is an ordinary Git working tree. Three paths are versioned content; the rest is local bookkeeping under `.git` and is never committed.

| Path | Contents | Owned by |
|------|----------|----------|
| `gitmatica-projects/<name>/` | Repository root; projects are immediate children of this directory. | `LvcProjectPaths`, `LvcProjectCatalog` |
| `lvc.json` | Manifest: format `lvc-manifest-v1`, project name, sites with id, dimension, regions, `hash_index` path. | `LvcManifestJsonCodec`, `LvcManifest` |
| `indexes/<siteId>.lvcidx` | Hash index: format `lvchash-index-raw-v1`, magic `LVCIDR1`, one full and one tracked digest per chunk key. | `LvcHashIndexCodec` |
| `objects/sha256/<xx>/<hex>.lvcchunk` | Chunk object: 8-byte `LVCHR1` storage header plus `LVCHN3` hash content. | `LvcChunkStore`, `LvcChunkCodec` |
| `.git/` | Git objects and refs, LVC commit header `lvc-version`, `[lvc] historyBranch`, `[lvcBranchStart "<branch>"] commit`. | `LvcRepository`, `LvcGitBranchMetadata` |
| `.git/lvc-operation.json` | Operation journal, schema 3, checksummed, with `.bak`, `.bak2`, `.bak3` and `.tmp` siblings. | `LvcOperationJournal` |
| `.git/lvc-staging/<operationId>/` | Staged chunk objects for one operation; removed on success, failure or abort. | `LvcChunkStagingStore` |
| `.git/lvc-refresh-needed.json` | Refresh marker written by world-rewriting tasks. | `LvcRefreshMarker` |
| `.git/lvc-cache/` | Generated `tracking-overlay-*.litematic` files and `tracking-overlay.json`, the overlay descriptor. | `LvcTrackingOverlayService`, `LvcTrackingOverlayDescriptorStore` |

The full object id hashes block states, block entities and entities; the tracked id hashes normalized block states plus projected block-entity inventories and drops entities, so cosmetic
entity changes do not create a version. Pruning after a commit removes objects the new manifest no longer references from the working tree, while the blobs stay reachable from old commits.

## 6. GUI structure
- [`GuiLvcProjectBrowser`](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectBrowser.md) lists the catalog and offers open/delete; it works from the main menu without a loaded world.
- `GuiLvcProjectManager` owns the mutable view state (history, selection, branch list, detached-HEAD flag, tracking status) and delegates every action to its one `GuiLvcProjectController`.
- [`GuiLvcProjectEditor`](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectEditor.md) edits name, origin and sub-regions;
  [`GuiLvcChangeViewer`](main/java/me/arnavpmr/lvc/gui/GuiLvcChangeViewer.md) shows grouped differences and can load the parent revision.
- Dialogs: `GuiLvcCommitMessageDialog`, `GuiLvcMergeBranchDialog`, `GuiLvcMergeConflictDialog`, `GuiLvcDeleteVersionDialog`, `GuiLvcDeleteBranchDialog`, `GuiLvcRenameBranchDialog`,
  [`GuiLvcRecoveryDialog`](main/java/me/arnavpmr/lvc/gui/GuiLvcRecoveryDialog.md), `GuiLvcConfirmAction`, `GuiLvcWarningConfirmDialog`, `GuiLvcNoticeDialog`, `GuiLvcTextInputDialog`,
  `GuiLvcPanelDialog`. Callback records live in `GuiLvcProjectCommandListeners`; text and errors come from `LvcGuiMessages` and `LvcFriendlyErrors`.

`GuiLvcProjectController.handleButton` rejects any non-menu action while an operation is active, runs the pending-recovery prompt for every action except close/menu, and switches
`SAVE_VERSION`, `DISCARD_CHANGES`, `CLEAR_AREA`, `EXPORT`, `PUSH`, `PULL`, `BRANCH_SELECTOR`, `CHECKOUT_VERSION` (soft load with left shift), `VIEW_CHANGES`, `VIEW_DIFFS`, `REVERT_CHANGES`,
`PROJECT_EDITOR`, `PROJECT_SETTINGS` and `CLOSE_PROJECT` to handlers. It does synchronous JGit reads itself and hands world-mutating work to the workflows:

| Workflow | Entry points | Engine |
|----------|--------------|--------|
| [`LvcVersionWorkflow`](main/java/me/arnavpmr/lvc/gui/LvcVersionWorkflow.md) | Save Version, Update Areas | `LvcSemanticCommitTask` |
| [`LvcCheckoutWorkflow`](main/java/me/arnavpmr/lvc/gui/LvcCheckoutWorkflow.md) | checkout commit/branch, preflight | `LvcSemanticCheckoutTask` |
| [`LvcMergeWorkflow`](main/java/me/arnavpmr/lvc/gui/LvcMergeWorkflow.md) | merge branch, conflict retry | scan, merge ops, discard |
| [`LvcAreaWorkflow`](main/java/me/arnavpmr/lvc/gui/LvcAreaWorkflow.md) | Clear Area, Discard Changes | clear/discard or remote apply |
| [`LvcVersionDeleteWorkflow`](main/java/me/arnavpmr/lvc/gui/LvcVersionDeleteWorkflow.md) | delete latest version | checkout `Apply` or remote delete |
| [`LvcProjectRecoveryWorkflow`](main/java/me/arnavpmr/lvc/gui/LvcProjectRecoveryWorkflow.md) | restart/abort interrupted operation | rollback plus re-run |

All of them go through [`LvcOperationCoordinator`](main/java/me/arnavpmr/lvc/gui/LvcOperationCoordinator.md) for lease acquisition, scheduling with a "task started" message, region-count
text and the unsaved-changes notice.

## 7. Litematica integration and mixins
Startup is a two-phase handshake. Fabric constructs `Gitmatica` (declared as the `main` entrypoint, `environment: client`) and calls `onInitialize`, which registers a
`GitmaticaInitialization` with MaLiLib's `InitializationHandler` and then runs `GitmaticaMixinAudit`. The audit is inert unless `-Dgitmatica.auditMixins=true`; when enabled it eagerly loads all 23
mixin targets and throws `IllegalStateException` if one is missing. During MaLiLib's initialization phase, `registerModHandlers` registers the config handler and screen, input
handler and key callbacks, HUD renderer, and one `GitmaticaWorldLoadListener` as both pre- and post-load handler. Leaving a world aborts the active operation and removes every `LvcWorldTask`
from both schedulers; joining one cancels interrupted non-world operations and offers recovery.
The mixins are deliberately narrow: they add UI entry points, recolour Litematica's own overlays, extend the verifier with a Gitmatica-side state, and make the schedulers cancellable. No
Litematica class is replaced.

| Area | Mixin | Target | Hook effect |
|------|-------|--------|-------------|
| gui | [`MixinGuiMainMenu`](main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiMainMenu.md) | `GuiMainMenu` | Adds a Project Browser button beside the menu buttons. |
| gui | [`MixinGuiSchematicSaveBase`](main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiSchematicSaveBase.md) | `GuiSchematicSaveBase` | Adds the Create Project button that starts `LvcCreateProjectAction`. |
| gui | [`MixinWidgetSchematicEntry`](main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinWidgetSchematicEntry.md) | `WidgetSchematicEntry` | Replaces row buttons with manager/editor/export/close for tracking overlays. |
| gui | [`MixinWidgetSchematicPlacement`](main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinWidgetSchematicPlacement.md) | `WidgetSchematicPlacement` | Rebuilds the placement row buttons for tracking placements. |
| gui | [`MixinBlockMismatchInfo`](main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinBlockMismatchInfo.md) | `WidgetSchematicVerificationResult$BlockMismatchInfo` | Relabels verifier columns as Before/After for tracking placements. |
| hotkey | [`MixinKeyCallbackHotkeys`](main/java/me/arnavpmr/lvc/mixin/hotkey/MixinKeyCallbackHotkeys.md) | `KeyCallbacks$KeyCallbackHotkeys` | The verifier hotkey opens the change viewer for tracking placements. |
| render | [`MixinOverlayRenderer`](main/java/me/arnavpmr/lvc/mixin/render/MixinOverlayRenderer.md) | `OverlayRenderer` | Applies the change palette, keeps air visible, renames block-info headings. |
| render | [`MixinChunkRendererSchematicVbo`](main/java/me/arnavpmr/lvc/mixin/render/MixinChunkRendererSchematicVbo.md) | `ChunkRendererSchematicVbo` | Derives overlay type and colour per block from semantic/verifier context. |
| render | [`MixinWorldRendererSchematic`](main/java/me/arnavpmr/lvc/mixin/render/MixinWorldRendererSchematic.md) | `WorldRendererSchematic` | Keeps filtered changes at normal depth while a filter is active. |
| verifier | [`MixinSchematicVerifier`](main/java/me/arnavpmr/lvc/mixin/verifier/MixinSchematicVerifier.md) | `SchematicVerifier` | Implements `GitmaticaVerifier`, forwarding to `GitmaticaVerifierState`. |
| inventory | [`MixinInventoryOverlayVerifierInventory`](main/java/me/arnavpmr/lvc/mixin/inventory/MixinInventoryOverlayVerifierInventory.md) | malilib `InventoryOverlay` | Paints mismatched slots and expected items in the preview. |
| inventory | [`MixinInventoryOverlayVerifierEmptySlots`](main/java/me/arnavpmr/lvc/mixin/inventory/MixinInventoryOverlayVerifierEmptySlots.md) | malilib `InventoryOverlay` | Treats empty slots as non-empty while the preview renders. |
| inventory | [`MixinGuiGraphicsExtractorVerifierInventory`](main/java/me/arnavpmr/lvc/mixin/inventory/MixinGuiGraphicsExtractorVerifierInventory.md) | `GuiGraphicsExtractor` | Renders ghost items at half alpha. |
| inventory | [`MixinGuiRendererVerifierInventory`](main/java/me/arnavpmr/lvc/mixin/inventory/MixinGuiRendererVerifierInventory.md) | `GuiRenderer` | Applies the alpha to submitted item blits and clears the set per frame. |
| inventory | [`MixinMinecraftGui`](main/java/me/arnavpmr/lvc/mixin/inventory/MixinMinecraftGui.md) | `Gui` | Binds or clears the container preview when the screen changes. |
| inventory | [`MixinMultiPlayerGameModeInventory`](main/java/me/arnavpmr/lvc/mixin/inventory/MixinMultiPlayerGameModeInventory.md) | `MultiPlayerGameMode` | Records the block used to open a container. |
| inventory | [`MixinAbstractContainerScreenInventory`](main/java/me/arnavpmr/lvc/mixin/inventory/MixinAbstractContainerScreenInventory.md) | `AbstractContainerScreen` | Tints slots, draws ghost items and exposes them to tooltips. |
| inventory | [`MixinClientPacketListenerInventory`](main/java/me/arnavpmr/lvc/mixin/inventory/MixinClientPacketListenerInventory.md) | `ClientPacketListener` | Feeds block-entity/slot updates to the verifier and invalidates the preview. |
| placement | [`MixinPlacementManagerTask`](main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTask.md) | `PlacementManagerTask` | Exposes the world supplier and chunk coordinates through `GitmaticaPlacementTaskContext`. |
| placement | [`MixinPlacementManagerTaskRebuild`](main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTaskRebuild.md) | `PlacementManagerTaskRebuild` | Verifies placement identity before publishing a rebuilt chunk. |
| placement | [`PlacementManagerDaemonAccess`](main/java/me/arnavpmr/lvc/mixin/access/PlacementManagerDaemonAccess.md) | `PlacementManagerDaemonHandler` | `@Invoker` access to remove rebuild/all tasks for a column. |
| task | `MixinTaskScheduler` | `TaskScheduler` | Iterates a task snapshot and provides `gitmatica$removeTasksIf`. |
| network | [`MixinServuxLitematicaHandler`](main/java/me/arnavpmr/lvc/mixin/network/MixinServuxLitematicaHandler.md) | `ServuxLitematicaHandler` | Copies raw bulk entity replies into `LvcServuxBulkEntityCache`. |
| lifecycle | [`MixinEntityDataManager`](main/java/me/arnavpmr/lvc/mixin/lifecycle/MixinEntityDataManager.md) | `EntityDataManager` | Clears the Servux capture cache when Litematica resets entity data. |

## 8. Where to start reading
1. `Gitmatica` and `GitmaticaInitialization` - how the mod starts and what it registers.
2. `LvcManifest` and `LvcChunk` - the data model; then `LvcContentFormat`.
3. `LvcSemanticRepository`, [`LvcChunkStore`](main/java/me/arnavpmr/lvc/storage/LvcChunkStore.md) and
   [`LvcChunkCodec`](main/java/me/arnavpmr/lvc/storage/LvcChunkCodec.md) - the on-disk format.
4. [`LvcTaskBase`](main/java/me/arnavpmr/lvc/task/LvcTaskBase.md), `LvcTaskRegistry` and `LvcOperationJournal` - lifecycle,
   admission, crash recovery.
5. `LvcSemanticCommitTask` - the smallest complete capture-to-commit pipeline.
6. [`LvcSemanticCheckoutTask`](main/java/me/arnavpmr/lvc/task/LvcSemanticCheckoutTask.md) and `LvcSemanticRestoreEngine` -
   the read-and-restore direction.
7. [`GuiLvcProjectManager`](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectManager.md) and
   [`GuiLvcProjectController`](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectController.md) - how the UI maps to those engines.
8. [`GitmaticaMixinAudit`](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaMixinAudit.md) - the classes
   Gitmatica expects Litematica and Minecraft to keep.

