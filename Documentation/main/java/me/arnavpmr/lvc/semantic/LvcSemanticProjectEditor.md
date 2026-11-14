# LvcSemanticProjectEditor

> **Software Detailed Documentation:** [LvcSemanticProjectEditor_SDD.md](./LvcSemanticProjectEditor_SDD.md)  
> **Source File:** [LvcSemanticProjectEditor.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectEditor.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticProjectEditor (Constructor)](#lvcsemanticprojecteditor-constructor)
- [readState](#readstate)
- [updateProjectName](#updateprojectname)
- [updatePlacementOrigin](#updateplacementorigin)
- [updateRegion](#updateregion)
- [createRegion](#createregion)
- [deleteRegion](#deleteregion)
- [readActiveProject](#readactiveproject)
- [writeRegions](#writeregions)
- [validateProjectName](#validateprojectname)
- [blockPosToList](#blockpostolist)
- [blockPosFromList](#blockposfromlist)
- [uniqueRegionId](#uniqueregionid)
- [ActiveSemanticProject (record)](#activesemanticproject-record)
- [See Also](#see-also)


## Usage

`LvcSemanticProjectEditor` is the manifest-editing facade behind the in-game project editor. `GuiLvcProjectEditor` calls `readState` to populate the editor and `updatePlacementOrigin` when the tracked placement is moved, while the remaining mutators rename the project and add, update or delete sub-regions by rewriting `lvc.json` through `LvcSemanticRepository.writeVersionedProjectFiles`. Every operation is static, and those that inspect or rewrite the manifest re-read the active project first, so they assume `repositoryDirectory` points at a semantic project and that a Gitmatica tracking placement is loaded; a missing `lvc.json` fails with `IOException`, a missing placement with `LvcUserActionException` (reason `MISSING_PLACEMENT`). The class holds no state and is never instantiated.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticProjectEditor.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcSemanticProjectEditor (Constructor)

### Signature
```java
private LvcSemanticProjectEditor()
```

### Description
Private no-op constructor that keeps the utility class non-instantiable; every behavior is exposed through static methods and the private `ActiveSemanticProject` carrier.

### Parameters
None.

### Returns
`LvcSemanticProjectEditor` instance.

---

## readState

### Signature
```java
public static LvcProjectEditorState readState(Path repositoryDirectory) throws IOException
```

### Description
Loads the active project through `readActiveProject` and projects it into a `LvcProjectEditorState`: `manifest.name()` as the project name, the placement origin converted to a `BlockPos`, and the site's regions in manifest order. Non-semantic repositories fail with `IOException`; a project without a loaded Litematica tracking placement fails with `LvcUserActionException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the open project repository; must contain `lvc.json`. |

### Returns
`LvcProjectEditorState` snapshot of the active project; its region list is copied by the record.

---

## updateProjectName

### Signature
```java
public static void updateProjectName(Path repositoryDirectory, String projectName) throws IOException
```

### Description
Renames the project and its default site. The name is trimmed, written to both `manifest.name()` and the site's name, and the rebuilt manifest is validated before `LvcSemanticRepository.writeVersionedProjectFiles` persists it; blank input is rejected with `IllegalArgumentException` before any file is read. No Git commit is created, so the rename stays as an uncommitted working-tree change.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the open project repository. |
| `projectName` | `String` | New display name; non-null and must contain a non-whitespace character. Trimmed before storage. |

### Returns
`void`

---

## updatePlacementOrigin

### Signature
```java
public static boolean updatePlacementOrigin(Path repositoryDirectory, BlockPos origin) throws IOException
```

### Description
Moves the Litematica placement that backs the tracking overlay by delegating to `LvcTrackingOverlayService.updateTrackingOverlayOrigin`. Repository files are not touched: the origin lives in the placement and is re-derived on the next read. When the overlay service cannot move or confirm the placement (no active placement, or a swallowed runtime/linkage failure), it returns `false`, which this method converts into `LvcUserActionException` with reason `MISSING_PLACEMENT` and the message `Load the Gitmatica project placement before editing its origin`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the open project repository. |
| `origin` | `BlockPos` | New world-space origin for the tracked placement; non-null. |

### Returns
`true` on success; failure is always reported by exception, so a normal return is `true`.

---

## updateRegion

### Signature
```java
public static void updateRegion(Path repositoryDirectory, String regionId, String name, BlockPos min, BlockPos size) throws IOException
```

### Description
Replaces one region's name, minimum corner and size while keeping its id and list position. An unknown id fails with `IOException` (`Unknown LVC region id: <id>`), a blank name with `IllegalArgumentException` (`LVC region name must not be blank`), and invalid geometry is rejected when `writeRegions` re-validates the manifest.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the open project repository. |
| `regionId` | `String` | Id of the region to replace; must exist in the active site. |
| `name` | `String` | New region name; non-null, non-blank, trimmed before storage. |
| `min` | `BlockPos` | Project-relative minimum corner. |
| `size` | `BlockPos` | Region dimensions in blocks; each axis must be positive. |

### Returns
`void`

---

## createRegion

### Signature
```java
public static LvcManifest.Region createRegion(Path repositoryDirectory, String name, BlockPos min, BlockPos size) throws IOException
```

### Description
Appends a new region to the active site and returns it. The id is generated from the name with `uniqueRegionId`, so it cannot collide with an existing region id; `min` and `size` are converted to three-integer vectors. The manifest is persisted through `writeRegions` before the new region is returned.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the open project repository. |
| `name` | `String` | New region name; non-null, non-blank, trimmed before storage. |
| `min` | `BlockPos` | Project-relative minimum corner. |
| `size` | `BlockPos` | Region dimensions in blocks; each axis must be positive. |

### Returns
`LvcManifest.Region` that was created and written, including its generated id.

---

## deleteRegion

### Signature
```java
public static void deleteRegion(Path repositoryDirectory, String regionId) throws IOException
```

### Description
Removes a region by id. A site holding one region or fewer is rejected with `IOException` (`LVC project must keep at least one sub-region`) before any write, and an unknown id fails with `IOException` (`Unknown LVC region id: <id>`). The remaining regions are persisted through `writeRegions`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the open project repository. |
| `regionId` | `String` | Id of the region to remove; must exist in the active site. |

### Returns
`void`

---

## readActiveProject

### Signature
```java
private static ActiveSemanticProject readActiveProject(Path repositoryDirectory) throws IOException
```

### Description
Performs the shared loading step: rejects non-semantic repositories (`Project editor currently supports semantic LVC projects only`), reads and hydrates the manifest, selects the default site with `LvcSemanticRepository.defaultSiteId` (`main` first, otherwise the first site), and resolves its placement via `LvcTrackingOverlayService.requireSitePlacement`. The resulting manifest, site id, site and placement are bundled so the manifest-editing operations read each at most once.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the open project repository; non-null. |

### Returns
`ActiveSemanticProject` holding the manifest, default site id, site and resolved placement.

---

## writeRegions

### Signature
```java
private static void writeRegions(Path repositoryDirectory, ActiveSemanticProject project,
                                 List<LvcManifest.Region> regions) throws IOException
```

### Description
Writes a replacement region list: builds the site copy with `withRegions`, swaps it into the manifest with `withSite`, and hands the result to `LvcSemanticRepository.writeVersionedProjectFiles`. `withSite` validates the whole manifest, so duplicate ids, blank names, non-three-coordinate vectors or non-positive sizes throw `IllegalArgumentException` before anything is written.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the open project repository. |
| `project` | `ActiveSemanticProject` | Active project loaded by `readActiveProject`; supplies the manifest and site id. |
| `regions` | `List<LvcManifest.Region>` | Complete replacement region list for the active site. |

### Returns
`void`

---

## validateProjectName

### Signature
```java
private static void validateProjectName(String projectName)
```

### Description
Guard used by `updateProjectName`: a null or blank name throws `IllegalArgumentException` (`LVC project name must not be blank`). It does not trim or length-check; trimming happens in the caller and the manifest's own validation repeats only the non-blank rule.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectName` | `String` | Candidate project name to check. |

### Returns
`void`

---

## blockPosToList

### Signature
```java
private static List<Integer> blockPosToList(BlockPos pos)
```

### Description
Converts a `BlockPos` to the manifest's three-integer position vector `[x, y, z]` using `List.of`. Used when writing region bounds.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Position to convert; non-null. |

### Returns
Immutable `List<Integer>` with exactly three coordinates.

---

## blockPosFromList

### Signature
```java
private static BlockPos blockPosFromList(List<Integer> values)
```

### Description
Converts a stored position vector back to a `BlockPos`. A null list or any list whose size is not exactly three throws `IllegalArgumentException` (`LVC position must contain three coordinates`).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `values` | `List<Integer>` | Stored x/y/z vector; must have three entries. |

### Returns
`BlockPos` with the vector's coordinates.

---

## uniqueRegionId

### Signature
```java
private static String uniqueRegionId(String name, Set<String> usedIds)
```

### Description
Normalizes the display name into an id-safe base: trim, lowercase with `Locale.ROOT`, and replace every run of characters outside `[a-z0-9_-]` with `_`; a blank result falls back to `region`. It then probes the base and then `<base>_2`, `<base>_3`, ... until `usedIds.add(candidate)` succeeds, so the returned id is registered in the set.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Display name to derive the id from; may be null. |
| `usedIds` | `Set<String>` | Existing region ids; the chosen id is added to this set. |

### Returns
`String` region id that was not present in `usedIds`.

---

## ActiveSemanticProject (record)

### Signature
```java
private record ActiveSemanticProject(LvcManifest manifest, String siteId,
                                     LvcManifest.Site site, LvcSitePlacement placement)
```

### Description
Private carrier assembled by `readActiveProject` so one editor operation sees a consistent manifest, default site and placement. It has no compact constructor and no declared methods; the implicit accessors are used directly and `site` is always the manifest's site for `siteId`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Hydrated manifest read from the repository. |
| `siteId` | `String` | Id of the site being edited (`main` when present). |
| `site` | `LvcManifest.Site` | The manifest site resolved for `siteId`. |
| `placement` | `LvcSitePlacement` | Placement resolved from the loaded Litematica tracking placement. |

### Returns
`ActiveSemanticProject` instance.

---

## See Also

- **Software Detailed Design:** [LvcSemanticProjectEditor_SDD.md](./LvcSemanticProjectEditor_SDD.md)
