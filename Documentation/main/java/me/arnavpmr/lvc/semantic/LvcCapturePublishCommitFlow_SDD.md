# LvcCapturePublishCommitFlow — Software Detailed Design

> **API Documentation:** [LvcCapturePublishCommitFlow.md](./LvcCapturePublishCommitFlow.md)  
> **Source File:** [LvcCapturePublishCommitFlow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcCapturePublishCommitFlow.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `initProject()`](#5-initproject)
- [6. `commitActiveSite()`](#6-commitactivesite)
- [7. `updateActiveSiteAreas()`](#7-updateactivesiteareas)
- [8. `readActiveSite()`](#8-readactivesite)
- [9. `validatePlacementDimension()`](#9-validateplacementdimension)
- [10. `normalizeCommitMessage()`](#10-normalizecommitmessage)
- [11. `ActiveSite` (record)](#11-activesite-record)
- [12. `origin()` (ActiveSite)](#12-origin-activesite)


## Usage

`LvcSemanticProjectOperations` calls this flow for the three world-touching project operations: project creation (`initProject`), save-version (`readActiveSite` + `commitActiveSite`) and update-areas (`readActiveSite` + `updateActiveSiteAreas`). The methods are invoked from the GUI or task thread that drives the workflow, but all capture and Git work is wrapped in `LvcWorldAccess.runOnSemanticCaptureWorld`, which executes the action inline when the supplied world is not a `ServerLevel` or is a `ServerLevel` already on the server thread, and otherwise submits it to the integrated server and blocks on the result. That makes each call synchronous and exception-transparent: `Exception`, `IOException` and `GitAPIException` reach the caller, while runtime exceptions from the server thread are rethrown unchanged.

---

## 1. Overview

The class is the commit-shaped layer between the GUI workflows and `LvcSemanticRepository`. It exists to keep the two concerns the repository does not own out of the repository itself: obtaining a world reader from the authoritative `Level` (through `LvcWorldBackend`, which selects direct, Servux or command-based access) and normalizing user input such as the commit message. Each of the three committing methods logs a start and a completion line through `LvcDiagnostics.debug`, including the resulting commit id so a failed or no-op save is distinguishable in the log.

The data flow is uniform: validate inputs and normalize the message, run an action on the authoritative world, inside it resolve `LvcWorldBackend` and create a `LvcWorldReader`, then call `LvcSemanticRepository.initProject`, `commitSite` or `updateSiteAreas`. The returned `LvcSemanticRepository.CommitResult` pairs the manifest that was written with a nullable `RevCommit` (`null` means the commit path found no changes to record). Invariants: the placement dimension must match the capture world; commit messages are non-blank after trimming; save-version refuses a site with no regions; the class owns no state, so every call re-derives its world reader and logs independently.

Nested types:

- `ActiveSite`  -  package-private record carrying the hydrated manifest, default site id, site and resolved placement between `readActiveSite` and the save/update calls.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCapturePublishCommitFlow.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcCapturePublishCommitFlow.java
skinparam packageStyle rectangle

rectangle "LvcCapturePublishCommitFlow.java" <<FileLevel>> as file_LvcCapturePublishCommitFlow {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCapturePublishCommitFlow {
    component "LvcCapturePublishCommitFlow.java::<b>ActiveSite()</b>" <<FunctionLevel>> as m_1
    component "LvcCapturePublishCommitFlow.java::<b>LvcCapturePublishCommitFlow()</b>" <<FunctionLevel>> as m_2
    component "LvcCapturePublishCommitFlow.java::<b>commitActiveSite()</b>" <<FunctionLevel>> as m_3
    component "LvcCapturePublishCommitFlow.java::<b>initProject()</b>" <<FunctionLevel>> as m_4
    component "LvcCapturePublishCommitFlow.java::<b>normalizeCommitMessage()</b>" <<FunctionLevel>> as m_5
    component "LvcCapturePublishCommitFlow.java::<b>origin()</b>" <<FunctionLevel>> as m_6
    component "LvcCapturePublishCommitFlow.java::<b>readActiveSite()</b>" <<FunctionLevel>> as m_7
    component "LvcCapturePublishCommitFlow.java::<b>updateActiveSiteAreas()</b>" <<FunctionLevel>> as m_8
    component "LvcCapturePublishCommitFlow.java::<b>validatePlacementDimension()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "LvcUserActionException()" as ext_16
cloud "blockPosFromList()" as ext_1
cloud "commit()" as ext_9
cloud "commitSite()" as ext_5
cloud "createReader()" as ext_8
cloud "debug()" as ext_3
cloud "defaultSiteId()" as ext_12
cloud "dimensionId()" as ext_15
cloud "id()" as ext_10
cloud "placement()" as ext_6
cloud "readManifest()" as ext_11
cloud "requireSitePlacement()" as ext_13
cloud "resolve()" as ext_7
cloud "runOnSemanticCaptureWorld()" as ext_4
cloud "site()" as ext_2
cloud "updateSiteAreas()" as ext_14

m_1 <--> m_6
m_1 --> ext_1
m_3 <--> m_5
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_9
m_4 --> ext_3
m_4 --> ext_10
m_4 --> ext_4
m_4 <--> m_4
m_4 --> ext_7
m_4 --> ext_8
m_4 --> ext_9
m_6 --> ext_1
m_6 <--> m_6
m_7 --> ext_11
m_7 --> ext_12
m_7 --> ext_2
m_7 --> ext_13
m_7 --> m_9
m_7 <--> m_1
m_8 <--> m_5
m_8 --> ext_3
m_8 --> ext_2
m_8 --> ext_4
m_8 --> ext_14
m_8 --> ext_6
m_8 --> ext_7
m_8 --> ext_8
m_8 --> ext_9
m_9 --> ext_15
m_9 --> ext_16
@enduml
```

PlantUML sources: [light theme](LvcCapturePublishCommitFlow_decomposition_light.puml) · [dark theme](LvcCapturePublishCommitFlow_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import java.io.IOException;
import java.nio.file.Path;
import java.util.List;
import java.util.Objects;
import net.minecraft.core.BlockPos;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcPlayerIdentity;
import me.arnavpmr.lvc.LvcUserActionException;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.project.LvcProjectPositions;
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.world.LvcWorldAccess;
import me.arnavpmr.lvc.world.LvcWorldBackend;
```

- `java.io.IOException`, `java.nio.file.Path`, `java.util.List`, `Objects`  -  I/O failures, repository location, region lists and null guards.
- `net.minecraft.core.BlockPos`, `net.minecraft.world.level.Level`  -  the origin type exposed by `ActiveSite` and the capture world.
- `LvcDiagnostics`, `LvcPlayerIdentity`, `LvcUserActionException`  -  debug logging, commit author and user-facing errors.
- `LvcMinecraftWorldReader`  -  supplies `dimensionId(Level)` for the placement check.
- `LvcManifest`, `LvcSitePlacement`  -  site geometry, placement and region types passed through.
- `LvcTrackingOverlayService`  -  resolves the live placement for the active site.
- `LvcProjectPositions`  -  converts the placement's integer origin to `BlockPos`.
- `LvcSemanticRepository`  -  performs init, save-version and update-areas.
- `LvcWorldAccess`, `LvcWorldBackend`  -  authoritative world hop and world reader selection.

---

## 3. Class Declaration

```java
final class LvcCapturePublishCommitFlow
{
```

Package-private and `final`: the class is an implementation detail of `me.arnavpmr.lvc.semantic`, exposed only to `LvcSemanticProjectOperations`. It declares no superclass and no interfaces; all four operations are static and share the private constructor.

---

## 4. Constructor

```java
private LvcCapturePublishCommitFlow()
```

Empty private constructor that prevents instantiation; the class is a namespace for the static flow methods.

---

## 5. `initProject()`

```java
static LvcSemanticRepository.CommitResult initProject(Path repositoryDirectory, String projectName,
                                                      LvcManifest.Site site,
                                                      LvcSitePlacement placement,
                                                      Level captureWorld,
                                                      LvcPlayerIdentity player) throws Exception
```

Logs the repository, site id and region count, then runs `LvcSemanticRepository.initProject` inside `LvcWorldAccess.runOnSemanticCaptureWorld`. The action resolves `LvcWorldBackend.resolve(authoritativeWorld)` and passes a freshly created reader, so the repository captures through the same world that the action guarantees is authoritative. On return it logs the resulting commit id and returns the `CommitResult` unchanged. The method adds no validation of its own; null checks, site validation and the empty-commit failure all live in `LvcSemanticRepository.initProject`, which turns a null commit into `IOException`.

---

## 6. `commitActiveSite()`

```java
static LvcSemanticRepository.CommitResult commitActiveSite(Path repositoryDirectory, ActiveSite activeSite,
                                                           Level captureWorld, LvcPlayerIdentity player,
                                                           String message) throws Exception
```

Normalizes the message with `normalizeCommitMessage`, then rejects an empty region list with `IOException("Add at least one LVC sub-region before saving a version")` before scheduling any world work. It logs the region count and message length, and inside the authoritative-world action calls `LvcSemanticRepository.commitSite` with the manifest, site id and placement from `activeSite`. The repository scans first and returns `new CommitResult(manifest, null)` when tracked hashes and Git state are unchanged, so the completion log prints the commit id or `<none>`. The returned result is passed through so the caller can inspect the nullable commit.

---

## 7. `updateActiveSiteAreas()`

```java
static LvcSemanticRepository.CommitResult updateActiveSiteAreas(Path repositoryDirectory, ActiveSite activeSite,
                                                                Level captureWorld,
                                                                List<LvcManifest.Region> updatedRegions,
                                                                LvcPlayerIdentity player, String message) throws Exception
```

Normalizes the message and logs the old and new region counts before starting. Inside the authoritative-world action it calls `LvcSemanticRepository.updateSiteAreas`, which captures the updated geometry, replaces the site's regions and hash refs, writes the versioned files, prunes objects that are no longer referenced and commits. The repository commits with `allowEmpty = false`, so a completely unchanged working tree yields a `CommitResult` whose `commit()` is `null`; the completion log prints whichever id came back. After the action it also logs the region count read from `result.manifest().site(siteId)`, which confirms the manifest that was written. There is no explicit guard against an empty `updatedRegions` list here; the geometry comes pre-built from the selection conversion in `LvcSemanticProjectOperations`.

---

## 8. `readActiveSite()`

```java
static ActiveSite readActiveSite(Path repositoryDirectory, Level captureWorld) throws IOException
```

Null-checks both arguments, reads and hydrates the manifest with `LvcSemanticRepository.readManifest`, selects the default site with `defaultSiteId`, and resolves the live placement through `LvcTrackingOverlayService.requireSitePlacement`. It then calls `validatePlacementDimension` so a save against a world in another dimension fails before any task is created. No world hop occurs here: the method only reads the dimension id of `captureWorld` and returns an `ActiveSite`.

---

## 9. `validatePlacementDimension()`

```java
private static void validatePlacementDimension(LvcSitePlacement placement, Level captureWorld) throws IOException
```

Computes the world dimension id with `LvcMinecraftWorldReader.dimensionId(captureWorld)` and compares it to `placement.dimension()`. A mismatch throws `LvcUserActionException(Reason.WRONG_DIMENSION, ...)` whose message names both dimensions, so the calling workflow can report which world the project belongs to; a match returns without side effects.

---

## 10. `normalizeCommitMessage()`

```java
private static String normalizeCommitMessage(String message)
```

Rejects null with `Objects.requireNonNull(message, "message")`, trims the text, and throws `IllegalArgumentException("Commit message must not be blank")` when nothing remains. The trimmed string is returned and is what gets committed; the check runs before the region guard in `commitActiveSite` and before the log line in both commit methods.

---

## 11. `ActiveSite` (record)

```java
record ActiveSite(LvcManifest manifest, String siteId,
                  LvcManifest.Site site, LvcSitePlacement placement)
```

Package-private carrier produced by `readActiveSite` and consumed by `commitActiveSite` and `updateActiveSiteAreas`. It keeps the four values that must stay consistent during one operation (the site is `manifest.site(siteId)` and the placement was resolved for that site) and has no compact constructor, so it stores the given references without copying or validation.

---

## 12. `origin()` (ActiveSite)

```java
BlockPos origin()
```

Converts `this.placement.origin()` into a `BlockPos` via `LvcProjectPositions.blockPosFromList`, which throws `IllegalArgumentException` if the list is not exactly three coordinates. The placement constructor already enforces that shape, so the method is effectively a shape-guaranteed projection used when callers need the origin in Minecraft space without re-reading the placement.
