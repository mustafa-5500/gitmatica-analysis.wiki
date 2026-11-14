# LvcCreateProjectAction

> **Software Detailed Documentation:** [LvcCreateProjectAction_SDD.md](./LvcCreateProjectAction_SDD.md)  
> **Source File:** [LvcCreateProjectAction.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcCreateProjectAction.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcCreateProjectAction (Constructor)](#lvccreateprojectaction-constructor)
- [promptFromSaveGui](#promptfromsavegui)
- [createFromSaveGui](#createfromsavegui)
- [createContext](#createcontext)
- [validateProjectName](#validateprojectname)
- [CreateContext (record)](#createcontext-record)
- [See Also](#see-also)


## Usage

`LvcCreateProjectAction` turns the Litematica "Save Schematic" screen into the entry point for creating a semantic Gitmatica project from the current area selection. `MixinGuiSchematicSaveBase` adds a "Create" button that calls `promptFromSaveGui` with the `GuiSchematicSaveBase`; that method validates the player, world and selection, then opens a name dialog whose validator and submit callback are the two other entry points. Project creation itself runs as the `LVC Create Project` task (`LvcSemanticInitProjectTask`), and the success callback replaces the save screen with a `GuiLvcProjectManager` for the new repository. Callers must have an active Litematica area selection with at least one valid box and must be in a loaded world with a player.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCreateProjectAction.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcCreateProjectAction (Constructor)

### Signature
```java
private LvcCreateProjectAction()
```

### Description
Private no-op constructor: the class only exposes static entry points and is never instantiated.

### Parameters
None.

### Returns
`LvcCreateProjectAction` instance.

---

## promptFromSaveGui

### Signature
```java
public static void promptFromSaveGui(GuiSchematicSaveBase gui)
```

### Description
Builds a `CreateContext` through `createContext`, returning silently when it reports a missing player, missing world or invalid selection to the GUI. It then refuses to start while `LvcTaskRegistry.hasActiveOperation()` is true, adding `gitmatica.error.lvc_project.operation_running` with `LvcTaskRegistry.activeOperationName()`. Otherwise it opens a `GuiLvcTextInputDialog` (256-character limit, title `gitmatica.gui.title.lvc_project_manager.create_project`, empty default text, parent `gui`) whose validator is `validateProjectName(gameRunDirectory, ...)` and whose submit consumer delegates to `createFromSaveGui`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gui` | `GuiSchematicSaveBase` | Litematica save screen that owns the selection and receives validation messages; its `gameDirectory` is used as the repository root. Non-null, not checked. |

### Returns
`void`

---

## createFromSaveGui

### Signature
```java
public static void createFromSaveGui(GuiSchematicSaveBase gui, @Nullable String repositoryName)
```

### Description
Re-validates the context and the requested name (`null` is treated as `""`, other input is trimmed) before doing any work, reporting failures through `gui.addMessage(MessageType.ERROR, "gitmatica.error.lvc_project.create_failed", validationError)`. It acquires the global `LVC Create Project` lock keyed by the game directory, builds an `LvcPlayerIdentity` from the player name and UUID, resolves the capture world with `LvcWorldAccess.resolveSemanticCaptureWorld`, and schedules an `LvcSemanticInitProjectTask` for the selection. On success it opens `GuiLvcProjectManager(result.repositoryDirectory(), createdProjectName)` and adds `gitmatica.message.lvc_project.created` with the Minecraft-relative display path and the commit id; `FileAlreadyExistsException` maps to `project_name_used`, any other exception to `create_failed` with the exception message. A synchronous failure after the lock was acquired releases the handle; the task's abort callback reports `task_aborted`, and the start reports `task_started`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gui` | `GuiSchematicSaveBase` | Parent save screen used for error messages and context; non-null. |
| `repositoryName` | `String` | Requested project name; may be `null` (treated as empty). Blank values fail validation, surrounding whitespace is trimmed, and the name becomes the repository directory name under the game directory. |

### Returns
`void`

---

## createContext

### Signature
```java
@Nullable
private static CreateContext createContext(GuiSchematicSaveBase gui)
```

### Description
Collects the shared precondition state. It reports `gitmatica.error.lvc_project.no_player` when there is no client player, `gitmatica.error.lvc_project.no_world` when there is no client level, `litematica.message.error.schematic_save_no_area_selected` when `DataManager.getSelectionManager().getCurrentSelection()` is `null` or has no sub-region boxes, and `gitmatica.error.lvc_project.simple_selection_required` when `LvcProjectSelectionStorage.countValidSelectionRegions(selection)` is not positive. Messages go to `gui.addMessage(MessageType.ERROR, ...)`, and any failure returns `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gui` | `GuiSchematicSaveBase` | Screen that receives the error messages; non-null. |

### Returns
A `CreateContext` with the client, player, selection and valid-region count, or `null` after an error message was added.

---

## validateProjectName

### Signature
```java
@Nullable
private static String validateProjectName(Path gameRunDirectory, @Nullable String projectName)
```

### Description
Returns a translated, already-localized error string for invalid names, and `null` when the name is acceptable. A `null` or blank name yields `gitmatica.error.lvc_project_editor.project_name_required`; otherwise the trimmed name is passed to `LvcProjectSelectionStorage.validateProjectName`, resolved to `LvcProjectPaths.repositoryDirectory(gameRunDirectory, normalizedProjectName)`, and rejected with `gitmatica.error.lvc_project_manager.project_name_used` when `Files.exists(repositoryDirectory)`. An `IllegalArgumentException` from the storage validator is logged at debug level and mapped to `gitmatica.error.lvc_project_manager.project_name_invalid`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gameRunDirectory` | `Path` | Minecraft game directory used as the project root when checking whether the repository already exists. |
| `projectName` | `String` | Candidate name from the text dialog; may be `null` or blank. |

### Returns
The translated validation error to display, or `null` when the name is free and well-formed.

---

## CreateContext (record)

### Signature
```java
private record CreateContext(Minecraft minecraft, Player player, AreaSelection selection, int validRegionCount)
```

### Description
Carrier for the precondition check shared by `promptFromSaveGui` and `createFromSaveGui`, so the player/world/selection validation and the valid-region count run once per call. It has no validation or extra methods; `promptFromSaveGui` reads `minecraft().gameDirectory`, and `createFromSaveGui` reads all four components.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `minecraft` | `Minecraft` | Client instance captured when the context was built; supplies the game directory. |
| `player` | `Player` | Client player whose name and UUID become the commit identity. |
| `selection` | `AreaSelection` | Current Litematica selection with at least one sub-region box. |
| `validRegionCount` | `int` | Number of boxes accepted by `LvcProjectSelectionStorage.countValidSelectionRegions`; always `> 0`. |

### Returns
`CreateContext` instance.

---

## See Also

- **Software Detailed Design:** [LvcCreateProjectAction_SDD.md](./LvcCreateProjectAction_SDD.md)
