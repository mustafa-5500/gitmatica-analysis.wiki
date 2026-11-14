# LvcSemanticManifestIntegrationTest

> **Software Detailed Documentation:** [LvcSemanticManifestIntegrationTest_SDD.md](./LvcSemanticManifestIntegrationTest_SDD.md)  
> **Source File:** [LvcSemanticManifestIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticManifestIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticManifestIntegrationTest (Constructor)](#lvcsemanticmanifestintegrationtest-constructor)
- [runAll](#runall)
- [semanticManifestAndLocalStateRoundTrip](#semanticmanifestandlocalstateroundtrip)
- [semanticManifestAllowsOverlappingRegionsAsTrackedUnionMasks](#semanticmanifestallowsoverlappingregionsastrackedunionmasks)
- [projectServiceMapsSelectionToSemanticSite](#projectservicemapsselectiontosemanticsite)
- [projectServiceUpdatesRegionsFromExistingPlacementOrigin](#projectserviceupdatesregionsfromexistingplacementorigin)
- [trackingOverlayFirstLoadUsesSeededProjectOrigin](#trackingoverlayfirstloadusesseededprojectorigin)
- [projectServiceCreatesEmptyBrowserProjectWithoutCommit](#projectservicecreatesemptybrowserprojectwithoutcommit)
- [projectSummaryToleratesMissingLocalStateWithoutCreatingIt](#projectsummarytoleratesmissinglocalstatewithoutcreatingit)
- [See Also](#see-also)


## Usage

`LvcSemanticManifestIntegrationTest` covers the boundary between a Litematica area selection and the versioned semantic project: how `lvc.json` serializes, how selection boxes become manifest regions and a site placement, how an empty "manual" project is created, and what an unloaded local placement does to the project summary. It is package-private and stateless; `runAll()` is reached from `LvcSemanticStorageIntegrationTest.runAll()` and therefore from the Gradle `integrationTest` task. Fixtures come from `LvcIntegrationFixtures` (area selections built from JSON boxes, site placements, players) and `LvcSemanticTestSupport` (`readOnlyCapturedChunk` for reading a captured chunk back out of the object store). Capture cases read the world through `FakeWorldReader`, and every repository is a temp directory.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticManifestIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcSemanticManifestIntegrationTest (Constructor)

### Signature
```java
private LvcSemanticManifestIntegrationTest()
```

### Description
Private no-op constructor; the class is a static harness and is never instantiated.

### Parameters
None.

### Returns
`LvcSemanticManifestIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Runs the seven cases in source order through `IntegrationTestSupport.run`, covering manifest JSON shape, overlap handling, selection-to-site mapping, region updates, overlay origin seeding, empty-project creation and summary tolerance. The first failure is printed as `[FAIL]` and rethrown, so later cases do not run.

### Parameters
None.

### Returns
`void`

---

## semanticManifestAndLocalStateRoundTrip

### Signature
```java
private static void semanticManifestAndLocalStateRoundTrip() throws Exception
```

### Description
Builds a two-site manifest (`overworld_main` with region `storage` and one hash reference, `overworld_remote` with region `dropoff` and none, both in `minecraft:overworld`) and round-trips it through `LvcManifestJsonCodec`. The encoded JSON must have exactly the top-level keys `format`, `name` and `sites`, must reference an external `hash_index`, and must not contain `content`, `chunk_size`, `hash_index_format`, `full_hashes`, `tracked_hashes` or `chunks`. Decoding restores the name, hydrates `LvcManifest.Content.defaultContent()`, keeps both same-dimension sites, resolves the first site's `hashIndex()` to `indexes/overworld_main.lvcidx`, and leaves both hash maps empty because they live in the index file.

### Parameters
None.

### Returns
`void`

---

## semanticManifestAllowsOverlappingRegionsAsTrackedUnionMasks

### Signature
```java
private static void semanticManifestAllowsOverlappingRegionsAsTrackedUnionMasks() throws Exception
```

### Description
Defines two regions that share one block (`a` covering `[0,0,0]` size `[2,1,1]` and `b` at `[1,0,0]` size `[2,1,1]`), captures the site with `LvcCaptureEngine.captureSite` over a `FakeWorldReader` that overrides the shared position to `minecraft:dirt`, and asserts that region definitions stay separate while the tracked mask is the union: three tracked positions, three reader requests (the overlap is read once), and block states `stone`, `dirt`, `stone` at ordinals `0`–`2`.

### Parameters
None.

### Returns
`void`

---

## projectServiceMapsSelectionToSemanticSite

### Signature
```java
private static void projectServiceMapsSelectionToSemanticSite()
```

### Description
Converts an `AreaSelection` named `Farm` with boxes `Main Storage` and `Main/Storage` into a site via `LvcProjectSelectionStorage.createMainSiteFromSelection`, then builds a placement with `createSitePlacement(selection.getEffectiveOrigin(), "minecraft:overworld")`. The site must have id `main`, the overworld dimension, two regions, ids `main_storage` and `main_storage_2` (the second is uniqued because both names normalize to the same id), region `min` `[0,0,0]` relative to the origin, inclusive size `[2,2,2]` for the two-corner box, and the placement must keep the world origin `[10,64,10]`.

### Parameters
None.

### Returns
`void`

---

## projectServiceUpdatesRegionsFromExistingPlacementOrigin

### Signature
```java
private static void projectServiceUpdatesRegionsFromExistingPlacementOrigin()
```

### Description
Calls `LvcProjectSelectionStorage.createRegionsFromSelection` with an existing `line` region and a selection box that extends from `(10,64,10)` to `(26,64,10)`, using `(10,64,10)` as the placement origin. The rebuilt region keeps id `line`, stays relative to the existing origin (`min` `[0,0,0]`), and grows to `[17,1,1]`. A second call with a same-bounds box renamed `Renamed Line` keeps the id `line` while updating the display name, showing that identity follows bounds, not names.

### Parameters
None.

### Returns
`void`

---

## trackingOverlayFirstLoadUsesSeededProjectOrigin

### Signature
```java
private static void trackingOverlayFirstLoadUsesSeededProjectOrigin() throws Exception
```

### Description
Creates a site and placement from a selection whose first box is `Storage` at `(20,70,20)` and second is `Barn` at `(10,64,10)`, seeds the origin with `LvcTrackingOverlayService.seedTrackingOverlayOrigin`, and resolves it with `resolveSitePlacementForTrackingOverlay`. The resolved origin must be `[10,64,10]`, the selection-derived origin, not the first box corner, so the first overlay load places the schematic where the player built the selection.

### Parameters
None.

### Returns
`void`

---

## projectServiceCreatesEmptyBrowserProjectWithoutCommit

### Signature
```java
private static void projectServiceCreatesEmptyBrowserProjectWithoutCommit() throws Exception
```

### Description
Creates a manual project through `LvcSemanticProjectOperations.createEmptyProject` and asserts the initial state: `lvc.json` and `.git` exist, no `local.json` and no `README.md` are generated, `LvcRepository.resolveHead` is `null`, `LvcGitHistoryOps.listCommits` is empty, and the current branch is `refs/heads/` plus `LvcGitBranchOps.DEFAULT_BRANCH`. The manifest's `main` site starts with no regions, no full hashes and no tracked hashes, and `LvcSemanticProjectEditor.createRegion` fails with `LvcUserActionException` reason `MISSING_PLACEMENT` because no placement is loaded. The case then writes a region into the manifest, saves it with `LvcSemanticRepository.writeVersionedProjectFiles`, commits with `commitSite` over a `FakeWorldReader("minecraft:stone")` at origin `(12,65,-4)`, and asserts the first commit becomes HEAD with one region, one full hash and a tracked hash for every full hash.

### Parameters
None.

### Returns
`void`

---

## projectSummaryToleratesMissingLocalStateWithoutCreatingIt

### Signature
```java
private static void projectSummaryToleratesMissingLocalStateWithoutCreatingIt() throws Exception
```

### Description
Summarizes a freshly created empty project with `LvcProjectCatalog.summarize(new LvcProject("Summary Project", repoDir))`. The summary must still report the manifest name, must report `origin()` as `null` because no placement is loaded, and must not write `local.json` as a side effect of reading.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcSemanticManifestIntegrationTest_SDD.md](./LvcSemanticManifestIntegrationTest_SDD.md)
