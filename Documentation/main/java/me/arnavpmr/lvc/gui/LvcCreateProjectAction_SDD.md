# LvcCreateProjectAction — Software Detailed Design

> **API Documentation:** [LvcCreateProjectAction.md](./LvcCreateProjectAction.md)  
> **Source File:** [LvcCreateProjectAction.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcCreateProjectAction.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `promptFromSaveGui()`](#5-promptfromsavegui)
- [6. `createFromSaveGui()`](#6-createfromsavegui)
- [7. `createContext()`](#7-createcontext)
- [8. `validateProjectName()`](#8-validateprojectname)
- [9. `CreateContext`](#9-createcontext)


## Usage

`MixinGuiSchematicSaveBase` adds a "Create" button to Litematica's schematic save screen and calls `promptFromSaveGui` on click, so this class is the first step of creating a semantic project from the current area selection. Everything runs on the client thread while a world is loaded. The workflow validates the context and the name twice (in the dialog and again before scheduling), acquires the global `LVC Create Project` operation lock, and schedules `LvcSemanticInitProjectTask` on the capture world; the project manager screen for the new repository is only opened from the task's success callback.

---

## 1. Overview

The class exists to bridge two GUIs that do not know about each other: Litematica's `GuiSchematicSaveBase`, which owns the area selection and the save workflow, and Gitmatica's `GuiLvcProjectManager`, which is the real project screen. It also fronts the asynchronous initialization: the name is checked before anything is written, but the repository itself is created by `LvcSemanticInitProjectTask` on the task scheduler, which is why all success and failure handling lives in `LvcTaskCallbacks`. `LvcProjectSelectionStorage` counts the usable boxes, `LvcProjectPaths` maps the name to a directory, and `LvcPlayerIdentity` supplies the commit author.

The important invariants are about ordering and ownership. The operation lock is acquired before the task is constructed and is released explicitly only when scheduling throws synchronously; on every callback path `LvcTaskBase` releases it before invoking the callback. The name check is advisory rather than authoritative: `Files.exists` may race with another process, so the task can still fail with `FileAlreadyExistsException`, which the failure callback renders as `project_name_used`. Success opens the new GUI first and then adds the `created` message to it, because `GuiLvcMessages`/`GuiBase.addMessage` targets the currently open screen.

Nested types: `CreateContext`  -  private record `(Minecraft minecraft, Player player, AreaSelection selection, int validRegionCount)` that snapshots the precondition state so the two public entry points do not repeat the player/world/selection checks.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCreateProjectAction.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcCreateProjectAction.java
skinparam packageStyle rectangle

rectangle "LvcCreateProjectAction.java" <<FileLevel>> as file_LvcCreateProjectAction {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCreateProjectAction {
    component "LvcCreateProjectAction.java::<b>CreateContext()</b>" <<FunctionLevel>> as m_1
    component "LvcCreateProjectAction.java::<b>LvcCreateProjectAction()</b>" <<FunctionLevel>> as m_2
    component "LvcCreateProjectAction.java::<b>createContext()</b>" <<FunctionLevel>> as m_3
    component "LvcCreateProjectAction.java::<b>createFromSaveGui()</b>" <<FunctionLevel>> as m_4
    component "LvcCreateProjectAction.java::<b>promptFromSaveGui()</b>" <<FunctionLevel>> as m_5
    component "LvcCreateProjectAction.java::<b>validateProjectName()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "GuiLvcProjectManager()" as ext_13
cloud "LvcPlayerIdentity()" as ext_3
cloud "LvcSemanticInitProjectTask()" as ext_9
cloud "activeOperationName()" as ext_6
cloud "countValidSelectionRegions()" as ext_2
cloud "debug()" as ext_7
cloud "exists()" as ext_18
cloud "getInstance()" as ext_1
cloud "hasActiveOperation()" as ext_17
cloud "minecraftDisplayPath()" as ext_12
cloud "of()" as ext_10
cloud "player()" as ext_4
cloud "release()" as ext_16
cloud "repositoryDirectory()" as ext_11
cloud "resolveSemanticCaptureWorld()" as ext_8
cloud "scheduleForWorld()" as ext_15
cloud "show()" as ext_14
cloud "tryAcquire()" as ext_5

m_3 --> ext_1
m_3 --> ext_2
m_3 --> m_1
m_4 <--> m_3
m_4 <--> m_6
m_4 --> ext_3
m_4 --> ext_4
m_4 --> ext_5
m_4 --> ext_6
m_4 --> ext_7
m_4 --> ext_8
m_4 --> ext_9
m_4 --> ext_10
m_4 --> ext_11
m_4 --> ext_12
m_4 --> ext_13
m_4 --> ext_14
m_4 --> ext_15
m_4 --> ext_16
m_5 <--> m_3
m_5 --> ext_17
m_5 --> ext_6
m_5 <--> m_6
m_5 --> m_4
m_6 <--> m_6
m_6 --> ext_11
m_6 --> ext_18
m_6 --> ext_7
@enduml
```

PlantUML sources: [light theme](LvcCreateProjectAction_decomposition_light.puml) · [dark theme](LvcCreateProjectAction_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.project.LvcProjectSelectionStorage;
import me.arnavpmr.lvc.project.LvcProjectPaths;
import java.nio.file.FileAlreadyExistsException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Optional;
import javax.annotation.Nullable;
import net.minecraft.client.Minecraft;
import net.minecraft.world.entity.player.Player;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcPlayerIdentity;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcSemanticInitProjectTask;
import me.arnavpmr.lvc.task.LvcTaskCallbacks;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
import me.arnavpmr.lvc.task.LvcTaskScheduling;
import me.arnavpmr.lvc.world.LvcWorldAccess;
import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.gui.GuiSchematicSaveBase;
import fi.dy.masa.litematica.selection.AreaSelection;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.util.StringUtils;
```

- `LvcProjectSelectionStorage`, `LvcProjectPaths`  -  selection validation/counting and the name-to-directory mapping.
- `FileAlreadyExistsException`, `Files`, `Path`  -  the pre-scheduling directory collision check and the failure classification.
- `Optional`, `@Nullable`  -  the optional operation handle and the nullable name/context results.
- `Minecraft`, `Player`  -  client access, game directory, and the commit identity source.
- `LvcDiagnostics`, `LvcPlayerIdentity`  -  debug lines and the author record passed to the init task.
- `LvcOperationHandle`, `LvcSemanticInitProjectTask`, `LvcTaskCallbacks`, `LvcTaskRegistry`, `LvcTaskScheduling`  -  the lock handle, the creation task, its callback triple, the global lock, and scheduler submission.
- `LvcWorldAccess`  -  `resolveSemanticCaptureWorld`, which prefers the integrated server level in singleplayer.
- `DataManager`, `GuiSchematicSaveBase`, `AreaSelection`  -  the Litematica selection manager, the save screen, and the selection type.
- `GuiBase`, `MessageType`, `StringUtils`  -  opening the follow-up screen, message severities, and translating validation errors.

`GuiLvcTextInputDialog`, `GuiLvcProjectManager` and `GuiLvcMessages` are in the same package and need no import.

---

## 3. Class Declaration

```java
public final class LvcCreateProjectAction
{
```

`public final` with a private constructor: the mixin in `me.arnavpmr.lvc.mixin.gui` calls the two public static methods, while the implementation helpers stay private. No state is carried between calls, so every invocation re-reads the live Minecraft client and Litematica selection.

---

## 4. Constructor

```java
private LvcCreateProjectAction()
```

Empty private constructor that prevents instantiation. The class declares no fields to initialize.

---

## 5. `promptFromSaveGui()`

```java
public static void promptFromSaveGui(GuiSchematicSaveBase gui)
```

Calls `createContext(gui)` first; a `null` return means the helper already added an error to the save screen, so the method returns without opening a dialog. It then checks `LvcTaskRegistry.hasActiveOperation()`, which also covers background operations and a world unload in progress, and adds `operation_running` with `LvcTaskRegistry.activeOperationName()` instead of queueing a second operation. The repository root is captured as `context.minecraft().gameDirectory.toPath()`; the dialog is a `GuiLvcTextInputDialog` with a 256-character limit, the `create_project` title key, empty default text, `gui` as parent, `projectName -> validateProjectName(gameRunDirectory, projectName)` as validator, and a consumer that calls `createFromSaveGui(gui, projectName)`. The cast to `Consumer<String>` in the constructor call is redundant but harmless. Because `GuiLvcTextInputDialog` returns to the parent screen before invoking the consumer, `createFromSaveGui` runs with the save screen visible again.

---

## 6. `createFromSaveGui()`

```java
public static void createFromSaveGui(GuiSchematicSaveBase gui, @Nullable String repositoryName)
```

Rebuilds the context and normalizes the name (`null` becomes `""`, otherwise `trim()`), then runs `validateProjectName` a second time; this catches direct callers and selection changes that happened while the dialog was open, and reports failures as `create_failed` with the already-localized validation string. The method then enters a `try` block: it creates the `LvcPlayerIdentity` from `player.getName().getString()` and `player.getUUID()`, acquires `LVC Create Project` keyed by the game directory, and returns after adding `operation_running` if the registry refuses. `LvcWorldAccess.resolveSemanticCaptureWorld(minecraft.level)` supplies the world for both the task and `LvcTaskScheduling.scheduleForWorld`, which is the integrated server level in singleplayer, so the init task runs on the server scheduler there.

The task is constructed with the game directory, not the final repository path: `LvcSemanticInitProjectTask` derives the repository with `LvcProjectPaths.repositoryDirectory(gameRunDirectory, displayName)` and creates it. The success callback derives the created project name from `result.repositoryDirectory().getFileName().toString()`, computes the display path with `LvcProjectPaths.minecraftDisplayPath`, opens a new `GuiLvcProjectManager(result.repositoryDirectory(), createdProjectName)`, and only then adds `gitmatica.message.lvc_project.created` with the display path and `result.commitId()` so the message lands on the new screen. The failure callback distinguishes `FileAlreadyExistsException` (mapped to `project_name_used`) from every other exception (mapped to `create_failed` with `e.getMessage()`); the abort callback reports `task_aborted` with the operation name. Finally `LvcTaskScheduling.scheduleForWorld(captureWorld, task)` submits the task and `task_started` is shown. Any synchronous exception releases the handle if it was acquired and reports `create_failed`.

---

## 7. `createContext()`

```java
@Nullable
private static CreateContext createContext(GuiSchematicSaveBase gui)
```

Reads `Minecraft.getInstance()` once and validates in order: player presence (`no_player`), client level presence (`no_world`), `DataManager.getSelectionManager().getCurrentSelection()` being `null` or having no sub-region boxes (`litematica.message.error.schematic_save_no_area_selected`), and `LvcProjectSelectionStorage.countValidSelectionRegions(selection) <= 0` (`simple_selection_required`). Every failure adds an ERROR message to `gui` and returns `null`; success returns a `CreateContext` carrying the client, player, selection and count. The selection is not copied, so the context must be used while that selection is still current, which is true for both call sites because they act immediately.

---

## 8. `validateProjectName()`

```java
@Nullable
private static String validateProjectName(Path gameRunDirectory, @Nullable String projectName)
```

Serves as both the dialog validator and the pre-scheduling guard, returning `null` for an acceptable name and a translated message otherwise. It rejects `null`/blank input with `gitmatica.error.lvc_project_editor.project_name_required`, trims the name, and delegates the real rule to `LvcProjectSelectionStorage.validateProjectName` (currently: must not be blank), whose `IllegalArgumentException` is caught, logged with the raw input, and mapped to `gitmatica.error.lvc_project_manager.project_name_invalid`. It then resolves `LvcProjectPaths.repositoryDirectory(gameRunDirectory, normalizedProjectName)` and returns `gitmatica.error.lvc_project_manager.project_name_used` if that path already exists. The returned strings are already translated (`StringUtils.translate`), so callers must not translate them again.

---

## 9. `CreateContext`

```java
private record CreateContext(Minecraft minecraft, Player player, AreaSelection selection, int validRegionCount)
```

Private record with no compact constructor and no extra methods, so the four components are stored exactly as supplied. It exists purely to bundle the values read by `createContext` for the two public methods: `promptFromSaveGui` uses `minecraft()` and the count implicitly through the shared validation, while `createFromSaveGui` reads `minecraft()`, `player()`, `selection()` and `validRegionCount()` for the task arguments and the debug line.
