# LvcSemanticProjectEditor — Software Detailed Design

> **API Documentation:** [LvcSemanticProjectEditor.md](./LvcSemanticProjectEditor.md)  
> **Source File:** [LvcSemanticProjectEditor.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectEditor.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `readState()`](#5-readstate)
- [6. `updateProjectName()`](#6-updateprojectname)
- [7. `updatePlacementOrigin()`](#7-updateplacementorigin)
- [8. `updateRegion()`](#8-updateregion)
- [9. `createRegion()`](#9-createregion)
- [10. `deleteRegion()`](#10-deleteregion)
- [11. `readActiveProject()`](#11-readactiveproject)
- [12. `writeRegions()`](#12-writeregions)
- [13. `validateProjectName()`](#13-validateprojectname)
- [14. `blockPosToList()`](#14-blockpostolist)
- [15. `blockPosFromList()`](#15-blockposfromlist)
- [16. `uniqueRegionId()`](#16-uniqueregionid)
- [17. `ActiveSemanticProject` (record)](#17-activesemanticproject-record)


## Usage

`GuiLvcProjectEditor` and `LvcVersionWorkflow` call these methods from the client thread while a project is open: `readState` fills the editor state, `updatePlacementOrigin` moves the tracked Litematica placement, and the remaining methods rewrite the project manifest. Nothing here is tick-scheduled or asynchronous; each call performs blocking file I/O through `LvcSemanticRepository` (manifest read with hash-index hydration, or hash-index and manifest writes) and returns once the files are on disk. The class keeps no state, so its only concurrency hazard is two editor sessions rewriting the same manifest.

---

## 1. Overview

`LvcSemanticProjectEditor` is the write-side counterpart of the read-only project loaders: it edits a semantic LVC project's `lvc.json` without touching chunk objects. A project's identity is spread across the manifest name, the default site's name and its region list, and the placement origin lives outside the repository in the Litematica schematic placement that the tracking overlay follows. This class fronts all of those edits, re-reading the manifest for every operation, applying one change, and writing the result back through `LvcSemanticRepository.writeVersionedProjectFiles`.

Key collaborators are `LvcSemanticRepository` (semantic-project check, manifest read/write, default site selection, hash-index hydration), `LvcTrackingOverlayService` (placement resolution and origin movement), `LvcManifest`/`LvcManifest.Site`/`LvcManifest.Region` (immutable manifest model with validation), and `LvcProjectEditorState` (the GUI-facing snapshot). The invariants it protects are:

- **One site per edit** -  every mutation targets the default site chosen by `LvcSemanticRepository.defaultSiteId` (`main` when present, otherwise the first site); no method iterates over all sites.
- **Valid manifest on disk** -  every write path funnels through `LvcManifest.withSite` or `LvcManifest.validate`, so duplicate region ids, blank names, bad vectors and non-positive sizes are rejected before the manifest is serialized.
- **Unique region ids** -  new ids are derived from the display name and probed against the current id set; existing ids never change on update.
- **At least one region** -  deletion stops at the last region.
- **Origin is not manifest state** -  moving the origin changes the Litematica placement only; the manifest stores no placement.

Nested types:

- `ActiveSemanticProject`  -  private record bundling the hydrated manifest, default site id, site and resolved `LvcSitePlacement` for one operation.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticProjectEditor.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectEditor.java
skinparam packageStyle rectangle

rectangle "LvcSemanticProjectEditor.java" <<FileLevel>> as file_LvcSemanticProjectEditor {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticProjectEditor {
    component "LvcSemanticProjectEditor.java::<b>ActiveSemanticProject()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticProjectEditor.java::<b>LvcSemanticProjectEditor()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticProjectEditor.java::<b>blockPosFromList()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticProjectEditor.java::<b>blockPosToList()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticProjectEditor.java::<b>createRegion()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticProjectEditor.java::<b>deleteRegion()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticProjectEditor.java::<b>readActiveProject()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticProjectEditor.java::<b>readState()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticProjectEditor.java::<b>uniqueRegionId()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticProjectEditor.java::<b>updatePlacementOrigin()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticProjectEditor.java::<b>updateProjectName()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticProjectEditor.java::<b>updateRegion()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticProjectEditor.java::<b>validateProjectName()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticProjectEditor.java::<b>writeRegions()</b>" <<FunctionLevel>> as m_14
  }
}

cloud "LvcManifest()" as ext_16
cloud "LvcProjectEditorState()" as ext_9
cloud "LvcUserActionException()" as ext_13
cloud "Region()" as ext_4
cloud "defaultSiteId()" as ext_7
cloud "id()" as ext_3
cloud "isSemanticProject()" as ext_5
cloud "of()" as ext_1
cloud "origin()" as ext_11
cloud "placement()" as ext_10
cloud "readManifest()" as ext_6
cloud "requireSitePlacement()" as ext_8
cloud "site()" as ext_2
cloud "updateTrackingOverlayOrigin()" as ext_12
cloud "validate()" as ext_17
cloud "withName()" as ext_15
cloud "withRegions()" as ext_19
cloud "withSite()" as ext_14
cloud "writeVersionedProjectFiles()" as ext_18

m_4 --> ext_1
m_5 <--> m_7
m_5 --> ext_2
m_5 --> ext_3
m_5 --> ext_4
m_5 <--> m_9
m_5 <--> m_4
m_5 --> m_14
m_6 <--> m_7
m_6 --> ext_2
m_6 --> ext_3
m_6 --> m_14
m_7 --> ext_5
m_7 --> ext_6
m_7 --> ext_7
m_7 --> ext_2
m_7 --> ext_8
m_7 --> m_1
m_8 <--> m_7
m_8 --> ext_9
m_8 <--> m_3
m_8 --> ext_10
m_8 --> ext_11
m_8 --> ext_2
m_10 --> ext_12
m_10 --> ext_13
m_11 --> m_13
m_11 <--> m_7
m_11 --> ext_14
m_11 --> ext_2
m_11 --> ext_15
m_11 --> ext_16
m_11 --> ext_17
m_11 --> ext_18
m_12 <--> m_7
m_12 --> ext_2
m_12 --> ext_3
m_12 --> ext_4
m_12 <--> m_4
m_12 --> m_14
m_14 --> ext_2
m_14 --> ext_19
m_14 --> ext_18
m_14 --> ext_14
@enduml
```

PlantUML sources: [light theme](LvcSemanticProjectEditor_decomposition_light.puml) · [dark theme](LvcSemanticProjectEditor_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import java.io.IOException;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Objects;
import java.util.Set;
import net.minecraft.core.BlockPos;
import me.arnavpmr.lvc.LvcUserActionException;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
```

- `me.arnavpmr.lvc.storage.LvcSemanticRepository`  -  semantic-project check, manifest read/write, default site id.
- `me.arnavpmr.lvc.overlay.LvcTrackingOverlayService`  -  resolves the site placement and moves the tracking overlay origin.
- `java.io.IOException`, `java.nio.file.Path`  -  declared failure type and repository location.
- `java.util.ArrayList`, `HashSet`, `List`, `Set`  -  rebuilding region lists and tracking used region ids.
- `java.util.Objects`  -  `requireNonNull` argument guards.
- `net.minecraft.core.BlockPos`  -  Minecraft-space origin and region bounds in the public API.
- `me.arnavpmr.lvc.LvcUserActionException`  -  user-facing missing-placement failure.
- `me.arnavpmr.lvc.model.LvcManifest`, `LvcSitePlacement`  -  manifest value model and placement carrier.

`java.util.Locale` is used fully qualified inside `uniqueRegionId` and is therefore not imported.

---

## 3. Class Declaration

```java
public final class LvcSemanticProjectEditor
{
```

`final` plus a private constructor makes this a pure static utility: there is no editor object, no cached manifest, and no lifecycle. Public methods form the editor-facing API; everything else is a private helper.

---

## 4. Constructor

```java
private LvcSemanticProjectEditor()
```

Empty private constructor that prevents instantiation. There is no configuration to capture and no state to initialize; all behavior lives in the static methods.

---

## 5. `readState()`

```java
public static LvcProjectEditorState readState(Path repositoryDirectory) throws IOException
```

Delegates the loading to `readActiveProject` and projects the result into the GUI record: `manifest.name()` becomes the project name, `blockPosFromList(placement.origin())` the placement origin, and `site.regions()` the region rows. Manifest order is preserved, and `LvcProjectEditorState`'s compact constructor copies the region list so the caller can keep the snapshot across later file changes. The origin conversion cannot fail in normal operation because `LvcSitePlacement` already stores exactly three coordinates; a non-semantic repository or missing placement surfaces from `readActiveProject` as `IOException`/`LvcUserActionException`.

---

## 6. `updateProjectName()`

```java
public static void updateProjectName(Path repositoryDirectory, String projectName) throws IOException
```

Validates the name first (`Objects.requireNonNull`, then `validateProjectName`) and only then loads the active project. It trims the name and applies it twice: to the default site through `site.withName(...)`, and to the manifest's `name` field when constructing the replacement `LvcManifest` with the existing format, content and sites. `validate()` re-checks the format, non-blank names, content, unique site ids and hash references, throwing `IllegalArgumentException` before any write. `writeVersionedProjectFiles` rewrites the hash index and `lvc.json` in the working tree, but creates no Git commit, so the rename appears as an uncommitted change until the next save-version.

---

## 7. `updatePlacementOrigin()`

```java
public static boolean updatePlacementOrigin(Path repositoryDirectory, BlockPos origin) throws IOException
```

Null-checks `origin`, then calls `LvcTrackingOverlayService.updateTrackingOverlayOrigin`. That service finds the live tracking placement (or re-finds one by repository), calls `setOrigin`, and returns whether the placement now reports the requested origin; it returns `false` for a missing placement or a swallowed runtime failure instead of throwing. This wrapper turns `false` into `LvcUserActionException(Reason.MISSING_PLACEMENT, "Load the Gitmatica project placement before editing its origin")` so the GUI can report an actionable message, and otherwise returns `true`. No repository file is written on this path; the origin is read back from the placement on the next `readState`.

---

## 8. `updateRegion()`

```java
public static void updateRegion(Path repositoryDirectory, String regionId, String name, BlockPos min, BlockPos size) throws IOException
```

After null checks and the blank-name rejection, `readActiveProject` supplies the current regions. The loop copies every region unchanged except the one whose `id()` equals `regionId`, which is rebuilt as `new LvcManifest.Region(region.id(), name.trim(), blockPosToList(min), blockPosToList(size))`; a `replaced` flag records whether the id existed, and a miss aborts with `IOException("Unknown LVC region id: " + regionId)` after the loop. `writeRegions` then swaps the list into the site and validates the manifest, so a zero or negative `size` axis is rejected there with `IllegalArgumentException`. List position and id are preserved.

---

## 9. `createRegion()`

```java
public static LvcManifest.Region createRegion(Path repositoryDirectory, String name, BlockPos min, BlockPos size) throws IOException
```

Mirrors `updateRegion`'s null and blank-name checks, then collects every existing region id into a `HashSet`. `uniqueRegionId(name, usedRegionIds)` derives a fresh id and registers it in the set, so two regions created from the same display name get distinct ids. The new `LvcManifest.Region` uses the trimmed name and the converted `min`/`size` vectors, is appended to a copy of the current list, and is persisted through `writeRegions`. The returned region is the exact value that was written.

---

## 10. `deleteRegion()`

```java
public static void deleteRegion(Path repositoryDirectory, String regionId) throws IOException
```

Loads the active project and refuses to remove the last region: when the site holds one region or fewer it throws `IOException("LVC project must keep at least one sub-region")` before any write. The copy loop keeps every region whose id differs and sets a `removed` flag, so an unknown id throws `IOException("Unknown LVC region id: " + regionId)` without touching disk. `writeRegions` then persists and re-validates the shortened list.

---

## 11. `readActiveProject()`

```java
private static ActiveSemanticProject readActiveProject(Path repositoryDirectory) throws IOException
```

First checks `LvcSemanticRepository.isSemanticProject(repositoryDirectory)` and fails with `IOException("Project editor currently supports semantic LVC projects only")` for non-semantic repositories. It reads the manifest (hydrating each site's hash index), selects the edit target with `LvcSemanticRepository.defaultSiteId`, resolves the site's `LvcSitePlacement` from the loaded Litematica tracking placement, and bundles the four values. Reading them once per operation keeps the id, site and placement consistent even if the manifest changes on disk mid-operation.

---

## 12. `writeRegions()`

```java
private static void writeRegions(Path repositoryDirectory, ActiveSemanticProject project,
                                 List<LvcManifest.Region> regions) throws IOException
```

Builds the updated site with `project.site().withRegions(regions)` and swaps it into the manifest with `withSite`, which rejects an id change and runs the full manifest validation. That validation covers duplicate region ids, blank region names, three-coordinate `min`/`size` vectors and positive `size` components, so invalid geometry is stopped here rather than by the JSON codec. The validated manifest is passed to `LvcSemanticRepository.writeVersionedProjectFiles`, which rewrites the per-site hash index and `lvc.json` without creating a commit.

---

## 13. `validateProjectName()`

```java
private static void validateProjectName(String projectName)
```

The single guard used by `updateProjectName`: null or blank input throws `IllegalArgumentException("LVC project name must not be blank")`. It intentionally does not trim or length-check; the caller trims before storing, and `LvcManifest.validate()` repeats only the non-blank rule.

---

## 14. `blockPosToList()`

```java
private static List<Integer> blockPosToList(BlockPos pos)
```

Returns `List.of(pos.getX(), pos.getY(), pos.getZ())`, the three-integer vector shape `LvcManifest.Region` expects for `min` and `size`. The returned list is immutable and the manifest record copies it again, so no caller can mutate a stored region's coordinates through this helper.

---

## 15. `blockPosFromList()`

```java
private static BlockPos blockPosFromList(List<Integer> values)
```

Rejects a null list or any list whose size is not exactly three with `IllegalArgumentException("LVC position must contain three coordinates")`, then constructs `new BlockPos(values.get(0), values.get(1), values.get(2))`. It is applied to the placement origin in `readState`; `LvcSitePlacement` already guarantees three non-null coordinates, so the guard exists for future callers rather than for the current path.

---

## 16. `uniqueRegionId()`

```java
private static String uniqueRegionId(String name, Set<String> usedIds)
```

Normalizes the display name into an id-safe base: null becomes an empty string, then `trim`, lowercase with `Locale.ROOT`, and `replaceAll("[^a-z0-9_-]+", "_")`; a blank base falls back to `region`. It probes `base`, then `base_2`, `base_3`, ... using `usedIds.add(candidate)` as the loop condition, so the returned id is already registered in the caller's set. The regex collapses each run of disallowed characters into one underscore, keeping generated ids readable while restricting them to `[a-z0-9_-]`.

---

## 17. `ActiveSemanticProject` (record)

```java
private record ActiveSemanticProject(LvcManifest manifest, String siteId,
                                     LvcManifest.Site site, LvcSitePlacement placement)
```

Private value carrier assembled by `readActiveProject` and consumed by the public operations so each one reads the manifest and placement exactly once. There is no compact constructor and no additional method, so it performs no validation; `site` is always `manifest.site(siteId)`. Because the record is private, it never appears in a public signature.
