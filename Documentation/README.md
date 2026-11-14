# Gitmatica Documentation

Reference and design documentation for the Gitmatica code base
(`main/src`). The Minecraft/Fabric entry point, the semantic storage
layer, the tick-scheduled task engines, the in-game screens, and the
Litematica mixins are all documented here.

## How these documents are organised

Every Java source file has two companion documents in the same
directory:

- **`<Type>.md`** — API documentation: what the type is for, how it is
  used, and a reference section for every field, constructor and method.
- **`<Type>_SDD.md`** — Software Detailed Design: package and import
  roles, the class declaration, field and constructor design, and
  per-method implementation notes (algorithm, state changes, failure
  paths, threading constraints).

Both documents embed the file's **function-call decomposition**
diagram as an inline PlantUML block and link the light and dark
`.puml` sources next to the document, so the diagram can be rendered
or re-generated independently.

## Reading paths

- **System overview** — start with [Architecture.md](./Architecture.md),
  then read the root package and `model`/`storage` entries.
- **Saving a version** — `capture` → `semantic` → `storage` → `git`.
- **Loading or restoring a version** — `task.checkout`/`restore`,
  `overlay`, `world`.
- **In-game UI** — `gui` and `gui.widgets`, then `GuiLvcProjectController`.
- **Litematica integration** — `integration` and `mixin`.

## Contents

### `Root package`

Mod entry point, diagnostics, player identity, user-facing errors.

| Type | Documentation | Design |
|------|---------------|--------|
| `Gitmatica` | [Gitmatica.md](main/java/me/arnavpmr/lvc/Gitmatica.md) | [Gitmatica_SDD.md](main/java/me/arnavpmr/lvc/Gitmatica_SDD.md) |
| `LvcDiagnostics` | [LvcDiagnostics.md](main/java/me/arnavpmr/lvc/LvcDiagnostics.md) | [LvcDiagnostics_SDD.md](main/java/me/arnavpmr/lvc/LvcDiagnostics_SDD.md) |
| `LvcFriendlyErrors` | [LvcFriendlyErrors.md](main/java/me/arnavpmr/lvc/LvcFriendlyErrors.md) | [LvcFriendlyErrors_SDD.md](main/java/me/arnavpmr/lvc/LvcFriendlyErrors_SDD.md) |
| `LvcPlayerIdentity` | [LvcPlayerIdentity.md](main/java/me/arnavpmr/lvc/LvcPlayerIdentity.md) | [LvcPlayerIdentity_SDD.md](main/java/me/arnavpmr/lvc/LvcPlayerIdentity_SDD.md) |
| `LvcReference` | [LvcReference.md](main/java/me/arnavpmr/lvc/LvcReference.md) | [LvcReference_SDD.md](main/java/me/arnavpmr/lvc/LvcReference_SDD.md) |
| `LvcUserActionException` | [LvcUserActionException.md](main/java/me/arnavpmr/lvc/LvcUserActionException.md) | [LvcUserActionException_SDD.md](main/java/me/arnavpmr/lvc/LvcUserActionException_SDD.md) |

### `model`

Immutable data model: manifest, sites, chunks, coordinates, content format.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcChunk` | [LvcChunk.md](main/java/me/arnavpmr/lvc/model/LvcChunk.md) | [LvcChunk_SDD.md](main/java/me/arnavpmr/lvc/model/LvcChunk_SDD.md) |
| `LvcChunkCoordinate` | [LvcChunkCoordinate.md](main/java/me/arnavpmr/lvc/model/LvcChunkCoordinate.md) | [LvcChunkCoordinate_SDD.md](main/java/me/arnavpmr/lvc/model/LvcChunkCoordinate_SDD.md) |
| `LvcContentFormat` | [LvcContentFormat.md](main/java/me/arnavpmr/lvc/model/LvcContentFormat.md) | [LvcContentFormat_SDD.md](main/java/me/arnavpmr/lvc/model/LvcContentFormat_SDD.md) |
| `LvcIntPosition` | [LvcIntPosition.md](main/java/me/arnavpmr/lvc/model/LvcIntPosition.md) | [LvcIntPosition_SDD.md](main/java/me/arnavpmr/lvc/model/LvcIntPosition_SDD.md) |
| `LvcManifest` | [LvcManifest.md](main/java/me/arnavpmr/lvc/model/LvcManifest.md) | [LvcManifest_SDD.md](main/java/me/arnavpmr/lvc/model/LvcManifest_SDD.md) |
| `LvcSitePlacement` | [LvcSitePlacement.md](main/java/me/arnavpmr/lvc/model/LvcSitePlacement.md) | [LvcSitePlacement_SDD.md](main/java/me/arnavpmr/lvc/model/LvcSitePlacement_SDD.md) |

### `storage`

Git object storage: chunk codecs, hash indexes, object stores, commits.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcAtomicFiles` | [LvcAtomicFiles.md](main/java/me/arnavpmr/lvc/storage/LvcAtomicFiles.md) | [LvcAtomicFiles_SDD.md](main/java/me/arnavpmr/lvc/storage/LvcAtomicFiles_SDD.md) |
| `LvcBinaryIO` | [LvcBinaryIO.md](main/java/me/arnavpmr/lvc/storage/LvcBinaryIO.md) | [LvcBinaryIO_SDD.md](main/java/me/arnavpmr/lvc/storage/LvcBinaryIO_SDD.md) |
| `LvcCanonicalNbt` | [LvcCanonicalNbt.md](main/java/me/arnavpmr/lvc/storage/LvcCanonicalNbt.md) | [LvcCanonicalNbt_SDD.md](main/java/me/arnavpmr/lvc/storage/LvcCanonicalNbt_SDD.md) |
| `LvcChunkCodec` | [LvcChunkCodec.md](main/java/me/arnavpmr/lvc/storage/LvcChunkCodec.md) | [LvcChunkCodec_SDD.md](main/java/me/arnavpmr/lvc/storage/LvcChunkCodec_SDD.md) |
| `LvcChunkStagingStore` | [LvcChunkStagingStore.md](main/java/me/arnavpmr/lvc/storage/LvcChunkStagingStore.md) | [LvcChunkStagingStore_SDD.md](main/java/me/arnavpmr/lvc/storage/LvcChunkStagingStore_SDD.md) |
| `LvcChunkStore` | [LvcChunkStore.md](main/java/me/arnavpmr/lvc/storage/LvcChunkStore.md) | [LvcChunkStore_SDD.md](main/java/me/arnavpmr/lvc/storage/LvcChunkStore_SDD.md) |
| `LvcHashIndexCodec` | [LvcHashIndexCodec.md](main/java/me/arnavpmr/lvc/storage/LvcHashIndexCodec.md) | [LvcHashIndexCodec_SDD.md](main/java/me/arnavpmr/lvc/storage/LvcHashIndexCodec_SDD.md) |
| `LvcManifestJsonCodec` | [LvcManifestJsonCodec.md](main/java/me/arnavpmr/lvc/storage/LvcManifestJsonCodec.md) | [LvcManifestJsonCodec_SDD.md](main/java/me/arnavpmr/lvc/storage/LvcManifestJsonCodec_SDD.md) |
| `LvcRepository` | [LvcRepository.md](main/java/me/arnavpmr/lvc/storage/LvcRepository.md) | [LvcRepository_SDD.md](main/java/me/arnavpmr/lvc/storage/LvcRepository_SDD.md) |
| `LvcSemanticObjectPruner` | [LvcSemanticObjectPruner.md](main/java/me/arnavpmr/lvc/storage/LvcSemanticObjectPruner.md) | [LvcSemanticObjectPruner_SDD.md](main/java/me/arnavpmr/lvc/storage/LvcSemanticObjectPruner_SDD.md) |
| `LvcSemanticRepository` | [LvcSemanticRepository.md](main/java/me/arnavpmr/lvc/storage/LvcSemanticRepository.md) | [LvcSemanticRepository_SDD.md](main/java/me/arnavpmr/lvc/storage/LvcSemanticRepository_SDD.md) |

### `git`

JGit operations: branches, history, remotes, undo, semantic merge.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcBranchMergeConflictResolution` | [LvcBranchMergeConflictResolution.md](main/java/me/arnavpmr/lvc/git/LvcBranchMergeConflictResolution.md) | [LvcBranchMergeConflictResolution_SDD.md](main/java/me/arnavpmr/lvc/git/LvcBranchMergeConflictResolution_SDD.md) |
| `LvcBranchMergeOps` | [LvcBranchMergeOps.md](main/java/me/arnavpmr/lvc/git/LvcBranchMergeOps.md) | [LvcBranchMergeOps_SDD.md](main/java/me/arnavpmr/lvc/git/LvcBranchMergeOps_SDD.md) |
| `LvcBranchMergeResult` | [LvcBranchMergeResult.md](main/java/me/arnavpmr/lvc/git/LvcBranchMergeResult.md) | [LvcBranchMergeResult_SDD.md](main/java/me/arnavpmr/lvc/git/LvcBranchMergeResult_SDD.md) |
| `LvcBranchMergeStatus` | [LvcBranchMergeStatus.md](main/java/me/arnavpmr/lvc/git/LvcBranchMergeStatus.md) | [LvcBranchMergeStatus_SDD.md](main/java/me/arnavpmr/lvc/git/LvcBranchMergeStatus_SDD.md) |
| `LvcCommitInfo` | [LvcCommitInfo.md](main/java/me/arnavpmr/lvc/git/LvcCommitInfo.md) | [LvcCommitInfo_SDD.md](main/java/me/arnavpmr/lvc/git/LvcCommitInfo_SDD.md) |
| `LvcGitBranchMetadata` | [LvcGitBranchMetadata.md](main/java/me/arnavpmr/lvc/git/LvcGitBranchMetadata.md) | [LvcGitBranchMetadata_SDD.md](main/java/me/arnavpmr/lvc/git/LvcGitBranchMetadata_SDD.md) |
| `LvcGitBranchOps` | [LvcGitBranchOps.md](main/java/me/arnavpmr/lvc/git/LvcGitBranchOps.md) | [LvcGitBranchOps_SDD.md](main/java/me/arnavpmr/lvc/git/LvcGitBranchOps_SDD.md) |
| `LvcGitHeadSnapshot` | [LvcGitHeadSnapshot.md](main/java/me/arnavpmr/lvc/git/LvcGitHeadSnapshot.md) | [LvcGitHeadSnapshot_SDD.md](main/java/me/arnavpmr/lvc/git/LvcGitHeadSnapshot_SDD.md) |
| `LvcGitHistoryOps` | [LvcGitHistoryOps.md](main/java/me/arnavpmr/lvc/git/LvcGitHistoryOps.md) | [LvcGitHistoryOps_SDD.md](main/java/me/arnavpmr/lvc/git/LvcGitHistoryOps_SDD.md) |
| `LvcGitRemoteOps` | [LvcGitRemoteOps.md](main/java/me/arnavpmr/lvc/git/LvcGitRemoteOps.md) | [LvcGitRemoteOps_SDD.md](main/java/me/arnavpmr/lvc/git/LvcGitRemoteOps_SDD.md) |
| `LvcGitTreeReader` | [LvcGitTreeReader.md](main/java/me/arnavpmr/lvc/git/LvcGitTreeReader.md) | [LvcGitTreeReader_SDD.md](main/java/me/arnavpmr/lvc/git/LvcGitTreeReader_SDD.md) |
| `LvcGitUndoOps` | [LvcGitUndoOps.md](main/java/me/arnavpmr/lvc/git/LvcGitUndoOps.md) | [LvcGitUndoOps_SDD.md](main/java/me/arnavpmr/lvc/git/LvcGitUndoOps_SDD.md) |
| `LvcLatestCommitUndoResult` | [LvcLatestCommitUndoResult.md](main/java/me/arnavpmr/lvc/git/LvcLatestCommitUndoResult.md) | [LvcLatestCommitUndoResult_SDD.md](main/java/me/arnavpmr/lvc/git/LvcLatestCommitUndoResult_SDD.md) |
| `LvcLatestCommitUndoTarget` | [LvcLatestCommitUndoTarget.md](main/java/me/arnavpmr/lvc/git/LvcLatestCommitUndoTarget.md) | [LvcLatestCommitUndoTarget_SDD.md](main/java/me/arnavpmr/lvc/git/LvcLatestCommitUndoTarget_SDD.md) |
| `LvcMergeConflictException` | [LvcMergeConflictException.md](main/java/me/arnavpmr/lvc/git/LvcMergeConflictException.md) | [LvcMergeConflictException_SDD.md](main/java/me/arnavpmr/lvc/git/LvcMergeConflictException_SDD.md) |
| `LvcMergeObjectResolver` | [LvcMergeObjectResolver.md](main/java/me/arnavpmr/lvc/git/LvcMergeObjectResolver.md) | [LvcMergeObjectResolver_SDD.md](main/java/me/arnavpmr/lvc/git/LvcMergeObjectResolver_SDD.md) |
| `LvcSemanticMergeEngine` | [LvcSemanticMergeEngine.md](main/java/me/arnavpmr/lvc/git/LvcSemanticMergeEngine.md) | [LvcSemanticMergeEngine_SDD.md](main/java/me/arnavpmr/lvc/git/LvcSemanticMergeEngine_SDD.md) |

### `capture`

World reading and capture planning for singleplayer and Servux.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcBlockStateOnlyWorldReader` | [LvcBlockStateOnlyWorldReader.md](main/java/me/arnavpmr/lvc/capture/LvcBlockStateOnlyWorldReader.md) | [LvcBlockStateOnlyWorldReader_SDD.md](main/java/me/arnavpmr/lvc/capture/LvcBlockStateOnlyWorldReader_SDD.md) |
| `LvcCaptureEngine` | [LvcCaptureEngine.md](main/java/me/arnavpmr/lvc/capture/LvcCaptureEngine.md) | [LvcCaptureEngine_SDD.md](main/java/me/arnavpmr/lvc/capture/LvcCaptureEngine_SDD.md) |
| `LvcCapturePlanner` | [LvcCapturePlanner.md](main/java/me/arnavpmr/lvc/capture/LvcCapturePlanner.md) | [LvcCapturePlanner_SDD.md](main/java/me/arnavpmr/lvc/capture/LvcCapturePlanner_SDD.md) |
| `LvcCaptureSession` | [LvcCaptureSession.md](main/java/me/arnavpmr/lvc/capture/LvcCaptureSession.md) | [LvcCaptureSession_SDD.md](main/java/me/arnavpmr/lvc/capture/LvcCaptureSession_SDD.md) |
| `LvcMinecraftWorldReader` | [LvcMinecraftWorldReader.md](main/java/me/arnavpmr/lvc/capture/LvcMinecraftWorldReader.md) | [LvcMinecraftWorldReader_SDD.md](main/java/me/arnavpmr/lvc/capture/LvcMinecraftWorldReader_SDD.md) |
| `LvcServuxBulkEntityCache` | [LvcServuxBulkEntityCache.md](main/java/me/arnavpmr/lvc/capture/LvcServuxBulkEntityCache.md) | [LvcServuxBulkEntityCache_SDD.md](main/java/me/arnavpmr/lvc/capture/LvcServuxBulkEntityCache_SDD.md) |
| `LvcServuxWorldReader` | [LvcServuxWorldReader.md](main/java/me/arnavpmr/lvc/capture/LvcServuxWorldReader.md) | [LvcServuxWorldReader_SDD.md](main/java/me/arnavpmr/lvc/capture/LvcServuxWorldReader_SDD.md) |
| `LvcSiteWorkPlan` | [LvcSiteWorkPlan.md](main/java/me/arnavpmr/lvc/capture/LvcSiteWorkPlan.md) | [LvcSiteWorkPlan_SDD.md](main/java/me/arnavpmr/lvc/capture/LvcSiteWorkPlan_SDD.md) |
| `LvcWorldReader` | [LvcWorldReader.md](main/java/me/arnavpmr/lvc/capture/LvcWorldReader.md) | [LvcWorldReader_SDD.md](main/java/me/arnavpmr/lvc/capture/LvcWorldReader_SDD.md) |

### `semantic`

Semantic project layer: editor, schematic builder, world applier, scans.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcCapturePublishCommitFlow` | [LvcCapturePublishCommitFlow.md](main/java/me/arnavpmr/lvc/semantic/LvcCapturePublishCommitFlow.md) | [LvcCapturePublishCommitFlow_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcCapturePublishCommitFlow_SDD.md) |
| `LvcEmptyProjectResult` | [LvcEmptyProjectResult.md](main/java/me/arnavpmr/lvc/semantic/LvcEmptyProjectResult.md) | [LvcEmptyProjectResult_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcEmptyProjectResult_SDD.md) |
| `LvcExportResult` | [LvcExportResult.md](main/java/me/arnavpmr/lvc/semantic/LvcExportResult.md) | [LvcExportResult_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcExportResult_SDD.md) |
| `LvcProjectCreationResult` | [LvcProjectCreationResult.md](main/java/me/arnavpmr/lvc/semantic/LvcProjectCreationResult.md) | [LvcProjectCreationResult_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcProjectCreationResult_SDD.md) |
| `LvcProjectEditorState` | [LvcProjectEditorState.md](main/java/me/arnavpmr/lvc/semantic/LvcProjectEditorState.md) | [LvcProjectEditorState_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcProjectEditorState_SDD.md) |
| `LvcSemanticCheckoutPreflight` | [LvcSemanticCheckoutPreflight.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticCheckoutPreflight.md) | [LvcSemanticCheckoutPreflight_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticCheckoutPreflight_SDD.md) |
| `LvcSemanticProjectEditor` | [LvcSemanticProjectEditor.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectEditor.md) | [LvcSemanticProjectEditor_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectEditor_SDD.md) |
| `LvcSemanticProjectOperations` | [LvcSemanticProjectOperations.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectOperations.md) | [LvcSemanticProjectOperations_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectOperations_SDD.md) |
| `LvcSemanticScanMismatch` | [LvcSemanticScanMismatch.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticScanMismatch.md) | [LvcSemanticScanMismatch_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticScanMismatch_SDD.md) |
| `LvcSemanticScanResult` | [LvcSemanticScanResult.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticScanResult.md) | [LvcSemanticScanResult_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticScanResult_SDD.md) |
| `LvcSemanticSchematicBuilder` | [LvcSemanticSchematicBuilder.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticSchematicBuilder.md) | [LvcSemanticSchematicBuilder_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticSchematicBuilder_SDD.md) |
| `LvcSemanticWorldApplier` | [LvcSemanticWorldApplier.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticWorldApplier.md) | [LvcSemanticWorldApplier_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticWorldApplier_SDD.md) |
| `LvcSemanticWorldClearResult` | [LvcSemanticWorldClearResult.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticWorldClearResult.md) | [LvcSemanticWorldClearResult_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcSemanticWorldClearResult_SDD.md) |
| `LvcTrackedBlockCursor` | [LvcTrackedBlockCursor.md](main/java/me/arnavpmr/lvc/semantic/LvcTrackedBlockCursor.md) | [LvcTrackedBlockCursor_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcTrackedBlockCursor_SDD.md) |
| `LvcTrackedBlockEntityPayload` | [LvcTrackedBlockEntityPayload.md](main/java/me/arnavpmr/lvc/semantic/LvcTrackedBlockEntityPayload.md) | [LvcTrackedBlockEntityPayload_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcTrackedBlockEntityPayload_SDD.md) |
| `LvcUpdateAreasResult` | [LvcUpdateAreasResult.md](main/java/me/arnavpmr/lvc/semantic/LvcUpdateAreasResult.md) | [LvcUpdateAreasResult_SDD.md](main/java/me/arnavpmr/lvc/semantic/LvcUpdateAreasResult_SDD.md) |

### `task`

Tick-scheduled task engines and scheduler plumbing.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcAuthoritativeClientSyncTask` | [LvcAuthoritativeClientSyncTask.md](main/java/me/arnavpmr/lvc/task/LvcAuthoritativeClientSyncTask.md) | [LvcAuthoritativeClientSyncTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcAuthoritativeClientSyncTask_SDD.md) |
| `LvcAuthoritativeScanSync` | [LvcAuthoritativeScanSync.md](main/java/me/arnavpmr/lvc/task/LvcAuthoritativeScanSync.md) | [LvcAuthoritativeScanSync_SDD.md](main/java/me/arnavpmr/lvc/task/LvcAuthoritativeScanSync_SDD.md) |
| `LvcChunkedTaskBase` | [LvcChunkedTaskBase.md](main/java/me/arnavpmr/lvc/task/LvcChunkedTaskBase.md) | [LvcChunkedTaskBase_SDD.md](main/java/me/arnavpmr/lvc/task/LvcChunkedTaskBase_SDD.md) |
| `LvcClientServerStaleScanTask` | [LvcClientServerStaleScanTask.md](main/java/me/arnavpmr/lvc/task/LvcClientServerStaleScanTask.md) | [LvcClientServerStaleScanTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcClientServerStaleScanTask_SDD.md) |
| `LvcCommandPasteConfigScope` | [LvcCommandPasteConfigScope.md](main/java/me/arnavpmr/lvc/task/LvcCommandPasteConfigScope.md) | [LvcCommandPasteConfigScope_SDD.md](main/java/me/arnavpmr/lvc/task/LvcCommandPasteConfigScope_SDD.md) |
| `LvcCommitChunkCache` | [LvcCommitChunkCache.md](main/java/me/arnavpmr/lvc/task/LvcCommitChunkCache.md) | [LvcCommitChunkCache_SDD.md](main/java/me/arnavpmr/lvc/task/LvcCommitChunkCache_SDD.md) |
| `LvcOperationHandle` | [LvcOperationHandle.md](main/java/me/arnavpmr/lvc/task/LvcOperationHandle.md) | [LvcOperationHandle_SDD.md](main/java/me/arnavpmr/lvc/task/LvcOperationHandle_SDD.md) |
| `LvcOperationJournal` | [LvcOperationJournal.md](main/java/me/arnavpmr/lvc/task/LvcOperationJournal.md) | [LvcOperationJournal_SDD.md](main/java/me/arnavpmr/lvc/task/LvcOperationJournal_SDD.md) |
| `LvcRefreshMarker` | [LvcRefreshMarker.md](main/java/me/arnavpmr/lvc/task/LvcRefreshMarker.md) | [LvcRefreshMarker_SDD.md](main/java/me/arnavpmr/lvc/task/LvcRefreshMarker_SDD.md) |
| `LvcRemoteApplyRequest` | [LvcRemoteApplyRequest.md](main/java/me/arnavpmr/lvc/task/LvcRemoteApplyRequest.md) | [LvcRemoteApplyRequest_SDD.md](main/java/me/arnavpmr/lvc/task/LvcRemoteApplyRequest_SDD.md) |
| `LvcRemoteServerApplyTask` | [LvcRemoteServerApplyTask.md](main/java/me/arnavpmr/lvc/task/LvcRemoteServerApplyTask.md) | [LvcRemoteServerApplyTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcRemoteServerApplyTask_SDD.md) |
| `LvcRemoteSparseTargetPlanner` | [LvcRemoteSparseTargetPlanner.md](main/java/me/arnavpmr/lvc/task/LvcRemoteSparseTargetPlanner.md) | [LvcRemoteSparseTargetPlanner_SDD.md](main/java/me/arnavpmr/lvc/task/LvcRemoteSparseTargetPlanner_SDD.md) |
| `LvcSemanticCheckoutTask` | [LvcSemanticCheckoutTask.md](main/java/me/arnavpmr/lvc/task/LvcSemanticCheckoutTask.md) | [LvcSemanticCheckoutTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcSemanticCheckoutTask_SDD.md) |
| `LvcSemanticClearTask` | [LvcSemanticClearTask.md](main/java/me/arnavpmr/lvc/task/LvcSemanticClearTask.md) | [LvcSemanticClearTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcSemanticClearTask_SDD.md) |
| `LvcSemanticCommitTask` | [LvcSemanticCommitTask.md](main/java/me/arnavpmr/lvc/task/LvcSemanticCommitTask.md) | [LvcSemanticCommitTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcSemanticCommitTask_SDD.md) |
| `LvcSemanticDiscardTask` | [LvcSemanticDiscardTask.md](main/java/me/arnavpmr/lvc/task/LvcSemanticDiscardTask.md) | [LvcSemanticDiscardTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcSemanticDiscardTask_SDD.md) |
| `LvcSemanticExportTask` | [LvcSemanticExportTask.md](main/java/me/arnavpmr/lvc/task/LvcSemanticExportTask.md) | [LvcSemanticExportTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcSemanticExportTask_SDD.md) |
| `LvcSemanticInitProjectTask` | [LvcSemanticInitProjectTask.md](main/java/me/arnavpmr/lvc/task/LvcSemanticInitProjectTask.md) | [LvcSemanticInitProjectTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcSemanticInitProjectTask_SDD.md) |
| `LvcSemanticOverlayTask` | [LvcSemanticOverlayTask.md](main/java/me/arnavpmr/lvc/task/LvcSemanticOverlayTask.md) | [LvcSemanticOverlayTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcSemanticOverlayTask_SDD.md) |
| `LvcSemanticRestoreEngine` | [LvcSemanticRestoreEngine.md](main/java/me/arnavpmr/lvc/task/LvcSemanticRestoreEngine.md) | [LvcSemanticRestoreEngine_SDD.md](main/java/me/arnavpmr/lvc/task/LvcSemanticRestoreEngine_SDD.md) |
| `LvcSemanticScanMismatchSampler` | [LvcSemanticScanMismatchSampler.md](main/java/me/arnavpmr/lvc/task/LvcSemanticScanMismatchSampler.md) | [LvcSemanticScanMismatchSampler_SDD.md](main/java/me/arnavpmr/lvc/task/LvcSemanticScanMismatchSampler_SDD.md) |
| `LvcSemanticScanTask` | [LvcSemanticScanTask.md](main/java/me/arnavpmr/lvc/task/LvcSemanticScanTask.md) | [LvcSemanticScanTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcSemanticScanTask_SDD.md) |
| `LvcSemanticTaskContext` | [LvcSemanticTaskContext.md](main/java/me/arnavpmr/lvc/task/LvcSemanticTaskContext.md) | [LvcSemanticTaskContext_SDD.md](main/java/me/arnavpmr/lvc/task/LvcSemanticTaskContext_SDD.md) |
| `LvcServerClientSyncPlanTask` | [LvcServerClientSyncPlanTask.md](main/java/me/arnavpmr/lvc/task/LvcServerClientSyncPlanTask.md) | [LvcServerClientSyncPlanTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcServerClientSyncPlanTask_SDD.md) |
| `LvcServuxBulkRequestPlanner` | [LvcServuxBulkRequestPlanner.md](main/java/me/arnavpmr/lvc/task/LvcServuxBulkRequestPlanner.md) | [LvcServuxBulkRequestPlanner_SDD.md](main/java/me/arnavpmr/lvc/task/LvcServuxBulkRequestPlanner_SDD.md) |
| `LvcSparseCommandPasteTask` | [LvcSparseCommandPasteTask.md](main/java/me/arnavpmr/lvc/task/LvcSparseCommandPasteTask.md) | [LvcSparseCommandPasteTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcSparseCommandPasteTask_SDD.md) |
| `LvcTaskBase` | [LvcTaskBase.md](main/java/me/arnavpmr/lvc/task/LvcTaskBase.md) | [LvcTaskBase_SDD.md](main/java/me/arnavpmr/lvc/task/LvcTaskBase_SDD.md) |
| `LvcTaskCallbacks` | [LvcTaskCallbacks.md](main/java/me/arnavpmr/lvc/task/LvcTaskCallbacks.md) | [LvcTaskCallbacks_SDD.md](main/java/me/arnavpmr/lvc/task/LvcTaskCallbacks_SDD.md) |
| `LvcTaskEpoch` | [LvcTaskEpoch.md](main/java/me/arnavpmr/lvc/task/LvcTaskEpoch.md) | [LvcTaskEpoch_SDD.md](main/java/me/arnavpmr/lvc/task/LvcTaskEpoch_SDD.md) |
| `LvcTaskRegistry` | [LvcTaskRegistry.md](main/java/me/arnavpmr/lvc/task/LvcTaskRegistry.md) | [LvcTaskRegistry_SDD.md](main/java/me/arnavpmr/lvc/task/LvcTaskRegistry_SDD.md) |
| `LvcTaskScheduling` | [LvcTaskScheduling.md](main/java/me/arnavpmr/lvc/task/LvcTaskScheduling.md) | [LvcTaskScheduling_SDD.md](main/java/me/arnavpmr/lvc/task/LvcTaskScheduling_SDD.md) |
| `LvcTickFreezeScope` | [LvcTickFreezeScope.md](main/java/me/arnavpmr/lvc/task/LvcTickFreezeScope.md) | [LvcTickFreezeScope_SDD.md](main/java/me/arnavpmr/lvc/task/LvcTickFreezeScope_SDD.md) |
| `LvcWorldTask` | [LvcWorldTask.md](main/java/me/arnavpmr/lvc/task/LvcWorldTask.md) | [LvcWorldTask_SDD.md](main/java/me/arnavpmr/lvc/task/LvcWorldTask_SDD.md) |

### `overlay`

Tracking overlay service that renders a version in the world.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcBlockInspectionPolicy` | [LvcBlockInspectionPolicy.md](main/java/me/arnavpmr/lvc/overlay/LvcBlockInspectionPolicy.md) | [LvcBlockInspectionPolicy_SDD.md](main/java/me/arnavpmr/lvc/overlay/LvcBlockInspectionPolicy_SDD.md) |
| `LvcTrackingOverlay` | [LvcTrackingOverlay.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlay.md) | [LvcTrackingOverlay_SDD.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlay_SDD.md) |
| `LvcTrackingOverlayDescriptor` | [LvcTrackingOverlayDescriptor.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayDescriptor.md) | [LvcTrackingOverlayDescriptor_SDD.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayDescriptor_SDD.md) |
| `LvcTrackingOverlayDescriptorStore` | [LvcTrackingOverlayDescriptorStore.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayDescriptorStore.md) | [LvcTrackingOverlayDescriptorStore_SDD.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayDescriptorStore_SDD.md) |
| `LvcTrackingOverlayEntry` | [LvcTrackingOverlayEntry.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayEntry.md) | [LvcTrackingOverlayEntry_SDD.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayEntry_SDD.md) |
| `LvcTrackingOverlayRegistry` | [LvcTrackingOverlayRegistry.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRegistry.md) | [LvcTrackingOverlayRegistry_SDD.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRegistry_SDD.md) |
| `LvcTrackingOverlayRevision` | [LvcTrackingOverlayRevision.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevision.md) | [LvcTrackingOverlayRevision_SDD.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevision_SDD.md) |
| `LvcTrackingOverlayRevisionResolver` | [LvcTrackingOverlayRevisionResolver.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevisionResolver.md) | [LvcTrackingOverlayRevisionResolver_SDD.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevisionResolver_SDD.md) |
| `LvcTrackingOverlayRevisionTarget` | [LvcTrackingOverlayRevisionTarget.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevisionTarget.md) | [LvcTrackingOverlayRevisionTarget_SDD.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevisionTarget_SDD.md) |
| `LvcTrackingOverlayService` | [LvcTrackingOverlayService.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayService.md) | [LvcTrackingOverlayService_SDD.md](main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayService_SDD.md) |

### `project`

Project catalog, paths, saved positions, selection persistence.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcProject` | [LvcProject.md](main/java/me/arnavpmr/lvc/project/LvcProject.md) | [LvcProject_SDD.md](main/java/me/arnavpmr/lvc/project/LvcProject_SDD.md) |
| `LvcProjectCatalog` | [LvcProjectCatalog.md](main/java/me/arnavpmr/lvc/project/LvcProjectCatalog.md) | [LvcProjectCatalog_SDD.md](main/java/me/arnavpmr/lvc/project/LvcProjectCatalog_SDD.md) |
| `LvcProjectPaths` | [LvcProjectPaths.md](main/java/me/arnavpmr/lvc/project/LvcProjectPaths.md) | [LvcProjectPaths_SDD.md](main/java/me/arnavpmr/lvc/project/LvcProjectPaths_SDD.md) |
| `LvcProjectPositions` | [LvcProjectPositions.md](main/java/me/arnavpmr/lvc/project/LvcProjectPositions.md) | [LvcProjectPositions_SDD.md](main/java/me/arnavpmr/lvc/project/LvcProjectPositions_SDD.md) |
| `LvcProjectSelectionStorage` | [LvcProjectSelectionStorage.md](main/java/me/arnavpmr/lvc/project/LvcProjectSelectionStorage.md) | [LvcProjectSelectionStorage_SDD.md](main/java/me/arnavpmr/lvc/project/LvcProjectSelectionStorage_SDD.md) |
| `LvcProjectSummary` | [LvcProjectSummary.md](main/java/me/arnavpmr/lvc/project/LvcProjectSummary.md) | [LvcProjectSummary_SDD.md](main/java/me/arnavpmr/lvc/project/LvcProjectSummary_SDD.md) |

### `world`

Client/server world backend abstraction used by tasks.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcWorldAccess` | [LvcWorldAccess.md](main/java/me/arnavpmr/lvc/world/LvcWorldAccess.md) | [LvcWorldAccess_SDD.md](main/java/me/arnavpmr/lvc/world/LvcWorldAccess_SDD.md) |
| `LvcWorldBackend` | [LvcWorldBackend.md](main/java/me/arnavpmr/lvc/world/LvcWorldBackend.md) | [LvcWorldBackend_SDD.md](main/java/me/arnavpmr/lvc/world/LvcWorldBackend_SDD.md) |

### `diff`

Spatial diff grouping for change inspection and verifier mismatches.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcSpatialDiffGroups` | [LvcSpatialDiffGroups.md](main/java/me/arnavpmr/lvc/diff/LvcSpatialDiffGroups.md) | [LvcSpatialDiffGroups_SDD.md](main/java/me/arnavpmr/lvc/diff/LvcSpatialDiffGroups_SDD.md) |
| `LvcVerifierDiffGroups` | [LvcVerifierDiffGroups.md](main/java/me/arnavpmr/lvc/diff/LvcVerifierDiffGroups.md) | [LvcVerifierDiffGroups_SDD.md](main/java/me/arnavpmr/lvc/diff/LvcVerifierDiffGroups_SDD.md) |

### `util`

Utility helpers: entity NBT, loot-table preview, litematic export, text fields.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcEntityNbt` | [LvcEntityNbt.md](main/java/me/arnavpmr/lvc/util/LvcEntityNbt.md) | [LvcEntityNbt_SDD.md](main/java/me/arnavpmr/lvc/util/LvcEntityNbt_SDD.md) |
| `LvcGuiTextFields` | [LvcGuiTextFields.md](main/java/me/arnavpmr/lvc/util/LvcGuiTextFields.md) | [LvcGuiTextFields_SDD.md](main/java/me/arnavpmr/lvc/util/LvcGuiTextFields_SDD.md) |
| `LvcLitematicExportFiles` | [LvcLitematicExportFiles.md](main/java/me/arnavpmr/lvc/util/LvcLitematicExportFiles.md) | [LvcLitematicExportFiles_SDD.md](main/java/me/arnavpmr/lvc/util/LvcLitematicExportFiles_SDD.md) |
| `LvcLootTablePreview` | [LvcLootTablePreview.md](main/java/me/arnavpmr/lvc/util/LvcLootTablePreview.md) | [LvcLootTablePreview_SDD.md](main/java/me/arnavpmr/lvc/util/LvcLootTablePreview_SDD.md) |

### `config`

Config options, hotkeys, input handling.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcConfigs` | [LvcConfigs.md](main/java/me/arnavpmr/lvc/config/LvcConfigs.md) | [LvcConfigs_SDD.md](main/java/me/arnavpmr/lvc/config/LvcConfigs_SDD.md) |
| `LvcHotkeys` | [LvcHotkeys.md](main/java/me/arnavpmr/lvc/config/LvcHotkeys.md) | [LvcHotkeys_SDD.md](main/java/me/arnavpmr/lvc/config/LvcHotkeys_SDD.md) |
| `LvcInputHandler` | [LvcInputHandler.md](main/java/me/arnavpmr/lvc/config/LvcInputHandler.md) | [LvcInputHandler_SDD.md](main/java/me/arnavpmr/lvc/config/LvcInputHandler_SDD.md) |
| `LvcKeyCallbacks` | [LvcKeyCallbacks.md](main/java/me/arnavpmr/lvc/config/LvcKeyCallbacks.md) | [LvcKeyCallbacks_SDD.md](main/java/me/arnavpmr/lvc/config/LvcKeyCallbacks_SDD.md) |

### `integration`

Litematica/MaLiLib/ModMenu integration and the verifier inventory overlay.

| Type | Documentation | Design |
|------|---------------|--------|
| `GitmaticaHudRenderer` | [GitmaticaHudRenderer.md](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaHudRenderer.md) | [GitmaticaHudRenderer_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaHudRenderer_SDD.md) |
| `GitmaticaInitialization` | [GitmaticaInitialization.md](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaInitialization.md) | [GitmaticaInitialization_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaInitialization_SDD.md) |
| `GitmaticaMixinAudit` | [GitmaticaMixinAudit.md](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaMixinAudit.md) | [GitmaticaMixinAudit_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaMixinAudit_SDD.md) |
| `GitmaticaModMenuIntegration` | [GitmaticaModMenuIntegration.md](main/java/me/arnavpmr/lvc/integration/modmenu/GitmaticaModMenuIntegration.md) | [GitmaticaModMenuIntegration_SDD.md](main/java/me/arnavpmr/lvc/integration/modmenu/GitmaticaModMenuIntegration_SDD.md) |
| `GitmaticaPlacementDaemon` | [GitmaticaPlacementDaemon.md](main/java/me/arnavpmr/lvc/integration/litematica/placement/GitmaticaPlacementDaemon.md) | [GitmaticaPlacementDaemon_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/placement/GitmaticaPlacementDaemon_SDD.md) |
| `GitmaticaPlacementTaskContext` | [GitmaticaPlacementTaskContext.md](main/java/me/arnavpmr/lvc/integration/litematica/placement/GitmaticaPlacementTaskContext.md) | [GitmaticaPlacementTaskContext_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/placement/GitmaticaPlacementTaskContext_SDD.md) |
| `GitmaticaTaskScheduler` | [GitmaticaTaskScheduler.md](main/java/me/arnavpmr/lvc/integration/litematica/task/GitmaticaTaskScheduler.md) | [GitmaticaTaskScheduler_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/task/GitmaticaTaskScheduler_SDD.md) |
| `GitmaticaTaskSchedulers` | [GitmaticaTaskSchedulers.md](main/java/me/arnavpmr/lvc/integration/litematica/task/GitmaticaTaskSchedulers.md) | [GitmaticaTaskSchedulers_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/task/GitmaticaTaskSchedulers_SDD.md) |
| `GitmaticaVerifier` | [GitmaticaVerifier.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifier.md) | [GitmaticaVerifier_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifier_SDD.md) |
| `GitmaticaVerifiers` | [GitmaticaVerifiers.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifiers.md) | [GitmaticaVerifiers_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifiers_SDD.md) |
| `GitmaticaVerifierStartGuard` | [GitmaticaVerifierStartGuard.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifierStartGuard.md) | [GitmaticaVerifierStartGuard_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifierStartGuard_SDD.md) |
| `GitmaticaVerifierState` | [GitmaticaVerifierState.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifierState.md) | [GitmaticaVerifierState_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifierState_SDD.md) |
| `GitmaticaWorldLoadListener` | [GitmaticaWorldLoadListener.md](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaWorldLoadListener.md) | [GitmaticaWorldLoadListener_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaWorldLoadListener_SDD.md) |
| `VerifierInventoryLookup` | [VerifierInventoryLookup.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryLookup.md) | [VerifierInventoryLookup_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryLookup_SDD.md) |
| `VerifierInventoryOverlay` | [VerifierInventoryOverlay.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryOverlay.md) | [VerifierInventoryOverlay_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryOverlay_SDD.md) |
| `VerifierInventoryPreview` | [VerifierInventoryPreview.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryPreview.md) | [VerifierInventoryPreview_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryPreview_SDD.md) |
| `VerifierInventorySide` | [VerifierInventorySide.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventorySide.md) | [VerifierInventorySide_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventorySide_SDD.md) |
| `VerifierInventorySlotDiff` | [VerifierInventorySlotDiff.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventorySlotDiff.md) | [VerifierInventorySlotDiff_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventorySlotDiff_SDD.md) |
| `VerifierMismatchMetadata` | [VerifierMismatchMetadata.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierMismatchMetadata.md) | [VerifierMismatchMetadata_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierMismatchMetadata_SDD.md) |
| `VerifierRenderFilter` | [VerifierRenderFilter.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierRenderFilter.md) | [VerifierRenderFilter_SDD.md](main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierRenderFilter_SDD.md) |

### `gui.widgets`

Reusable Litematica-style widgets used by the screens.

| Type | Documentation | Design |
|------|---------------|--------|
| `LvcChangeEntry` | [LvcChangeEntry.md](main/java/me/arnavpmr/lvc/gui/widgets/LvcChangeEntry.md) | [LvcChangeEntry_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/LvcChangeEntry_SDD.md) |
| `LvcChangeViewerView` | [LvcChangeViewerView.md](main/java/me/arnavpmr/lvc/gui/widgets/LvcChangeViewerView.md) | [LvcChangeViewerView_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/LvcChangeViewerView_SDD.md) |
| `WidgetListLvcChangeViewerEntries` | [WidgetListLvcChangeViewerEntries.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetListLvcChangeViewerEntries.md) | [WidgetListLvcChangeViewerEntries_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetListLvcChangeViewerEntries_SDD.md) |
| `WidgetLvcBlockPosEditor` | [WidgetLvcBlockPosEditor.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBlockPosEditor.md) | [WidgetLvcBlockPosEditor_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBlockPosEditor_SDD.md) |
| `WidgetLvcBlockStateDiffTooltip` | [WidgetLvcBlockStateDiffTooltip.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBlockStateDiffTooltip.md) | [WidgetLvcBlockStateDiffTooltip_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBlockStateDiffTooltip_SDD.md) |
| `WidgetLvcBranchActionMenu` | [WidgetLvcBranchActionMenu.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchActionMenu.md) | [WidgetLvcBranchActionMenu_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchActionMenu_SDD.md) |
| `WidgetLvcBranchControls` | [WidgetLvcBranchControls.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchControls.md) | [WidgetLvcBranchControls_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchControls_SDD.md) |
| `WidgetLvcBranchDropdown` | [WidgetLvcBranchDropdown.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchDropdown.md) | [WidgetLvcBranchDropdown_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchDropdown_SDD.md) |
| `WidgetLvcChangeViewerEntry` | [WidgetLvcChangeViewerEntry.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcChangeViewerEntry.md) | [WidgetLvcChangeViewerEntry_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcChangeViewerEntry_SDD.md) |
| `WidgetLvcCommitHistoryEntry` | [WidgetLvcCommitHistoryEntry.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitHistoryEntry.md) | [WidgetLvcCommitHistoryEntry_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitHistoryEntry_SDD.md) |
| `WidgetLvcCommitHistoryList` | [WidgetLvcCommitHistoryList.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitHistoryList.md) | [WidgetLvcCommitHistoryList_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitHistoryList_SDD.md) |
| `WidgetLvcCommitMetadataPanel` | [WidgetLvcCommitMetadataPanel.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitMetadataPanel.md) | [WidgetLvcCommitMetadataPanel_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcCommitMetadataPanel_SDD.md) |
| `WidgetLvcPopupHost` | [WidgetLvcPopupHost.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcPopupHost.md) | [WidgetLvcPopupHost_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcPopupHost_SDD.md) |
| `WidgetLvcProjectRepositoryBrowser` | [WidgetLvcProjectRepositoryBrowser.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectRepositoryBrowser.md) | [WidgetLvcProjectRepositoryBrowser_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectRepositoryBrowser_SDD.md) |
| `WidgetLvcProjectSubRegion` | [WidgetLvcProjectSubRegion.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectSubRegion.md) | [WidgetLvcProjectSubRegion_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectSubRegion_SDD.md) |
| `WidgetLvcProjectSubRegionList` | [WidgetLvcProjectSubRegionList.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectSubRegionList.md) | [WidgetLvcProjectSubRegionList_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectSubRegionList_SDD.md) |
| `WidgetLvcSearchableListDropdown` | [WidgetLvcSearchableListDropdown.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcSearchableListDropdown.md) | [WidgetLvcSearchableListDropdown_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcSearchableListDropdown_SDD.md) |
| `WidgetLvcVerticalScrollbar` | [WidgetLvcVerticalScrollbar.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcVerticalScrollbar.md) | [WidgetLvcVerticalScrollbar_SDD.md](main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcVerticalScrollbar_SDD.md) |

### `gui`

Screens, dialogs, workflows and the project controller.

| Type | Documentation | Design |
|------|---------------|--------|
| `GitmaticaButtonIcons` | [GitmaticaButtonIcons.md](main/java/me/arnavpmr/lvc/gui/GitmaticaButtonIcons.md) | [GitmaticaButtonIcons_SDD.md](main/java/me/arnavpmr/lvc/gui/GitmaticaButtonIcons_SDD.md) |
| `GitmaticaIcons` | [GitmaticaIcons.md](main/java/me/arnavpmr/lvc/gui/GitmaticaIcons.md) | [GitmaticaIcons_SDD.md](main/java/me/arnavpmr/lvc/gui/GitmaticaIcons_SDD.md) |
| `GuiLvcChangeViewer` | [GuiLvcChangeViewer.md](main/java/me/arnavpmr/lvc/gui/GuiLvcChangeViewer.md) | [GuiLvcChangeViewer_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcChangeViewer_SDD.md) |
| `GuiLvcCommitMessageDialog` | [GuiLvcCommitMessageDialog.md](main/java/me/arnavpmr/lvc/gui/GuiLvcCommitMessageDialog.md) | [GuiLvcCommitMessageDialog_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcCommitMessageDialog_SDD.md) |
| `GuiLvcConfigs` | [GuiLvcConfigs.md](main/java/me/arnavpmr/lvc/gui/GuiLvcConfigs.md) | [GuiLvcConfigs_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcConfigs_SDD.md) |
| `GuiLvcConfirmAction` | [GuiLvcConfirmAction.md](main/java/me/arnavpmr/lvc/gui/GuiLvcConfirmAction.md) | [GuiLvcConfirmAction_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcConfirmAction_SDD.md) |
| `GuiLvcDeleteBranchDialog` | [GuiLvcDeleteBranchDialog.md](main/java/me/arnavpmr/lvc/gui/GuiLvcDeleteBranchDialog.md) | [GuiLvcDeleteBranchDialog_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcDeleteBranchDialog_SDD.md) |
| `GuiLvcDeleteVersionDialog` | [GuiLvcDeleteVersionDialog.md](main/java/me/arnavpmr/lvc/gui/GuiLvcDeleteVersionDialog.md) | [GuiLvcDeleteVersionDialog_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcDeleteVersionDialog_SDD.md) |
| `GuiLvcMergeBranchDialog` | [GuiLvcMergeBranchDialog.md](main/java/me/arnavpmr/lvc/gui/GuiLvcMergeBranchDialog.md) | [GuiLvcMergeBranchDialog_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcMergeBranchDialog_SDD.md) |
| `GuiLvcMergeConflictDialog` | [GuiLvcMergeConflictDialog.md](main/java/me/arnavpmr/lvc/gui/GuiLvcMergeConflictDialog.md) | [GuiLvcMergeConflictDialog_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcMergeConflictDialog_SDD.md) |
| `GuiLvcNoticeDialog` | [GuiLvcNoticeDialog.md](main/java/me/arnavpmr/lvc/gui/GuiLvcNoticeDialog.md) | [GuiLvcNoticeDialog_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcNoticeDialog_SDD.md) |
| `GuiLvcPanelDialog` | [GuiLvcPanelDialog.md](main/java/me/arnavpmr/lvc/gui/GuiLvcPanelDialog.md) | [GuiLvcPanelDialog_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcPanelDialog_SDD.md) |
| `GuiLvcProjectBrowser` | [GuiLvcProjectBrowser.md](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectBrowser.md) | [GuiLvcProjectBrowser_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectBrowser_SDD.md) |
| `GuiLvcProjectButtonType` | [GuiLvcProjectButtonType.md](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectButtonType.md) | [GuiLvcProjectButtonType_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectButtonType_SDD.md) |
| `GuiLvcProjectCommandListeners` | [GuiLvcProjectCommandListeners.md](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectCommandListeners.md) | [GuiLvcProjectCommandListeners_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectCommandListeners_SDD.md) |
| `GuiLvcProjectController` | [GuiLvcProjectController.md](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectController.md) | [GuiLvcProjectController_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectController_SDD.md) |
| `GuiLvcProjectEditor` | [GuiLvcProjectEditor.md](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectEditor.md) | [GuiLvcProjectEditor_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectEditor_SDD.md) |
| `GuiLvcProjectManager` | [GuiLvcProjectManager.md](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectManager.md) | [GuiLvcProjectManager_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcProjectManager_SDD.md) |
| `GuiLvcRecoveryDialog` | [GuiLvcRecoveryDialog.md](main/java/me/arnavpmr/lvc/gui/GuiLvcRecoveryDialog.md) | [GuiLvcRecoveryDialog_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcRecoveryDialog_SDD.md) |
| `GuiLvcRenameBranchDialog` | [GuiLvcRenameBranchDialog.md](main/java/me/arnavpmr/lvc/gui/GuiLvcRenameBranchDialog.md) | [GuiLvcRenameBranchDialog_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcRenameBranchDialog_SDD.md) |
| `GuiLvcTextInputDialog` | [GuiLvcTextInputDialog.md](main/java/me/arnavpmr/lvc/gui/GuiLvcTextInputDialog.md) | [GuiLvcTextInputDialog_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcTextInputDialog_SDD.md) |
| `GuiLvcWarningConfirmDialog` | [GuiLvcWarningConfirmDialog.md](main/java/me/arnavpmr/lvc/gui/GuiLvcWarningConfirmDialog.md) | [GuiLvcWarningConfirmDialog_SDD.md](main/java/me/arnavpmr/lvc/gui/GuiLvcWarningConfirmDialog_SDD.md) |
| `LvcAreaWorkflow` | [LvcAreaWorkflow.md](main/java/me/arnavpmr/lvc/gui/LvcAreaWorkflow.md) | [LvcAreaWorkflow_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcAreaWorkflow_SDD.md) |
| `LvcButtonRowLayout` | [LvcButtonRowLayout.md](main/java/me/arnavpmr/lvc/gui/LvcButtonRowLayout.md) | [LvcButtonRowLayout_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcButtonRowLayout_SDD.md) |
| `LvcChangeViewerStateStore` | [LvcChangeViewerStateStore.md](main/java/me/arnavpmr/lvc/gui/LvcChangeViewerStateStore.md) | [LvcChangeViewerStateStore_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcChangeViewerStateStore_SDD.md) |
| `LvcCheckoutWorkflow` | [LvcCheckoutWorkflow.md](main/java/me/arnavpmr/lvc/gui/LvcCheckoutWorkflow.md) | [LvcCheckoutWorkflow_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcCheckoutWorkflow_SDD.md) |
| `LvcCreateProjectAction` | [LvcCreateProjectAction.md](main/java/me/arnavpmr/lvc/gui/LvcCreateProjectAction.md) | [LvcCreateProjectAction_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcCreateProjectAction_SDD.md) |
| `LvcGuiMessages` | [LvcGuiMessages.md](main/java/me/arnavpmr/lvc/gui/LvcGuiMessages.md) | [LvcGuiMessages_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcGuiMessages_SDD.md) |
| `LvcGuiText` | [LvcGuiText.md](main/java/me/arnavpmr/lvc/gui/LvcGuiText.md) | [LvcGuiText_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcGuiText_SDD.md) |
| `LvcHotkeyActions` | [LvcHotkeyActions.md](main/java/me/arnavpmr/lvc/gui/LvcHotkeyActions.md) | [LvcHotkeyActions_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcHotkeyActions_SDD.md) |
| `LvcInterruptedOperationPrompts` | [LvcInterruptedOperationPrompts.md](main/java/me/arnavpmr/lvc/gui/LvcInterruptedOperationPrompts.md) | [LvcInterruptedOperationPrompts_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcInterruptedOperationPrompts_SDD.md) |
| `LvcMergeWorkflow` | [LvcMergeWorkflow.md](main/java/me/arnavpmr/lvc/gui/LvcMergeWorkflow.md) | [LvcMergeWorkflow_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcMergeWorkflow_SDD.md) |
| `LvcOperationCoordinator` | [LvcOperationCoordinator.md](main/java/me/arnavpmr/lvc/gui/LvcOperationCoordinator.md) | [LvcOperationCoordinator_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcOperationCoordinator_SDD.md) |
| `LvcProjectRecoveryWorkflow` | [LvcProjectRecoveryWorkflow.md](main/java/me/arnavpmr/lvc/gui/LvcProjectRecoveryWorkflow.md) | [LvcProjectRecoveryWorkflow_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcProjectRecoveryWorkflow_SDD.md) |
| `LvcSchematicPlacementRowActions` | [LvcSchematicPlacementRowActions.md](main/java/me/arnavpmr/lvc/gui/LvcSchematicPlacementRowActions.md) | [LvcSchematicPlacementRowActions_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcSchematicPlacementRowActions_SDD.md) |
| `LvcScrollbarMath` | [LvcScrollbarMath.md](main/java/me/arnavpmr/lvc/gui/LvcScrollbarMath.md) | [LvcScrollbarMath_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcScrollbarMath_SDD.md) |
| `LvcVerifierStartWorkflow` | [LvcVerifierStartWorkflow.md](main/java/me/arnavpmr/lvc/gui/LvcVerifierStartWorkflow.md) | [LvcVerifierStartWorkflow_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcVerifierStartWorkflow_SDD.md) |
| `LvcVersionDeleteWorkflow` | [LvcVersionDeleteWorkflow.md](main/java/me/arnavpmr/lvc/gui/LvcVersionDeleteWorkflow.md) | [LvcVersionDeleteWorkflow_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcVersionDeleteWorkflow_SDD.md) |
| `LvcVersionWorkflow` | [LvcVersionWorkflow.md](main/java/me/arnavpmr/lvc/gui/LvcVersionWorkflow.md) | [LvcVersionWorkflow_SDD.md](main/java/me/arnavpmr/lvc/gui/LvcVersionWorkflow_SDD.md) |

### `mixin`

Mixin hooks into Litematica and Minecraft.

| Type | Documentation | Design |
|------|---------------|--------|
| `MixinAbstractContainerScreenInventory` | [MixinAbstractContainerScreenInventory.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinAbstractContainerScreenInventory.md) | [MixinAbstractContainerScreenInventory_SDD.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinAbstractContainerScreenInventory_SDD.md) |
| `MixinBlockMismatchInfo` | [MixinBlockMismatchInfo.md](main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinBlockMismatchInfo.md) | [MixinBlockMismatchInfo_SDD.md](main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinBlockMismatchInfo_SDD.md) |
| `MixinChunkRendererSchematicVbo` | [MixinChunkRendererSchematicVbo.md](main/java/me/arnavpmr/lvc/mixin/render/MixinChunkRendererSchematicVbo.md) | [MixinChunkRendererSchematicVbo_SDD.md](main/java/me/arnavpmr/lvc/mixin/render/MixinChunkRendererSchematicVbo_SDD.md) |
| `MixinClientPacketListenerInventory` | [MixinClientPacketListenerInventory.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinClientPacketListenerInventory.md) | [MixinClientPacketListenerInventory_SDD.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinClientPacketListenerInventory_SDD.md) |
| `MixinEntityDataManager` | [MixinEntityDataManager.md](main/java/me/arnavpmr/lvc/mixin/lifecycle/MixinEntityDataManager.md) | [MixinEntityDataManager_SDD.md](main/java/me/arnavpmr/lvc/mixin/lifecycle/MixinEntityDataManager_SDD.md) |
| `MixinGuiGraphicsExtractorVerifierInventory` | [MixinGuiGraphicsExtractorVerifierInventory.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinGuiGraphicsExtractorVerifierInventory.md) | [MixinGuiGraphicsExtractorVerifierInventory_SDD.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinGuiGraphicsExtractorVerifierInventory_SDD.md) |
| `MixinGuiMainMenu` | [MixinGuiMainMenu.md](main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiMainMenu.md) | [MixinGuiMainMenu_SDD.md](main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiMainMenu_SDD.md) |
| `MixinGuiRendererVerifierInventory` | [MixinGuiRendererVerifierInventory.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinGuiRendererVerifierInventory.md) | [MixinGuiRendererVerifierInventory_SDD.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinGuiRendererVerifierInventory_SDD.md) |
| `MixinGuiSchematicSaveBase` | [MixinGuiSchematicSaveBase.md](main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiSchematicSaveBase.md) | [MixinGuiSchematicSaveBase_SDD.md](main/java/me/arnavpmr/lvc/mixin/gui/MixinGuiSchematicSaveBase_SDD.md) |
| `MixinInventoryOverlayVerifierEmptySlots` | [MixinInventoryOverlayVerifierEmptySlots.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinInventoryOverlayVerifierEmptySlots.md) | [MixinInventoryOverlayVerifierEmptySlots_SDD.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinInventoryOverlayVerifierEmptySlots_SDD.md) |
| `MixinInventoryOverlayVerifierInventory` | [MixinInventoryOverlayVerifierInventory.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinInventoryOverlayVerifierInventory.md) | [MixinInventoryOverlayVerifierInventory_SDD.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinInventoryOverlayVerifierInventory_SDD.md) |
| `MixinKeyCallbackHotkeys` | [MixinKeyCallbackHotkeys.md](main/java/me/arnavpmr/lvc/mixin/hotkey/MixinKeyCallbackHotkeys.md) | [MixinKeyCallbackHotkeys_SDD.md](main/java/me/arnavpmr/lvc/mixin/hotkey/MixinKeyCallbackHotkeys_SDD.md) |
| `MixinMinecraftGui` | [MixinMinecraftGui.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinMinecraftGui.md) | [MixinMinecraftGui_SDD.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinMinecraftGui_SDD.md) |
| `MixinMultiPlayerGameModeInventory` | [MixinMultiPlayerGameModeInventory.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinMultiPlayerGameModeInventory.md) | [MixinMultiPlayerGameModeInventory_SDD.md](main/java/me/arnavpmr/lvc/mixin/inventory/MixinMultiPlayerGameModeInventory_SDD.md) |
| `MixinOverlayRenderer` | [MixinOverlayRenderer.md](main/java/me/arnavpmr/lvc/mixin/render/MixinOverlayRenderer.md) | [MixinOverlayRenderer_SDD.md](main/java/me/arnavpmr/lvc/mixin/render/MixinOverlayRenderer_SDD.md) |
| `MixinPlacementManagerTask` | [MixinPlacementManagerTask.md](main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTask.md) | [MixinPlacementManagerTask_SDD.md](main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTask_SDD.md) |
| `MixinPlacementManagerTaskRebuild` | [MixinPlacementManagerTaskRebuild.md](main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTaskRebuild.md) | [MixinPlacementManagerTaskRebuild_SDD.md](main/java/me/arnavpmr/lvc/mixin/placement/MixinPlacementManagerTaskRebuild_SDD.md) |
| `MixinSchematicVerifier` | [MixinSchematicVerifier.md](main/java/me/arnavpmr/lvc/mixin/verifier/MixinSchematicVerifier.md) | [MixinSchematicVerifier_SDD.md](main/java/me/arnavpmr/lvc/mixin/verifier/MixinSchematicVerifier_SDD.md) |
| `MixinServuxLitematicaHandler` | [MixinServuxLitematicaHandler.md](main/java/me/arnavpmr/lvc/mixin/network/MixinServuxLitematicaHandler.md) | [MixinServuxLitematicaHandler_SDD.md](main/java/me/arnavpmr/lvc/mixin/network/MixinServuxLitematicaHandler_SDD.md) |
| `MixinTaskScheduler` | [MixinTaskScheduler.md](main/java/me/arnavpmr/lvc/mixin/task/MixinTaskScheduler.md) | [MixinTaskScheduler_SDD.md](main/java/me/arnavpmr/lvc/mixin/task/MixinTaskScheduler_SDD.md) |
| `MixinWidgetSchematicEntry` | [MixinWidgetSchematicEntry.md](main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinWidgetSchematicEntry.md) | [MixinWidgetSchematicEntry_SDD.md](main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinWidgetSchematicEntry_SDD.md) |
| `MixinWidgetSchematicPlacement` | [MixinWidgetSchematicPlacement.md](main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinWidgetSchematicPlacement.md) | [MixinWidgetSchematicPlacement_SDD.md](main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinWidgetSchematicPlacement_SDD.md) |
| `MixinWorldRendererSchematic` | [MixinWorldRendererSchematic.md](main/java/me/arnavpmr/lvc/mixin/render/MixinWorldRendererSchematic.md) | [MixinWorldRendererSchematic_SDD.md](main/java/me/arnavpmr/lvc/mixin/render/MixinWorldRendererSchematic_SDD.md) |
| `PlacementManagerDaemonAccess` | [PlacementManagerDaemonAccess.md](main/java/me/arnavpmr/lvc/mixin/access/PlacementManagerDaemonAccess.md) | [PlacementManagerDaemonAccess_SDD.md](main/java/me/arnavpmr/lvc/mixin/access/PlacementManagerDaemonAccess_SDD.md) |

### `integration tests`

Integration tests and shared fixtures.

| Type | Documentation | Design |
|------|---------------|--------|
| `FakeWorldReader` | [FakeWorldReader.md](integrationTest/java/me/arnavpmr/lvc/FakeWorldReader.md) | [FakeWorldReader_SDD.md](integrationTest/java/me/arnavpmr/lvc/FakeWorldReader_SDD.md) |
| `IntegrationTestSupport` | [IntegrationTestSupport.md](integrationTest/java/me/arnavpmr/lvc/IntegrationTestSupport.md) | [IntegrationTestSupport_SDD.md](integrationTest/java/me/arnavpmr/lvc/IntegrationTestSupport_SDD.md) |
| `LvcBlockInspectionIntegrationTest` | [LvcBlockInspectionIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcBlockInspectionIntegrationTest.md) | [LvcBlockInspectionIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcBlockInspectionIntegrationTest_SDD.md) |
| `LvcBranchIntegrationTest` | [LvcBranchIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcBranchIntegrationTest.md) | [LvcBranchIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcBranchIntegrationTest_SDD.md) |
| `LvcCheckoutUndoIntegrationTest` | [LvcCheckoutUndoIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcCheckoutUndoIntegrationTest.md) | [LvcCheckoutUndoIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcCheckoutUndoIntegrationTest_SDD.md) |
| `LvcFriendlyErrorsIntegrationTest` | [LvcFriendlyErrorsIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcFriendlyErrorsIntegrationTest.md) | [LvcFriendlyErrorsIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcFriendlyErrorsIntegrationTest_SDD.md) |
| `LvcIntegrationFixtures` | [LvcIntegrationFixtures.md](integrationTest/java/me/arnavpmr/lvc/LvcIntegrationFixtures.md) | [LvcIntegrationFixtures_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcIntegrationFixtures_SDD.md) |
| `LvcIntegrationTestSuite` | [LvcIntegrationTestSuite.md](integrationTest/java/me/arnavpmr/lvc/LvcIntegrationTestSuite.md) | [LvcIntegrationTestSuite_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcIntegrationTestSuite_SDD.md) |
| `LvcMergeIntegrationTest` | [LvcMergeIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcMergeIntegrationTest.md) | [LvcMergeIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcMergeIntegrationTest_SDD.md) |
| `LvcOperationRecoveryIntegrationTest` | [LvcOperationRecoveryIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcOperationRecoveryIntegrationTest.md) | [LvcOperationRecoveryIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcOperationRecoveryIntegrationTest_SDD.md) |
| `LvcProjectRepositoryIntegrationTest` | [LvcProjectRepositoryIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcProjectRepositoryIntegrationTest.md) | [LvcProjectRepositoryIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcProjectRepositoryIntegrationTest_SDD.md) |
| `LvcRemoteSparsePlannerIntegrationTest` | [LvcRemoteSparsePlannerIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcRemoteSparsePlannerIntegrationTest.md) | [LvcRemoteSparsePlannerIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcRemoteSparsePlannerIntegrationTest_SDD.md) |
| `LvcRepositoryIntegrationTest` | [LvcRepositoryIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcRepositoryIntegrationTest.md) | [LvcRepositoryIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcRepositoryIntegrationTest_SDD.md) |
| `LvcRepositoryTestSupport` | [LvcRepositoryTestSupport.md](integrationTest/java/me/arnavpmr/lvc/LvcRepositoryTestSupport.md) | [LvcRepositoryTestSupport_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcRepositoryTestSupport_SDD.md) |
| `LvcSemanticCaptureScanIntegrationTest` | [LvcSemanticCaptureScanIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticCaptureScanIntegrationTest.md) | [LvcSemanticCaptureScanIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticCaptureScanIntegrationTest_SDD.md) |
| `LvcSemanticChunkStorageIntegrationTest` | [LvcSemanticChunkStorageIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticChunkStorageIntegrationTest.md) | [LvcSemanticChunkStorageIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticChunkStorageIntegrationTest_SDD.md) |
| `LvcSemanticManifestIntegrationTest` | [LvcSemanticManifestIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticManifestIntegrationTest.md) | [LvcSemanticManifestIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticManifestIntegrationTest_SDD.md) |
| `LvcSemanticOverlayCacheIntegrationTest` | [LvcSemanticOverlayCacheIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticOverlayCacheIntegrationTest.md) | [LvcSemanticOverlayCacheIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticOverlayCacheIntegrationTest_SDD.md) |
| `LvcSemanticRepositoryLifecycleIntegrationTest` | [LvcSemanticRepositoryLifecycleIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticRepositoryLifecycleIntegrationTest.md) | [LvcSemanticRepositoryLifecycleIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticRepositoryLifecycleIntegrationTest_SDD.md) |
| `LvcSemanticSchematicIntegrationTest` | [LvcSemanticSchematicIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticSchematicIntegrationTest.md) | [LvcSemanticSchematicIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticSchematicIntegrationTest_SDD.md) |
| `LvcSemanticStorageIntegrationTest` | [LvcSemanticStorageIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticStorageIntegrationTest.md) | [LvcSemanticStorageIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticStorageIntegrationTest_SDD.md) |
| `LvcSemanticTestSupport` | [LvcSemanticTestSupport.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticTestSupport.md) | [LvcSemanticTestSupport_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcSemanticTestSupport_SDD.md) |
| `LvcSpatialDiffGroupsIntegrationTest` | [LvcSpatialDiffGroupsIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/diff/LvcSpatialDiffGroupsIntegrationTest.md) | [LvcSpatialDiffGroupsIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/diff/LvcSpatialDiffGroupsIntegrationTest_SDD.md) |
| `LvcTaskEpochAssertions` | [LvcTaskEpochAssertions.md](integrationTest/java/me/arnavpmr/lvc/task/LvcTaskEpochAssertions.md) | [LvcTaskEpochAssertions_SDD.md](integrationTest/java/me/arnavpmr/lvc/task/LvcTaskEpochAssertions_SDD.md) |
| `LvcTaskRegistryIntegrationTest` | [LvcTaskRegistryIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcTaskRegistryIntegrationTest.md) | [LvcTaskRegistryIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcTaskRegistryIntegrationTest_SDD.md) |
| `LvcVerifierHiddenMismatchIntegrationTest` | [LvcVerifierHiddenMismatchIntegrationTest.md](integrationTest/java/fi/dy/masa/litematica/schematic/verifier/LvcVerifierHiddenMismatchIntegrationTest.md) | [LvcVerifierHiddenMismatchIntegrationTest_SDD.md](integrationTest/java/fi/dy/masa/litematica/schematic/verifier/LvcVerifierHiddenMismatchIntegrationTest_SDD.md) |
| `LvcVerifierStartGuardIntegrationTest` | [LvcVerifierStartGuardIntegrationTest.md](integrationTest/java/me/arnavpmr/lvc/LvcVerifierStartGuardIntegrationTest.md) | [LvcVerifierStartGuardIntegrationTest_SDD.md](integrationTest/java/me/arnavpmr/lvc/LvcVerifierStartGuardIntegrationTest_SDD.md) |
