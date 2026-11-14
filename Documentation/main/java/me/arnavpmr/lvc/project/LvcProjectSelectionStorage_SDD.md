# LvcProjectSelectionStorage — Software Detailed Design

> **API Documentation:** [LvcProjectSelectionStorage.md](./LvcProjectSelectionStorage.md)  
> **Source File:** [LvcProjectSelectionStorage.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/project/LvcProjectSelectionStorage.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `createMainSiteFromSelection()`](#5-createmainsitefromselection)
- [6. `createRegionsFromSelection()`](#6-createregionsfromselection)
- [7. `createSitePlacement()`](#7-createsiteplacement)
- [8. `countValidSelectionRegions()`](#8-countvalidselectionregions)
- [9. `validateProjectName()`](#9-validateprojectname)
- [10. `getValidBoxes()`](#10-getvalidboxes)
- [11. `matchingExistingRegionId()`](#11-matchingexistingregionid)
- [12. `regionBoundsKey()` (Region)](#12-regionboundskey-region)
- [13. `regionBoundsKey()` (List)](#13-regionboundskey-list)
- [14. `uniqueRegionId()`](#14-uniqueregionid)


## Usage

The class is used at the two moments when a Litematica selection becomes manifest data: project creation (`LvcSemanticInitProjectTask` and `LvcSemanticProjectOperations.createProject`) builds the main site and its initial placement, and area updates (`LvcVersionWorkflow` and `LvcSemanticProjectOperations.updateSemanticAreas`) rebuild the region list while passing the current regions for id preservation. The GUI calls `countValidSelectionRegions` and `validateProjectName` synchronously while preparing a create action. Nothing here touches the file system, so all methods are cheap and safe on the calling thread; the resulting records are plain immutable values.

---

## 1. Overview

`LvcProjectSelectionStorage` translates Litematica's `AreaSelection` into the site/region/placement vocabulary of the LVC manifest. A selection owns boxes in absolute world coordinates, while a site stores its regions relative to a single origin, so the conversion subtracts `selection.getEffectiveOrigin()` from each box corner and records the inclusive block size (`max - min + 1`). The same origin is later used as the site's placement, which is what lets capture and checkout map site-local coordinates back into a world.

The second responsibility is region identity across edits. Rebuilding the regions from a changed selection must not silently renumber existing regions, so each new box first looks for an existing region with the same name, then for one with exactly the same relative bounds, and only otherwise receives a generated id derived from the box name. This keeps region ids stable when a box is renamed or resized in place, while the `usedIds` set prevents two live boxes from claiming the same id. Region names are passed through verbatim, including null; the stricter name checks happen when the enclosing manifest is validated.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectSelectionStorage.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/project/LvcProjectSelectionStorage.java
skinparam packageStyle rectangle

rectangle "LvcProjectSelectionStorage.java" <<FileLevel>> as file_LvcProjectSelectionStorage {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectSelectionStorage {
    component "LvcProjectSelectionStorage.java::<b>LvcProjectSelectionStorage()</b>" <<FunctionLevel>> as m_1
    component "LvcProjectSelectionStorage.java::<b>countValidSelectionRegions()</b>" <<FunctionLevel>> as m_2
    component "LvcProjectSelectionStorage.java::<b>createMainSiteFromSelection()</b>" <<FunctionLevel>> as m_3
    component "LvcProjectSelectionStorage.java::<b>createRegionsFromSelection()</b>" <<FunctionLevel>> as m_4
    component "LvcProjectSelectionStorage.java::<b>createSitePlacement()</b>" <<FunctionLevel>> as m_5
    component "LvcProjectSelectionStorage.java::<b>getValidBoxes()</b>" <<FunctionLevel>> as m_6
    component "LvcProjectSelectionStorage.java::<b>matchingExistingRegionId()</b>" <<FunctionLevel>> as m_7
    component "LvcProjectSelectionStorage.java::<b>regionBoundsKey()</b>" <<FunctionLevel>> as m_8
    component "LvcProjectSelectionStorage.java::<b>uniqueRegionId()</b>" <<FunctionLevel>> as m_9
    component "LvcProjectSelectionStorage.java::<b>validateProjectName()</b>" <<FunctionLevel>> as m_10
  }
}

cloud "LvcSitePlacement()" as ext_6
cloud "Region()" as ext_5
cloud "Site()" as ext_2
cloud "blockPosToList()" as ext_4
cloud "contains()" as ext_7
cloud "id()" as ext_8
cloud "of()" as ext_1
cloud "offset()" as ext_3

m_2 <--> m_6
m_3 --> m_10
m_3 <--> m_4
m_3 --> ext_1
m_3 --> ext_2
m_4 <--> m_6
m_4 --> ext_3
m_4 <--> m_8
m_4 --> ext_4
m_4 <--> m_7
m_4 <--> m_9
m_4 --> ext_5
m_5 --> ext_6
m_5 --> ext_4
m_6 <--> m_6
m_7 --> ext_7
m_7 --> ext_8
m_7 <--> m_8
@enduml
```

PlantUML sources: [light theme](LvcProjectSelectionStorage_decomposition_light.puml) · [dark theme](LvcProjectSelectionStorage_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.project;
```

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;

import fi.dy.masa.litematica.selection.AreaSelection;
import fi.dy.masa.litematica.selection.Box;
import fi.dy.masa.litematica.util.PositionUtils;
```

- `java.util` collections (`ArrayList`, `Comparator`, `HashSet`, `List`, `Map`, `Set`)  -  box sorting, duplicate-id tracking and the immutable result list.
- `java.util.Objects`  -  `requireNonNull` guards on the public entry points.
- `javax.annotation.Nullable`  -  marks `matchingExistingRegionId` as possibly returning `null`.
- `net.minecraft.core.BlockPos`  -  the world-coordinate type of box corners and the site origin.
- `LvcManifest`  -  target records `Site` and `Region`, plus their `min`/`size` list representation.
- `LvcSitePlacement`  -  the placement record built from the selection origin.
- Litematica (`AreaSelection`, `Box`, `PositionUtils`)  -  source boxes and the authoritative valid-box and min/max-corner helpers.

The Litematica imports make this a client-side-only helper; it cannot be used on a dedicated server.

---

## 3. Class Declaration

```java
public final class LvcProjectSelectionStorage
{
```

`final` with a private constructor: a stateless static conversion service with no inheritance point.

---

## 4. Constructor

```java
private LvcProjectSelectionStorage()
```

Private no-op constructor; the helper holds no state and is never instantiated.

---

## 5. `createMainSiteFromSelection()`

```java
public static LvcManifest.Site createMainSiteFromSelection(String siteName, String dimensionId, AreaSelection selection)
```

Checks the selection for null and the site name for blank content, then reads the selection's effective origin and calls `createRegionsFromSelection(selection, origin, List.of())`. It returns `new LvcManifest.Site("main", siteName, dimensionId, regions, Map.of())`, which selects the five-argument constructor: the hash index becomes `indexes/main.lvcidx` and `fullHashes`/`trackedHashes` start empty. The site name is only checked for non-blank and the dimension is passed through unvalidated, because the record constructor does not run `LvcManifest.validate()`; that happens when the manifest is created.

---

## 6. `createRegionsFromSelection()`

```java
public static List<LvcManifest.Region> createRegionsFromSelection(AreaSelection selection, BlockPos origin, List<LvcManifest.Region> existingRegions)
```

Null-checks all three arguments, copies the valid boxes into a mutable list and sorts it with `Comparator.comparing(box -> box.getName() == null ? "" : box.getName())`; the sort is stable, so unnamed boxes keep Litematica's order. It throws `IllegalArgumentException("LVC project has no valid area boxes")` when the valid-box list is empty, then iterates: null corners are skipped, `PositionUtils.getMinCorner`/`getMaxCorner` normalize the box, `relativeMin` is `min - origin`, and `size` is `max - min` offset by `(1, 1, 1)`. For each box it computes the bounds key, asks `matchingExistingRegionId` for an unused existing id, and otherwise calls `uniqueRegionId`; the chosen id is tracked in `usedRegionIds`, and the final list is copied with `List.copyOf`. The region name is whatever `Box.getName()` returned, including null.

---

## 7. `createSitePlacement()`

```java
public static LvcSitePlacement createSitePlacement(BlockPos origin, String dimensionId)
```

Constructs `new LvcSitePlacement(dimensionId, LvcProjectPositions.blockPosToList(origin))` with no explicit guards. `blockPosToList` fails with `NullPointerException` for a null origin, and the record's compact constructor rejects a null or blank dimension and requires exactly three coordinates. The dimension id is not resolved against the server; callers pass the id produced by `LvcMinecraftWorldReader.dimensionId`.

---

## 8. `countValidSelectionRegions()`

```java
public static int countValidSelectionRegions(AreaSelection selection)
```

Requires a non-null selection and returns `getValidBoxes(selection).size()`. It is the cheap pre-check used by `LvcCreateProjectAction` and `LvcSemanticProjectOperations.createProject` to reject an empty selection before creating directories or scheduling a capture; a count of zero is returned normally, and the caller decides whether to throw. The method only counts boxes and does not validate coordinates or dimensions.

---

## 9. `validateProjectName()`

```java
public static void validateProjectName(String projectName)
```

Single guard for the user-facing name: null or blank input throws `IllegalArgumentException("LVC project name must not be blank")`. It does not trim, check length, or apply the directory-name rules; callers that create repositories run `LvcProjectPaths.normalizeDisplayName`/`repositoryDirectory` for those. `createEmptyProject` calls it on the already-normalized name, where it is effectively a defensive check because `normalizeDisplayName` never returns a blank string.

---

## 10. `getValidBoxes()`

```java
private static List<Box> getValidBoxes(AreaSelection selection)
```

Delegates directly to `PositionUtils.getValidBoxes(selection)`, the Litematica helper that decides which boxes are usable. The wrapper exists so the counting method and the region conversion share one definition of validity; the returned list may be empty and is only read by callers.

---

## 11. `matchingExistingRegionId()`

```java
@Nullable
private static String matchingExistingRegionId(String regionName, String regionBoundsKey, List<LvcManifest.Region> existingRegions, Set<String> usedRegionIds)
```

Performs two ordered passes over `existingRegions`, each skipping ids already present in `usedRegionIds`. The first pass compares `region.name()` with `regionName` via `equals`, so a null candidate name matches nothing; the second compares `regionBoundsKey(region)` with the supplied key. The method returns the first match, giving name matches priority over geometry matches, and returns `null` if both passes fail. It does not mutate the used-id set - the caller reserves the returned id.

---

## 12. `regionBoundsKey()` (Region)

```java
private static String regionBoundsKey(LvcManifest.Region region)
```

Convenience overload that forwards `region.min()` and `region.size()` to the list-based key builder. It assumes the region components are non-null, which the record's compact constructor guarantees, but does not check that each list has three elements.

---

## 13. `regionBoundsKey()` (List)

```java
private static String regionBoundsKey(List<Integer> min, List<Integer> size)
```

Serializes both lists with `List.toString` and joins them with `|`, producing keys such as `[0, 0, 0]|[4, 5, 6]`. Equality of the strings is exactly equality of both coordinate lists, so the key is suitable for the geometry-matching pass without hashing or normalizing; the separator cannot appear inside a list's textual form.

---

## 14. `uniqueRegionId()`

```java
private static String uniqueRegionId(String name, Set<String> usedIds)
```

Builds the base id by trimming the name, lowercasing with `Locale.ROOT`, and replacing every run matching `[^a-z0-9_-]+` with `_`; null or blank names fall back to `"region"`. It then loops `while (!usedIds.add(candidate))`, advancing from the base to `base_2`, `base_3`, ... until the set accepts a candidate, so the method both reserves and returns the id. The set passed by the caller contains only ids assigned during the current conversion, not every id in the old manifest, which is why `matchingExistingRegionId` always consults the old regions first.
