# LvcSchematicPlacementRowActions

> **Software Detailed Documentation:** [LvcSchematicPlacementRowActions_SDD.md](./LvcSchematicPlacementRowActions_SDD.md)  
> **Source File:** [LvcSchematicPlacementRowActions.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcSchematicPlacementRowActions.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSchematicPlacementRowActions (Constructor)](#lvcschematicplacementrowactions-constructor)
- [isLvcTrackingOverlay (SchematicPlacement)](#islvctrackingoverlay-schematicplacement)
- [isLvcTrackingOverlay (LitematicaSchematic)](#islvctrackingoverlay-litematicaschematic)
- [openProjectManager (SchematicPlacement)](#openprojectmanager-schematicplacement)
- [openProjectManager (LitematicaSchematic)](#openprojectmanager-litematicaschematic)
- [openProjectEditor (SchematicPlacement)](#openprojecteditor-schematicplacement)
- [openProjectEditor (LitematicaSchematic)](#openprojecteditor-litematicaschematic)
- [exportLoadedOverlay](#exportloadedoverlay)
- [closeProject](#closeproject)
- [openProjectScreen](#openprojectscreen)
- [focusTrackingOverlay](#focustrackingoverlay)
- [exportBaseName](#exportbasename)
- [repositoryDirectory (SchematicPlacement)](#repositorydirectory-schematicplacement)
- [repositoryDirectory (LitematicaSchematic)](#repositorydirectory-litematicaschematic)
- [See Also](#see-also)


## Usage

`LvcSchematicPlacementRowActions` is the static action layer behind the Gitmatica buttons that appear on Litematica's schematic-placement and loaded-schematic list rows. The row mixins (`MixinWidgetSchematicPlacement`, `MixinWidgetSchematicEntry`) and the hotkey handler `LvcHotkeyActions` call it to detect whether a row belongs to an LVC tracking overlay and to open the project manager, open the project editor, close the overlay, or export the loaded schematic. Every entry point is null-tolerant: the type derives the repository directory from the row's backing file and, when that file is not an LVC tracking cache, reports an error instead of throwing. All methods must be called on the client thread because they touch Litematica placement state and open screens.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSchematicPlacementRowActions.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcSchematicPlacementRowActions.java
skinparam packageStyle rectangle

rectangle "LvcSchematicPlacementRowActions.java" <<FileLevel>> as file_LvcSchematicPlacementRowActions {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSchematicPlacementRowActions {
    component "LvcSchematicPlacementRowActions.java::<b>LvcSchematicPlacementRowActions()</b>" <<FunctionLevel>> as m_1
    component "LvcSchematicPlacementRowActions.java::<b>closeProject()</b>" <<FunctionLevel>> as m_2
    component "LvcSchematicPlacementRowActions.java::<b>exportBaseName()</b>" <<FunctionLevel>> as m_3
    component "LvcSchematicPlacementRowActions.java::<b>exportLoadedOverlay()</b>" <<FunctionLevel>> as m_4
    component "LvcSchematicPlacementRowActions.java::<b>focusTrackingOverlay()</b>" <<FunctionLevel>> as m_5
    component "LvcSchematicPlacementRowActions.java::<b>isLvcTrackingOverlay()</b>" <<FunctionLevel>> as m_6
    component "LvcSchematicPlacementRowActions.java::<b>openProjectEditor()</b>" <<FunctionLevel>> as m_7
    component "LvcSchematicPlacementRowActions.java::<b>openProjectManager()</b>" <<FunctionLevel>> as m_8
    component "LvcSchematicPlacementRowActions.java::<b>openProjectScreen()</b>" <<FunctionLevel>> as m_9
    component "LvcSchematicPlacementRowActions.java::<b>repositoryDirectory()</b>" <<FunctionLevel>> as m_10
  }
}

cloud "GuiLvcProjectEditor()" as ext_10
cloud "GuiLvcProjectManager()" as ext_11
cloud "closeTrackingOverlay()" as ext_5
cloud "commitBaseName()" as ext_7
cloud "debug()" as ext_4
cloud "path()" as ext_9
cloud "readManifest()" as ext_3
cloud "resolveHead()" as ext_6
cloud "semanticTrackingRepositoryDirectory()" as ext_12
cloud "show()" as ext_2
cloud "warn()" as ext_1
cloud "writeDeterministic()" as ext_8

m_2 <--> m_10
m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_4 <--> m_10
m_4 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_4 <--> m_3
m_4 --> ext_8
m_4 --> ext_4
m_4 --> ext_9
m_5 <--> m_5
m_6 <--> m_10
m_7 --> m_9
m_7 <--> m_10
m_7 <--> m_5
m_8 --> m_9
m_8 <--> m_10
m_8 <--> m_5
m_9 --> ext_1
m_9 --> ext_2
m_9 --> ext_3
m_9 --> ext_4
m_9 --> ext_10
m_9 --> ext_11
m_10 --> ext_12
@enduml
```

PlantUML sources: [light theme](LvcSchematicPlacementRowActions_decomposition_light.puml) · [dark theme](LvcSchematicPlacementRowActions_decomposition_dark.puml)

---

## Fields

- `OPEN_FAILED_KEY` (`String`)  -  Translation key `"gitmatica.error.lvc_project.open_from_placement_failed"` used for every "this row has no LVC repository" error and for unexpected exceptions while opening a project screen.

---

## LvcSchematicPlacementRowActions (Constructor)

### Signature
```java
private LvcSchematicPlacementRowActions()
```

### Description
Private no-op constructor; the class is a static utility holder and is never instantiated.

### Parameters
None.

### Returns
`LvcSchematicPlacementRowActions` instance.

---

## isLvcTrackingOverlay (SchematicPlacement)

### Signature
```java
public static boolean isLvcTrackingOverlay(SchematicPlacement placement)
```

### Description
Tests whether the placement's schematic file is an LVC tracking cache file by resolving `repositoryDirectory(placement)`. Returns `true` only when the file lives under `<repository>/.git/lvc-cache/`, so ordinary Litematica placements are reported as not tracked.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `SchematicPlacement` | Placement whose `getSchematicFile()` is inspected; must be non-null. |

### Returns
`boolean`  -  `true` when the placement is backed by an LVC tracking overlay, `false` otherwise.

---

## isLvcTrackingOverlay (LitematicaSchematic)

### Signature
```java
public static boolean isLvcTrackingOverlay(LitematicaSchematic schematic)
```

### Description
Schematic-level variant of the check, used when the loaded-schematic list renders a row. It resolves the repository directory from `schematic.getFile()` and reports `true` when that file matches the tracking-cache layout.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematic` | `LitematicaSchematic` | Loaded schematic whose `getFile()` is inspected; must be non-null. |

### Returns
`boolean`  -  `true` when the schematic is an LVC tracking overlay, `false` otherwise.

---

## openProjectManager (SchematicPlacement)

### Signature
```java
public static void openProjectManager(SchematicPlacement placement)
```

### Description
Opens `GuiLvcProjectManager` for the placement's repository after focusing the tracking overlay. Delegates to `openProjectScreen` with target `PROJECT_MANAGER`, source kind `"placement"`, and a focus action that calls `LvcTrackingOverlayService.focusTrackingOverlay(repositoryDirectory, placement)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `SchematicPlacement` | Placement row that was clicked; must be non-null. |

### Returns
`void`

---

## openProjectManager (LitematicaSchematic)

### Signature
```java
public static void openProjectManager(LitematicaSchematic schematic)
```

### Description
Schematic-level variant used by the loaded-schematic row. It opens `GuiLvcProjectManager` with source kind `"schematic"` and focuses the overlay through the private `focusTrackingOverlay(Path, LitematicaSchematic)` helper, which tries every placement of that schematic.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematic` | `LitematicaSchematic` | Loaded schematic row that was clicked; must be non-null. |

### Returns
`void`

---

## openProjectEditor (SchematicPlacement)

### Signature
```java
public static void openProjectEditor(SchematicPlacement placement)
```

### Description
Opens `GuiLvcProjectEditor` for the placement's repository. Uses source kind `"placement"` and the same per-placement focus action as `openProjectManager(SchematicPlacement)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `SchematicPlacement` | Placement row that was clicked; must be non-null. |

### Returns
`void`

---

## openProjectEditor (LitematicaSchematic)

### Signature
```java
public static void openProjectEditor(LitematicaSchematic schematic)
```

### Description
Schematic-level variant that opens `GuiLvcProjectEditor` with source kind `"schematic"`, focusing the overlay by searching the placements that use the given schematic.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematic` | `LitematicaSchematic` | Loaded schematic row that was clicked; must be non-null. |

### Returns
`void`

---

## exportLoadedOverlay

### Signature
```java
public static void exportLoadedOverlay(LitematicaSchematic schematic)
```

### Description
Writes the loaded tracking-overlay schematic to Litematica's schematic base directory as a deterministic export file. It reads the manifest, derives a base name from the current HEAD commit when one exists, and calls `LvcLitematicExportFiles.writeDeterministic(schematic, outputDirectory, baseName)`. On success it shows `gitmatica.message.lvc_project.exported` with the produced file name; a missing repository shows `gitmatica.error.lvc_project.export_failed` with the literal `"Not an LVC tracking overlay"`, and any thrown exception is reported with the same error key and `getMessage()`. Exceptions are logged and swallowed, so the GUI never receives one.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematic` | `LitematicaSchematic` | Loaded tracking-overlay schematic to serialize; must be non-null and carry a file path. |

### Returns
`void`

---

## closeProject

### Signature
```java
public static boolean closeProject(LitematicaSchematic schematic)
```

### Description
Closes the tracking overlay for the schematic's repository via `LvcTrackingOverlayService.closeTrackingOverlay`, removes it from placement state, and shows `gitmatica.message.lvc_project.closed` with the project name. The project name comes from the manifest when it can be read; if reading fails the schematic's metadata name is used and the failure is logged at debug level. A missing repository shows `OPEN_FAILED_KEY` with `"Not an LVC tracking overlay"` and returns `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematic` | `LitematicaSchematic` | Loaded tracking-overlay schematic whose overlay should be closed; must be non-null. |

### Returns
`boolean`  -  `true` when the overlay was closed, `false` when the row was not an LVC tracking overlay.

---

## openProjectScreen

### Signature
```java
private static void openProjectScreen(@Nullable Path repositoryDirectory, ScreenTarget target,
                                      String sourceKind, @Nullable String sourceName, @Nullable Path sourceFile,
                                      FocusAction focusAction)
```

### Description
Shared implementation for the four open actions. With a null directory it logs a warning and shows `OPEN_FAILED_KEY` with `"Not an LVC tracking overlay"`, then returns. Otherwise it reads the manifest for the project name, runs the supplied focus action, logs the outcome at debug level, and opens `GuiLvcProjectEditor` for `ScreenTarget.PROJECT_EDITOR` or `GuiLvcProjectManager` otherwise. Any exception from the manifest read, the focus action, or screen construction is logged and reported through `OPEN_FAILED_KEY` with the exception message.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Resolved repository root, or `null` when the row is not an LVC tracking overlay. |
| `target` | `ScreenTarget` | Which screen to open: `PROJECT_MANAGER` or `PROJECT_EDITOR`. |
| `sourceKind` | `String` | Diagnostic label for the originating row type (`"placement"` or `"schematic"`). |
| `sourceName` | `String` | Display name of the row, used only in diagnostic logs; may be `null`. |
| `sourceFile` | `Path` | Backing schematic file, used only in diagnostic logs; may be `null`. |
| `focusAction` | `FocusAction` | Callback that focuses the overlay and returns whether a live overlay was found. |

### Returns
`void`

---

## focusTrackingOverlay

### Signature
```java
private static boolean focusTrackingOverlay(Path repositoryDirectory, LitematicaSchematic schematic)
```

### Description
Finds a placement that uses the given schematic and focuses the repository's overlay on it, iterating `DataManager.getSchematicPlacementManager().getAllPlacementsOfSchematic(schematic)` and returning on the first success. When no per-placement focus succeeds it falls back to `LvcTrackingOverlayService.focusTrackingOverlay(repositoryDirectory)`, which focuses whatever overlay the registry currently holds for that repository.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose overlay should be focused; must be non-null. |
| `schematic` | `LitematicaSchematic` | Loaded schematic whose placements are searched for a focusable overlay. |

### Returns
`boolean`  -  `true` if any placement focus or the repository-level fallback succeeded.

---

## exportBaseName

### Signature
```java
private static String exportBaseName(Path repositoryDirectory, LitematicaSchematic schematic, LvcManifest manifest) throws Exception
```

### Description
Chooses the file-name stem for an export. It resolves HEAD with `LvcRepository.resolveHead`; when a commit exists the stem is `LvcLitematicExportFiles.commitBaseName(manifest.name(), head.getName())`, i.e. the project name plus the first eight characters of the commit id. Without a commit it falls back to the schematic's metadata name, or to `manifest.name()` when that name is null or blank.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root passed to `resolveHead`; must contain a readable Git repository. |
| `schematic` | `LitematicaSchematic` | Loaded schematic used for the fallback name. |
| `manifest` | `LvcManifest` | Already-read manifest supplying the project name. |

### Returns
`String`  -  non-blank base name for the export file.

---

## repositoryDirectory (SchematicPlacement)

### Signature
```java
@Nullable
private static Path repositoryDirectory(SchematicPlacement placement)
```

### Description
Resolves the owning repository from `placement.getSchematicFile()` with `LvcTrackingOverlayService.semanticTrackingRepositoryDirectory`. Returns `null` when the file is not under `<repository>/.git/lvc-cache/`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `SchematicPlacement` | Placement to inspect; must be non-null. |

### Returns
`Path`  -  normalized repository root, or `null` when the placement is not an LVC tracking overlay.

---

## repositoryDirectory (LitematicaSchematic)

### Signature
```java
@Nullable
private static Path repositoryDirectory(LitematicaSchematic schematic)
```

### Description
Schematic-level counterpart that resolves the repository from `schematic.getFile()`. Used by the loaded-schematic actions and by the schematic-level tracking check.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schematic` | `LitematicaSchematic` | Loaded schematic to inspect; must be non-null. |

### Returns
`Path`  -  normalized repository root, or `null` when the schematic is not an LVC tracking overlay.

---

## See Also

- **Software Detailed Design:** [LvcSchematicPlacementRowActions_SDD.md](./LvcSchematicPlacementRowActions_SDD.md)
- **Related:** [`LvcTrackingOverlayService`](../overlay/LvcTrackingOverlayService.md), [`LvcSemanticRepository`](../storage/LvcSemanticRepository.md), [`LvcLitematicExportFiles`](../util/LvcLitematicExportFiles.md), [`LvcGuiMessages`](./LvcGuiMessages.md), [`GuiLvcProjectManager`](./GuiLvcProjectManager.md)
