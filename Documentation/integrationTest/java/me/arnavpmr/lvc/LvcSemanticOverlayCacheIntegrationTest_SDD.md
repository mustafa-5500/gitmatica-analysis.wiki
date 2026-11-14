# LvcSemanticOverlayCacheIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcSemanticOverlayCacheIntegrationTest.md](./LvcSemanticOverlayCacheIntegrationTest.md)  
> **Source File:** [LvcSemanticOverlayCacheIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticOverlayCacheIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `currentOverlayCacheRejectsParentPreviewDescriptors()`](#6-currentoverlaycacherejectsparentpreviewdescriptors)
- [7. `trackingOverlayRevisionTargetsCurrentParentAndRootAir()`](#7-trackingoverlayrevisiontargetscurrentparentandrootair)
- [8. `trackingOverlayDisplayNameIncludesShortHeadCommit()`](#8-trackingoverlaydisplaynameincludesshortheadcommit)
- [9. `semanticTrackingOverlayCacheIsFileBacked()`](#9-semantictrackingoverlaycacheisfilebacked)
- [10. `corruptSemanticTrackingOverlayDescriptorIsRecoverable()`](#10-corruptsemantictrackingoverlaydescriptorisrecoverable)


## Usage

The suite runs from `LvcSemanticStorageIntegrationTest.runAll()` after the repository-lifecycle suite. Each scenario initializes a semantic repository in a `Files.createTempDirectory` directory and calls the overlay-cache service and revision resolver directly on the integration-test thread. The revision resolution and display-name cases only need Git metadata; the cases that write or read an actual cache file call `bootstrapMinecraft()` first because the schematic builder touches Minecraft block states. No Litematica placement or client world is required, and the cached `.litematic` files are written under the repository's `.git/lvc-cache` directory.

---

## 1. Overview

`LvcSemanticOverlayCacheIntegrationTest` documents the cache that lets Gitmatica show a saved version as a tracking overlay without rebuilding the schematic on every frame. The cache consists of a generated `.litematic` file under `.git/lvc-cache` plus a small JSON descriptor at `.git/lvc-cache/tracking-overlay.json` that records the commit id, site id, dimension, cache file path, overlay name, and an optional revision. The suite verifies that the descriptor is honored only when it describes the current revision: an absent `revision` is treated as `current` for backward compatibility, but `parent` previews must never be reused as the current overlay.

The revision cases pin the `CURRENT`/`PARENT` semantics, including the root-commit edge case where a parent does not exist and the overlay is an air schematic that clears the placement. The display-name case fixes the naming convention `<project> @ <short HEAD>` used in Litematica's overlay list, and the corruption case defines the recovery rule: an unreadable descriptor is a cache miss, not an error.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticOverlayCacheIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.bootstrapMinecraft;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.placementAt;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.player;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.singleLineSite;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import com.google.gson.JsonObject;
import org.eclipse.jgit.api.Git;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayRevision;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayRevisionResolver;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayRevisionTarget;
```

- `LvcSemanticRepository`  -  project initialization and site commits that create the commits under test.
- `LvcTrackingOverlayService`  -  display-name generation, cache-file writing, and `isSemanticTrackingCacheCurrent`.
- Static `LvcIntegrationFixtures` imports  -  `bootstrapMinecraft`, `singleLineSite`, `placementAt`, and `player` build the repositories.
- `StandardCharsets`, `Files`, `Path`  -  descriptor reads/writes and cache-directory assertions.
- `JsonObject`  -  hand-authored and corrupted cache descriptors.
- `Git`  -  opens the project to assert the cache does not dirty tracked files.
- `LvcTrackingOverlayRevision`, `LvcTrackingOverlayRevisionResolver`, `LvcTrackingOverlayRevisionTarget`  -  the revision enum, its resolver, and the resolved commit/air-schematic descriptor.

---

## 3. Class Declaration

```java
final class LvcSemanticOverlayCacheIntegrationTest
{
```

A package-private final class with only static members and a private constructor: a `runAll`-style suite driven by `IntegrationTestSupport.run`.

---

## 4. Constructor

```java
private LvcSemanticOverlayCacheIntegrationTest()
```

Empty private constructor that prevents instantiation of the static suite.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Runs the five overlay-cache scenarios through `IntegrationTestSupport.run`, which labels each case, prints `[PASS]`/`[FAIL]`, and rethrows the first failure. The registration order is display name, revision targets, file-backed cache, parent-descriptor rejection, and corrupt-descriptor recovery, which differs from the declaration order in the file. Each scenario uses its own temporary repository.

---

## 6. `currentOverlayCacheRejectsParentPreviewDescriptors()`

```java
private static void currentOverlayCacheRejectsParentPreviewDescriptors() throws Exception
```

Initializes `Parent Cache`, computes the expected overlay name `Parent Cache @ <short commit id>`, and calls `writeSemanticTrackingCacheFile` to create a real cache file. It then overwrites `.git/lvc-cache/tracking-overlay.json` with a hand-built `JsonObject` containing `commitId`, `siteId` `main`, `dimension` `minecraft:overworld`, the normalized absolute `cacheFile` path, `overlayName`, and `revision` `current`; `isSemanticTrackingCacheCurrent` must return `true`. Removing the `revision` property must also return `true`, documenting that descriptors written before the revision field existed are still treated as current. Setting `revision` to `parent` must return `false`, so a parent preview can never be reused as the current overlay and must be rebuilt.

---

## 7. `trackingOverlayRevisionTargetsCurrentParentAndRootAir()`

```java
private static void trackingOverlayRevisionTargetsCurrentParentAndRootAir() throws Exception
```

Initializes `Revision Overlay` and resolves both revisions with `LvcTrackingOverlayRevisionResolver.resolve`: at the root commit, `CURRENT` must return the root commit id with `airSchematic()` `false`, while `PARENT` must return a `null` source commit id with `airSchematic()` `true`, so a missing parent is represented by an air overlay. The scenario then commits a change with a dirt reader, resolves again, and requires `CURRENT` to follow the new commit and `PARENT` to resolve to the root commit with a non-air schematic. This pins first-parent semantics for the parent preview and the root fallback.

---

## 8. `trackingOverlayDisplayNameIncludesShortHeadCommit()`

```java
private static void trackingOverlayDisplayNameIncludesShortHeadCommit() throws Exception
```

Calls `trackingOverlayDisplayName` on an empty temporary directory and requires the supplied base name `Display Project` to be returned unchanged when no `HEAD` exists. It then initializes a project with the same name and asserts the result equals `Display Project @ ` plus the first eight characters of the initial commit id, which is the label Litematica shows for the cached overlay.

---

## 9. `semanticTrackingOverlayCacheIsFileBacked()`

```java
private static void semanticTrackingOverlayCacheIsFileBacked() throws Exception
```

Initializes `File Overlay` and computes the expected cache directory `<repo>/.git/lvc-cache`. `writeSemanticTrackingCacheFile` must return a file whose parent is that normalized directory, whose name starts with `tracking-overlay-` and ends with `.litematic`, and which exists on disk. A second synchronous write must return a different path and create a second file, so each build writes a fresh generated name instead of overwriting the previous cache. Opening the project with JGit must report a clean status because the cache lives inside `.git` and is not tracked.

---

## 10. `corruptSemanticTrackingOverlayDescriptorIsRecoverable()`

```java
private static void corruptSemanticTrackingOverlayDescriptorIsRecoverable() throws Exception
```

Initializes `Corrupt Overlay`, writes a valid cache file, and then replaces `.git/lvc-cache/tracking-overlay.json` with the single character `{`. `isSemanticTrackingCacheCurrent` must return `false` instead of throwing, so a truncated or malformed descriptor is treated as a cache miss and the overlay is rebuilt from the commit. The case protects users from a permanently broken overlay after an interrupted write.
