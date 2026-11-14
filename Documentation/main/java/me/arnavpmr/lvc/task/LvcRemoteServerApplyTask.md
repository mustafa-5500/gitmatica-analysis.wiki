# LvcRemoteServerApplyTask

> **Software Detailed Documentation:** [LvcRemoteServerApplyTask_SDD.md](./LvcRemoteServerApplyTask_SDD.md)  
> **Source File:** [LvcRemoteServerApplyTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcRemoteServerApplyTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcRemoteServerApplyTask (Constructor)](#lvcremoteserverapplytask-constructor)
- [checkout (no cleanup candidates)](#checkout-no-cleanup-candidates)
- [checkout (with cleanup candidates)](#checkout-with-cleanup-candidates)
- [discard](#discard)
- [clear](#clear)
- [deleteVersion](#deleteversion)
- [merge](#merge)
- [validateRemoteApplyReady](#validateremoteapplyready)
- [init](#init)
- [step](#step)
- [shouldContinueWithinTick](#shouldcontinuewithintick)
- [result](#result)
- [stop](#stop)
- [updateProgressHud](#updateprogresshud)
- [preparePlacementState](#prepareplacementstate)
- [validateCommandClearReadableIfNeeded](#validatecommandclearreadableifneeded)
- [shouldBuildSparseTargetSchematic](#shouldbuildsparsetargetschematic)
- [sparseSkippedBlocks](#sparseskippedblocks)
- [processRemotePaste](#processremotepaste)
- [validateRemoteBackendReady](#validateremotebackendready)
- [hasGamemasterCommandPermission](#hasgamemastercommandpermission)
- [writeJournalAndMoveGit](#writejournalandmovegit)
- [writeJournalIfNeeded](#writejournalifneeded)
- [finishRemoteApply](#finishremoteapply)
- [sendServuxPaste](#sendservuxpaste)
- [prepareServuxPastePayloadIfNeeded](#prepareservuxpastepayloadifneeded)
- [completeServuxPastePayloadIfReady](#completeservuxpastepayloadifready)
- [createServuxPastePayload](#createservuxpastepayload)
- [createServuxPastePlacement](#createservuxpasteplacement)
- [servuxPasteMaxInlineBytes](#servuxpastemaxinlinebytes)
- [unwrapServuxPayloadException](#unwrapservuxpayloadexception)
- [syncServuxClientShadow](#syncservuxclientshadow)
- [scheduleCommandPaste](#schedulecommandpaste)
- [processSparseCommandMutations](#processsparsecommandmutations)
- [prepareSparseCommandMutationCommands](#preparesparsecommandmutationcommands)
- [enqueueCommandMutation](#enqueuecommandmutation)
- [ensureCommandFeedbackReady](#ensurecommandfeedbackready)
- [checkCommandMutationFeedbackGameRuleState](#checkcommandmutationfeedbackgamerulestate)
- [sendQueuedCommandMutationCommands](#sendqueuedcommandmutationcommands)
- [restoreCommandFeedback](#restorecommandfeedback)
- [removeCommandFeedbackListener](#removecommandfeedbacklistener)
- [stripUnsupportedCommandPayloads](#stripunsupportedcommandpayloads)
- [prepareEntityCleanupCommands](#prepareentitycleanupcommands)
- [prepareFurnaceXpCleanupCommands](#preparefurnacexpcleanupcommands)
- [prepareCandidateFurnaceXpCleanupCommands](#preparecandidatefurnacexpcleanupcommands)
- [furnaceXpCleanupComplete](#furnacexpcleanupcomplete)
- [furnaceXpCleanupWorkUnits](#furnacexpcleanupworkunits)
- [furnaceXpCleanupSource](#furnacexpcleanupsource)
- [activeFurnaceXpCleanupCandidates](#activefurnacexpcleanupcandidates)
- [enqueueFurnaceRecipesUsedCleanupCommand](#enqueuefurnacerecipesusedcleanupcommand)
- [isFurnaceLike](#isfurnacelike)
- [enqueueVoidEntityCleanupCommands](#enqueuevoidentitycleanupcommands)
- [sendQueuedCleanupCommands](#sendqueuedcleanupcommands)
- [writeAndReloadTempSchematic](#writeandreloadtempschematic)
- [resolveTargetCommit](#resolvetargetcommit)
- [capturePreviousHead](#captureprevioushead)
- [readCommitObject](#readcommitobject)
- [requireRepository](#requirerepository)
- [requireBuildSession](#requirebuildsession)
- [requireTargetCommit](#requiretargetcommit)
- [requireBackend](#requirebackend)
- [requireManifest](#requiremanifest)
- [requireSiteId](#requiresiteid)
- [requirePlacement](#requireplacement)
- [requireCleanupPlan](#requirecleanupplan)
- [requireOrigin](#requireorigin)
- [targetCommitName](#targetcommitname)
- [remotePlacementName](#remoteplacementname)
- [restoreCommandConfig](#restorecommandconfig)
- [cleanupCommandPlacement](#cleanupcommandplacement)
- [ServuxPastePayload (class)](#servuxpastepayload-class)
- [ServuxPastePayload (Constructor)](#servuxpastepayload-constructor)
- [sendNextBatch](#sendnextbatch)
- [isComplete](#iscomplete)
- [release](#release)
- [nbtBytes](#nbtbytes)
- [maxInlineBytes](#maxinlinebytes)
- [encodedBytes](#encodedbytes)
- [sentBytes](#sentbytes)
- [totalSlices](#totalslices)
- [sentSlices](#sentslices)
- [ClientSchematicShadowSync (class)](#clientschematicshadowsync-class)
- [ClientSchematicShadowSync (Constructor)](#clientschematicshadowsync-constructor)
- [processNextBatch](#processnextbatch)
- [applyTargetBlock](#applytargetblock)
- [advance](#advance)
- [refreshRenderState](#refreshrenderstate)
- [chunkKey](#chunkkey)
- [chunkKeyX](#chunkkeyx)
- [chunkKeyZ](#chunkkeyz)
- [statesEquivalent](#statesequivalent)
- [regionCount](#regioncount)
- [processedVolume](#processedvolume)
- [totalVolume](#totalvolume)
- [pastedBlocks](#pastedblocks)
- [changedBlocks](#changedblocks)
- [skippedStructureVoid](#skippedstructurevoid)
- [skippedUnloaded](#skippedunloaded)
- [renderSectionCount](#rendersectioncount)
- [renderChunkCount](#renderchunkcount)
- [Mode (enum)](#mode-enum)
- [Mode (Constructor)](#mode-constructor)
- [Phase (enum)](#phase-enum)
- [Phase (Constructor)](#phase-constructor)
- [Result (record)](#result-record)
- [See Also](#see-also)


## Usage

`LvcRemoteServerApplyTask` is the apply engine for Gitmatica operations on a multiplayer world, where the client cannot write blocks directly. The factory methods `checkout`, `discard`, `clear`, `deleteVersion` and `merge` wrap one `LvcRemoteApplyRequest` variant each, and `validateRemoteApplyReady` is the pre-flight gate callers run before creating a task. A task is handed to Litematica's task scheduler, which calls `init()` once and then `step()` in tick slices; it rebuilds the target schematic from the commit, writes the operation journal, moves Git, clears entities and furnace XP with commands, then either sends a Servux paste packet or falls back to per-block commands, and finally mirrors the result into the client level when Servux was used. Construction requires a non-singleplayer `Level` on the client thread, and the operation requires `Permissions.COMMANDS_GAMEMASTER` on the server because entity cleanup and the command fallback both send commands.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRemoteServerApplyTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcRemoteServerApplyTask.java
skinparam packageStyle rectangle

rectangle "LvcRemoteServerApplyTask.java" <<FileLevel>> as file_LvcRemoteServerApplyTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRemoteServerApplyTask {
    component "LvcRemoteServerApplyTask.java::<b>ClientSchematicShadowSync()</b>" <<FunctionLevel>> as m_1
    component "LvcRemoteServerApplyTask.java::<b>ICompletionListener()</b>" <<FunctionLevel>> as m_2
    component "LvcRemoteServerApplyTask.java::<b>LvcRemoteServerApplyTask()</b>" <<FunctionLevel>> as m_3
    component "LvcRemoteServerApplyTask.java::<b>Result()</b>" <<FunctionLevel>> as m_4
    component "LvcRemoteServerApplyTask.java::<b>ServuxPastePayload()</b>" <<FunctionLevel>> as m_5
    component "LvcRemoteServerApplyTask.java::<b>activeFurnaceXpCleanupCandidates()</b>" <<FunctionLevel>> as m_6
    component "LvcRemoteServerApplyTask.java::<b>advance()</b>" <<FunctionLevel>> as m_7
    component "LvcRemoteServerApplyTask.java::<b>applyTargetBlock()</b>" <<FunctionLevel>> as m_8
    component "LvcRemoteServerApplyTask.java::<b>capturePreviousHead()</b>" <<FunctionLevel>> as m_9
    component "LvcRemoteServerApplyTask.java::<b>changedBlocks()</b>" <<FunctionLevel>> as m_10
    component "LvcRemoteServerApplyTask.java::<b>checkCommandMutationFeedbackGameRuleState()</b>" <<FunctionLevel>> as m_11
    component "LvcRemoteServerApplyTask.java::<b>checkout()</b>" <<FunctionLevel>> as m_12
    component "LvcRemoteServerApplyTask.java::<b>chunkKey()</b>" <<FunctionLevel>> as m_13
    component "LvcRemoteServerApplyTask.java::<b>chunkKeyX()</b>" <<FunctionLevel>> as m_14
    component "LvcRemoteServerApplyTask.java::<b>chunkKeyZ()</b>" <<FunctionLevel>> as m_15
    component "LvcRemoteServerApplyTask.java::<b>cleanupCommandPlacement()</b>" <<FunctionLevel>> as m_16
    component "LvcRemoteServerApplyTask.java::<b>clear()</b>" <<FunctionLevel>> as m_17
    component "LvcRemoteServerApplyTask.java::<b>completeServuxPastePayloadIfReady()</b>" <<FunctionLevel>> as m_18
    component "LvcRemoteServerApplyTask.java::<b>createServuxPastePayload()</b>" <<FunctionLevel>> as m_19
    component "LvcRemoteServerApplyTask.java::<b>createServuxPastePlacement()</b>" <<FunctionLevel>> as m_20
    component "LvcRemoteServerApplyTask.java::<b>deleteVersion()</b>" <<FunctionLevel>> as m_21
    component "LvcRemoteServerApplyTask.java::<b>discard()</b>" <<FunctionLevel>> as m_22
    component "LvcRemoteServerApplyTask.java::<b>encodedBytes()</b>" <<FunctionLevel>> as m_23
    component "LvcRemoteServerApplyTask.java::<b>enqueueCommandMutation()</b>" <<FunctionLevel>> as m_24
    component "LvcRemoteServerApplyTask.java::<b>enqueueFurnaceRecipesUsedCleanupCommand()</b>" <<FunctionLevel>> as m_25
    component "LvcRemoteServerApplyTask.java::<b>enqueueVoidEntityCleanupCommands()</b>" <<FunctionLevel>> as m_26
    component "LvcRemoteServerApplyTask.java::<b>ensureCommandFeedbackReady()</b>" <<FunctionLevel>> as m_27
    component "LvcRemoteServerApplyTask.java::<b>finishRemoteApply()</b>" <<FunctionLevel>> as m_28
    component "LvcRemoteServerApplyTask.java::<b>furnaceXpCleanupComplete()</b>" <<FunctionLevel>> as m_29
    component "LvcRemoteServerApplyTask.java::<b>furnaceXpCleanupSource()</b>" <<FunctionLevel>> as m_30
    component "LvcRemoteServerApplyTask.java::<b>furnaceXpCleanupWorkUnits()</b>" <<FunctionLevel>> as m_31
    component "LvcRemoteServerApplyTask.java::<b>hasGamemasterCommandPermission()</b>" <<FunctionLevel>> as m_32
    component "LvcRemoteServerApplyTask.java::<b>init()</b>" <<FunctionLevel>> as m_33
    component "LvcRemoteServerApplyTask.java::<b>isComplete()</b>" <<FunctionLevel>> as m_34
    component "LvcRemoteServerApplyTask.java::<b>isFurnaceLike()</b>" <<FunctionLevel>> as m_35
    component "LvcRemoteServerApplyTask.java::<b>maxInlineBytes()</b>" <<FunctionLevel>> as m_36
    component "LvcRemoteServerApplyTask.java::<b>merge()</b>" <<FunctionLevel>> as m_37
    component "LvcRemoteServerApplyTask.java::<b>nbtBytes()</b>" <<FunctionLevel>> as m_38
    component "LvcRemoteServerApplyTask.java::<b>onTaskAborted()</b>" <<FunctionLevel>> as m_39
    component "LvcRemoteServerApplyTask.java::<b>onTaskCompleted()</b>" <<FunctionLevel>> as m_40
    component "LvcRemoteServerApplyTask.java::<b>pastedBlocks()</b>" <<FunctionLevel>> as m_41
    component "LvcRemoteServerApplyTask.java::<b>prepareCandidateFurnaceXpCleanupCommands()</b>" <<FunctionLevel>> as m_42
    component "LvcRemoteServerApplyTask.java::<b>prepareEntityCleanupCommands()</b>" <<FunctionLevel>> as m_43
    component "LvcRemoteServerApplyTask.java::<b>prepareFurnaceXpCleanupCommands()</b>" <<FunctionLevel>> as m_44
    component "LvcRemoteServerApplyTask.java::<b>preparePlacementState()</b>" <<FunctionLevel>> as m_45
    component "LvcRemoteServerApplyTask.java::<b>prepareServuxPastePayloadIfNeeded()</b>" <<FunctionLevel>> as m_46
    component "LvcRemoteServerApplyTask.java::<b>prepareSparseCommandMutationCommands()</b>" <<FunctionLevel>> as m_47
    component "LvcRemoteServerApplyTask.java::<b>processNextBatch()</b>" <<FunctionLevel>> as m_48
    component "LvcRemoteServerApplyTask.java::<b>processRemotePaste()</b>" <<FunctionLevel>> as m_49
    component "LvcRemoteServerApplyTask.java::<b>processSparseCommandMutations()</b>" <<FunctionLevel>> as m_50
    component "LvcRemoteServerApplyTask.java::<b>processedVolume()</b>" <<FunctionLevel>> as m_51
    component "LvcRemoteServerApplyTask.java::<b>readCommitObject()</b>" <<FunctionLevel>> as m_52
    component "LvcRemoteServerApplyTask.java::<b>refreshRenderState()</b>" <<FunctionLevel>> as m_53
    component "LvcRemoteServerApplyTask.java::<b>regionCount()</b>" <<FunctionLevel>> as m_54
    component "LvcRemoteServerApplyTask.java::<b>release()</b>" <<FunctionLevel>> as m_55
    component "LvcRemoteServerApplyTask.java::<b>remotePlacementName()</b>" <<FunctionLevel>> as m_56
    component "LvcRemoteServerApplyTask.java::<b>removeCommandFeedbackListener()</b>" <<FunctionLevel>> as m_57
    component "LvcRemoteServerApplyTask.java::<b>renderChunkCount()</b>" <<FunctionLevel>> as m_58
    component "LvcRemoteServerApplyTask.java::<b>renderSectionCount()</b>" <<FunctionLevel>> as m_59
    component "LvcRemoteServerApplyTask.java::<b>requireBackend()</b>" <<FunctionLevel>> as m_60
    component "LvcRemoteServerApplyTask.java::<b>requireBuildSession()</b>" <<FunctionLevel>> as m_61
    component "LvcRemoteServerApplyTask.java::<b>requireCleanupPlan()</b>" <<FunctionLevel>> as m_62
    component "LvcRemoteServerApplyTask.java::<b>requireManifest()</b>" <<FunctionLevel>> as m_63
    component "LvcRemoteServerApplyTask.java::<b>requireOrigin()</b>" <<FunctionLevel>> as m_64
    component "LvcRemoteServerApplyTask.java::<b>requirePlacement()</b>" <<FunctionLevel>> as m_65
    component "LvcRemoteServerApplyTask.java::<b>requireRepository()</b>" <<FunctionLevel>> as m_66
    component "LvcRemoteServerApplyTask.java::<b>requireSiteId()</b>" <<FunctionLevel>> as m_67
    component "LvcRemoteServerApplyTask.java::<b>requireTargetCommit()</b>" <<FunctionLevel>> as m_68
    component "LvcRemoteServerApplyTask.java::<b>resolveTargetCommit()</b>" <<FunctionLevel>> as m_69
    component "LvcRemoteServerApplyTask.java::<b>restoreCommandConfig()</b>" <<FunctionLevel>> as m_70
    component "LvcRemoteServerApplyTask.java::<b>restoreCommandFeedback()</b>" <<FunctionLevel>> as m_71
    component "LvcRemoteServerApplyTask.java::<b>result()</b>" <<FunctionLevel>> as m_72
    component "LvcRemoteServerApplyTask.java::<b>scheduleCommandPaste()</b>" <<FunctionLevel>> as m_73
    component "LvcRemoteServerApplyTask.java::<b>sendNextBatch()</b>" <<FunctionLevel>> as m_74
    component "LvcRemoteServerApplyTask.java::<b>sendQueuedCleanupCommands()</b>" <<FunctionLevel>> as m_75
    component "LvcRemoteServerApplyTask.java::<b>sendQueuedCommandMutationCommands()</b>" <<FunctionLevel>> as m_76
    component "LvcRemoteServerApplyTask.java::<b>sendServuxPaste()</b>" <<FunctionLevel>> as m_77
    component "LvcRemoteServerApplyTask.java::<b>sentBytes()</b>" <<FunctionLevel>> as m_78
    component "LvcRemoteServerApplyTask.java::<b>sentSlices()</b>" <<FunctionLevel>> as m_79
    component "LvcRemoteServerApplyTask.java::<b>servuxPasteMaxInlineBytes()</b>" <<FunctionLevel>> as m_80
    component "LvcRemoteServerApplyTask.java::<b>shouldBuildSparseTargetSchematic()</b>" <<FunctionLevel>> as m_81
    component "LvcRemoteServerApplyTask.java::<b>shouldContinueWithinTick()</b>" <<FunctionLevel>> as m_82
    component "LvcRemoteServerApplyTask.java::<b>skippedStructureVoid()</b>" <<FunctionLevel>> as m_83
    component "LvcRemoteServerApplyTask.java::<b>skippedUnloaded()</b>" <<FunctionLevel>> as m_84
    component "LvcRemoteServerApplyTask.java::<b>sparseSkippedBlocks()</b>" <<FunctionLevel>> as m_85
    component "LvcRemoteServerApplyTask.java::<b>statesEquivalent()</b>" <<FunctionLevel>> as m_86
    component "LvcRemoteServerApplyTask.java::<b>step()</b>" <<FunctionLevel>> as m_87
    component "LvcRemoteServerApplyTask.java::<b>stop()</b>" <<FunctionLevel>> as m_88
    component "LvcRemoteServerApplyTask.java::<b>stripUnsupportedCommandPayloads()</b>" <<FunctionLevel>> as m_89
    component "LvcRemoteServerApplyTask.java::<b>syncServuxClientShadow()</b>" <<FunctionLevel>> as m_90
    component "LvcRemoteServerApplyTask.java::<b>targetCommitName()</b>" <<FunctionLevel>> as m_91
    component "LvcRemoteServerApplyTask.java::<b>totalSlices()</b>" <<FunctionLevel>> as m_92
    component "LvcRemoteServerApplyTask.java::<b>totalVolume()</b>" <<FunctionLevel>> as m_93
    component "LvcRemoteServerApplyTask.java::<b>unwrapServuxPayloadException()</b>" <<FunctionLevel>> as m_94
    component "LvcRemoteServerApplyTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_95
    component "LvcRemoteServerApplyTask.java::<b>validateCommandClearReadableIfNeeded()</b>" <<FunctionLevel>> as m_96
    component "LvcRemoteServerApplyTask.java::<b>validateRemoteApplyReady()</b>" <<FunctionLevel>> as m_97
    component "LvcRemoteServerApplyTask.java::<b>validateRemoteBackendReady()</b>" <<FunctionLevel>> as m_98
    component "LvcRemoteServerApplyTask.java::<b>writeAndReloadTempSchematic()</b>" <<FunctionLevel>> as m_99
    component "LvcRemoteServerApplyTask.java::<b>writeJournalAndMoveGit()</b>" <<FunctionLevel>> as m_100
    component "LvcRemoteServerApplyTask.java::<b>writeJournalIfNeeded()</b>" <<FunctionLevel>> as m_101
  }
}

cloud "LvcRemoteSparseTargetPlanner()" as ext_25
cloud "affectedRegionIds()" as ext_55
cloud "apply()" as ext_46
cloud "beginSchematicBuild()" as ext_26
cloud "blockEntityMismatches()" as ext_54
cloud "blockPosFromList()" as ext_13
cloud "buildAirSchematic()" as ext_21
cloud "canReadAt()" as ext_60
cloud "checkoutBranchAndResetToCommit()" as ext_66
cloud "checkoutBranchToWorkingTree()" as ext_63
cloud "checkoutCommitToWorkingTree()" as ext_64
cloud "chunkCount()" as ext_59
cloud "chunks()" as ext_18
cloud "close()" as ext_45
cloud "commandMutations()" as ext_35
cloud "completedColumns()" as ext_57
cloud "create()" as ext_23
cloud "createReader()" as ext_24
cloud "debug()" as ext_6
cloud "defaultSiteId()" as ext_20
cloud "delete()" as ext_15
cloud "ensureAllReady()" as ext_50
cloud "fail()" as ext_31
cloud "furnaceXpCleanupCandidates()" as ext_2
cloud "getDisplayName()" as ext_56
cloud "getInstance()" as ext_5
cloud "gitLocalDirectory()" as ext_62
cloud "handle()" as ext_7
cloud "hasNext()" as ext_42
cloud "id()" as ext_17
cloud "ignoredBlockEntityTargets()" as ext_38
cloud "includedBlocks()" as ext_52
cloud "info()" as ext_37
cloud "lossy()" as ext_16
cloud "mergePreviousHead()" as ext_70
cloud "mode()" as ext_1
cloud "objectRepositoryPath()" as ext_41
cloud "of()" as ext_47
cloud "offset()" as ext_12
cloud "operationTag()" as ext_9
cloud "origin()" as ext_29
cloud "pos()" as ext_36
cloud "positions()" as ext_32
cloud "processNextChunk()" as ext_51
cloud "processedChunks()" as ext_58
cloud "readCommitFile()" as ext_40
cloud "readCommitManifest()" as ext_22
cloud "readManifest()" as ext_19
cloud "requireCurrentOrCachedSitePlacement()" as ext_33
cloud "resetWorkingTreeToHead()" as ext_65
cloud "resolve()" as ext_4
cloud "resolveCommit()" as ext_44
cloud "scannedBlocks()" as ext_53
cloud "setBlock()" as ext_3
cloud "setCompletionListener()" as ext_48
cloud "site()" as ext_11
cloud "sourceBranchName()" as ext_69
cloud "stateMismatches()" as ext_39
cloud "structureVoidBlocks()" as ext_49
cloud "targetBranchName()" as ext_27
cloud "targetCommitId()" as ext_43
cloud "totalChunks()" as ext_28
cloud "totalColumns()" as ext_30
cloud "validatePlacementDimension()" as ext_34
cloud "warn()" as ext_8
cloud "worldPos()" as ext_61
cloud "write()" as ext_14
cloud "writeCheckout()" as ext_67
cloud "writeDeleteVersion()" as ext_68
cloud "writeVarInt()" as ext_10

m_2 --> m_40
m_2 --> m_16
m_2 --> m_70
m_2 --> m_39
m_3 --> ext_1
m_6 <--> m_81
m_6 --> ext_2
m_8 <--> m_13
m_8 <--> m_86
m_8 --> ext_3
m_9 --> ext_4
m_11 --> ext_5
m_12 --> m_3
m_16 --> ext_5
m_17 --> m_3
m_18 <--> m_60
m_18 <--> m_94
m_18 --> ext_6
m_18 --> ext_7
m_18 <--> m_38
m_18 <--> m_23
m_18 <--> m_36
m_18 <--> m_92
m_19 <--> m_80
m_19 --> ext_8
m_19 --> ext_9
m_19 --> ext_7
m_19 --> ext_1
m_19 <--> m_91
m_19 --> ext_10
m_19 --> m_5
m_19 --> m_55
m_20 <--> m_64
m_20 <--> m_56
m_21 --> m_3
m_22 --> m_3
m_26 <--> m_64
m_26 <--> m_63
m_26 --> ext_11
m_26 <--> m_67
m_26 --> ext_12
m_26 --> ext_13
m_27 --> m_57
m_27 --> ext_5
m_27 --> ext_6
m_27 --> ext_7
m_28 --> ext_14
m_28 --> ext_1
m_28 <--> m_91
m_28 --> ext_15
m_28 --> m_4
m_28 <--> m_60
m_28 --> ext_16
m_28 --> ext_6
m_28 --> ext_7
m_28 --> ext_17
m_29 <--> m_31
m_30 <--> m_81
m_30 --> ext_2
m_31 <--> m_6
m_31 <--> m_62
m_31 --> ext_18
m_32 --> ext_5
m_33 --> ext_4
m_33 --> m_98
m_33 <--> m_60
m_33 --> ext_1
m_33 --> ext_19
m_33 --> ext_20
m_33 --> m_45
m_33 --> m_96
m_33 --> ext_21
m_33 <--> m_65
m_33 <--> m_46
m_33 --> m_9
m_33 <--> m_69
m_33 --> ext_22
m_33 <--> m_81
m_33 --> ext_23
m_33 <--> m_63
m_33 --> ext_11
m_33 <--> m_67
m_33 --> ext_24
m_33 --> ext_25
m_33 --> ext_26
m_33 <--> m_52
m_33 <--> m_68
m_33 --> ext_6
m_33 --> ext_7
m_33 --> ext_17
m_33 --> ext_16
m_33 --> ext_27
m_33 --> ext_28
m_33 --> ext_29
m_33 --> ext_30
m_33 --> m_95
m_33 --> ext_31
m_37 --> m_3
m_39 --> m_16
m_39 --> m_70
m_40 --> m_16
m_40 --> m_70
m_42 <--> m_6
m_42 <--> m_35
m_42 --> m_25
m_43 <--> m_26
m_43 --> ext_6
m_43 --> ext_7
m_44 <--> m_6
m_44 --> m_42
m_44 <--> m_62
m_44 --> ext_18
m_44 --> ext_32
m_44 --> ext_29
m_44 <--> m_35
m_44 --> m_25
m_45 --> ext_11
m_45 --> ext_33
m_45 --> ext_34
m_45 --> ext_2
m_45 <--> m_81
m_45 --> ext_23
m_45 --> ext_13
m_45 --> ext_29
m_46 <--> m_60
m_46 <--> m_20
m_46 <--> m_19
m_46 --> ext_6
m_46 --> ext_7
m_46 --> ext_1
m_46 <--> m_91
m_47 --> ext_35
m_47 --> m_24
m_47 --> ext_36
m_47 --> ext_37
m_47 --> ext_7
m_47 --> ext_1
m_47 <--> m_91
m_47 <--> m_85
m_47 --> ext_38
m_48 --> m_8
m_48 --> m_7
m_49 <--> m_60
m_49 <--> m_77
m_49 --> ext_37
m_49 --> ext_7
m_49 --> ext_1
m_49 <--> m_91
m_49 --> m_89
m_49 <--> m_50
m_49 --> m_73
m_49 <--> m_81
m_49 --> ext_39
m_49 <--> m_85
m_49 --> ext_38
m_50 --> m_47
m_50 <--> m_27
m_50 <--> m_76
m_50 --> m_71
m_52 --> ext_40
m_52 <--> m_66
m_52 --> ext_41
m_53 --> ext_42
m_53 <--> m_14
m_53 <--> m_15
m_55 --> m_55
m_56 <--> m_63
m_56 <--> m_91
m_56 --> ext_1
m_69 --> ext_43
m_69 --> ext_44
m_69 --> ext_4
m_70 --> ext_45
m_71 --> m_57
m_71 --> ext_5
m_73 --> ext_46
m_73 <--> m_99
m_73 --> ext_5
m_73 <--> m_64
m_73 <--> m_56
m_73 --> ext_47
m_73 --> ext_48
m_73 --> m_2
m_73 --> m_40
m_73 --> m_16
m_73 --> m_70
m_73 --> m_39
m_74 <--> m_34
m_74 --> ext_10
m_74 --> ext_5
m_74 --> m_55
m_75 --> ext_5
m_75 <--> m_17
m_75 --> ext_6
m_75 --> ext_7
m_76 --> ext_5
m_76 --> ext_6
m_76 --> ext_7
m_77 --> ext_5
m_77 <--> m_74
m_77 --> ext_6
m_77 --> ext_7
m_77 <--> m_79
m_77 <--> m_92
m_77 <--> m_78
m_77 <--> m_23
m_77 <--> m_34
m_77 --> m_55
m_81 --> ext_1
m_85 --> ext_49
m_87 --> ext_50
m_87 --> ext_7
m_87 <--> m_61
m_87 <--> m_34
m_87 --> ext_51
m_87 <--> m_72
m_87 <--> m_46
m_87 --> ext_6
m_87 --> ext_28
m_87 --> ext_52
m_87 --> ext_49
m_87 --> ext_53
m_87 --> ext_39
m_87 --> ext_54
m_87 --> ext_38
m_87 --> ext_55
m_87 <--> m_18
m_87 --> m_100
m_87 --> ext_1
m_87 <--> m_91
m_87 --> m_43
m_87 <--> m_75
m_87 --> m_44
m_87 <--> m_29
m_87 <--> m_30
m_87 <--> m_31
m_87 <--> m_49
m_87 <--> m_60
m_87 <--> m_90
m_87 --> m_28
m_88 --> m_88
m_88 --> m_70
m_88 --> m_71
m_88 --> m_55
m_88 --> ext_45
m_89 <--> m_17
m_89 --> ext_6
m_89 --> ext_7
m_90 <--> m_60
m_90 --> ext_5
m_90 --> ext_6
m_90 --> ext_7
m_90 --> ext_1
m_90 <--> m_91
m_90 --> m_1
m_90 <--> m_64
m_90 <--> m_54
m_90 <--> m_93
m_90 <--> m_48
m_90 --> m_53
m_90 <--> m_51
m_90 <--> m_41
m_90 <--> m_10
m_90 <--> m_83
m_90 <--> m_84
m_90 <--> m_59
m_90 <--> m_58
m_95 <--> m_17
m_95 --> ext_56
m_95 --> ext_17
m_95 --> ext_57
m_95 --> ext_30
m_95 --> ext_58
m_95 --> ext_28
m_95 --> ext_59
m_95 <--> m_6
m_95 <--> m_79
m_95 <--> m_92
m_95 <--> m_51
m_95 <--> m_93
m_96 <--> m_60
m_96 --> ext_1
m_96 --> ext_24
m_96 --> ext_23
m_96 <--> m_63
m_96 --> ext_11
m_96 <--> m_67
m_96 <--> m_65
m_96 --> ext_18
m_96 --> ext_32
m_96 --> ext_29
m_96 --> ext_60
m_96 --> ext_61
m_96 --> ext_6
m_96 --> ext_7
m_97 --> ext_4
m_97 --> m_98
m_98 <--> m_32
m_98 --> ext_5
m_99 --> ext_62
m_99 --> ext_4
m_99 --> ext_7
m_99 --> ext_17
m_100 --> m_101
m_100 --> ext_1
m_100 --> ext_27
m_100 --> ext_63
m_100 --> ext_64
m_100 <--> m_68
m_100 --> ext_65
m_100 --> ext_66
m_101 --> ext_1
m_101 --> ext_67
m_101 <--> m_68
m_101 --> ext_27
m_101 --> ext_68
m_101 --> ext_14
m_101 --> ext_69
m_101 --> ext_70
m_101 <--> m_91
@enduml
```

PlantUML sources: [light theme](LvcRemoteServerApplyTask_decomposition_light.puml) · [dark theme](LvcRemoteServerApplyTask_decomposition_dark.puml)

---

## Fields

- `CLEANUP_COMMANDS_PER_TICK` (`int`)  -  Cleanup command batch size, exactly `4`; `sendQueuedCleanupCommands` sends at most this many per tick.
- `VOID_ENTITY_CLEANUP_Y` (`int`)  -  Hold height `-9999` to which leftover entities inside a region are teleported before being killed.
- `VOID_ENTITY_CLEANUP_HORIZONTAL_RADIUS` (`int`)  -  Half-width `8` of the hold box around each region centre where teleported entities are collected.
- `VOID_ENTITY_CLEANUP_VERTICAL_RADIUS` (`int`)  -  Half-height `16` of the hold box, so the kill box spans `2 * 16` blocks vertically.
- `SERVUX_PACKET_SLICES_PER_TICK` (`int`)  -  Maximum payload slices `32` written per `sendNextBatch` call.
- `SERVUX_PACKET_SEND_BUDGET_NANOS` (`long`)  -  Per-call time budget `2_000_000L` (2 ms) for writing Servux paste slices.
- `SERVUX_CLIENT_SYNC_BUDGET_NANOS` (`long`)  -  Per-call time budget `4_000_000L` (4 ms) for one client shadow sync batch.
- `COMMAND_FEEDBACK_PROBE_TIMEOUT_NANOS` (`long`)  -  Deadline `2_000_000_000L` (2 s) for the `gamerule send_command_feedback` probe reply.
- `CLIENT_SHADOW_SET_FLAGS` (`int`)  -  Block update flags used for client shadow writes: `Block.UPDATE_CLIENTS | Block.UPDATE_KNOWN_SHAPE`.
- `repositoryDirectory` (`Path`)  -  Git repository root holding `lvc.json`; final and non-null, checked by the constructor.
- `world` (`Level`)  -  The level being applied to (the client level); final and non-null, resolved to a backend in `init`.
- `request` (`LvcRemoteApplyRequest`)  -  Sealed request describing the mode and its ids; final and non-null.
- `backend` (`LvcWorldBackend`)  -  Backend resolved in `init`; `null` until then. `DIRECT` is rejected at initialization.
- `git` (`Git`)  -  JGit handle opened for every mode except `CLEAR`; closed in `stop`.
- `revWalk` (`RevWalk`)  -  Walk over `git`'s repository used to parse the target commit; closed in `stop`.
- `targetCommit` (`RevCommit`)  -  Resolved commit whose tree supplies the target schematic and manifest; `null` in `CLEAR` mode and before `init`.
- `buildSession` (`LvcSemanticSchematicBuilder.BuildSession`)  -  Incremental schematic builder drained during the `BUILD` phase; `null` in `CLEAR` mode.
- `schematic` (`LitematicaSchematic`)  -  Target schematic: the built commit content, or the air schematic for `CLEAR`. Set when the build phase ends.
- `manifest` (`LvcManifest`)  -  Manifest read from the working tree (`CLEAR`) or from `targetCommit`; supplies the site and project name.
- `siteId` (`String`)  -  Site id chosen by `LvcSemanticRepository.defaultSiteId`; `null` before `init`.
- `placement` (`LvcSitePlacement`)  -  Placement (dimension plus origin) resolved for the site; `null` before `preparePlacementState`.
- `cleanupPlan` (`LvcSiteWorkPlan`)  -  Scan plan used to find furnaces for `CLEAR` when no candidate list was supplied; otherwise `null`.
- `origin` (`BlockPos`)  -  Placement origin as a block position, i.e. world position of project coordinate `(0, 0, 0)`.
- `result` (`Result`)  -  Outcome recorded by `finishRemoteApply`; `null` until the task finishes, read by `result()`.
- `commandConfigScope` (`LvcCommandPasteConfigScope`)  -  Captured Litematica paste settings while a command paste runs; closed by `restoreCommandConfig`.
- `commandPlacement` (`SchematicPlacement`)  -  Temporary placement registered for the command paste; removed by `cleanupCommandPlacement`.
- `commandSchematic` (`LitematicaSchematic`)  -  File-backed schematic reloaded for Litematica; also removed by `cleanupCommandPlacement`.
- `sparseTargetReader` (`LvcWorldReader`)  -  Reader over the current world used to diff the target, created only when a sparse plan exists (non-`CLEAR` modes).
- `sparseTargetPlanner` (`LvcRemoteSparseTargetPlanner`)  -  Diff/inclusion planner that decides which tracked blocks actually change and collects command mutations and furnace candidates.
- `servuxRequests` (`LvcServuxBulkRequestPlanner`)  -  Servux bulk column request planner for the `SERVUX` backend; `null` for other backends and for `CLEAR`.
- `servuxPastePayloadFuture` (`CompletableFuture<ServuxPastePayload>`)  -  In-flight payload encoding started by `prepareServuxPastePayloadIfNeeded`; cleared when joined or in `stop`.
- `servuxPastePayload` (`ServuxPastePayload`)  -  Ready-to-send Servux payload; `null` until the future is joined, and cleared when fully sent.
- `clientShadowSync` (`ClientSchematicShadowSync`)  -  In-progress client-side mirror of the paste; `null` when no sync is running.
- `previousHead` (`String`)  -  HEAD commit id captured before Git moves, recorded in the journal so an interrupted apply can be undone.
- `previousBranch` (`String`)  -  Short branch name of HEAD before the move (`null` when detached), also recorded in the journal.
- `phase` (`Phase`)  -  Current phase of the tick-sliced state machine; starts at `Phase.BUILD`.
- `regionCount` (`int`)  -  Number of tracked sub-regions in the site, set by `preparePlacementState`; `0` when the site has none, which aborts.
- `commandPasteScheduled` (`boolean`)  -  Set once `scheduleCommandPaste` has handed the Litematica paste task to the scheduler.
- `commandPasteFinished` (`boolean`)  -  Set by the Litematica completion listener on success or abort; drives the `WAIT_COMMANDS` phase.
- `commandPasteSucceeded` (`boolean`)  -  Outcome reported by the completion listener; `false` after an abort throws `IOException`.
- `journalWritten` (`boolean`)  -  Guards the single journal write per task.
- `gitMoved` (`boolean`)  -  Guards the single Git mutation (`writeJournalAndMoveGit` runs at most once).
- `entityCleanupPrepared` (`boolean`)  -  Guards the one-time enqueueing of void-entity cleanup commands.
- `furnaceXpCleanupChunkIndex` (`int`)  -  Cursor over the cleanup work units: chunk index in the scan plan, or index into the candidate list.
- `furnaceXpCleanupCommandsPrepared` (`int`)  -  Count of `data remove ... RecipesUsed` commands enqueued, reported in diagnostics.
- `commandReadableValidationBlocks` (`int`)  -  Count of tracked positions validated by `validateCommandClearReadableIfNeeded`, reported in diagnostics.
- `cleanupCommandQueue` (`Deque<String>`)  -  FIFO of pending cleanup commands (teleport, kill, `data remove`), bounded per tick by `CLEANUP_COMMANDS_PER_TICK`.
- `commandMutationQueue` (`Deque<String>`)  -  FIFO of pending `/set` or setblock commands for the sparse command path.
- `commandFeedbackListener` (`ToBooleanFunction<Component>`)  -  Chat listener bound to `checkCommandMutationFeedbackGameRuleState`, registered while the gamerule probe is in flight.
- `commandMutationsPrepared` (`boolean`)  -  Guards the one-time enqueueing of sparse block mutations.
- `commandMutationCommandsPrepared` (`int`)  -  Count of commands enqueued for sparse mutations (three per block with WorldEdit, one otherwise).
- `commandMutationTickDelay` (`int`)  -  Remaining ticks to wait before the next command batch, derived from `COMMAND_TASK_INTERVAL`.
- `commandFeedbackProbeStarted` (`boolean`)  -  Set when `gamerule send_command_feedback` was sent and the listener registered.
- `commandFeedbackProbeComplete` (`boolean`)  -  Set when the probe was answered, timed out, or was skipped; `ensureCommandFeedbackReady` then returns `true`.
- `commandFeedbackShouldRestore` (`boolean`)  -  Set when the probe showed `send_command_feedback` was `true`, so it must be turned back on.
- `commandFeedbackListenerRegistered` (`boolean`)  -  Tracks whether `DataManager.addChatListener` was called, so removal happens exactly once.
- `commandFeedbackProbeTimeout` (`long`)  -  `Util.getNanos()` deadline for the gamerule probe reply.

---

## LvcRemoteServerApplyTask (Constructor)

### Signature
```java
private LvcRemoteServerApplyTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                 LvcRemoteApplyRequest request,
                                 LvcTaskCallbacks<Result> callbacks)
```

### Description
Private constructor; tasks are created only by the factory methods. It calls `super(handle, request.mode().displayName, callbacks, true)`, so the task is named after the mode and releases the Litematica lock on success, then null-checks and stores the repository directory, world and request. No I/O, world inspection or Git access happens here; everything is deferred to `init()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle used for diagnostics, the journal and the task registry; non-null. |
| `repositoryDirectory` | `Path` | Git repository root containing `lvc.json`; non-null. |
| `world` | `Level` | Level to apply to; non-null, and must not resolve to `LvcWorldBackend.DIRECT`. |
| `request` | `LvcRemoteApplyRequest` | Sealed request supplying mode, commit, branch and optional furnace candidates; non-null. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Success/failure/abort callbacks delivered by `LvcTaskBase`; non-null. |

### Returns
`LvcRemoteServerApplyTask` instance.

---

## checkout (no cleanup candidates)

### Signature
```java
public static LvcRemoteServerApplyTask checkout(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                                String targetCommitId, @Nullable String targetBranchName,
                                                LvcTaskCallbacks<Result> callbacks)
```

### Description
Creates a checkout task, forwarding `null` for the furnace-XP cleanup candidates to the seven-argument overload. That overload builds `LvcRemoteApplyRequest.CheckoutCommit` when `targetBranchName` is null or blank and `LvcRemoteApplyRequest.CheckoutBranch` otherwise, which selects `Mode.CHECKOUT` or `Mode.CHECKOUT_BRANCH`. Nothing runs until the caller schedules the returned task.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle for diagnostics and the journal; non-null. |
| `repositoryDirectory` | `Path` | Repository root; non-null and readable. |
| `world` | `Level` | Level to apply to; non-null and not singleplayer. |
| `targetCommitId` | `String` | Commit to apply; non-null and non-blank, resolved later by `LvcGitTreeReader.resolveCommit`. |
| `targetBranchName` | `String` | Branch to check out; null or blank means detached-commit checkout. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Callbacks delivered when the task ends; non-null. |

### Returns
`LvcRemoteServerApplyTask`  -  an unscheduled task in `CHECKOUT` or `CHECKOUT_BRANCH` mode.

---

## checkout (with cleanup candidates)

### Signature
```java
public static LvcRemoteServerApplyTask checkout(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                                String targetCommitId, @Nullable String targetBranchName,
                                                @Nullable List<BlockPos> furnaceXpCleanupCandidates,
                                                LvcTaskCallbacks<Result> callbacks)
```

### Description
Creates a checkout task with a preflight list of furnace positions, so the furnace-XP cleanup phase does not have to scan the site. The list is copied by the request record (`List.copyOf`), and a non-null list also suppresses the scan plan in `preparePlacementState`. The mode is chosen from `targetBranchName` exactly as in the shorter overload.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle; non-null. |
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `world` | `Level` | Level to apply to; non-null and not singleplayer. |
| `targetCommitId` | `String` | Commit to apply; non-null and non-blank. |
| `targetBranchName` | `String` | Branch to check out, or null/blank for detached-commit checkout. |
| `furnaceXpCleanupCandidates` | `List<BlockPos>` | Positions a preflight scan found furnace-like; may be null, copied when non-null. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Callbacks delivered when the task ends; non-null. |

### Returns
`LvcRemoteServerApplyTask`  -  an unscheduled checkout task that uses the supplied cleanup candidates.

---

## discard

### Signature
```java
public static LvcRemoteServerApplyTask discard(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                               @Nullable String targetCommitId,
                                               LvcTaskCallbacks<Result> callbacks)
```

### Description
Creates a task in `Mode.DISCARD` from `LvcRemoteApplyRequest.Discard`. A `null` or blank commit id is normalized away by the request and the task then applies HEAD; the Git side resets the working tree to HEAD before pasting, so the world is restored to the committed state. The journal phase used is `"discard"`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle; non-null. |
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `world` | `Level` | Level to apply to; non-null and not singleplayer. |
| `targetCommitId` | `String` | Commit to apply, or null/blank to use HEAD. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Callbacks delivered when the task ends; non-null. |

### Returns
`LvcRemoteServerApplyTask`  -  an unscheduled `DISCARD` task.

---

## clear

### Signature
```java
public static LvcRemoteServerApplyTask clear(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                             LvcTaskCallbacks<Result> callbacks)
```

### Description
Creates a task in `Mode.CLEAR` from `LvcRemoteApplyRequest.Clear`. Clear writes no commit and therefore works from the working-tree manifest: it builds an all-air schematic over the site's regions, clears entities, scans for furnaces to strip `RecipesUsed`, and pastes the air. It is the only mode that does not open Git.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle; non-null. |
| `repositoryDirectory` | `Path` | Repository root; non-null and containing `lvc.json`. |
| `world` | `Level` | Level to apply to; non-null and not singleplayer. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Callbacks delivered when the task ends; non-null. |

### Returns
`LvcRemoteServerApplyTask`  -  an unscheduled `CLEAR` task.

---

## deleteVersion

### Signature
```java
public static LvcRemoteServerApplyTask deleteVersion(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                                     String targetCommitId, String targetBranchName,
                                                     LvcTaskCallbacks<Result> callbacks)
```

### Description
Creates a task in `Mode.DELETE_VERSION` from `LvcRemoteApplyRequest.DeleteVersion`, which requires both ids: the commit is read for the target state and the branch is moved to it. The task writes the `"restore"` journal phase and, during the Git step, checks the branch out and resets it to `targetCommitId`; a missing branch fails there rather than at construction.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle; non-null. |
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `world` | `Level` | Level to apply to; non-null and not singleplayer. |
| `targetCommitId` | `String` | Commit whose content is applied; non-null and non-blank. |
| `targetBranchName` | `String` | Branch that is reset to the commit; non-null and non-blank. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Callbacks delivered when the task ends; non-null. |

### Returns
`LvcRemoteServerApplyTask`  -  an unscheduled `DELETE_VERSION` task.

---

## merge

### Signature
```java
public static LvcRemoteServerApplyTask merge(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                             String targetCommitId, @Nullable String targetBranchName,
                                             @Nullable String sourceBranchName,
                                             @Nullable String previousHead,
                                             LvcTaskCallbacks<Result> callbacks)
```

### Description
Creates a task in `Mode.MERGE` from `LvcRemoteApplyRequest.Merge`. Only the paste, the journal and the cleanup run here: the merge's Git mutation happened before the paste (the source records the reason as letting the conflict UI run synchronously), so `writeJournalAndMoveGit` deliberately leaves Git untouched and the supplied `previousHead` is what the journal records for an undo. Branch names are trimmed, and blank values become `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation handle; non-null. |
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `world` | `Level` | Level to apply to; non-null and not singleplayer. |
| `targetCommitId` | `String` | Merge commit whose content is applied; non-null and non-blank. |
| `targetBranchName` | `String` | Branch the merge was recorded on; may be null. |
| `sourceBranchName` | `String` | Merged source branch, journaled for undo; may be null. |
| `previousHead` | `String` | Commit id to restore on undo; may be null. |
| `callbacks` | `LvcTaskCallbacks<Result>` | Callbacks delivered when the task ends; non-null. |

### Returns
`LvcRemoteServerApplyTask`  -  an unscheduled `MERGE` task.

---

## validateRemoteApplyReady

### Signature
```java
public static void validateRemoteApplyReady(Level world) throws IOException
```

### Description
Pre-flight gate for callers about to create a task. It resolves the backend for `world` with `LvcWorldBackend.resolve` and returns silently for `LvcWorldBackend.DIRECT`; every other backend is passed to `validateRemoteBackendReady`, so callers see the same `IOException` the task would raise in `init`. It checks only the local permission and Litematica settings, never the repository or the commit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `Level` | Level the operation would target; non-null, otherwise `NullPointerException` with message `"world"`. |

### Returns
`void`

---

## init

### Signature
```java
public void init()
```

### Description
One-shot initialization before the first tick slice. It resolves the backend and fails on `LvcWorldBackend.DIRECT` (a singleplayer world must use the direct tasks), validates remote readiness, and then branches: `CLEAR` reads the working-tree manifest, prepares placement state, validates command readability, builds the air schematic and starts Servux payload preparation; every other mode opens Git, captures the previous HEAD, resolves the target commit, reads that commit's manifest, prepares placement and plan state, creates the sparse reader/planner, optionally the Servux column planner, and starts a `LvcSemanticSchematicBuilder.BuildSession`. It ends by setting the first phase (`REQUEST_SERVUX_DATA` when Servux columns must be fetched, otherwise `BUILD`), logging a summary and refreshing the HUD; any exception is passed to `fail`, which marks the task finished with the failure callback.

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
The tick-sliced phase machine; each call performs at most one phase step and returns `false` so the base class either loops within the tick or resumes next tick. `REQUEST_SERVUX_DATA` waits for all Servux columns, `BUILD` consumes one chunk at a time, `PREPARE_SERVUX_PAYLOAD` waits for the async payload, `WRITE_JOURNAL` writes the journal and moves Git, `CLEAR_ENTITIES` and `CLEAR_FURNACE_XP` drain cleanup commands, `SEND_PASTE` sends the Servux slices or schedules the command paste, `WAIT_COMMANDS` waits for Litematica, `SYNC_CLIENT` mirrors the result, and `FINISH` stores the result and returns `true`. An aborted Litematica paste throws `IOException("Litematica command paste was aborted")`.

### Parameters
None.

### Returns
`boolean`  -  `true` when the task has finished and `result()` is available, `false` when another tick slice is needed.

---

## shouldContinueWithinTick

### Signature
```java
protected boolean shouldContinueWithinTick()
```

### Description
Tells the base class whether to call `step()` again in the same tick after a `false` return. It allows tight looping only while building the target schematic, and during furnace-XP cleanup while no cleanup command is queued, so command batches are spread one per tick while chunk scanning runs at tick speed.

### Parameters
None.

### Returns
`boolean`  -  `true` for the `BUILD` phase, or for `CLEAR_FURNACE_XP` with an empty `cleanupCommandQueue`.

---

## result

### Signature
```java
protected Result result()
```

### Description
Returns the outcome stored by `finishRemoteApply`. The base class calls it once `step()` reports completion, so a normal run always has a result; calling it earlier reaches `Objects.requireNonNull` and throws `NullPointerException` with message `"result"`.

### Parameters
None.

### Returns
`Result`  -  mode, backend, region count, backend lossiness and whether a command paste was scheduled.

---

## stop

### Signature
```java
public void stop()
```

### Description
Releases everything the task owns. `super.stop()` runs first (delivering callbacks and the Litematica lock), and the `finally` block always restores the captured paste configs and the `send_command_feedback` gamerule probe state, releases the prepared Servux payload or the pending future's eventual payload, closes the `RevWalk`, and closes the Git handle. The future path releases a completed payload directly and otherwise attaches a `whenComplete` release before cancelling, so the payload buffer is freed exactly once.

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
Rebuilds the inherited `infoHudLines` list from scratch with the bold display name, the backend id (or `"unknown"` before resolution), the phase label, and exactly one phase-specific line chosen by an ordered `else if` chain: Servux column progress, chunk progress, payload readiness, queued cleanup commands, furnace-XP progress from the scan plan or the candidate list, Servux slice progress, queued mutation commands, or client-shadow volume.

### Parameters
None.

### Returns
`void`

---

## preparePlacementState

### Signature
```java
private void preparePlacementState() throws IOException
```

### Description
Resolves and validates the site's placement with `LvcTrackingOverlayService.requireCurrentOrCachedSitePlacement`, then rejects a placement in another dimension through `LvcSemanticTaskContext.validatePlacementDimension` (a `LvcUserActionException` with reason `WRONG_DIMENSION`). It stores the placement, derives the origin with `LvcProjectPositions.blockPosFromList`, records `regionCount`, builds the `CLEAR`-only scan plan when no furnace candidates were supplied, and fails with `IOException("LVC project has no tracked sub-regions")` when the site has no regions.

### Parameters
None.

### Returns
`void`

---

## validateCommandClearReadableIfNeeded

### Signature
```java
private void validateCommandClearReadableIfNeeded() throws IOException
```

### Description
Runs only for the `COMMANDS` backend in `CLEAR` mode. It walks every tracked position of the site plan with `LvcTrackedBlockCursor.positions` and asks the command reader `canReadAt`; the first unreadable position aborts with `IOException("LVC remote command clear cannot read tracked block at " + blockPos)`, because a silently partial clear would look like success. The number of positions checked is recorded in `commandReadableValidationBlocks`.

### Parameters
None.

### Returns
`void`

---

## shouldBuildSparseTargetSchematic

### Signature
```java
private boolean shouldBuildSparseTargetSchematic()
```

### Description
Selects the sparse pipeline. It is `true` for every mode except `CLEAR`: only then is a sparse plan, reader and planner created, Servux columns requested, and a furnace candidate list taken from the planner. `CLEAR` pastes a full air schematic and scans the site itself.

### Parameters
None.

### Returns
`boolean`  -  `true` when `request.mode() != Mode.CLEAR`.

---

## sparseSkippedBlocks

### Signature
```java
private int sparseSkippedBlocks()
```

### Description
Exposes the build session's structure-void count: tracked positions the sparse inclusion predicate excluded because they already match the world, which the builder writes as `Blocks.STRUCTURE_VOID` so the paste leaves them untouched. It is reported as `skippedBlocks` in diagnostics and is `0` before a build session exists.

### Parameters
None.

### Returns
`int`  -  number of structure-void positions, or `0` when `buildSession` is null.

---

## processRemotePaste

### Signature
```java
private boolean processRemotePaste() throws Exception
```

### Description
Drives the paste step. With the `SERVUX` backend it delegates to `sendServuxPaste` and logs one info line when the last slice has been sent. Otherwise it runs the command path once: with a sparse planner it strips block-entity and entity payloads (first call only) and drives `processSparseCommandMutations` until the queue drains, and without a planner it strips payloads, schedules the Litematica command paste, logs the counts, and returns `true` immediately.

### Parameters
None.

### Returns
`boolean`  -  `true` once the paste is complete (or scheduled), `false` while more slices or commands remain.

---

## validateRemoteBackendReady

### Signature
```java
private static void validateRemoteBackendReady(LvcWorldBackend backend) throws IOException
```

### Description
Requires `Permissions.COMMANDS_GAMEMASTER` on the local player, because entity cleanup and the command fallback both send commands. When the permission is missing it composes an optional hint (Litematica's `PASTE_USING_SERVUX` with `ENTITY_DATA_SYNC` disabled, or enabled without a completed Servux handshake) and throws, with a Servux-specific message for `SERVUX` and the hint appended to the command-fallback message.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `backend` | [`LvcWorldBackend`](../world/LvcWorldBackend.md) | Resolved backend, used only to choose the failure message; non-null. |

### Returns
`void`

---

## hasGamemasterCommandPermission

### Signature
```java
private static boolean hasGamemasterCommandPermission()
```

### Description
Reads the local player from `Minecraft.getInstance().player` and asks its permission set for `Permissions.COMMANDS_GAMEMASTER`. It reports `false` when no player exists, which makes `validateRemoteBackendReady` fail instead of sending commands that the server would reject.

### Parameters
None.

### Returns
`boolean`  -  `true` when a local player exists and holds the gamemaster command permission.

---

## writeJournalAndMoveGit

### Signature
```java
private void writeJournalAndMoveGit() throws Exception
```

### Description
Performs the durable part of the operation exactly once (guarded by `gitMoved`): it writes the journal entry for the mode's journal phase, then moves Git according to the mode: branch checkout, commit checkout, working-tree reset to HEAD for `DISCARD`, branch checkout plus reset to the target commit for `DELETE_VERSION`, and nothing for `MERGE`, whose Git mutation already happened. `DELETE_VERSION` without a target branch throws `IOException("Remote delete-version apply requires a target branch")`.

### Parameters
None.

### Returns
`void`

---

## writeJournalIfNeeded

### Signature
```java
private void writeJournalIfNeeded(String phase) throws IOException
```

### Description
Writes the pre-paste journal entry once (`journalWritten`). Checkout modes use `LvcOperationJournal.writeCheckout` with the target commit, target branch, previous head and previous branch; `DELETE_VERSION` uses `writeDeleteVersion` with the same shape; `MERGE` uses the longest `write` overload with target branch, source branch and previous head; and `DISCARD`/`CLEAR` use the short `write` overload with the mode's own `journalOperation` and `journalPhase`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `phase` | `String` | Journal phase string; used only when it comes from the mode, since checkout, delete-version and merge pass it to their dedicated writers. |

### Returns
`void`

---

## finishRemoteApply

### Signature
```java
private void finishRemoteApply() throws IOException
```

### Description
Completes the operation: it writes the refresh marker with the mode's journal phase and the target commit name (null when HEAD was used, e.g. `CLEAR`), deletes the operation journal, and stores a `Result` carrying the mode, the resolved backend, `regionCount`, the backend's `lossy()` flag and `commandPasteScheduled`. It runs exactly once, from the `FINISH` phase.

### Parameters
None.

### Returns
`void`

---

## sendServuxPaste

### Signature
```java
private boolean sendServuxPaste() throws IOException
```

### Description
Sends the next batch of slices through the prepared payload and returns `false` until every encoded byte is out, at which point the payload buffer is released and the field cleared. It requires a live `ClientPacketListener`; a missing connection throws `IOException("Cannot send remote Servux paste: client connection is unavailable")`.

### Parameters
None.

### Returns
`boolean`  -  `true` once the payload is fully sent, `false` while slices remain.

---

## prepareServuxPastePayloadIfNeeded

### Signature
```java
private void prepareServuxPastePayloadIfNeeded(LitematicaSchematic currentSchematic) throws IOException
```

### Description
Starts asynchronous Servux payload preparation for the `SERVUX` backend, once. It creates the paste placement on the client thread and submits `createServuxPastePayload` to `CompletableFuture.supplyAsync`, so NBT serialization runs on the common pool instead of inside a tick; an `IOException` is wrapped in `CompletionException` and unwrapped later by `completeServuxPastePayloadIfReady`. It returns immediately when the backend is not `SERVUX` or a payload/future already exists.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentSchematic` | `LitematicaSchematic` | Schematic to serialize; non-null, and only read on the worker thread after the placement is built. |

### Returns
`void`

---

## completeServuxPastePayloadIfReady

### Signature
```java
private boolean completeServuxPastePayloadIfReady() throws IOException
```

### Description
Joins the payload future once it is done and stores the payload, then logs its sizes. It returns `true` immediately for non-`SERVUX` backends or when a payload is already stored, returns `false` while the future is still running, and rethrows the worker's `IOException` (unwrapped by `unwrapServuxPayloadException`) if encoding failed. Calling it with neither a payload nor a future fails in `Objects.requireNonNull`.

### Parameters
None.

### Returns
`boolean`  -  `true` when a payload is available, `false` while encoding is still in flight.

---

## createServuxPastePayload

### Signature
```java
private ServuxPastePayload createServuxPastePayload(SchematicPlacement pastePlacement) throws IOException
```

### Description
Serializes the placement with `toNbt(true)`, forces `Task` to `"LitematicaPaste"`, `ReplaceMode` to `ReplaceBehavior.ALL` and `PasteLayerBehavior` to `PasteLayerBehavior.ALL`, and rejects payloads larger than `servuxPasteMaxInlineBytes()` with a warning and an `IOException` naming both sizes. Otherwise it writes the NBT into a `FriendlyByteBuf` behind a literal `-1` varint and wraps the buffer in a `ServuxPastePayload`; the buffer is released if writing throws a `RuntimeException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pastePlacement` | `SchematicPlacement` | Placement to serialize, created by `createServuxPastePlacement`; non-null. |

### Returns
`ServuxPastePayload`  -  encoded payload owning the buffer, with its slice count computed.

---

## createServuxPastePlacement

### Signature
```java
private SchematicPlacement createServuxPastePlacement(LitematicaSchematic currentSchematic)
```

### Description
Creates an unsaved placement for the schematic at the site origin, named by `remotePlacementName`, via `SchematicPlacement.createFor(currentSchematic, origin, name, true, false)`. The placement is used only to produce the paste NBT and is never registered with Litematica's placement manager.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentSchematic` | `LitematicaSchematic` | Schematic to place; non-null. |

### Returns
`SchematicPlacement`  -  the temporary placement handed to `toNbt`.

---

## servuxPasteMaxInlineBytes

### Signature
```java
private static int servuxPasteMaxInlineBytes()
```

### Description
Returns the largest NBT payload the task will send in one Servux paste: `PacketSplitter.DEFAULT_MAX_RECEIVE_SIZE_S2C - 4096`, i.e. the splitter's receive limit minus a 4 KiB safety margin for the surrounding packet and headers.

### Parameters
None.

### Returns
`int`  -  the byte ceiling enforced by `createServuxPastePayload`.

---

## unwrapServuxPayloadException

### Signature
```java
private static IOException unwrapServuxPayloadException(CompletionException e)
```

### Description
Converts a failure of the asynchronous payload preparation into the `IOException` that `step()` can throw. It returns the cause unchanged when it already is an `IOException`, and otherwise wraps it in a new `IOException("Failed to prepare remote Servux paste payload", cause)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `e` | `CompletionException` | Exception thrown by `CompletableFuture.join`; non-null, usually with an `IOException` cause. |

### Returns
`IOException`  -  the original cause or a wrapper carrying it.

---

## syncServuxClientShadow

### Signature
```java
private boolean syncServuxClientShadow() throws IOException
```

### Description
Mirrors the pasted schematic into the client level, which the server-side Servux paste does not update. It returns `true` immediately for other backends and skips silently when the client level is missing or in a different dimension, creates `ClientSchematicShadowSync` on first use, runs one 4 ms batch per call, and on completion dirties the touched sections and chunks through `refreshRenderState` before clearing the field.

### Parameters
None.

### Returns
`boolean`  -  `true` when the mirror is complete or not needed, `false` while more blocks remain.

---

## scheduleCommandPaste

### Signature
```java
private void scheduleCommandPaste(LitematicaSchematic currentSchematic) throws IOException
```

### Description
Starts Litematica's own command paste. It captures and overrides the four paste settings through `LvcCommandPasteConfigScope.apply()`, writes the schematic to `<repo>/.git/lvc-cache/remote-apply-<handle id>.litematic` and reloads it so Litematica owns a file-backed copy, registers that schematic and a placement marked unsaved, then schedules a `LvcSparseCommandPasteTask` for the placement with the current layer range at `Configs.Generic.COMMAND_TASK_INTERVAL`. The completion listener records success or abort, removes the placement and schematic, and restores the configs.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentSchematic` | `LitematicaSchematic` | In-memory target schematic to write out; non-null and already built. |

### Returns
`void`

---

## processSparseCommandMutations

### Signature
```java
private boolean processSparseCommandMutations(LvcRemoteSparseTargetPlanner sparsePlanner) throws IOException
```

### Description
Runs the per-block command path against a sparse planner. It prepares the command queue once, returns `true` when nothing is queued, waits for the `send_command_feedback` probe to finish before sending, and drains the queue with `sendQueuedCommandMutationCommands`; on completion it restores the gamerule. Every block in the queue comes from the planner's `commandMutations()`, so positions whose state already matches are never sent.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sparsePlanner` | [`LvcRemoteSparseTargetPlanner`](./LvcRemoteSparseTargetPlanner.md) | Planner that collected the mutations; non-null and already fully fed by the build phase. |

### Returns
`boolean`  -  `true` when every queued mutation has been sent, `false` while commands remain.

---

## prepareSparseCommandMutationCommands

### Signature
```java
private void prepareSparseCommandMutationCommands(LvcRemoteSparseTargetPlanner sparsePlanner)
```

### Description
Fills `commandMutationQueue` once from `sparsePlanner.commandMutations()` by calling `enqueueCommandMutation` per mutation, then records `commandMutationsPrepared` and logs the block, command, skipped-block and ignored-block-entity counts. Repeated calls do nothing.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `sparsePlanner` | [`LvcRemoteSparseTargetPlanner`](./LvcRemoteSparseTargetPlanner.md) | Planner supplying the mutations in scan order; non-null. |

### Returns
`void`

---

## enqueueCommandMutation

### Signature
```java
private void enqueueCommandMutation(BlockPos pos, BlockState state)
```

### Description
Appends the command(s) that set one block. With `Configs.Generic.COMMAND_USE_WORLDEDIT` enabled it queues `/pos1`, `/pos2` and `/set <state>` (three commands); otherwise it queues one `COMMAND_NAME_SETBLOCK` command with `x y z <serialized state>` plus `" strict"` when `COMMAND_USE_STRICT` is on. The block state is serialized with `BlockStateParser.serialize`, and `commandMutationCommandsPrepared` counts the queued commands.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Absolute world position to change. |
| `state` | `BlockState` | Target state; serialized into the command text. |

### Returns
`void`

---

## ensureCommandFeedbackReady

### Signature
```java
private boolean ensureCommandFeedbackReady()
```

### Description
Suppresses the chat spam the command path would otherwise produce. When `COMMAND_DISABLE_FEEDBACK` is off or no player exists it finishes immediately; otherwise it registers `commandFeedbackListener` with `DataManager.addChatListener`, sends `gamerule send_command_feedback`, and waits up to `COMMAND_FEEDBACK_PROBE_TIMEOUT_NANOS` for the reply. A timeout completes the probe and removes the listener, so a missing or non-standard reply only costs two seconds, not a hang.

### Parameters
None.

### Returns
`boolean`  -  `true` when the probe is finished or unnecessary, `false` while waiting for the gamerule reply.

---

## checkCommandMutationFeedbackGameRuleState

### Signature
```java
private boolean checkCommandMutationFeedbackGameRuleState(Component message)
```

### Description
Chat listener invoked for incoming messages while the probe is active. It reacts only to a `MutableComponent` whose contents are `TranslatableContents` with key `"commands.gamerule.query"`; it then stores whether the single argument equals `"true"`, marks the probe complete, and, when feedback was enabled, immediately sends `gamerule send_command_feedback false`. Returning `true` tells Litematica's chat-listener chain that the message was consumed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `message` | `Component` | Chat message being dispatched; non-null, and only gamerule query replies are consumed. |

### Returns
`boolean`  -  `true` if the message was the gamerule query reply and was consumed, `false` otherwise.

---

## sendQueuedCommandMutationCommands

### Signature
```java
private boolean sendQueuedCommandMutationCommands() throws IOException
```

### Description
Sends up to `Configs.Generic.COMMAND_LIMIT` (minimum 1) commands from `commandMutationQueue` through `player.connection.sendCommand`, then delays the next batch by `COMMAND_TASK_INTERVAL - 1` ticks. It returns immediately when the queue is empty and fails with `IOException("Cannot send remote command apply: client player is unavailable")` when there is no local player.

### Parameters
None.

### Returns
`boolean`  -  `true` when the queue is empty after sending, `false` while commands remain or the inter-batch delay is still counting down.

---

## restoreCommandFeedback

### Signature
```java
private void restoreCommandFeedback()
```

### Description
Removes the chat listener and, if the probe found `send_command_feedback` was enabled, sends `gamerule send_command_feedback true` to put the server back the way it was. It is called at the end of the sparse command path and from `stop`, and clears `commandFeedbackShouldRestore` so the gamerule is restored at most once.

### Parameters
None.

### Returns
`void`

---

## removeCommandFeedbackListener

### Signature
```java
private void removeCommandFeedbackListener()
```

### Description
Unregisters `commandFeedbackListener` from `DataManager` exactly once, using `commandFeedbackListenerRegistered` as the guard. It is safe to call when the listener was never registered.

### Parameters
None.

### Returns
`void`

---

## stripUnsupportedCommandPayloads

### Signature
```java
private void stripUnsupportedCommandPayloads(LitematicaSchematic currentSchematic)
```

### Description
Removes data that commands cannot write: for every region it clears the block-entity map and the entity list (counting both), because `/set` and `setblock` place a bare block state. The schematic object is mutated in place, so callers must not reuse it for a payload-carrying backend afterwards.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentSchematic` | `LitematicaSchematic` | Schematic whose region payloads are cleared; non-null. |

### Returns
`void`

---

## prepareEntityCleanupCommands

### Signature
```java
private void prepareEntityCleanupCommands()
```

### Description
Enqueues the void-entity cleanup commands once (`entityCleanupPrepared`) by calling `enqueueVoidEntityCleanupCommands`, then logs the region count, command count, hold coordinates, radii and batch size. Items, mobs and dropped entities left inside a region would otherwise survive a block-only paste.

### Parameters
None.

### Returns
`void`

---

## prepareFurnaceXpCleanupCommands

### Signature
```java
private void prepareFurnaceXpCleanupCommands()
```

### Description
Feeds the cleanup queue one work unit at a time while it is empty. When furnace candidates are available (always in sparse modes, or when supplied preflight) it delegates to `prepareCandidateFurnaceXpCleanupCommands`; for `CLEAR` it takes the next chunk of `cleanupPlan`, skips positions in unloaded chunks, and enqueues a `data remove` command for each furnace-like block found.

### Parameters
None.

### Returns
`void`

---

## prepareCandidateFurnaceXpCleanupCommands

### Signature
```java
private void prepareCandidateFurnaceXpCleanupCommands()
```

### Description
Walks the candidate list from `furnaceXpCleanupChunkIndex` until one command is queued or the list is exhausted, skipping positions in unloaded chunks and positions that are no longer furnace-like. Each accepted position gets a `data remove block <x> <y> <z> RecipesUsed` command.

### Parameters
None.

### Returns
`void`

---

## furnaceXpCleanupComplete

### Signature
```java
private boolean furnaceXpCleanupComplete()
```

### Description
Reports whether the cleanup cursor has reached the size of the active work unit list, which is what lets `step()` advance from `CLEAR_FURNACE_XP` to `SEND_PASTE`. Positions in unloaded chunks still count as visited, so an area with unloaded sections cannot stall the phase.

### Parameters
None.

### Returns
`boolean`  -  `true` when `furnaceXpCleanupChunkIndex >= furnaceXpCleanupWorkUnits()`.

---

## furnaceXpCleanupWorkUnits

### Signature
```java
private int furnaceXpCleanupWorkUnits()
```

### Description
Returns the size of the list the cleanup cursor indexes into: the candidate list when one is active, otherwise the chunk count of the scan plan. The scan plan is required only in the latter case, so a missing plan fails with `NullPointerException` rather than silently reporting zero units.

### Parameters
None.

### Returns
`int`  -  number of candidate positions or planned chunks.

---

## furnaceXpCleanupSource

### Signature
```java
private String furnaceXpCleanupSource()
```

### Description
Names where the furnace candidates came from, for the completion diagnostic: `"sparse"` in every non-`CLEAR` mode (the planner collected its own list), `"scan"` for `CLEAR` without a supplied list, and `"preflight"` when the request carried candidates.

### Parameters
None.

### Returns
`String`  -  `"sparse"`, `"scan"` or `"preflight"`.

---

## activeFurnaceXpCleanupCandidates

### Signature
```java
@Nullable
private List<BlockPos> activeFurnaceXpCleanupCandidates()
```

### Description
Returns the candidate list currently driving furnace cleanup: the sparse planner's list in non-`CLEAR` modes (required to exist, so it fails with `NullPointerException` if the planner was never created), or the request's optional list in `CLEAR` mode. A `null` return means cleanup must scan the site through `cleanupPlan`.

### Parameters
None.

### Returns
`List<BlockPos>`  -  candidate positions, or `null` when no list applies.

---

## enqueueFurnaceRecipesUsedCleanupCommand

### Signature
```java
private void enqueueFurnaceRecipesUsedCleanupCommand(BlockPos pos)
```

### Description
Appends `data remove block <x> <y> <z> RecipesUsed` to `cleanupCommandQueue` and increments `furnaceXpCleanupCommandsPrepared`. Removing the `RecipesUsed` compound is what prevents the furnace from dropping stored experience when it is broken or overwritten by the paste.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Absolute position of a known furnace-like block. |

### Returns
`void`

---

## isFurnaceLike

### Signature
```java
private static boolean isFurnaceLike(BlockState state)
```

### Description
Tests whether a state is one of the three blocks that store `RecipesUsed`: `Blocks.FURNACE`, `Blocks.BLAST_FURNACE` or `Blocks.SMOKER`. It checks the block only, ignoring facing and lit properties.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `state` | `BlockState` | State read from the level; non-null. |

### Returns
`boolean`  -  `true` for furnace, blast furnace and smoker states.

---

## enqueueVoidEntityCleanupCommands

### Signature
```java
private int enqueueVoidEntityCleanupCommands()
```

### Description
Builds two commands per tracked region: a `tp @e[type=!player,...]` that selects non-player entities inside the region box and moves them to the region centre at Y `-9999`, and a `kill @e[type=!player,...]` over the small box around that hold point (`8` blocks horizontally, `16` vertically). The region box uses the site origin plus the region's `min` and `size` from the manifest. Returns the number of commands queued.

### Parameters
None.

### Returns
`int`  -  twice the number of regions (`2` commands per region).

---

## sendQueuedCleanupCommands

### Signature
```java
private boolean sendQueuedCleanupCommands()
```

### Description
Sends at most `CLEANUP_COMMANDS_PER_TICK` (4) commands from `cleanupCommandQueue` through the local player. When no player exists it drops the whole queue and reports completion, so losing the connection cannot block the phase machine.

### Parameters
None.

### Returns
`boolean`  -  `true` when the queue is empty after sending, `false` while cleanup commands remain.

---

## writeAndReloadTempSchematic

### Signature
```java
private LitematicaSchematic writeAndReloadTempSchematic(LitematicaSchematic currentSchematic) throws IOException
```

### Description
Writes the in-memory schematic to `<repo>/.git/lvc-cache/remote-apply-<handle id>.litematic` and reloads it with `LitematicaSchematic.createFromFile`, because Litematica's command paste task needs a file-backed schematic. A failed write throws `IOException("Failed to write remote apply litematic: <path>")` and a failed reload `IOException("Failed to reload remote apply litematic: <path>")`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentSchematic` | `LitematicaSchematic` | Schematic to persist; non-null, and already stripped of block entities and entities. |

### Returns
`LitematicaSchematic`  -  the reloaded, file-backed copy that Litematica holds.

---

## resolveTargetCommit

### Signature
```java
private RevCommit resolveTargetCommit(Repository repository) throws Exception
```

### Description
Resolves the commit to apply. When the request carries a commit id it defers to `LvcGitTreeReader.resolveCommit` (trimmed, `"<id>^{commit}"` then raw object id, unknown ids throw `IOException`); otherwise it resolves `HEAD^{commit}`, falls back to `HEAD`, and fails with `IOException("LVC repository has no HEAD commit")` when the repository has no commit at all. The commit is parsed through the task's `RevWalk`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open JGit repository; non-null and the same instance `revWalk` was created from. |

### Returns
`RevCommit`  -  parsed target commit (the request's id or HEAD).

---

## capturePreviousHead

### Signature
```java
private void capturePreviousHead(Repository repository) throws IOException
```

### Description
Records the pre-operation Git state for the journal: `previousHead` is the resolved HEAD id (or `null` for an empty repository), and `previousBranch` is the short branch name when `getFullBranch()` starts with `Constants.R_HEADS`, otherwise `null` for a detached HEAD. Nothing is written yet; the values are consumed by `writeJournalIfNeeded`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open JGit repository; non-null. |

### Returns
`void`

---

## readCommitObject

### Signature
```java
private byte[] readCommitObject(RevCommit commit, String objectId) throws IOException
```

### Description
Reads one LVC chunk object from the commit's tree at `LvcChunkStore.objectRepositoryPath(objectId)` through `LvcGitTreeReader.readCommitFile`. It is the object-id resolver handed to `LvcSemanticSchematicBuilder.beginSchematicBuild`, so a commit whose manifest references a missing object fails with `IOException("Commit <id> is missing LVC object: <objectId>")` instead of producing a partial schematic.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `RevCommit` | Commit being read; non-null. |
| `objectId` | `String` | Content hash from the site's hash index; non-null. |

### Returns
`byte[]`  -  the encoded chunk object; never `null`.

---

## requireRepository

### Signature
```java
private Repository requireRepository()
```

### Description
Returns `git.getRepository()`, failing with `IllegalStateException("LVC remote apply task has no open Git repository")` when Git was never opened. Unlike the other `require*` helpers it raises `IllegalStateException` rather than `NullPointerException`, because a missing repository means the mode/phase combination is wrong (`CLEAR` never opens Git).

### Parameters
None.

### Returns
`Repository`  -  the open JGit repository.

---

## requireBuildSession

### Signature
```java
private LvcSemanticSchematicBuilder.BuildSession requireBuildSession()
```

### Description
Accessor for the incremental build session created in `init` and drained during the `BUILD` phase. It fails with `NullPointerException` (message `"buildSession"`) in `CLEAR` mode, where no session exists because the schematic is built in one call.

### Parameters
None.

### Returns
`LvcSemanticSchematicBuilder.BuildSession`  -  the session created in `init`.

---

## requireTargetCommit

### Signature
```java
private RevCommit requireTargetCommit()
```

### Description
Accessor for the resolved target commit, used wherever a phase needs the commit id (journal, Git move, diagnostics). It fails with `NullPointerException` (message `"targetCommit"`) in `CLEAR` mode, where no commit is resolved.

### Parameters
None.

### Returns
`RevCommit`  -  the target commit.

---

## requireBackend

### Signature
```java
private LvcWorldBackend requireBackend()
```

### Description
Accessor for the backend resolved in `init`, used by nearly every phase and by `finishRemoteApply` for the `lossy` flag. It fails with `NullPointerException` (message `"backend"`) before `init` or after a failed resolution.

### Parameters
None.

### Returns
`LvcWorldBackend`  -  the resolved backend (`SERVUX` or `COMMANDS`; `DIRECT` is rejected).

---

## requireManifest

### Signature
```java
private LvcManifest requireManifest()
```

### Description
Accessor for the manifest read in `init` (working tree for `CLEAR`, target commit otherwise). It supplies the site and project name to placement resolution, cleanup planning and placement naming, and fails with `NullPointerException` (message `"manifest"`) before `init`.

### Parameters
None.

### Returns
`LvcManifest`  -  the active manifest.

---

## requireSiteId

### Signature
```java
private String requireSiteId()
```

### Description
Accessor for the site id chosen by `LvcSemanticRepository.defaultSiteId`. It addresses the site in the manifest for placement, cleanup and naming, and fails with `NullPointerException` (message `"siteId"`) before `init`.

### Parameters
None.

### Returns
`String`  -  the site id being applied.

---

## requirePlacement

### Signature
```java
private LvcSitePlacement requirePlacement()
```

### Description
Accessor for the site placement resolved in `preparePlacementState`, used for the dimension, the origin and the placement name. It fails with `NullPointerException` (message `"placement"`) if placement resolution did not run.

### Parameters
None.

### Returns
`LvcSitePlacement`  -  the placement being applied to.

---

## requireCleanupPlan

### Signature
```java
private LvcSiteWorkPlan requireCleanupPlan()
```

### Description
Accessor for the `CLEAR`-mode scan plan, used by `prepareFurnaceXpCleanupCommands` and `furnaceXpCleanupWorkUnits`. It fails with `NullPointerException` (message `"cleanupPlan"`) whenever a candidate list is driving cleanup instead, so a caller must consult `activeFurnaceXpCleanupCandidates` first.

### Parameters
None.

### Returns
`LvcSiteWorkPlan`  -  the scan plan over the site's tracked positions.

---

## requireOrigin

### Signature
```java
private BlockPos requireOrigin()
```

### Description
Accessor for the placement origin converted to a `BlockPos`, the anchor every project coordinate is offset from: cleanup boxes, schematic placement and the client shadow sync all use it. It fails with `NullPointerException` (message `"origin"`) before `preparePlacementState`.

### Parameters
None.

### Returns
`BlockPos`  -  world position of project coordinate `(0, 0, 0)`.

---

## targetCommitName

### Signature
```java
@Nullable
private String targetCommitName()
```

### Description
Returns the target commit's 40-character id, or `null` when no commit was resolved (the `CLEAR` path). It is used for diagnostics, the refresh marker and the derived placement name, all of which tolerate a missing id.

### Parameters
None.

### Returns
`String`  -  the commit id, or `null` in `CLEAR` mode.

---

## remotePlacementName

### Signature
```java
private String remotePlacementName()
```

### Description
Builds the Litematica placement name used for the temporary pastes: the manifest project name, `" Gitmatica "`, and a suffix that is the first eight characters of the target commit id or, when there is no commit, the lower-cased mode name (e.g. `clear`). The result is capped by the eight-character slice rather than by any length limit.

### Parameters
None.

### Returns
`String`  -  `"<project name> Gitmatica <suffix>"`.

---

## restoreCommandConfig

### Signature
```java
private void restoreCommandConfig()
```

### Description
Closes `commandConfigScope` if one is open, which puts back the replacement, layer, NBT and ignore-entities paste settings captured by `LvcCommandPasteConfigScope.apply()`, then clears the field so a second call does nothing. `stop` and the Litematica completion listener both call it.

### Parameters
None.

### Returns
`void`

---

## cleanupCommandPlacement

### Signature
```java
private void cleanupCommandPlacement()
```

### Description
Removes the temporary placement from `DataManager.getSchematicPlacementManager()` (with metadata removal enabled) and the file-backed schematic from `SchematicHolder`, then clears both fields. Called from the Litematica completion and abort callbacks so a finished paste leaves nothing behind in the placement list.

### Parameters
None.

### Returns
`void`

---

## ServuxPastePayload (class)

### Signature
```java
private static final class ServuxPastePayload
```

### Description
Encoder and slice transmitter for one Servux paste packet. It owns the `FriendlyByteBuf` that holds the `-1` varint plus the serialized paste NBT, records the NBT size, the inline ceiling and the total encoded size, and tracks how many bytes and slices have been sent. Slices are cut at `PacketSplitter.MAX_PAYLOAD_PER_PACKET_C2S`, the first slice is prefixed with the total encoded length, and `release()` frees the buffer exactly once.

### Parameters
None.

### Returns
`ServuxPastePayload`  -  the payload type; instances are created only by `createServuxPastePayload`.

---

## ServuxPastePayload (Constructor)

### Signature
```java
private ServuxPastePayload(FriendlyByteBuf buffer, int nbtBytes, int maxInlineBytes)
```

### Description
Stores the buffer (null-checked), the NBT size and the inline ceiling, then derives `encodedBytes` from the buffer's writer index and `totalSlices` as `ceil(encodedBytes / MAX_PAYLOAD_PER_PACKET_C2S)` with a minimum of one, and finally resets the reader index to zero so `sendNextBatch` can read the encoded bytes from the start. No copy of the buffer is made, so the payload owns it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `buffer` | `FriendlyByteBuf` | Buffer positioned at the end of the encoded payload; non-null and owned by the payload afterwards. |
| `nbtBytes` | `int` | Size of the NBT tag before framing, used for diagnostics and the size guard. |
| `maxInlineBytes` | `int` | Ceiling that was checked before encoding, kept for diagnostics. |

### Returns
`ServuxPastePayload` instance.

---

## sendNextBatch

### Signature
```java
private int sendNextBatch(ClientPacketListener connection)
```

### Description
Writes up to `SERVUX_PACKET_SLICES_PER_TICK` slices, stopping early once `SERVUX_PACKET_SEND_BUDGET_NANOS` has elapsed. Each slice is a fresh buffer sized to the next `MAX_PAYLOAD_PER_PACKET_C2S`-bounded chunk (plus five bytes on the first slice for the total-length varint), handed to `ServuxLitematicaHandler.encodeWithSplitter` for the splitter framing, and released in a `finally` block. Returns how many slices were sent.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `connection` | `ClientPacketListener` | Connection the slices are written to; non-null, checked by `sendServuxPaste`. |

### Returns
`int`  -  number of slices sent in this call, possibly `0`.

---

## isComplete

### Signature
```java
private boolean isComplete()
```

### Description
Reports whether every encoded byte has been handed to the splitter, i.e. `sentBytes >= encodedBytes`. It is also the loop guard of `sendNextBatch`.

### Parameters
None.

### Returns
`boolean`  -  `true` when nothing is left to send.

---

## release

### Signature
```java
private void release()
```

### Description
Releases the owned buffer once, guarded by `released`, so the Netty reference count cannot be decremented twice when both the send path and `stop` run.

### Parameters
None.

### Returns
`void`

---

## nbtBytes

### Signature
```java
private int nbtBytes()
```

### Description
Returns the size of the paste NBT before framing, as measured by `CompoundTag.sizeInBytes()` when the payload was created.

### Parameters
None.

### Returns
`int`  -  NBT size in bytes.

---

## maxInlineBytes

### Signature
```java
private int maxInlineBytes()
```

### Description
Returns the inline ceiling that `createServuxPastePayload` enforced (`servuxPasteMaxInlineBytes()`), reported next to the payload size in diagnostics.

### Parameters
None.

### Returns
`int`  -  the byte ceiling.

---

## encodedBytes

### Signature
```java
private int encodedBytes()
```

### Description
Returns the total encoded size of the buffer including the `-1` varint, captured from the writer index at construction.

### Parameters
None.

### Returns
`int`  -  encoded payload size in bytes.

---

## sentBytes

### Signature
```java
private int sentBytes()
```

### Description
Returns how many payload bytes have been written to the splitter so far; `isComplete` compares it with `encodedBytes`.

### Parameters
None.

### Returns
`int`  -  bytes sent.

---

## totalSlices

### Signature
```java
private int totalSlices()
```

### Description
Returns the planned slice count, computed at construction as the ceiling of `encodedBytes / MAX_PAYLOAD_PER_PACKET_C2S`, at least `1`.

### Parameters
None.

### Returns
`int`  -  total slices for this payload.

---

## sentSlices

### Signature
```java
private int sentSlices()
```

### Description
Returns how many slices have been written, used together with `totalSlices` for the HUD progress line.

### Parameters
None.

### Returns
`int`  -  slices sent.

---

## ClientSchematicShadowSync (class)

### Signature
```java
private static final class ClientSchematicShadowSync
```

### Description
Incremental mirror of a pasted schematic into the client level. It walks every region's block-state container in `x`/`z`/`y` order, writes states that differ from the client level with `Block.UPDATE_CLIENTS | Block.UPDATE_KNOWN_SHAPE`, and remembers the touched sections and chunks so `refreshRenderState` can invalidate them. It only reads and writes the client level; the server-side paste is what actually changes the world.

### Parameters
None.

### Returns
`ClientSchematicShadowSync`  -  the sync type; instances are created only by `syncServuxClientShadow`.

---

## ClientSchematicShadowSync (Constructor)

### Signature
```java
private ClientSchematicShadowSync(ClientLevel clientLevel, LitematicaSchematic schematic, BlockPos origin)
```

### Description
Null-checks and stores the level, schematic and origin, freezes the region names from `schematic.getAreas().keySet()` into a `List.copyOf`, and sums the volume of every region container into `totalVolume` for progress display. A region without a container fails in `Objects.requireNonNull` here rather than mid-scan.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `clientLevel` | `ClientLevel` | Level to mirror into; non-null and in the same dimension as the task's world. |
| `schematic` | `LitematicaSchematic` | Schematic that was pasted; non-null and already built. |
| `origin` | `BlockPos` | World origin the region positions are offset from; non-null. |

### Returns
`ClientSchematicShadowSync` instance.

---

## processNextBatch

### Signature
```java
private boolean processNextBatch()
```

### Description
Processes blocks until `SERVUX_CLIENT_SYNC_BUDGET_NANOS` (4 ms) is used up or all regions are done, advancing the cursor with `advance`. Structure-void states are counted and skipped (they mark positions that must not be touched), everything else goes through `applyTargetBlock`. It returns `true` when the last region has been consumed.

### Parameters
None.

### Returns
`boolean`  -  `true` when the whole schematic has been visited.

---

## applyTargetBlock

### Signature
```java
private void applyTargetBlock(BlockPos regionPos, BlockState targetState, BlockPos.MutableBlockPos mutable)
```

### Description
Converts the current cursor and region position into world coordinates, skips the block when its chunk is not loaded on the client, and otherwise records the site as pasted plus the section and chunk for the later render refresh. The client block is only written when `statesEquivalent` reports a difference, so the number of actual `setBlock` calls is the `changedBlocks` counter.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `regionPos` | `BlockPos` | Position of the region inside the schematic. |
| `targetState` | `BlockState` | State from the schematic to mirror. |
| `mutable` | `BlockPos.MutableBlockPos` | Scratch position reused across blocks. |

### Returns
`void`

---

## advance

### Signature
```java
private void advance(Vec3i size)
```

### Description
Advances the cursor in `x` first, then `z`, then `y`, wrapping at the region's size. The nesting means one pass of the inner loop covers a whole horizontal layer per `y`, which is the order the container is read in.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `size` | `Vec3i` | Size of the current region container. |

### Returns
`void`

---

## refreshRenderState

### Signature
```java
private void refreshRenderState()
```

### Description
Invalidates rendering for everything the mirror touched: each recorded section is marked dirty with neighbours on the client level, and each recorded chunk is passed to `SchematicWorldRefresher.INSTANCE.markSchematicChunksForRenderUpdate`. Without this the client would keep drawing the pre-paste schematic overlay.

### Parameters
None.

### Returns
`void`

---

## chunkKey

### Signature
```java
private static long chunkKey(int x, int z)
```

### Description
Packs a chunk coordinate pair into one `long` for the `renderChunks` set: `x` in the low 32 bits and `z` in the high 32 bits, masking both to unsigned 32-bit values so negative coordinates round-trip.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Chunk x coordinate. |
| `z` | `int` | Chunk z coordinate. |

### Returns
`long`  -  packed chunk key.

---

## chunkKeyX

### Signature
```java
private static int chunkKeyX(long key)
```

### Description
Extracts the chunk x coordinate from a key produced by `chunkKey` by truncating the low 32 bits.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `key` | `long` | Packed chunk key. |

### Returns
`int`  -  the original x coordinate.

---

## chunkKeyZ

### Signature
```java
private static int chunkKeyZ(long key)
```

### Description
Extracts the chunk z coordinate from a key produced by `chunkKey` by shifting the high 32 bits down.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `key` | `long` | Packed chunk key. |

### Returns
`int`  -  the original z coordinate.

---

## statesEquivalent

### Signature
```java
private static boolean statesEquivalent(BlockState currentState, BlockState targetState)
```

### Description
Compares two states for mirroring purposes: equal states match, and any two air states are treated as equal even when their block differs (for example cave air versus void air), which avoids pointless client writes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentState` | `BlockState` | State currently in the client level. |
| `targetState` | `BlockState` | State from the schematic. |

### Returns
`boolean`  -  `true` when no write is needed.

---

## regionCount

### Signature
```java
private int regionCount()
```

### Description
Returns the number of regions in the schematic, i.e. the frozen region-name count. Used only in the start diagnostic of the sync.

### Parameters
None.

### Returns
`int`  -  number of regions being mirrored.

---

## processedVolume

### Signature
```java
private long processedVolume()
```

### Description
Returns the number of block positions visited so far, including structure-void and unloaded-chunk positions. It drives the HUD progress line and the completion diagnostic.

### Parameters
None.

### Returns
`long`  -  processed position count.

---

## totalVolume

### Signature
```java
private long totalVolume()
```

### Description
Returns the summed volume of all region containers, computed at construction. It is the denominator of the progress display and does not change during the sync.

### Parameters
None.

### Returns
`long`  -  total positions to process.

---

## pastedBlocks

### Signature
```java
private int pastedBlocks()
```

### Description
Returns how many positions were considered pasteable, meaning the block was not structure void and its chunk was loaded. It counts positions, not writes.

### Parameters
None.

### Returns
`int`  -  pasteable position count.

---

## changedBlocks

### Signature
```java
private int changedBlocks()
```

### Description
Returns how many client blocks were actually rewritten because the existing state differed. It is always less than or equal to `pastedBlocks`.

### Parameters
None.

### Returns
`int`  -  number of `setBlock` calls made.

---

## skippedStructureVoid

### Signature
```java
private int skippedStructureVoid()
```

### Description
Returns how many positions held `Blocks.STRUCTURE_VOID`, which marks blocks the sparse diff excluded so the paste leaves them alone; the mirror skips them too.

### Parameters
None.

### Returns
`int`  -  structure-void position count.

---

## skippedUnloaded

### Signature
```java
private int skippedUnloaded()
```

### Description
Returns how many positions were skipped because the client level has no chunk there. Those blocks are not counted as pasted or changed.

### Parameters
None.

### Returns
`int`  -  unloaded position count.

---

## renderSectionCount

### Signature
```java
private int renderSectionCount()
```

### Description
Returns the number of distinct 16x16x16 sections recorded for the render refresh.

### Parameters
None.

### Returns
`int`  -  distinct section count.

---

## renderChunkCount

### Signature
```java
private int renderChunkCount()
```

### Description
Returns the number of distinct chunks recorded for the schematic render refresh.

### Parameters
None.

### Returns
`int`  -  distinct chunk count.

---

## Mode (enum)

### Signature
```java
public enum Mode
```

### Description
The public mode of an apply operation. Each constant carries the task display name, the journal operation to record and the journal phase string that is also reused as the refresh-marker reason:

- `CHECKOUT`  -  `"LVC Checkout"`, journal operation `CHECKOUT`, phase `"checkout"`; detached-commit checkout.
- `CHECKOUT_BRANCH`  -  `"LVC Checkout Branch"`, journal operation `CHECKOUT`, phase `"checkout"`; checkout that also moves the branch.
- `DISCARD`  -  `"LVC Discard Changes"`, journal operation `DISCARD`, phase `"discard"`; resets the working tree to HEAD.
- `CLEAR`  -  `"LVC Clear Area"`, journal operation `CLEAR`, phase `"clear"`; pastes an all-air schematic over the site.
- `DELETE_VERSION`  -  `"LVC Delete Version"`, journal operation `DELETE_VERSION`, phase `"restore"`; moves a branch back to a commit.
- `MERGE`  -  `"LVC Merge Branch"`, journal operation `MERGE`, phase `"restore"`; applies an already-created merge commit.

### Parameters
None.

### Returns
`Mode`  -  the mode type; constants are fixed at compile time.

---

## Mode (Constructor)

### Signature
```java
Mode(String displayName, LvcOperationJournal.Operation journalOperation, String journalPhase)
```

### Description
Stores the three per-constant attributes. It performs no validation, so the values are the literals written in the constant declarations.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `displayName` | `String` | Task display name passed to `LvcTaskBase`, e.g. `"LVC Checkout"`. |
| `journalOperation` | `LvcOperationJournal.Operation` | Operation recorded in the journal and refresh marker. |
| `journalPhase` | `String` | Journal phase string and refresh-marker reason, e.g. `"checkout"`. |

### Returns
`Mode` instance.

---

## Phase (enum)

### Signature
```java
private enum Phase
```

### Description
Internal states of the tick-sliced machine, each with a short label shown on the HUD. The declaration order is also the execution order, and `step()` handles them in that order:

- `REQUEST_SERVUX_DATA`  -  `"read server data"`; waits for all Servux entity columns.
- `BUILD`  -  `"build target"`; drains the schematic build session.
- `PREPARE_SERVUX_PAYLOAD`  -  `"prepare servux payload"`; waits for the async encoded payload.
- `WRITE_JOURNAL`  -  `"prepare Git"`; writes the journal and moves Git.
- `CLEAR_ENTITIES`  -  `"void entity cleanup"`; teleports and kills leftover entities.
- `CLEAR_FURNACE_XP`  -  `"clear furnace xp"`; strips `RecipesUsed` from furnaces.
- `SEND_PASTE`  -  `"send paste"`; sends Servux slices or schedules the command paste.
- `WAIT_COMMANDS`  -  `"wait commands"`; waits for Litematica's paste task to report.
- `SYNC_CLIENT`  -  `"sync client"`; mirrors the paste into the client level.
- `FINISH`  -  `"finish"`; writes the marker, deletes the journal and stores the result.
- `DONE`  -  `"done"`; terminal state, returns `true` on every further call.

### Parameters
None.

### Returns
`Phase`  -  the phase type; only used inside the task.

---

## Phase (Constructor)

### Signature
```java
Phase(String label)
```

### Description
Stores the HUD label for the constant. No validation is performed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `label` | `String` | Human-readable phase label shown in `updateProgressHud`. |

### Returns
`Phase` instance.

---

## Result (record)

### Signature
```java
public record Result(Mode mode, LvcWorldBackend backend, int regionCount, boolean lossy,
                     boolean commandPasteScheduled)
```

### Description
Outcome handed to the success callback. `mode` is the apply mode, `backend` the resolved backend, `regionCount` the number of tracked regions acted on, `lossy` the backend's lossiness flag (true for `COMMANDS`, which cannot write block entities or entities), and `commandPasteScheduled` reports whether Litematica's command paste task was scheduled - it stays `false` for the Servux packet path and for the sparse per-block commands, which do not use that task. No compact constructor is declared, so the canonical constructor performs no validation and the accessors are implicit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mode` | `Mode` | Mode that was applied. |
| `backend` | [`LvcWorldBackend`](../world/LvcWorldBackend.md) | Backend used for the apply. |
| `regionCount` | `int` | Number of tracked sub-regions. |
| `lossy` | `boolean` | `true` when the backend cannot capture block entities and entities. |
| `commandPasteScheduled` | `boolean` | `true` when Litematica's command paste task was scheduled; `false` for Servux and for the sparse command mutations. |

### Returns
`Result` instance.

---

## See Also

- **Software Detailed Design:** [LvcRemoteServerApplyTask_SDD.md](./LvcRemoteServerApplyTask_SDD.md)
