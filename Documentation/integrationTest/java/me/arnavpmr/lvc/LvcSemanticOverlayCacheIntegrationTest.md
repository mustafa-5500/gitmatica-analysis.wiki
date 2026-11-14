# LvcSemanticOverlayCacheIntegrationTest

> **Software Detailed Documentation:** [LvcSemanticOverlayCacheIntegrationTest_SDD.md](./LvcSemanticOverlayCacheIntegrationTest_SDD.md)  
> **Source File:** [LvcSemanticOverlayCacheIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticOverlayCacheIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticOverlayCacheIntegrationTest (Constructor)](#lvcsemanticoverlaycacheintegrationtest-constructor)
- [runAll](#runall)
- [currentOverlayCacheRejectsParentPreviewDescriptors](#currentoverlaycacherejectsparentpreviewdescriptors)
- [trackingOverlayRevisionTargetsCurrentParentAndRootAir](#trackingoverlayrevisiontargetscurrentparentandrootair)
- [trackingOverlayDisplayNameIncludesShortHeadCommit](#trackingoverlaydisplaynameincludesshortheadcommit)
- [semanticTrackingOverlayCacheIsFileBacked](#semantictrackingoverlaycacheisfilebacked)
- [corruptSemanticTrackingOverlayDescriptorIsRecoverable](#corruptsemantictrackingoverlaydescriptorisrecoverable)
- [See Also](#see-also)


## Usage

`LvcSemanticOverlayCacheIntegrationTest` covers the semantic tracking-overlay cache: how a project's overlay name embeds the short `HEAD` commit, how the `CURRENT` and `PARENT` revisions resolve (including the air overlay at a root commit), where the cached `.litematic` is written, and when a cache file may be reused. `LvcSemanticStorageIntegrationTest.runAll()` invokes it after the repository-lifecycle suite. Cases create temporary semantic repositories from `LvcIntegrationFixtures` and `FakeWorldReader` and call `LvcTrackingOverlayService`, `LvcTrackingOverlayRevisionResolver`, and `LvcTrackingOverlayRevision`. Only the cases that materialize block states call `bootstrapMinecraft()`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticOverlayCacheIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcSemanticOverlayCacheIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcSemanticOverlayCacheIntegrationTest.java" <<FileLevel>> as file_LvcSemanticOverlayCacheIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticOverlayCacheIntegrationTest {
    component "LvcSemanticOverlayCacheIntegrationTest.java::<b>LvcSemanticOverlayCacheIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticOverlayCacheIntegrationTest.java::<b>corruptSemanticTrackingOverlayDescriptorIsRecoverable()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticOverlayCacheIntegrationTest.java::<b>currentOverlayCacheRejectsParentPreviewDescriptors()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticOverlayCacheIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticOverlayCacheIntegrationTest.java::<b>semanticTrackingOverlayCacheIsFileBacked()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticOverlayCacheIntegrationTest.java::<b>trackingOverlayDisplayNameIncludesShortHeadCommit()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticOverlayCacheIntegrationTest.java::<b>trackingOverlayRevisionTargetsCurrentParentAndRootAir()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "assertEquals()" as ext_15
cloud "assertNotNull()" as ext_18
cloud "assertTrue()" as ext_10
cloud "bootstrapMinecraft()" as ext_1
cloud "commit()" as ext_12
cloud "commitSite()" as ext_17
cloud "initProject()" as ext_2
cloud "isSemanticTrackingCacheCurrent()" as ext_11
cloud "normalize()" as ext_6
cloud "placementAt()" as ext_4
cloud "player()" as ext_5
cloud "remove()" as ext_13
cloud "resolve()" as ext_7
cloud "run()" as ext_14
cloud "singleLineSite()" as ext_3
cloud "trackingOverlayDisplayName()" as ext_16
cloud "writeSemanticTrackingCacheFile()" as ext_8
cloud "writeString()" as ext_9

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
m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_12
m_3 --> ext_8
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_9
m_3 --> ext_10
m_3 --> ext_11
m_3 --> ext_13
m_4 --> ext_14
m_5 --> ext_1
m_5 --> ext_2
m_5 --> ext_3
m_5 --> ext_4
m_5 --> ext_5
m_5 --> ext_6
m_5 --> ext_7
m_5 --> ext_8
m_5 --> ext_15
m_5 --> ext_10
m_6 --> ext_15
m_6 --> ext_16
m_6 --> ext_2
m_6 --> ext_3
m_6 --> ext_4
m_6 --> ext_5
m_6 --> ext_12
m_7 --> ext_2
m_7 --> ext_3
m_7 --> ext_4
m_7 --> ext_5
m_7 --> ext_7
m_7 --> ext_15
m_7 --> ext_12
m_7 --> ext_10
m_7 --> ext_17
m_7 --> ext_18
@enduml
```

PlantUML sources: [light theme](LvcSemanticOverlayCacheIntegrationTest_decomposition_light.puml) · [dark theme](LvcSemanticOverlayCacheIntegrationTest_decomposition_dark.puml)

---

## LvcSemanticOverlayCacheIntegrationTest (Constructor)

### Signature
```java
private LvcSemanticOverlayCacheIntegrationTest()
```

### Description
Private no-op constructor that keeps this static suite non-instantiable.

### Parameters
None.

### Returns
`LvcSemanticOverlayCacheIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Registers and runs the five overlay-cache scenarios through `IntegrationTestSupport.run`, which labels each case, prints `[PASS]`/`[FAIL]`, and rethrows the first failure. Registration order is display name, revision targets, file-backed cache, parent-descriptor rejection, and corrupt-descriptor recovery.

### Parameters
None.

### Returns
`void`

---

## currentOverlayCacheRejectsParentPreviewDescriptors

### Signature
```java
private static void currentOverlayCacheRejectsParentPreviewDescriptors() throws Exception
```

### Description
Writes a real cache file, then authors `.git/lvc-cache/tracking-overlay.json` with `commitId`, `siteId` `main`, `dimension` `minecraft:overworld`, the absolute `cacheFile` path, `overlayName`, and `revision` `current`; `isSemanticTrackingCacheCurrent` must return `true`. Removing `revision` must still be accepted for legacy descriptors, while setting `revision` to `parent` must make the current cache invalid so the overlay rebuilds instead of showing a parent preview as current content.

### Parameters
None.

### Returns
`void`

---

## trackingOverlayRevisionTargetsCurrentParentAndRootAir

### Signature
```java
private static void trackingOverlayRevisionTargetsCurrentParentAndRootAir() throws Exception
```

### Description
Resolves both revisions against a single root commit: `CURRENT` must point at that commit and not be an air schematic, while `PARENT` must have no source commit (`null`) and be an air schematic. After a second commit, `CURRENT` must point at it and `PARENT` at the first commit with a non-air schematic, so the root case becomes a normal first-parent preview.

### Parameters
None.

### Returns
`void`

---

## trackingOverlayDisplayNameIncludesShortHeadCommit

### Signature
```java
private static void trackingOverlayDisplayNameIncludesShortHeadCommit() throws Exception
```

### Description
For a directory without a `HEAD`, `trackingOverlayDisplayName` must return the supplied base name unchanged (`Display Project`). After initializing a project, it must return `Display Project @ <first 8 characters of the commit id>`.

### Parameters
None.

### Returns
`void`

---

## semanticTrackingOverlayCacheIsFileBacked

### Signature
```java
private static void semanticTrackingOverlayCacheIsFileBacked() throws Exception
```

### Description
Calls `writeSemanticTrackingCacheFile` for a one-block project and asserts the returned file's parent is `<repo>/.git/lvc-cache`, its name starts with `tracking-overlay-` and ends with `.litematic`, and the file exists. A second write must return a different path and create another file, and the project's Git status must remain clean because the cache lives under `.git`.

### Parameters
None.

### Returns
`void`

---

## corruptSemanticTrackingOverlayDescriptorIsRecoverable

### Signature
```java
private static void corruptSemanticTrackingOverlayDescriptorIsRecoverable() throws Exception
```

### Description
Writes a valid cache file, overwrites `.git/lvc-cache/tracking-overlay.json` with `{`, and asserts `isSemanticTrackingCacheCurrent` returns `false`. A malformed descriptor is therefore treated as a cache miss so the overlay can be rebuilt rather than failing the overlay flow.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcSemanticOverlayCacheIntegrationTest_SDD.md](./LvcSemanticOverlayCacheIntegrationTest_SDD.md)
