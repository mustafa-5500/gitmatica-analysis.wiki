# LvcProjectSelectionStorage

> **Software Detailed Documentation:** [LvcProjectSelectionStorage_SDD.md](./LvcProjectSelectionStorage_SDD.md)  
> **Source File:** [LvcProjectSelectionStorage.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/project/LvcProjectSelectionStorage.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcProjectSelectionStorage (Constructor)](#lvcprojectselectionstorage-constructor)
- [createMainSiteFromSelection](#createmainsitefromselection)
- [createRegionsFromSelection](#createregionsfromselection)
- [createSitePlacement](#createsiteplacement)
- [countValidSelectionRegions](#countvalidselectionregions)
- [validateProjectName](#validateprojectname)
- [getValidBoxes](#getvalidboxes)
- [matchingExistingRegionId](#matchingexistingregionid)
- [regionBoundsKey (Region)](#regionboundskey-region)
- [regionBoundsKey (List)](#regionboundskey-list)
- [uniqueRegionId](#uniqueregionid)
- [See Also](#see-also)


## Usage

`LvcProjectSelectionStorage` converts a Litematica `AreaSelection` into the manifest records used by an LVC project: a `LvcManifest.Site` with id `"main"`, its `LvcManifest.Region` list, and an `LvcSitePlacement` describing where the site sits in the world. Project creation and area updates call it (`LvcSemanticProjectOperations`, `LvcSemanticInitProjectTask`, `LvcVersionWorkflow`), and the create-project GUI uses `countValidSelectionRegions` and `validateProjectName` to reject bad input before a repository is created. The selection must contain at least one valid box; box coordinates are world positions and are stored relative to the selection's effective origin.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectSelectionStorage.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcProjectSelectionStorage (Constructor)

### Signature
```java
private LvcProjectSelectionStorage()
```

### Description
Private no-op constructor that prevents instantiation of this stateless conversion helper.

### Parameters
None.

### Returns
`LvcProjectSelectionStorage` instance.

---

## createMainSiteFromSelection

### Signature
```java
public static LvcManifest.Site createMainSiteFromSelection(String siteName, String dimensionId, AreaSelection selection)
```

### Description
Validates the selection and project name, reads `selection.getEffectiveOrigin()`, and builds the region list through `createRegionsFromSelection` with no existing regions. The site is created with the fixed id `"main"` and the five-argument `LvcManifest.Site` constructor, so its hash index defaults to `indexes/main.lvcidx` and both hash maps start empty. `dimensionId` is stored verbatim without checking it against a dimension registry.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `siteName` | `String` | Display name for the main site; must be non-blank, is not trimmed. |
| `dimensionId` | `String` | Dimension id of the world the selection was made in, e.g. `minecraft:overworld`; not validated here. |
| `selection` | `AreaSelection` | Litematica area selection; must be non-null and contain at least one valid box. |

### Returns
[`LvcManifest.Site`](../model/LvcManifest.md)  -  the `"main"` site with regions relative to the effective origin and empty hashes.

---

## createRegionsFromSelection

### Signature
```java
public static List<LvcManifest.Region> createRegionsFromSelection(AreaSelection selection, BlockPos origin, List<LvcManifest.Region> existingRegions)
```

### Description
Converts each valid box into a region whose `min` is the box's minimum corner minus `origin` and whose `size` is `max - min + 1` per axis. Boxes are sorted by name (a null name sorts as the empty string), and a valid-box list that is empty throws `IllegalArgumentException("LVC project has no valid area boxes")`; inside the loop, boxes with a null corner are skipped defensively. Region ids are reused from `existingRegions` by matching name first and identical relative bounds second, so updating an existing project keeps ids stable; unmatched boxes get an id derived from the box name by `uniqueRegionId`. The returned list is immutable, and region names are copied from `Box.getName()` even when that is null (manifest validation rejects a blank name later).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `selection` | `AreaSelection` | Litematica selection supplying the boxes; non-null. |
| `origin` | `BlockPos` | World-space origin subtracted from every box corner to produce site-relative coordinates; non-null. |
| `existingRegions` | `List<LvcManifest.Region>` | Regions of the current site used for id preservation, or an empty list for a new project; non-null. |

### Returns
`List<LvcManifest.Region>`  -  immutable regions in box-name order, one per valid box.

---

## createSitePlacement

### Signature
```java
public static LvcSitePlacement createSitePlacement(BlockPos origin, String dimensionId)
```

### Description
Wraps the origin and dimension in a new [`LvcSitePlacement`](../model/LvcSitePlacement.md). There is no explicit null check: a null `origin` fails with `NullPointerException` inside `blockPosToList`, while the record's canonical constructor rejects a null or blank `dimensionId` with `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `origin` | `BlockPos` | World-space origin of the site; non-null. |
| `dimensionId` | `String` | Dimension id of the world; must be non-null and non-blank. |

### Returns
[`LvcSitePlacement`](../model/LvcSitePlacement.md)  -  the validated placement record.

---

## countValidSelectionRegions

### Signature
```java
public static int countValidSelectionRegions(AreaSelection selection)
```

### Description
Returns `PositionUtils.getValidBoxes(selection).size()`, delegating the definition of a usable box entirely to Litematica's helper. It returns `0` rather than throwing for an empty selection; the create-project flows use the count to reject a selection before creating any directories.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `selection` | `AreaSelection` | Litematica selection to inspect; non-null. |

### Returns
`int`  -  number of valid boxes, possibly `0`.

---

## validateProjectName

### Signature
```java
public static void validateProjectName(String projectName)
```

### Description
Throws `IllegalArgumentException("LVC project name must not be blank")` when the name is null or blank, and returns normally otherwise. The check is only about presence: leading and trailing whitespace are accepted, and the actual directory-name rules live in `LvcProjectPaths`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | Proposed project name; null and whitespace-only values are rejected. |

### Returns
`void`

---

## getValidBoxes

### Signature
```java
private static List<Box> getValidBoxes(AreaSelection selection)
```

### Description
Thin delegate to `PositionUtils.getValidBoxes(selection)`, kept private so both the count and the conversion paths use exactly Litematica's validity rule. The returned list may be empty, and callers that iterate it are responsible for deciding whether an empty result is an error.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `selection` | `AreaSelection` | Selection whose boxes are filtered; non-null. |

### Returns
`List<Box>`  -  Litematica's valid boxes for the selection.

---

## matchingExistingRegionId

### Signature
```java
@Nullable
private static String matchingExistingRegionId(String regionName, String regionBoundsKey, List<LvcManifest.Region> existingRegions, Set<String> usedRegionIds)
```

### Description
Scans `existingRegions` twice, skipping any region whose id is already in `usedRegionIds`: first for a region with an equal `name`, then for a region whose bounds key equals `regionBoundsKey`. Returns the matching id, or `null` when neither pass matches. The name pass takes precedence, so renaming a box but keeping its bounds still reuses the old id through the second pass.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `regionName` | `String` | Box name to match; may be null, in which case `equals` never matches. |
| `regionBoundsKey` | `String` | Relative-bounds key produced by `regionBoundsKey` for the candidate box. |
| `existingRegions` | `List<LvcManifest.Region>` | Current regions of the site; may be empty. |
| `usedRegionIds` | `Set<String>` | Ids already assigned in this pass; consulted but not modified here. |

### Returns
`String`  -  the reused region id, or `null` when no unused region matches.

---

## regionBoundsKey (Region)

### Signature
```java
private static String regionBoundsKey(LvcManifest.Region region)
```

### Description
Extracts `region.min()` and `region.size()` and formats them with the list overload, giving a stable textual key for comparing relative bounds across selections. It assumes the region's lists are present (the record constructor guarantees non-null) but does not require them to have three elements.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `region` | `LvcManifest.Region` | Existing region to key; non-null. |

### Returns
`String`  -  the `min|size` bounds key.

---

## regionBoundsKey (List)

### Signature
```java
private static String regionBoundsKey(List<Integer> min, List<Integer> size)
```

### Description
Concatenates the two lists' `toString()` forms with a `|` separator, for example `[0, 0, 0]|[4, 5, 6]`. Because `List.toString` is stable for a given content and order, two regions produce equal keys exactly when their min and size lists are equal; no separator escaping is needed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `min` | `List<Integer>` | Relative minimum corner of the region. |
| `size` | `List<Integer>` | Region size in blocks per axis. |

### Returns
`String`  -  a key suitable for equality comparison of bounds.

---

## uniqueRegionId

### Signature
```java
private static String uniqueRegionId(String name, Set<String> usedIds)
```

### Description
Derives a base id from the box name by trimming, lowercasing with `Locale.ROOT`, and replacing every run of characters outside `[a-z0-9_-]` with `_`; a null or blank result becomes `"region"`. It then tries the base, `base_2`, `base_3`, ... until the candidate is newly added to `usedIds`, so the method both reserves and returns the id. Ids of existing regions are not consulted directly - the caller passes the ids already assigned in this conversion.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Box name to derive the id from; may be null. |
| `usedIds` | `Set<String>` | Mutable set of ids assigned so far; the chosen id is added to it. |

### Returns
`String`  -  a non-blank id unique among `usedIds`.

---

## See Also

- **Software Detailed Design:** [LvcProjectSelectionStorage_SDD.md](./LvcProjectSelectionStorage_SDD.md)
