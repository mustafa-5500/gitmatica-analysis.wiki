# LvcHotkeyActions

> **Software Detailed Documentation:** [LvcHotkeyActions_SDD.md](./LvcHotkeyActions_SDD.md)  
> **Source File:** [LvcHotkeyActions.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcHotkeyActions.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcHotkeyActions (Constructor)](#lvchotkeyactions-constructor)
- [handle](#handle)
- [selectedRepositoryDirectory](#selectedrepositorydirectory)
- [projectAction](#projectaction)
- [See Also](#see-also)


## Usage

`LvcHotkeyActions` is the static dispatch point for Gitmatica's hotkeys. `LvcKeyCallbacks.init` installs one `IHotkeyCallback` on every entry of `LvcHotkeys.HOTKEY_LIST`, and each firing passes its `IKeybind` to `handle`, which resolves the currently selected Litematica placement to an LVC repository and then either opens a screen or runs the action against an off-screen `GuiLvcProjectManager`. The class is never instantiated and keeps no state; the player and world must be loaded and the selected placement must belong to an LVC tracking overlay, otherwise the hotkey is ignored.

---

## Decomposition Diagram

Function-level call decomposition for `LvcHotkeyActions.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcHotkeyActions (Constructor)

### Signature
```java
private LvcHotkeyActions()
```

### Description
Private no-op constructor that makes the utility class non-instantiable.

### Parameters
None.

### Returns
`LvcHotkeyActions` instance.

---

## handle

### Signature
```java
public static boolean handle(IKeybind keybind)
```

### Description
Rejects the call with `false` when `Minecraft.getInstance()` has no player or level, when Litematica reports no selected `SchematicPlacement`, or when that placement's schematic file does not resolve to an LVC repository through `LvcTrackingOverlayService.semanticTrackingRepositoryDirectory`. It then compares the keybind by identity: `OPEN_PROJECT_BROWSER` opens a new `GuiLvcProjectBrowser`; `OPEN_PROJECT_MANAGER` and `OPEN_PROJECT_EDITOR` delegate to `LvcSchematicPlacementRowActions`; `UNDO_LAST_SAVE` and the `DISCARD_CHANGES`/`CLEAR_AREA`/`SAVE_VERSION` mappings continue to the action path. For that path it reads the manifest with `LvcSemanticRepository.readManifest`, constructs `GuiLvcProjectManager(repositoryDirectory, manifest.name())` without opening it, and calls `handleHotkeyUndoLastSave()` or `handleHotkeyAction(action)`. A manifest or construction failure is logged with `LvcDiagnostics.warn`, reported as `gitmatica.error.lvc_project.open_from_placement_failed`, and still returns `true`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `keybind` | `IKeybind` | The hotkey that fired; compared by reference against `LvcHotkeys` entries, never by key code. |

### Returns
`boolean`  -  `true` when an action was opened or attempted (including a reported failure), `false` when the hotkey is unknown or the in-game/LVC-placement precondition is not met.

---

## selectedRepositoryDirectory

### Signature
```java
@Nullable
private static Path selectedRepositoryDirectory(@Nullable SchematicPlacement placement)
```

### Description
Returns `null` for a `null` placement; otherwise calls `LvcTrackingOverlayService.semanticTrackingRepositoryDirectory(placement.getSchematicFile())`, which returns `null` when the schematic file is not stored in an LVC tracking-overlay cache path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `@Nullable SchematicPlacement` | Litematica's current placement selection, or `null`. |

### Returns
`Path`  -  the repository directory, or `null` when the placement is absent or not an LVC overlay.

---

## projectAction

### Signature
```java
@Nullable
private static GuiLvcProjectButtonType projectAction(IKeybind keybind)
```

### Description
Maps `DISCARD_CHANGES`, `CLEAR_AREA`, and `SAVE_VERSION` to their `GuiLvcProjectButtonType` constants; every other keybind, including `UNDO_LAST_SAVE`, returns `null` so the caller can route the undo action separately.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `keybind` | `IKeybind` | Hotkey to map. |

### Returns
`GuiLvcProjectButtonType`  -  the matching action, or `null` when the keybind is not one of the three project actions.

---

## See Also

- **Software Detailed Design:** [LvcHotkeyActions_SDD.md](./LvcHotkeyActions_SDD.md)
- **Related:** [`LvcHotkeys`](../config/LvcHotkeys.md), [`GuiLvcProjectManager`](./GuiLvcProjectManager.md), [`GuiLvcProjectBrowser`](./GuiLvcProjectBrowser.md), [`LvcSchematicPlacementRowActions`](./LvcSchematicPlacementRowActions.md), [`LvcTrackingOverlayService`](../overlay/LvcTrackingOverlayService.md)
