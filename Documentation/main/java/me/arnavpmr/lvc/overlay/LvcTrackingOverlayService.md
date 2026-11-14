# LvcTrackingOverlayService

> **Software Detailed Documentation:** [LvcTrackingOverlayService_SDD.md](./LvcTrackingOverlayService_SDD.md)  
> **Source File:** [LvcTrackingOverlayService.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayService.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcTrackingOverlayService (Constructor)](#lvctrackingoverlayservice-constructor)
- [loadTrackingOverlay (Path, String, ClientLevel, ICompletionListener)](#loadtrackingoverlay-path-string-clientlevel-icompletionlistener)
- [loadTrackingOverlay (Path, String, ClientLevel, ICompletionListener, boolean)](#loadtrackingoverlay-path-string-clientlevel-icompletionlistener-boolean)
- [removeTrackingOverlay (Path)](#removetrackingoverlay-path)
- [closeTrackingOverlay](#closetrackingoverlay)
- [removeTrackingOverlay (Path, boolean)](#removetrackingoverlay-path-boolean)
- [getReusableSemanticTrackingOverlay](#getreusablesemantictrackingoverlay)
- [isCurrentTrackingOverlayLoaded](#iscurrenttrackingoverlayloaded)
- [refreshVerifierIfCurrent](#refreshverifierifcurrent)
- [trackingOverlayDisplayName](#trackingoverlaydisplayname)
- [writeAndReloadSemanticTrackingSchematic (Path, LvcManifest, String, LvcSitePlacement, String)](#writeandreloadsemantictrackingschematic-path-lvcmanifest-string-lvcsiteplacement-string)
- [writeAndReloadSemanticTrackingSchematic (Path, LvcManifest, String, LvcSitePlacement, String, ServerLevel)](#writeandreloadsemantictrackingschematic-path-lvcmanifest-string-lvcsiteplacement-string-serverlevel)
- [isSemanticTrackingCacheCurrent](#issemantictrackingcachecurrent)
- [writeSemanticTrackingCacheFile (Path, LitematicaSchematic)](#writesemantictrackingcachefile-path-litematicaschematic)
- [writeSemanticTrackingCacheFile (Path, LvcManifest, String, LvcSitePlacement, String)](#writesemantictrackingcachefile-path-lvcmanifest-string-lvcsiteplacement-string)
- [writeSemanticTrackingCacheFile (Path, LvcManifest, String, LvcSitePlacement, String, ServerLevel)](#writesemantictrackingcachefile-path-lvcmanifest-string-lvcsiteplacement-string-serverlevel)
- [resolveLootPreviewWorld](#resolvelootpreviewworld)
- [reloadLitematicaSchematic](#reloadlitematicaschematic)
- [addSemanticTrackingOverlay (Path, LitematicaSchematic, String, LvcSitePlacement, String, ClientLevel, ICompletionListener, boolean)](#addsemantictrackingoverlay-path-litematicaschematic-string-lvcsiteplacement-string-clientlevel-icompletionlistener-boolean)
- [addSemanticTrackingOverlayForRevision](#addsemantictrackingoverlayforrevision)
- [addSemanticTrackingOverlay (Path, LitematicaSchematic, String, LvcSitePlacement, String, ClientLevel, ICompletionListener, boolean, LvcTrackingOverlayDescriptor)](#addsemantictrackingoverlay-path-litematicaschematic-string-lvcsiteplacement-string-clientlevel-icompletionlistener-boolean-lvctrackingoverlaydescriptor)
- [semanticTrackingCachePath](#semantictrackingcachepath)
- [isSemanticTrackingCachePath](#issemantictrackingcachepath)
- [isSemanticTrackingPlacement](#issemantictrackingplacement)
- [trackingOverlayRevision](#trackingoverlayrevision)
- [findTrackingPlacement](#findtrackingplacement)
- [requireTrackingPlacement](#requiretrackingplacement)
- [requireSitePlacement](#requiresiteplacement)
- [requireCurrentOrCachedSitePlacement](#requirecurrentorcachedsiteplacement)
- [seedTrackingOverlayOrigin](#seedtrackingoverlayorigin)
- [resolveSitePlacementForTrackingOverlay](#resolvesiteplacementfortrackingoverlay)
- [createSitePlacementAtCurrentPlayer](#createsiteplacementatcurrentplayer)
- [trackingOverlayOrigin](#trackingoverlayorigin)
- [semanticTrackingOverlayColor](#semantictrackingoverlaycolor)
- [semanticTrackingMismatchColor](#semantictrackingmismatchcolor)
- [semanticTrackingRepositoryDirectory](#semantictrackingrepositorydirectory)
- [hasTrackedGitChanges](#hastrackedgitchanges)
- [focusTrackingOverlay (Path)](#focustrackingoverlay-path)
- [updateTrackingOverlayOrigin](#updatetrackingoverlayorigin)
- [updateTrackingOverlayOriginUnsafe](#updatetrackingoverlayoriginunsafe)
- [focusTrackingOverlay (Path, SchematicPlacement)](#focustrackingoverlay-path-schematicplacement)
- [trackOverlay](#trackoverlay)
- [cacheTrackingOverlayOrigin](#cachetrackingoverlayorigin)
- [rememberCurrentTrackingOverlayOrigin](#remembercurrenttrackingoverlayorigin)
- [trackingOverlayKey](#trackingoverlaykey)
- [removeSemanticTrackingCacheOverlay](#removesemantictrackingcacheoverlay)
- [removeOtherSemanticTrackingCacheOverlays](#removeothersemantictrackingcacheoverlays)
- [purgeSchematicWorldEntitiesForTrackingPlacement](#purgeschematicworldentitiesfortrackingplacement)
- [trackingPlacementEntityBounds](#trackingplacemententitybounds)
- [isWithinAnyBounds](#iswithinanybounds)
- [resolveSchematicEntityLookupRemoveByUuid](#resolveschematicentitylookupremovebyuuid)
- [isTrackingCacheForRepository](#istrackingcacheforrepository)
- [pathsEqual](#pathsequal)
- [findTrackingPlacementUnsafe](#findtrackingplacementunsafe)
- [findTrackingPlacementByCacheFile](#findtrackingplacementbycachefile)
- [findTrackingPlacementByRepository](#findtrackingplacementbyrepository)
- [findMatchingTrackingPlacement](#findmatchingtrackingplacement)
- [isMatchingTrackingPlacement](#ismatchingtrackingplacement)
- [wrapExistingPlacement](#wrapexistingplacement)
- [attachCompletionListener](#attachcompletionlistener)
- [focusTrackingOverlayInternal](#focustrackingoverlayinternal)
- [activeEntryIfCurrent](#activeentryifcurrent)
- [persistedEntryIfCurrent](#persistedentryifcurrent)
- [entryMatchesTarget](#entrymatchestarget)
- [restartVerifier](#restartverifier)
- [currentOverlayTarget](#currentoverlaytarget)
- [readCommitManifest](#readcommitmanifest)
- [trackingOverlayDisplayNameForCommit](#trackingoverlaydisplaynameforcommit)
- [currentPlayerBlockPosForPlacement](#currentplayerblockposforplacement)
- [currentOverlayDescriptor](#currentoverlaydescriptor)
- [overlayDescriptor](#overlaydescriptor)
- [descriptorForExistingPlacement](#descriptorforexistingplacement)
- [writeOverlayDescriptor](#writeoverlaydescriptor)
- [readOverlayDescriptor](#readoverlaydescriptor)
- [currentSemanticTrackingCacheFile](#currentsemantictrackingcachefile)
- [newSemanticTrackingCacheFile](#newsemantictrackingcachefile)
- [defaultSemanticTrackingCacheFile](#defaultsemantictrackingcachefile)
- [semanticTrackingCacheDirectory](#semantictrackingcachedirectory)
- [cacheFileToken](#cachefiletoken)
- [isCurrentTrackingCacheFileName](#iscurrenttrackingcachefilename)
- [shortCommitToken](#shortcommittoken)
- [isGeneratedTrackingCacheFileName](#isgeneratedtrackingcachefilename)
- [protectedSemanticTrackingCacheFiles](#protectedsemantictrackingcachefiles)
- [addProtectedCacheFile](#addprotectedcachefile)
- [pruneSemanticTrackingCacheFiles](#prunesemantictrackingcachefiles)
- [containsPath](#containspath)
- [sitePlacementFromPlacement](#siteplacementfromplacement)
- [sitePlacementFromOrigin](#siteplacementfromorigin)
- [currentPlacementDimension](#currentplacementdimension)
- [blockPosToList](#blockpostolist)
- [addTrackingOverlay](#addtrackingoverlay)
- [OverlayTarget (record)](#overlaytarget-record)
- [descriptorMatchesTarget](#descriptormatchestarget)
- [See Also](#see-also)


## Usage

`LvcTrackingOverlayService` owns the client-side lifecycle of the one Litematica schematic placement through which Gitmatica renders a repository's tracked version in the world. It builds the semantic working-tree schematic with `LvcSemanticSchematicBuilder`, writes it to a commit-tagged cache file under `<repo>/.git/lvc-cache/`, reloads that file through `SchematicHolder`, registers the resulting `SchematicPlacement` with `DataManager.getSchematicPlacementManager()`, optionally starts its `SchematicVerifier`, and records the commit/site/dimension/cache identity in `tracking-overlay.json` so a later session can reuse the overlay instead of rebuilding it. `LvcSemanticOverlayTask` drives the build/attach phases, `GuiLvcProjectController` and `LvcSchematicPlacementRowActions` drive reuse, focus and teardown, and the render, verifier, and hotkey mixins call the static classification and color helpers.

Everything is static and must run on the client thread: the service mutates Litematica's global placement manager and schematic holder, reads the running `ClientLevel`, and starts `SchematicVerifier` work. `repositoryDirectory` must identify an existing LVC repository with a readable `lvc.json`; methods that need an already-loaded placement either return `null` or throw `LvcUserActionException` with `LvcUserActionException.Reason.MISSING_PLACEMENT` when none is registered, and JGit/file failures surface as `IOException`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayService.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `TRACKING_OVERLAY_CACHE_DIRECTORY` (`String`)  -  `LvcTrackingOverlayDescriptorStore.CACHE_DIRECTORY`, i.e. `"lvc-cache"`; the directory under `.git` that holds overlay cache schematics and the descriptor.
- `TRACKING_OVERLAY_CACHE_FILE_STEM` (`String`)  -  `"tracking-overlay"`; stem of the canonical (non-commit-tagged) cache file name.
- `TRACKING_OVERLAY_CACHE_FILE_PREFIX` (`String`)  -  `"tracking-overlay-"`; prefix of every generated commit-tagged cache file.
- `TRACKING_OVERLAY_COMMIT_TOKEN_LENGTH` (`int`)  -  `8`; number of leading commit-id characters used in cache file names and display names.
- `CHANGE_OVERLAY_ADDED` (`Color4f`)  -  `Color4f.fromColor(0x33CC33, 0.30f)`; translucent green block overlay for `OverlayType.EXTRA` (world blocks the tracked schematic does not have).
- `CHANGE_OVERLAY_REMOVED` (`Color4f`)  -  `Color4f.fromColor(0xFF3333, 0.30f)`; translucent red for `OverlayType.MISSING`.
- `CHANGE_OVERLAY_STATE` (`Color4f`)  -  `Color4f.fromColor(0xFAF000, 0.30f)`; translucent yellow for `OverlayType.WRONG_STATE`.
- `CHANGE_OVERLAY_WRONG_BLOCK` (`Color4f`)  -  `Color4f.fromColor(0xFF9010, 0.30f)`; translucent orange for `OverlayType.WRONG_BLOCK` and `OverlayType.DIFF_BLOCK`.
- `CHANGE_MARKER_ADDED` (`Color4f`)  -  `Color4f.fromColor(0x33CC33, 1.0f)`; opaque green marker color for `MismatchType.EXTRA`.
- `CHANGE_MARKER_REMOVED` (`Color4f`)  -  `Color4f.fromColor(0xFF3333, 1.0f)`; opaque red marker color for `MismatchType.MISSING`.
- `CHANGE_MARKER_STATE` (`Color4f`)  -  `Color4f.fromColor(0xFAF000, 1.0f)`; opaque yellow marker color for `MismatchType.WRONG_STATE`.
- `CHANGE_MARKER_WRONG_BLOCK` (`Color4f`)  -  `Color4f.fromColor(0xFF9010, 1.0f)`; opaque orange marker color for `MismatchType.WRONG_BLOCK` and `MismatchType.DIFF_BLOCK`.
- `SCHEMATIC_ENTITY_LOOKUP_REMOVE_BY_UUID` (`Method`)  -  `@Nullable` reflective handle to the private `SchematicEntityLookup.remove(UUID, WorldSchematic)` method, resolved once at class initialization by `resolveSchematicEntityLookupRemoveByUuid`; `null` disables entity purging by UUID.

---

## LvcTrackingOverlayService (Constructor)

### Signature
```java
private LvcTrackingOverlayService()
```

### Description
Private no-op constructor that keeps the utility class non-instantiable; every operation is a static method and all mutable state lives in `LvcTrackingOverlayRegistry` or Litematica's managers.

### Parameters
None.

### Returns
`LvcTrackingOverlayService` instance.

---

## loadTrackingOverlay (Path, String, ClientLevel, ICompletionListener)

### Signature
```java
public static LvcTrackingOverlay loadTrackingOverlay(Path repositoryDirectory, String projectName,
                                                                 @Nullable ClientLevel clientLevel,
                                                                 @Nullable ICompletionListener completionListener) throws IOException
```

### Description
Convenience overload that forwards to the five-argument form with `startVerifier` set to `true`, so the load requests a verifier start.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root containing `lvc.json`; non-null. |
| `projectName` | `String` | Project name used as the overlay display name when HEAD cannot be resolved; non-null. |
| `clientLevel` | `ClientLevel` | Current client level, or `null` when no world is loaded. |
| `completionListener` | `ICompletionListener` | Optional listener notified when the verification run finishes. |

### Returns
The `LvcTrackingOverlay` that was added to Litematica.

---

## loadTrackingOverlay (Path, String, ClientLevel, ICompletionListener, boolean)

### Signature
```java
public static LvcTrackingOverlay loadTrackingOverlay(Path repositoryDirectory, String projectName,
                                                                 @Nullable ClientLevel clientLevel,
                                                                 @Nullable ICompletionListener completionListener,
                                                                 boolean startVerifier) throws IOException
```

### Description
Eager load path: reads the manifest, resolves the site placement, writes a fresh semantic schematic cache, removes any previous overlay, reloads the cache file, and registers the new placement. The verifier is started only when `startVerifier` is `true`, a client level is supplied, that level's dimension equals `placementState.dimension()`, and Litematica has a schematic world.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null and must contain a readable manifest. |
| `projectName` | `String` | Fallback display name when HEAD is unresolvable; non-null. |
| `clientLevel` | `ClientLevel` | World used for the loot preview and verifier; `null` skips both. |
| `completionListener` | `ICompletionListener` | Optional verifier completion callback. |
| `startVerifier` | `boolean` | Whether to start `SchematicVerifier` after the placement is registered. |

### Returns
The added `LvcTrackingOverlay`; `verifierStarted()` reflects whether verification really started.

---

## removeTrackingOverlay (Path)

### Signature
```java
public static void removeTrackingOverlay(Path repositoryDirectory) throws IOException
```

### Description
Writes an `overlay_reload` marker through `LvcRefreshMarker.write` so the project GUI schedules a fresh overlay load, then removes the tracked overlay while preserving the cached placement origin. A marker-write failure propagates as `IOException` and the overlay is left in place.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose overlay should be torn down; non-null (checked by the delegate). |

### Returns
`void`

---

## closeTrackingOverlay

### Signature
```java
public static void closeTrackingOverlay(Path repositoryDirectory)
```

### Description
Detaches the tracked overlay and drops the cached origin. Used when the project is closed or its repository is about to be deleted; unlike `removeTrackingOverlay(Path)` it writes no refresh marker and declares no checked exception.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root to detach; non-null. |

### Returns
`void`

---

## removeTrackingOverlay (Path, boolean)

### Signature
```java
private static void removeTrackingOverlay(Path repositoryDirectory, boolean preserveOriginCache)
```

### Description
Shared teardown. Optionally remembers the live placement origin, removes the registry entry, and, when an overlay is registered, purges its schematic-world entities, removes the `SchematicPlacement` through `removeSchematicPlacement(placement, true)`, and drops its schematic from `SchematicHolder`. It then removes every remaining placement and held schematic that points into this repository's cache directory; both teardown stages swallow `RuntimeException` and `LinkageError` after logging through `LvcDiagnostics.debug`, so cleanup is best-effort.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null, enforced with `Objects.requireNonNull`. |
| `preserveOriginCache` | `boolean` | `true` keeps the last known origin in `LvcTrackingOverlayRegistry`; `false` removes it. |

### Returns
`void`

---

## getReusableSemanticTrackingOverlay

### Signature
```java
@Nullable
public static LvcTrackingOverlay getReusableSemanticTrackingOverlay(Path repositoryDirectory,
                                                                                       @Nullable ClientLevel clientLevel,
                                                                                       @Nullable ICompletionListener completionListener) throws IOException
```

### Description
Returns an already-loaded overlay for the current commit when reusing it is safe: the repository must have no uncommitted changes, the cache/descriptor pair must be current, and either the active registry entry or a persisted matching placement must still exist. A restored placement is wrapped and re-tracked with a descriptor derived from the current manifest and placement dimension, and the completion listener is attached to a still-running verifier. `clientLevel` is accepted for symmetry but is not read by this method.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `clientLevel` | `ClientLevel` | Currently unused by the implementation; callers pass the loaded client level. |
| `completionListener` | `ICompletionListener` | Attached when the reused verifier is started and not yet finished. |

### Returns
The reusable overlay, or `null` when the repository is dirty, the cache is stale, or no matching placement is loaded.

---

## isCurrentTrackingOverlayLoaded

### Signature
```java
public static boolean isCurrentTrackingOverlayLoaded(Path repositoryDirectory) throws IOException
```

### Description
Reports whether the cache file is current and a placement with the expected commit-tagged name and schematic file is still registered with Litematica. It does not restart verification, attach listeners, or modify the registry.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
`true` when `isSemanticTrackingCacheCurrent` holds and `findMatchingTrackingPlacement` finds the placement.

---

## refreshVerifierIfCurrent

### Signature
```java
@Nullable
public static LvcTrackingOverlay refreshVerifierIfCurrent(Path repositoryDirectory,
                                                                             @Nullable ClientLevel clientLevel,
                                                                             @Nullable ICompletionListener completionListener) throws IOException
```

### Description
Refreshes only the verifier of the overlay that matches the current HEAD, without rebuilding the cache: it snapshots the expected target, accepts either the active registry entry or a persisted matching placement, restarts verification when the client level's dimension matches, and re-tracks the overlay with the same descriptor. Returns `null` when HEAD, the cache file, a matching placement, or the descriptor identity is missing.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `clientLevel` | `ClientLevel` | Level passed to `startVerification`; `null` resets the verifier instead. |
| `completionListener` | `ICompletionListener` | Optional verifier completion callback. |

### Returns
The re-tracked overlay with refreshed verifier state, or `null` when nothing current could be matched.

---

## trackingOverlayDisplayName

### Signature
```java
public static String trackingOverlayDisplayName(Path repositoryDirectory, String projectName)
```

### Description
Builds the display name used for the placement and cache metadata: `projectName + " @ " + <first 8 HEAD characters>`. When HEAD cannot be resolved, or resolving it throws any exception (the exception is swallowed), the bare `projectName` is returned.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose HEAD is read. |
| `projectName` | `String` | Project name prefix. |

### Returns
The commit-tagged display name, or `projectName` unchanged for an unborn/unreadable repository.

---

## writeAndReloadSemanticTrackingSchematic (Path, LvcManifest, String, LvcSitePlacement, String)

### Signature
```java
public static LitematicaSchematic writeAndReloadSemanticTrackingSchematic(Path repositoryDirectory, LvcManifest manifest,
                                                                       String siteId, LvcSitePlacement placementState,
                                                                       String overlayName) throws IOException
```

### Description
Convenience overload that forwards with `lootPreviewWorld` set to `null`, so container loot tables are not materialized in the built schematic.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `manifest` | [`LvcManifest`](../model/LvcManifest.md) | Manifest describing the site and its chunk hashes. |
| `siteId` | `String` | Site to build; resolved with `manifest.site`. |
| `placementState` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Dimension and three-coordinate origin applied to project coordinates. |
| `overlayName` | `String` | Name written into the schematic metadata and used for the placement. |

### Returns
The reloaded `LitematicaSchematic` with its metadata name set to `overlayName`.

---

## writeAndReloadSemanticTrackingSchematic (Path, LvcManifest, String, LvcSitePlacement, String, ServerLevel)

### Signature
```java
public static LitematicaSchematic writeAndReloadSemanticTrackingSchematic(Path repositoryDirectory, LvcManifest manifest,
                                                                       String siteId, LvcSitePlacement placementState,
                                                                       String overlayName,
                                                                       @Nullable ServerLevel lootPreviewWorld) throws IOException
```

### Description
Writes the semantic working-tree schematic to a new cache file, removes the previous overlay (which also writes an `overlay_reload` marker), reloads the file through `reloadLitematicaSchematic`, and stamps the metadata name. Throws `IOException` when the file cannot be written or when Litematica returns `null` while reloading it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `manifest` | [`LvcManifest`](../model/LvcManifest.md) | Manifest describing the site. |
| `siteId` | `String` | Site to build. |
| `placementState` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Dimension and origin for the placement. |
| `overlayName` | `String` | Display name stamped on the schematic. |
| `lootPreviewWorld` | `ServerLevel` | Optional server level used to roll container loot tables; `null` leaves loot untouched. |

### Returns
The reloaded schematic ready to be wrapped in a `SchematicPlacement`.

---

## isSemanticTrackingCacheCurrent

### Signature
```java
public static boolean isSemanticTrackingCacheCurrent(Path repositoryDirectory) throws IOException
```

### Description
Validates the persisted descriptor against the repository state: the descriptor and its cache file must exist, HEAD must equal `descriptor.commitId()`, the descriptor must not record the `parent` revision, the display name must equal `projectName @ shortHead`, and the cache file must be at least as new as `lvc.json` and the newest hash index. Any condition not met returns `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
`true` only when the persisted cache still describes the current commit and is not stale relative to the manifest and hash indexes.

---

## writeSemanticTrackingCacheFile (Path, LitematicaSchematic)

### Signature
```java
public static Path writeSemanticTrackingCacheFile(Path repositoryDirectory, LitematicaSchematic schematic) throws IOException
```

### Description
Creates a new uniquely named cache file under `.git/lvc-cache/`, creates the directory, and writes the schematic with `writeToFile(parent, fileName, false)`. A `false` result from Litematica is converted into an `IOException` naming the target file.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root that owns the cache directory. |
| `schematic` | `LitematicaSchematic` | Built schematic to persist; its metadata name is not modified here. |

### Returns
The absolute, normalized path of the newly written cache file.

---

## writeSemanticTrackingCacheFile (Path, LvcManifest, String, LvcSitePlacement, String)

### Signature
```java
public static Path writeSemanticTrackingCacheFile(Path repositoryDirectory, LvcManifest manifest,
                                               String siteId, LvcSitePlacement placementState,
                                               String overlayName) throws IOException
```

### Description
Convenience overload that forwards with `lootPreviewWorld` set to `null`; container loot tables are not materialized.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `manifest` | [`LvcManifest`](../model/LvcManifest.md) | Manifest describing the site. |
| `siteId` | `String` | Site to build. |
| `placementState` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Dimension and origin for the schematic. |
| `overlayName` | `String` | Name stamped into the schematic metadata. |

### Returns
The path of the written cache file.

---

## writeSemanticTrackingCacheFile (Path, LvcManifest, String, LvcSitePlacement, String, ServerLevel)

### Signature
```java
public static Path writeSemanticTrackingCacheFile(Path repositoryDirectory, LvcManifest manifest,
                                               String siteId, LvcSitePlacement placementState,
                                               String overlayName,
                                               @Nullable ServerLevel lootPreviewWorld) throws IOException
```

### Description
Builds the working-tree schematic for `siteId` through `LvcSemanticSchematicBuilder.buildWorkingTreeSchematic`, sets its metadata name to `overlayName`, and delegates the actual file write to `writeSemanticTrackingCacheFile(Path, LitematicaSchematic)`. Missing chunk objects or an unreadable repository surface as `IOException` from the builder.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root containing the object store; non-null. |
| `manifest` | [`LvcManifest`](../model/LvcManifest.md) | Manifest describing the site. |
| `siteId` | `String` | Site to build. |
| `placementState` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Dimension and origin for the schematic. |
| `overlayName` | `String` | Name stamped into the schematic metadata. |
| `lootPreviewWorld` | `ServerLevel` | Optional server level used to materialize container loot. |

### Returns
The path of the written cache file.

---

## resolveLootPreviewWorld

### Signature
```java
@Nullable
public static ServerLevel resolveLootPreviewWorld(@Nullable ClientLevel clientLevel,
                                                      LvcSitePlacement placementState)
```

### Description
Returns a server level suitable for rolling loot tables only when the client level exists and its dimension matches the placement's dimension; the resolved world comes from `LvcWorldAccess.resolveSemanticCaptureWorld` and is returned only if it is a `ServerLevel` (the integrated server world). Any other case yields `null`, which disables loot preview.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `clientLevel` | `ClientLevel` | Current client level, or `null`; non-null only when a world is loaded. |
| `placementState` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Supplies the target dimension; non-null, enforced with `Objects.requireNonNull`. |

### Returns
The matching `ServerLevel`, or `null` when there is no client level, the dimension differs, or no server level can be resolved.

---

## reloadLitematicaSchematic

### Signature
```java
public static LitematicaSchematic reloadLitematicaSchematic(Path structureFile)
```

### Description
Evicts every cached `LitematicaSchematic` whose `getFile()` equals `structureFile` from `SchematicHolder`, then asks `SchematicHolder.getOrLoad` to load the file again. The comparison uses `Path.equals` without normalization, so the caller must pass the exact stored path; `null` is returned when Litematica cannot load the file.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `structureFile` | `Path` | Schematic file to evict and reload. |

### Returns
The freshly loaded schematic, or `null` when loading failed.

---

## addSemanticTrackingOverlay (Path, LitematicaSchematic, String, LvcSitePlacement, String, ClientLevel, ICompletionListener, boolean)

### Signature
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

### Description
Registers an overlay for an already-built schematic. It derives a `current` descriptor from HEAD and the schematic's file, then delegates to the shared add path, which creates the placement at `placementState.origin()`, starts the verifier when possible, and tracks the overlay. With no HEAD or no schematic file the descriptor is `null`, so the overlay is registered without persisting a descriptor.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `schematic` | `LitematicaSchematic` | Schematic to place; normally the reloaded cache file contents. |
| `siteId` | `String` | Site id recorded in the descriptor. |
| `placementState` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Dimension and origin for the placement. |
| `overlayName` | `String` | Placement and cache display name. |
| `clientLevel` | `ClientLevel` | Level used to start the verifier; `null` leaves it unstarted. |
| `completionListener` | `ICompletionListener` | Optional verifier completion callback. |
| `startVerifier` | `boolean` | Whether verification should be attempted. |

### Returns
The registered `LvcTrackingOverlay`.

---

## addSemanticTrackingOverlayForRevision

### Signature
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

### Description
Variant used when the overlay shows a historical or parent revision: the descriptor is built from the supplied `descriptorCommitId` and `revision` instead of HEAD, then the same add path runs. Both `revision` and `descriptorCommitId` are mandatory and checked with `Objects.requireNonNull`; a `null` schematic file still yields a `null` descriptor rather than a failure.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `schematic` | `LitematicaSchematic` | Schematic to place. |
| `siteId` | `String` | Site id recorded in the descriptor. |
| `placementState` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Dimension and origin for the placement. |
| `overlayName` | `String` | Placement display name. |
| `clientLevel` | `ClientLevel` | Level used to start the verifier; `null` skips it. |
| `completionListener` | `ICompletionListener` | Optional verifier completion callback. |
| `startVerifier` | `boolean` | Whether verification should be attempted. |
| `revision` | [`LvcTrackingOverlayRevision`](LvcTrackingOverlayRevision.md) | Revision kind persisted in the descriptor; non-null. |
| `descriptorCommitId` | `String` | Commit the descriptor records; non-null. |

### Returns
The registered `LvcTrackingOverlay`.

---

## addSemanticTrackingOverlay (Path, LitematicaSchematic, String, LvcSitePlacement, String, ClientLevel, ICompletionListener, boolean, LvcTrackingOverlayDescriptor)

### Signature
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

### Description
Shared implementation behind both public add methods. It converts the placement origin list to a `BlockPos`, creates a `SchematicPlacement` with `SchematicPlacement.createFor(schematic, origin, overlayName, true, true)`, nulls the verifier world when its dimension differs, calls `addTrackingOverlay`, and records the possibly-`null` descriptor. `siteId` is accepted only to mirror the public signature; the descriptor has already been built by the caller.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `schematic` | `LitematicaSchematic` | Schematic to place. |
| `siteId` | `String` | Unused inside this method; descriptor construction happened earlier. |
| `placementState` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Dimension and origin; origin must contain three coordinates. |
| `overlayName` | `String` | Placement display name. |
| `clientLevel` | `ClientLevel` | Level used to start the verifier when the dimension matches. |
| `completionListener` | `ICompletionListener` | Optional verifier completion callback. |
| `startVerifier` | `boolean` | Whether verification should be attempted. |
| `descriptor` | `LvcTrackingOverlayDescriptor` | Descriptor to persist with the overlay, or `null` to register it in memory only. |

### Returns
The registered `LvcTrackingOverlay`.

---

## semanticTrackingCachePath

### Signature
```java
public static Path semanticTrackingCachePath(Path repositoryDirectory)
```

### Description
Returns the cache file named by the current descriptor when it still belongs to this repository and matches the current commit token; otherwise it returns the default `<repo>/.git/lvc-cache/tracking-overlay.litematic` path, which may not exist.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
The current cache path, or the non-existent default cache path as a fallback.

---

## isSemanticTrackingCachePath

### Signature
```java
public static boolean isSemanticTrackingCachePath(@Nullable Path path)
```

### Description
Classifies a path purely by shape: after `toAbsolutePath().normalize()`, the file name must be a generated tracking cache name (`tracking-overlay.litematic` or `tracking-overlay-*.litematic`), its parent directory must be named `lvc-cache`, and the grandparent must be named `.git`. The file does not need to exist.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Candidate path; `null` returns `false`. |

### Returns
`true` when the path has the `<repo>/.git/lvc-cache/tracking-overlay[-token-uuid].litematic` shape.

---

## isSemanticTrackingPlacement

### Signature
```java
public static boolean isSemanticTrackingPlacement(@Nullable SchematicPlacement placement)
```

### Description
Returns whether a Litematica placement points at a generated tracking cache file. Render, verifier, block-info, and hotkey mixins use it to switch to Gitmatica semantics without consulting the registry.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `SchematicPlacement` | Placement to classify; `null` returns `false`. |

### Returns
`true` when the placement's schematic file satisfies `isSemanticTrackingCachePath`.

---

## trackingOverlayRevision

### Signature
```java
public static LvcTrackingOverlayRevision trackingOverlayRevision(Path repositoryDirectory,
                                                                  SchematicPlacement placement)
```

### Description
Returns `LvcTrackingOverlayRevision.PARENT` when the descriptor for this repository matches the placement and records the `parent` revision, and `CURRENT` otherwise. The active registry entry's descriptor is preferred when that entry wraps the same placement instance; otherwise the persisted descriptor is read.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `placement` | `SchematicPlacement` | Placement whose revision is wanted; non-null. |

### Returns
`PARENT` for a parent-revision overlay, `CURRENT` for everything else.

---

## findTrackingPlacement

### Signature
```java
@Nullable
public static SchematicPlacement findTrackingPlacement(Path repositoryDirectory)
```

### Description
Locates the overlay placement for a repository, first through the registry (validating that Litematica still knows the placement) and then by scanning all placements for one whose schematic file is a cache file of this repository. A found placement's origin is cached in the registry; `RuntimeException`/`LinkageError` from Litematica is swallowed after dropping the registry entry, so a broken manager reads as "no placement".

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
The placement, or `null` when none is registered.

---

## requireTrackingPlacement

### Signature
```java
public static SchematicPlacement requireTrackingPlacement(Path repositoryDirectory) throws IOException
```

### Description
Same lookup as `findTrackingPlacement` but fails with a user-facing error instead of returning `null`: it throws `LvcUserActionException` with reason `MISSING_PLACEMENT` and the message `"Load the Gitmatica project placement before using this operation"`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
The registered tracking placement; never `null`.

---

## requireSitePlacement

### Signature
```java
public static LvcSitePlacement requireSitePlacement(Path repositoryDirectory, LvcManifest.Site site) throws IOException
```

### Description
Converts a manifest site plus the required live placement into an `LvcSitePlacement`, taking the dimension from the current client level (falling back to the site's dimension) and the origin from the placement. Capture, checkout, apply, and editor paths use it to anchor an operation to what the player currently sees.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `site` | `LvcManifest.Site` | Site supplying the fallback dimension; non-null. |

### Returns
A new `LvcSitePlacement` for the live placement.

---

## requireCurrentOrCachedSitePlacement

### Signature
```java
public static LvcSitePlacement requireCurrentOrCachedSitePlacement(Path repositoryDirectory,
                                                                       LvcManifest.Site site) throws IOException
```

### Description
Resolves the site placement without ever inventing one: it uses the live tracking placement when present, then the origin cached in `LvcTrackingOverlayRegistry`, and otherwise throws `LvcUserActionException` with reason `MISSING_PLACEMENT`. It differs from `resolveSitePlacementForTrackingOverlay` in that it never falls back to the player position.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `site` | `LvcManifest.Site` | Site supplying the fallback dimension; non-null. |

### Returns
The placement for the live or last-known origin; never `null`.

---

## seedTrackingOverlayOrigin

### Signature
```java
public static void seedTrackingOverlayOrigin(Path repositoryDirectory, LvcSitePlacement placement)
```

### Description
Stores a placement origin in the in-memory registry before any overlay exists, so later tasks can resolve `requireCurrentOrCachedSitePlacement` even if the placement list was reset. Initial-project and semantic-operation code calls it right after choosing an origin.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `placement` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Placement whose `origin()` list is cached; non-null and must have three coordinates. |

### Returns
`void`

---

## resolveSitePlacementForTrackingOverlay

### Signature
```java
public static LvcSitePlacement resolveSitePlacementForTrackingOverlay(Path repositoryDirectory,
                                                                          LvcManifest.Site site) throws IOException
```

### Description
Resolves the origin for a new overlay with a final fallback: live placement first, then the cached origin, and finally a placement at the player's current block position whose origin is written back into the registry. The last fallback throws `IOException` when no player is loaded.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `site` | `LvcManifest.Site` | Site supplying the dimension when no client level exists; non-null. |

### Returns
The placement to build the overlay at, containing a three-coordinate origin.

---

## createSitePlacementAtCurrentPlayer

### Signature
```java
public static LvcSitePlacement createSitePlacementAtCurrentPlayer(LvcManifest.Site site) throws IOException
```

### Description
Builds a placement at the player's block position in the current level dimension (or the site dimension when no level is loaded). It throws `IOException("Open the Gitmatica project while a player is loaded to place it at the current position")` when `Minecraft.getInstance().player` is `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Site supplying the fallback dimension; non-null. |

### Returns
A new `LvcSitePlacement` at the player's block position.

---

## trackingOverlayOrigin

### Signature
```java
@Nullable
public static BlockPos trackingOverlayOrigin(Path repositoryDirectory)
```

### Description
Returns the origin of the tracking placement, or `null` when none is loaded. The lookup goes through `findTrackingPlacement`, so a successful call also refreshes the cached origin used by later operations.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null by the delegate. |

### Returns
The placement origin, or `null` when no tracking placement exists.

---

## semanticTrackingOverlayColor

### Signature
```java
@Nullable
public static Color4f semanticTrackingOverlayColor(OverlayType overlayType)
```

### Description
Maps a Litematica block overlay type to Gitmatica's change palette, interpreting the world relative to the tracked schematic baseline: extra world blocks are green, missing blocks red, wrong block state yellow, and wrong or different blocks orange. Types without a semantic mapping return `null`, telling the caller to keep Litematica's configured color.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `overlayType` | `OverlayType` | Litematica overlay classification; non-null. |

### Returns
The translucent `Color4f` for the change kind, or `null` for types outside the mapping.

---

## semanticTrackingMismatchColor

### Signature
```java
public static Color4f semanticTrackingMismatchColor(MismatchType mismatchType)
```

### Description
Maps a verifier `MismatchType` to the opaque marker palette used when drawing mismatch markers: extra green, missing red, wrong state yellow, wrong/different block orange. Unmapped types fall back to `mismatchType.getColor()`, so the result is never `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatchType` | `MismatchType` | Verifier mismatch classification; non-null. |

### Returns
The marker color for the mismatch; Litematica's own color when unmapped.

---

## semanticTrackingRepositoryDirectory

### Signature
```java
@Nullable
public static Path semanticTrackingRepositoryDirectory(@Nullable Path path)
```

### Description
Inverts `isSemanticTrackingCachePath`: from a cache file it walks parent (`lvc-cache`), grandparent (`.git`), and returns the normalized great-grandparent as the repository root. Returns `null` for any path that is not shaped like a generated tracking cache.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Candidate cache-file path; `null` returns `null`. |

### Returns
The repository directory owning the cache file, or `null` when the path does not have the cache shape.

---

## hasTrackedGitChanges

### Signature
```java
private static boolean hasTrackedGitChanges(Path repositoryDirectory)
```

### Description
Delegates to `LvcGitBranchOps.hasUncommittedChanges`. Any exception is treated as "dirty": the error is logged through `LvcDiagnostics.debug` and the method returns `true`, which makes `getReusableSemanticTrackingOverlay` refuse reuse rather than trust an unreadable working tree.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root to inspect. |

### Returns
`true` when uncommitted changes exist or the check could not be performed.

---

## focusTrackingOverlay (Path)

### Signature
```java
public static boolean focusTrackingOverlay(Path repositoryDirectory)
```

### Description
Selects the tracked placement in Litematica's placement manager when the registry entry is still a live placement. If there is no entry, or Litematica no longer lists the placement, the registry entry is dropped and the method returns `false` without focusing anything.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
`true` when a live placement was selected.

---

## updateTrackingOverlayOrigin

### Signature
```java
public static boolean updateTrackingOverlayOrigin(Path repositoryDirectory, BlockPos origin)
```

### Description
Moves the tracked overlay to `origin`, converting Litematica `RuntimeException`/`LinkageError` into a `false` result after dropping the registry entry and logging. `Objects.requireNonNull` rejects a `null` origin before any Litematica call.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `origin` | `BlockPos` | New placement origin; non-null. |

### Returns
`true` when the placement reports the requested origin afterwards.

---

## updateTrackingOverlayOriginUnsafe

### Signature
```java
private static boolean updateTrackingOverlayOriginUnsafe(Path repositoryDirectory, BlockPos origin)
```

### Description
Implements the move. If the registry overlay is missing or unregistered, it drops the entry, finds any placement whose schematic lives in this repository's cache, wraps it, and re-tracks it with a descriptor derived from the existing placement. It then calls `placement.setOrigin(origin, InfoUtils.INFO_MESSAGE_CONSUMER)` when the origin changes, verifies `getOrigin().equals(origin)`, re-tracks with a fresh descriptor on success, and returns that verification result.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `origin` | `BlockPos` | Requested origin; non-null. |

### Returns
`true` only when Litematica accepted and reports the new origin.

---

## focusTrackingOverlay (Path, SchematicPlacement)

### Signature
```java
public static boolean focusTrackingOverlay(Path repositoryDirectory, SchematicPlacement placement)
```

### Description
Focuses a specific placement after validating two things: Litematica still lists it, and its schematic file resolves to the same repository key as `repositoryDirectory`. When the registry does not wrap that exact instance, it is wrapped and re-tracked first; on any validation failure the method logs and returns `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root the placement must belong to; non-null. |
| `placement` | `SchematicPlacement` | Placement to focus; non-null. |

### Returns
`true` when the placement was selected.

---

## trackOverlay

### Signature
```java
private static void trackOverlay(Path repositoryDirectory, LvcTrackingOverlay overlay,
                                     @Nullable LvcTrackingOverlayDescriptor descriptor)
```

### Description
Central registration step: caches the overlay's origin, stores a `LvcTrackingOverlayEntry` under the repository key, and, when a descriptor is supplied, computes the protected cache-file set, writes the descriptor, and only after a successful write removes other tracking overlays of the repository and prunes stale cache files. A failed descriptor write leaves the registry entry in place but skips both cleanup steps.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `overlay` | `LvcTrackingOverlay` | Overlay to register; non-null. |
| `descriptor` | `LvcTrackingOverlayDescriptor` | Descriptor to persist, or `null` for an in-memory-only registration. |

### Returns
`void`

---

## cacheTrackingOverlayOrigin

### Signature
```java
private static void cacheTrackingOverlayOrigin(Path repositoryDirectory, BlockPos origin)
```

### Description
Stores an immutable copy of `origin` in `LvcTrackingOverlayRegistry` under the repository key; the registry calls `origin.immutable()` itself.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `origin` | `BlockPos` | Origin to remember. |

### Returns
`void`

---

## rememberCurrentTrackingOverlayOrigin

### Signature
```java
private static void rememberCurrentTrackingOverlayOrigin(Path repositoryDirectory)
```

### Description
Best-effort helper used before removal: it looks the placement up with `findTrackingPlacementUnsafe` and caches its origin if found. `RuntimeException`/`LinkageError` is logged and ignored, so teardown continues without an origin.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
`void`

---

## trackingOverlayKey

### Signature
```java
private static Path trackingOverlayKey(Path repositoryDirectory)
```

### Description
Returns the registry key for a repository: `repositoryDirectory.toAbsolutePath().normalize()`. All registry lookups and repository comparisons in this class go through this form.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null in practice. |

### Returns
The absolute, normalized repository path used as the registry key.

---

## removeSemanticTrackingCacheOverlay

### Signature
```java
private static void removeSemanticTrackingCacheOverlay(Path repositoryDirectory)
```

### Description
Removes every placement, and then every held schematic, whose schematic file is a tracking cache of this repository, purging schematic-world entities for placements first. Iteration runs over copies of Litematica's collections. No exception is caught here: `RuntimeException`/`LinkageError` propagate to `removeTrackingOverlay(Path, boolean)`, which logs and continues.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose cache overlays should be removed; non-null. |

### Returns
`void`

---

## removeOtherSemanticTrackingCacheOverlays

### Signature
```java
private static void removeOtherSemanticTrackingCacheOverlays(Path repositoryDirectory, SchematicPlacement keepPlacement)
```

### Description
Cleanup after a successful descriptor write: removes every tracking placement of the repository other than `keepPlacement`, and every held schematic other than the kept placement's schematic, purging entities first. Placement and schematic exclusions use identity comparison, and `RuntimeException`/`LinkageError` is logged and swallowed so a stale entry cannot abort the add path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `keepPlacement` | `SchematicPlacement` | The one placement to preserve; non-null. |

### Returns
`void`

---

## purgeSchematicWorldEntitiesForTrackingPlacement

### Signature
```java
private static void purgeSchematicWorldEntitiesForTrackingPlacement(Path repositoryDirectory, SchematicPlacement placement)
```

### Description
Clears entities the schematic world still holds for a placement that is about to be removed. It unloads entities chunk by chunk for `placement.getTouchedChunks(RequiredEnabled.ANY)` and then removes any remaining entity whose bounding box intersects a sub-region box by invoking the private `SchematicEntityLookup.remove(UUID, WorldSchematic)` handle; when any entity disappeared it clears and marks the world renderer states dirty. Missing schematic world, unresolved reflection handle, non-`SchematicEntityLookup` entity store, and all reflective/runtime failures degrade to a logged no-op.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root used only for the debug log. |
| `placement` | `SchematicPlacement` | Placement whose schematic entities should be dropped; non-null. |

### Returns
`void`

---

## trackingPlacementEntityBounds

### Signature
```java
private static List<AABB> trackingPlacementEntityBounds(SchematicPlacement placement)
```

### Description
Builds one enclosing `AABB` per enabled sub-region box of the placement, skipping boxes whose `getPos1()` or `getPos2()` is `null`. The resulting list is used as a second, bounds-based pass after chunk unloading.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `SchematicPlacement` | Placement whose sub-region boxes are read; non-null. |

### Returns
A mutable list of non-null bounding boxes; empty when no box has two corners.

---

## isWithinAnyBounds

### Signature
```java
private static boolean isWithinAnyBounds(AABB entityBounds, List<AABB> bounds)
```

### Description
Returns `true` as soon as one candidate box `intersects` the entity's bounding box; it does not require containment, so a straddling entity is included.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entityBounds` | `AABB` | Bounding box of the candidate entity. |
| `bounds` | `List<AABB>` | Placement sub-region bounds to test. |

### Returns
`true` when at least one box intersects `entityBounds`.

---

## resolveSchematicEntityLookupRemoveByUuid

### Signature
```java
@Nullable
private static Method resolveSchematicEntityLookupRemoveByUuid()
```

### Description
Resolves and makes accessible the private `SchematicEntityLookup.remove(UUID, WorldSchematic)` method; its result is assigned once to the static `SCHEMATIC_ENTITY_LOOKUP_REMOVE_BY_UUID` field by the field initializer. Any reflective, runtime, or linkage failure is logged and yields `null`, which permanently disables the bounds-based entity removal for the session.

### Parameters
None.

### Returns
The accessible `Method`, or `null` when the Litematica method cannot be resolved.

---

## isTrackingCacheForRepository

### Signature
```java
private static boolean isTrackingCacheForRepository(Path repositoryDirectory, @Nullable Path cacheFile)
```

### Description
Tests whether `cacheFile` is a tracking cache owned by `repositoryDirectory` by deriving the owning repository with `semanticTrackingRepositoryDirectory` and comparing absolute, normalized keys.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `cacheFile` | `Path` | Candidate schematic file; `null` returns `false`. |

### Returns
`true` when the file lives under this repository's `.git/lvc-cache` with a generated name.

---

## pathsEqual

### Signature
```java
private static boolean pathsEqual(Path expected, @Nullable Path actual)
```

### Description
Compares `expected` with the absolute, normalized form of `actual`. The expected side is used as-is, so callers must already pass an absolute normalized path; a `null` actual is never equal.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `expected` | `Path` | Reference path, assumed absolute and normalized. |
| `actual` | `Path` | Candidate path; `null` returns `false`. |

### Returns
`true` when `actual` is non-null and normalizes to `expected`.

---

## findTrackingPlacementUnsafe

### Signature
```java
@Nullable
private static SchematicPlacement findTrackingPlacementUnsafe(Path repositoryDirectory)
```

### Description
Registry-first lookup without exception handling: returns the entry's placement when Litematica still contains it; otherwise removes the stale entry and falls back to `findTrackingPlacementByRepository`. Callers are responsible for catching Litematica failures.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
The live placement, or `null` when none is registered.

---

## findTrackingPlacementByCacheFile

### Signature
```java
@Nullable
private static SchematicPlacement findTrackingPlacementByCacheFile(Path cacheFile)
```

### Description
Scans Litematica's placement list for the first placement whose schematic file equals `cacheFile` after absolute normalization. Unlike the repository-based search it does not require the `lvc-cache` directory shape.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `cacheFile` | `Path` | Exact cache file to match. |

### Returns
The matching placement, or `null`.

---

## findTrackingPlacementByRepository

### Signature
```java
@Nullable
private static SchematicPlacement findTrackingPlacementByRepository(Path repositoryDirectory)
```

### Description
Scans Litematica's placement list for the first placement whose schematic file is a tracking cache of this repository; used when the registry has no valid entry.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
The first matching placement, or `null`.

---

## findMatchingTrackingPlacement

### Signature
```java
@Nullable
private static SchematicPlacement findMatchingTrackingPlacement(Path cacheFile, String expectedName)
```

### Description
Scans all placements for one that satisfies `isMatchingTrackingPlacement`: exact name, schematic file equal to `cacheFile`, and still registered in the placement manager.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `cacheFile` | `Path` | Expected schematic file. |
| `expectedName` | `String` | Expected placement name (commit-tagged display name). |

### Returns
The matching placement, or `null`.

---

## isMatchingTrackingPlacement

### Signature
```java
private static boolean isMatchingTrackingPlacement(SchematicPlacement placement, Path cacheFile,
                                                       String expectedName)
```

### Description
Identity test for a persisted overlay: the placement name must equal `expectedName`, its schematic file must equal `cacheFile`, and Litematica must still list the placement. All three conditions are required, so renaming or swapping the cache file invalidates reuse.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `SchematicPlacement` | Placement to test. |
| `cacheFile` | `Path` | Expected schematic file. |
| `expectedName` | `String` | Expected placement name. |

### Returns
`true` when all three conditions hold.

---

## wrapExistingPlacement

### Signature
```java
private static LvcTrackingOverlay wrapExistingPlacement(SchematicPlacement placement)
```

### Description
Builds an `LvcTrackingOverlay` for a placement that already exists in Litematica, marking `verifierStarted` when the placement owns a verifier that is active, paused, or finished. When the placement has no verifier, `verifierStarted` is `false` regardless of the verifier object's state.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `SchematicPlacement` | Existing placement to wrap; non-null. |

### Returns
The wrapper record for the placement and its verifier state.

---

## attachCompletionListener

### Signature
```java
private static void attachCompletionListener(LvcTrackingOverlay overlay,
                                                 @Nullable ICompletionListener completionListener)
```

### Description
Attaches the listener only when one was supplied, the overlay reports a started verifier, and that verifier is not yet finished; otherwise it does nothing. It mutates the verifier rather than the overlay record.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `overlay` | `LvcTrackingOverlay` | Overlay whose verifier should receive the listener; non-null. |
| `completionListener` | `ICompletionListener` | Listener to attach, or `null`. |

### Returns
`void`

---

## focusTrackingOverlayInternal

### Signature
```java
private static void focusTrackingOverlayInternal(Path repositoryDirectory, SchematicPlacement placement)
```

### Description
Selects `placement` in the placement manager when it is not already the selected placement, logging the change. It does not validate ownership or registration; every caller performs those checks first.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root used only for the debug log. |
| `placement` | `SchematicPlacement` | Placement to select; non-null. |

### Returns
`void`

---

## activeEntryIfCurrent

### Signature
```java
@Nullable
private static LvcTrackingOverlayEntry activeEntryIfCurrent(Path repositoryDirectory, OverlayTarget target) throws IOException
```

### Description
Returns the registry entry only if `entryMatchesTarget` accepts it; otherwise removes the entry and returns `null`. This is the first choice of `refreshVerifierIfCurrent` and avoids trusting an in-memory overlay after a checkout changed the target.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `target` | `OverlayTarget` | Snapshot of the expected commit, cache, name, and descriptor. |

### Returns
The matching live entry, or `null` after dropping an incompatible one.

---

## persistedEntryIfCurrent

### Signature
```java
@Nullable
private static LvcTrackingOverlayEntry persistedEntryIfCurrent(Path repositoryDirectory, OverlayTarget target) throws IOException
```

### Description
Fallback used when no live entry matches: requires the target cache file to exist and a matching registered placement to be found, then accepts the persisted descriptor only if it matches the target (or, when no descriptor is stored, if `isSemanticTrackingCacheCurrent` still holds). Returns a new entry wrapping the existing placement and either the stored descriptor or the freshly built target descriptor.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `target` | `OverlayTarget` | Expected overlay identity. |

### Returns
An entry for the persisted placement, or `null` when the file, placement, or descriptor no longer matches.

---

## entryMatchesTarget

### Signature
```java
private static boolean entryMatchesTarget(LvcTrackingOverlayEntry entry, OverlayTarget target) throws IOException
```

### Description
Checks whether a live registry entry still describes the target: the placement must match the target cache file and name, then either the entry's stored descriptor matches the target or, when the entry has no descriptor, the repository's cache must still be current.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `LvcTrackingOverlayEntry` | Registry entry to validate. |
| `target` | `OverlayTarget` | Expected overlay identity. |

### Returns
`true` when the entry and target describe the same overlay.

---

## restartVerifier

### Signature
```java
private static LvcTrackingOverlay restartVerifier(Path repositoryDirectory,
                                                                     LvcTrackingOverlay overlay,
                                                                     OverlayTarget target,
                                                                     @Nullable ClientLevel clientLevel,
                                                                     @Nullable ICompletionListener completionListener)
```

### Description
Focuses the overlay placement and restarts verification when a client level exists, the schematic world exists, and the level dimension equals `target.dimension()`; otherwise it calls `verifier.reset()` and logs that the overlay was reused without verification. Starting runs inside `GitmaticaVerifierStartGuard.runDirectly` so Gitmatica's verifier plumbing does not recurse, and the returned record reports `verifierStarted = true` only on the started branch.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root used for the focus log. |
| `overlay` | `LvcTrackingOverlay` | Overlay whose verifier should be restarted. |
| `target` | `OverlayTarget` | Supplies the expected dimension. |
| `clientLevel` | `ClientLevel` | Level passed to `startVerification`; `null` forces a reset. |
| `completionListener` | `ICompletionListener` | Optional completion callback passed into `startVerification`. |

### Returns
A new `LvcTrackingOverlay` for the same placement with the refreshed verifier state.

---

## currentOverlayTarget

### Signature
```java
@Nullable
private static OverlayTarget currentOverlayTarget(Path repositoryDirectory) throws IOException
```

### Description
Snapshots what the overlay should currently describe: resolves HEAD, reads the manifest from that commit (not the working tree), computes the commit-tagged name, finds the current cache file and a matching placement, and builds the target descriptor from the placement dimension. Returns `null` as soon as HEAD, the cache file, or the matching placement is missing.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
The current target snapshot, or `null` when the overlay cannot be identified.

---

## readCommitManifest

### Signature
```java
private static LvcManifest readCommitManifest(Path repositoryDirectory, String commitId) throws IOException
```

### Description
Opens the repository with JGit, resolves `commitId` to a `RevCommit` through `LvcGitTreeReader.resolveCommit`, and reads `lvc.json` from that commit's tree with `LvcSemanticRepository.readCommitManifest`. The try-with-resources block closes both the `Git` and `RevWalk` instances; unresolved commits and unreadable manifests surface as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root to open. |
| `commitId` | `String` | Rev string to resolve, normally a full HEAD id. |

### Returns
The manifest stored at that commit.

---

## trackingOverlayDisplayNameForCommit

### Signature
```java
private static String trackingOverlayDisplayNameForCommit(String projectName, String commitId)
```

### Description
Formats the overlay name as `projectName + " @ " + shortCommitToken(commitId)`. It is the single formatter shared by display-name generation, cache-file naming tokens, and descriptor validation.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | Project name prefix. |
| `commitId` | `String` | Full commit id whose first eight characters are used. |

### Returns
The commit-tagged display name.

---

## currentPlayerBlockPosForPlacement

### Signature
```java
private static BlockPos currentPlayerBlockPosForPlacement() throws IOException
```

### Description
Returns the local player's block position via `fi.dy.masa.malilib.util.position.PositionUtils.getEntityBlockPos`. When no player is loaded it throws `IOException` with the message `"Open the Gitmatica project while a player is loaded to place it at the current position"` instead of returning a dummy origin.

### Parameters
None.

### Returns
The player's current `BlockPos`.

---

## currentOverlayDescriptor

### Signature
```java
@Nullable
private static LvcTrackingOverlayDescriptor currentOverlayDescriptor(Path repositoryDirectory, String siteId,
                                                             String dimension,
                                                             @Nullable Path cacheFile,
                                                             String overlayName) throws IOException
```

### Description
Builds a `current` descriptor from HEAD for the given site, dimension, cache file, and name. Returns `null` when HEAD cannot be resolved or when `cacheFile` is `null` (for example a schematic that has never been written).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose HEAD is read. |
| `siteId` | `String` | Site id to record. |
| `dimension` | `String` | Dimension id to record. |
| `cacheFile` | `Path` | Cache file the overlay renders, or `null`. |
| `overlayName` | `String` | Overlay display name to record. |

### Returns
The descriptor, or `null` when it cannot be built.

---

## overlayDescriptor

### Signature
```java
@Nullable
private static LvcTrackingOverlayDescriptor overlayDescriptor(String commitId, String siteId, String dimension,
                                                       @Nullable Path cacheFile, String overlayName,
                                                       LvcTrackingOverlayRevision revision)
```

### Description
Constructs the record itself: the cache file is stored as its absolute normalized string and `revision` contributes `serializedName()`. A `null` cache file produces `null`; the revision parameter is used directly and is not validated here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Commit id to record. |
| `siteId` | `String` | Site id to record. |
| `dimension` | `String` | Dimension id to record. |
| `cacheFile` | `Path` | Cache file to record, or `null`. |
| `overlayName` | `String` | Display name to record. |
| `revision` | [`LvcTrackingOverlayRevision`](LvcTrackingOverlayRevision.md) | Revision kind whose serialized name is written. |

### Returns
The descriptor, or `null` when `cacheFile` is `null`.

---

## descriptorForExistingPlacement

### Signature
```java
@Nullable
private static LvcTrackingOverlayDescriptor descriptorForExistingPlacement(Path repositoryDirectory, SchematicPlacement placement)
```

### Description
Finds a descriptor for a placement that was adopted from Litematica's placement list: first a persisted descriptor that `matchesPlacement`, otherwise the descriptor of `currentOverlayTarget` when the placement matches that target. Any exception while inspecting the repository is logged and yields `null`; a `null` return means the overlay is tracked in memory only.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `placement` | `SchematicPlacement` | Existing placement to describe. |

### Returns
A matching descriptor, or `null` when none can be derived.

---

## writeOverlayDescriptor

### Signature
```java
private static boolean writeOverlayDescriptor(Path repositoryDirectory, LvcTrackingOverlayDescriptor descriptor)
```

### Description
Thin delegate to `LvcTrackingOverlayDescriptorStore.write`, which serializes the descriptor to `.git/lvc-cache/tracking-overlay.json` atomically. Returns `false` when the store reports an `IOException`; the caller then skips stale-overlay removal and cache pruning.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `descriptor` | `LvcTrackingOverlayDescriptor` | Descriptor to persist. |

### Returns
`true` when the descriptor was written.

---

## readOverlayDescriptor

### Signature
```java
@Nullable
private static LvcTrackingOverlayDescriptor readOverlayDescriptor(Path repositoryDirectory)
```

### Description
Thin delegate to `LvcTrackingOverlayDescriptorStore.read`, which returns `null` for a missing or unparseable descriptor instead of throwing. All descriptor validation happens in the callers.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
The stored descriptor, or `null` when absent or invalid.

---

## currentSemanticTrackingCacheFile

### Signature
```java
@Nullable
private static Path currentSemanticTrackingCacheFile(Path repositoryDirectory)
```

### Description
Reads the descriptor and returns its cache path only if the file belongs to this repository and its name carries the current HEAD token. A missing descriptor, a missing `cacheFile` component, or a stale token yields `null`; a syntactically invalid stored path can throw the unchecked `InvalidPathException` from `Path.of`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
The current cache file path, or `null` when the descriptor does not name one.

---

## newSemanticTrackingCacheFile

### Signature
```java
private static Path newSemanticTrackingCacheFile(Path repositoryDirectory)
```

### Description
Generates a unique cache path `tracking-overlay-<headToken>-<random UUID>.litematic` inside the repository's cache directory. The file is not created; `writeSemanticTrackingCacheFile(Path, LitematicaSchematic)` creates the directories and writes it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; supplies the token and cache directory. |

### Returns
The normalized path for a new cache file.

---

## defaultSemanticTrackingCacheFile

### Signature
```java
private static Path defaultSemanticTrackingCacheFile(Path repositoryDirectory)
```

### Description
Returns `<repo>/.git/lvc-cache/tracking-overlay.litematic` without checking existence. This is the fallback reported by `semanticTrackingCachePath` when no descriptor names a current file.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
The canonical (unversioned) cache path.

---

## semanticTrackingCacheDirectory

### Signature
```java
private static Path semanticTrackingCacheDirectory(Path repositoryDirectory)
```

### Description
Returns the normalized `<repo>/.git/lvc-cache` directory path. It builds the path only; no directory is created here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
The cache directory path.

---

## cacheFileToken

### Signature
```java
private static String cacheFileToken(Path repositoryDirectory)
```

### Description
Returns the eight-character HEAD token used in cache file names, or `"unborn"` when HEAD cannot be resolved or resolution throws (the exception is swallowed). The token keeps cache files of different commits recognizable and prevents a file of one commit from satisfying another commit's current-name check.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose HEAD is read. |

### Returns
The short HEAD token, or `"unborn"`.

---

## isCurrentTrackingCacheFileName

### Signature
```java
private static boolean isCurrentTrackingCacheFileName(Path repositoryDirectory, Path cacheFile)
```

### Description
Checks that the file name starts with `tracking-overlay-<headToken>-` and ends with Litematica's `.litematic` extension. The canonical unversioned name and files of other commits fail this test.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root supplying the token. |
| `cacheFile` | `Path` | Cache file whose name is checked. |

### Returns
`true` when the name is the current commit-tagged form.

---

## shortCommitToken

### Signature
```java
private static String shortCommitToken(String commitId)
```

### Description
Returns the first eight characters of `commitId` (`Math.min` guards shorter ids). Used for both display names and cache file tokens.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Commit id of any length. |

### Returns
The leading substring, up to eight characters.

---

## isGeneratedTrackingCacheFileName

### Signature
```java
private static boolean isGeneratedTrackingCacheFileName(String fileName)
```

### Description
Returns `true` for the canonical `tracking-overlay.litematic` name and for any `tracking-overlay-...litematic` name. It does not verify the commit token, so it accepts stale files that `pruneSemanticTrackingCacheFiles` is allowed to delete.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fileName` | `String` | Bare file name to classify. |

### Returns
`true` when the name is a generated tracking cache name.

---

## protectedSemanticTrackingCacheFiles

### Signature
```java
private static List<Path> protectedSemanticTrackingCacheFiles(Path repositoryDirectory, @Nullable Path keepFile)
```

### Description
Collects the normalized cache files that pruning must not delete: the supplied keep file, the descriptor's current cache file, and every schematic file referenced by a live placement or held schematic that belongs to this repository. Duplicates are removed with `containsPath`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `keepFile` | `Path` | Newly written cache file to protect, or `null`. |

### Returns
A list of absolute normalized protected cache paths.

---

## addProtectedCacheFile

### Signature
```java
private static void addProtectedCacheFile(Path repositoryDirectory, List<Path> cacheFiles, @Nullable Path cacheFile)
```

### Description
Adds one candidate to the protected list when it is non-null, belongs to this repository's cache, and is not already present after normalization. Files outside the repository or with other names are silently ignored.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `cacheFiles` | `List<Path>` | Accumulator to append to. |
| `cacheFile` | `Path` | Candidate path, or `null`. |

### Returns
`void`

---

## pruneSemanticTrackingCacheFiles

### Signature
```java
private static void pruneSemanticTrackingCacheFiles(Path repositoryDirectory, List<Path> protectedCacheFiles)
```

### Description
Deletes generated cache files in the cache directory that are not in the protected set. A missing directory is a no-op; a `DirectoryStream` failure, including a failed delete, is logged with `LvcDiagnostics.debug` and swallowed, so pruning never fails the overlay add.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `protectedCacheFiles` | `List<Path>` | Paths that must survive pruning. |

### Returns
`void`

---

## containsPath

### Signature
```java
private static boolean containsPath(List<Path> paths, Path path)
```

### Description
Linear membership test that compares each candidate with `pathsEqual`, so normalization differences do not create duplicates.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `paths` | `List<Path>` | Paths to search. |
| `path` | `Path` | Path to find. |

### Returns
`true` when a candidate normalizes to `path`.

---

## sitePlacementFromPlacement

### Signature
```java
private static LvcSitePlacement sitePlacementFromPlacement(LvcManifest.Site site, SchematicPlacement placement)
```

### Description
Converts a live placement into the model type by delegating to `sitePlacementFromOrigin` with `placement.getOrigin()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Site supplying the fallback dimension. |
| `placement` | `SchematicPlacement` | Placement supplying the origin. |

### Returns
A new `LvcSitePlacement`.

---

## sitePlacementFromOrigin

### Signature
```java
private static LvcSitePlacement sitePlacementFromOrigin(LvcManifest.Site site, BlockPos origin)
```

### Description
Builds an `LvcSitePlacement` whose dimension is `currentPlacementDimension(site)` and whose origin is the three-integer list produced by `blockPosToList`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Site supplying the fallback dimension. |
| `origin` | `BlockPos` | Origin to encode. |

### Returns
A new `LvcSitePlacement`.

---

## currentPlacementDimension

### Signature
```java
private static String currentPlacementDimension(LvcManifest.Site site)
```

### Description
Returns the dimension id of the loaded `ClientLevel` when one exists, otherwise `site.dimension()`. This lets an overlay follow the player's current dimension while still resolving a placement with no world loaded.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Fallback dimension source. |

### Returns
The active dimension id, or the site's dimension.

---

## blockPosToList

### Signature
```java
private static List<Integer> blockPosToList(BlockPos pos)
```

### Description
Encodes a position as the immutable three-element list `[x, y, z]` expected by [`LvcSitePlacement`](../model/LvcSitePlacement.md).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Position to encode. |

### Returns
An immutable list of the three coordinates.

---

## addTrackingOverlay

### Signature
```java
private static LvcTrackingOverlay addTrackingOverlay(Path repositoryDirectory,
                                                                        SchematicPlacement placement,
                                                                        @Nullable ClientLevel clientLevel,
                                                                        @Nullable ICompletionListener completionListener,
                                                                        boolean startVerifier)
```

### Description
Registers the placement with `DataManager.getSchematicPlacementManager().addSchematicPlacement(placement, false)`, focuses it, and starts its verifier when `startVerifier` is `true` and both a client level and a schematic world are available. Starting goes through `GitmaticaVerifierStartGuard.runDirectly`; the returned record reports whether it actually started, and the call is logged together with the color palette.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root used for the debug log. |
| `placement` | `SchematicPlacement` | Placement to register; non-null. |
| `clientLevel` | `ClientLevel` | Level passed to `startVerification`; `null` skips verification. |
| `completionListener` | `ICompletionListener` | Optional verifier completion callback. |
| `startVerifier` | `boolean` | Whether verification should be attempted. |

### Returns
A new `LvcTrackingOverlay` wrapping the placement and verifier start state.

---

## OverlayTarget (record)

### Signature
```java
private record OverlayTarget(Path repositoryDirectory, String commitId, String siteId, String dimension,
                                 Path cacheFile, String overlayName, LvcTrackingOverlayDescriptor descriptor)
```

### Description
Immutable snapshot of what a current overlay should describe, used by `refreshVerifierIfCurrent` so the refresh path can validate entries and placements against one consistent target instead of re-reading HEAD and the manifest for each check. The `repositoryDirectory` component is stored in absolute normalized form by `currentOverlayTarget`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Absolute normalized repository root. |
| `commitId` | `String` | Full HEAD commit id the overlay should show. |
| `siteId` | `String` | Default site id from the committed manifest. |
| `dimension` | `String` | Dimension the overlay belongs to. |
| `cacheFile` | `Path` | Current commit-tagged cache file. |
| `overlayName` | `String` | Expected placement name. |
| `descriptor` | `LvcTrackingOverlayDescriptor` | Descriptor built from the target. |

### Returns
`OverlayTarget` instance.

---

## descriptorMatchesTarget

### Signature
```java
private static boolean descriptorMatchesTarget(LvcTrackingOverlayDescriptor descriptor, OverlayTarget target)
```

### Description
Delegates to `LvcTrackingOverlayDescriptor.matches` with the target's commit id, site id, dimension, cache file, and overlay name, which compares all five fields plus the normalized cache path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `descriptor` | `LvcTrackingOverlayDescriptor` | Descriptor to validate. |
| `target` | `OverlayTarget` | Expected identity. |

### Returns
`true` when the descriptor matches the target.

---

## See Also

- **Software Detailed Design:** [LvcTrackingOverlayService_SDD.md](./LvcTrackingOverlayService_SDD.md)
