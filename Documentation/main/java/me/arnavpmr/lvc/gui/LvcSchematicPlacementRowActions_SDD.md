# LvcSchematicPlacementRowActions — Software Detailed Design

> **API Documentation:** [LvcSchematicPlacementRowActions.md](./LvcSchematicPlacementRowActions.md)  
> **Source File:** [LvcSchematicPlacementRowActions.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcSchematicPlacementRowActions.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `isLvcTrackingOverlay()` (SchematicPlacement)](#6-islvctrackingoverlay-schematicplacement)
- [7. `isLvcTrackingOverlay()` (LitematicaSchematic)](#7-islvctrackingoverlay-litematicaschematic)
- [8. `openProjectManager()` (SchematicPlacement)](#8-openprojectmanager-schematicplacement)
- [9. `openProjectManager()` (LitematicaSchematic)](#9-openprojectmanager-litematicaschematic)
- [10. `openProjectEditor()` (SchematicPlacement)](#10-openprojecteditor-schematicplacement)
- [11. `openProjectEditor()` (LitematicaSchematic)](#11-openprojecteditor-litematicaschematic)
- [12. `exportLoadedOverlay()`](#12-exportloadedoverlay)
- [13. `closeProject()`](#13-closeproject)
- [14. `openProjectScreen()`](#14-openprojectscreen)
- [15. `focusTrackingOverlay()`](#15-focustrackingoverlay)
- [16. `exportBaseName()`](#16-exportbasename)
- [17. `repositoryDirectory()` (SchematicPlacement)](#17-repositorydirectory-schematicplacement)
- [18. `repositoryDirectory()` (LitematicaSchematic)](#18-repositorydirectory-litematicaschematic)
- [19. `ScreenTarget`](#19-screentarget)
- [20. `FocusAction`](#20-focusaction)


## Usage

The type is the GUI-side entry point for LVC row actions on Litematica's schematic-placement and loaded-schematic lists. The mixins `MixinWidgetSchematicPlacement` and `MixinWidgetSchematicEntry` call it from `addButtons`/`render` injections (on the client render thread) to decide whether to add Gitmatica buttons, and wire those buttons to the open/close/export methods; `LvcHotkeyActions` calls the placement overloads for the project-manager and project-editor keybinds, and `GuiLvcChangeViewer` reuses `openProjectManager(SchematicPlacement)`. The type has no state, no lifecycle, and no async work: every method runs synchronously on the caller's thread and opens screens through `GuiBase.openGui` or delegates Git I/O (manifest read, HEAD resolution, export write) inline.

---

## 1. Overview

`LvcSchematicPlacementRowActions` exists so the two Litematica row mixins and the hotkey handler can share one implementation of "does this row belong to an LVC project?" and of the follow-up actions. It resolves a repository root from a schematic file with `LvcTrackingOverlayService.semanticTrackingRepositoryDirectory`, which only recognises files under `<repository>/.git/lvc-cache/`, then reads the project name from the manifest with `LvcSemanticRepository.readManifest` and opens either `GuiLvcProjectEditor` or `GuiLvcProjectManager`.

The invariant the type protects is that no action runs on a row without a repository: every public entry point funnels through `openProjectScreen` or performs the same null check, logs a warning, shows `OPEN_FAILED_KEY`, and returns instead of throwing. Focus handling is a callback (`FocusAction`) so the placement overloads can focus a specific placement while the schematic overloads search all placements of that schematic first. User-visible results are reported through `LvcGuiMessages`, and diagnostics go through `LvcDiagnostics` at debug/warn level.

Nested types:

- `ScreenTarget` (private enum)  -  selects the screen to open; constants `PROJECT_MANAGER` and `PROJECT_EDITOR`. Because it is an enum, `target.toString()` supplies the name used in diagnostic log lines.
- `FocusAction` (private functional interface)  -  `boolean focus(Path repositoryDirectory)`; returns whether a live tracking overlay was focused, and lets each caller choose between a specific placement and a schematic-wide search.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSchematicPlacementRowActions.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import java.nio.file.Path;
import javax.annotation.Nullable;
import org.eclipse.jgit.lib.ObjectId;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.storage.LvcRepository;
import me.arnavpmr.lvc.util.LvcLitematicExportFiles;
import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.schematic.LitematicaSchematic;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
```

- Repository access (`LvcSemanticRepository`, `LvcRepository`, `LvcManifest`, `ObjectId`)  -  manifest reads and HEAD resolution for screen titles and export names.
- Overlay and Litematica state (`LvcTrackingOverlayService`, `DataManager`, `SchematicPlacement`, `LitematicaSchematic`)  -  repository detection from schematic files, overlay focus/close, placement enumeration.
- GUI (`GuiBase`, `MessageType`)  -  opening the project screens and typing the messages routed via `LvcGuiMessages`.
- Utilities (`Path`, `@Nullable`, `LvcDiagnostics`, `LvcLitematicExportFiles`)  -  nullable repository results, diagnostic logging, and deterministic `.litematic` exports.

`javax.annotation.Nullable` marks the repository-directory lookups and the optional diagnostic name/file parameters.

---

## 3. Class Declaration

```java
public final class LvcSchematicPlacementRowActions
{
```

`final` with a private constructor: a namespace for static, stateless helpers. There is no inheritance and no interface; the class is not registered anywhere, so it has no lifecycle cost.

---

## 4. Instance Fields

```java
private static final String OPEN_FAILED_KEY;
```

| Field | Type | Description |
|-------|------|-------------|
| `OPEN_FAILED_KEY` | `String` | Translation key `"gitmatica.error.lvc_project.open_from_placement_failed"`, used both for "not an LVC tracking overlay" refusals and for exceptions thrown while opening a screen. Constant and immutable. |

---

## 5. Constructor

```java
private LvcSchematicPlacementRowActions()
```

Empty private constructor that prevents instantiation of the static utility class. It has no side effects and is never called.

---

## 6. `isLvcTrackingOverlay()` (SchematicPlacement)

```java
public static boolean isLvcTrackingOverlay(SchematicPlacement placement)
```

Delegates to `repositoryDirectory(SchematicPlacement)` and returns `repositoryDirectory(placement) != null`. This is the predicate the placement-row mixin uses both to skip its Gitmatica button injection and to draw the LVC icon, so it must stay cheap: the underlying check only inspects path components (`<repository>/.git/lvc-cache/<tracking-overlay file>`). It never reads the manifest, so a row with a deleted or corrupt repository still counts as tracked.

---

## 7. `isLvcTrackingOverlay()` (LitematicaSchematic)

```java
public static boolean isLvcTrackingOverlay(LitematicaSchematic schematic)
```

Same predicate for the loaded-schematic list, resolving the repository from `schematic.getFile()`. The two overloads are separate because Litematica exposes the placement and the schematic as different row widgets; both eventually call `LvcTrackingOverlayService.semanticTrackingRepositoryDirectory`.

---

## 8. `openProjectManager()` (SchematicPlacement)

```java
public static void openProjectManager(SchematicPlacement placement)
```

Calls `openProjectScreen` with `repositoryDirectory(placement)`, `ScreenTarget.PROJECT_MANAGER`, source kind `"placement"`, the placement name and schematic file for logging, and a lambda that focuses the overlay with `LvcTrackingOverlayService.focusTrackingOverlay(repositoryDirectory, placement)`. The returned boolean is only logged (`focused={}`), so a missing live overlay does not stop the manager from opening; the null-repository and exception paths are handled inside `openProjectScreen`.

---

## 9. `openProjectManager()` (LitematicaSchematic)

```java
public static void openProjectManager(LitematicaSchematic schematic)
```

Schematic overload that reports source kind `"schematic"` and the metadata name plus `schematic.getFile()` for diagnostics. Its focus action is the private `focusTrackingOverlay(Path, LitematicaSchematic)`, because a loaded schematic has no single placement to focus.

---

## 10. `openProjectEditor()` (SchematicPlacement)

```java
public static void openProjectEditor(SchematicPlacement placement)
```

Identical to `openProjectManager(SchematicPlacement)` except for `ScreenTarget.PROJECT_EDITOR`, which makes `openProjectScreen` construct `GuiLvcProjectEditor` instead of `GuiLvcProjectManager`. Both screens receive the same `(repositoryDirectory, projectName)` pair read from the manifest.

---

## 11. `openProjectEditor()` (LitematicaSchematic)

```java
public static void openProjectEditor(LitematicaSchematic schematic)
```

Schematic overload for the editor screen, using the schematic-wide focus helper. Screen construction and error handling are shared with the other three open methods through `openProjectScreen`.

---

## 12. `exportLoadedOverlay()`

```java
public static void exportLoadedOverlay(LitematicaSchematic schematic)
```

Resolves the repository first; on `null` it logs a warning with the schematic name and file, shows `gitmatica.error.lvc_project.export_failed` with the literal `"Not an LVC tracking overlay"`, and returns. Otherwise it reads the manifest with `LvcSemanticRepository.readManifest`, computes the base name via `exportBaseName`, takes `DataManager.getSchematicsBaseDirectory()` as the destination, and writes through `LvcLitematicExportFiles.writeDeterministic`. Success logs repo/project/schematic/output at debug level and shows `gitmatica.message.lvc_project.exported` with `outputFile.fileName()`; any `Exception` (unreadable manifest, HEAD failure, write failure) is logged as a warning and reported with `export_failed` and `e.getMessage()`. The method never propagates an exception to the row button callback.

---

## 13. `closeProject()`

```java
public static boolean closeProject(LitematicaSchematic schematic)
```

Returns `false` immediately, after logging and showing `OPEN_FAILED_KEY` with `"Not an LVC tracking overlay"`, when no repository is resolved. Otherwise it pre-seeds `projectName` with the schematic metadata name, tries to replace it with `LvcSemanticRepository.readManifest(repositoryDirectory).name()`, and keeps the fallback on any exception (logged at debug level) so the confirmation message can still name the project. It then calls `LvcTrackingOverlayService.closeTrackingOverlay(repositoryDirectory)`, which removes the overlay placement and its schematic from Litematica, logs the close at debug level, shows `gitmatica.message.lvc_project.closed` with the project name, and returns `true`. The boolean return is what the row mixin uses to decide whether to refresh the schematic list.

---

## 14. `openProjectScreen()`

```java
private static void openProjectScreen(@Nullable Path repositoryDirectory, ScreenTarget target,
                                      String sourceKind, @Nullable String sourceName, @Nullable Path sourceFile,
                                      FocusAction focusAction)
```

The shared body of the four open methods. Steps: (1) if `repositoryDirectory` is `null`, warn with source kind/target/name/file and show `OPEN_FAILED_KEY`, then return; (2) read the manifest and keep `manifest.name()` as the screen title; (3) invoke `focusAction.focus(repositoryDirectory)` and log `focused=`; (4) switch on `target` and open `GuiLvcProjectEditor` or `GuiLvcProjectManager` with the repository and project name; (5) catch any `Exception` around steps 2-4, log a warning, and show `OPEN_FAILED_KEY` with `e.getMessage()`. The focus call is deliberately best-effort: a `false` result does not abort the screen opening, and the log line records which row produced the action.

---

## 15. `focusTrackingOverlay()`

```java
private static boolean focusTrackingOverlay(Path repositoryDirectory, LitematicaSchematic schematic)
```

Iterates `DataManager.getSchematicPlacementManager().getAllPlacementsOfSchematic(schematic)` and returns `true` on the first placement for which `LvcTrackingOverlayService.focusTrackingOverlay(repositoryDirectory, placement)` succeeds. If no placement yields a focus it falls back to the repository-level `LvcTrackingOverlayService.focusTrackingOverlay(repositoryDirectory)`, which uses the registry entry for the repository and returns `false` when the overlay is missing or its placement has been removed. The fallback exists because the loaded-schematic row is still valid when the schematic has been reloaded with a different placement object.

---

## 16. `exportBaseName()`

```java
private static String exportBaseName(Path repositoryDirectory, LitematicaSchematic schematic, LvcManifest manifest) throws Exception
```

Calls `LvcRepository.resolveHead(repositoryDirectory)`; a non-null `ObjectId` yields `LvcLitematicExportFiles.commitBaseName(manifest.name(), head.getName())`, i.e. `"<project>-<first 8 hex chars>"`, which makes repeated exports of the same commit deterministic. With no commits it returns the schematic metadata name, substituting `manifest.name()` when that name is `null` or blank so the result is never empty. The broad `throws Exception` exists because `resolveHead` performs Git I/O; the caller reports it through the export error message.

---

## 17. `repositoryDirectory()` (SchematicPlacement)

```java
@Nullable
private static Path repositoryDirectory(SchematicPlacement placement)
```

One-line adapter over `LvcTrackingOverlayService.semanticTrackingRepositoryDirectory(placement.getSchematicFile())`. It returns the normalized repository root (the directory containing `.git/lvc-cache/`) and `null` when the file does not follow the tracking-cache layout, which is exactly the "is this row an LVC overlay?" test. No filesystem access is performed.

---

## 18. `repositoryDirectory()` (LitematicaSchematic)

```java
@Nullable
private static Path repositoryDirectory(LitematicaSchematic schematic)
```

Schematic variant over `schematic.getFile()`. Kept as a separate overload because the placement-based path is used by the widget mixins while the schematic-based path is used by the loaded-schematic list, the export action, and the close action.

---

## 19. `ScreenTarget`

```java
private enum ScreenTarget
{
    PROJECT_MANAGER,
    PROJECT_EDITOR
}
```

Nested enum used only by `openProjectScreen` to pick the destination screen. It carries no state or methods; its constant names appear verbatim in diagnostic log lines through `Enum.toString()`.

---

## 20. `FocusAction`

```java
private interface FocusAction
{
    boolean focus(Path repositoryDirectory);
}
```

Nested single-method interface that abstracts overlay focus so the two placement overloads can target one placement while the two schematic overloads search all placements of the schematic. Implementations are the lambdas passed to `openProjectScreen`; the return value is logged but never changes control flow.
