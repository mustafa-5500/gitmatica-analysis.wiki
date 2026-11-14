# LvcTrackingOverlayService — Software Detailed Design

> **API Documentation:** [LvcTrackingOverlayService.md](./LvcTrackingOverlayService.md)  
> **Source File:** [LvcTrackingOverlayService.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayService.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `loadTrackingOverlay()` (Path, String, ClientLevel, ICompletionListener)](#6-loadtrackingoverlay-path-string-clientlevel-icompletionlistener)
- [7. `loadTrackingOverlay()` (Path, String, ClientLevel, ICompletionListener, boolean)](#7-loadtrackingoverlay-path-string-clientlevel-icompletionlistener-boolean)
- [8. `removeTrackingOverlay()` (Path)](#8-removetrackingoverlay-path)
- [9. `closeTrackingOverlay()`](#9-closetrackingoverlay)
- [10. `removeTrackingOverlay()` (Path, boolean)](#10-removetrackingoverlay-path-boolean)
- [11. `getReusableSemanticTrackingOverlay()`](#11-getreusablesemantictrackingoverlay)
- [12. `isCurrentTrackingOverlayLoaded()`](#12-iscurrenttrackingoverlayloaded)
- [13. `refreshVerifierIfCurrent()`](#13-refreshverifierifcurrent)
- [14. `trackingOverlayDisplayName()`](#14-trackingoverlaydisplayname)
- [15. `writeAndReloadSemanticTrackingSchematic()` (Path, LvcManifest, String, LvcSitePlacement, String)](#15-writeandreloadsemantictrackingschematic-path-lvcmanifest-string-lvcsiteplacement-string)
- [16. `writeAndReloadSemanticTrackingSchematic()` (Path, LvcManifest, String, LvcSitePlacement, String, ServerLevel)](#16-writeandreloadsemantictrackingschematic-path-lvcmanifest-string-lvcsiteplacement-string-serverlevel)
- [17. `isSemanticTrackingCacheCurrent()`](#17-issemantictrackingcachecurrent)
- [18. `writeSemanticTrackingCacheFile()` (Path, LitematicaSchematic)](#18-writesemantictrackingcachefile-path-litematicaschematic)
- [19. `writeSemanticTrackingCacheFile()` (Path, LvcManifest, String, LvcSitePlacement, String)](#19-writesemantictrackingcachefile-path-lvcmanifest-string-lvcsiteplacement-string)
- [20. `writeSemanticTrackingCacheFile()` (Path, LvcManifest, String, LvcSitePlacement, String, ServerLevel)](#20-writesemantictrackingcachefile-path-lvcmanifest-string-lvcsiteplacement-string-serverlevel)
- [21. `resolveLootPreviewWorld()`](#21-resolvelootpreviewworld)
- [22. `reloadLitematicaSchematic()`](#22-reloadlitematicaschematic)
- [23. `addSemanticTrackingOverlay()` (Path, LitematicaSchematic, String, LvcSitePlacement, String, ClientLevel, ICompletionListener, boolean)](#23-addsemantictrackingoverlay-path-litematicaschematic-string-lvcsiteplacement-string-clientlevel-icompletionlistener-boolean)
- [24. `addSemanticTrackingOverlayForRevision()`](#24-addsemantictrackingoverlayforrevision)
- [25. `addSemanticTrackingOverlay()` (Path, LitematicaSchematic, String, LvcSitePlacement, String, ClientLevel, ICompletionListener, boolean, LvcTrackingOverlayDescriptor)](#25-addsemantictrackingoverlay-path-litematicaschematic-string-lvcsiteplacement-string-clientlevel-icompletionlistener-boolean-lvctrackingoverlaydescriptor)
- [26. `semanticTrackingCachePath()`](#26-semantictrackingcachepath)
- [27. `isSemanticTrackingCachePath()`](#27-issemantictrackingcachepath)
- [28. `isSemanticTrackingPlacement()`](#28-issemantictrackingplacement)
- [29. `trackingOverlayRevision()`](#29-trackingoverlayrevision)
- [30. `findTrackingPlacement()`](#30-findtrackingplacement)
- [31. `requireTrackingPlacement()`](#31-requiretrackingplacement)
- [32. `requireSitePlacement()`](#32-requiresiteplacement)
- [33. `requireCurrentOrCachedSitePlacement()`](#33-requirecurrentorcachedsiteplacement)
- [34. `seedTrackingOverlayOrigin()`](#34-seedtrackingoverlayorigin)
- [35. `resolveSitePlacementForTrackingOverlay()`](#35-resolvesiteplacementfortrackingoverlay)
- [36. `createSitePlacementAtCurrentPlayer()`](#36-createsiteplacementatcurrentplayer)
- [37. `trackingOverlayOrigin()`](#37-trackingoverlayorigin)
- [38. `semanticTrackingOverlayColor()`](#38-semantictrackingoverlaycolor)
- [39. `semanticTrackingMismatchColor()`](#39-semantictrackingmismatchcolor)
- [40. `semanticTrackingRepositoryDirectory()`](#40-semantictrackingrepositorydirectory)
- [41. `hasTrackedGitChanges()`](#41-hastrackedgitchanges)
- [42. `focusTrackingOverlay()` (Path)](#42-focustrackingoverlay-path)
- [43. `updateTrackingOverlayOrigin()`](#43-updatetrackingoverlayorigin)
- [44. `updateTrackingOverlayOriginUnsafe()`](#44-updatetrackingoverlayoriginunsafe)
- [45. `focusTrackingOverlay()` (Path, SchematicPlacement)](#45-focustrackingoverlay-path-schematicplacement)
- [46. `trackOverlay()`](#46-trackoverlay)
- [47. `cacheTrackingOverlayOrigin()`](#47-cachetrackingoverlayorigin)
- [48. `rememberCurrentTrackingOverlayOrigin()`](#48-remembercurrenttrackingoverlayorigin)
- [49. `trackingOverlayKey()`](#49-trackingoverlaykey)
- [50. `removeSemanticTrackingCacheOverlay()`](#50-removesemantictrackingcacheoverlay)
- [51. `removeOtherSemanticTrackingCacheOverlays()`](#51-removeothersemantictrackingcacheoverlays)
- [52. `purgeSchematicWorldEntitiesForTrackingPlacement()`](#52-purgeschematicworldentitiesfortrackingplacement)
- [53. `trackingPlacementEntityBounds()`](#53-trackingplacemententitybounds)
- [54. `isWithinAnyBounds()`](#54-iswithinanybounds)
- [55. `resolveSchematicEntityLookupRemoveByUuid()`](#55-resolveschematicentitylookupremovebyuuid)
- [56. `isTrackingCacheForRepository()`](#56-istrackingcacheforrepository)
- [57. `pathsEqual()`](#57-pathsequal)
- [58. `findTrackingPlacementUnsafe()`](#58-findtrackingplacementunsafe)
- [59. `findTrackingPlacementByCacheFile()`](#59-findtrackingplacementbycachefile)
- [60. `findTrackingPlacementByRepository()`](#60-findtrackingplacementbyrepository)
- [61. `findMatchingTrackingPlacement()`](#61-findmatchingtrackingplacement)
- [62. `isMatchingTrackingPlacement()`](#62-ismatchingtrackingplacement)
- [63. `wrapExistingPlacement()`](#63-wrapexistingplacement)
- [64. `attachCompletionListener()`](#64-attachcompletionlistener)
- [65. `focusTrackingOverlayInternal()`](#65-focustrackingoverlayinternal)
- [66. `activeEntryIfCurrent()`](#66-activeentryifcurrent)
- [67. `persistedEntryIfCurrent()`](#67-persistedentryifcurrent)
- [68. `entryMatchesTarget()`](#68-entrymatchestarget)
- [69. `restartVerifier()`](#69-restartverifier)
- [70. `currentOverlayTarget()`](#70-currentoverlaytarget)
- [71. `readCommitManifest()`](#71-readcommitmanifest)
- [72. `trackingOverlayDisplayNameForCommit()`](#72-trackingoverlaydisplaynameforcommit)
- [73. `currentPlayerBlockPosForPlacement()`](#73-currentplayerblockposforplacement)
- [74. `currentOverlayDescriptor()`](#74-currentoverlaydescriptor)
- [75. `overlayDescriptor()`](#75-overlaydescriptor)
- [76. `descriptorForExistingPlacement()`](#76-descriptorforexistingplacement)
- [77. `writeOverlayDescriptor()`](#77-writeoverlaydescriptor)
- [78. `readOverlayDescriptor()`](#78-readoverlaydescriptor)
- [79. `currentSemanticTrackingCacheFile()`](#79-currentsemantictrackingcachefile)
- [80. `newSemanticTrackingCacheFile()`](#80-newsemantictrackingcachefile)
- [81. `defaultSemanticTrackingCacheFile()`](#81-defaultsemantictrackingcachefile)
- [82. `semanticTrackingCacheDirectory()`](#82-semantictrackingcachedirectory)
- [83. `cacheFileToken()`](#83-cachefiletoken)
- [84. `isCurrentTrackingCacheFileName()`](#84-iscurrenttrackingcachefilename)
- [85. `shortCommitToken()`](#85-shortcommittoken)
- [86. `isGeneratedTrackingCacheFileName()`](#86-isgeneratedtrackingcachefilename)
- [87. `protectedSemanticTrackingCacheFiles()`](#87-protectedsemantictrackingcachefiles)
- [88. `addProtectedCacheFile()`](#88-addprotectedcachefile)
- [89. `pruneSemanticTrackingCacheFiles()`](#89-prunesemantictrackingcachefiles)
- [90. `containsPath()`](#90-containspath)
- [91. `sitePlacementFromPlacement()`](#91-siteplacementfromplacement)
- [92. `sitePlacementFromOrigin()`](#92-siteplacementfromorigin)
- [93. `currentPlacementDimension()`](#93-currentplacementdimension)
- [94. `blockPosToList()`](#94-blockpostolist)
- [95. `addTrackingOverlay()`](#95-addtrackingoverlay)
- [96. `OverlayTarget` (record)](#96-overlaytarget-record)
- [97. `descriptorMatchesTarget()`](#97-descriptormatchestarget)


## Usage

`LvcTrackingOverlayService` is the bridge between Gitmatica's stored semantic model and the single Litematica placement the player sees. `LvcSemanticOverlayTask` calls it from the Litematica task scheduler's client-thread steps to resolve the origin, decide whether the cache is still usable, write a new cache file, reload it, and attach the placement; `GuiLvcProjectController` calls the reuse, refresh, and teardown entry points when a project opens, after a world mutation, or after a checkout/merge/version operation, and `LvcSchematicPlacementRowActions` calls the focus and close helpers from the placement list.

Every method assumes the client thread. The service touches Litematica's global `SchematicPlacementManager` and `SchematicHolder`, may start `SchematicVerifier` work, and stores per-repository state in `LvcTrackingOverlayRegistry` (plain `HashMap`s with the absolute normalized repository path as key). The persisted descriptor under `.git/lvc-cache/tracking-overlay.json` is what survives a restart: the overlay is rebuilt from the workspace manifest, written to a commit-tagged cache file, and recorded with its commit id, site id, dimension, cache path, overlay name, and revision kind.

---

## 1. Overview

The class owns the complete client-side overlay lifecycle: build or reuse a cache file, reload it through Litematica's `SchematicHolder`, register and focus a `SchematicPlacement`, optionally start the `SchematicVerifier`, remember the placement origin across teardown, and classify/color overlay and mismatch types for rendering. Its collaborators split into four groups: JGit and Gitmatica storage (`LvcRepository`, `LvcSemanticRepository`, `LvcGitTreeReader`, `LvcGitBranchOps`) for HEAD, manifest, hash-index timestamps, and dirtiness; the semantic builder (`LvcSemanticSchematicBuilder`) for the working-tree schematic; Litematica (`DataManager`, `SchematicHolder`, `SchematicWorldHandler`, `LitematicaRenderer`) for placements, schematics, and schematic-world entities; and the Minecraft client (`Minecraft`, `ClientLevel`, `ServerLevel`) for the current dimension, player position, and loot-preview level. Diagnostics go through `LvcDiagnostics.debug` and user-facing failures through `LvcUserActionException`.

Three invariants drive most of the code. First, exactly one overlay is tracked per repository, keyed by `repositoryDirectory.toAbsolutePath().normalize()`, and every placement that points into `<repo>/.git/lvc-cache/` is considered owned and removable. Second, a persisted cache is only trusted when the descriptor's commit equals HEAD, the revision is not `parent`, the commit-tagged display name matches, and the file is at least as new as `lvc.json` and the newest hash index. Third, teardown and cleanup are best-effort: Litematica `RuntimeException`/`LinkageError` is logged and swallowed so a stale placement cannot block a project from closing or a new overlay from being added. The entity purge additionally uses a cached reflective handle to the private `SchematicEntityLookup.remove(UUID, WorldSchematic)` method, degrading to chunk-only unloading when the method cannot be resolved.

Nested types:

- `OverlayTarget` (private record, seven components) - immutable snapshot of the repository, commit id, site id, dimension, cache file, overlay name, and descriptor that `refreshVerifierIfCurrent` validates against. It exists so one refresh pass compares the live registry entry and the persisted placement against the same target without re-reading HEAD or the manifest per check.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayService.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayService.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayService.java" <<FileLevel>> as file_LvcTrackingOverlayService {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayService {
    component "LvcTrackingOverlayService.java::<b>LvcTrackingOverlayService()</b>" <<FunctionLevel>> as m_1
    component "LvcTrackingOverlayService.java::<b>OverlayTarget()</b>" <<FunctionLevel>> as m_2
    component "LvcTrackingOverlayService.java::<b>activeEntryIfCurrent()</b>" <<FunctionLevel>> as m_3
    component "LvcTrackingOverlayService.java::<b>addProtectedCacheFile()</b>" <<FunctionLevel>> as m_4
    component "LvcTrackingOverlayService.java::<b>addSemanticTrackingOverlay()</b>" <<FunctionLevel>> as m_5
    component "LvcTrackingOverlayService.java::<b>addSemanticTrackingOverlayForRevision()</b>" <<FunctionLevel>> as m_6
    component "LvcTrackingOverlayService.java::<b>addTrackingOverlay()</b>" <<FunctionLevel>> as m_7
    component "LvcTrackingOverlayService.java::<b>attachCompletionListener()</b>" <<FunctionLevel>> as m_8
    component "LvcTrackingOverlayService.java::<b>blockPosToList()</b>" <<FunctionLevel>> as m_9
    component "LvcTrackingOverlayService.java::<b>cacheFileToken()</b>" <<FunctionLevel>> as m_10
    component "LvcTrackingOverlayService.java::<b>cacheTrackingOverlayOrigin()</b>" <<FunctionLevel>> as m_11
    component "LvcTrackingOverlayService.java::<b>closeTrackingOverlay()</b>" <<FunctionLevel>> as m_12
    component "LvcTrackingOverlayService.java::<b>containsPath()</b>" <<FunctionLevel>> as m_13
    component "LvcTrackingOverlayService.java::<b>createSitePlacementAtCurrentPlayer()</b>" <<FunctionLevel>> as m_14
    component "LvcTrackingOverlayService.java::<b>currentOverlayDescriptor()</b>" <<FunctionLevel>> as m_15
    component "LvcTrackingOverlayService.java::<b>currentOverlayTarget()</b>" <<FunctionLevel>> as m_16
    component "LvcTrackingOverlayService.java::<b>currentPlacementDimension()</b>" <<FunctionLevel>> as m_17
    component "LvcTrackingOverlayService.java::<b>currentPlayerBlockPosForPlacement()</b>" <<FunctionLevel>> as m_18
    component "LvcTrackingOverlayService.java::<b>currentSemanticTrackingCacheFile()</b>" <<FunctionLevel>> as m_19
    component "LvcTrackingOverlayService.java::<b>defaultSemanticTrackingCacheFile()</b>" <<FunctionLevel>> as m_20
    component "LvcTrackingOverlayService.java::<b>descriptorForExistingPlacement()</b>" <<FunctionLevel>> as m_21
    component "LvcTrackingOverlayService.java::<b>descriptorMatchesTarget()</b>" <<FunctionLevel>> as m_22
    component "LvcTrackingOverlayService.java::<b>entryMatchesTarget()</b>" <<FunctionLevel>> as m_23
    component "LvcTrackingOverlayService.java::<b>findMatchingTrackingPlacement()</b>" <<FunctionLevel>> as m_24
    component "LvcTrackingOverlayService.java::<b>findTrackingPlacement()</b>" <<FunctionLevel>> as m_25
    component "LvcTrackingOverlayService.java::<b>findTrackingPlacementByCacheFile()</b>" <<FunctionLevel>> as m_26
    component "LvcTrackingOverlayService.java::<b>findTrackingPlacementByRepository()</b>" <<FunctionLevel>> as m_27
    component "LvcTrackingOverlayService.java::<b>findTrackingPlacementUnsafe()</b>" <<FunctionLevel>> as m_28
    component "LvcTrackingOverlayService.java::<b>focusTrackingOverlay()</b>" <<FunctionLevel>> as m_29
    component "LvcTrackingOverlayService.java::<b>focusTrackingOverlayInternal()</b>" <<FunctionLevel>> as m_30
    component "LvcTrackingOverlayService.java::<b>getReusableSemanticTrackingOverlay()</b>" <<FunctionLevel>> as m_31
    component "LvcTrackingOverlayService.java::<b>hasTrackedGitChanges()</b>" <<FunctionLevel>> as m_32
    component "LvcTrackingOverlayService.java::<b>isCurrentTrackingCacheFileName()</b>" <<FunctionLevel>> as m_33
    component "LvcTrackingOverlayService.java::<b>isCurrentTrackingOverlayLoaded()</b>" <<FunctionLevel>> as m_34
    component "LvcTrackingOverlayService.java::<b>isGeneratedTrackingCacheFileName()</b>" <<FunctionLevel>> as m_35
    component "LvcTrackingOverlayService.java::<b>isMatchingTrackingPlacement()</b>" <<FunctionLevel>> as m_36
    component "LvcTrackingOverlayService.java::<b>isSemanticTrackingCacheCurrent()</b>" <<FunctionLevel>> as m_37
    component "LvcTrackingOverlayService.java::<b>isSemanticTrackingCachePath()</b>" <<FunctionLevel>> as m_38
    component "LvcTrackingOverlayService.java::<b>isSemanticTrackingPlacement()</b>" <<FunctionLevel>> as m_39
    component "LvcTrackingOverlayService.java::<b>isTrackingCacheForRepository()</b>" <<FunctionLevel>> as m_40
    component "LvcTrackingOverlayService.java::<b>isWithinAnyBounds()</b>" <<FunctionLevel>> as m_41
    component "LvcTrackingOverlayService.java::<b>loadTrackingOverlay()</b>" <<FunctionLevel>> as m_42
    component "LvcTrackingOverlayService.java::<b>newSemanticTrackingCacheFile()</b>" <<FunctionLevel>> as m_43
    component "LvcTrackingOverlayService.java::<b>overlayDescriptor()</b>" <<FunctionLevel>> as m_44
    component "LvcTrackingOverlayService.java::<b>pathsEqual()</b>" <<FunctionLevel>> as m_45
    component "LvcTrackingOverlayService.java::<b>persistedEntryIfCurrent()</b>" <<FunctionLevel>> as m_46
    component "LvcTrackingOverlayService.java::<b>protectedSemanticTrackingCacheFiles()</b>" <<FunctionLevel>> as m_47
    component "LvcTrackingOverlayService.java::<b>pruneSemanticTrackingCacheFiles()</b>" <<FunctionLevel>> as m_48
    component "LvcTrackingOverlayService.java::<b>purgeSchematicWorldEntitiesForTrackingPlacement()</b>" <<FunctionLevel>> as m_49
    component "LvcTrackingOverlayService.java::<b>readCommitManifest()</b>" <<FunctionLevel>> as m_50
    component "LvcTrackingOverlayService.java::<b>readOverlayDescriptor()</b>" <<FunctionLevel>> as m_51
    component "LvcTrackingOverlayService.java::<b>refreshVerifierIfCurrent()</b>" <<FunctionLevel>> as m_52
    component "LvcTrackingOverlayService.java::<b>reloadLitematicaSchematic()</b>" <<FunctionLevel>> as m_53
    component "LvcTrackingOverlayService.java::<b>rememberCurrentTrackingOverlayOrigin()</b>" <<FunctionLevel>> as m_54
    component "LvcTrackingOverlayService.java::<b>removeOtherSemanticTrackingCacheOverlays()</b>" <<FunctionLevel>> as m_55
    component "LvcTrackingOverlayService.java::<b>removeSemanticTrackingCacheOverlay()</b>" <<FunctionLevel>> as m_56
    component "LvcTrackingOverlayService.java::<b>removeTrackingOverlay()</b>" <<FunctionLevel>> as m_57
    component "LvcTrackingOverlayService.java::<b>requireCurrentOrCachedSitePlacement()</b>" <<FunctionLevel>> as m_58
    component "LvcTrackingOverlayService.java::<b>requireSitePlacement()</b>" <<FunctionLevel>> as m_59
    component "LvcTrackingOverlayService.java::<b>requireTrackingPlacement()</b>" <<FunctionLevel>> as m_60
    component "LvcTrackingOverlayService.java::<b>resolveLootPreviewWorld()</b>" <<FunctionLevel>> as m_61
    component "LvcTrackingOverlayService.java::<b>resolveSchematicEntityLookupRemoveByUuid()</b>" <<FunctionLevel>> as m_62
    component "LvcTrackingOverlayService.java::<b>resolveSitePlacementForTrackingOverlay()</b>" <<FunctionLevel>> as m_63
    component "LvcTrackingOverlayService.java::<b>restartVerifier()</b>" <<FunctionLevel>> as m_64
    component "LvcTrackingOverlayService.java::<b>seedTrackingOverlayOrigin()</b>" <<FunctionLevel>> as m_65
    component "LvcTrackingOverlayService.java::<b>semanticTrackingCacheDirectory()</b>" <<FunctionLevel>> as m_66
    component "LvcTrackingOverlayService.java::<b>semanticTrackingCachePath()</b>" <<FunctionLevel>> as m_67
    component "LvcTrackingOverlayService.java::<b>semanticTrackingMismatchColor()</b>" <<FunctionLevel>> as m_68
    component "LvcTrackingOverlayService.java::<b>semanticTrackingOverlayColor()</b>" <<FunctionLevel>> as m_69
    component "LvcTrackingOverlayService.java::<b>semanticTrackingRepositoryDirectory()</b>" <<FunctionLevel>> as m_70
    component "LvcTrackingOverlayService.java::<b>shortCommitToken()</b>" <<FunctionLevel>> as m_71
    component "LvcTrackingOverlayService.java::<b>sitePlacementFromOrigin()</b>" <<FunctionLevel>> as m_72
    component "LvcTrackingOverlayService.java::<b>sitePlacementFromPlacement()</b>" <<FunctionLevel>> as m_73
    component "LvcTrackingOverlayService.java::<b>trackOverlay()</b>" <<FunctionLevel>> as m_74
    component "LvcTrackingOverlayService.java::<b>trackingOverlayDisplayName()</b>" <<FunctionLevel>> as m_75
    component "LvcTrackingOverlayService.java::<b>trackingOverlayDisplayNameForCommit()</b>" <<FunctionLevel>> as m_76
    component "LvcTrackingOverlayService.java::<b>trackingOverlayKey()</b>" <<FunctionLevel>> as m_77
    component "LvcTrackingOverlayService.java::<b>trackingOverlayOrigin()</b>" <<FunctionLevel>> as m_78
    component "LvcTrackingOverlayService.java::<b>trackingOverlayRevision()</b>" <<FunctionLevel>> as m_79
    component "LvcTrackingOverlayService.java::<b>trackingPlacementEntityBounds()</b>" <<FunctionLevel>> as m_80
    component "LvcTrackingOverlayService.java::<b>updateTrackingOverlayOrigin()</b>" <<FunctionLevel>> as m_81
    component "LvcTrackingOverlayService.java::<b>updateTrackingOverlayOriginUnsafe()</b>" <<FunctionLevel>> as m_82
    component "LvcTrackingOverlayService.java::<b>wrapExistingPlacement()</b>" <<FunctionLevel>> as m_83
    component "LvcTrackingOverlayService.java::<b>writeAndReloadSemanticTrackingSchematic()</b>" <<FunctionLevel>> as m_84
    component "LvcTrackingOverlayService.java::<b>writeOverlayDescriptor()</b>" <<FunctionLevel>> as m_85
    component "LvcTrackingOverlayService.java::<b>writeSemanticTrackingCacheFile()</b>" <<FunctionLevel>> as m_86
  }
}

cloud "LvcSitePlacement()" as ext_15
cloud "LvcTrackingOverlay()" as ext_9
cloud "LvcTrackingOverlayDescriptor()" as ext_29
cloud "LvcTrackingOverlayEntry()" as ext_30
cloud "LvcUserActionException()" as ext_35
cloud "blockPosFromList()" as ext_4
cloud "buildWorkingTreeSchematic()" as ext_42
cloud "cacheFilePath()" as ext_31
cloud "contains()" as ext_24
cloud "debug()" as ext_8
cloud "defaultSiteId()" as ext_16
cloud "dimensionId()" as ext_6
cloud "entry()" as ext_1
cloud "getInstance()" as ext_18
cloud "hasUncommittedChanges()" as ext_26
cloud "hashIndexesLastModified()" as ext_28
cloud "isActive()" as ext_40
cloud "key()" as ext_39
cloud "matches()" as ext_21
cloud "matchesPlacement()" as ext_20
cloud "normalize()" as ext_3
cloud "of()" as ext_12
cloud "origin()" as ext_5
cloud "placement()" as ext_22
cloud "put()" as ext_38
cloud "putOrigin()" as ext_14
cloud "read()" as ext_33
cloud "readManifest()" as ext_25
cloud "remove()" as ext_2
cloud "removeOrigin()" as ext_34
cloud "repositoryDirectory()" as ext_23
cloud "reset()" as ext_37
cloud "resolve()" as ext_19
cloud "resolveCommit()" as ext_32
cloud "resolveHead()" as ext_13
cloud "resolveSemanticCaptureWorld()" as ext_36
cloud "runDirectly()" as ext_7
cloud "serializedName()" as ext_27
cloud "setCompletionListener()" as ext_11
cloud "site()" as ext_17
cloud "verifier()" as ext_10
cloud "write()" as ext_41

m_3 --> ext_1
m_3 <--> m_77
m_3 <--> m_23
m_3 --> ext_2
m_4 <--> m_40
m_4 --> ext_3
m_4 <--> m_13
m_5 --> ext_4
m_5 --> ext_5
m_5 --> ext_6
m_5 <--> m_7
m_5 --> m_74
m_6 <--> m_44
m_6 <--> m_5
m_7 --> m_30
m_7 --> ext_7
m_7 --> ext_8
m_7 --> ext_9
m_8 --> ext_10
m_8 --> ext_11
m_9 --> ext_12
m_10 --> ext_13
m_10 <--> m_71
m_11 --> ext_14
m_11 <--> m_77
m_12 --> m_57
m_13 <--> m_45
m_14 --> ext_15
m_14 <--> m_17
m_14 <--> m_9
m_14 <--> m_18
m_15 --> ext_13
m_15 <--> m_44
m_16 --> ext_13
m_16 <--> m_50
m_16 --> ext_16
m_16 --> ext_17
m_16 <--> m_76
m_16 <--> m_19
m_16 <--> m_24
m_16 <--> m_17
m_16 <--> m_15
m_16 --> m_2
m_16 --> ext_3
m_17 --> ext_18
m_17 --> ext_6
m_18 --> ext_18
m_19 <--> m_51
m_19 --> ext_12
m_19 --> ext_3
m_19 <--> m_40
m_19 <--> m_33
m_20 <--> m_66
m_20 --> ext_19
m_20 --> ext_3
m_21 <--> m_51
m_21 --> ext_20
m_21 <--> m_16
m_21 <--> m_36
m_21 --> ext_8
m_22 --> ext_21
m_23 <--> m_36
m_23 --> ext_22
m_23 <--> m_22
m_23 <--> m_37
m_23 --> ext_23
m_24 <--> m_36
m_25 <--> m_28
m_25 --> m_11
m_25 --> ext_2
m_25 <--> m_77
m_25 --> ext_8
m_26 <--> m_45
m_27 <--> m_40
m_28 <--> m_77
m_28 --> ext_1
m_28 --> ext_24
m_28 --> ext_22
m_28 --> ext_2
m_28 <--> m_27
m_29 --> ext_24
m_29 --> ext_8
m_29 <--> m_70
m_29 <--> m_77
m_29 --> ext_1
m_29 --> ext_22
m_29 --> m_74
m_29 <--> m_83
m_29 <--> m_21
m_29 --> m_30
m_30 --> ext_8
m_31 <--> m_32
m_31 --> ext_8
m_31 <--> m_77
m_31 --> ext_25
m_31 --> ext_16
m_31 --> ext_17
m_31 <--> m_37
m_31 <--> m_19
m_31 <--> m_75
m_31 --> ext_1
m_31 <--> m_36
m_31 --> ext_22
m_31 --> m_8
m_31 --> ext_2
m_31 <--> m_24
m_31 <--> m_83
m_31 --> m_74
m_31 <--> m_15
m_31 <--> m_17
m_32 --> ext_26
m_32 --> ext_8
m_33 <--> m_10
m_34 <--> m_37
m_34 --> ext_25
m_34 <--> m_19
m_34 <--> m_75
m_34 <--> m_24
m_36 <--> m_45
m_36 --> ext_24
m_37 <--> m_51
m_37 <--> m_19
m_37 --> ext_13
m_37 --> ext_27
m_37 --> ext_19
m_37 --> ext_25
m_37 <--> m_76
m_37 --> ext_28
m_38 --> ext_3
m_38 <--> m_35
m_39 <--> m_38
m_40 <--> m_70
m_40 <--> m_77
m_42 --> ext_25
m_42 --> ext_16
m_42 --> ext_17
m_42 <--> m_63
m_42 <--> m_75
m_42 <--> m_61
m_42 <--> m_84
m_42 --> ext_4
m_42 --> ext_5
m_42 --> ext_6
m_42 <--> m_7
m_42 --> m_74
m_42 <--> m_15
m_43 <--> m_66
m_43 --> ext_19
m_43 <--> m_10
m_43 --> ext_3
m_44 --> ext_29
m_44 --> ext_3
m_44 --> ext_27
m_45 --> ext_3
m_46 <--> m_24
m_46 <--> m_51
m_46 <--> m_22
m_46 <--> m_37
m_46 --> ext_30
m_46 <--> m_83
m_47 --> m_4
m_47 <--> m_51
m_47 --> ext_31
m_47 --> ext_18
m_48 <--> m_66
m_48 <--> m_35
m_48 <--> m_13
m_48 --> ext_8
m_49 <--> m_80
m_49 <--> m_41
m_49 --> ext_18
m_49 --> ext_8
m_50 --> ext_32
m_50 <--> m_50
m_51 --> ext_33
m_52 <--> m_16
m_52 <--> m_3
m_52 <--> m_46
m_52 <--> m_64
m_52 --> m_74
m_52 --> ext_8
m_53 --> ext_18
m_54 <--> m_28
m_54 --> m_11
m_54 --> ext_8
m_55 <--> m_40
m_55 --> m_49
m_55 --> ext_18
m_55 --> ext_8
m_56 <--> m_40
m_56 --> m_49
m_56 --> ext_18
m_57 --> m_54
m_57 --> ext_34
m_57 <--> m_77
m_57 --> ext_2
m_57 --> ext_22
m_57 --> m_49
m_57 --> ext_18
m_57 --> ext_8
m_57 --> m_56
m_58 <--> m_25
m_58 <--> m_73
m_58 --> ext_5
m_58 <--> m_77
m_58 <--> m_72
m_58 --> ext_35
m_59 <--> m_73
m_59 <--> m_60
m_60 <--> m_25
m_60 --> ext_35
m_61 --> ext_6
m_61 --> ext_36
m_62 --> ext_8
m_63 <--> m_25
m_63 <--> m_73
m_63 --> ext_5
m_63 <--> m_77
m_63 <--> m_72
m_63 <--> m_14
m_63 --> ext_14
m_63 --> ext_4
m_64 --> m_30
m_64 --> ext_22
m_64 --> ext_6
m_64 --> ext_7
m_64 --> ext_37
m_64 --> ext_8
m_64 --> ext_9
m_65 --> m_11
m_65 --> ext_4
m_65 --> ext_5
m_66 --> ext_3
m_66 --> ext_19
m_67 <--> m_19
m_67 <--> m_20
m_70 <--> m_38
m_70 --> ext_3
m_72 --> ext_15
m_72 <--> m_17
m_72 <--> m_9
m_73 <--> m_72
m_74 --> m_11
m_74 --> ext_22
m_74 --> ext_38
m_74 <--> m_77
m_74 --> ext_30
m_74 <--> m_47
m_74 <--> m_85
m_74 --> m_55
m_74 --> m_48
m_75 --> ext_13
m_75 <--> m_76
m_76 <--> m_71
m_77 --> ext_39
m_78 <--> m_25
m_79 --> ext_1
m_79 <--> m_77
m_79 --> ext_22
m_79 <--> m_51
m_79 --> ext_20
m_79 --> ext_27
m_81 <--> m_82
m_81 --> ext_2
m_81 <--> m_77
m_81 --> ext_8
m_82 <--> m_77
m_82 --> ext_1
m_82 --> ext_22
m_82 --> ext_24
m_82 --> ext_2
m_82 <--> m_27
m_82 --> ext_8
m_82 <--> m_83
m_82 --> m_74
m_82 <--> m_21
m_83 --> ext_40
m_83 --> ext_9
m_84 <--> m_86
m_84 --> m_57
m_84 <--> m_53
m_85 --> ext_41
m_86 --> ext_42
m_86 <--> m_86
@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayService_decomposition_light.puml) · [dark theme](LvcTrackingOverlayService_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.overlay;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.git.LvcGitTreeReader;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import java.io.IOException;
import java.lang.reflect.Method;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;
import java.util.Set;
import java.util.UUID;
import javax.annotation.Nullable;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import net.minecraft.client.Minecraft;
import net.minecraft.client.multiplayer.ClientLevel;
import net.minecraft.core.BlockPos;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.level.ChunkPos;
import net.minecraft.world.level.Level;
import net.minecraft.world.phys.AABB;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcUserActionException;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.storage.LvcRepository;
import me.arnavpmr.lvc.semantic.LvcSemanticSchematicBuilder;
import me.arnavpmr.lvc.project.LvcProjectPositions;
import me.arnavpmr.lvc.task.LvcRefreshMarker;
import me.arnavpmr.lvc.world.LvcWorldAccess;
import me.arnavpmr.lvc.integration.litematica.verifier.GitmaticaVerifierStartGuard;
import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.data.SchematicHolder;
import fi.dy.masa.litematica.render.LitematicaRenderer;
import fi.dy.masa.litematica.schematic.LitematicaSchematic;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.litematica.schematic.placement.SubRegionPlacement.RequiredEnabled;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchType;
import fi.dy.masa.litematica.selection.Box;
import fi.dy.masa.litematica.util.OverlayType;
import fi.dy.masa.litematica.util.PositionUtils;
import fi.dy.masa.litematica.world.SchematicEntityLookup;
import fi.dy.masa.litematica.world.SchematicWorldHandler;
import fi.dy.masa.litematica.world.WorldSchematic;
import fi.dy.masa.malilib.interfaces.ICompletionListener;
import fi.dy.masa.malilib.util.InfoUtils;
import fi.dy.masa.malilib.util.data.Color4f;
```

- JGit (`Git`, `ObjectId`, `RevCommit`, `RevWalk`, `Repository`) - opening the repository, resolving HEAD, and reading the manifest stored at a commit.
- Gitmatica repository/model (`LvcRepository`, `LvcSemanticRepository`, `LvcGitTreeReader`, `LvcGitBranchOps`, [`LvcManifest`](../model/LvcManifest.md), [`LvcSitePlacement`](../model/LvcSitePlacement.md)) - manifest and site access, HEAD resolution, commit manifests, hash-index timestamps, dirtiness, and the `Site`/placement model.
- Gitmatica semantic/project (`LvcSemanticSchematicBuilder`, `LvcProjectPositions`, `LvcWorldAccess`, `LvcMinecraftWorldReader`, [`LvcRefreshMarker`](../task/LvcRefreshMarker.md)) - building the working-tree schematic, converting origins, resolving the loot-preview world, formatting dimension ids, and signalling a reload.
- Gitmatica infrastructure (`LvcDiagnostics`, [`LvcUserActionException`](../LvcUserActionException.md), `GitmaticaVerifierStartGuard`) - debug logging, missing-placement errors, and re-entrancy-safe verifier starts.
- Litematica placement/verifier (`DataManager`, `SchematicHolder`, `LitematicaSchematic`, `SchematicPlacement`, `RequiredEnabled`, `SchematicVerifier`, `MismatchType`) - registering, focusing, removing, and verifying the overlay, and choosing mismatch colors.
- Litematica world/render (`LitematicaRenderer`, `SchematicWorldHandler`, `WorldSchematic`, `SchematicEntityLookup`, `Box`, `PositionUtils`, `OverlayType`) - purging schematic entities and mapping overlay types to colors.
- Minecraft (`Minecraft`, `ClientLevel`, `ServerLevel`, `Level`, `BlockPos`, `ChunkPos`, `Entity`, `AABB`) - client level/player access and chunk/entity bounds.
- Malilib (`ICompletionListener`, `InfoUtils`, `Color4f`) - verifier completion callback, origin-change message consumer, and color values.
- Java (`IOException`, `Method`, `Files`, `Path`, `ArrayList`, `List`, `Objects`, `Set`, `UUID`) and `javax.annotation.Nullable` - checked I/O, the reflective entity-removal handle, file and collection work, null guards, and nullability contracts.

---

## 3. Class Declaration

```java
public final class LvcTrackingOverlayService
{
```

`final` with a private constructor and only static members: the class is a stateless namespace over Litematica's global managers and `LvcTrackingOverlayRegistry`, not an instantiable service object. There is no synchronization, so all entry points assume the Minecraft client thread.

---

## 4. Instance Fields

```java
private static final String TRACKING_OVERLAY_CACHE_DIRECTORY;
private static final String TRACKING_OVERLAY_CACHE_FILE_STEM;
private static final String TRACKING_OVERLAY_CACHE_FILE_PREFIX;
private static final int TRACKING_OVERLAY_COMMIT_TOKEN_LENGTH;
private static final Color4f CHANGE_OVERLAY_ADDED;
private static final Color4f CHANGE_OVERLAY_REMOVED;
private static final Color4f CHANGE_OVERLAY_STATE;
private static final Color4f CHANGE_OVERLAY_WRONG_BLOCK;
private static final Color4f CHANGE_MARKER_ADDED;
private static final Color4f CHANGE_MARKER_REMOVED;
private static final Color4f CHANGE_MARKER_STATE;
private static final Color4f CHANGE_MARKER_WRONG_BLOCK;
@Nullable private static final Method SCHEMATIC_ENTITY_LOOKUP_REMOVE_BY_UUID;
```

| Field | Type | Description |
|-------|------|-------------|
| `TRACKING_OVERLAY_CACHE_DIRECTORY` | `String` | `"lvc-cache"`, copied from `LvcTrackingOverlayDescriptorStore.CACHE_DIRECTORY`; directory under `.git` for cache schematics and the descriptor. |
| `TRACKING_OVERLAY_CACHE_FILE_STEM` | `String` | `"tracking-overlay"`; stem of the canonical cache file. |
| `TRACKING_OVERLAY_CACHE_FILE_PREFIX` | `String` | `"tracking-overlay-"`; prefix of every generated commit-tagged cache file. |
| `TRACKING_OVERLAY_COMMIT_TOKEN_LENGTH` | `int` | `8`; length of the commit token embedded in names. |
| `CHANGE_OVERLAY_ADDED` | `Color4f` | Green `0x33CC33` at `0.30f` alpha for `OverlayType.EXTRA`. |
| `CHANGE_OVERLAY_REMOVED` | `Color4f` | Red `0xFF3333` at `0.30f` alpha for `OverlayType.MISSING`. |
| `CHANGE_OVERLAY_STATE` | `Color4f` | Yellow `0xFAF000` at `0.30f` alpha for `OverlayType.WRONG_STATE`. |
| `CHANGE_OVERLAY_WRONG_BLOCK` | `Color4f` | Orange `0xFF9010` at `0.30f` alpha for `OverlayType.WRONG_BLOCK` and `DIFF_BLOCK`. |
| `CHANGE_MARKER_ADDED` | `Color4f` | Green `0x33CC33` at `1.0f` alpha for `MismatchType.EXTRA`. |
| `CHANGE_MARKER_REMOVED` | `Color4f` | Red `0xFF3333` at `1.0f` alpha for `MismatchType.MISSING`. |
| `CHANGE_MARKER_STATE` | `Color4f` | Yellow `0xFAF000` at `1.0f` alpha for `MismatchType.WRONG_STATE`. |
| `CHANGE_MARKER_WRONG_BLOCK` | `Color4f` | Orange `0xFF9010` at `1.0f` alpha for `MismatchType.WRONG_BLOCK` and `DIFF_BLOCK`. |
| `SCHEMATIC_ENTITY_LOOKUP_REMOVE_BY_UUID` | `Method` | Cached accessible handle to `SchematicEntityLookup.remove(UUID, WorldSchematic)`, resolved once at class initialization; `null` when reflection failed, which disables bounds-based entity removal. |

---

## 5. Constructor

```java
private LvcTrackingOverlayService()
```

Empty private constructor that prevents instantiation; all behavior is static, and the only class-initialization work is constructing the color constants and resolving the reflective entity-removal method. If that resolution fails, the field stays `null` and the failure is logged rather than propagated.

---

## 6. `loadTrackingOverlay()` (Path, String, ClientLevel, ICompletionListener)

```java
public static LvcTrackingOverlay loadTrackingOverlay(Path repositoryDirectory, String projectName,
                                                                 @Nullable ClientLevel clientLevel,
                                                                 @Nullable ICompletionListener completionListener) throws IOException
```

Convenience overload that forwards to the five-argument form with `startVerifier` set to `true`. It performs no validation itself; the delegate's `Objects.requireNonNull` calls produce the `NullPointerException` for a missing directory or project name.

---

## 7. `loadTrackingOverlay()` (Path, String, ClientLevel, ICompletionListener, boolean)

```java
public static LvcTrackingOverlay loadTrackingOverlay(Path repositoryDirectory, String projectName,
                                                                 @Nullable ClientLevel clientLevel,
                                                                 @Nullable ICompletionListener completionListener,
                                                                 boolean startVerifier) throws IOException
```

The eager load sequence: read the working-tree manifest with `LvcSemanticRepository.readManifest`, pick `LvcSemanticRepository.defaultSiteId`, resolve the site placement through `resolveSitePlacementForTrackingOverlay`, compute the commit-tagged display name, resolve the loot-preview world, and call `writeAndReloadSemanticTrackingSchematic`. It then creates the placement at the resolved origin, nulls the verifier world when the client level's dimension does not match `placementState.dimension()`, adds the overlay, and finally calls `trackOverlay` with a descriptor built from the new schematic file. Failures inside the write-and-reload step happen after any previous overlay has been removed, so a failure there reports `IOException` with no overlay attached; failures before it (manifest read, placement resolution) leave the existing overlay untouched.

---

## 8. `removeTrackingOverlay()` (Path)

```java
public static void removeTrackingOverlay(Path repositoryDirectory) throws IOException
```

Writes a refresh marker with reason `"overlay_reload"` and a `null` target commit through `LvcRefreshMarker.write`; the GUI's `loadInitialTrackingOverlay` observes the marker and schedules a full overlay load. It then delegates to the private two-argument removal with `preserveOriginCache = true`, so the placement origin survives the rebuild and can be reused as the origin for the next overlay. If the marker write fails, the `IOException` escapes before any Litematica state is touched.

---

## 9. `closeTrackingOverlay()`

```java
public static void closeTrackingOverlay(Path repositoryDirectory)
```

Delegates to the private removal with `preserveOriginCache = false`, which drops the cached origin as well. It is the teardown used when a project closes or is deleted, and it deliberately writes no marker and throws no checked exception; a `null` directory still fails in the delegate's `Objects.requireNonNull`.

---

## 10. `removeTrackingOverlay()` (Path, boolean)

```java
private static void removeTrackingOverlay(Path repositoryDirectory, boolean preserveOriginCache)
```

The teardown core. It optionally calls `rememberCurrentTrackingOverlayOrigin` to cache the live placement's origin, otherwise removes the origin entry; then it removes the registry entry and, if one existed, captures the overlay, purges its schematic-world entities, removes the placement with `removeSchematicPlacement(placement, true)`, and drops the schematic from `SchematicHolder`. A second stage calls `removeSemanticTrackingCacheOverlay` to remove any remaining placement or held schematic that points into this repository's cache directory. Both stages catch `RuntimeException` and `LinkageError` and log at debug level, so a Litematica inconsistency is reported but never blocks teardown; cache files and the descriptor are not deleted by this method.

---

## 11. `getReusableSemanticTrackingOverlay()`

```java
@Nullable
public static LvcTrackingOverlay getReusableSemanticTrackingOverlay(Path repositoryDirectory,
                                                                                       @Nullable ClientLevel clientLevel,
                                                                                       @Nullable ICompletionListener completionListener) throws IOException
```

Reuse gate. It refuses immediately when `hasTrackedGitChanges` reports a dirty working tree (or a failed dirtiness check, which is treated as dirty), then requires `isSemanticTrackingCacheCurrent` and a cache file from `currentSemanticTrackingCacheFile`, and computes the expected commit-tagged name. If the registry holds a live overlay that `isMatchingTrackingPlacement` accepts, it attaches the completion listener and returns it unchanged; a mismatched entry is dropped. Otherwise it searches Litematica's placement list for a matching persisted placement, wraps it, re-tracks it with `currentOverlayDescriptor` built from the current manifest and placement dimension, attaches the listener, and returns the restored overlay. The `clientLevel` parameter is not read in the current implementation; no verifier is started on the reuse path.

---

## 12. `isCurrentTrackingOverlayLoaded()`

```java
public static boolean isCurrentTrackingOverlayLoaded(Path repositoryDirectory) throws IOException
```

Reads the manifest only to obtain the project name, then combines `isSemanticTrackingCacheCurrent` with a `findMatchingTrackingPlacement` lookup for the current cache file and commit-tagged name. It is a pure query: the registry, placements, verifier, and descriptor are not modified, which is why `LvcCheckoutWorkflow` can use it to decide whether a rebuild is needed.

---

## 13. `refreshVerifierIfCurrent()`

```java
@Nullable
public static LvcTrackingOverlay refreshVerifierIfCurrent(Path repositoryDirectory,
                                                                             @Nullable ClientLevel clientLevel,
                                                                             @Nullable ICompletionListener completionListener) throws IOException
```

Builds an `OverlayTarget` through `currentOverlayTarget` and rejects the refresh when it is `null`. It tries `activeEntryIfCurrent` first, then `persistedEntryIfCurrent`, and returns `null` if neither validates. On success it calls `restartVerifier` (focus, start or reset the verifier), re-tracks the overlay with the target's descriptor, and logs the commit. This path deliberately does not write or reload schematic files: it exists for post-mutation verification refresh where the geometry is unchanged.

---

## 14. `trackingOverlayDisplayName()`

```java
public static String trackingOverlayDisplayName(Path repositoryDirectory, String projectName)
```

Attempts `LvcRepository.resolveHead` and, when a HEAD exists, returns `trackingOverlayDisplayNameForCommit(projectName, head.getName())`. Every exception from HEAD resolution is swallowed by an empty catch, after which the bare `projectName` is returned, so an unborn repository or a locked `.git` simply produces the unversioned name.

---

## 15. `writeAndReloadSemanticTrackingSchematic()` (Path, LvcManifest, String, LvcSitePlacement, String)

```java
public static LitematicaSchematic writeAndReloadSemanticTrackingSchematic(Path repositoryDirectory, LvcManifest manifest,
                                                                       String siteId, LvcSitePlacement placementState,
                                                                       String overlayName) throws IOException
```

Convenience overload that forwards with `lootPreviewWorld = null`. Loot-table materialization is therefore skipped and container block entities keep their stored loot data.

---

## 16. `writeAndReloadSemanticTrackingSchematic()` (Path, LvcManifest, String, LvcSitePlacement, String, ServerLevel)

```java
public static LitematicaSchematic writeAndReloadSemanticTrackingSchematic(Path repositoryDirectory, LvcManifest manifest,
                                                                       String siteId, LvcSitePlacement placementState,
                                                                       String overlayName,
                                                                       @Nullable ServerLevel lootPreviewWorld) throws IOException
```

Calls `writeSemanticTrackingCacheFile` to build and persist a new cache file, then `removeTrackingOverlay` (which writes the `overlay_reload` marker and keeps the origin), then `reloadLitematicaSchematic` on the new file. A `null` reload result is converted to `IOException("Failed to reload LVC tracking schematic cache: <file>")`; otherwise the metadata name is set to `overlayName` and the schematic is returned. Because the old overlay is removed first, a failed reload throws with no overlay attached.

---

## 17. `isSemanticTrackingCacheCurrent()`

```java
public static boolean isSemanticTrackingCacheCurrent(Path repositoryDirectory) throws IOException
```

Evaluates a chain of independent conditions, all of which must hold: the descriptor exists, `currentSemanticTrackingCacheFile` returns a path that is a regular file, HEAD exists and equals `descriptor.commitId()`, the descriptor's revision is not `"parent"`, and `trackingOverlayDisplayNameForCommit(manifest.name(), head)` equals `descriptor.overlayName()`. It then compares modification times, requiring the cache file to be at least as new as `<repo>/lvc.json` and as new as `LvcSemanticRepository.hashIndexesLastModified`. Any false condition or a `null` HEAD returns `false`; I/O failures from HEAD, file timestamps, manifest reading, or hash-index scanning propagate as `IOException`.

---

## 18. `writeSemanticTrackingCacheFile()` (Path, LitematicaSchematic)

```java
public static Path writeSemanticTrackingCacheFile(Path repositoryDirectory, LitematicaSchematic schematic) throws IOException
```

Allocates a fresh path through `newSemanticTrackingCacheFile`, creates its parent directory, and calls `schematic.writeToFile(parent, fileName, false)`; a `false` return is turned into `IOException("Failed to write LVC tracking schematic cache: <file>")`. The third argument is the "ignore missing dimensions" flag passed as `false`, so the write fails rather than silently producing an incomplete file. On success the new path is returned; no descriptor is written here, that happens later in `trackOverlay`.

---

## 19. `writeSemanticTrackingCacheFile()` (Path, LvcManifest, String, LvcSitePlacement, String)

```java
public static Path writeSemanticTrackingCacheFile(Path repositoryDirectory, LvcManifest manifest,
                                               String siteId, LvcSitePlacement placementState,
                                               String overlayName) throws IOException
```

Convenience overload forwarding with `lootPreviewWorld = null`, so the built schematic contains the stored block-entity data without re-rolled loot tables.

---

## 20. `writeSemanticTrackingCacheFile()` (Path, LvcManifest, String, LvcSitePlacement, String, ServerLevel)

```java
public static Path writeSemanticTrackingCacheFile(Path repositoryDirectory, LvcManifest manifest,
                                               String siteId, LvcSitePlacement placementState,
                                               String overlayName,
                                               @Nullable ServerLevel lootPreviewWorld) throws IOException
```

Builds the working-tree schematic with `LvcSemanticSchematicBuilder.buildWorkingTreeSchematic`, stamps `overlayName` into its metadata, and delegates to the schematic-writing overload. The builder reads chunk objects referenced by the manifest, so missing or corrupt objects surface here as `IOException` before any file is created in the cache directory.

---

## 21. `resolveLootPreviewWorld()`

```java
@Nullable
public static ServerLevel resolveLootPreviewWorld(@Nullable ClientLevel clientLevel,
                                                      LvcSitePlacement placementState)
```

Guards on `Objects.requireNonNull(placementState)` and then returns `null` when there is no client level or when `LvcMinecraftWorldReader.dimensionId(clientLevel)` differs from `placementState.dimension()`. Otherwise it resolves `LvcWorldAccess.resolveSemanticCaptureWorld(clientLevel)` and returns it only if it is a `ServerLevel`; a client-only or proxy world therefore yields `null`, which keeps loot preview disabled instead of failing the build.

---

## 22. `reloadLitematicaSchematic()`

```java
public static LitematicaSchematic reloadLitematicaSchematic(Path structureFile)
```

Iterates a copy of `SchematicHolder.getInstance().getAllSchematics()` and removes every schematic whose `getFile()` equals `structureFile`, then returns `holder.getOrLoad(structureFile)`. The equality check is a raw `Path.equals` (the structure file is not normalized first), so callers must pass the same form Litematica stored. A `null` result means Litematica could not load the file; the method itself does not throw or log.

---

## 23. `addSemanticTrackingOverlay()` (Path, LitematicaSchematic, String, LvcSitePlacement, String, ClientLevel, ICompletionListener, boolean)

```java
public static LvcTrackingOverlay addSemanticTrackingOverlay(Path repositoryDirectory,
                                                                               LitematicaSchematic schematic,
                                                                               String siteId,
                                                                               LvcSitePlacement placementState,
                                                                               String overlayName,
                                                                               @Nullable ClientLevel clientLevel,
                                                                               @Nullable ICompletionListener completionListener,
                                                                               boolean startVerifier) throws IOException
```

Builds a `current` descriptor from HEAD and `schematic.getFile()`, using `placementState.dimension()` rather than the client level's dimension, and forwards to the private nine-argument overload. If HEAD is unborn or the schematic has no file, the descriptor is `null` and the overlay is tracked in memory only.

---

## 24. `addSemanticTrackingOverlayForRevision()`

```java
public static LvcTrackingOverlay addSemanticTrackingOverlayForRevision(
            Path repositoryDirectory,
            LitematicaSchematic schematic,
            String siteId,
            LvcSitePlacement placementState,
            String overlayName,
            @Nullable ClientLevel clientLevel,
            @Nullable ICompletionListener completionListener,
            boolean startVerifier,
            LvcTrackingOverlayRevision revision,
            String descriptorCommitId) throws IOException
```

Variant for historical overlays: the descriptor is constructed from the supplied `descriptorCommitId` and `revision` instead of HEAD, then the same private add path runs. Both identity arguments are mandatory (`Objects.requireNonNull`), while a `null` schematic file still produces a `null` descriptor and an in-memory-only registration.

---

## 25. `addSemanticTrackingOverlay()` (Path, LitematicaSchematic, String, LvcSitePlacement, String, ClientLevel, ICompletionListener, boolean, LvcTrackingOverlayDescriptor)

```java
private static LvcTrackingOverlay addSemanticTrackingOverlay(
            Path repositoryDirectory,
            LitematicaSchematic schematic,
            String siteId,
            LvcSitePlacement placementState,
            String overlayName,
            @Nullable ClientLevel clientLevel,
            @Nullable ICompletionListener completionListener,
            boolean startVerifier,
            @Nullable LvcTrackingOverlayDescriptor descriptor) throws IOException
```

The shared add implementation. It converts `placementState.origin()` with `LvcProjectPositions.blockPosFromList` (which throws `IllegalArgumentException` unless there are exactly three coordinates), creates the placement with `SchematicPlacement.createFor(schematic, origin, overlayName, true, true)`, and nulls the verifier world when the client level dimension differs. It then calls `addTrackingOverlay` and `trackOverlay` with the supplied descriptor. `siteId` is unused here because the descriptor was already built by the caller.

---

## 26. `semanticTrackingCachePath()`

```java
public static Path semanticTrackingCachePath(Path repositoryDirectory)
```

Returns `currentSemanticTrackingCacheFile` when it is non-`null`, otherwise `defaultSemanticTrackingCacheFile`. The fallback path is computed, not created, so callers that try to reload it (for example `LvcSemanticOverlayTask` in `LOAD_CACHE`) must handle a `null` schematic.

---

## 27. `isSemanticTrackingCachePath()`

```java
public static boolean isSemanticTrackingCachePath(@Nullable Path path)
```

Normalizes the candidate to an absolute path and inspects only its names: the file name must satisfy `isGeneratedTrackingCacheFileName`, the parent must be named `lvc-cache`, and the grandparent must be `.git`. A `null` path, a relative path that normalizes into that shape, or a directory all return `false` unless the names match; existence is never checked.

---

## 28. `isSemanticTrackingPlacement()`

```java
public static boolean isSemanticTrackingPlacement(@Nullable SchematicPlacement placement)
```

A one-line predicate over `placement.getSchematicFile()` using `isSemanticTrackingCachePath`. It is the cheap, state-free classification that render and verification mixins call every frame, so it intentionally does not consult `LvcTrackingOverlayRegistry`.

---

## 29. `trackingOverlayRevision()`

```java
public static LvcTrackingOverlayRevision trackingOverlayRevision(Path repositoryDirectory,
                                                                  SchematicPlacement placement)
```

Chooses the source descriptor: the live registry entry's descriptor when the entry wraps the exact `placement` instance, otherwise the persisted descriptor read from disk. It returns `PARENT` only when that descriptor is non-null, `matchesPlacement` accepts the placement (cache directory, name, and file path), and its revision string equals `LvcTrackingOverlayRevision.PARENT.serializedName()`; every other case returns `CURRENT`.

---

## 30. `findTrackingPlacement()`

```java
@Nullable
public static SchematicPlacement findTrackingPlacement(Path repositoryDirectory)
```

Wraps `findTrackingPlacementUnsafe` in a catch for `RuntimeException` and `LinkageError`: on success it caches the placement origin and returns the placement, on failure it removes the registry entry, logs, and returns `null`. The method therefore converts Litematica corruption into "no overlay" for all callers except `rememberCurrentTrackingOverlayOrigin`, which uses the unsafe variant directly.

---

## 31. `requireTrackingPlacement()`

```java
public static SchematicPlacement requireTrackingPlacement(Path repositoryDirectory) throws IOException
```

Calls `findTrackingPlacement` and, when the result is `null`, throws `LvcUserActionException(LvcUserActionException.Reason.MISSING_PLACEMENT, "Load the Gitmatica project placement before using this operation")`. The checked `IOException` belongs to the lookup; the missing-placement failure is unchecked and is rendered as a user action error by the GUI.

---

## 32. `requireSitePlacement()`

```java
public static LvcSitePlacement requireSitePlacement(Path repositoryDirectory, LvcManifest.Site site) throws IOException
```

Validates `site` with `Objects.requireNonNull`, requires the live placement through `requireTrackingPlacement`, and converts it with `sitePlacementFromPlacement`. If no overlay is loaded, the `MISSING_PLACEMENT` exception is thrown before the conversion.

---

## 33. `requireCurrentOrCachedSitePlacement()`

```java
public static LvcSitePlacement requireCurrentOrCachedSitePlacement(Path repositoryDirectory,
                                                                       LvcManifest.Site site) throws IOException
```

Prefers the live placement, falls back to `LvcTrackingOverlayRegistry.origin` (which survives overlay rebuilds), and throws `LvcUserActionException` with `MISSING_PLACEMENT` when neither exists. Unlike `resolveSitePlacementForTrackingOverlay`, it never creates a placement at the player, so callers such as `LvcRemoteServerApplyTask` and `LvcSemanticDiscardTask` fail rather than operate without an origin.

---

## 34. `seedTrackingOverlayOrigin()`

```java
public static void seedTrackingOverlayOrigin(Path repositoryDirectory, LvcSitePlacement placement)
```

Requires both arguments and stores `LvcProjectPositions.blockPosFromList(placement.origin())` in the registry origin map via `cacheTrackingOverlayOrigin`. It is used immediately after a project is initialized or a semantic site is created so the origin is available before the first overlay placement exists.

---

## 35. `resolveSitePlacementForTrackingOverlay()`

```java
public static LvcSitePlacement resolveSitePlacementForTrackingOverlay(Path repositoryDirectory,
                                                                          LvcManifest.Site site) throws IOException
```

Three-step resolution: return the live placement's origin, else the registry-cached origin, else create a placement at the player with `createSitePlacementAtCurrentPlayer` and store its origin in the registry. The last step is the only one that can throw, and it throws when no player is loaded; this is the fallback that lets a freshly cloned project appear at the player's feet.

---

## 36. `createSitePlacementAtCurrentPlayer()`

```java
public static LvcSitePlacement createSitePlacementAtCurrentPlayer(LvcManifest.Site site) throws IOException
```

Checks `Minecraft.getInstance().player` and throws `IOException("Open the Gitmatica project while a player is loaded to place it at the current position")` when it is `null`. Otherwise it builds `new LvcSitePlacement(currentPlacementDimension(site), blockPosToList(currentPlayerBlockPosForPlacement()))`, where the player position comes from Malilib's `PositionUtils.getEntityBlockPos`.

---

## 37. `trackingOverlayOrigin()`

```java
@Nullable
public static BlockPos trackingOverlayOrigin(Path repositoryDirectory)
```

Delegates to `findTrackingPlacement` and returns `placement.getOrigin()` or `null`. Because `findTrackingPlacement` refreshes the cached origin as a side effect, this getter is also the cheapest way to keep the registry origin in sync with Litematica.

---

## 38. `semanticTrackingOverlayColor()`

```java
@Nullable
public static Color4f semanticTrackingOverlayColor(OverlayType overlayType)
```

A switch over Litematica's block overlay type: `EXTRA` maps to green, `MISSING` to red, `WRONG_STATE` to yellow, and `WRONG_BLOCK`/`DIFF_BLOCK` to orange, all at `0.30f` alpha. `null` is returned for every other constant, which tells the render mixin to fall back to Litematica's configured color. The mapping treats the world as the changed side relative to the tracked schematic baseline.

---

## 39. `semanticTrackingMismatchColor()`

```java
public static Color4f semanticTrackingMismatchColor(MismatchType mismatchType)
```

Maps verifier mismatch types to the opaque marker colors (`1.0f` alpha) with the same green/red/yellow/orange scheme, and returns `mismatchType.getColor()` for anything else. It never returns `null`, so the overlay renderer can substitute it unconditionally for semantic placements.

---

## 40. `semanticTrackingRepositoryDirectory()`

```java
@Nullable
public static Path semanticTrackingRepositoryDirectory(@Nullable Path path)
```

Rejects any path that is not shaped like a tracking cache, then walks `path.getParent()` (`lvc-cache`), its parent (`.git`), and returns that parent normalized. A `null` or malformed path returns `null`; the method does no filesystem access, so it also works for cache files that have been deleted.

---

## 41. `hasTrackedGitChanges()`

```java
private static boolean hasTrackedGitChanges(Path repositoryDirectory)
```

Calls `LvcGitBranchOps.hasUncommittedChanges` and returns its result. Any `Exception` is caught, logged with `LvcDiagnostics.debug`, and reported as `true`, implementing a fail-closed policy: if Gitmatica cannot prove the working tree is clean, the cached overlay is not reused.

---

## 42. `focusTrackingOverlay()` (Path)

```java
public static boolean focusTrackingOverlay(Path repositoryDirectory)
```

Looks up the registry entry; when there is none it returns `false`. It then verifies that Litematica's placement manager still contains `overlay.placement()`; if not, the entry is dropped and `false` is returned. Only a still-registered placement is passed to `focusTrackingOverlayInternal`, and `true` is returned.

---

## 43. `updateTrackingOverlayOrigin()`

```java
public static boolean updateTrackingOverlayOrigin(Path repositoryDirectory, BlockPos origin)
```

Guards both arguments with `Objects.requireNonNull` and delegates to `updateTrackingOverlayOriginUnsafe`. `RuntimeException` or `LinkageError` from Litematica is caught, the registry entry is dropped, and `false` is returned; `LvcSemanticProjectEditor.updatePlacementOrigin` converts that `false` into a `MISSING_PLACEMENT` user error.

---

## 44. `updateTrackingOverlayOriginUnsafe()`

```java
private static boolean updateTrackingOverlayOriginUnsafe(Path repositoryDirectory, BlockPos origin)
```

If the registry overlay is missing or its placement is no longer registered, it removes the entry, finds a replacement with `findTrackingPlacementByRepository`, and re-tracks it with a descriptor from `descriptorForExistingPlacement`; if no placement exists it logs and returns `false`. Otherwise it compares the current origin, calls `placement.setOrigin(origin, InfoUtils.INFO_MESSAGE_CONSUMER)` only when they differ, and treats `placement.getOrigin().equals(origin)` as success, re-tracking with a fresh descriptor when successful. The method returns that verified result, not the mere absence of an exception; every branch logs.

---

## 45. `focusTrackingOverlay()` (Path, SchematicPlacement)

```java
public static boolean focusTrackingOverlay(Path repositoryDirectory, SchematicPlacement placement)
```

Validates in order: the placement manager contains `placement`; `semanticTrackingRepositoryDirectory(placement.getSchematicFile())` is non-null and its key equals the repository key. A failure logs and returns `false`. If the registry does not wrap that exact instance, it wraps and tracks the placement first, then focuses it and returns `true`.

---

## 46. `trackOverlay()`

```java
private static void trackOverlay(Path repositoryDirectory, LvcTrackingOverlay overlay,
                                     @Nullable LvcTrackingOverlayDescriptor descriptor)
```

Registers the overlay in two places: the origin cache (always) and the entry map (with the descriptor). When a descriptor is present it computes `protectedSemanticTrackingCacheFiles` for the placement's schematic file, writes the descriptor through `writeOverlayDescriptor`, and only on `true` removes other tracking overlays of the repository and prunes unprotected generated cache files. A failed descriptor write therefore leaves the previous cleanup state untouched and only logs inside the descriptor store.

---

## 47. `cacheTrackingOverlayOrigin()`

```java
private static void cacheTrackingOverlayOrigin(Path repositoryDirectory, BlockPos origin)
```

Stores the origin in `LvcTrackingOverlayRegistry.putOrigin`, which keys by the normalized repository path and calls `origin.immutable()` before storing. No validation or logging is performed here.

---

## 48. `rememberCurrentTrackingOverlayOrigin()`

```java
private static void rememberCurrentTrackingOverlayOrigin(Path repositoryDirectory)
```

Best-effort variant used during teardown: it calls `findTrackingPlacementUnsafe` and caches the placement origin if one is found. `RuntimeException`/`LinkageError` is logged and ignored, and a `null` placement is a silent no-op, so removal always proceeds.

---

## 49. `trackingOverlayKey()`

```java
private static Path trackingOverlayKey(Path repositoryDirectory)
```

Returns `LvcTrackingOverlayRegistry.key(repositoryDirectory)`, i.e. `repositoryDirectory.toAbsolutePath().normalize()`. Every registry access and every cross-repository comparison in this class goes through this single normalization rule, which is also why `pathsEqual` assumes an already-normalized expected side.

---

## 50. `removeSemanticTrackingCacheOverlay()`

```java
private static void removeSemanticTrackingCacheOverlay(Path repositoryDirectory)
```

Removes all placements first, iterating a copy of `getAllSchematicsPlacements()` and calling `purgeSchematicWorldEntitiesForTrackingPlacement` plus `removeSchematicPlacement(placement, true)` for each placement whose schematic file belongs to this repository. It then iterates a copy of `SchematicHolder.getAllSchematics()` and removes matching held schematics. Exceptions are not caught here; the caller `removeTrackingOverlay(Path, boolean)` wraps the call in its own `RuntimeException`/`LinkageError` guard.

---

## 51. `removeOtherSemanticTrackingCacheOverlays()`

```java
private static void removeOtherSemanticTrackingCacheOverlays(Path repositoryDirectory, SchematicPlacement keepPlacement)
```

Post-add cleanup: removes every repository tracking placement except `keepPlacement`, and every held schematic except `keepPlacement.getSchematic()`, using identity comparison (`!=`) so an equal-but-different object is still removed. Entities are purged before each placement removal, and the whole body is guarded by a `RuntimeException`/`LinkageError` catch that logs and returns, so a stale entry cannot abort an otherwise successful add.

---

## 52. `purgeSchematicWorldEntitiesForTrackingPlacement()`

```java
private static void purgeSchematicWorldEntitiesForTrackingPlacement(Path repositoryDirectory, SchematicPlacement placement)
```

The most defensive method in the class. It returns early when there is no schematic world, when `SCHEMATIC_ENTITY_LOOKUP_REMOVE_BY_UUID` is `null`, when the world's entity store is not a `SchematicEntityLookup`, or when the placement has neither touched chunks nor sub-region bounds. It records `getRegularEntityCount()`, unloads entities per touched chunk, collects UUIDs of remaining entities whose bounding box intersects any sub-region bound, and invokes the reflected `remove(UUID, WorldSchematic)` for each, counting successes. When the regular entity count dropped, it clears and invalidates `LitematicaRenderer`'s world render states so the change is visible. Reflection, runtime, and linkage failures are all logged and swallowed, which can leave a few entities for Litematica itself to clean up later.

---

## 53. `trackingPlacementEntityBounds()`

```java
private static List<AABB> trackingPlacementEntityBounds(SchematicPlacement placement)
```

Iterates `placement.getSubRegionBoxes(RequiredEnabled.ANY).values()` and adds `PositionUtils.createEnclosingAABB(pos1, pos2)` for every `Box` whose two corners are non-null. The result is a mutable list; boxes with a missing corner are skipped rather than approximated.

---

## 54. `isWithinAnyBounds()`

```java
private static boolean isWithinAnyBounds(AABB entityBounds, List<AABB> bounds)
```

Linear scan that returns `true` on the first `bound.intersects(entityBounds)`. Intersection rather than containment is intentional: an entity straddling a region boundary is still scheduled for removal.

---

## 55. `resolveSchematicEntityLookupRemoveByUuid()`

```java
@Nullable
private static Method resolveSchematicEntityLookupRemoveByUuid()
```

Resolves `SchematicEntityLookup.class.getDeclaredMethod("remove", UUID.class, WorldSchematic.class)` and calls `setAccessible(true)` so the private method can be invoked later. Any `ReflectiveOperationException`, `RuntimeException`, or `LinkageError` is logged and converted to `null`. Because the result is stored in a static final field, the failure is sticky for the rest of the session and every purge silently degrades to chunk unloading.

---

## 56. `isTrackingCacheForRepository()`

```java
private static boolean isTrackingCacheForRepository(Path repositoryDirectory, @Nullable Path cacheFile)
```

Derives the repository that owns `cacheFile` with `semanticTrackingRepositoryDirectory` and compares the two normalized keys; a `null` file or a file outside the cache shape returns `false`. This predicate is the ownership test used by teardown, pruning protection, origin moves, and placement scans.

---

## 57. `pathsEqual()`

```java
private static boolean pathsEqual(Path expected, @Nullable Path actual)
```

Compares `expected` directly with `actual.toAbsolutePath().normalize()`; a `null` actual is never equal. The asymmetry is deliberate: every caller passes an already-normalized expected path (a descriptor-derived path or a registry key), and normalizing only the Litematica-supplied side keeps the comparisons cheap.

---

## 58. `findTrackingPlacementUnsafe()`

```java
@Nullable
private static SchematicPlacement findTrackingPlacementUnsafe(Path repositoryDirectory)
```

Returns the registry overlay's placement when Litematica still lists it; otherwise it removes the stale registry entry and delegates to `findTrackingPlacementByRepository`. It performs no exception handling, so callers choose between `findTrackingPlacement`'s swallow-and-log behavior and `rememberCurrentTrackingOverlayOrigin`'s narrower catch.

---

## 59. `findTrackingPlacementByCacheFile()`

```java
@Nullable
private static SchematicPlacement findTrackingPlacementByCacheFile(Path cacheFile)
```

Scans all placements and returns the first whose schematic file `pathsEqual` the given cache file. It does not require the `lvc-cache` shape; any placement pointing at the exact file matches.

---

## 60. `findTrackingPlacementByRepository()`

```java
@Nullable
private static SchematicPlacement findTrackingPlacementByRepository(Path repositoryDirectory)
```

Scans all placements and returns the first whose schematic file is a tracking cache of this repository, according to `isTrackingCacheForRepository`. The first match wins; duplicate placements for the same repository are cleaned up later by `removeOtherSemanticTrackingCacheOverlays`.

---

## 61. `findMatchingTrackingPlacement()`

```java
@Nullable
private static SchematicPlacement findMatchingTrackingPlacement(Path cacheFile, String expectedName)
```

Scans all placements and returns the first accepted by `isMatchingTrackingPlacement`. It is used both for reuse checks and for verifier refresh, so it requires the exact name, the exact file, and live registration.

---

## 62. `isMatchingTrackingPlacement()`

```java
private static boolean isMatchingTrackingPlacement(SchematicPlacement placement, Path cacheFile,
                                                       String expectedName)
```

Conjunction of `expectedName.equals(placement.getName())`, `pathsEqual(cacheFile, placement.getSchematicFile())`, and membership in `getAllSchematicsPlacements()`. The registration check matters because a placement removed from the manager but still referenced by the registry must not be reused or focused.

---

## 63. `wrapExistingPlacement()`

```java
private static LvcTrackingOverlay wrapExistingPlacement(SchematicPlacement placement)
```

Reads `placement.hasVerifier()` and `placement.getSchematicVerifier()`, then sets `verifierStarted` when a verifier existed and is active, paused, or finished. When the placement has no verifier, the record reports `verifierStarted = false`, which prevents `attachCompletionListener` from wiring a listener to a verifier that was never started.

---

## 64. `attachCompletionListener()`

```java
private static void attachCompletionListener(LvcTrackingOverlay overlay,
                                                 @Nullable ICompletionListener completionListener)
```

No-op unless the listener is non-null, `overlay.verifierStarted()` is `true`, and the verifier is not finished. In that case it calls `overlay.verifier().setCompletionListener(completionListener)`. The overlay record is immutable; only the verifier object is mutated.

---

## 65. `focusTrackingOverlayInternal()`

```java
private static void focusTrackingOverlayInternal(Path repositoryDirectory, SchematicPlacement placement)
```

Compares the manager's selected placement with `placement` and, when they differ, calls `setSelectedSchematicPlacement` and logs. It deliberately does not verify registration or repository ownership; that validation belongs to the public focus methods.

---

## 66. `activeEntryIfCurrent()`

```java
@Nullable
private static LvcTrackingOverlayEntry activeEntryIfCurrent(Path repositoryDirectory, OverlayTarget target) throws IOException
```

Returns the registry entry when `entryMatchesTarget` accepts it. Otherwise it removes the entry and returns `null`, ensuring a stale in-memory overlay cannot satisfy a verifier refresh after a checkout changed HEAD or the cache file.

---

## 67. `persistedEntryIfCurrent()`

```java
@Nullable
private static LvcTrackingOverlayEntry persistedEntryIfCurrent(Path repositoryDirectory, OverlayTarget target) throws IOException
```

Fallback for the no-live-entry case. It requires `target.cacheFile()` to be a regular file, finds a matching registered placement, and reads the persisted descriptor: a non-null descriptor must match the target, while a missing descriptor requires `isSemanticTrackingCacheCurrent` to still hold. On success it returns an entry wrapping the existing placement and either the stored or the target descriptor.

---

## 68. `entryMatchesTarget()`

```java
private static boolean entryMatchesTarget(LvcTrackingOverlayEntry entry, OverlayTarget target) throws IOException
```

First checks `isMatchingTrackingPlacement` for the entry's placement against the target's cache file and name. It then accepts the entry's own descriptor through `descriptorMatchesTarget`, or, when the entry has no descriptor, falls back to `isSemanticTrackingCacheCurrent(target.repositoryDirectory())`. The fallback exists because overlays added without HEAD are tracked in memory only.

---

## 69. `restartVerifier()`

```java
private static LvcTrackingOverlay restartVerifier(Path repositoryDirectory,
                                                                     LvcTrackingOverlay overlay,
                                                                     OverlayTarget target,
                                                                     @Nullable ClientLevel clientLevel,
                                                                     @Nullable ICompletionListener completionListener)
```

Focuses the placement, then starts verification through `GitmaticaVerifierStartGuard.runDirectly` only when a client level exists, a schematic world exists, and the level dimension equals `target.dimension()`. In that branch it reports `verifierStarted = true`; otherwise it calls `verifier.reset()` and logs that the overlay was reused without verification. The guard wrapper prevents Gitmatica's own verifier mixins from intercepting the start call and recursing.

---

## 70. `currentOverlayTarget()`

```java
@Nullable
private static OverlayTarget currentOverlayTarget(Path repositoryDirectory) throws IOException
```

Resolves HEAD, reads the manifest from that commit with `readCommitManifest`, derives the site id and commit-tagged name, and requires both a current cache file and a matching registered placement before constructing the target. The dimension comes from `currentPlacementDimension(site)`, so a player in another dimension produces a new target rather than reusing the old one. `null` is returned as soon as any of HEAD, cache file, or placement is missing; the repository directory is stored absolute and normalized.

---

## 71. `readCommitManifest()`

```java
private static LvcManifest readCommitManifest(Path repositoryDirectory, String commitId) throws IOException
```

Opens the repository with `Git.open`, creates a `RevWalk` over it, resolves `commitId` with `LvcGitTreeReader.resolveCommit`, and returns `LvcSemanticRepository.readCommitManifest(repository, commit)`. Both resources are closed by try-with-resources. An unknown commit or a missing `lvc.json` in the tree is reported as `IOException`; invalid JSON surfaces from `LvcManifestJsonCodec.decode` as its unchecked Gson or argument exception.

---

## 72. `trackingOverlayDisplayNameForCommit()`

```java
private static String trackingOverlayDisplayNameForCommit(String projectName, String commitId)
```

Returns `projectName + " @ " + shortCommitToken(commitId)`. The identical format is used when naming the placement, when validating a stored descriptor, and when deriving the expected name for reuse, which is why the method exists instead of repeating the concatenation.

---

## 73. `currentPlayerBlockPosForPlacement()`

```java
private static BlockPos currentPlayerBlockPosForPlacement() throws IOException
```

Fails with `IOException` when `Minecraft.getInstance().player` is `null`; otherwise returns Malilib's `PositionUtils.getEntityBlockPos(player)`. The checked exception is what makes `createSitePlacementAtCurrentPlayer` and the final fallback of `resolveSitePlacementForTrackingOverlay` fail cleanly when the GUI is open without a world.

---

## 74. `currentOverlayDescriptor()`

```java
@Nullable
private static LvcTrackingOverlayDescriptor currentOverlayDescriptor(Path repositoryDirectory, String siteId,
                                                             String dimension,
                                                             @Nullable Path cacheFile,
                                                             String overlayName) throws IOException
```

Resolves HEAD and returns `null` when there is no HEAD or no cache file. Otherwise it delegates to `overlayDescriptor` with `LvcTrackingOverlayRevision.CURRENT`. The `IOException` comes from `LvcRepository.resolveHead`; no other I/O is performed.

---

## 75. `overlayDescriptor()`

```java
@Nullable
private static LvcTrackingOverlayDescriptor overlayDescriptor(String commitId, String siteId, String dimension,
                                                       @Nullable Path cacheFile, String overlayName,
                                                       LvcTrackingOverlayRevision revision)
```

Builds `new LvcTrackingOverlayDescriptor(...)`, storing the cache file as `cacheFile.toAbsolutePath().normalize().toString()` and the revision as `revision.serializedName()`. A `null` cache file short-circuits to `null`; the revision argument is dereferenced as-is, so callers must not pass `null`.

---

## 76. `descriptorForExistingPlacement()`

```java
@Nullable
private static LvcTrackingOverlayDescriptor descriptorForExistingPlacement(Path repositoryDirectory, SchematicPlacement placement)
```

Tries the persisted descriptor first and returns it when `matchesPlacement` accepts the placement. Otherwise it builds `currentOverlayTarget` and returns its descriptor when the placement matches that target's cache file and name. Any exception during the attempt is logged and converted to `null`, meaning the adopted overlay is tracked in memory only and no descriptor is (re)written.

---

## 77. `writeOverlayDescriptor()`

```java
private static boolean writeOverlayDescriptor(Path repositoryDirectory, LvcTrackingOverlayDescriptor descriptor)
```

Returns `LvcTrackingOverlayDescriptorStore.write(repositoryDirectory, descriptor)`, which serializes the record as pretty-printed JSON to `.git/lvc-cache/tracking-overlay.json` through `LvcAtomicFiles`. The store catches `IOException`, logs it, and returns `false`; this method does not retry.

---

## 78. `readOverlayDescriptor()`

```java
@Nullable
private static LvcTrackingOverlayDescriptor readOverlayDescriptor(Path repositoryDirectory)
```

Returns `LvcTrackingOverlayDescriptorStore.read`, which returns `null` when the file is missing and also when parsing fails (the store logs and swallows `IOException`/`JsonParseException`/`IllegalArgumentException`/`NullPointerException`). Callers treat `null` as "no descriptor" and validate everything else themselves.

---

## 79. `currentSemanticTrackingCacheFile()`

```java
@Nullable
private static Path currentSemanticTrackingCacheFile(Path repositoryDirectory)
```

Reads the descriptor and rejects a missing descriptor or a `null` `cacheFile` component. It converts the stored string with `Path.of`, normalizes it, and returns it only when `isTrackingCacheForRepository` and `isCurrentTrackingCacheFileName` both hold, tying the file to this repository and to the current HEAD token. A corrupt-but-parseable descriptor whose path string is invalid can throw unchecked `InvalidPathException`.

---

## 80. `newSemanticTrackingCacheFile()`

```java
private static Path newSemanticTrackingCacheFile(Path repositoryDirectory)
```

Builds `semanticTrackingCacheDirectory(repositoryDirectory).resolve("tracking-overlay-" + cacheFileToken(repositoryDirectory) + "-" + UUID.randomUUID() + LitematicaSchematic.FILE_EXTENSION)` and normalizes it. The random UUID is what makes concurrent or repeated writes produce distinct files; the file itself is not created here.

---

## 81. `defaultSemanticTrackingCacheFile()`

```java
private static Path defaultSemanticTrackingCacheFile(Path repositoryDirectory)
```

Returns the canonical `tracking-overlay.litematic` path under the cache directory. The name satisfies `isGeneratedTrackingCacheFileName`, but not `isCurrentTrackingCacheFileName`, so it is suitable as a fallback for reload attempts and pruning, not as a current-cache identity.

---

## 82. `semanticTrackingCacheDirectory()`

```java
private static Path semanticTrackingCacheDirectory(Path repositoryDirectory)
```

Returns `repositoryDirectory.toAbsolutePath().normalize().resolve(".git").resolve("lvc-cache").normalize()`. It mirrors the descriptor store's own path computation, keeping the schematic cache and `tracking-overlay.json` in the same directory.

---

## 83. `cacheFileToken()`

```java
private static String cacheFileToken(Path repositoryDirectory)
```

Resolves HEAD and returns `shortCommitToken(head.getName())` when a HEAD exists. Any exception is swallowed, and the literal `"unborn"` is returned for an unborn repository or an unreadable `.git`, so cache file naming still works before the first commit.

---

## 84. `isCurrentTrackingCacheFileName()`

```java
private static boolean isCurrentTrackingCacheFileName(Path repositoryDirectory, Path cacheFile)
```

Checks that the bare file name starts with `"tracking-overlay-" + cacheFileToken(repositoryDirectory) + "-"` and ends with `LitematicaSchematic.FILE_EXTENSION`. The canonical unversioned name, files from other commits, and unrelated files all fail, which is what prevents a stale cache from being used after a checkout.

---

## 85. `shortCommitToken()`

```java
private static String shortCommitToken(String commitId)
```

Returns `commitId.substring(0, Math.min(8, commitId.length()))`, so short or unusual ids do not throw. The same eight-character token appears in display names and cache file names.

---

## 86. `isGeneratedTrackingCacheFileName()`

```java
private static boolean isGeneratedTrackingCacheFileName(String fileName)
```

Accepts a file name ending in `.litematic` when it is exactly `tracking-overlay.litematic` or starts with `tracking-overlay-`. It is intentionally broader than the current-token check: pruning uses it to recognize every cache file Gitmatica ever generated, including stale ones from older commits.

---

## 87. `protectedSemanticTrackingCacheFiles()`

```java
private static List<Path> protectedSemanticTrackingCacheFiles(Path repositoryDirectory, @Nullable Path keepFile)
```

Collects the files pruning must preserve: the supplied `keepFile`, the descriptor's `cacheFilePath()`, every schematic file of a registered placement, and every file of a schematic held by `SchematicHolder`. Each candidate goes through `addProtectedCacheFile`, which filters by repository ownership and deduplicates. The method performs no exception handling of its own; Litematica failures here propagate out of `trackOverlay`.

---

## 88. `addProtectedCacheFile()`

```java
private static void addProtectedCacheFile(Path repositoryDirectory, List<Path> cacheFiles, @Nullable Path cacheFile)
```

Returns immediately for a `null` candidate or one that `isTrackingCacheForRepository` rejects. Otherwise it normalizes the path and appends it only when `containsPath` says it is not already present, keeping the protected list duplicate-free.

---

## 89. `pruneSemanticTrackingCacheFiles()`

```java
private static void pruneSemanticTrackingCacheFiles(Path repositoryDirectory, List<Path> protectedCacheFiles)
```

Returns when the cache directory does not exist; otherwise it opens a `DirectoryStream`, skips files whose name is not a generated cache name or that are protected, and calls `Files.deleteIfExists` for the rest. Any `IOException` from opening, iterating, or deleting is caught once around the whole loop and logged, so a locked file aborts the remaining pruning but never the overlay add.

---

## 90. `containsPath()`

```java
private static boolean containsPath(List<Path> paths, Path path)
```

Linear search over `paths` using `pathsEqual(candidate, path)`. Because `pathsEqual` normalizes only its second argument, callers are expected to pass already-normalized candidates and a normalized probe.

---

## 91. `sitePlacementFromPlacement()`

```java
private static LvcSitePlacement sitePlacementFromPlacement(LvcManifest.Site site, SchematicPlacement placement)
```

Forwards to `sitePlacementFromOrigin(site, placement.getOrigin())`. It exists so callers do not have to repeat the origin extraction at the three sites that convert a live placement.

---

## 92. `sitePlacementFromOrigin()`

```java
private static LvcSitePlacement sitePlacementFromOrigin(LvcManifest.Site site, BlockPos origin)
```

Constructs `new LvcSitePlacement(currentPlacementDimension(site), blockPosToList(origin))`. The resulting record validates that the dimension is non-blank and the origin has exactly three coordinates, so callers get an `IllegalArgumentException` for malformed data rather than a silently broken placement.

---

## 93. `currentPlacementDimension()`

```java
private static String currentPlacementDimension(LvcManifest.Site site)
```

Returns the dimension id of the currently loaded `ClientLevel` when one exists, otherwise `site.dimension()`. The client level check is null-safe even though `Minecraft.getInstance()` is effectively always available; this lets the same code run during GUI screens where no level is loaded.

---

## 94. `blockPosToList()`

```java
private static List<Integer> blockPosToList(BlockPos pos)
```

Returns `List.of(pos.getX(), pos.getY(), pos.getZ())`, the immutable three-coordinate form consumed by `LvcSitePlacement` and `LvcProjectPositions.blockPosFromList`.

---

## 95. `addTrackingOverlay()`

```java
private static LvcTrackingOverlay addTrackingOverlay(Path repositoryDirectory,
                                                                        SchematicPlacement placement,
                                                                        @Nullable ClientLevel clientLevel,
                                                                        @Nullable ICompletionListener completionListener,
                                                                        boolean startVerifier)
```

Registers the placement with `DataManager.getSchematicPlacementManager().addSchematicPlacement(placement, false)`, focuses it, and obtains its verifier and the schematic world. It starts verification only when `startVerifier` is set and both a client level and a schematic world exist, wrapped in `GitmaticaVerifierStartGuard.runDirectly`; the resulting record carries `verifierStarted` accordingly and the method logs the placement name, flags, and color palette. No exception is converted here: Litematica failures propagate to the public add methods as `RuntimeException`.

---

## 96. `OverlayTarget` (record)

```java
private record OverlayTarget(Path repositoryDirectory, String commitId, String siteId, String dimension,
                                 Path cacheFile, String overlayName, LvcTrackingOverlayDescriptor descriptor)
```

Nested immutable snapshot produced only by `currentOverlayTarget`. It carries everything the verifier-refresh flow needs to decide whether a registry entry or persisted placement still describes the same overlay: the normalized repository, the HEAD commit id, the default site id, the placement dimension, the current commit-tagged cache file, the expected display name, and the descriptor built from them. No constructor validation or extra methods are declared; the record relies on the values prepared by its factory.

---

## 97. `descriptorMatchesTarget()`

```java
private static boolean descriptorMatchesTarget(LvcTrackingOverlayDescriptor descriptor, OverlayTarget target)
```

Calls `descriptor.matches(target.commitId(), target.siteId(), target.dimension(), target.cacheFile(), target.overlayName())`. That comparison uses `Objects.equals` for the four strings and normalizes the cache paths on both sides, so a descriptor recorded through a different relative path still matches its absolute target.
