# LvcHotkeyActions — Software Detailed Design

> **API Documentation:** [LvcHotkeyActions.md](./LvcHotkeyActions.md)  
> **Source File:** [LvcHotkeyActions.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcHotkeyActions.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `handle()`](#5-handle)
- [6. `selectedRepositoryDirectory()`](#6-selectedrepositorydirectory)
- [7. `projectAction()`](#7-projectaction)


## Usage

`LvcKeyCallbacks.init` registers one `IHotkeyCallback` (`ProjectHotkeyCallback.onKeyAction`) on every hotkey in `LvcHotkeys.HOTKEY_LIST`, and that callback is the only caller of `handle`. Hotkey processing happens on the client thread during input handling, so the method may run with no screen open (`GuiUtils.getCurrentScreen()` returns `null`), which is why the action path creates a `GuiLvcProjectManager` instead of requiring the manager to be the active screen. The class has no fields and no lifecycle; each invocation resolves everything it needs from the current selection and the repository on disk.

---

## 1. Overview

`LvcHotkeyActions` maps the seven configurable Gitmatica hotkeys onto existing GUI flows so players can work without opening the project screen. Three keys open screens directly (`OPEN_PROJECT_BROWSER` → `GuiLvcProjectBrowser`, `OPEN_PROJECT_MANAGER` → `LvcSchematicPlacementRowActions.openProjectManager`, `OPEN_PROJECT_EDITOR` → `LvcSchematicPlacementRowActions.openProjectEditor`). The remaining four reuse the manager's controller: `DISCARD_CHANGES`, `CLEAR_AREA`, and `SAVE_VERSION` become a `GuiLvcProjectButtonType` and go through `GuiLvcProjectManager.handleHotkeyAction`, while `UNDO_LAST_SAVE` goes through `handleHotkeyUndoLastSave`. That path constructs a `GuiLvcProjectManager` that is never opened — it acts only as the owner of a `GuiLvcProjectController`, whose `prepareHotkeyAction` refreshes repository state, offers recovery for an interrupted operation once, focuses the tracking overlay, and then dispatches the button action.

One precondition gate covers every branch: the client must have a player and level, Litematica must report a selected schematic placement, and that placement's schematic file must resolve to an LVC repository. As a consequence even the project-browser hotkey does nothing unless an LVC tracking placement is selected. Keybinds are identified by reference against the `ConfigHotkey` instances in `LvcHotkeys`, not by key code, so changing a binding in the config UI automatically follows. Failures while reading the manifest or building the manager are logged and shown as a user-facing error, and `handle` still reports the hotkey as consumed.

---

## Decomposition Diagram

Function-level call decomposition for `LvcHotkeyActions.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcHotkeyActions.java
skinparam packageStyle rectangle

rectangle "LvcHotkeyActions.java" <<FileLevel>> as file_LvcHotkeyActions {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcHotkeyActions {
    component "LvcHotkeyActions.java::<b>LvcHotkeyActions()</b>" <<FunctionLevel>> as m_1
    component "LvcHotkeyActions.java::<b>handle()</b>" <<FunctionLevel>> as m_2
    component "LvcHotkeyActions.java::<b>projectAction()</b>" <<FunctionLevel>> as m_3
    component "LvcHotkeyActions.java::<b>selectedRepositoryDirectory()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "GuiLvcProjectBrowser()" as ext_2
cloud "GuiLvcProjectManager()" as ext_6
cloud "getInstance()" as ext_1
cloud "handleHotkeyAction()" as ext_8
cloud "handleHotkeyUndoLastSave()" as ext_7
cloud "openProjectEditor()" as ext_4
cloud "openProjectManager()" as ext_3
cloud "readManifest()" as ext_5
cloud "semanticTrackingRepositoryDirectory()" as ext_11
cloud "show()" as ext_10
cloud "warn()" as ext_9

m_2 --> ext_1
m_2 <--> m_4
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 <--> m_3
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_2 --> ext_9
m_2 --> ext_10
m_4 --> ext_11
@enduml
```

PlantUML sources: [light theme](LvcHotkeyActions_decomposition_light.puml) · [dark theme](LvcHotkeyActions_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.nio.file.Path;
import javax.annotation.Nullable;
import net.minecraft.client.Minecraft;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.config.LvcHotkeys;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.storage.LvcSemanticRepository;

import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.hotkeys.IKeybind;
```

- Java (`Path`, `Nullable`)  -  nullable repository path returned by the placement lookup.
- Minecraft client (`Minecraft`)  -  in-game guard and the singleton used only for `player`/`level`.
- LVC (`LvcDiagnostics`, `LvcHotkeys`, `LvcManifest`, `LvcTrackingOverlayService`, `LvcSemanticRepository`)  -  hotkey definitions, manifest metadata for the manager title, placement-to-repository resolution, and manifest reading.
- Litematica/malilib (`DataManager`, `SchematicPlacement`, `GuiBase`, `MessageType`, `IKeybind`)  -  placement selection, screen opening, message severity, and the hotkey payload.

---

## 3. Class Declaration

```java
public final class LvcHotkeyActions
{
```

Public final utility class with only a private constructor: it is reachable from `me.arnavpmr.lvc.config` for the key callback but cannot be instantiated or extended. All behavior is static and derived from the arguments and current client state.

---

## 4. Constructor

```java
private LvcHotkeyActions()
```

Private no-op constructor that prevents instantiation of the static dispatch class.

---

## 5. `handle()`

```java
public static boolean handle(IKeybind keybind)
```

The method is ordered as a short-circuit chain:

1. Reads `Minecraft.getInstance()` and returns `false` if `player` or `level` is `null`.
2. Asks `DataManager.getSchematicPlacementManager().getSelectedSchematicPlacement()` for the placement and resolves its repository through `selectedRepositoryDirectory`. A `null` placement or repository returns `false`, so ordinary (non-LVC) selections are ignored.
3. Handles the three screen-opening keys by reference comparison: `OPEN_PROJECT_BROWSER` opens `new GuiLvcProjectBrowser()` through `GuiBase.openGui`; `OPEN_PROJECT_MANAGER` and `OPEN_PROJECT_EDITOR` call `LvcSchematicPlacementRowActions.openProjectManager(placement)` / `openProjectEditor(placement)`, which perform their own manifest read and error reporting. All three return `true`.
4. Computes `undoLastSave` and `projectAction(keybind)`; when neither matches, returns `false` without touching the repository.
5. In a `try` block, reads the manifest (`LvcSemanticRepository.readManifest`) and builds `new GuiLvcProjectManager(repositoryDirectory, manifest.name())`. The manager is not opened; the method calls `handleHotkeyUndoLastSave()` or `handleHotkeyAction(action)`, both of which first run `GuiLvcProjectController.prepareHotkeyAction` and then `focusTrackingOverlay`.
6. `catch (Exception e)` logs `repo`, `action`, and the message with `LvcDiagnostics.warn`, shows `gitmatica.error.lvc_project.open_from_placement_failed` with `e.getMessage()`, and returns `true`.

Because the manifest read happens after the screen-opening branches, a corrupt repository blocks only the four action hotkeys, not the browser/manager/editor shortcuts.

---

## 6. `selectedRepositoryDirectory()`

```java
@Nullable
private static Path selectedRepositoryDirectory(@Nullable SchematicPlacement placement)
```

Returns `null` when `placement` is `null`, otherwise delegates to `LvcTrackingOverlayService.semanticTrackingRepositoryDirectory(placement.getSchematicFile())`. That helper inspects the file path and only derives a directory for files stored under an LVC tracking-overlay cache layout; it normalizes the result and returns `null` for anything else, which is what makes the hotkeys a no-op on ordinary Litematica placements.

---

## 7. `projectAction()`

```java
@Nullable
private static GuiLvcProjectButtonType projectAction(IKeybind keybind)
```

A pure mapping used by `handle` before it reads the manifest: `DISCARD_CHANGES.getKeybind()` → `DISCARD_CHANGES`, `CLEAR_AREA.getKeybind()` → `CLEAR_AREA`, `SAVE_VERSION.getKeybind()` → `SAVE_VERSION`, and `null` for every other keybind (including `UNDO_LAST_SAVE`, which is routed separately). It performs no I/O and has no side effects.
