# LvcVersionWorkflow

> **Software Detailed Documentation:** [LvcVersionWorkflow_SDD.md](./LvcVersionWorkflow_SDD.md)  
> **Source File:** [LvcVersionWorkflow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcVersionWorkflow.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcVersionWorkflow (Constructor)](#lvcversionworkflow-constructor)
- [commitStoredSelectionWithCurrentSelectionFallback](#commitstoredselectionwithcurrentselectionfallback)
- [updateAreasFromCurrentSelection](#updateareasfromcurrentselection)
- [handleCommitResult](#handlecommitresult)
- [shortCommitId](#shortcommitid)
- [See Also](#see-also)


## Usage

`LvcVersionWorkflow` implements the two write operations of the project manager screen: "Save Version" and "Update Areas". `GuiLvcProjectController` forwards both controller calls here after its interrupted-operation prompt, and each method validates the client player and world, acquires the global operation lock through `LvcOperationCoordinator`, refuses to run on a detached HEAD, and schedules an `LvcSemanticCommitTask`. The task captures the authoritative world and commits the resulting site content, so these methods never touch the world or the repository directly. They are package-private because the GUI package is their only caller.

---

## Decomposition Diagram

Function-level call decomposition for `LvcVersionWorkflow.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcVersionWorkflow.java
skinparam packageStyle rectangle

rectangle "LvcVersionWorkflow.java" <<FileLevel>> as file_LvcVersionWorkflow {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcVersionWorkflow {
    component "LvcVersionWorkflow.java::<b>LvcVersionWorkflow()</b>" <<FunctionLevel>> as m_1
    component "LvcVersionWorkflow.java::<b>commitStoredSelectionWithCurrentSelectionFallback()</b>" <<FunctionLevel>> as m_2
    component "LvcVersionWorkflow.java::<b>handleCommitResult()</b>" <<FunctionLevel>> as m_3
    component "LvcVersionWorkflow.java::<b>shortCommitId()</b>" <<FunctionLevel>> as m_4
    component "LvcVersionWorkflow.java::<b>updateAreasFromCurrentSelection()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "LvcPlayerIdentity()" as ext_7
cloud "LvcSemanticCommitTask()" as ext_8
cloud "acquire()" as ext_3
cloud "commit()" as ext_12
cloud "createRegionsFromSelection()" as ext_23
cloud "debug()" as ext_18
cloud "focusHistoryCommitAfterNextRefresh()" as ext_20
cloud "focusTrackingOverlay()" as ext_13
cloud "getInstance()" as ext_1
cloud "initGui()" as ext_21
cloud "isDetachedHead()" as ext_4
cloud "loadTrackingOverlay()" as ext_19
cloud "of()" as ext_9
cloud "readState()" as ext_22
cloud "refreshHistory()" as ext_15
cloud "refreshRepositoryState()" as ext_14
cloud "regionCount()" as ext_25
cloud "regionCountText()" as ext_24
cloud "release()" as ext_5
cloud "resolveSemanticCaptureWorld()" as ext_6
cloud "scheduleStarted()" as ext_11
cloud "show()" as ext_2
cloud "showTaskError()" as ext_10
cloud "syncBranchDropdownSelection()" as ext_16
cloud "updateTitle()" as ext_17

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_2 --> ext_9
m_2 --> m_3
m_2 --> ext_10
m_2 --> ext_11
m_3 --> ext_12
m_3 --> ext_13
m_3 --> ext_14
m_3 --> ext_15
m_3 --> ext_16
m_3 --> ext_17
m_3 --> ext_18
m_3 --> ext_2
m_3 --> ext_19
m_3 --> ext_20
m_3 --> ext_21
m_3 <--> m_4
m_5 --> ext_1
m_5 --> ext_2
m_5 --> ext_3
m_5 --> ext_4
m_5 --> ext_5
m_5 --> ext_6
m_5 --> ext_7
m_5 --> ext_22
m_5 --> ext_23
m_5 --> ext_8
m_5 --> ext_9
m_5 --> ext_12
m_5 --> ext_13
m_5 --> ext_21
m_5 --> ext_19
m_5 --> ext_24
m_5 --> ext_25
m_5 --> ext_10
m_5 --> ext_11
@enduml
```

PlantUML sources: [light theme](LvcVersionWorkflow_decomposition_light.puml) · [dark theme](LvcVersionWorkflow_decomposition_dark.puml)

---

## LvcVersionWorkflow (Constructor)

### Signature
```java
private LvcVersionWorkflow()
```

### Description
Private no-op constructor: the class holds no state and only exposes package-private static entry points.

### Parameters
None.

### Returns
`LvcVersionWorkflow` instance.

---

## commitStoredSelectionWithCurrentSelectionFallback

### Signature
```java
static void commitStoredSelectionWithCurrentSelectionFallback(GuiLvcProjectController controller, String message)
```

### Description
Saves the project's stored regions as a new version. It shows `gitmatica.error.lvc_project.no_player` or `no_world` and returns when `Minecraft.getInstance().player` or `.level` is `null`, then acquires `LVC Save Version` through `LvcOperationCoordinator.acquire` (which already reports a busy registry and focuses the tracking overlay). A detached HEAD is rejected with `gitmatica.error.lvc_project.detached_head_save_version` after releasing the lock. Otherwise it resolves the capture world via `LvcWorldAccess.resolveSemanticCaptureWorld`, builds an `LvcPlayerIdentity` from the player name and UUID, and schedules an `LvcSemanticCommitTask` in `Mode.SAVE_VERSION` with the caller's commit message and an empty updated-region list. Success goes to `handleCommitResult`; failure is reported as `commit_failed`, abort as `task_aborted`, and the task start as `task_started`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller owning the repository and overlay; supplies `gui.repositoryDirectory` and the overlay/history refresh calls. |
| `message` | `String` | Commit message built by the caller from the commit dialog; passed to the task, whose constructor requires it non-null. |

### Returns
`void`

---

## updateAreasFromCurrentSelection

### Signature
```java
static void updateAreasFromCurrentSelection(GuiLvcProjectController controller)
```

### Description
Replaces the project's region list with the current Litematica selection and commits the resulting capture. It validates the player and world, then reads `DataManager.getSelectionManager().getCurrentSelection()`; a missing selection is reported as `gitmatica.error.lvc_project.update_areas_failed` with the translated `gitmatica.error.lvc_project.no_selection` as detail. It acquires `LVC Update Areas`, rejects a detached HEAD with the translated `detached_head_commit` detail, reads the project state with `LvcSemanticProjectEditor.readState` and converts the selection with `LvcProjectSelectionStorage.createRegionsFromSelection(selection, state.placementOrigin(), state.regions())`. The task runs in `Mode.UPDATE_AREAS` with the fixed message `"update areas"`; success reloads the overlay and shows `update_areas_updated` with the region count, adding the `lossy_command_commit` warning when the backend was lossy, while a null commit is a no-op that refocuses the overlay, reinitializes the screen and shows `nothing_to_commit`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Project screen controller; supplies the repository directory, the current editor state and the overlay/history refresh calls. |

### Returns
`void`

---

## handleCommitResult

### Signature
```java
private static void handleCommitResult(GuiLvcProjectController controller, LvcSemanticCommitTask.Result result)
```

### Description
Success callback for the Save Version task. When `result.commit()` is `null` the capture matched the committed content, so it only refocuses the tracking overlay, refreshes the repository state, history list, branch dropdown and title, logs the no-op and shows `nothing_to_commit`. Otherwise it reloads the tracking overlay, marks the new commit for focus after the next history refresh (`focusHistoryCommitAfterNextRefresh(commit.getName())`), rebuilds the screen, logs and shows `gitmatica.message.lvc_project.committed` with an eight-character id, and adds the `lossy_command_commit` warning when `result.lossyCapture()` is true.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Controller whose GUI is refreshed and whose overlay is reloaded. |
| `result` | `LvcSemanticCommitTask.Result` | Commit outcome: nullable `commit`, region count and lossy-capture flag. |

### Returns
`void`

---

## shortCommitId

### Signature
```java
private static String shortCommitId(RevCommit commit)
```

### Description
Returns the first eight characters of `commit.getName()`, or the whole name when it is shorter than eight characters. Used only for the `committed` message and the debug line, so abbreviated ids never reach the repository or the history selection.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `RevCommit` | Non-null commit whose full SHA-1 is shortened for display. |

### Returns
An 8-character-or-shorter prefix of the commit id.

---

## See Also

- **Software Detailed Design:** [LvcVersionWorkflow_SDD.md](./LvcVersionWorkflow_SDD.md)
