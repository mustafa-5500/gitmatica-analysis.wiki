# LvcSemanticManifestIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcSemanticManifestIntegrationTest.md](./LvcSemanticManifestIntegrationTest.md)  
> **Source File:** [LvcSemanticManifestIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticManifestIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `semanticManifestAndLocalStateRoundTrip()`](#6-semanticmanifestandlocalstateroundtrip)
- [7. `semanticManifestAllowsOverlappingRegionsAsTrackedUnionMasks()`](#7-semanticmanifestallowsoverlappingregionsastrackedunionmasks)
- [8. `projectServiceMapsSelectionToSemanticSite()`](#8-projectservicemapsselectiontosemanticsite)
- [9. `projectServiceUpdatesRegionsFromExistingPlacementOrigin()`](#9-projectserviceupdatesregionsfromexistingplacementorigin)
- [10. `trackingOverlayFirstLoadUsesSeededProjectOrigin()`](#10-trackingoverlayfirstloadusesseededprojectorigin)
- [11. `projectServiceCreatesEmptyBrowserProjectWithoutCommit()`](#11-projectservicecreatesemptybrowserprojectwithoutcommit)
- [12. `projectSummaryToleratesMissingLocalStateWithoutCreatingIt()`](#12-projectsummarytoleratesmissinglocalstatewithoutcreatingit)


## Usage

The cases here run whenever the project-file format, the selection-to-manifest mapping, or the empty-project flow changes, because those three pieces decide what a player actually versions. `runAll()` is invoked by `LvcSemanticStorageIntegrationTest.runAll()` and so rides along with the Gradle `integrationTest` task; nothing in the class needs a client world, a running server, or a tick loop, and only the capture case needs more than filesystem access. Fixtures are in-memory `AreaSelection` JSON, `FakeWorldReader`, and temp repositories, so the suite is deterministic and safe to run repeatedly.

---

## 1. Overview

`LvcSemanticManifestIntegrationTest` pins the interface between Litematica's area selection and Gitmatica's semantic project model. It checks the manifest JSON contract (`LvcManifestJsonCodec`), the union-mask behavior of overlapping regions (`LvcCaptureEngine.captureSite` + `FakeWorldReader`), the selection-to-site mapping (`LvcProjectSelectionStorage`), region identity across resize and rename, the seeding of the tracking-overlay origin (`LvcTrackingOverlayService`), the manual/empty project flow (`LvcSemanticProjectOperations`, `LvcSemanticRepository`, `LvcSemanticProjectEditor`) and the read-only nature of `LvcProjectCatalog.summarize`.

Two invariants recur. First, `lvc.json` is a small, stable document: it names the project and its sites, points at an external hash index, and carries no full hashes, tracked hashes, chunk records or content settings  -  so the file stays diff-friendly and old content blocks from user edits or older builds are ignored on read and dropped on rewrite. Second, geometry is normalized once, at the selection boundary: region bounds stored in the manifest are relative to the placement origin, overlapping regions stay separate as definitions but collapse to a union tracked mask at capture time, and region ids are derived and uniqued rather than trusted from display names.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticManifestIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcSemanticManifestIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcSemanticManifestIntegrationTest.java" <<FileLevel>> as file_LvcSemanticManifestIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticManifestIntegrationTest {
    component "LvcSemanticManifestIntegrationTest.java::<b>LvcSemanticManifestIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticManifestIntegrationTest.java::<b>projectServiceCreatesEmptyBrowserProjectWithoutCommit()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticManifestIntegrationTest.java::<b>projectServiceMapsSelectionToSemanticSite()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticManifestIntegrationTest.java::<b>projectServiceUpdatesRegionsFromExistingPlacementOrigin()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticManifestIntegrationTest.java::<b>projectSummaryToleratesMissingLocalStateWithoutCreatingIt()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticManifestIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticManifestIntegrationTest.java::<b>semanticManifestAllowsOverlappingRegionsAsTrackedUnionMasks()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticManifestIntegrationTest.java::<b>semanticManifestAndLocalStateRoundTrip()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticManifestIntegrationTest.java::<b>trackingOverlayFirstLoadUsesSeededProjectOrigin()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "LvcIntPosition()" as ext_36
cloud "LvcProject()" as ext_31
cloud "Region()" as ext_16
cloud "Site()" as ext_34
cloud "areaSelectionFromBoxes()" as ext_23
cloud "assertEquals()" as ext_3
cloud "assertNotNull()" as ext_21
cloud "assertTrue()" as ext_4
cloud "blockStateAtTrackedOrdinal()" as ext_41
cloud "boxJson()" as ext_24
cloud "captureSite()" as ext_37
cloud "commit()" as ext_22
cloud "commitSite()" as ext_18
cloud "contains()" as ext_43
cloud "create()" as ext_33
cloud "createEmptyProject()" as ext_1
cloud "createMainSiteFromSelection()" as ext_25
cloud "createRegion()" as ext_11
cloud "createRegionsFromSelection()" as ext_29
cloud "createSitePlacement()" as ext_26
cloud "decode()" as ext_44
cloud "defaultContent()" as ext_45
cloud "encode()" as ext_42
cloud "exists()" as ext_6
cloud "hasLegacySerializedContent()" as ext_46
cloud "id()" as ext_27
cloud "isTracked()" as ext_40
cloud "listCommits()" as ext_8
cloud "of()" as ext_15
cloud "origin()" as ext_28
cloud "placementAt()" as ext_19
cloud "player()" as ext_20
cloud "readManifest()" as ext_9
cloud "readOnlyCapturedChunk()" as ext_38
cloud "reason()" as ext_12
cloud "repositoryDirectory()" as ext_2
cloud "resolve()" as ext_5
cloud "resolveHead()" as ext_7
cloud "resolveSitePlacementForTrackingOverlay()" as ext_48
cloud "run()" as ext_32
cloud "seedTrackingOverlayOrigin()" as ext_47
cloud "setBlock()" as ext_35
cloud "site()" as ext_10
cloud "summarize()" as ext_30
cloud "trackedCount()" as ext_39
cloud "withRegions()" as ext_14
cloud "withSite()" as ext_13
cloud "writeVersionedProjectFiles()" as ext_17

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_2 --> ext_9
m_2 --> ext_10
m_2 --> ext_11
m_2 --> ext_12
m_2 --> ext_13
m_2 --> ext_14
m_2 --> ext_15
m_2 --> ext_16
m_2 --> ext_17
m_2 --> ext_18
m_2 --> ext_19
m_2 --> ext_20
m_2 --> ext_21
m_2 --> ext_22
m_3 --> ext_23
m_3 --> ext_15
m_3 --> ext_24
m_3 --> ext_25
m_3 --> ext_26
m_3 --> ext_3
m_3 --> ext_27
m_3 --> ext_28
m_4 --> ext_16
m_4 --> ext_15
m_4 --> ext_23
m_4 --> ext_24
m_4 --> ext_29
m_4 --> ext_3
m_4 --> ext_27
m_5 --> ext_1
m_5 --> ext_2
m_5 --> ext_30
m_5 --> ext_31
m_5 --> ext_3
m_5 --> ext_28
m_5 --> ext_4
m_5 --> ext_6
m_5 --> ext_5
m_6 --> ext_32
m_7 --> ext_33
m_7 --> ext_15
m_7 --> ext_34
m_7 --> ext_16
m_7 --> ext_10
m_7 --> ext_35
m_7 --> ext_36
m_7 --> ext_37
m_7 --> ext_19
m_7 --> ext_38
m_7 --> ext_3
m_7 --> ext_39
m_7 --> ext_4
m_7 --> ext_40
m_7 --> ext_41
m_8 --> ext_34
m_8 --> ext_15
m_8 --> ext_16
m_8 --> ext_33
m_8 --> ext_42
m_8 --> ext_3
m_8 --> ext_4
m_8 --> ext_43
m_8 --> ext_44
m_8 --> ext_45
m_8 --> ext_46
m_9 --> ext_23
m_9 --> ext_15
m_9 --> ext_24
m_9 --> ext_25
m_9 --> ext_26
m_9 --> ext_47
m_9 --> ext_48
m_9 --> ext_3
m_9 --> ext_28
@enduml
```

PlantUML sources: [light theme](LvcSemanticManifestIntegrationTest_decomposition_light.puml) · [dark theme](LvcSemanticManifestIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.storage.LvcManifestJsonCodec;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.git.LvcGitHistoryOps;
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import me.arnavpmr.lvc.semantic.LvcSemanticProjectOperations;
import me.arnavpmr.lvc.semantic.LvcSemanticProjectEditor;
import me.arnavpmr.lvc.semantic.LvcEmptyProjectResult;
import me.arnavpmr.lvc.project.LvcProjectSelectionStorage;
import me.arnavpmr.lvc.project.LvcProjectCatalog;
import me.arnavpmr.lvc.project.LvcProjectSummary;
import me.arnavpmr.lvc.project.LvcProject;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.areaSelectionFromBoxes;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.boxJson;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.objectId;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.placementAt;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.player;
import static me.arnavpmr.lvc.LvcSemanticTestSupport.*;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Map;
import java.util.Set;
import com.google.gson.JsonParser;
import net.minecraft.core.BlockPos;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.Constants;
import fi.dy.masa.litematica.selection.AreaSelection;
import me.arnavpmr.lvc.capture.LvcCaptureEngine;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.storage.LvcRepository;
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
```

- `LvcIntegrationFixtures` (static)  -  `areaSelectionFromBoxes`/`boxJson` build Litematica selections from JSON, `placementAt` and `player` build the site placement and commit identity, `objectId` gives a content hash for arbitrary text.
- `LvcSemanticTestSupport.*`  -  wildcard import used for `readOnlyCapturedChunk`, which decodes the single object a capture result references.
- `com.google.gson.JsonParser`, `java.util.Set`  -  asserting the exact top-level key set of the manifest JSON.
- `java.nio.file` and `java.util.List`/`Map`  -  temp repositories and manifest/site literals.
- `net.minecraft.core.BlockPos` and `fi.dy.masa.litematica.selection.AreaSelection`  -  the selection objects the project service consumes.
- JGit (`org.eclipse.jgit.api.Git`, `org.eclipse.jgit.lib.Constants`)  -  opening the created repository to assert its branch and HEAD.
- Gitmatica  -  `LvcCaptureEngine`, the `LvcChunk`/`LvcIntPosition`/`LvcManifest`/`LvcSitePlacement` model, `LvcRepository` for HEAD resolution, and the storage, overlay, git, semantic and project services under test.

---

## 3. Class Declaration

```java
final class LvcSemanticManifestIntegrationTest
{
```

A package-private `final` class with no superclass or interfaces. Each method is self-contained: it either works on an in-memory manifest or creates its own temp directory, so the declared order in `runAll` is the only sequencing that matters.

---

## 4. Constructor

```java
private LvcSemanticManifestIntegrationTest()
```

Empty private constructor that prevents instantiation. There are no instance fields and no shared fixtures, which is why the temp directories created inside individual cases are never cleaned up by the class itself.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Registers seven `IntegrationTestSupport.run` cases in source order, spanning the manifest JSON contract, overlapping-region capture, selection mapping, region updates, overlay origin seeding, empty-project creation and summary behavior. `IntegrationTestSupport.run` prints `[PASS]`/`[FAIL]` per name and rethrows, so a broken manifest contract stops the batch before the project-flow cases run. The method takes no arguments and returns nothing; all setup lives inside the cases.

---

## 6. `semanticManifestAndLocalStateRoundTrip()`

```java
private static void semanticManifestAndLocalStateRoundTrip() throws Exception
```

Constructs `LvcManifest.Site` instances directly (`overworld_main` with region `storage` and a `sha256:` reference in `fullHashes`, `overworld_remote` with region `dropoff` and an empty map) and builds `LvcManifest.create("Gold Farm", ...)`. `LvcManifestJsonCodec.encode` must produce a document whose `JsonParser` key set is exactly `format`, `name`, `sites`, and whose text contains `hash_index` but none of `content`, `chunk_size`, `hash_index_format`, `full_hashes`, `tracked_hashes` or `chunks`  -  the assertions use raw substring checks because those keys must never reappear in the format.

Decoding restores the name, sets `content()` to `LvcManifest.Content.defaultContent()` (content settings are internal, not serialized), keeps both same-dimension sites, resolves site 0's `hashIndex()` to `indexes/overworld_main.lvcidx`, and leaves `fullHashes()`/`trackedHashes()` empty because the index file carries them. The last block injects an old `content` object into the JSON text, asserts `hasLegacySerializedContent` detects it for diagnostics, decodes it (the injected block must not override the defaults) and re-encodes, asserting `"content"` is gone from the rewritten document.

---

## 7. `semanticManifestAllowsOverlappingRegionsAsTrackedUnionMasks()`

```java
private static void semanticManifestAllowsOverlappingRegionsAsTrackedUnionMasks() throws Exception
```

Defines a site whose two regions overlap on one block: `a` at `[0,0,0]` with size `[2,1,1]` covers x `0..1`, `b` at `[1,0,0]` with the same size covers x `1..2`. `FakeWorldReader("minecraft:stone")` overrides x `1` to `minecraft:dirt`, and `LvcCaptureEngine.captureSite(repoDir, site, placementAt(0, 0, 0), reader)` produces the manifest hashes, which `readOnlyCapturedChunk` then decodes. The assertions separate definition from coverage: the site keeps two regions, the chunk tracks three positions (the union, not four reads), `reader.requestedPositions` has three entries so the shared block is read once, `isTracked` is true for ordinals `0`–`2`, and the ordinals decode as `stone`, `dirt`, `stone` in x order.

---

## 8. `projectServiceMapsSelectionToSemanticSite()`

```java
private static void projectServiceMapsSelectionToSemanticSite()
```

Builds an `AreaSelection` named `Farm` containing a two-corner box `Main Storage` (`(10,64,10)`–`(11,65,11)`) and a one-block box `Main/Storage` at `(20,70,20)`, then calls `LvcProjectSelectionStorage.createMainSiteFromSelection("Farm", "minecraft:overworld", selection)` and `createSitePlacement(selection.getEffectiveOrigin(), "minecraft:overworld")`. The assertions document the mapping rules: the MVP always produces one site with id `main`; each box becomes a region; ids are slugged from the box name, so `"Main Storage"` and `"Main/Storage"` both slug to `main_storage` and the second is uniqued to `main_storage_2`; the first region's `min()` is `[0,0,0]` because bounds are relative to the placement origin; its `size()` is `[2,2,2]` because Litematica corners are inclusive; and the placement keeps the world origin `[10,64,10]`.

---

## 9. `projectServiceUpdatesRegionsFromExistingPlacementOrigin()`

```java
private static void projectServiceUpdatesRegionsFromExistingPlacementOrigin()
```

Starts from an existing `line` region (`min` `[0,0,0]`, size `[1,1,1]`) and calls `LvcProjectSelectionStorage.createRegionsFromSelection(expandedSelection, new BlockPos(10, 64, 10), List.of(existing))` with a selection box spanning `(10,64,10)`–`(26,64,10)`. Passing the existing placement origin rather than the new selection origin is what keeps `min()` at `[0,0,0]` while the size grows to `[17,1,1]`, and the id `line` is preserved because the region was matched to the existing one. The second call renames the single-block box to `Renamed Line`; the id must stay `line` (bounds match) while `name()` becomes `"Renamed Line"`, which is the behavior the GUI's "update areas" flow depends on.

---

## 10. `trackingOverlayFirstLoadUsesSeededProjectOrigin()`

```java
private static void trackingOverlayFirstLoadUsesSeededProjectOrigin() throws Exception
```

Creates a site and placement from a selection whose boxes are `Storage` at `(20,70,20)` and `Barn` at `(10,64,10)`, then calls `LvcTrackingOverlayService.seedTrackingOverlayOrigin(repoDir, placement)` and `resolveSitePlacementForTrackingOverlay(repoDir, site)`. The resolved origin must be `[10,64,10]`, the placement origin derived from the whole selection  -  not the first box's corner  -  so the very first overlay load after project creation puts the schematic where the selection was made instead of at a stale cached origin.

---

## 11. `projectServiceCreatesEmptyBrowserProjectWithoutCommit()`

```java
private static void projectServiceCreatesEmptyBrowserProjectWithoutCommit() throws Exception
```

Creates a manual project with `LvcSemanticProjectOperations.createEmptyProject(gameDir, "Manual Project", "minecraft:overworld")` and validates the "empty but valid" state: the returned `projectName()` matches, `.git` and `lvc.json` exist, `local.json` and `README.md` do not (no local state and no generated readme), `LvcRepository.resolveHead` is `null` and `LvcGitHistoryOps.listCommits` is empty (no initial commit), and the branch is `refs/heads/` plus `LvcGitBranchOps.DEFAULT_BRANCH`. `LvcSemanticRepository.readManifest` must report a `main` site with zero regions, zero full hashes and zero tracked hashes.

It then asserts the placement precondition: `LvcSemanticProjectEditor.createRegion(repoDir, "First Area", BlockPos.ZERO, new BlockPos(1, 1, 1))` throws `LvcUserActionException` with reason `MISSING_PLACEMENT`, because a region cannot be added without a loaded placement. Finally it adds a region through `manifest.withSite(...)`/`withRegions(...)`, persists it with `writeVersionedProjectFiles`, commits through `commitSite` at origin `(12,65,-4)` over `FakeWorldReader("minecraft:stone")` and `player("ManualProject")`, and asserts the commit exists, becomes HEAD, keeps one region, records one full hash, and gives every full hash a tracked counterpart.

---

## 12. `projectSummaryToleratesMissingLocalStateWithoutCreatingIt()`

```java
private static void projectSummaryToleratesMissingLocalStateWithoutCreatingIt() throws Exception
```

Creates an empty project and calls `LvcProjectCatalog.summarize(new LvcProject("Summary Project", repoDir))`. Because nothing seeded a placement, `LvcProjectSummary.origin()` must be `null` while `name()` still comes from the manifest, and the summarize pass must not create `local.json` as a side effect. This keeps the project browser read-only: listing projects cannot mutate them, so the placement file is only written by an explicit load.
