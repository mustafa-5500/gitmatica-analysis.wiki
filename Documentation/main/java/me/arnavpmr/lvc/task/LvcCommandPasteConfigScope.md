# LvcCommandPasteConfigScope

> **Software Detailed Documentation:** [LvcCommandPasteConfigScope_SDD.md](./LvcCommandPasteConfigScope_SDD.md)  
> **Source File:** [LvcCommandPasteConfigScope.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcCommandPasteConfigScope.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcCommandPasteConfigScope (Constructor)](#lvccommandpasteconfigscope-constructor)
- [apply](#apply)
- [close](#close)
- [See Also](#see-also)


## Usage

`LvcCommandPasteConfigScope` temporarily overrides Litematica's paste settings so that a Gitmatica command paste covers the whole target: replace everything, all layers, no NBT and no entities. `LvcRemoteServerApplyTask.scheduleCommandPaste` obtains a scope with `apply()` right before scheduling the command paste task and keeps it in a nullable field; `close()` runs from `restoreCommandConfig()` when the paste completes or aborts and again from the task's `stop()` path, which is also the last chance to restore the player's values. Always close an applied scope, otherwise the player's own Litematica paste configuration stays overwritten for later manual pastes.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCommandPasteConfigScope.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcCommandPasteConfigScope.java
skinparam packageStyle rectangle

rectangle "LvcCommandPasteConfigScope.java" <<FileLevel>> as file_LvcCommandPasteConfigScope {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCommandPasteConfigScope {
    component "LvcCommandPasteConfigScope.java::<b>LvcCommandPasteConfigScope()</b>" <<FunctionLevel>> as m_1
    component "LvcCommandPasteConfigScope.java::<b>apply()</b>" <<FunctionLevel>> as m_2
    component "LvcCommandPasteConfigScope.java::<b>close()</b>" <<FunctionLevel>> as m_3
  }
}

m_2 --> m_1
@enduml
```

PlantUML sources: [light theme](LvcCommandPasteConfigScope_decomposition_light.puml) · [dark theme](LvcCommandPasteConfigScope_decomposition_dark.puml)

---

## Fields

- `replaceBehavior` (`IConfigOptionListEntry`)  -  Snapshot of `Configs.Generic.PASTE_REPLACE_BEHAVIOR` taken before any override and restored by `close`.
- `layerBehavior` (`IConfigOptionListEntry`)  -  Snapshot of `Configs.Generic.PASTE_LAYER_BEHAVIOR`, restored by `close`.
- `nbtBehavior` (`IConfigOptionListEntry`)  -  Snapshot of `Configs.Generic.PASTE_NBT_BEHAVIOR`, restored by `close`.
- `ignoreEntities` (`boolean`)  -  Snapshot of `Configs.Generic.PASTE_IGNORE_ENTITIES`, restored by `close`.
- `closed` (`boolean`)  -  Set to `true` when the first `close()` completes, making subsequent calls no-ops so restore happens exactly once.

---

## LvcCommandPasteConfigScope (Constructor)

### Signature
```java
private LvcCommandPasteConfigScope()
```

### Description
Captures the current values of the four Litematica paste options into the instance fields so `close()` can restore them. It only reads configuration; the overrides are applied by `apply()`, which is the sole factory.

### Parameters
None.

### Returns
`LvcCommandPasteConfigScope` instance.

---

## apply

### Signature
```java
static LvcCommandPasteConfigScope apply()
```

### Description
Constructs a scope, which snapshots the current paste configuration, then immediately mutates the global Litematica settings: `PASTE_REPLACE_BEHAVIOR` to `ReplaceBehavior.ALL`, `PASTE_LAYER_BEHAVIOR` to `PasteLayerBehavior.ALL`, `PASTE_NBT_BEHAVIOR` to `PasteNbtBehavior.NONE` and `PASTE_IGNORE_ENTITIES` to `true`. The scope is returned after all four assignments, so a caller that loses the reference before closing it leaves the overrides in place.

### Parameters
None.

### Returns
`LvcCommandPasteConfigScope`  -  the snapshot handle that must be closed to restore the previous values.

---

## close

### Signature
```java
@Override
public void close()
```

### Description
Restores the four snapshotted values to `PASTE_REPLACE_BEHAVIOR`, `PASTE_LAYER_BEHAVIOR`, `PASTE_NBT_BEHAVIOR` and `PASTE_IGNORE_ENTITIES`, then sets `closed`. If `closed` is already `true` the method returns immediately, so repeated cleanup from both the paste callbacks and `stop()` restores the snapshot exactly once and cannot overwrite a configuration the player changed after the scope was closed.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcCommandPasteConfigScope_SDD.md](./LvcCommandPasteConfigScope_SDD.md)
