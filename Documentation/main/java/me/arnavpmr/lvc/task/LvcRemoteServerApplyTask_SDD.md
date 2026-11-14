# LvcRemoteServerApplyTask — Software Detailed Design

> **API Documentation:** [LvcRemoteServerApplyTask.md](./LvcRemoteServerApplyTask.md)  
> **Source File:** [LvcRemoteServerApplyTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcRemoteServerApplyTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `checkout()` (no cleanup candidates)](#6-checkout-no-cleanup-candidates)
- [7. `checkout()` (with cleanup candidates)](#7-checkout-with-cleanup-candidates)
- [8. `discard()`](#8-discard)
- [9. `clear()`](#9-clear)
- [10. `deleteVersion()`](#10-deleteversion)
- [11. `merge()`](#11-merge)
- [12. `validateRemoteApplyReady()`](#12-validateremoteapplyready)
- [13. `init()`](#13-init)
- [14. `step()`](#14-step)
- [15. `shouldContinueWithinTick()`](#15-shouldcontinuewithintick)
- [16. `result()`](#16-result)
- [17. `stop()`](#17-stop)
- [18. `updateProgressHud()`](#18-updateprogresshud)
- [19. `preparePlacementState()`](#19-prepareplacementstate)
- [20. `validateCommandClearReadableIfNeeded()`](#20-validatecommandclearreadableifneeded)
- [21. `shouldBuildSparseTargetSchematic()`](#21-shouldbuildsparsetargetschematic)
- [22. `sparseSkippedBlocks()`](#22-sparseskippedblocks)
- [23. `processRemotePaste()`](#23-processremotepaste)
- [24. `validateRemoteBackendReady()`](#24-validateremotebackendready)
- [25. `hasGamemasterCommandPermission()`](#25-hasgamemastercommandpermission)
- [26. `writeJournalAndMoveGit()`](#26-writejournalandmovegit)
- [27. `writeJournalIfNeeded()`](#27-writejournalifneeded)
- [28. `finishRemoteApply()`](#28-finishremoteapply)
- [29. `sendServuxPaste()`](#29-sendservuxpaste)
- [30. `prepareServuxPastePayloadIfNeeded()`](#30-prepareservuxpastepayloadifneeded)
- [31. `completeServuxPastePayloadIfReady()`](#31-completeservuxpastepayloadifready)
- [32. `createServuxPastePayload()`](#32-createservuxpastepayload)
- [33. `createServuxPastePlacement()`](#33-createservuxpasteplacement)
- [34. `servuxPasteMaxInlineBytes()`](#34-servuxpastemaxinlinebytes)
- [35. `unwrapServuxPayloadException()`](#35-unwrapservuxpayloadexception)
- [36. `syncServuxClientShadow()`](#36-syncservuxclientshadow)
- [37. `scheduleCommandPaste()`](#37-schedulecommandpaste)
- [38. `processSparseCommandMutations()`](#38-processsparsecommandmutations)
- [39. `prepareSparseCommandMutationCommands()`](#39-preparesparsecommandmutationcommands)
- [40. `enqueueCommandMutation()`](#40-enqueuecommandmutation)
- [41. `ensureCommandFeedbackReady()`](#41-ensurecommandfeedbackready)
- [42. `checkCommandMutationFeedbackGameRuleState()`](#42-checkcommandmutationfeedbackgamerulestate)
- [43. `sendQueuedCommandMutationCommands()`](#43-sendqueuedcommandmutationcommands)
- [44. `restoreCommandFeedback()`](#44-restorecommandfeedback)
- [45. `removeCommandFeedbackListener()`](#45-removecommandfeedbacklistener)
- [46. `stripUnsupportedCommandPayloads()`](#46-stripunsupportedcommandpayloads)
- [47. `prepareEntityCleanupCommands()`](#47-prepareentitycleanupcommands)
- [48. `prepareFurnaceXpCleanupCommands()`](#48-preparefurnacexpcleanupcommands)
- [49. `prepareCandidateFurnaceXpCleanupCommands()`](#49-preparecandidatefurnacexpcleanupcommands)
- [50. `furnaceXpCleanupComplete()`](#50-furnacexpcleanupcomplete)
- [51. `furnaceXpCleanupWorkUnits()`](#51-furnacexpcleanupworkunits)
- [52. `furnaceXpCleanupSource()`](#52-furnacexpcleanupsource)
- [53. `activeFurnaceXpCleanupCandidates()`](#53-activefurnacexpcleanupcandidates)
- [54. `enqueueFurnaceRecipesUsedCleanupCommand()`](#54-enqueuefurnacerecipesusedcleanupcommand)
- [55. `isFurnaceLike()`](#55-isfurnacelike)
- [56. `enqueueVoidEntityCleanupCommands()`](#56-enqueuevoidentitycleanupcommands)
- [57. `sendQueuedCleanupCommands()`](#57-sendqueuedcleanupcommands)
- [58. `writeAndReloadTempSchematic()`](#58-writeandreloadtempschematic)
- [59. `resolveTargetCommit()`](#59-resolvetargetcommit)
- [60. `capturePreviousHead()`](#60-captureprevioushead)
- [61. `readCommitObject()`](#61-readcommitobject)
- [62. `requireRepository()`](#62-requirerepository)
- [63. `requireBuildSession()`](#63-requirebuildsession)
- [64. `requireTargetCommit()`](#64-requiretargetcommit)
- [65. `requireBackend()`](#65-requirebackend)
- [66. `requireManifest()`](#66-requiremanifest)
- [67. `requireSiteId()`](#67-requiresiteid)
- [68. `requirePlacement()`](#68-requireplacement)
- [69. `requireCleanupPlan()`](#69-requirecleanupplan)
- [70. `requireOrigin()`](#70-requireorigin)
- [71. `targetCommitName()`](#71-targetcommitname)
- [72. `remotePlacementName()`](#72-remoteplacementname)
- [73. `restoreCommandConfig()`](#73-restorecommandconfig)
- [74. `cleanupCommandPlacement()`](#74-cleanupcommandplacement)
- [75. `ServuxPastePayload` (class)](#75-servuxpastepayload-class)
- [76. `ServuxPastePayload()` (constructor)](#76-servuxpastepayload-constructor)
- [77. `sendNextBatch()`](#77-sendnextbatch)
- [78. `isComplete()`](#78-iscomplete)
- [79. `release()`](#79-release)
- [80. `nbtBytes()`](#80-nbtbytes)
- [81. `maxInlineBytes()`](#81-maxinlinebytes)
- [82. `encodedBytes()`](#82-encodedbytes)
- [83. `sentBytes()`](#83-sentbytes)
- [84. `totalSlices()`](#84-totalslices)
- [85. `sentSlices()`](#85-sentslices)
- [86. `ClientSchematicShadowSync` (class)](#86-clientschematicshadowsync-class)
- [87. `ClientSchematicShadowSync()` (constructor)](#87-clientschematicshadowsync-constructor)
- [88. `processNextBatch()`](#88-processnextbatch)
- [89. `applyTargetBlock()`](#89-applytargetblock)
- [90. `advance()`](#90-advance)
- [91. `refreshRenderState()`](#91-refreshrenderstate)
- [92. `chunkKey()`](#92-chunkkey)
- [93. `chunkKeyX()`](#93-chunkkeyx)
- [94. `chunkKeyZ()`](#94-chunkkeyz)
- [95. `statesEquivalent()`](#95-statesequivalent)
- [96. `regionCount()`](#96-regioncount)
- [97. `processedVolume()`](#97-processedvolume)
- [98. `totalVolume()`](#98-totalvolume)
- [99. `pastedBlocks()`](#99-pastedblocks)
- [100. `changedBlocks()`](#100-changedblocks)
- [101. `skippedStructureVoid()`](#101-skippedstructurevoid)
- [102. `skippedUnloaded()`](#102-skippedunloaded)
- [103. `renderSectionCount()`](#103-rendersectioncount)
- [104. `renderChunkCount()`](#104-renderchunkcount)
- [105. `Mode` (enum)](#105-mode-enum)
- [106. `Mode()` (constructor)](#106-mode-constructor)
- [107. `Phase` (enum)](#107-phase-enum)
- [108. `Phase()` (constructor)](#108-phase-constructor)
- [109. `Result` (record)](#109-result-record)


## Usage

`LvcRemoteServerApplyTask` is the write path for Gitmatica operations on a multiplayer server, where the client has no direct block access and must either ask the Servux server to paste or fall back to slash commands. It is constructed by the static factories from an `LvcRemoteApplyRequest`, then handed to Litematica's `TaskScheduler`, which calls `init()` once and `execute` every tick; `LvcChunkedTaskBase.execute` gives each tick a 25 ms budget and calls `step()` repeatedly while `shouldContinueWithinTick()` agrees. `init()` runs on the client thread before the first step and may open JGit, so the task owns a `Git` and a `RevWalk` for its whole lifetime; the only work that leaves the client thread is the Servux payload serialization submitted to `CompletableFuture.supplyAsync`. No two instances may target the same repository at once, because the apply mutates the working tree, writes the journal and deletes it at the end.

---

## 1. Overview

The class exists because the singleplayer tasks (`LvcSemanticCheckoutTask`, `LvcSemanticClearTask`) can write the world directly, while a client connected to a remote server cannot: the world it sees is a read-only view and every block change must be requested from the server. `LvcRemoteServerApplyTask` therefore splits an apply into a plan and an ordered set of effects that a remote server accepts. The plan is a target `LitematicaSchematic` built either from the commit's chunk objects (checkout, discard, delete-version, merge) or as an all-air schematic over the site (clear), diffed against the current world by `LvcRemoteSparseTargetPlanner` so that only changed positions are pasted. The effects are, in order: read Servux entity columns when the Servux backend needs them, build the schematic, prepare the Servux paste packet, write the operation journal, move Git, void leftover entities with commands, strip `RecipesUsed` from furnaces with commands, send the paste (a split Servux packet, a Litematica command paste, or per-block `/set` commands), wait for the Litematica task, and mirror the result into the client level so the overlay and collision state match the server.

The implementation is a single-threaded state machine with one cursor, `phase`. Three ordering invariants hold it together. First, durability precedes world mutation: `WRITE_JOURNAL` writes the journal and performs the Git move before any block is changed, so an interrupted apply leaves a journal entry that a later session can find through `LvcOperationJournal.read` and recover. Second, every durable or world-visible action is guarded once (`journalWritten`, `gitMoved`, `entityCleanupPrepared`, `commandMutationsPrepared`, `commandPasteScheduled`), because a phase can be re-entered after a partial tick. Third, the task never mutates the world through the client level except in `SYNC_CLIENT`, which only mirrors what the server has already accepted, and it refuses to run at all on `LvcWorldBackend.DIRECT`. All state is confined to the client thread; the `CompletableFuture` payload is the only object built on the common pool and it is published to the task only through `completeServuxPastePayloadIfReady`.

Nested types:
- `Mode`  -  public enum of the five apply operations; each constant carries the task display name, the `LvcOperationJournal.Operation` to record and the journal/refresh phase string. Constants: `CHECKOUT`, `CHECKOUT_BRANCH`, `DISCARD`, `CLEAR`, `DELETE_VERSION`, `MERGE`.
- `Phase`  -  private enum of the eleven state-machine states with their HUD labels. Constants: `REQUEST_SERVUX_DATA`, `BUILD`, `PREPARE_SERVUX_PAYLOAD`, `WRITE_JOURNAL`, `CLEAR_ENTITIES`, `CLEAR_FURNACE_XP`, `SEND_PASTE`, `WAIT_COMMANDS`, `SYNC_CLIENT`, `FINISH`, `DONE`.
- `Result`  -  public record handed to the success callback (`mode`, `backend`, `regionCount`, `lossy`, `commandPasteScheduled`); it has no compact constructor.
- `ServuxPastePayload`  -  private static final class owning the encoded paste buffer and its slice sender.
- `ClientSchematicShadowSync`  -  private static final class that mirrors the schematic into the client level in time-budgeted batches.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRemoteServerApplyTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.git.LvcGitTreeReader;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.Objects;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;
import javax.annotation.Nullable;
import io.netty.buffer.Unpooled;
import it.unimi.dsi.fastutil.longs.LongIterator;
import it.unimi.dsi.fastutil.longs.LongOpenHashSet;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import net.minecraft.client.Minecraft;
import net.minecraft.client.multiplayer.ClientLevel;
import net.minecraft.client.multiplayer.ClientPacketListener;
import net.minecraft.client.player.LocalPlayer;
import net.minecraft.commands.arguments.blocks.BlockStateParser;
import net.minecraft.core.BlockPos;
import net.minecraft.core.SectionPos;
import net.minecraft.core.Vec3i;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.network.FriendlyByteBuf;
import net.minecraft.network.chat.Component;
import net.minecraft.network.chat.MutableComponent;
import net.minecraft.network.chat.contents.TranslatableContents;
import net.minecraft.server.permissions.Permissions;
import net.minecraft.util.Util;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.state.BlockState;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.interfaces.ICompletionListener;
import fi.dy.masa.malilib.network.PacketSplitter;
import fi.dy.masa.malilib.util.position.LayerRange;
import fi.dy.masa.litematica.config.Configs;
import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.data.EntityDataManager;
import fi.dy.masa.litematica.data.SchematicHolder;
import fi.dy.masa.litematica.network.ServuxLitematicaHandler;
import fi.dy.masa.litematica.scheduler.TaskScheduler;
import fi.dy.masa.litematica.schematic.LitematicaSchematic;
import fi.dy.masa.litematica.schematic.LitematicaSchematic.EntityInfo;
import fi.dy.masa.litematica.schematic.container.LitematicaBlockStateContainer;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.litematica.util.PasteLayerBehavior;
import fi.dy.masa.litematica.util.ReplaceBehavior;
import fi.dy.masa.litematica.util.SchematicWorldRefresher;
import fi.dy.masa.litematica.util.ToBooleanFunction;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.capture.LvcSiteWorkPlan;
import me.arnavpmr.lvc.capture.LvcWorldReader;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.project.LvcProjectPositions;
import me.arnavpmr.lvc.semantic.LvcSemanticSchematicBuilder;
import me.arnavpmr.lvc.semantic.LvcTrackedBlockCursor;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.world.LvcWorldBackend;
```

- Gitmatica, first group (`LvcSemanticRepository`, `LvcTrackingOverlayService`, `LvcGitTreeReader`, `LvcGitBranchOps`)  -  manifest reading, placement lookup, commit object reads and the working-tree moves performed in the journal phase.
- `java.io.IOException`  -  the single checked failure type of `init`, `step` and the journal/Git helpers.
- `java.nio.file.Files`, `java.nio.file.Path`  -  creating the `lvc-cache` directory and naming the temporary litematic.
- `java.util.ArrayDeque`, `java.util.Deque`  -  the two FIFO command queues (`cleanupCommandQueue`, `commandMutationQueue`).
- `java.util.List`, `java.util.Map`, `java.util.Locale`  -  furnace candidate lists, region payload maps and `Locale.ROOT` formatting of every command string and HUD counter.
- `java.util.Objects`  -  the constructor's null checks and the `require*` accessors.
- `java.util.concurrent.CompletableFuture`, `java.util.concurrent.CompletionException`  -  asynchronous Servux payload encoding and its failure unwrapping.
- `javax.annotation.Nullable`  -  documents the optional request fields, the lazily filled collaborators and the nullable return of `targetCommitName`/`activeFurnaceXpCleanupCandidates`.
- `io.netty.buffer.Unpooled`  -  the unpooled buffer behind `FriendlyByteBuf` for the paste payload and its slices.
- `it.unimi.dsi.fastutil.longs.LongIterator`, `it.unimi.dsi.fastutil.longs.LongOpenHashSet`  -  compact sets of packed section and chunk keys in the client shadow sync.
- JGit (`Git`, `Constants`, `ObjectId`, `Repository`, `RevCommit`, `RevWalk`)  -  opening the repository, resolving and capturing HEAD, reading commit files and closing both handles in `stop`.
- Minecraft client (`Minecraft`, `ClientLevel`, `ClientPacketListener`, `LocalPlayer`)  -  the only way to reach the connection (commands, Servux packets) and the client level (shadow sync).
- `BlockStateParser`  -  serializes a `BlockState` into the `/set` and `setblock` command text.
- `BlockPos`, `SectionPos`, `Vec3i`  -  world/project coordinates, section keys for chunk lookups and region sizes during the shadow walk.
- `CompoundTag`, `FriendlyByteBuf`  -  the paste NBT built by `SchematicPlacement.toNbt` and the packet framing around it.
- `Component`, `MutableComponent`, `TranslatableContents`  -  recognizing the `commands.gamerule.query` reply in the chat listener.
- `Permissions`  -  the `COMMANDS_GAMEMASTER` check that gates the whole remote path.
- `Util`  -  `Util.getNanos()` deadlines for the Servux send, client sync and gamerule probe budgets.
- `Level`, `Block`, `Blocks`, `BlockState`  -  world access, the `UPDATE_CLIENTS | UPDATE_KNOWN_SHAPE` flags and furnace identification.
- Malilib (`GuiBase`, `ICompletionListener`, `PacketSplitter`, `LayerRange`)  -  HUD colour codes, the paste task's completion callback, the splitter limits and the render layer range handed to the paste task.
- Litematica (`Configs`, `DataManager`, `EntityDataManager`, `SchematicHolder`, `ServuxLitematicaHandler`, `TaskScheduler`, `LitematicaSchematic`, `EntityInfo`, `LitematicaBlockStateContainer`, `SchematicPlacement`, `PasteLayerBehavior`, `ReplaceBehavior`, `SchematicWorldRefresher`, `ToBooleanFunction`)  -  settings, the placement manager and chat listeners, the Servux handshake, schematic registration, the splitter encoder, task scheduling, the schematic and container types, temporary placements, paste NBT values, render refresh and the listener functional type.
- Gitmatica, remaining group (`LvcSiteWorkPlan`, `LvcWorldReader`, `LvcChunk`, `LvcManifest`, `LvcSitePlacement`, `LvcProjectPositions`, `LvcSemanticSchematicBuilder`, `LvcTrackedBlockCursor`, `LvcChunkStore`, `LvcWorldBackend`)  -  the work plan and reader abstractions, the 16-block chunk constant, the manifest/placement models, coordinate conversion, schematic building, tracked-position iteration, object path mapping and backend resolution.

The class therefore depends on both the game client and JGit, which is why it lives in `task` next to the other scheduled tasks and is never touched from the server thread.

---

## 3. Class Declaration

```java
public final class LvcRemoteServerApplyTask extends LvcChunkedTaskBase<LvcRemoteServerApplyTask.Result>
{
```

`final`, public and generic over its own `Result` record: the class is a leaf task that cannot be specialised, and `LvcChunkedTaskBase` supplies the `execute(ProfilerFiller)` loop, the 25 ms default budget and the `shouldContinueWithinTick`/`result` hooks. It implements no interface directly; `LvcTaskBase` (via `LvcChunkedTaskBase`) already makes it an `LvcWorldTask` and a Litematica `TaskBase`.

---

## 4. Instance Fields

```java
private static final int CLEANUP_COMMANDS_PER_TICK;
private static final int VOID_ENTITY_CLEANUP_Y;
private static final int VOID_ENTITY_CLEANUP_HORIZONTAL_RADIUS;
private static final int VOID_ENTITY_CLEANUP_VERTICAL_RADIUS;
private static final int SERVUX_PACKET_SLICES_PER_TICK;
private static final long SERVUX_PACKET_SEND_BUDGET_NANOS;
private static final long SERVUX_CLIENT_SYNC_BUDGET_NANOS;
private static final long COMMAND_FEEDBACK_PROBE_TIMEOUT_NANOS;
private static final int CLIENT_SHADOW_SET_FLAGS;
private final Path repositoryDirectory;
private final Level world;
private final LvcRemoteApplyRequest request;
@Nullable private LvcWorldBackend backend;
@Nullable private Git git;
@Nullable private RevWalk revWalk;
@Nullable private RevCommit targetCommit;
@Nullable private LvcSemanticSchematicBuilder.BuildSession buildSession;
@Nullable private LitematicaSchematic schematic;
@Nullable private LvcManifest manifest;
@Nullable private String siteId;
@Nullable private LvcSitePlacement placement;
@Nullable private LvcSiteWorkPlan cleanupPlan;
@Nullable private BlockPos origin;
@Nullable private Result result;
@Nullable private LvcCommandPasteConfigScope commandConfigScope;
@Nullable private SchematicPlacement commandPlacement;
@Nullable private LitematicaSchematic commandSchematic;
@Nullable private LvcWorldReader sparseTargetReader;
@Nullable private LvcRemoteSparseTargetPlanner sparseTargetPlanner;
@Nullable private LvcServuxBulkRequestPlanner servuxRequests;
@Nullable private CompletableFuture<ServuxPastePayload> servuxPastePayloadFuture;
@Nullable private ServuxPastePayload servuxPastePayload;
@Nullable private ClientSchematicShadowSync clientShadowSync;
@Nullable private String previousHead;
@Nullable private String previousBranch;
private Phase phase;
private int regionCount;
private boolean commandPasteScheduled;
private boolean commandPasteFinished;
private boolean commandPasteSucceeded;
private boolean journalWritten;
private boolean gitMoved;
private boolean entityCleanupPrepared;
private int furnaceXpCleanupChunkIndex;
private int furnaceXpCleanupCommandsPrepared;
private int commandReadableValidationBlocks;
private final Deque<String> cleanupCommandQueue;
private final Deque<String> commandMutationQueue;
private final ToBooleanFunction<Component> commandFeedbackListener;
private boolean commandMutationsPrepared;
private int commandMutationCommandsPrepared;
private int commandMutationTickDelay;
private boolean commandFeedbackProbeStarted;
private boolean commandFeedbackProbeComplete;
private boolean commandFeedbackShouldRestore;
private boolean commandFeedbackListenerRegistered;
private long commandFeedbackProbeTimeout;
```

| Field | Type | Description |
|-------|------|-------------|
| `CLEANUP_COMMANDS_PER_TICK` | `int` | `4`; per-tick cap in `sendQueuedCleanupCommands`. |
| `VOID_ENTITY_CLEANUP_Y` | `int` | `-9999`; hold height for teleported entities. |
| `VOID_ENTITY_CLEANUP_HORIZONTAL_RADIUS` | `int` | `8`; half-width of the hold and kill box. |
| `VOID_ENTITY_CLEANUP_VERTICAL_RADIUS` | `int` | `16`; half-height of the hold and kill box. |
| `SERVUX_PACKET_SLICES_PER_TICK` | `int` | `32`; slice cap per `sendNextBatch` call. |
| `SERVUX_PACKET_SEND_BUDGET_NANOS` | `long` | `2_000_000L`; per-call slice-writing budget. |
| `SERVUX_CLIENT_SYNC_BUDGET_NANOS` | `long` | `4_000_000L`; per-call shadow-sync budget. |
| `COMMAND_FEEDBACK_PROBE_TIMEOUT_NANOS` | `long` | `2_000_000_000L`; timeout for the gamerule query reply. |
| `CLIENT_SHADOW_SET_FLAGS` | `int` | `Block.UPDATE_CLIENTS \| Block.UPDATE_KNOWN_SHAPE`; flags for client writes. |
| `repositoryDirectory` | `Path` | Final repository root; the journal, cache and Git handle all derive from it. |
| `world` | `Level` | Final client level the apply targets; resolved to a backend in `init`. |
| `request` | `LvcRemoteApplyRequest` | Final sealed request; every mode/branch/commit decision reads it. |
| `backend` | `LvcWorldBackend` | Set by `init`; `SERVUX` or `COMMANDS` (never `DIRECT`). |
| `git` | `Git` | Opened for all modes except `CLEAR`; closed in `stop`. |
| `revWalk` | `RevWalk` | Owned over `git.getRepository()`; used to parse the target commit; closed in `stop`. |
| `targetCommit` | `RevCommit` | Target commit, `null` in `CLEAR` mode. |
| `buildSession` | `LvcSemanticSchematicBuilder.BuildSession` | Drained in `BUILD`; `null` in `CLEAR` mode. |
| `schematic` | `LitematicaSchematic` | The target schematic; set when the build completes (or at init for `CLEAR`). |
| `manifest` | `LvcManifest` | Working-tree manifest (`CLEAR`) or commit manifest; supplies site and project name. |
| `siteId` | `String` | Default site id of `manifest`. |
| `placement` | `LvcSitePlacement` | Placement of the site, validated against `world`'s dimension. |
| `cleanupPlan` | `LvcSiteWorkPlan` | `CLEAR`-only scan plan for furnace discovery; `null` otherwise. |
| `origin` | `BlockPos` | World position of project coordinate `(0, 0, 0)`. |
| `result` | `Result` | Set once by `finishRemoteApply`; read by `result()`. |
| `commandConfigScope` | `LvcCommandPasteConfigScope` | Captured Litematica paste settings; restored and cleared by `restoreCommandConfig`. |
| `commandPlacement` | `SchematicPlacement` | Temporary placement for the command paste; removed by `cleanupCommandPlacement`. |
| `commandSchematic` | `LitematicaSchematic` | Reloaded file-backed schematic registered with `SchematicHolder`. |
| `sparseTargetReader` | `LvcWorldReader` | Reader over the current world for the sparse diff; created only when a sparse plan exists. |
| `sparseTargetPlanner` | `LvcRemoteSparseTargetPlanner` | Decides which tracked blocks change and collects mutations/furnace candidates. |
| `servuxRequests` | `LvcServuxBulkRequestPlanner` | Servux column planner, `SERVUX` with a sparse plan only. |
| `servuxPastePayloadFuture` | `CompletableFuture<ServuxPastePayload>` | In-flight encoding; consumed by `completeServuxPastePayloadIfReady` or cancelled in `stop`. |
| `servuxPastePayload` | `ServuxPastePayload` | Encoded payload ready to send; released when sent or in `stop`. |
| `clientShadowSync` | `ClientSchematicShadowSync` | Active client mirror; cleared after `refreshRenderState`. |
| `previousHead` | `String` | HEAD id before the Git move, journaled for undo. |
| `previousBranch` | `String` | Branch name before the move, or `null` when detached. |
| `phase` | `Phase` | State-machine cursor, initialised to `Phase.BUILD`. |
| `regionCount` | `int` | Site region count; `0` aborts in `preparePlacementState`. |
| `commandPasteScheduled` | `boolean` | Set by `scheduleCommandPaste`; also reported in `Result`. |
| `commandPasteFinished` | `boolean` | Set by the Litematica completion listener. |
| `commandPasteSucceeded` | `boolean` | Outcome from the listener; `false` makes `WAIT_COMMANDS` throw. |
| `journalWritten` | `boolean` | One-shot guard for the journal write. |
| `gitMoved` | `boolean` | One-shot guard for the Git move. |
| `entityCleanupPrepared` | `boolean` | One-shot guard for the void-entity commands. |
| `furnaceXpCleanupChunkIndex` | `int` | Cursor over the cleanup work units. |
| `furnaceXpCleanupCommandsPrepared` | `int` | Diagnostic count of queued `data remove` commands. |
| `commandReadableValidationBlocks` | `int` | Diagnostic count of readability checks in `CLEAR`. |
| `cleanupCommandQueue` | `Deque<String>` | Final FIFO of cleanup commands. |
| `commandMutationQueue` | `Deque<String>` | Final FIFO of block-setting commands. |
| `commandFeedbackListener` | `ToBooleanFunction<Component>` | Final method reference to `checkCommandMutationFeedbackGameRuleState`. |
| `commandMutationsPrepared` | `boolean` | One-shot guard for sparse command preparation. |
| `commandMutationCommandsPrepared` | `int` | Diagnostic count of queued mutation commands. |
| `commandMutationTickDelay` | `int` | Ticks to wait before the next mutation batch. |
| `commandFeedbackProbeStarted` | `boolean` | The probe command was sent. |
| `commandFeedbackProbeComplete` | `boolean` | The probe answered, timed out, or was skipped. |
| `commandFeedbackShouldRestore` | `boolean` | `send_command_feedback` was `true` and must be restored. |
| `commandFeedbackListenerRegistered` | `boolean` | The chat listener is currently registered. |
| `commandFeedbackProbeTimeout` | `long` | Nanosecond deadline for the probe reply. |

---

## 5. Constructor

```java
private LvcRemoteServerApplyTask(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                 LvcRemoteApplyRequest request,
                                 LvcTaskCallbacks<Result> callbacks)
```

Initialization order is: `super(handle, request.mode().displayName, callbacks, true)` first, which registers the InfoHud renderer, captures the task epoch and logs task creation, with `releaseLockOnSuccess` set to `true` so the Litematica lock is released whether the apply succeeds or aborts; then the three null checks and assignments of `repositoryDirectory`, `world` and `request`. The `request.mode().displayName` read happens before any null check on `request`, so a null request fails inside `super` with a `NullPointerException` rather than at `Objects.requireNonNull`; every other argument fails with its field name as the message. Nothing is opened, read or scheduled here, which is what allows the factories to build a task and let the caller decide when to schedule it.

---

## 6. `checkout()` (no cleanup candidates)

```java
public static LvcRemoteServerApplyTask checkout(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                                String targetCommitId, @Nullable String targetBranchName,
                                                LvcTaskCallbacks<Result> callbacks)
```

Factory that simply delegates to the seven-argument overload with `furnaceXpCleanupCandidates` set to `null`, so the cleanup phase falls back to the sparse planner's own candidate list (or the scan plan for a `CLEAR`-like path, which cannot occur here). It exists so the common case does not have to pass an explicit `null` and so the request record is built in exactly one place. No validation happens before the delegate, so a blank `targetCommitId` fails in the `LvcRemoteApplyRequest` record constructor with a `NullPointerException` naming `"targetCommitId"`.

---

## 7. `checkout()` (with cleanup candidates)

```java
public static LvcRemoteServerApplyTask checkout(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                                String targetCommitId, @Nullable String targetBranchName,
                                                @Nullable List<BlockPos> furnaceXpCleanupCandidates,
                                                LvcTaskCallbacks<Result> callbacks)
```

Chooses the request variant from the branch argument: `targetBranchName == null || targetBranchName.isBlank()` builds `LvcRemoteApplyRequest.CheckoutCommit`, otherwise `LvcRemoteApplyRequest.CheckoutBranch`, and both receive the candidate list. The records trim and null-check the commit id (and the branch for the branch variant) and copy the candidate list with `List.copyOf`, so the task owns an immutable snapshot even if the caller keeps mutating its list. The mode is therefore fixed at construction time and cannot be changed afterwards. The candidates are only a shortcut for furnace discovery; they do not change what the paste contains.

---

## 8. `discard()`

```java
public static LvcRemoteServerApplyTask discard(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                               @Nullable String targetCommitId,
                                               LvcTaskCallbacks<Result> callbacks)
```

Builds `LvcRemoteApplyRequest.Discard`, whose compact constructor normalizes a blank commit id to `null`. A null id means "apply HEAD", which `resolveTargetCommit` turns into the `HEAD^{commit}` resolution; the journal phase for this mode is `"discard"` and the Git step resets the working tree to HEAD. The mode is the only one that both moves Git and then pastes the result, so the world follows the commit tree after an uncommitted change is thrown away.

---

## 9. `clear()`

```java
public static LvcRemoteServerApplyTask clear(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                             LvcTaskCallbacks<Result> callbacks)
```

Builds `LvcRemoteApplyRequest.Clear`, a record with no components. Because `CLEAR` is the one mode that does not need a commit, `init()` takes the working-tree branch: it reads `lvc.json` from disk, builds an all-air schematic with `LvcSemanticSchematicBuilder.buildAirSchematic`, and sets `cleanupPlan` for furnace discovery. No Git handle is opened, so `requireRepository` and `requireTargetCommit` must never be reached in this mode.

---

## 10. `deleteVersion()`

```java
public static LvcRemoteServerApplyTask deleteVersion(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                                     String targetCommitId, String targetBranchName,
                                                     LvcTaskCallbacks<Result> callbacks)
```

Builds `LvcRemoteApplyRequest.DeleteVersion`, which requires both ids to be non-blank. The task applies the commit's content and, in `writeJournalAndMoveGit`, checks the branch out and resets it to the commit through `LvcGitBranchOps.checkoutBranchAndResetToCommit`, so the branch ends up pointing at the deleted version's predecessor commit. The branch is intentionally not validated here: a missing branch fails later with an `IOException` from `Git`.

---

## 11. `merge()`

```java
public static LvcRemoteServerApplyTask merge(LvcOperationHandle handle, Path repositoryDirectory, Level world,
                                             String targetCommitId, @Nullable String targetBranchName,
                                             @Nullable String sourceBranchName,
                                             @Nullable String previousHead,
                                             LvcTaskCallbacks<Result> callbacks)
```

Builds `LvcRemoteApplyRequest.Merge`, whose compact constructor trims the optional branch names and `previousHead` to `null` when blank. The merge's Git mutation already happened when this task is created - the code records that it runs before the remote paste so the conflict UI can run synchronously - so the Git step of this task is a deliberate no-op and the journal records the supplied `previousHead` for undo. The journal phase used for both the journal and the refresh marker is `"restore"`.

---

## 12. `validateRemoteApplyReady()`

```java
public static void validateRemoteApplyReady(Level world) throws IOException
```

Pre-flight check shared by the GUI call sites: it null-checks the level with message `"world"`, resolves the backend, and short-circuits for `LvcWorldBackend.DIRECT` because singleplayer uses the direct tasks. Every other backend goes through `validateRemoteBackendReady`, which is the same call `init()` makes, so the message the user sees before scheduling is identical to the one a failing task would produce. The method touches no repository state and can therefore be called from a button callback without opening Git.

---

## 13. `init()`

```java
public void init()
```

Runs once, before the first step, inside a `try` whose `catch (Exception e)` hands the exception to `fail`. The order is: resolve the backend; reject `DIRECT` with `IOException("Remote server apply task was scheduled for a direct singleplayer world")`; call `validateRemoteBackendReady`; then branch on the mode. For `CLEAR` it reads the working-tree manifest, picks the default site, prepares placement state, validates command-clear readability, builds the air schematic, starts Servux payload preparation if applicable and sets `PREPARE_SERVUX_PAYLOAD`. For every other mode it opens `Git`, creates the `RevWalk`, captures the previous head and branch, resolves the target commit, reads that commit's manifest, prepares placement state, builds the `LvcSiteWorkPlan` used for sparse diffing, creates the Servux column planner (only for `SERVUX`), creates the backend reader and `LvcRemoteSparseTargetPlanner`, and starts a `BuildSession` whose object reader is `readCommitObject` and whose inclusion predicate is the planner's `include`. It finishes with a debug summary and `updateProgressHud`, and the first phase is `REQUEST_SERVUX_DATA` only when a Servux column planner exists, otherwise `BUILD`. Because `fail` sets `finished`, the scheduler removes the task without ever calling `step()`.

---

## 14. `step()`

```java
protected boolean step() throws Exception
```

The state machine, written as a sequence of `if` blocks over `phase`, each returning `false` after one unit of work so the base class can decide whether to loop. `REQUEST_SERVUX_DATA` calls `ensureAllReady(handle, "remote server apply")` and only advances when all columns completed; `BUILD` consumes one chunk per call unless the session is complete, at which point it stores `schematic`, starts the Servux payload preparation, logs the build statistics (included blocks, structure-void blocks, scanned blocks, state/block-entity mismatches, ignored block-entity targets, affected regions) and moves on. `PREPARE_SERVUX_PAYLOAD` waits for the future, `WRITE_JOURNAL` calls `writeJournalAndMoveGit`, `CLEAR_ENTITIES` and `CLEAR_FURNACE_XP` prepare and drain their command queues, `SEND_PASTE` calls `processRemotePaste` and then chooses `WAIT_COMMANDS`, `SYNC_CLIENT` or `FINISH`, `WAIT_COMMANDS` waits for `commandPasteFinished` and throws `IOException("Litematica command paste was aborted")` when the listener reported a failure, `SYNC_CLIENT` runs one shadow batch, and `FINISH` calls `finishRemoteApply`, sets `DONE` and returns `true`. Any other phase (only `DONE` is reachable) returns `true`.

---

## 15. `shouldContinueWithinTick()`

```java
protected boolean shouldContinueWithinTick()
```

Overrides the base class's unconditional `true` to keep the tick polite. It allows further steps in the same tick while building the target schematic, where the only cost is CPU inside `processNextChunk`, and during furnace-XP cleanup only while the cleanup queue is empty, which is exactly the case where `prepareFurnaceXpCleanupCommands` can still find work by scanning. Once a command batch has been queued, the method returns `false`, so the queue drains at one batch per tick and the server is not flooded.

---

## 16. `result()`

```java
protected Result result()
```

Called by `LvcChunkedTaskBase.execute` immediately after `step()` returns `true`, and by nothing else. It returns the stored `result`, which `finishRemoteApply` assigned in the same step, so the call cannot fail on a normal path; it uses `Objects.requireNonNull` with message `"result"` rather than returning `null`, which turns a programming error (a `true` return without a completed `FINISH`) into an immediate `NullPointerException` inside the task rather than a silent null result.

---

## 17. `stop()`

```java
public void stop()
```

Cleanup runs in a `finally` after `super.stop()`, so callbacks and the InfoHud entry are handled even if the rest throws. Its order matters: restore the paste configs, restore the command-feedback gamerule and remove the chat listener, release `servuxPastePayload` if it exists, then resolve `servuxPastePayloadFuture` - a completed, non-cancelled, non-exceptional future is joined and its payload released inline, while any other future gets a `whenComplete` release and is then cancelled with `cancel(true)`. Finally the `RevWalk` and `Git` are closed. Because the future field is nulled before cancellation and the payload field is nulled after release, a second `stop()` is harmless.

---

## 18. `updateProgressHud()`

```java
protected void updateProgressHud()
```

Rebuilds the inherited `infoHudLines` list from scratch on every call, so stale lines cannot accumulate: the title line uses `GuiBase.TXT_WHITE + GuiBase.TXT_BOLD`, the display name and `GuiBase.TXT_RST`; the next two lines always show `Backend:` (or `unknown`) and `Phase:`. Exactly one progress line is then appended by a single ordered `else if` chain, and the order is the priority: Servux columns while `REQUEST_SERVUX_DATA`, chunks while `BUILD`, payload readiness while `PREPARE_SERVUX_PAYLOAD`, queue size during either cleanup phase while commands are pending, furnace progress from the scan plan or the candidate list when the queue is empty, Servux slices while `SEND_PASTE`, mutation queue size when the sparse command path is preparing, and client-sync volume while `SYNC_CLIENT`.

---

## 19. `preparePlacementState()`

```java
private void preparePlacementState() throws IOException
```

Resolves the site's placement with `LvcTrackingOverlayService.requireCurrentOrCachedSitePlacement`, which prefers the live Litematica tracking placement and falls back to the cached origin, throwing `LvcUserActionException` with reason `MISSING_PLACEMENT` when neither exists. It then validates the dimension through `LvcSemanticTaskContext.validatePlacementDimension`, which reports `WRONG_DIMENSION` when the placement's dimension differs from `LvcMinecraftWorldReader.dimensionId(world)`. It stores `placement`, derives `origin` and `regionCount`, builds `cleanupPlan` only for `CLEAR` without supplied candidates, and fails with `IOException("LVC project has no tracked sub-regions")` for an empty region list. The method is called once from `init`, before any Git or world mutation.

---

## 20. `validateCommandClearReadableIfNeeded()`

```java
private void validateCommandClearReadableIfNeeded() throws IOException
```

Guards the command-based clear against a partial result. It returns immediately unless the backend is `COMMANDS` and the mode is `CLEAR`, then creates a reader through `createReader(world)`, rebuilds the plan with `LvcSiteWorkPlan.create`, and iterates every tracked position of every chunk with `LvcTrackedBlockCursor.positions(..., LvcChunk.DEFAULT_SIZE, ...)`. Each position increments `commandReadableValidationBlocks` and is passed to `reader.canReadAt`; the first failure throws `IOException("LVC remote command clear cannot read tracked block at " + tracked.blockPos())`. The count is logged afterwards, which makes a suspiciously small validated volume visible in the diagnostics.

---

## 21. `shouldBuildSparseTargetSchematic()`

```java
private boolean shouldBuildSparseTargetSchematic()
```

Single predicate for the sparse pipeline: `request.mode() != Mode.CLEAR`. It gates four things in `init` and `preparePlacementState` - whether a `LvcSiteWorkPlan` is created for diffing, whether the Servux column planner is created, whether a sparse reader and planner are created, and whether `cleanupPlan` is left null. Because `CLEAR` writes air over the whole site anyway, diffing would only cost reads and would produce a mostly empty structure-void schematic, so the mode opts out.

---

## 22. `sparseSkippedBlocks()`

```java
private int sparseSkippedBlocks()
```

Reads `buildSession.structureVoidBlocks()`, i.e. the number of tracked positions for which the sparse predicate returned `false` and the builder wrote `Blocks.STRUCTURE_VOID` instead of the target state. Those are positions that already match the world (or, on `COMMANDS`, whose only difference is a block entity that commands cannot write), so a later paste leaves them untouched. It returns `0` when no session exists, which is the `CLEAR` case.

---

## 23. `processRemotePaste()`

```java
private boolean processRemotePaste() throws Exception
```

Dispatches by backend. For `SERVUX` it calls `sendServuxPaste` and, once the last slice is out, logs an info line with the mode, region count and target commit; the return value is the payload's completion. For the command backends it acts once: if `commandPasteScheduled` is false and a sparse planner exists, it strips block entities/entities (first call only) and returns `processSparseCommandMutations(sparsePlanner)`, which may take several ticks; without a planner it strips payloads, calls `scheduleCommandPaste`, logs the informational summary including the structure-void count and then returns `true`, leaving the actual work to Litematica. A second call after scheduling falls through to `true`, so the phase advances exactly once.

---

## 24. `validateRemoteBackendReady()`

```java
private static void validateRemoteBackendReady(LvcWorldBackend backend) throws IOException
```

The permission gate. `hasGamemasterCommandPermission()` returning `true` ends the check. Otherwise it builds a hint, but only when `Configs.Generic.PASTE_USING_SERVUX` is enabled: a disabled `Configs.Generic.ENTITY_DATA_SYNC` produces `" Litematica entityDataSync is disabled, so Servux paste cannot be used yet."`, and an enabled setting without `EntityDataManager.getInstance().hasServuxServer()` produces `" Servux paste is enabled, but the client has not completed a Servux handshake yet."`. The `SERVUX` backend then throws `IOException("Remote Servux apply requires gamemaster command permission to clear entities before paste.")` without the hint, and everything else throws `IOException("Remote command fallback requires gamemaster command permission on the server." + hint)`. The hint is computed for both branches but only used by the command fallback.

---

## 25. `hasGamemasterCommandPermission()`

```java
private static boolean hasGamemasterCommandPermission()
```

Reads `Minecraft.getInstance().player` and asks `player.permissions().hasPermission(Permissions.COMMANDS_GAMEMASTER)`. It returns `false` when there is no player, which makes both `init` and the static pre-flight fail closed instead of sending entity-cleanup commands that the server would reject. The check is client-side only; the server remains the authority on whether the commands actually run.

---

## 26. `writeJournalAndMoveGit()`

```java
private void writeJournalAndMoveGit() throws Exception
```

The durability step, guarded by `gitMoved` so it runs at most once. It first calls `writeJournalIfNeeded(request.mode().journalPhase)`, then moves Git by mode: `CHECKOUT`/`CHECKOUT_BRANCH` use `LvcGitBranchOps.checkoutBranchToWorkingTree` when a branch name is present and `checkoutCommitToWorkingTree` with the commit id otherwise; `DISCARD` uses `resetWorkingTreeToHead`; `DELETE_VERSION` requires a non-blank branch (else `IOException("Remote delete-version apply requires a target branch")`) and calls `checkoutBranchAndResetToCommit`; `MERGE` does nothing because the merge commit was created before the task. It sets `gitMoved` only after the branch completes, so a failed move is retried if the phase is re-entered, but the journal write inside is already guarded separately.

---

## 27. `writeJournalIfNeeded()`

```java
private void writeJournalIfNeeded(String phase) throws IOException
```

Writes the pre-paste journal entry once, guarded by `journalWritten`. Three shapes exist: checkout and checkout-branch call `LvcOperationJournal.writeCheckout` with target commit, target branch, previous head, previous branch and phase; delete-version calls `writeDeleteVersion` with the same arguments; merge calls the longest `write` overload with `LvcOperationJournal.Operation.MERGE`, target branch, source branch and `mergePreviousHead()`; every remaining mode (discard, clear) calls the short `write` overload with `request.mode().journalOperation`, the target commit name and `request.mode().journalPhase`. The `phase` parameter is only consumed by the checkout/delete-version/merge writers, which is why the callers pass `journalPhase` even for modes that ignore it.

---

## 28. `finishRemoteApply()`

```java
private void finishRemoteApply() throws IOException
```

The last durable step, run once from `FINISH`. It writes the refresh marker via `LvcRefreshMarker.write(repositoryDirectory, request.mode().journalPhase, targetCommitName())`, so the client knows which phase and commit the repository now represents, deletes the journal with `LvcOperationJournal.delete`, and stores `new Result(request.mode(), requireBackend(), regionCount, requireBackend().lossy(), commandPasteScheduled)`. The `lossy` flag comes from the backend enum rather than from what actually happened, so a `COMMANDS` apply always reports lossy even when the schematic contained no block entities. A failed marker write or journal delete propagates as `IOException` and the task fails instead of reporting success.

---

## 29. `sendServuxPaste()`

```java
private boolean sendServuxPaste() throws IOException
```

Reads `Minecraft.getInstance().getConnection()` and fails with `IOException("Cannot send remote Servux paste: client connection is unavailable")` when the client is disconnected mid-apply. It then calls `payload.sendNextBatch(connection)`, logs the batch size, cumulative slices and bytes when anything was sent, and returns `false` while `payload.isComplete()` is false. On completion it releases the buffer, clears `servuxPastePayload` and returns `true`, so the phase can advance without `stop` having to release the payload again.

---

## 30. `prepareServuxPastePayloadIfNeeded()`

```java
private void prepareServuxPastePayloadIfNeeded(LitematicaSchematic currentSchematic) throws IOException
```

Starts the encoding for the `SERVUX` backend, and only once: it returns immediately for other backends or when `servuxPastePayload` or `servuxPastePayloadFuture` is already set. It builds the paste placement on the client thread with `createServuxPastePlacement`, then submits `createServuxPastePayload(pastePlacement)` to `CompletableFuture.supplyAsync`, converting an `IOException` into a `CompletionException`. Only the placement and the returned NBT-sized buffers cross threads; the fields of the task are not mutated by the worker. It is called both at the end of `BUILD` and, for `CLEAR`, from `init`, so the two paths share one guard.

---

## 31. `completeServuxPastePayloadIfReady()`

```java
private boolean completeServuxPastePayloadIfReady() throws IOException
```

Polls the future without blocking: it returns `true` for non-`SERVUX` backends or when a payload is already stored, requires the future to be non-null when neither applies, and returns `false` while `isDone()` is false. On completion it joins the future, stores the payload, nulls the future, and logs the NBT size, encoded size, inline ceiling and slice count; a `CompletionException` is converted by `unwrapServuxPayloadException` so `step` sees a plain `IOException`. Joining after `isDone()` means the call never blocks the client thread.

---

## 32. `createServuxPastePayload()`

```java
private ServuxPastePayload createServuxPastePayload(SchematicPlacement pastePlacement) throws IOException
```

Builds the Servux paste NBT: `pastePlacement.toNbt(true)`, then `Task` = `"LitematicaPaste"`, `ReplaceMode` = `ReplaceBehavior.ALL.getStringValue()` and `PasteLayerBehavior` = `PasteLayerBehavior.ALL.getStringValue()`. It compares `nbt.sizeInBytes()` with `servuxPasteMaxInlineBytes()` and, when the payload is too large, logs a warning plus an `IOException` that states both sizes and advises splitting the tracked area or reducing changed positions. Otherwise it allocates a `FriendlyByteBuf` over `Unpooled.buffer()`, writes a literal `-1` varint, writes the NBT, and constructs the payload; a `RuntimeException` from writing releases the buffer before propagating. The `-1` prefix is the header the Servux Litematica handler expects in front of the paste tag.

---

## 33. `createServuxPastePlacement()`

```java
private SchematicPlacement createServuxPastePlacement(LitematicaSchematic currentSchematic)
```

Creates the temporary placement whose `toNbt` becomes the paste packet: `SchematicPlacement.createFor(currentSchematic, requireOrigin(), remotePlacementName(), true, false)`, i.e. positioned at the site origin, named after the project and target commit, and not registered anywhere. The placement is never added to `DataManager`, so it cannot appear in the placement list or be saved; the command path instead creates its own placement because Litematica's task needs a registered one.

---

## 34. `servuxPasteMaxInlineBytes()`

```java
private static int servuxPasteMaxInlineBytes()
```

Returns `PacketSplitter.DEFAULT_MAX_RECEIVE_SIZE_S2C - 4096`. The 4 KiB subtraction reserves room for the packet envelope, the splitter framing and the `-1`/length prefixes so that a payload at the ceiling still passes the receiver's size check after framing. The constant is read on every payload creation rather than cached, so a malilib change takes effect on the next apply.

---

## 35. `unwrapServuxPayloadException()`

```java
private static IOException unwrapServuxPayloadException(CompletionException e)
```

Maps the asynchronous failure back to the task's checked failure type: an `IOException` cause is returned as is, preserving the original message (for example the too-large-payload text), and anything else is wrapped in `IOException("Failed to prepare remote Servux paste payload", cause == null ? e : cause)`. Keeping the original exception means the user-facing error does not lose the size numbers or the underlying cause chain.

---

## 36. `syncServuxClientShadow()`

```java
private boolean syncServuxClientShadow() throws IOException
```

Runs only for `SERVUX`, because the server performed the paste and the client level still holds the old blocks. It reads `Minecraft.getInstance().level` and returns `true` (with a debug line) when the level is missing or in a different dimension, so a dimension change cannot leave the task spinning. On first use it constructs `ClientSchematicShadowSync` over that level, the built `schematic` and `requireOrigin`, logging the region and volume totals; each call then runs one `processNextBatch`. When the batch reports completion it calls `refreshRenderState`, logs the full counters and clears the field, returning `true` so the phase can move to `FINISH`.

---

## 37. `scheduleCommandPaste()`

```java
private void scheduleCommandPaste(LitematicaSchematic currentSchematic) throws IOException
```

Hands the paste to Litematica's own command task. It first stores `LvcCommandPasteConfigScope.apply()`, which forces replace `ALL`, layer `ALL`, NBT `NONE` and ignore-entities `true` while remembering the previous values; then it writes and reloads the schematic as a file (see `writeAndReloadTempSchematic`), registers it with `SchematicHolder.getInstance().addSchematic(..., false)`, builds a placement with `setShouldBeSaved(false)` and registers it with the placement manager. It then creates `LvcSparseCommandPasteTask` for that placement with the current `LayerRange` and `changedBlocksOnly = false`, disables its completion message, attaches an `ICompletionListener` that sets `commandPasteFinished` and `commandPasteSucceeded`, removes the placement/schematic and restores the configs, sets `commandPasteScheduled` and schedules the task with `TaskScheduler.getInstanceClient().scheduleTask(task, Configs.Generic.COMMAND_TASK_INTERVAL.getIntegerValue())`. The listener callbacks run on the client thread inside the later task's tick, which is why the fields they set are plain booleans.

---

## 38. `processSparseCommandMutations()`

```java
private boolean processSparseCommandMutations(LvcRemoteSparseTargetPlanner sparsePlanner) throws IOException
```

The alternative to a Litematica paste for the sparse path. It prepares the queue once, returns `true` when the queue is empty (nothing in the target differs), and otherwise waits for the gamerule probe through `ensureCommandFeedbackReady` before sending, which keeps the first batch from triggering feedback spam. Sending is bounded by `sendQueuedCommandMutationCommands`; when that reports the queue empty, `restoreCommandFeedback` puts the gamerule back. The method never sets `commandPasteScheduled`, so once it returns `true` the phase machine goes straight to `FINISH`.

---

## 39. `prepareSparseCommandMutationCommands()`

```java
private void prepareSparseCommandMutationCommands(LvcRemoteSparseTargetPlanner sparsePlanner)
```

Fills the queue once, guarded by `commandMutationsPrepared`: it iterates `sparsePlanner.commandMutations()` in the order the planner scanned the commit and calls `enqueueCommandMutation(mutation.pos(), mutation.targetState())` for each. It then logs an info line with the mutation count, the queued command count, the skipped (structure-void) block count and the ignored block-entity targets, which is the only place where the command path reports how much it had to drop. Repeated calls return without enqueueing anything, so a phase re-entry cannot double the commands.

---

## 40. `enqueueCommandMutation()`

```java
private void enqueueCommandMutation(BlockPos pos, BlockState state)
```

Serializes the state with `BlockStateParser.serialize` and appends one or three commands. With `Configs.Generic.COMMAND_USE_WORLDEDIT` it queues `/pos1 x,y,z`, `/pos2 x,y,z` and `/set <state>` and adds three to `commandMutationCommandsPrepared`; otherwise it queues a single `Configs.Generic.COMMAND_NAME_SETBLOCK` command formatted as name, coordinates, state and the optional `" strict"` suffix when `COMMAND_USE_STRICT` is on, adding one. The WorldEdit form is used because a selection-plus-`/set` also replaces the block's state and can be cheaper than one command per block on large diffs.

---

## 41. `ensureCommandFeedbackReady()`

```java
private boolean ensureCommandFeedbackReady()
```

Implements the one-time probe that silences command feedback before a bulk apply. If the probe is already complete it removes the listener and returns `true`. If `COMMAND_DISABLE_FEEDBACK` is off or there is no player, it marks the probe complete and returns `true` without touching the gamerule. Otherwise it registers `commandFeedbackListener` with `DataManager.addChatListener`, sends `gamerule send_command_feedback` through `player.connection.sendCommand`, sets the timeout to `Util.getNanos() + COMMAND_FEEDBACK_PROBE_TIMEOUT_NANOS`, and returns `false`; on a later call past the timeout it marks the probe complete, removes the listener and logs a debug line, so a missing reply delays the apply by two seconds but never blocks it.

---

## 42. `checkCommandMutationFeedbackGameRuleState()`

```java
private boolean checkCommandMutationFeedbackGameRuleState(Component message)
```

The chat listener body, used as a `ToBooleanFunction` where the return value means "consumed". It only matches a `MutableComponent` whose contents are `TranslatableContents` with key `"commands.gamerule.query"`, ignores everything else, and for a match reads the single argument: `commandFeedbackShouldRestore` becomes true only when `args.length == 1 && args[0].equals("true")`. It marks the probe complete and, when feedback was enabled, immediately sends `gamerule send_command_feedback false` so the bulk commands stay quiet. The listener itself does not remove itself; `ensureCommandFeedbackReady` or `restoreCommandFeedback` do.

---

## 43. `sendQueuedCommandMutationCommands()`

```java
private boolean sendQueuedCommandMutationCommands() throws IOException
```

Sends one batch and enforces the inter-batch delay. It fails with `IOException("Cannot send remote command apply: client player is unavailable")` when there is no player, returns `true` for an empty queue, and while `commandMutationTickDelay > 0` decrements it and returns `false`. Otherwise it sends at most `max(1, Configs.Generic.COMMAND_LIMIT.getIntegerValue())` commands via `player.connection.sendCommand`, sets `commandMutationTickDelay` to `max(0, COMMAND_TASK_INTERVAL - 1)` so the next batch waits the configured interval, logs the batch size and remaining count, and returns whether the queue is now empty.

---

## 44. `restoreCommandFeedback()`

```java
private void restoreCommandFeedback()
```

Ends the feedback suppression: remove the listener, and if the probe found `send_command_feedback` was `true`, send `gamerule send_command_feedback true` through the local player (skipped when the player is gone). It then clears `commandFeedbackShouldRestore`, so a second call - from the sparse path and again from `stop` - cannot re-enable the gamerule twice or send a redundant command. It is safe when no probe ever ran.

---

## 45. `removeCommandFeedbackListener()`

```java
private void removeCommandFeedbackListener()
```

Calls `DataManager.removeChatListener(commandFeedbackListener)` only when `commandFeedbackListenerRegistered` is true, then clears the flag. It is the single place that unregisters the listener, which keeps the add/remove pair balanced across the normal completion, the timeout and the `stop` path.

---

## 46. `stripUnsupportedCommandPayloads()`

```java
private void stripUnsupportedCommandPayloads(LitematicaSchematic currentSchematic)
```

Clears per-region data that a command cannot recreate: for every region name in `getAreas()`, it takes `getBlockEntityMapForRegion` and `getEntityListForRegion`, adds their sizes to local counters, and clears them in place when non-null. It is called once before either command path, because `/set` and `setblock` write a bare block state and Litematica would otherwise serialize meaningless NBT into the temp litematic. The debug line reports how many block entities and entities were discarded.

---

## 47. `prepareEntityCleanupCommands()`

```java
private void prepareEntityCleanupCommands()
```

Runs once, guarded by `entityCleanupPrepared`: it calls `enqueueVoidEntityCleanupCommands`, marks the flag and logs the region count, command count, hold height, both radii and the per-tick batch size. It exists as a separate step because a command paste only replaces blocks - items, mobs and dropped entities sitting inside the region survive it - so they are moved out and killed before the paste.

---

## 48. `prepareFurnaceXpCleanupCommands()`

```java
private void prepareFurnaceXpCleanupCommands()
```

Top-up for the cleanup queue, called every tick of the `CLEAR_FURNACE_XP` phase. It returns while the queue is non-empty, so the sender drains first. If a candidate list is active (`activeFurnaceXpCleanupCandidates() != null`) it delegates to `prepareCandidateFurnaceXpCleanupCommands`; otherwise it takes the next chunk of `requireCleanupPlan()`, advances `furnaceXpCleanupChunkIndex`, and for each tracked position checks `world.hasChunk` (skipping unloaded ones) and `isFurnaceLike(world.getBlockState(pos))` before enqueueing a `RecipesUsed` removal. One chunk per call is enough because at most two commands per chunk position are produced and the sender takes four per tick.

---

## 49. `prepareCandidateFurnaceXpCleanupCommands()`

```java
private void prepareCandidateFurnaceXpCleanupCommands()
```

Consumes the pre-computed candidate list from `furnaceXpCleanupChunkIndex` until at least one command is queued or the list ends, so the outer loop can then hand control back to the sender. For each candidate it skips positions in unloaded chunks and positions whose block is no longer furnace-like, and enqueues the `RecipesUsed` removal for the rest. Advancing the index even for skipped positions is what lets `furnaceXpCleanupComplete` terminate.

---

## 50. `furnaceXpCleanupComplete()`

```java
private boolean furnaceXpCleanupComplete()
```

Compares the cursor with `furnaceXpCleanupWorkUnits()`; the `CLEAR_FURNACE_XP` phase advances to `SEND_PASTE` only when this is true and the queue is empty. Because the index counts visited work units rather than emitted commands, an area with no furnaces or with unloaded chunks completes immediately instead of waiting for output that will never come.

---

## 51. `furnaceXpCleanupWorkUnits()`

```java
private int furnaceXpCleanupWorkUnits()
```

Returns the size of whichever list the cursor indexes: `activeFurnaceXpCleanupCandidates().size()` when a candidate list is active, otherwise `requireCleanupPlan().chunks().size()`. The scan-plan branch deliberately uses `requireCleanupPlan`, so a mode that forgot to build a plan fails with a `NullPointerException` instead of silently reporting zero units and skipping the cleanup.

---

## 52. `furnaceXpCleanupSource()`

```java
private String furnaceXpCleanupSource()
```

Returns the diagnostic name of the cleanup source: `"sparse"` whenever `shouldBuildSparseTargetSchematic()` is true (the planner collected the list while diffing), otherwise `"scan"` for a null candidate list and `"preflight"` when the request carried one. Only the completion log of the phase uses it, but it is what distinguishes a slow scan from an empty candidate list when reading a user's log.

---

## 53. `activeFurnaceXpCleanupCandidates()`

```java
@Nullable
private List<BlockPos> activeFurnaceXpCleanupCandidates()
```

Selects the candidate list for the current mode. In non-`CLEAR` modes it returns `requireNonNull(sparseTargetPlanner).furnaceXpCleanupCandidates()` - never null, though possibly empty - because the planner is the only component that saw the current furnace states. In `CLEAR` mode it returns `request.furnaceXpCleanupCandidates()`, which is null unless a preflight ran. The `null` return is therefore meaningful: it means the caller must fall back to scanning `cleanupPlan`, and every caller checks it before touching the plan.

---

## 54. `enqueueFurnaceRecipesUsedCleanupCommand()`

```java
private void enqueueFurnaceRecipesUsedCleanupCommand(BlockPos pos)
```

Appends `data remove block <x> <y> <z> RecipesUsed` to `cleanupCommandQueue` and increments `furnaceXpCleanupCommandsPrepared`. Removing the `RecipesUsed` compound from a furnace, blast furnace or smoker is what stops it from dropping stored experience when the paste replaces it, which would otherwise leave floating experience orbs that the entity cleanup has already passed.

---

## 55. `isFurnaceLike()`

```java
private static boolean isFurnaceLike(BlockState state)
```

Block identity test against `Blocks.FURNACE`, `Blocks.BLAST_FURNACE` and `Blocks.SMOKER`. Properties such as facing, lit and the `lit`/`burning` variants are irrelevant because `RecipesUsed` is block-entity data, and all three blocks share it. Anything else, including modded furnaces, is not treated as a candidate.

---

## 56. `enqueueVoidEntityCleanupCommands()`

```java
private int enqueueVoidEntityCleanupCommands()
```

Builds the two-phase entity removal per region. For each `LvcManifest.Region` it computes the region's world box from `requireOrigin().offset(blockPosFromList(region.min()))` and `blockPosFromList(region.size())`, derives `holdX`/`holdZ` as the box centre and the hold box as `8` blocks horizontally around that centre at y `-9999` and `16` vertically. It then enqueues a `tp @e[type=!player,x=...,y=...,z=...,dx=...,dy=...,dz=...] holdX -9999 holdZ` selecting entities inside the region, and a `kill @e[type=!player,...]` over the hold box, and returns `2 * regionCount`. Teleporting first keeps the kill selection small and avoids issues with entities that move, and the `type=!player` filter keeps the player alive if they stand inside the region.

---

## 57. `sendQueuedCleanupCommands()`

```java
private boolean sendQueuedCleanupCommands()
```

Sends at most `CLEANUP_COMMANDS_PER_TICK` (4) commands from `cleanupCommandQueue` and reports whether the queue is now empty. When no local player exists it clears the entire queue and returns `true`, which lets both cleanup phases finish after a disconnect instead of looping forever; the debug line records the batch size and the remaining count when anything was sent. The cap is deliberately lower than the mutation path's, because teleport and kill commands can be expensive on the server.

---

## 58. `writeAndReloadTempSchematic()`

```java
private LitematicaSchematic writeAndReloadTempSchematic(LitematicaSchematic currentSchematic) throws IOException
```

Persists the in-memory schematic so Litematica's paste task can read it: the cache directory is `LvcOperationJournal.gitLocalDirectory(repositoryDirectory).resolve("lvc-cache")` (inside `.git` when it exists, otherwise the repository root), the file name is `"remote-apply-" + handle().id() + LitematicaSchematic.FILE_EXTENSION`, and `Files.createDirectories` creates the directory. A failed `writeToFile(..., true)` throws `IOException("Failed to write remote apply litematic: <path>")`, and a `null` return from `LitematicaSchematic.createFromFile` throws `IOException("Failed to reload remote apply litematic: <path>")`. The reload is required because the paste task resolves region containers from the file rather than from the in-memory object.

---

## 59. `resolveTargetCommit()`

```java
private RevCommit resolveTargetCommit(Repository repository) throws Exception
```

Resolves the commit the apply targets. With a request commit id it delegates to `LvcGitTreeReader.resolveCommit`, which trims the id, tries `"<id>^{commit}"`, then the raw object id, and throws `IOException("Unknown LVC commit: <id>")` for an unknown value; without one it resolves `HEAD^{commit}`, falls back to `HEAD`, throws `IOException("LVC repository has no HEAD commit")` if neither resolves, and parses the result with the task's `RevWalk`. The parsed object is kept in `targetCommit`, which is also what `targetCommitName` and the journal use.

---

## 60. `capturePreviousHead()`

```java
private void capturePreviousHead(Repository repository) throws IOException
```

Snapshots the pre-move Git state for the journal: it resolves `HEAD^{commit}`, falls back to `HEAD`, and stores the id in `previousHead` (null for an empty repository); it then reads `repository.getFullBranch()` and stores the suffix after `Constants.R_HEADS` in `previousBranch`, or `null` when HEAD is detached. A detached HEAD therefore journals an id with no branch, which is what an undo needs to return to the same detached state instead of inventing a branch name.

---

## 61. `readCommitObject()`

```java
private byte[] readCommitObject(RevCommit commit, String objectId) throws IOException
```

The object resolver passed to `LvcSemanticSchematicBuilder.beginSchematicBuild`: it maps the manifest's object id to its repository path with `LvcChunkStore.objectRepositoryPath(objectId)` and reads it from the commit tree through `LvcGitTreeReader.readCommitFile`. A `null` result means the commit references an object it does not contain, which is reported as `IOException("Commit <id> is missing LVC object: <objectId>")`; this is the check that turns a corrupted or pruned repository into a clear error instead of a schematic full of air.

---

## 62. `requireRepository()`

```java
private Repository requireRepository()
```

Returns `git.getRepository()`, or throws `IllegalStateException("LVC remote apply task has no open Git repository")` when `git` is null. It is the only accessor that uses `IllegalStateException`: the other `require*` methods guard a field that a phase is expected to have initialized, while a missing Git handle means a mode/phase mismatch (`CLEAR` never opens Git), which is a programming error rather than missing state.

---

## 63. `requireBuildSession()`

```java
private LvcSemanticSchematicBuilder.BuildSession requireBuildSession()
```

Returns the build session with `Objects.requireNonNull(..., "buildSession")`. It is used only by the `BUILD` phase; in `CLEAR` mode there is no session because the air schematic is produced synchronously in `init`, so reaching this method there throws `NullPointerException` rather than returning an empty schematic.

---

## 64. `requireTargetCommit()`

```java
private RevCommit requireTargetCommit()
```

Returns `targetCommit` with `Objects.requireNonNull(..., "targetCommit")`. It is the commit id source for the journal, the Git moves, the error message in `readCommitObject` and the diagnostics, and it fails in `CLEAR` mode where no commit exists.

---

## 65. `requireBackend()`

```java
private LvcWorldBackend requireBackend()
```

Returns the backend resolved in `init`, guarded by `Objects.requireNonNull(..., "backend")`. Nearly every phase calls it - for the reader choice, the Servux branch, `finishRemoteApply`'s `lossy` value and the diagnostics - so a task whose `init` failed early fails here rather than silently treating an unresolved backend as `COMMANDS`.

---

## 66. `requireManifest()`

```java
private LvcManifest requireManifest()
```

Returns the active manifest with `Objects.requireNonNull(..., "manifest")`. The manifest supplies the site passed to the work plan and the settlement cleanup commands, and the project name used in `remotePlacementName`; a missing manifest means `init` did not complete, and the exception message names the field.

---

## 67. `requireSiteId()`

```java
private String requireSiteId()
```

Returns `siteId` with `Objects.requireNonNull(..., "siteId")`. It addresses `manifest.site(siteId)` for the placement, the cleanup plan, the sparse planner and the entity cleanup, so an unresolved or empty id must fail here instead of silently selecting another site.

---

## 68. `requirePlacement()`

```java
private LvcSitePlacement requirePlacement()
```

Returns `placement` with `Objects.requireNonNull(..., "placement")`. It is used for the dimension check in `preparePlacementState`, the origin, the `CLEAR` airflow schematic and the sparse work plan, all of which would otherwise need their own null handling.

---

## 69. `requireCleanupPlan()`

```java
private LvcSiteWorkPlan requireCleanupPlan()
```

Returns `cleanupPlan` with `Objects.requireNonNull(..., "cleanupPlan")`. Only the `CLEAR` scan path may call it: every non-`CLEAR` mode leaves the field null because the sparse planner supplies the furnace candidates itself, and calling this method there is a programming error that surfaces as a `NullPointerException` with the field name.

---

## 70. `requireOrigin()`

```java
private BlockPos requireOrigin()
```

Returns `origin` with `Objects.requireNonNull(..., "origin")`. The origin anchors every project coordinate the task converts: the void-entity boxes, the schematic placements, `writeAndReloadTempSchematic`'s consumers and the client shadow sync all offset by it, so it must have been computed by `preparePlacementState`.

---

## 71. `targetCommitName()`

```java
@Nullable
private String targetCommitName()
```

Returns `targetCommit.getName()` or `null` when no commit was resolved. The null case is the `CLEAR` path, which still writes a refresh marker and a journal entry, so the method is nullable by design and its callers pass the value straight into `LvcRefreshMarker.write` and the journal writers, both of which accept a nullable target commit.

---

## 72. `remotePlacementName()`

```java
private String remotePlacementName()
```

Builds the Litematica placement name for temporary pastes: `manifest.name() + " Gitmatica " + suffix`, where the suffix is the first eight characters of the target commit id, or the lower-cased mode name (`clear`) when there is no commit. Truncating the id keeps the name readable in the placement list, and using the mode name in `CLEAR` keeps two consecutive clears from producing identical names.

---

## 73. `restoreCommandConfig()`

```java
private void restoreCommandConfig()
```

Closes `commandConfigScope` when it is set and clears the field. `LvcCommandPasteConfigScope.close()` is idempotent and writes back the four captured values, so calling this from both the completion listener and `stop` restores the user's paste settings once and leaves them restored. It is safe when the command path never ran.

---

## 74. `cleanupCommandPlacement()`

```java
private void cleanupCommandPlacement()
```

Removes the temporary placement with `DataManager.getSchematicPlacementManager().removeSchematicPlacement(commandPlacement, true)` and the file-backed schematic with `SchematicHolder.getInstance().removeSchematic(commandSchematic)`, nulling each field as it goes. Both the completion and the abort callback call it, so a failed paste does not leave a stray placement in the user's placement list or a stale schematic in the holder.

---

## 75. `ServuxPastePayload` (class)

```java
private static final class ServuxPastePayload
```

Nested helper that owns one encoded Servux paste packet and transmits it at a controlled rate. It holds the `FriendlyByteBuf` (positioned at the start of the encoded bytes after the constructor resets the reader index), the pre-framing NBT size, the inline ceiling that was checked, the total encoded size, the total slice count and the send progress. The class is not thread-safe and is only touched from the client thread: the buffer is created on the common pool inside `createServuxPastePayload` but is published to the task through the future join before any send happens.

---

## 76. `ServuxPastePayload()` (constructor)

```java
private ServuxPastePayload(FriendlyByteBuf buffer, int nbtBytes, int maxInlineBytes)
```

Stores the buffer (null-checked with message `"buffer"`), `nbtBytes` and `maxInlineBytes`, then derives `encodedBytes` from `buffer.writerIndex()` and `totalSlices` as `max(1, ceil(encodedBytes / PacketSplitter.MAX_PAYLOAD_PER_PACKET_C2S))`. The final `resetReaderIndex()` rewinds the buffer so `sendNextBatch` reads from the first encoded byte; the caller must not write to the buffer after this point. No validation compares `nbtBytes` with the ceiling, because `createServuxPastePayload` already rejected oversized payloads.

---

## 77. `sendNextBatch()`

```java
private int sendNextBatch(ClientPacketListener connection)
```

Sends slices until one of three limits is hit: `isComplete()`, `SERVUX_PACKET_SLICES_PER_TICK` slices, or the `SERVUX_PACKET_SEND_BUDGET_NANOS` deadline from `Util.getNanos()`. Each iteration takes `min(MAX_PAYLOAD_PER_PACKET_C2S, encodedBytes - sentBytes)` bytes, allocates a buffer of that length (plus five bytes on the first slice for the total-length varint it writes first), copies from the payload buffer, calls `ServuxLitematicaHandler.getInstance().encodeWithSplitter(slice, connection)` inside a `try/finally` that releases the slice, and then advances `sentBytes` and `sentSlices`. It returns the number of slices sent, which the caller only uses for logging.

---

## 78. `isComplete()`

```java
private boolean isComplete()
```

Returns `sentBytes >= encodedBytes`. It is both the loop condition of `sendNextBatch` and the completion test of `sendServuxPaste`; a payload with zero encoded bytes would already be complete, but `createServuxPastePayload` always writes at least the `-1` varint, so that cannot happen in practice.

---

## 79. `release()`

```java
private void release()
```

Releases the owned Netty buffer once, guarded by the `released` flag so repeated calls are no-ops. Both the successful send path and `stop` call it, and the `whenComplete` callback attached to a cancelled future can also reach it, so the idempotence is what prevents a reference-count underflow.

---

## 80. `nbtBytes()`

```java
private int nbtBytes()
```

Returns the NBT size measured by `CompoundTag.sizeInBytes()` before the `-1` varint was added, i.e. the number compared against the inline ceiling. It is read only by the payload-prepared debug line.

---

## 81. `maxInlineBytes()`

```java
private int maxInlineBytes()
```

Returns the ceiling `servuxPasteMaxInlineBytes()` produced when the payload was accepted, kept so the diagnostic can show both sides of the comparison after the fact.

---

## 82. `encodedBytes()`

```java
private int encodedBytes()
```

Returns the number of bytes actually written into the buffer (the `-1` varint plus the NBT), captured from the writer index in the constructor. `sendNextBatch` uses it to size each slice and to decide completion.

---

## 83. `sentBytes()`

```java
private int sentBytes()
```

Returns how many of the encoded bytes have been copied into slices, monotonically increasing across batches and bounded by `encodedBytes`.

---

## 84. `totalSlices()`

```java
private int totalSlices()
```

Returns the planned slice count computed in the constructor, always at least one. It is the denominator of the HUD's slice line and the diagnostic log.

---

## 85. `sentSlices()`

```java
private int sentSlices()
```

Returns how many slices have been handed to the splitter, monotonically increasing and bounded by `totalSlices`.

---

## 86. `ClientSchematicShadowSync` (class)

```java
private static final class ClientSchematicShadowSync
```

Nested helper that mirrors a pasted schematic into the client level. It owns the target level, the schematic, the origin, the frozen region-name list, two `LongOpenHashSet`s of packed section and chunk keys, the per-axis cursor (`regionIndex`, `x`, `y`, `z`) and the counters shown in the HUD and the completion log. It mutates only the client level and the render state; the server-side paste is what changed the world, so this class exists purely to keep the local view consistent.

---

## 87. `ClientSchematicShadowSync()` (constructor)

```java
private ClientSchematicShadowSync(ClientLevel clientLevel, LitematicaSchematic schematic, BlockPos origin)
```

Stores the three collaborators with descriptive null checks, freezes `schematic.getAreas().keySet()` into an immutable `List.copyOf` so the iteration order cannot change under the cursor, and sums `sizeX * sizeY * sizeZ` of every region container into `totalVolume` (using `long` arithmetic to avoid overflow on large schematics). A region without a container fails here with `NullPointerException("subRegionContainer")`, which is preferable to failing midway with a half-updated client world.

---

## 88. `processNextBatch()`

```java
private boolean processNextBatch()
```

Runs the cursor until the `SERVUX_CLIENT_SYNC_BUDGET_NANOS` deadline or the end of the schematic. The outer loop walks regions; the inner loop walks all `y` layers of the current region, reading `container.get(x, y, z)` for each block and advancing with `advance`. Structure-void positions are counted in `skippedStructureVoid` and skipped, everything else goes to `applyTargetBlock`. When a region's `y` cursor reaches its height the region index advances and the cursor resets to `0, 0, 0`; the method returns whether the last region has been consumed.

---

## 89. `applyTargetBlock()`

```java
private void applyTargetBlock(BlockPos regionPos, BlockState targetState, BlockPos.MutableBlockPos mutable)
```

Converts the region offset and the cursor into world coordinates, computes the section coordinates, and returns early (counting `skippedUnloaded`) when `clientLevel.hasChunk(sectionX, sectionZ)` is false - an unloaded chunk cannot be written and must not be forced to load. Otherwise it counts the block as pasted, records the packed section and chunk keys for the render refresh, reads the current state, and only when `statesEquivalent` is false calls `clientLevel.setBlock(mutable, targetState, CLIENT_SHADOW_SET_FLAGS)`, incrementing `changedBlocks`. The flags update clients and the known shape without causing neighbour updates or block-entity ticks on the client.

---

## 90. `advance()`

```java
private void advance(Vec3i size)
```

Advances `x`, wrapping to `z`, wrapping to `y`. The nesting is the inverse of the storage order, so a full inner `y` loop covers one vertical column of the region at a time, which is the order `LitematicaBlockStateContainer` addresses efficiently. `size` comes from the container, so the cursor cannot leave the region.

---

## 91. `refreshRenderState()`

```java
private void refreshRenderState()
```

Pushes the recorded sets into the renderer: each packed section key is expanded with `SectionPos.x/y/z` and passed to `clientLevel.setSectionDirtyWithNeighbors`, and each packed chunk key is expanded by `chunkKeyX`/`chunkKeyZ` and passed to `SchematicWorldRefresher.INSTANCE.markSchematicChunksForRenderUpdate`. Without both calls the client would keep rendering the old blocks and the schematic overlay until something else happened to dirty the same sections.

---

## 92. `chunkKey()`

```java
private static long chunkKey(int x, int z)
```

Packs the pair as `((long) x & 0xFFFFFFFFL) | (((long) z & 0xFFFFFFFFL) << 32)`. Masking both halves prevents sign extension from making distinct chunks collide, so negative chunk coordinates round-trip through `chunkKeyX`/`chunkKeyZ`.

---

## 93. `chunkKeyX()`

```java
private static int chunkKeyX(long key)
```

Recovers the x coordinate by truncating to the low 32 bits, the inverse of the masking done in `chunkKey`.

---

## 94. `chunkKeyZ()`

```java
private static int chunkKeyZ(long key)
```

Recovers the z coordinate with an unsigned right shift by 32, the inverse of the high-half packing in `chunkKey`.

---

## 95. `statesEquivalent()`

```java
private static boolean statesEquivalent(BlockState currentState, BlockState targetState)
```

Treats equal states as equivalent and, additionally, any two air states as equivalent (`currentState.isAir() && targetState.isAir()`). The second clause matters because the client level and the schematic can disagree on which air block occupies a position (`air` versus `cave_air` or `void_air`), and rewriting those positions would be pure churn for no visual difference.

---

## 96. `regionCount()`

```java
private int regionCount()
```

Returns `regionNames.size()`, the number of regions the sync will walk. It is used only in the start diagnostic, where it confirms that the reloaded schematic has the expected region set.

---

## 97. `processedVolume()`

```java
private long processedVolume()
```

Returns the number of positions the cursor has visited, including structure-void and unloaded-chunk positions. It is the progress numerator reported on the HUD and in the completion log.

---

## 98. `totalVolume()`

```java
private long totalVolume()
```

Returns the summed block volume of all region containers, computed once in the constructor. It is the progress denominator and does not change when chunks are unloaded or blocks are skipped.

---

## 99. `pastedBlocks()`

```java
private int pastedBlocks()
```

Returns how many positions were pasteable: not structure void and inside a loaded client chunk. It counts positions considered, not blocks actually changed, which is why it is the upper bound for `changedBlocks`.

---

## 100. `changedBlocks()`

```java
private int changedBlocks()
```

Returns how many client blocks were rewritten because `statesEquivalent` found a difference. It is always less than or equal to `pastedBlocks` and is the number that actually costs client-side updates.

---

## 101. `skippedStructureVoid()`

```java
private int skippedStructureVoid()
```

Returns how many positions held `Blocks.STRUCTURE_VOID`, which the sparse builder writes for tracked positions that already match the world so a paste leaves them alone. The client mirror honours that marker by not writing those positions.

---

## 102. `skippedUnloaded()`

```java
private int skippedUnloaded()
```

Returns how many positions were skipped because the client level has no chunk there. Those positions are neither pasted nor changed, so a large count explains a mirror that looks incomplete after a fast flight.

---

## 103. `renderSectionCount()`

```java
private int renderSectionCount()
```

Returns the size of the packed-section set, i.e. how many 16x16x16 sections were dirtied.

---

## 104. `renderChunkCount()`

```java
private int renderChunkCount()
```

Returns the size of the packed-chunk set, i.e. how many chunks were marked for a schematic render update.

---

## 105. `Mode` (enum)

```java
public enum Mode
```

Public enum of the operations this task can perform; it is the only mode type the GUI and the request records share. Each constant is declared with three arguments: `CHECKOUT("LVC Checkout", LvcOperationJournal.Operation.CHECKOUT, "checkout")`, `CHECKOUT_BRANCH("LVC Checkout Branch", LvcOperationJournal.Operation.CHECKOUT, "checkout")`, `DISCARD("LVC Discard Changes", LvcOperationJournal.Operation.DISCARD, "discard")`, `CLEAR("LVC Clear Area", LvcOperationJournal.Operation.CLEAR, "clear")`, `DELETE_VERSION("LVC Delete Version", LvcOperationJournal.Operation.DELETE_VERSION, "restore")` and `MERGE("LVC Merge Branch", LvcOperationJournal.Operation.MERGE, "restore")`. The three fields are private final; the enum declares no methods, so callers reach the attributes only through the task's own use of them.

---

## 106. `Mode()` (constructor)

```java
Mode(String displayName, LvcOperationJournal.Operation journalOperation, String journalPhase)
```

Assigns the three per-constant attributes without validation. `displayName` becomes the task name shown by Litematica and in the diagnostics, `journalOperation` and `journalPhase` are the values written to the operation journal and reused as the refresh marker's reason.

---

## 107. `Phase` (enum)

```java
private enum Phase
```

Private enum of the state machine, in execution order: `REQUEST_SERVUX_DATA("read server data")`, `BUILD("build target")`, `PREPARE_SERVUX_PAYLOAD("prepare servux payload")`, `WRITE_JOURNAL("prepare Git")`, `CLEAR_ENTITIES("void entity cleanup")`, `CLEAR_FURNACE_XP("clear furnace xp")`, `SEND_PASTE("send paste")`, `WAIT_COMMANDS("wait commands")`, `SYNC_CLIENT("sync client")`, `FINISH("finish")` and `DONE("done")`. The single field is the HUD label; `phase` starts at `BUILD` so a task that is never initialized still has a defined label.

---

## 108. `Phase()` (constructor)

```java
Phase(String label)
```

Stores the HUD label for the constant. Labels are lower-case phrases because they are appended verbatim to the `Phase: ` line of the info HUD.

---

## 109. `Result` (record)

```java
public record Result(Mode mode, LvcWorldBackend backend, int regionCount, boolean lossy,
                     boolean commandPasteScheduled)
```

Public record delivered to `LvcTaskCallbacks.success()`. It has no compact constructor and no extra methods, so the canonical constructor only assigns the five components and the accessors are the implicit record ones; there is no validation, meaning a `Result` is only as trustworthy as the task that built it in `finishRemoteApply`. `lossy` is copied from `backend.lossy()` (`true` for `COMMANDS`) rather than measured, and `commandPasteScheduled` reports the command path even when the sparse command mutations were used instead of Litematica's paste task.
