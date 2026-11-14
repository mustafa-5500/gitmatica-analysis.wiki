# GitmaticaWorldLoadListener

> **Software Detailed Documentation:** [GitmaticaWorldLoadListener_SDD.md](./GitmaticaWorldLoadListener_SDD.md)  
> **Source File:** [GitmaticaWorldLoadListener.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaWorldLoadListener.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [onWorldLoadPre](#onworldloadpre)
- [onWorldLoadPost](#onworldloadpost)
- [See Also](#see-also)


## Usage

`GitmaticaWorldLoadListener` adapts MaLiLib's world-load lifecycle to Gitmatica's cancellation and recovery paths. [`GitmaticaInitialization`](./GitmaticaInitialization.md) constructs one instance and registers it as both the pre-load and post-load handler; the class is package-private, so it is not part of the mod's public surface. `onWorldLoadPre` aborts the active LVC operation and removes LVC tasks when a world is being left, and `onWorldLoadPost` scans for interrupted non-world operations and prompts the player when a world is entered. The nullable world parameters express those two situations: the abort runs only when `worldBefore` is non-null, and the recovery scan runs only when `worldAfter` is non-null.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaWorldLoadListener.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaWorldLoadListener.java
skinparam packageStyle rectangle

rectangle "GitmaticaWorldLoadListener.java" <<FileLevel>> as file_GitmaticaWorldLoadListener {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaWorldLoadListener {
    component "GitmaticaWorldLoadListener.java::<b>onWorldLoadPost()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaWorldLoadListener.java::<b>onWorldLoadPre()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "abortActiveOperationForWorldUnload()" as ext_2
cloud "cancelInterruptedNonWorldOperationsOnWorldJoin()" as ext_1

m_1 --> ext_1
m_2 --> ext_2
@enduml
```

PlantUML sources: [light theme](GitmaticaWorldLoadListener_decomposition_light.puml) · [dark theme](GitmaticaWorldLoadListener_decomposition_dark.puml)

---

## onWorldLoadPre

### Signature
```java
public void onWorldLoadPre(
        @Nullable ClientLevel worldBefore,
        @Nullable ClientLevel worldAfter,
        Minecraft minecraft)
```

### Description
Called before the client switches worlds. When `worldBefore` is non-null — a world is being left or replaced — it calls [`LvcTaskRegistry`](../../task/LvcTaskRegistry.md)'s `abortActiveOperationForWorldUnload()`, which advances the world epoch, runs the active operation's abort cleanup, clears background operations, and removes `LvcWorldTask` instances from both the client and server `TaskScheduler`s. It ignores `worldAfter` and `minecraft`, and does nothing when no previous world exists.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldBefore` | `ClientLevel` | World being left, or `null` when there is no previous world; the abort runs only when non-null. |
| `worldAfter` | `ClientLevel` | World being entered, or `null`; unused by this callback. |
| `minecraft` | `Minecraft` | Client instance supplied by MaLiLib; unused by this callback. |

### Returns
`void`

---

## onWorldLoadPost

### Signature
```java
public void onWorldLoadPost(
        @Nullable ClientLevel worldBefore,
        @Nullable ClientLevel worldAfter,
        Minecraft minecraft)
```

### Description
Called after the new world has been installed. When `worldAfter` is non-null it calls [`LvcInterruptedOperationPrompts`](../../gui/LvcInterruptedOperationPrompts.md)'s `cancelInterruptedNonWorldOperationsOnWorldJoin(minecraft)`, which reads the LVC operation journals, deletes the partially created repository directory of an interrupted `INIT` and the git-local staging directory plus journal of an interrupted `SAVE` or `UPDATE_AREAS`, quarantines corrupt journals, and schedules notice dialogs through `minecraft.execute`. No LVC task is started here; the method only cleans up and reports.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldBefore` | `ClientLevel` | World that was left, or `null`; unused by this callback. |
| `worldAfter` | `ClientLevel` | World that has just been entered, or `null`; the recovery scan runs only when non-null. |
| `minecraft` | `Minecraft` | Client instance forwarded to the recovery scan for its game directory and dialog scheduling. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GitmaticaWorldLoadListener_SDD.md](./GitmaticaWorldLoadListener_SDD.md)
